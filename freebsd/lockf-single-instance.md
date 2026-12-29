# FreeBSD: letting only one copy of a script run

`screen -dmS name script` always starts a new session, even if one with that
name is running, because names are only labels (**observed**). So the script
itself has to hold a lock. `lockf(1)` is in the base system.

## With a file descriptor (FreeBSD 14.1 and later)

```sh
exec 9>/var/run/myapp.lock
/usr/bin/lockf -s -t 0 9
rc=$?
[ "$rc" -eq 75 ] && exit 0      # already running
[ "$rc" -ne 0 ] && exit "$rc"   # some other error
```

- **Which releases have it:** the `lockf [-s] [-t seconds] fd` form is in the
  manual page of 14.1, but not in those of 14.0 or 13.4. **Documented** in
  `lockf.1` on those release branches.
- **75 (`EX_TEMPFAIL`) means another process has the lock.** **Documented** in
  lockf(1). Testing for it, rather than using `|| exit 0`, keeps other errors
  visible.
- **The lock lasts until every process that inherited the descriptor has closed
  it.** Start background helpers with `9>&-`, or one that outlives the script
  will block the next start. **Inferred** from flock(2) semantics.

## On older releases

Have the script run itself again under `lockf`:

```sh
if [ -z "$MYAPP_LOCKED" ]; then
    MYAPP_LOCKED=1 exec /usr/bin/lockf -k -s -t 0 /var/run/myapp.lock "$0" "$@"
fi
```

`-k` keeps the lock file afterwards (**documented** in lockf(1)). Don't delete
the file while it's in use: a second copy would then lock a new one
(**inferred**).

These scripts weren't run for this note.
