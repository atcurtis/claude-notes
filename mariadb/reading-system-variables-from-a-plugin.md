# MariaDB: reading a system variable from server or plugin code

How to call `get_one_variable()` safely when you aren't on the `SHOW
VARIABLES` path. Checked against the MariaDB 12.3 source; **documented** there
unless a point says otherwise.

- **The type argument tells the callee about the lock.**
  - `OPT_SESSION`: the caller holds `LOCK_global_system_variables`.
  - `SHOW_OPT_SESSION_NO_LOCK`: the caller doesn't hold it.
- **Pass the one that's true.** Some variables release and retake the lock
  while they are read. The multi-source replication variables, such as
  `max_relay_log_size` and `sql_slave_skip_counter`, do so in
  `Sys_var_multi_source_ulonglong::get_master_info_ulonglong_value()`
  (`sql/sys_vars.cc`), unless told that the lock isn't held.
- **Getting it wrong hangs the server.** Reading with `OPT_SESSION` and no
  lock held unlocks a mutex the thread doesn't own, then locks it and never
  unlocks it. **Observed:** a hang, with a core dump that showed a thread
  waiting for a mutex it already owned.

## When the lock is still needed

- **Global values.** `sys_var::value_ptr()` (`sql/set_var.cc`) asserts that
  the lock is held for `OPT_GLOBAL`, and for any variable whose scope is
  global only.
- **A plugin's session variables.** The first read in a session can copy
  global defaults into it: `intern_sys_var_ptr()` calls
  `sync_dynamic_session_variables()` (`sql/sql_plugin.cc`). The plugin
  mustn't be unloaded meanwhile either, so the session tracker also takes
  `LOCK_plugin`.

## The rule the server itself uses

The session tracker (`sql/session_tracker.cc`) skips the global lock only when
the variable **isn't a plugin's** and `scope() == sys_var::SESSION`. It passes
`SHOW_OPT_SESSION_NO_LOCK` in exactly that case, and otherwise takes the lock
and passes `OPT_SESSION`. Its order is `LOCK_global_system_variables` first,
then `LOCK_plugin`.
