# GMAC

**GTA VI on Apple Silicon Macs.** GMAC runs the Xbox Series build of Grand Theft Auto VI on an M-series Mac, from a copy of the game you own, through Wine, Apple's D3DMetal and Rosetta 2.

> [!IMPORTANT]
> **GMAC is not fully playable yet.** No game files are included here, now or ever. You need your own copy of the game.

## Where it stands (2 December 2026)

Tested on a **MacBook with an M5 and 16 GB of memory**.

| Stage | Status |
| --- | --- |
| Boot, first-run screens, intro video with sound | works, 45–60 fps |
| Rockstar logo, intro art, legal and settings screens | works, rendered correctly |
| Story-mode loading screen | works, steady 60 fps |
| Story intro (`FBK_STRY000_INTRO`) | streams in, dialogue plays |
| Story mode | **Full 3D world running at 15–20 FPS** |
| Picture quality | Full graphics, including lighting, shadows, sky, characters, dialogue and HUD |
| Loading screens | **60 FPS** |
| Cutscenes | **Up to 30 FPS** |
| Gameplay | World successfully renders; further performance and stability improvements ongoing |

### Latest findings

- **Major performance improvement.** The 3D world now runs at approximately 15–20 FPS, a substantial improvement over earlier builds.
- **Loading performance.** Loading screens consistently reach approximately 60 FPS.
- **Cutscene performance.** Cutscenes can reach up to 30 FPS.
- **Graphics fully running.** Lighting, cascade shadows, shadow masks, local exposure, indirect light and prop and tree culling are working.
- **Memory optimisations.** GPU memory management, reduced copying and CPU/GPU overlap have helped significantly improve performance on the 16 GB Mac.
- **Continued development.** Work is ongoing to improve world FPS, reduce overhead and increase stability.

## Target

1. Smooth opening title cards and cutscenes.
2. Consistent 30 FPS in the 3D world.
3. In the long run, 50 FPS in the world.
4. A setup a Mac owner can run in a few commands.

## How it works

The game's Xbox code is x86-64, like a Windows program, so a loader maps it and stands in for the console:

- **Rosetta 2** runs the x86-64 code.
- **Wine** provides Windows.
- **D3DMetal**, from Apple's Game Porting Toolkit, turns Direct3D 12 into Metal.
- The console's GPU shaders are recompiled to DXIL, ahead of time and natively on the Mac.

## Legal

GMAC contains no game code, assets or keys. Grand Theft Auto VI is a trademark of Take-Two Interactive and Rockstar Games; this project is not affiliated with or endorsed by them.
