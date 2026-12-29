# MPEG-TS: java.util.zip.CRC32 is the wrong CRC for PSI tables

PAT, PMT and other PSI sections end in a CRC-32, but not the one used by zip,
PNG and `java.util.zip.CRC32`.

| | PSI ("CRC-32/MPEG-2") | zip |
|---|---|---|
| Polynomial | `0x04C11DB7` | the same |
| Initial value | `0xFFFFFFFF` | the same |
| Bits reflected | no | yes |
| Final XOR | none | `0xFFFFFFFF` |
| CRC of `123456789` | `0x0376E6E7` | `0xCBF43926` |

**Documented** in the
[CRC RevEng catalogue](https://reveng.sourceforge.io/crc-catalogue/all.htm).
**Observed:** this CRC matched the one in a PAT written by FFmpeg 8.0, and
zip's didn't.

```java
static int crc32Mpeg(byte[] data, int from, int to) {
    int crc = 0xFFFFFFFF;
    for (int i = from; i < to; i++) {
        crc ^= (data[i] & 0xFF) << 24;
        for (int bit = 0; bit < 8; bit++) {
            crc = crc < 0 ? (crc << 1) ^ 0x04C11DB7 : crc << 1;
        }
    }
    return crc;
}
```

- **It covers** the section from its `table_id` byte up to the CRC. The pointer
  field before the section isn't included.
- **To check a section, include its CRC bytes:** the result is 0 if it's
  intact (**observed**).
