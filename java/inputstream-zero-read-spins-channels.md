# An InputStream that returns 0 can make Channels.newChannel spin forever

A custom `InputStream`, such as one that limits reads to a byte range, must
return -1 when nothing is left. If its `read(byte[], int, int)` returns 0 for a
non-zero length, `Channels.newChannel(stream).read(buffer)` never returns and
keeps a CPU core busy.

- **The contract:** the method returns 0 only when the requested length is 0.
  Otherwise it blocks for at least one byte, or returns -1 at the end.
  **Documented** in the `InputStream.read(byte[], int, int)` Javadoc.
- **Easy way to get it wrong:** `in.read(b, off, Math.min(len, left))`. Once
  `left` is 0 this asks for 0 bytes, and so returns 0.
- **What happens:** **observed** on OpenJDK 25 with a 10-byte range over a
  100-byte stream and a 64-byte buffer. The thread used 100% CPU until it was
  killed.
  - If `available()` was also limited to the range, the first read returned 10
    and the second never returned.
  - If `available()` still reported the underlying stream's bytes, even the
    first read never returned.
- **What it looks like:** an HTTP response to a range request that never ends.
  **Observed** with Vert.x 5.2.4, which was serving the range from such a
  stream.

## Getting it right

- If `len` is 0, return 0. If nothing is left, return -1. Otherwise limit the
  length to what is left.
- Override `available()` with the same limit.
- `skip()` may skip fewer bytes than asked, even 0, before the end of the
  stream (**documented** in its Javadoc). When it returns 0, read one byte to
  find out whether the stream has ended. `skipNBytes()` (Java 12) does this
  for you.
