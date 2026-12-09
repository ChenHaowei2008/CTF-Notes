192 bytes (don't trust GDB)
You can either call `prepare_kernel_cred(0);` (**only on 6.1 or before** (wtf mandela effect)) or forge your own by looking at `init_cred`, which always provides a root cred struct. If you have pointer control to RDI, you can also simply just call `commit_cred(init_cred)`.

```json
(gdb) p init_cred
$1 = {usage = {counter = 4}, uid = {val = 0}, gid = {val = 0}, suid = {val = 0}, sgid = {val = 0}, euid = {
    val = 0}, egid = {val = 0}, fsuid = {val = 0}, fsgid = {val = 0}, securebits = 0, cap_inheritable = {val = 0}, 
  cap_permitted = {val = 2199023255551}, cap_effective = {val = 2199023255551}, cap_bset = {val = 2199023255551}, 
  cap_ambient = {val = 0}, jit_keyring = 0 '\000', session_keyring = 0x0 <fixed_percpu_data>, 
  process_keyring = 0x0 <fixed_percpu_data>, thread_keyring = 0x0 <fixed_percpu_data>, 
  request_key_auth = 0x0 <fixed_percpu_data>, security = 0xffff8880038468c0, 
  user = 0xffffffff82a51560 <root_user>, user_ns = 0xffffffff82a51600 <init_user_ns>, 
  ucounts = 0xffffffff82a53800 <init_ucounts>, group_info = 0xffffffff82a52fd8 <init_groups>, {non_rcu = 0, rcu = {
      next = 0x0 <fixed_percpu_data>, func = 0x0 <fixed_percpu_data>}}}
```

The cred struct contains pointers that are affected by KASLR, so a KASLR leak is required to forge it.

Furthermore, the `cred->security` is a pointer that is allocated instead of a static variable, so its address is not predictable even if you have a KASLR leak. Thus, a KASLR leak alone is not enough to forge a cred struct. 

However, sometimes , the security attribute can be NULL and still be accepted. This is only true when `p blob_sizes.lbs_cred` is 0.
From Linux 6.6.162 [security/security.c](https://elixir.bootlin.com/linux/v6.6.162/source/security/security.c#L583):
```c
static int lsm_cred_alloc(struct cred *cred, gfp_t gfp)
{
	if (blob_sizes.lbs_cred == 0) {
		cred->security = NULL;
		return 0;
	}

	cred->security = kzalloc(blob_sizes.lbs_cred, gfp);
	if (cred->security == NULL)
		return -ENOMEM;
	return 0;
}
```

Actually im not very sure if the above info is true so just try with a null security.