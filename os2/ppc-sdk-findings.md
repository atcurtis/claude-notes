# Findings from IBM's OS/2 for PowerPC toolkit headers

Everything here is from the OS/2 PowerPC SDK (the 1995–96 Developer's Toolkit for OS/2 Warp, PowerPC Edition): its `H/` headers and README (**documented**).

- **`EXE386.H` ships in the PowerPC toolkit and defines `E32BEBO` (big-endian byte order),** so the LX header could describe big-endian modules. Its only CPU-type values are `E32CPU286/386/486`, with no PowerPC value.
- **`BSEDOS.H` defines `DosQueryAppType` flags above 0xFFFF:**
  - `FAPPTYP_MODULE_ELF 0x00010000` (an ELF-format module);
  - `FAPPTYP_PN 0x00040000` (a "PNS module");
  - the README says "Bit 16 & 17 for ELF executable not implemented", which suggests 0x00020000 was ELF-related too.
- **OS/2 for PowerPC ran ELF-based executables.** The toolkit's MultiRes notes still mention "LX format resources", which fits recollections that LX was considered for the final release.
- **`LIBOS2.LIB`** (an `ar` archive) has members `doscalls.pub`, `pmwin.pub` and `os2char.pub`. **`DosQuerySysInfo` lives in DOSCALLS** on PowerPC as on Intel. The library imports from just three DLLs: DOSCALLS, PMWIN and OS2CHAR.
