### `work_for_cpu_fn`
Relevant challs: pwn.college kernel exploitation level 3.
I've only ever encountered a use for this once. 

If you have control over the contents of RDI as well as RIP, it might be difficult to get shell, as you aren't able to make RDI point to `init_cred`, and you can't make RDI NULL either as its a pointer for `prepare_kernel_cred.

In that case, `work_for_cpu_fn` feels tailored for this specifically:

In Linux 6.6.162 [kernel/workqueue.c](https://elixir.bootlin.com/linux/v6.6.162/source/kernel/workqueue.c#L5693):
```c
struct work_for_cpu {
	struct work_struct work;
	long (*fn)(void *);
	void *arg;
	long ret;
};

static void work_for_cpu_fn(struct work_struct *work)
{
	struct work_for_cpu *wfc = container_of(work, struct work_for_cpu, work);

	wfc->ret = wfc->fn(wfc->arg);
}
```

By passing in a `work_for_cpu` struct, we can control RDI exactly, RIP and the return value, which would be written at `wfc->ret` (not a pointer).

This is highly useful as it converts control of the contents of RDI into control of RDI itself.

The relevant offsets are:
	`+0x20`: `fn`
	`+0x28`: `arg`
	`+0x30`: `ret`
The contents of the `work_struct` is not used in `work_for_cpu_fn`, and thus can be all 0s.