# MariaDB: INSTALL SONAME adds an audit plugin to the installing session

An audit plugin's `release_thd()` can be called for a connection for which it
has never seen an event: the one that installed it.

- **Why:** `initialize_audit_plugin()` (`sql/sql_audit.cc`) adds the new
  plugin to the current connection's list straight after its `init` function
  succeeds. `mysql_audit_release()` later calls `release_thd()` for every
  plugin on that list. **Documented** in the 12.3 source, where a comment
  calls it a hack to avoid taking `LOCK_plugin` twice in one thread.
- **Seen in practice:** a temporary `abort()` in `release_thd()` was hit by
  the installing connection, with no earlier event for it. **Observed.**

**So** `release_thd()` must cope with a connection it has no state for. Don't
assert that a matching start was seen, and don't decrement a counter without
checking.
