# Listing an OS/2 LX module's imports

This answers "will this program load, and which APIs does it need?". The method walks the LX fixup records, which is where every import actually used is named. The offsets are from IBM's *16/32-bit OMF and LX Module Format*, Revision 10 (**documented**). The script was used on real programs: FTE, Virtual Pascal 2.1 and the OS/2 PPC SDK tools (**observed**).

## Where the data is
- **The LX header** is at `e_lfanew`, the u32 at offset 0x3C of the MZ stub. These fields are relative to the LX header:

  | Offset | Field |
  |---|---|
  | 0x14 | number of pages |
  | 0x68 | fixup page table offset |
  | 0x6C | fixup record table offset |
  | 0x70 | import module table offset |
  | 0x74 | number of import modules |
  | 0x78 | import procedure name table offset |

- **The import module table** is a list of length-prefixed names, indexed from 1.
- **The fixup page table** has `npages + 1` u32 offsets into the fixup record table. The records for page *i* lie between entries *i* and *i+1*.

## Fixup records
Each record starts with two bytes, `src` and `flags`.
- **`src & 0x20`** means a source *list*: a count byte follows, and later the count's 16-bit source offsets. Otherwise one 16-bit source offset follows.
- **The target type is `flags & 3`:**

  | Value | Target |
  |---|---|
  | 0 | internal |
  | 1 | import by ordinal |
  | 2 | import by name |
  | 3 | internal entry |

- **Other `flags` bits:**

  | Bit | Meaning |
  |---|---|
  | 0x40 | the module or object number is 16-bit, not 8-bit |
  | 0x10 | the target offset or ordinal is 32-bit |
  | 0x80 | the ordinal is 8-bit (import by ordinal only) |
  | 0x04 | an additive value follows: 32-bit if 0x20 is also set, else 16-bit |

- **For import by ordinal:** the module number, then the ordinal (8, 16 or 32 bits).
- **For import by name:** the module number, then an offset (16 or 32 bits) into the import procedure name table, which holds length-prefixed names.
- **For internal targets:** the object number, then the offset. There's no offset at all when the source type is 2 (a 16-bit selector).

## Script (Python 3)
```python
import struct, sys, collections

def imports(path):
    d = open(path, 'rb').read(); o = struct.unpack_from('<I', d, 0x3c)[0]
    assert d[o:o+2] == b'LX'
    H = lambda off: struct.unpack_from('<I', d, o + off)[0]
    npages = H(0x14); fpt = o + H(0x68); frt = o + H(0x6c)
    imt = o + H(0x70); nmod = H(0x74); ipt = o + H(0x78)
    mods = []; p = imt
    for _ in range(nmod):
        n = d[p]; mods.append(d[p+1:p+1+n].decode()); p += 1 + n
    res = collections.defaultdict(set)
    pt = [struct.unpack_from('<I', d, fpt + 4*i)[0] for i in range(npages + 1)]
    for pg in range(npages):
        p = frt + pt[pg]; end = frt + pt[pg+1]
        while p < end:
            src, fl = d[p], d[p+1]; p += 2
            if src & 0x20: cnt = d[p]; p += 1
            else: cnt = 0; p += 2
            t = fl & 3
            def num():
                nonlocal p
                if fl & 0x40: v = struct.unpack_from('<H', d, p)[0]; p += 2
                else: v = d[p]; p += 1
                return v
            if t == 0:
                num(); p += 0 if (src & 0xf) == 2 else (4 if fl & 0x10 else 2)
            elif t in (1, 2):
                m = num()
                if t == 1:
                    if fl & 0x80: v = d[p]; p += 1
                    elif fl & 0x10: v = struct.unpack_from('<I', d, p)[0]; p += 4
                    else: v = struct.unpack_from('<H', d, p)[0]; p += 2
                    res[mods[m-1]].add(v)
                else:
                    w = 4 if fl & 0x10 else 2
                    off = struct.unpack_from('<I' if w == 4 else '<H', d, p)[0]; p += w
                    q = ipt + off; n = d[q]; res[mods[m-1]].add(d[q+1:q+1+n].decode())
            else:
                num(); p += 4 if fl & 0x10 else 2
            if fl & 4: p += 4 if fl & 0x20 else 2
            if src & 0x20: p += 2 * cnt
    return mods, res

for f in sys.argv[1:]:
    mods, res = imports(f); print('==', f)
    for m in mods: print('  %-9s' % m, ' '.join(map(str, sorted(res[m], key=str))))
```

## Turning ordinals into names
Open Watcom's `h/os2/bseord.h` maps the 32-bit DOSCALLS ordinals (`ORD_DOS32…`). For 16-bit ordinals, read the IMPDEF records in `lib286/os2/os2.lib`; see `openwatcom-cross.md`.

## Caveats
- **This lists what the fixups use.** An import that's declared but never fixed up won't appear. Modules loaded at run time with `DosLoadModule` and `DosQueryProcAddr` never appear.
- **EXEPACK-compressed pages don't affect it:** fixups are stored separately from page data.
