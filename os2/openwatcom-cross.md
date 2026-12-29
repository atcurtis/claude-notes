# Building OS/2 programs with Open Watcom v2 from a FreeBSD host

## Toolchain
- **Open Watcom v2 builds with `binl64` (Linux x86-64) host tools.** They run on FreeBSD through the Linux compatibility layer (linuxulator). **Observed** on FreeBSD 14.
- **Environment:**
  - `WATCOM=$HOME/opt/openwatcom`
  - `PATH=$WATCOM/binl64:$PATH`
  - `INCLUDE=$WATCOM/h:$WATCOM/h/os2` (the OS/2 headers)
  - `EDPATH=$WATCOM/eddat`

## wlink directives that matter for LX
- **The system line.** `system os2v2_dll initinstance terminstance` builds a 32-bit OS/2 DLL with per-process initialisation and termination. `system os2v2` builds an EXE.
- **`option internalrelocs` keeps internal fixups,** so the module can be loaded at an address other than its base. An EXE drops them by default, which means it can only load at its link address.
- **Exports at fixed ordinals:** `export Name.123 resident`, or `export NAME.12=InternalSymbol resident` to export under a different name.

## Mapping ordinals to API names
- **32-bit DOSCALLS:** `h/os2/bseord.h` defines `ORD_DOS32<NAME> <ordinal>`. The same header has `ORD_WIN32…` for PMWIN. **Documented.**
- **16-bit APIs:** read the IMPDEF records in the import libraries under `lib286/os2/` (`os2.lib`). In each OMF COMENT record with class 0xA0 and subtype 0x01, an ordinal flag byte is followed by the length-prefixed internal name and module name, and then a u16 ordinal if the flag is set. **Observed.** Scan them like this:
  ```python
  d = open(lib, 'rb').read(); i = 0
  while (i := d.find(b'\xa0\x01', i)) >= 0:
      fl = d[i+2]; p = i + 3
      n = d[p]; name = d[p+1:p+1+n]; p += 1 + n
      n = d[p]; mod = d[p+1:p+1+n]; p += 1 + n
      if fl == 1: print(mod.decode(), d[p] | d[p+1] << 8, name.decode())
      i += 2
  ```
