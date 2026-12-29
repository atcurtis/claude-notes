# MariaDB: the command-line client drops comments

The `mariadb` client removes comments before it sends a statement, even inside
a `CREATE PROCEDURE` body. The server never sees them, so the stored routine
doesn't have them either.

- **Use `--comments` (`-c`) to keep them.** The default is `--skip-comments`.
  **Documented** in `mariadb --help`; it can also go in the `[mariadb]`
  section of an option file.
- **Seen in practice:** a routine whose body was mostly one long comment was
  stored as 21 bytes. **Observed.**
- **These are always sent:** executable comments (`/*! … */`, `/*M! … */`)
  and optimizer hints (`/*+ … */`). **Documented** in `client/mysql.cc`,
  12.3.

This matters when a test needs a long routine body, when comments in stored
code are documentation, and when comparing `SHOW CREATE PROCEDURE` with its
source file.
