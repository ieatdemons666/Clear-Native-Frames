larp v1.1.6 - Community Enhanced Fork (GPL-3.0-or-later)
=========================================================

COMPLETE PACKAGE - everything needed is in this folder.
No separate base/CNF package download is required.

This package contains NO game files. You need your own copy of the game
(the folder containing game_scarlett_master.exe).

HOW TO RUN (Windows)
--------------------
1. Extract this ZIP anywhere. You get a "Larp" folder.
2. Run  configure.cmd  once and point it at your game folder
   (the one with game_scarlett_master.exe). It writes game-dir.txt.
3. Run  series-x.cmd  (Xbox Series X) or  series-s.cmd  (Series S,
   recommended for 6-12 GB VRAM cards).
4. First launch compiles shaders - loads are slow the first time.
   cache\ is created here automatically.

CONTROLS
--------
- F9  performance panel,  F10  settings menu,  F7  first-person view
- Keyboard + mouse work out of the box (Raw Input). Custom keys:
  copy controls.example.ini to controls.ini and edit it.
- Optional direct 1:1 mouse camera: set LARP_MOUSE_CAMERA=direct
  (see docs/environment-variables.md in the source repo).
- World map supports mouse: click = waypoint, drag = pan, wheel = zoom.

WHATS NEW IN v1.1.6
-------------------
- Binoculars-scene hang fixed; D3D12 title-buffer copy sync fixed
- Frame generation now excludes the UI/HUD (DLSS-G + FSR), LARP_FG_HUDLESS=0 to opt out
- MVFG: new motion-vector frame generator for any GPU (F10 -> Frame generator)
- Opt-in NVAPI CPU-Visible VRAM (LARP_CVV) for Turing / Win10 NVIDIA cards
- Direct 1:1 mouse camera (opt-in), mouse on the world map, first-person view (F7)
- LARP_HOST_NAME for mods that check the host program name
- Spanish (Espana) and Portugues (Brasil) UI languages (9 languages total)

UPDATING FROM AN OLDER PACKAGE
------------------------------
Extract into a NEW folder, then copy over: data\  cache\  game-dir.txt
(and controls.ini / options.ini values you changed).

SUPPORT
-------
GitHub:   https://github.com/gamingwithhomie/larp
Codeberg: https://codeberg.org/gamingwithhomie/larp  (mirror, same files)
Fluxer:   https://fluxer.gg/AIsq2bg7
Bug report: run  bin\larp.exe zip-logs  and attach the ZIP from logs\.



