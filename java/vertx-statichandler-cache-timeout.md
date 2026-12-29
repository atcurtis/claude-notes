# Vert.x Web: StaticHandler ignores its cache timeout by default

`StaticHandler.setCacheEntryTimeout()` does nothing unless you also call
`setFilesReadOnly(false)`. Checked against Vert.x Web 5.2.4; **documented** in
its source unless a point says otherwise.

- **Why:** the default is `DEFAULT_FILES_READ_ONLY = true`, and a cached entry
  is used if `filesReadOnly || !entry.isOutOfDate()`
  (`StaticHandlerImpl.sendStatic()`). So by default its age is never checked.
- **Missing files are cached too.** A file that is requested before it exists
  keeps giving 404 after it's created. **Observed** with a 10-second timeout,
  asking again after more than 11 seconds: still 404 by default, 200 with
  `setFilesReadOnly(false)`.
- **A changed file can get a stale 304.** A conditional request is compared
  with the cached modification time (**inferred** from the source, not
  reproduced).
- **A plain `curl` of an existing file won't show the problem.** Without
  `If-Modified-Since`, the handler reads the file again and returns the new
  content (**observed**). Test with a file that didn't exist, or with a
  conditional request.

```java
StaticHandler.create(root)
    .setFilesReadOnly(false)
    .setCacheEntryTimeout(10_000);
```
