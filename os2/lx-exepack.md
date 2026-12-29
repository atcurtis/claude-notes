# OS/2 LX page compression (EXEPACK)

## The page types (object page table flags)
- **The values** come from IBM's *16/32-bit OMF and LX Module Format* (Revision 10, 1996). **Documented.**

  | Value | Page type |
  |---|---|
  | 0 | legal physical page |
  | 1 | iterated data, known as EXEPACK1 |
  | 2 | invalid |
  | 3 | zero-filled |
  | 4 | range of pages |
  | 5 | compressed, known as EXEPACK2 |

- **Value 4 is already taken,** so a new compression type can't use it.

## Sources for EXEPACK2
- **A. Wynn and J. Wu, "The Effect of Compression on Performance in a Demand Paging System",** *The Journal of Systems and Software* 50 (2000) 151–170. A copy is available from Jie Wu's publication page at Temple University: <https://cis.temple.edu/~wu/research/publications/Publication_files/The%20Effect%20of%20Compression%20on%20Performance%20in%20a%20Demand%20Paging%20System.pdf>. It describes the Exepack2 token format, which is LZ77-based with short and long string tokens, and the LINK386 changes.
- **How LINK386 chooses a page type.** Under `/EXEPACK:2` it emits the Exepack2 version of a page only if that is smaller than the iterated version and at least 512 bytes smaller than the plain one. Otherwise it emits the smaller of plain and iterated. **Documented** in the paper.
- **They anticipated the naming.** The paper says further types might mean "/EXEPACK:3, /EXEPACK:4, etc."

## Writing a decoder safely
These checks were found necessary when writing a decoder (**observed**; fuzzed with ASAN and UBSan over 3M inputs):
- **Before every input read,** check the bytes left (`len - p`).
- **Before every output write,** check the room left (`4096 - o`).
- **For iterated records,** compute `count * length` in 64 bits and compare it with the space left, because counts can multiply past the page.
- **For back-references,** require `1 <= dist <= o`, and copy byte by byte so that overlapping copies work.
- **Make sure every token advances the input,** including zero-length ones, so a crafted page can't loop forever.
- **A malformed page must fail the load cleanly.** It must never overrun the page or read past the page's data in the file.

## Validating a decoder
Pack known modules with lxLite on real OS/2 and compare each decoded page with the unpacked original.

## The paper's future-work points, still relevant
- **A page's fixup records aren't stored near the page,** so a fault costs a second read.
- **Decompression needed a wired bounce buffer per fault,** which hurt when memory was tight. Use a per-CPU or per-thread buffer, or decompress in place with a margin.
- **The paper measured only on a uniprocessor.** Results on SMP may differ.
