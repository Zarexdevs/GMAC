# GMAC

**GTA VI on Apple Silicon Macs.** GMAC runs the Xbox Series build of Grand Theft Auto VI on an M-series Mac, from a copy of the game you own, through Wine, Apple's D3DMetal and Rosetta 2.

> [!IMPORTANT]
> **GMAC is not fully playable yet.** No game files are included here, now or ever. You need your own copy of the game.

## Where GMAC is going: a fully native port — a world first (6 December 2026)

The Wine stack above is today's road. It is not the destination. Every layer of it — Rosetta translating every instruction, Wine standing in for Windows one server round-trip at a time, D3DMetal re-recording thousands of draws per frame — was measured, and the measurement is unforgiving: the GPU sits idle most of every frame because the CPU cannot feed it through those layers. Tuning them is nearly exhausted. So GMAC is removing them. All of them.

**GMAC is building the first native port of the title, ever.** Not an emulator, not a translation layer — the game's own machine code, recompiled ahead of time into Apple Silicon machine code:

```
game_scarlett_master.exe (x86-64, 299,257 functions)
      -> static recompiler (x86-64 -> C, exact function boundaries)
      -> clang -arch arm64
      -> the title's logic as native ARM64 machine code
      -> a native macOS runtime: threads, memory, the 587 system imports
      -> GPU work straight to Metal
```

Where it stands, honestly, six days in:

- **99.99% of the title's 299,257 functions recompile.** The remaining 42 use rare instructions.
- **Correctness is proven, not hoped for**: each recompiled function is run against the original x86-64 code on identical inputs, and every register and every reachable byte of memory is hashed and compared. 97.7% bit-exact today; the remainder are known rcp/rsqrt precision corner cases.
- **The recompiled game already boots as native ARM64 code** — no Rosetta, no Wine — starting its own threads, initialising its input and storage systems and opening its data files. Progress is measured one unimplemented import at a time, and the list shrinks daily.
- There is no picture yet. The GPU backend — Direct3D 12 to Metal, shaders included, zero-copy on unified memory — is the largest remaining piece, alongside memory-ordering correctness and the system's exception machinery.

Nobody has ever done this for this game. There is no PC build and no source access; the only road to a port is through the machine code, and this project is on it. When the remaining pieces land, the result is not a compatibility layer — it is the game compiled for the Mac, in the same sense as the static-recompilation ports of Zelda: Ocarina of Time and Sonic Unleashed, except that no title anywhere near this size has ever been recompiled before.

The Wine build remains the playable-today track and keeps improving in parallel. Everything claimed in this section is backed by a test or a measurement; nothing here is vibes.

---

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
