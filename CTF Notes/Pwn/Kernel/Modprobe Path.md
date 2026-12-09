Reading: https://lkmidas.github.io/posts/20210223-linux-kernel-pwn-modprobe/#overwriting-modprobe_path

Relevant challenges: pwn.college kernel exploitation level 4

One way to turn www2root is by overwriting the modprobe path. 

Modprobe is a program that is executed when installing or uninstalling a Linux module. It is also executed when executing a file of unknown header type.

From Linux 6.6.162 [kernel/module/kmod.c](https://elixir.bootlin.com/linux/v6.6.162/source/kernel/module/kmod.c#L72):
```c

static int call_modprobe(char *orig_module_name, int wait)
{
...
	argv[0] = modprobe_path;
	argv[1] = "-q";
	argv[2] = "--";
	argv[3] = module_name;	/* check free_modprobe_argv() */
	argv[4] = NULL;

	info = call_usermodehelper_setup(modprobe_path, argv, envp, GFP_KERNEL,
					 NULL, free_modprobe_argv, NULL);
	if (!info)
		goto free_module_name;

	ret = call_usermodehelper_exec(info, wait | UMH_KILLABLE);
	kmod_dup_request_announce(orig_module_name, ret);
	return ret;
...
}
```

Thus, if we can overwrite it, we can make it point to our own script, thus achieving our goal. 

Do note to avoid overwriting pointers surrounding the `modprobe_path` variable, especially the `kmod_concurrent_max` as it would result in your shell becoming unusable and thus unable to read the flag. 

From lkmidas's blog:
```bash
echo -ne "\ff\ff\ff\ff" > /tmp/dummy
```

Then overwriting `modprobe_path` with `/tmp/x`, in `/tmp/x`:
```bash
#!/bin/sh
chmod +x /flag
# or echo $(whoami) > /tmp/output or something similar
```


This technique is defeated by setting the `CONFIG_STATIC_USERMODEHELPER` option to `y`.