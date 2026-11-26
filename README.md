# VIctory for AMD RDNA4 (RX 9060 XT / 9070 series), 22–28 fps in the open world

**Branch `rdna4-perf`** is a fork of [avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX), itself a fork of [VIctory](https://github.com/Marvisak/VIctory). It is tuned and measured on an **RX 9060 XT 16 GB + Ryzen 7 7800X3D**.

**⬇ Download the ready-to-run build: [rdna4-v1 release](https://github.com/mintymerry7-create/VIctory-7900XTX/releases/tag/rdna4-v1)** (Windows x64 zip: unzip, set your dump folder in `Play-RDNA4.cmd`, run).

> **No game files here.** You need your own dump of the game. Not affiliated with or endorsed by the game's developer or publisher.

## Results (RX 9060 XT 16 GB, driver 32.0.32029.2010, Windows 11)

| | real fps | shown with AMD frame generation |
|---|---|---|
| 26-minute free-roam session, median | **22.4** | **42** |
| best seconds | 27–28 | up to 62 |

Series S profile, FSR 4.1 (720p → 1080p), 1920×1080 window. No crash or device removal in the session.

Full report, with every measurement: **https://github.com/avatarmanz/VIctory-7900XTX/issues/345**

## What this fork adds

- **Host from cool_fox** (codec_d): AMD FSR 4.1 upscaling (`VICTORY_FFX_DIR`) and AMD frame generation (`VICTORY_FRAMEGEN=1`), on avatarmanz's shader translator (faces and skin render right).
- **AMD compiler crash fix** (`amdxc64.dll+0x861b9f` on RDNA4): compute shader `f16876929fa64f9f` is left out by default (`VICTORY_LEAVE_OUT`). A crash book (`VICTORY_CRASH_BOOK`) skips any pipeline that was compiling when the process died.
- **CPU-side speed-ups**, measured with `VICTORY_AB` in one run (ms per frame):
  - refresh helper threads stay awake between batches (`VICTORY_WIDE_SPIN`, 200 µs by default): **−3.3**
  - `VICTORY_STORE_BESIDE=1`: **−2.0**
  - build without the `diagnostics` feature: **−4.6**
  - smaller items: constant slots made under one heaps' lock (`VICTORY_SLOTS_ONCE`, `VICTORY_KEEP_SAME`), presized per-submission tables (`VICTORY_BATCH_ROOM`)
- **Experimental** (off or unchanged by default): `VICTORY_LANE_CORE=1` (a core to itself for the submitting thread), `VICTORY_HELPERS_HIGH`, `VICTORY_POOL_REST_MS` (reuse texture memory as soon as the card is done with it).

## Quick start

1. Build: install the pinned Rust toolchain and the MSVC C++ build tools with a Windows SDK, then run `cargo build --release --locked -p victory`.
2. Get AMD's signed FidelityFX DLLs (the `signedbin` folder of the FidelityFX SDK release on GPUOpen) and point `VICTORY_FFX_DIR` at that folder.
3. Set these variables, then run `target\release\victory.exe run --console series-s <dump>\game_scarlett_master.exe --execute`:

```bat
set VICTORY_AMBIENT_AIR=1.5
set VICTORY_TEXTURE_NO_WAIT=1
set VICTORY_RELAY=2
set VICTORY_WIDE_BACK=1
set VICTORY_CARD_REHASH_RUNS=1
set VICTORY_JOIN_COPIES=1
set VICTORY_INDIRECT_WINDOW=1
set VICTORY_RELAY_COPY=1
set VICTORY_CARD_STEPS=2
set VICTORY_INDIRECT_BATCH=2
set VICTORY_MAP_THREADS=1
set VICTORY_CARD_AWAKE=1
set VICTORY_SHOW_AFTER=1
set VICTORY_AMBIENT=0.8
set VICTORY_THIN=1
set VICTORY_JOIN_PARTS=8
set VICTORY_UPLOAD_AHEAD=1
set VICTORY_LEVELS_ON_DEMAND=1
set VICTORY_CARD_BUFFERS_MIN_MB=1
set VICTORY_CARD_BUFFERS_MB=1024
set VICTORY_ACTIVATE_RAYS=1
set VICTORY_FFX_DIR=<folder with the signed FidelityFX DLLs>
set VICTORY_FRAMEGEN=1
set VICTORY_CARD_ROOM_FOR_TARGETS_MB=1500
set VICTORY_STORE_BESIDE=1
set VICTORY_GUARDS_SPIN=0
```

On a 16 GB card, **use Series S**. In Series X the card's memory fills up: 16–20 fps, and whole buildings render black.

## Known issues

- Some surfaces and patches turn black when the card is full (textures wait for room).
- Occasional stretched triangles and a thin line across the screen.
- Ray-traced reflections are missing (there is no BVH).

Reports and patches are welcome, especially from other RDNA4 cards. License: GPL-3.0, as upstream; commits keep their authors (codec_d, PastiiJay, avatarmanz and others).

---

# VIctory on an RX 7900 XTX

## Run the codec_d Windows build

Download and extract the Windows x64 ZIP from the [private releases](https://github.com/codec-d/cool_fox/releases/latest). Open PowerShell in the extracted folder and point the launcher at your own complete Xbox dump.

```powershell
$env:VICTORY_GAME_DIR = 'D:\Games\MyDump'
.\Play-VIctory.cmd pareto-residency
```

The launcher selects Series S and the RTX-tested residency settings. It builds its shader cache locally under `%LOCALAPPDATA%\VIctory\cache-pareto`. Set `VICTORY_CACHE_DIR` to reuse an existing cache outside the checkout. Windows x64, an AVX2 CPU, and a Direct3D 12 GPU with shader model 6.6 and mesh shader support are required.

To build from this checkout, install the pinned Rust toolchain and the MSVC C++ build tools with a Windows SDK, then run `cargo build --release --locked -p victory`. The same launcher finds `target\release\victory.exe`. The sections below describe the upstream AMD fork and its separate launcher.

A fork of [VIctory](https://github.com/Marvisak/VIctory), a compatibility layer
that runs an Xbox Series title natively on Windows from files the user supplies.

## The goal

**A stable 30 fps or more without ray tracing, then as high a frame rate and as
low frame times as the PC allows**, on an AMD RX 7900 XTX first and on PCs with
32 GB (later 16 GB) of RAM.

The way there is **porting, not emulating**: patching the title's renderer so it
behaves the way a PC renderer does, rather than having the layer watch and copy
the console's shared memory every frame. Shaders are translated ahead of time
into a versioned store that is kept between builds. Ray tracing stays optional
and off by default. The picture comes after the frame rate: texture pop-in and
lighting that is too bright or too dark when walking indoors are next in line.

**This repository contains no game files, code or assets.** You need your own
copy of the game. It is not affiliated with or endorsed by the game's developer
or publisher.

## Where it stands (2026-11-26)

Tested on one machine only: Windows 11, Intel i9-12900K, 64 GB RAM, Radeon
RX 7900 XTX, the Series X profile, ray tracing off.

| | |
|---|---|
| City street, renderer patches 1+2 on | about 53 ms a frame (about 19 fps) |
| Same scene before the patches | 57-75 ms (13-17 fps) |
| Shaders the title uses that translate | all of them (25,790 of 25,985; the rest are unused geometry shaders) |
| Memory | about 35 GB of private memory: **64 GB of RAM recommended** for now |

It started at 280 ms a frame in the same scenes three days earlier.

### Renderer patches (off by default while they are tested)

| Switch | What it does |
|---|---|
| `VICTORY_PORT_CONSTANTS=1` | The title's 174 MB constants heap is read by the card where the title writes it: no uploads, no fills |
| `VICTORY_PORT_DESCRIPTORS=1` | The title's descriptor-table stores are patched (byte-checked) to report the slots they write, instead of a scan of ~600,000 slots a frame |

What is known to be wrong:

- Trees, signs and far objects flicker in the distance in some places.
- Lighting is too bright or too dark after walking indoors, until the title has
  run for a while; rooms with little direct light are too dark without `-RayTracing`.
- Textures of what just came into view appear late while the title streams.
- The first run of a new build stutters while the driver makes pipelines
  (`victory warm` makes them ahead).
- Recording a frame in the world makes the title's own watchdog end it.

## How to run it

You need Windows 10/11 x64, a CPU with AVX2, a Direct3D 12 GPU with shader
model 6.6 and mesh shaders, Rust (the toolchain is pinned), the MSVC build
tools, and your own dump of the title.

```powershell
git clone https://github.com/avatarmanz/VIctory-7900XTX
cd VIctory-7900XTX
copy victory.example.toml victory.toml      # then set your paths, outside this folder
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path of your copy's executable>
```

`scripts\play.ps1 -Safe` leaves out the newest, faster ways; try it first when
something is wrong. `-RayTracing` turns the title's ray-traced indirect light on.

Before the first run, ahead of time (both can be stopped and go on later):

```powershell
target\diag\victory.exe shaders <the shader archives>   # every shader translated, minutes
target\diag\victory.exe warm --used                     # pipelines earlier runs drew with, for a new driver or build
```

Commands, debugging switches and upstream's own description:
[docs/README-fxceless.md](docs/README-fxceless.md). Every `VICTORY_...` switch is
described in a comment where it is read.

## What is different here

In short; the reasons and the measurements are in [docs/findings.md](docs/findings.md).

- **List calls are written down, not carried out, on the title's threads**
  (`VICTORY_THIN`): eight threads of ours translate them.
- **Submissions are prepared by a thread of ours and joined**
  (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`), with what can be spread over
  threads spread: refreshes, compares (AVX2), descriptor records, landings.
- **What shaders wrote comes back beside the write guards**, by the dwords that
  changed, on a thread of its own (`VICTORY_RELAY`, `VICTORY_LAND`).
- **Buffer fills that need bytes still on the card are done on the card**
  (`VICTORY_CARD_STEPS`) instead of waiting for it.
- **The title's writes are caught more cheaply**: one view opened at a fault,
  blocks that rest, places in the title's code that look before they write.
- **Textures go up on a copy queue of their own** and a slot shows one only after
  its upload ran, which also ended a device loss that came every 15 minutes or so.
- **Boats float**: textures that shaders write and the title's CPU reads go back
  to title memory (from fxceless and Geckomacabre, on by default here).
- **Frame record and replay** with per-pass times and shader variants compared
  turn by turn ([docs/replay.md](docs/replay.md)).

## Credits

This is a tree of other people's work with more on top. The history is kept, and
commits taken from elsewhere name the commit and its author.

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the loader, the runtime services, the Direct3D 12 back end and
  the shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: the fork
  this one started from, and the people whose pull requests it carries.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes,
  cube gradients, sparse textures.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  the ambient light idea, pipeline workers, and work by romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: the guard over
  every view of a page (with Spexivus, joroyt and tightfall), and Joshua Odom's
  reads into title memory.
- **Geckomacabre** and **cxy0072019-sketch**: the texture read-back.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was read for how the same
  title behaves under another layer; no code of it is here.
- This fork's changes were made with [Claude Code](https://claude.com/claude-code).

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE); the one file that is not
covered is named in [docs/asset-policy.md](docs/asset-policy.md).
