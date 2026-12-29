# MariaDB: with the thread pool, a command can end on another thread

With `thread_handling=pool-of-threads`, one client command can start on one OS
thread and finish on another. Checked against the MariaDB 12.3 source.

- **How it happens.** If asynchronous work is still pending when a command is
  otherwise done, `dispatch_command()` returns `DISPATCH_COMMAND_WOULDBLOCK`
  before its cleanup. Any pool thread can then resume the command and finish
  it. **Documented** in `sql/sql_parse.cc` and `sql/threadpool_common.cc`.
- **The usual cause is InnoDB's group commit:** the server may not send OK
  until the redo log is durable. **Documented** in the comments in
  `sql/sql_class.cc` (`thd_increment_pending_ops()`). So it shows up with
  `innodb_flush_log_at_trx_commit=1`.
- **It isn't rare.** With a test audit plugin that counted them, about a
  quarter of 1200 inserts were released on a different thread from the one
  they began on. **Observed.**

## What it breaks

- **Thread-local state kept from a command's start to its end.** An audit
  plugin that sets a thread-local at the start and clears it in
  `release_thd()` clears the wrong thread's copy, and leaves the first
  thread's behind for the next connection it serves (**inferred**).
- **Keep such state with the connection instead,** for example in a
  `MYSQL_THDVAR`, or in a map keyed by thread id (`thd_get_thread_id()`,
  which identifies the connection, not the OS thread).
- **Tests with the default one-thread-per-connection don't catch this.** Run
  them with the thread pool as well.
