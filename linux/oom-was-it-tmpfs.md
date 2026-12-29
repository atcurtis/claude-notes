# Reading an OOM report: was it tmpfs or process memory?

How to tell from the journal what used up the memory. **Observed** on Linux
7.0 unless a point says otherwise.

## Finding the report

- **`journalctl -k` covers only the current boot,** even with `--since`,
  because `-k` implies `--boot=0`. **Documented** in journalctl(1). An OOM
  from before a reboot is silently missing. Use this instead:

  ```
  journalctl _TRANSPORT=kernel --since "2 days ago"
  ```

## tmpfs or processes

- **Compare `shmem:` with `active_anon` + `inactive_anon`** in the report's
  Mem-Info block. The counts on its first lines are in pages; the "Node 0"
  line is in kB.
- **`shmem` is an upper bound on tmpfs use.** It covers all tmpfs pages plus
  other shared memory. **Documented** in the kernel's
  [tmpfs page](https://docs.kernel.org/filesystems/tmpfs.html). A small value
  rules tmpfs out; a large one doesn't prove it was tmpfs.

## Finding the real consumer

- **Units in the task table.** `total_vm`, `rss`, `rss_anon`, `rss_file`,
  `rss_shmem` and `swapents` are in pages. `pgtables_bytes` is in **bytes**,
  although the heading says "memory values in pages". **Documented** in
  `mm/oom_kill.c` (`dump_tasks()`, `dump_task()`). Older kernels have only
  `rss`, without the split.
- **Sum `rss_anon` by process name.** The consumer can be many processes that
  each look modest, such as a parallel build's compilers.
- **Task names can contain spaces,** such as Firefox's `Isolated Web Co`, so
  taking the last `awk` field cuts them short.
- **The process that was killed is often not the main consumer.** The kernel
  picks the highest score: resident pages, swap entries and page tables, plus
  `oom_score_adj` × (total pages / 1000). **Documented** in `oom_badness()`,
  `mm/oom_kill.c`. So an adjustment of 300, as seen on browser and Electron
  processes, counts like an extra 30% of memory.
