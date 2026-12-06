# Clear-Native-Frames
A compatibility layer for the 2026 open-world crime title on Xbox Scarlett builds, tuned for native NVIDIA GPU.
# Clear Native Frames (CNF)

An NVIDIA-focused compatibility layer fork for the 2026 open-world crime title (Xbox Scarlett build), tuned specifically for GPUs with **8 GB VRAM**.

> **Status: Experimental.** This is a research project, not a finished product. It is not affiliated with, endorsed by, or supported by any rights holder. You must own a legal copy of the game to use it.

---

## Table of Contents

- [What is this?](#what-is-this)
- [How it works](#how-it-works)
- [What CNF adds](#what-cnf-adds)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the game](#running-the-game)
- [In-game controls](#in-game-controls)
- [Troubleshooting](#troubleshooting)
- [Performance expectations](#performance-expectations)
- [Legal notice](#legal-notice)
- [Credits](#credits)

---

## What is this?

CNF (Clear Native Frames) is a fork of a community-made **compatibility layer** that translates the console build of the game into something a Windows PC can run. The console version was written for Xbox Series X|S hardware (RDNA2 GPU, unified memory, custom D3D12.X API). A PC has a different GPU architecture (NVIDIA, in this case), separate RAM and VRAM, and a different graphics API (standard D3D12).

The layer sits between the game's executable and your operating system. Every time the game calls a console-only function, the layer intercepts the call and translates it into an equivalent PC call. Every time the game uploads a shader, the layer translates it from RDNA2 machine code into something your NVIDIA GPU can execute.

This is a massive amount of translation work, and it is the reason the project runs at demonstration-level performance rather than as a fully playable game.

---

## How it works

The pipeline has several stages:

### 1. Loading the executable
The game's `.exe` is a Windows PE file, but it imports functions that only exist on Xbox (e.g., `XG*` kernel calls, `D3D12.X` device methods, custom memory management). The layer provides a **shim DLL** that exports all of these functions. When the game calls `XGMemoryAllocate`, the shim catches the call and forwards it to the layer's HLE (High-Level Emulation) runtime.

### 2. Translating shaders
The console GPU uses AMD RDNA2. Its shaders are compiled to **GFX10 machine code**. Your NVIDIA GPU cannot execute GFX10 directly — it needs DXIL (DirectX Intermediate Language) or native SASS. The layer's `victory-shader` crate:

- Parses GFX10 instruction streams.
- Lifts them into an intermediate representation (IR).
- Lowers the IR into DXIL, applying fixes for known incompatibilities.
- Hands the DXIL to your driver, which compiles it to native code.

This step is where most of the "blocky texture" bugs come from. If a shader's interpolants are written incorrectly, effects like smoke, fire, and blood render as opaque rectangles instead of soft shapes.

### 3. Translating graphics commands
The game submits D3D12.X commands. The layer's `victory-gpu` crate wraps the D3D12 device, swaps console-specific flags for PC equivalents, and translates resource barriers, descriptor heaps, and pipeline states.

### 4. Managing memory
The console has **unified memory** (one pool shared by CPU and GPU). A PC has **separate RAM and VRAM**. The layer has to:

- Mirror console allocations in the correct PC pool.
- Synchronize data between RAM and VRAM when the game expects shared memory.
- Evict stale textures and buffers to stay within your GPU's VRAM budget.
- Handle out-of-memory gracefully instead of crashing.

This is the single biggest source of instability on 8 GB cards. When the layer lets cached mips, retired buffers, or render targets pile up, VRAM fills, D3D12 allocation fails, and the GPU driver resets the device (`Device Removed`).

### 5. Caching pipelines and shaders
The game creates roughly **27,000 graphics pipelines** during a play session. Compiling them all at startup takes tens of minutes. The layer caches every translated shader and every created pipeline on disk, so subsequent launches skip the compilation step.

---

## What CNF adds

This fork builds on the upstream layer with a set of targeted fixes for **8 GB NVIDIA cards**:

| Area | Fix | Effect |
| :--- | :--- | :--- |
| Shader heap | Manual cap via NVIDIA Profile Inspector (`0x001abc0f` → 1 GB) | Prevents `Device Removed` crashes caused by shader heap exhaustion |
| VRAM leak | Capped mip cache (512 MB–1 GB) | VRAM usage stays below 11 GB after 20–30 min of play (upstream climbed past 15.5 GB) |
| VRAM leak | Raised `larp-reaper` thread priority | Retired RAM/VRAM buffers are freed immediately instead of starving in dense areas |
| VRAM usage | `LARP_ALIAS_SHARE=1` | Saves ~2 GB of render-target VRAM |
| Blocky effects | Ported `write_half` fix from the `darner` fork | Smoke, fire, blood, and muzzle flashes render with proper soft edges instead of opaque rectangles |
| Stability | `-NoFrameGenReady` flag | Prevents the layer from reserving 1.5–2 GB of VRAM for frame generation that you're not using |
| Stability | Series S profile (`-SeriesS`) | Uses 1280×720 internal render with DLSS upscaling, keeping VRAM under budget |

---

## Requirements

### Minimum

- **OS:** Windows 10 or 11 (64-bit, build 19041+)
- **CPU:** 6 cores / 12 threads, AVX2 support (Ryzen 5 3600, Intel i5-10400 or better)
- **GPU:** NVIDIA GTX 1660 Super / RTX 2060 or newer, **8 GB VRAM minimum**
- **RAM:** 16 GB (32 GB strongly recommended)
- **Storage:** SSD with ~10 GB free (for shader cache + page file)
- **Driver:** NVIDIA Game Ready Driver 545 or newer
- **Page file:** 32 GB or larger (Windows default is often too small)
- **BIOS:** Resizable BAR enabled (recommended)
- **Windows:** Hardware-Accelerated GPU Scheduling (HAGS) enabled

### Recommended

- **GPU:** RTX 4060 / RTX 5060 or better
- **RAM:** 32 GB
- **CPU:** Ryzen 5 5600 / Intel i5-12400 or better
- **BIOS:** Above 4G Decoding enabled
- **Windows:** Latest cumulative update

---

## Installation

### Step 1: Prepare your system

1. **Update GPU drivers.** Download the latest Game Ready Driver from NVIDIA.
2. **Enable Resizable BAR.** Enter BIOS, disable CSM, enable Above 4G Decoding and Resizable BAR. Save and reboot.
3. **Enable HAGS.** Settings → System → Display → Graphics → Change default graphics settings → turn on Hardware-Accelerated GPU Scheduling. Reboot.
4. **Increase page file.** `Win+R` → `sysdm.cpl` → Advanced → Performance Settings → Advanced → Virtual Memory Change. Uncheck "Automatically manage", set initial and maximum to at least 32768 MB on an SSD. Reboot.

### Step 2: Set the shader heap cap

This is required on 8 GB cards. Without it, the game will crash with `Device Removed` shortly after loading.

1. Download [NVIDIA Profile Inspector](https://github.com/Orbmu2k/nvidiaProfileInspector/releases).
2. Run `nvidiaProfileInspector.exe`.
3. Top-left: click **Create New Profile**, name it `cnf`.
4. Right of the search bar: click the sort/filter icon (three bars), tick all boxes.
5. Search for `0x001abc0f`. Change its value from `0x00000000` to `0x40000000` (1 GB) — or `0x80000000` (2 GB) if you have ≥12 GB VRAM.
6. Top bar: click **Add Application to Current Profile**, browse to your `victory.exe` (and optionally `game_scarlett_master.exe`).
7. Top-right: click **Apply changes**. Close the inspector.

### Step 3: Install the layer

1. Download the latest release from [Releases](../../releases). You get a `victory.exe` and a `scripts/` folder.
2. Place `victory.exe` and `scripts/` in a folder of your choice — for example `C:\CNF\`.
3. Create `C:\CNF\victory.toml` with the path to your game folder:

   ```toml
   [game]
   dir = "C:\\Games\\YourGameFolder"
   ```

### Step 4: Build the shader cache (first run)

The first launch will compile ~27,000 shaders and pipelines. This takes 20–40 minutes depending on CPU. Run:

```powershell
.\victory.exe translate --cache --pipelines "C:\Games\YourGameFolder\shaders.rpf"
```

Do **not** close the window. The cache is written to `%LOCALAPPDATA%\victory\cache-pareto`. After it finishes, subsequent launches skip this step.

### Step 5: Launch

```powershell
.\scripts\play-nvidia.ps1 -Exe 'C:\Games\YourGameFolder\game_scarlett_master.exe' -SeriesS -NoFrameGenReady
```

`-SeriesS` uses the Series S profile (1280×720 internal, DLSS upscale). `-NoFrameGenReady` prevents the layer from reserving VRAM for frame generation.

---

## Configuration

### `options.ini` (game-side graphics)

Located in your game folder. Recommended values for 8 GB:

```ini
[picture]
texture_detail = 1 level down
upscaler = dlss
upscaler_mode = performance
frame_generation = off
motion_blur = off
reflex = boost

[untested]
shadow_soft_shadows = low
hair_gpu_memory_budget = low
lod_scale = 0.75
```

### Environment variables (fork-side tuning)

Set these before launching in PowerShell:

| Variable | Value | Purpose |
| :--- | :--- | :--- |
| `LARP_ALIAS_SHARE` | `1` | Saves ~2 GB VRAM on render targets |
| `LARP_TEXTURE_DETAIL` | `1 level down` | Reduces texture memory (same as `options.ini`) |
| `LARP_STREAM_BUDGET` | `2500` | Caps texture streaming budget (MB) |

Example:

```powershell
$env:LARP_ALIAS_SHARE = '1'
$env:LARP_STREAM_BUDGET = '2500'
.\scripts\play-nvidia.ps1 -Exe '...' -SeriesS -NoFrameGenReady
```

---

## Running the game

### First launch

- Expect heavy hitching for the first ~30 seconds of each new scene. This is shader compilation happening on demand. It is normal.
- Expect low FPS in the open world (single digits to low teens on 8 GB cards).
- Watch the F3 overlay to monitor VRAM. If it approaches 7.5 GB, you're about to crash — exit and reduce `texture_detail` further.

### Subsequent launches

- Shader cache is reused. Launches should be 30–60 seconds.
- If you change driver version or update the fork, the cache is invalidated and recompiles. This is expected.

### Exiting

- Quit via the game's menu. Do **not** kill the process — the layer needs to write the save file and flush the cache.

---

## In-game controls

| Key | Action |
| :--- | :--- |
| **F1** | Open settings menu |
| **F3** | Toggle performance overlay (FPS, frame time, VRAM, RAM) |
| **F9** | Toggle texture/VRAM detail panel |
| **F10** | Open `options.ini` editor (writes changes immediately) |

The F10 menu lets you change graphics settings on the fly without restarting. All changes save to `options.ini`.

---

## Troubleshooting

### `Device Removed` / `DXGI_ERROR_DEVICE_REMOVED`

VRAM exhaustion or shader heap overflow. Check:
- NVIDIA Profile Inspector: is `0x001abc0f` set to `0x40000000`?
- Is `-SeriesS` and `-NoFrameGenReady` passed?
- `texture_detail` set to `1 level down` or lower?

### `not an option: game_dir`

Your `options.ini` contains an unsupported key. Remove `game_dir` — the path goes in `victory.toml`, not `options.ini`.

### Black screen on launch

- Frame generation is on without DLSS. Set `frame_generation = off`.
- Shader heap cap is not applied. Re-check Profile Inspector.
- Try `-SeriesS` if you used `-SeriesX`.

### Long stalls while driving

- Texture streaming is struggling. Lower `stream_budget` to `1500`–`2000`.
- Enable `LARP_ALIAS_SHARE=1`.
- Ensure the game is on an SSD, not HDD.

### Blocky smoke, fire, or blood

You're using an upstream build without the `write_half` fix. This fork includes it — make sure you're running this fork's `victory.exe`, not another fork's.

### Script execution is disabled

PowerShell blocks `.ps1` scripts by default. Either:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\play-nvidia.ps1 ...
```

Or permanently for your user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

## Performance expectations

**This is not a playable game.** It is a technical demonstration.

On an RTX 4060 Ti 8 GB with the Series S profile, the upstream project reported:
- **19.3 FPS average** in the open world
- **11–13 FPS** in the densest city areas
- **5.8 GB VRAM** typical, **7.0 GB** peak

With this fork's VRAM fixes, expect similar or slightly better numbers, and **far fewer crashes**. Your RTX 5060 will land in a similar range.

Do not expect smooth 60 FPS. Do not expect a finished product. Expect to see the game running, slowly, with visual compromises.

---

## Legal notice

- **No game assets are included.** You must own a legal copy of the game.
- **This project is unaffiliated** with the game's developer and publisher. All names, characters, and trademarks belong to their respective owners.
- **Do not redistribute** game files, `.rpf` archives, or extracted assets. Doing so violates copyright law.
- **Do not use this for piracy.** The layer only works with a legitimate copy of the game.
- **No warranty.** The software is provided "as is". Bugs, crashes, and data loss are possible.

---

## Credits

- **Original `VIctory` project** — the foundation.
- **`darner` fork** — the `write_half` fix for packed pixel-shader interpolants.
- **Community testers** — everyone who reported VRAM leaks, blocky effects, and shader heap crashes.
- **`larp` / `cnf` upstream** — the current codebase.

If you find this useful, consider contributing your own findings. Every fix helps the next person.
