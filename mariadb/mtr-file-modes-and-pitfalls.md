# MariaDB: mysql-test-run behaviour that misleads tests

These matter most when a test is about file permissions. All were **observed**
in use; the causes are **documented** in the 12.3 source files named.

## File modes

- **The server's initial database files are mode 0666.** mtr copies them from
  a template, and `copytree()` in `mysql-test/lib/My/File/Path.pm` does a
  `chmod(0666)` on each file unless it's given a umask. So they can't show
  that another user is refused access. Use a table the server itself created.
- **`--copy_file` creates files as 0660, and `--mkdir` creates directories as
  0700,** whatever the shell's umask would allow. These are the `mysys`
  library's defaults (`mysys/my_init.c`); the `UMASK` and `UMASK_DIR`
  environment variables change them. If another uid must get in, add an
  explicit `--chmod`.
- **`LOAD_FILE()` returns NULL for a file that isn't world-readable,** even if
  the server's own user can read it, and gives no warning
  (`Item_load_file::val_str()`, `sql/item_strfunc.cc`). A NULL there doesn't
  prove that the operating system refused access.

## Tests that pass or repeat unexpectedly

- **A test with no `.result` file passes,** as long as it prints something.
  With no result file, `client/mysqltest.cc` has nothing to compare. Record
  the result, then read it before trusting it.
- **A file `--source`d inside a loop is read only once.** Later passes replay
  the cached lines (`do_source()`). So changing the file between passes has
  no effect, and nor should changing a variable in its name (**inferred**).
