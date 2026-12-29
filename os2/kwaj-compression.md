# Microsoft's KWAJ compressed files

These files have names ending in `$` (`PMWORD.EX$`, `USER.DL$`). They're found on Microsoft OS/2 1.x and Windows-era install disks, for example Word 1.1b for OS/2 and Windows Libraries for OS/2 (WLO) 1.0.

## Header (little-endian)
| Offset | Field |
|---|---|
| 0 | magic `KWAJ\x88\xF0\x27\xD1` |
| 8 | u16 compression method |
| 10 | u16 offset of the compressed data |
| 12 | u16 flags |
| 14 | the optional header fields, in this order, each present only if its flag is set |

The optional fields and their flags:
| Flag | Field |
|---|---|
| 0x01 | u32 decompressed length |
| 0x02 | u16 unknown |
| 0x04 | u16 length, then that many extra bytes |
| 0x08 | original file name, NUL-terminated |
| 0x10 | original extension, NUL-terminated |
| 0x20 | u16 length, then that much extra text |

## Methods
| Method | Meaning |
|---|---|
| 0 | stored |
| 1 | every byte XORed with 0xFF |
| 2 | **LZSS**, see below |
| 3 | LZ plus Huffman ("LZH"), more complex; see libmspack's `kwajd` for a description |
| 4 | MS-ZIP (deflate) |

**Method 2 is LZSS:**
- the window is 4096 bytes, filled with spaces (0x20);
- **the first write position is 4096 − 18.** That differs from SZDD, which starts at 4096 − 16. **Observed:** 4096 − 16 produces a corrupt MZ header, and 4096 − 18 decodes valid NE executables.
- each control byte is read LSB first, and a set bit means a literal;
- a clear bit means a two-byte pair `b0 b1`: position `b0 | (b1 & 0xF0) << 4`, length `(b1 & 0x0F) + 3`.

**What used which method:** Word 1.1b for OS/2 used method 2, and WLO 1.0 used method 3.

## A minimal method 2 decoder (Python)
```python
def kwaj_lzss(src: bytes) -> bytes:
    win = bytearray(b' ' * 4096); wp = 4096 - 18; out = bytearray(); i = 0
    while i < len(src):
        c = src[i]; i += 1
        for b in range(8):
            if i >= len(src): break
            if c & (1 << b):
                x = src[i]; i += 1; out.append(x); win[wp] = x; wp = (wp + 1) & 4095
            else:
                if i + 1 >= len(src): return bytes(out)
                b0, b1 = src[i], src[i + 1]; i += 2
                pos = b0 | ((b1 & 0xF0) << 4)
                for k in range((b1 & 0x0F) + 3):
                    x = win[(pos + k) & 4095]; out.append(x); win[wp] = x; wp = (wp + 1) & 4095
    return bytes(out)
```
