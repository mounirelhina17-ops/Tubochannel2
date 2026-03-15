# How to fix GTA San Andreas Mouse not working 100% Working

**Time:** ~8 minutes  
**Skill:** Beginner  
**Video:** https://www.youtube.com/watch?v=D41Nh4D8BkY

## Steps
1. Right-click `gta_sa.exe` > Properties > Compatibility: check "Run this program as administrator" and set to Windows XP SP3.
2. Disable DPI scaling: Compatibility > "Disable full-screen optimizations" and "Override high DPI scaling" (Application).
3. In `Documents\GTA San Andreas User Files`, delete `gta_sa.set` to reset mouse settings; the game will rebuild it.
4. For laptops with touchpads: disable pointer acceleration in Windows (Mouse Settings > Additional options > Pointer Options > uncheck Enhance pointer precision).
5. Force borderless window: add `-windowed -norestrictions -nomemrestrict` to the shortcut target; then set resolution inside the game.
6. If using a controller mod, temporarily remove dinput8.dll or cleo/ASI plugins to rule out conflicts.
7. Install SilentPatch (community fix) and ensure its mousefix option is enabled; place files in the game directory.

## Checks
- Cursor moves freely in menus and in-game; no lock to center.
- No sudden sensitivity spikes; camera rotates smoothly.
- Settings persist after restart; otherwise delete `gta_sa.set` and retry steps 1–3.
