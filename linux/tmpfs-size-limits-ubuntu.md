# Where tmpfs size limits come from on Ubuntu

There's no single setting: each tmpfs mount gets its limit from a different
place. **Observed** on Ubuntu 26.04 (systemd 259, initramfs-tools) unless a
point says otherwise.

| Mount | Set by | Default |
|---|---|---|
| `/tmp` | `size=` in `Options=` of systemd's `tmp.mount` | 50% of RAM |
| `/run` | `RUNSIZE=` in `/etc/initramfs-tools/initramfs.conf` | 10% |
| `/run/user/UID` | `RuntimeDirectorySize=` in `logind.conf` | 10% |
| `/dev/shm` | nothing, unless `/etc/fstab` has a line for it | 50% (the kernel's) |

- **The limits are caps, not reservations.** A tmpfs uses only the memory its
  files need, so lowering a limit frees nothing by itself. **Documented** for
  `/run/user/UID` in logind.conf(5); the kernel's
  [tmpfs page](https://docs.kernel.org/filesystems/tmpfs.html) calls `size`
  a limit and says a tmpfs grows and shrinks with its files.
- **The kernel default is half of physical RAM,** not counting swap.
  **Documented** on the same page.

## Changing them

- **`/tmp`:** use a drop-in (`systemctl edit tmp.mount`) with a `[Mount]`
  section that sets `Options=`.
  - It replaces the whole string, so repeat the options you want to keep.
    **Observed:** with a drop-in, the mount used only the drop-in's size.
  - Write a percentage as `%%`, because unit files expand `%` specifiers.
    **Documented** in systemd.mount(5).
- **`/dev/shm`:** add a line to `/etc/fstab`, for example
  `tmpfs /dev/shm tmpfs rw,nosuid,nodev,size=4G 0 0`. There's no
  `dev-shm.mount` unit file to override. `systemd-remount-fs.service` applies
  fstab options to such pre-mounted file systems at boot. **Documented** in
  systemd-remount-fs.service(8).
- **`/run`:** the initramfs mounts it, before the root file system is
  available. The init script reads `RUNSIZE`, or the `initramfs.runsize=` boot
  argument, which overrides it (**documented** in the comments of
  `initramfs.conf`). So a change should need `update-initramfs -u` and a
  reboot (**inferred**). Editing the file alone doesn't change the running
  system (**observed**).
- **`/run/user/UID`:** a new `RuntimeDirectorySize=` doesn't resize a
  directory that's already mounted (**observed**). It should apply from the
  user's next full login (**inferred**).

`findmnt -t tmpfs -o TARGET,SIZE,OPTIONS` shows the limits really in force.
