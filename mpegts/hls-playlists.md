# HLS: details that are easy to get wrong when writing playlists

**Documented** in [RFC 8216](https://www.rfc-editor.org/rfc/rfc8216) unless a
point says otherwise.

## Sequence numbers

- **`EXT-X-MEDIA-SEQUENCE` is the number of the playlist's first segment.** The
  others follow by position (section 4.3.3.2). Numbers in the file names mean
  nothing to a player.
- **Raise it by exactly one for each segment you remove** (section 6.2.2). It
  must never go down.
- **So don't take it from a file name.** If the numbering skips one, for
  example after a segment was abandoned, every later segment gets a different
  number from before, which can confuse players (**inferred**).
- **Count removed discontinuities too.** When a segment's `EXT-X-DISCONTINUITY`
  tag leaves the playlist, raise `EXT-X-DISCONTINUITY-SEQUENCE` by one (section
  6.2.2).

## Dates

- **`EXT-X-PROGRAM-DATE-TIME` should have a time zone and millisecond
  precision** (section 4.3.2.6), as in `2010-02-19T14:54:23.031+08:00`.
- **Java can write more digits than that.** `Instant.now()` can carry micro- or
  nanoseconds, and the `io.lindstrom` m3u8 library writes them all
  (**observed**). Use `truncatedTo(ChronoUnit.MILLIS)`. Whether any player
  minds the extra digits wasn't established.
