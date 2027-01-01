# Blood II: The Chosen and The Nightmare Levels on Windows 11

Fixes, a launcher and an optional cheat module that make the GOG release of *Blood II: The Chosen + Expansion* (version 2.1) run on Windows 11: any resolution, widescreen without stretching, all processor cores, direct start, multiplayer.

This project contains no game files. You need your own copy of the game from GOG. It is not affiliated with Monolith Productions, the rights holders or GOG.

## Download and install

1. Install the game from GOG.
2. Download `Blood2_Win11_Setup.exe` and `README.txt` from the [Releases](../../releases/latest) page.
3. Start the setup program and follow `README.txt`.

The setup program checks your GOG installation and either builds the Windows 11 version in a new folder or changes the installation itself, keeping every replaced file for a restore. The new-folder way needs no administrator rights. Nothing is installed in Windows.

The setup program is not signed, so Windows shows a warning when you start it. Choose "More info", then "Run anyway". The SHA-256 checksum of each release is listed in its release notes.

## What is fixed

| Problem in the original | Fix |
|---|---|
| Crash at resolutions higher than 1000 lines | Scanline lists enlarged to 4320 lines |
| Only 2 GB of address space | Large Address Aware |
| Start only with a long list of arguments | The program reads `<name>.arg` itself |
| The game minimizes itself while starting | Window ghosting disabled |
| Mouse clicks land on another monitor | Sign error in mouse centering corrected |
| Key bindings lost on non-English Windows | Language-independent key names |
| Window fixed at 320 x 200 without a frame | Free window size and position |
| Widescreen is stretched | Horizontal view angle follows the picture shape |
| Tied to one processor core by a system-wide database | The game sets its cores itself |
| Occasional crash at exit on several cores | Music libraries are unloaded by Windows at the end |
| No start without the Windows feature "DirectPlay" ("ordinal 4 not found") | DirectPlay is loaded only when a DirectPlay connection is used |
| Sporadic crashes while loading a level or closing the game | Reference counts in the music libraries made safe for several cores |
| VSync switch without effect, fog switch lost after the first level | Two renderer fixes |
| Full-screen color tint drawn with two undefined values | The values are set |
| Distant characters are simplified | Full detail at any distance (can be turned off) |

## What you get

- The fixed game programs, built from your own files
- dgVoodoo 2.87.8 by Dege ([dege.freeweb.hu/dgVoodoo2](https://dege.freeweb.hu/dgVoodoo2/)): its two libraries `DDraw.dll` and `D3DImm.dll`, unmodified, with a settings file for this game. Some virus scanners report them by mistake
- A launcher with all settings for display, graphics, audio and controls, a safe mode and a support page
- Optional 2×2 supersampling for capable graphics cards
- Optional: a Cheats & Gameplay module with an in-game menu (F10). It is off until you turn it on, and it does nothing in multiplayer

## State of testing

Tested on one Windows 11 PC with the English GOG release 2.1: all 71 levels of both games load, regression tests pass, and the cheat module's functions are tested one by one in both games. The setup program is tested on copies of a fresh GOG Galaxy installation, not yet on an installation under Program Files or together with GOG Galaxy. Not tested yet: a PC without the Windows feature "DirectPlay", a second PC, other graphics cards, 4K, more than 60 Hz, other GOG builds, the CD and Steam versions.

## Thanks

Many thanks and warm greetings to Dege, the author of [dgVoodoo 2](https://dege.freeweb.hu/dgVoodoo2/). Without the years of work in dgVoodoo, Blood II would not look this good on a modern PC. Thank you!

The two dgVoodoo libraries are passed on unchanged and only for this game. For other games, get the complete original package from the author's site.

## License

MIT, see [LICENSE](LICENSE). This covers the setup program, the launcher and the documents of this project only, not the game and not dgVoodoo.
