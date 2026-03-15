# Windows 10/11 | Fix common errors fast

**Time:** ~9 minutes  
**Skill:** Beginner  
**Video:** https://www.youtube.com/watch?v=Dl_AD0-DsoM

## Steps
1. Run Windows Update troubleshooter (`ms-settings:troubleshoot`).
2. In PowerShell (Admin): `sfc /scannow`, then `DISM /Online /Cleanup-Image /RestoreHealth`.
3. Check Device Manager for driver issues; right-click > Update or roll back last driver.
4. Clear temp + update caches: `cleanmgr /sageset:1`, then `cleanmgr /sagerun:1`.
5. Disable startup bloat: Task Manager > Startup > disable non-essential.
6. Reset Windows Update components: stop services, rename `SoftwareDistribution` and `Catroot2`, restart services.
7. Reboot and rerun Windows Update.

## Checks
- No red X devices in Device Manager.
- Windows Update completes without 0x8/0xC errors.
- Startup time improves; Event Viewer shows fewer critical errors.
