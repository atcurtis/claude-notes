# FreeBSD: running i386 programs on amd64

Notes for i386 (32-bit) programs on a FreeBSD 14 amd64 kernel, through `COMPAT_FREEBSD32`.

## sysctls of `long` type are cut to 32 bits
- **The problem.** For an i386 caller, a `CTLTYPE_LONG` or `CTLTYPE_ULONG` sysctl returns 4 bytes, because the request carries `SCTL_MASK32` and `sysctl_handle_long` then copies an `int`. This happens whatever size of buffer you pass. **Documented** in `sys/kern/kern_sysctl.c` (`sysctl_handle_long`).
- **An example.** `hw.physmem` (and `hw.realmem` and `hw.usermem`) read from a 32-bit process on a machine with more than 4 GB gives a truncated value.
- **What works.**
  - Use fixed-size counters. `vm.stats.vm.v_page_count`, `v_wire_count` and `v_free_count` are `u_int` page counts, so multiply them by the page size in 64-bit arithmetic. That's good up to 16 TB at 4 KB pages. **Observed.**
  - Or, if you can change the kernel, add a `CTLTYPE_U64` sysctl. A `uint64_t` is the same size for every caller.

## Fast clock_gettime
- **The fast path.** `clock_gettime()` avoids a system call when `kern.timecounter.fast_gettime=1` and the active timecounter can be read from userland, normally the TSC. **Documented** (FreeBSD 10 and later).
- **Under Hyper-V there's no userland fast path for i386 processes,** so every call is a real system call. **Observed.**
- **How to check it.** Run the loop under `ktrace -t c` and count the calls between two marker system calls.

## Static binaries and dlopen
- **A static FreeBSD binary can't `dlopen()` shared objects.** If a static program loads `.so` files with its own loader, the libraries bring their own `libc.so`. You then have two libcs in one process, with separate malloc, stdio, errno, locale and atexit. Link the program dynamically instead. **Inferred** from how FreeBSD's rtld and static libc work.

## The LDT for 32-bit processes
- **`sysarch(I386_SET_LDT)` works for i386 processes on amd64.** The number of descriptors is limited by the `machdep.max_ldt_segment` loader tunable (up to 8192). **Observed.**

## The amd64 GDT layout
- **Where the slots are** (from `sys/x86/include/segments.h`, **documented**):
  - user selectors: `GUFS32` = 0x13, `GUGS32` = 0x1b, `GUCODE32` = 0x33, `GUDATA` = 0x3b, `GUCODE` = 0x43;
  - slots 9–10: the TSS;
  - slots 11–12: the user LDT descriptor.
- **The TSS and LDT selectors are kernel-only** (`ltr`/`lldt`), so moving them doesn't change the user ABI.
- **`cpu_switch.S` already rewrites the `GUFS32`/`GUGS32` descriptors on each context switch for 32-bit processes.** That's a precedent for per-thread GDT entries.

## Odds and ends
- **`sed -i` needs a suffix argument on FreeBSD:** `sed -i '' …`.
