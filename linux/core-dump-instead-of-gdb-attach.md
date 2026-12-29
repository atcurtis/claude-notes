# Debugging a hung process when gdb may not attach

With `kernel.yama.ptrace_scope=1`, gdb can't attach to a process it didn't
start: "ptrace: Operation not permitted". A core dump gives the same stacks
without changing that setting. **Observed** on Ubuntu with systemd-coredump.

```
kill -ABRT PID
coredumpctl list
coredumpctl dump PID -o core.PID
gdb /path/to/binary core.PID
```

In gdb, `thread apply all bt` shows where every thread is stuck.
`coredumpctl debug PID` does the last two steps in one (**documented** in
coredumpctl(1)).

- **This ends the process.** A hung test server is no loss, but don't do it to
  something you need.
- **A program may catch SIGABRT** and do its own crash handling first.
- **A core holds the process's memory,** including any passwords or data in
  it. Treat the file as private.

## What the setting means

**Documented** in the kernel's
[Yama page](https://docs.kernel.org/admin-guide/LSM/Yama.html):

| Value | Who may attach |
|---|---|
| 0 | any process of the same uid, if the target is dumpable |
| 1 | only an ancestor, or a debugger the target names |
| 2 | only a process with `CAP_SYS_PTRACE` |
| 3 | nobody, and it can't be changed back until reboot |

At 1 there are two other ways that keep the process alive: start the program
under gdb in the first place, or have it name its debugger with
`prctl(PR_SET_PTRACER, pid)`.
