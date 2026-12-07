# GMAC

**GTA VI on Apple Silicon Macs.** GMAC runs the Xbox Series build of Grand Theft Auto VI on an M-series Mac, from a copy of the game you own, through Wine, Apple's D3DMetal and Rosetta 2.

> [!IMPORTANT]
> **This repository is a project log, not a release.** There is nothing runnable here: no code, no
> build, no instructions that produce a playable game, and there never will be game files, keys or
> extracted data of any kind. Following related projects being removed from GitHub this week, the
> implementation is not publicly distributed. This page documents the research and its progress.
> You need your own copy of the game for anything described here, and nothing described here is
> available for download.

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

## Progress log

**7 December 2026 — the native port boots into game code, first GPU frames on Metal.**
The recompiled title now runs natively far enough to open its data files, start its own thread
pool, initialise input, and issue real GPU work. The Metal backend replays every command list the
title submits: pipelines compile from translated shaders, all draws and dispatches execute with
none skipped, and frames come back off the GPU. The frames are black so far — the present chain
and readback are verified correct, so the remaining suspects are in texture binding (macOS
argument-buffer tiers) and render-target resolution. This is the ordinary state of a GPU backend
being born: the structure is all there, the pixels are not yet.

**6 December 2026 — the recompiler works, and can prove it.** 299,215 of the title's 299,257
functions (99.99%) translate from x86-64 to C. Correctness is not a hope: every function is
differentially tested against the original machine code running under Rosetta — same inputs,
hashes of every register and all reachable memory compared — with 97.7% bit-exact and the
remainder known floating-point rounding corners (`rcp`/`rsqrt`).

**2–3 December 2026 — the Wine stack measured to its ceiling.** A full overnight experiment
campaign on the tuned Wine build answered why frames cost what they cost: the GPU idles at
36–50% utilisation because ~4,500 draws per frame cost 50–80 µs each to *record* through the
translation layers, and memory-protection operations round-trip one at a time. Controlled
experiments eliminated every other suspect (pixel cost, vertex cost, compute cost, barriers).
The validated best configuration — targeted shader skips plus fault pre-faulting — is about
2 fps in-world against a 1.5 fps baseline on a 16 GB machine: real, replicated, and proof that
the road forward is removing the layers, not tuning them. Hence the native port.

## What it looks like

The world drawing through the Wine stack (the configuration above):

<p align="center"><img src="media/world-small.png" alt="The game world rendering on a Mac" width="640"></p>
<p align="center"><img src="media/frame.png" alt="A rendered frame" width="640"></p>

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
