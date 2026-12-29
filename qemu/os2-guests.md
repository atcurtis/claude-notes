# Running OS/2 under QEMU

Notes from OS/2 Warp 4 and Warp Server for e-business (WSeB) guests. **Observed** unless a point says otherwise.

## Networking
- **`-nic user,model=pcnet` works out of the box.** OS/2 has an AMD PCnet driver, and QEMU's PCnet emulation does bus-master DMA, which makes it fast enough to be pleasant. Use `hostfwd` for telnet and FTP.

## A Zip drive for moving files in and out
- **Configuration:** an LSI 53C810 SCSI controller with a removable SCSI disk:
  ```
  -drive if=none,id=zipdisk,file=zip100.img,format=raw
  -device lsi53c810,id=scsi0
  -device scsi-hd,bus=scsi0.0,drive=zipdisk,removable=on,vendor="IOMEGA",product="ZIP 100"
  ```
  The LSI 53C895A did **not** work.
- **The OS/2 driver** is `SYM8XX.ADD`, from the WSeB CD, loaded with `BASEDEV=SYM8XX.ADD`. The disk is a FAT16 "superfloppy" with no partition table.
- **Exchanging files:**
  1. in OS/2, run `eject d:`;
  2. on the host, send QMP `eject -f zipdisk`;
  3. copy with mtools (`mcopy -i zip100.img`);
  4. send QMP `change zipdisk zip100.img raw` to reinsert it.

  Never write the image while the guest has it mounted.
- **Use 8.3 names,** and never touch `EA DATA. SF`, which holds the extended attributes. Carry long-named files inside a ZIP archive.
- **`savevm` snapshots need the Zip disk ejected.**

## Shutting down
- **Shut down properly:** run OS/2's `SHUTDOWN.EXE`, wait for it, then quit QEMU. Stopping QEMU too early can make HPFS run CHKDSK at the next boot.
