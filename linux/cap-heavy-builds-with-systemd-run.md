# Capping a heavy build so it can't take down the desktop

Without a cap, parallel builds or test suites that exhaust memory can make the
kernel OOM killer pick desktop applications instead of the build
(**observed**; [why](oom-was-it-tmpfs.md#finding-the-real-consumer)). Run the
job in its own scope with a limit:

```
systemd-run --user --scope -p MemoryMax=14G -p MemorySwapMax=0 make -j8
```

- **Exceeding the limit kills inside the scope only.** **Documented** in
  systemd.resource-control(5). **Observed** with `MemoryMax=100M` and a
  process that allocated 300 MB: the kernel log said
  `constraint=CONSTRAINT_MEMCG`, only that process was killed, and the shell
  that started it in the scope carried on and saw exit status 137.
- **So the job may not stop.** One compiler dies and the build reports a
  failure, often without saying why. Look for "Memory cgroup out of memory"
  in the kernel log.
- **`MemorySwapMax=0`** keeps the job from pushing the system into swap
  before it reaches the limit.
- **`--scope` runs the command from your shell,** with its environment,
  working directory and terminal, rather than as a service. **Documented** in
  systemd-run(1).
- **Files the job writes to a tmpfs count too.** They're charged to its
  cgroup, so a build in `/tmp` can reach the limit sooner than its processes
  suggest. **Documented** in the kernel's
  [cgroup v2 page](https://docs.kernel.org/admin-guide/cgroup-v2.html)
  (`shmem` in `memory.stat`).
