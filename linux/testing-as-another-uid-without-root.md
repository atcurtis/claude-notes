# Testing with several real uids, without root

A user namespace is enough to test privilege separation between two uids,
including a daemon that starts as root and then drops to another account.
**Observed** on Ubuntu 26.04 (util-linux 2.41) unless a point says otherwise.

```
unshare --user --map-auto --map-root-user --mount --pid --fork bash
```

- **What it gives you:** root inside the namespace, plus a range of other
  uids taken from your `/etc/subuid` and `/etc/subgid` entries. Inside,
  `setpriv --reuid=33 --regid=33 --clear-groups CMD` runs a command as
  another uid.
- **The separation is real.** One uid couldn't read the other's mode 0700
  directory, and `kill` failed with `EPERM`. Unix-socket peer credentials also
  tell the two apart.
- **`--pid` needs `--fork`** to put the command itself in the new PID
  namespace. **Documented** in unshare(1) and pid_namespaces(7).
- **Dropping supplementary groups works too.** unshare(1) says
  `--map-root-user` implies `--setgroups=deny`, but together with `--map-auto`
  `/proc/self/setgroups` read `allow`.

## Cleaning up

Files made by the other uids belong to subordinate uids on the host (uid 33
showed up as 100032), so a plain `rm -rf` fails with "Permission denied".
Delete them from the same kind of namespace:

```
unshare --user --map-auto --map-root-user rm -rf DIR
```

## What it needs

- An entry for your user in `/etc/subuid` and `/etc/subgid`.
- Permission to create unprivileged user namespaces, which some systems
  restrict. The command worked on a machine with
  `kernel.apparmor_restrict_unprivileged_userns=1`, but other programs that
  create namespaces may be refused there (**inferred**).
