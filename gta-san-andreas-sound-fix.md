# How to fix GTA San Andreas Sound not working

**Time:** ~9 minutes  
**Skill:** Beginner  
**Video:** https://www.youtube.com/watch?v=Dl_AD0-DsoM

## Steps
1. In Audio settings, set “Hardware Mixing” to off and reduce audio quality one step; restart the game.
2. Delete `gta_sa.set` in `Documents\GTA San Andreas User Files` to reset audio config; relaunch.
3. If using Realtek: open Realtek Audio Console > set output to 48 kHz stereo; disable enhancements.
4. Install or re-install OpenAL (oalinst.exe) from the game’s installer/media.
5. Run the game in compatibility mode (Win XP SP3) and “Run as administrator”.
6. If on Windows 10/11, right-click `gta_sa.exe` > Properties > Compatibility > disable fullscreen optimizations.
7. For mods: temporarily remove CLEO/ASI plugins to check if a mod breaks audio.

## Checks
- Music and SFX play after intro; no silent radio or footsteps.
- No popping/crackling; if present, set game audio to 16-bit 44.1 kHz.
- Audio remains after loading a saved game.
