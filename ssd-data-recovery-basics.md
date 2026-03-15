# Recover data from a failing SSD (safe first steps)

**Time:** 20–40 minutes  
**Skill:** Intermediate  
**Tools:** External SATA/USB adapter or NVMe enclosure, backup drive, Ventilation/fan, laptop/desktop

## Do this first
- Stop writing to the drive immediately.
- If the drive is hot, cool it with a desk fan for 10 minutes.

## Steps
1. Connect the failing SSD via a USB/SATA adapter or NVMe enclosure.
2. Check SMART stats (CrystalDiskInfo/macOS Drive Utility). Note reallocated or pending sectors.
3. Start a block-level image to another drive using `ddrescue` or a GUI equivalent; choose “no trimming.”
4. If the copy slows/stalls, pause to cool the drive; resume with the same log file.
5. After imaging, mount the image read-only and copy important folders first.
6. Run file-system repairs on the image, not on the failing SSD.
7. Retire the original drive after recovery.

## Tips
- Avoid CHKDSK/FSCK on the failing disk—it can accelerate failure.
- NVMe drives that throttle benefit from a small heatsink or external fan during imaging.
- Keep a fresh backup of the recovered data on a second disk.
