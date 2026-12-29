# Listing a 16-bit NE module's imports (OS/2 1.x and Win16)

Offsets are from the NE format as documented by Microsoft and IBM (**documented**). The method was used on Microsoft Word 1.1b for OS/2 and on WLO 1.0 (**observed**).

## Where the data is
- **The NE header** is at `e_lfanew`, the u32 at offset 0x3C. These fields are relative to the NE header:

  | Offset | Field |
  |---|---|
  | 0x0C | flags. For an EXE, bits 8–10 are the application type: 1 = not window-compatible, 2 = window-compatible, 3 = PM/Windows API. Bit 15 marks a DLL (0x8001 was seen on DLLs). |
  | 0x1C | number of segments |
  | 0x1E | number of module references |
  | 0x22 | segment table offset |
  | 0x28 | module reference table offset (u16 entries) |
  | 0x2A | imported names table offset |
  | 0x32 | alignment shift (0 means 9) |
  | 0x36 | target OS: 1 = OS/2, 2 = Windows |

- **Module names:** module reference entry *i* (from 1) is a u16 offset into the imported names table. That entry is a length-prefixed name.
- **Segment table entries** are 8 bytes: data offset in alignment units, length (0 means 64 KB), flags, and minimum allocation. Flag 0x0100 means the segment has relocation records.
- **Relocation records** follow the segment's data, at `(offset << shift) + length`. They are a u16 count and then 8-byte records: source type, flags, source offset, and two u16 values.
- **Relocation flags:**

  | `flags & 3` | Meaning | The two u16 values |
  |---|---|---|
  | 0 | internal | target |
  | 1 | import by ordinal | module index, ordinal |
  | 2 | import by name | module index, offset into the imported names table |
  | 3 | OS fixup | |

## Script (Python 3)
```python
import struct, sys, collections

for f in sys.argv[1:]:
    d = open(f, 'rb').read(); o = struct.unpack_from('<I', d, 0x3c)[0]
    if d[o:o+2] != b'NE': print(f, 'not NE'); continue
    nseg, nmods = struct.unpack_from('<HH', d, o + 0x1c)
    segtab = o + struct.unpack_from('<H', d, o + 0x22)[0]
    modtab = o + struct.unpack_from('<H', d, o + 0x28)[0]
    imptab = o + struct.unpack_from('<H', d, o + 0x2a)[0]
    shift = struct.unpack_from('<H', d, o + 0x32)[0] or 9
    mods = []
    for i in range(nmods):
        off = struct.unpack_from('<H', d, modtab + 2*i)[0]
        mods.append(d[imptab+off+1:imptab+off+1+d[imptab+off]].decode('latin1').upper())
    used = collections.defaultdict(set)
    for s in range(nseg):
        sofs, slen, sfl, _ = struct.unpack_from('<HHHH', d, segtab + 8*s)
        if not sofs or not (sfl & 0x100): continue
        r = (sofs << shift) + (slen or 0x10000)
        cnt = struct.unpack_from('<H', d, r)[0]; r += 2
        for k in range(cnt):
            _, fl, _, a, b = struct.unpack_from('<BBHHH', d, r + 8*k)
            if fl & 3 == 1: used[mods[a-1]].add(b)
            elif fl & 3 == 2: used[mods[a-1]].add('name@%d' % b)
    print(f, 'targetOS', d[o+0x36], 'flags %04x' % struct.unpack_from('<H', d, o+0x0c)[0])
    for m in sorted(used): print('  %-9s %3d: %s' % (m, len(used[m]), ' '.join(map(str, sorted(used[m], key=str)))))
```

## Notes
- **Install disks often hold KWAJ-compressed files.** Their names end in `$`; see `kwaj-compression.md`. Decompress them before parsing.
- **16-bit DOSCALLS ordinals** can be named from Open Watcom's `lib286/os2/os2.lib`; see `openwatcom-cross.md`.
