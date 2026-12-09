````
CONFIG_SLAB_FREELIST_HARDENED=y
````

By enabling freelist hardening, there are two major effects:
1) FD pointers are encrypted 
2) Basic double free checks are implemented

### Encryption

Within the `kmem_cache` struct, the `random` field is used for encryption, alongside the address of the position of the FD pointer. 

In Linux 6.6.162 [include/linux/slub_def.h](https://elixir.bootlin.com/linux/v6.6.162/source/include/linux/slub_def.h#L98):
```c
struct kmem_cache {
...
	unsigned int size;	/* The size of an object including metadata */
	unsigned int object_size;/* The size of an object without metadata */
	struct reciprocal_value reciprocal_size;
	unsigned int offset;	/* Free pointer offset */
...
#ifdef CONFIG_SLAB_FREELIST_HARDENED
	unsigned long random;
#endif
...
};
```

The `random` field is cryptographically secure, defined in [mm/slub.c](https://elixir.bootlin.com/linux/v6.6.162/source/mm/slub.c#L4556):
```c
#ifdef CONFIG_SLAB_FREELIST_HARDENED
	s->random = get_random_long();
#endif
```

Pointer encryption is done as shown:

in [mm/slub.c](https://elixir.bootlin.com/linux/v6.6.162/source/mm/slub.c#L374):
```c
#ifdef CONFIG_SLAB_FREELIST_HARDENED
	encoded = (unsigned long)ptr ^ s->random ^ swab(ptr_addr);
#else
```

`swab` is a macro that reverses the bytes of `ptr_addr`. 

As shown, as `s->random` and `swab(ptr_addr)` is constant, given a heap leak, we can overwrite the FD pointer as long as a heap leak is available, as xor is commutative.
### Double Free Check

In [mm/slub.c](https://elixir.bootlin.com/linux/v6.6.162/source/mm/slub.c#L447):
```c
#ifdef CONFIG_SLAB_FREELIST_HARDENED
	BUG_ON(object == fp); /* naive detection of double free or corruption */
#endif
```

This only checks if the current free pointer points to the chunk itself when freeing. Thus, it can be easily bypassed by freeing another chunk before freeing the same chunk again, similar to userland heap.
