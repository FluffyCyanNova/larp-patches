# larp-patches

Patches for **larp** (CNF-Larp, a fork of the VIctory compatibility layer).

## `cnflarp-890uhjwg-be5868be-streamline-dlssg-mfg-20261206.patch`

Applies to **[890uhjwg/CNF-Larp](https://git.gtahub.st/890uhjwg/CNF-Larp)** at commit `be5868be`.

### What it does

- **DLSS frame generation through NVIDIA Streamline.** larp normally drives
  DLSS frame generation through NGX directly. On RTX 20 and 30 cards NVIDIA
  offers no frame generation there, and MFG Unlocker refuses a direct NGX
  creation on those cards. This patch adds a Streamline route (`sl.dlss_g`),
  which MFG Unlocker does serve, so DLSS frame generation (2x to 4x) runs on
  those cards.
  - The device's direct queue and the swap chain are made through
    Streamline's proxies (manual hooking, no downloads).
  - Each frame's depth and motion vectors are tagged, with constants made the
    way darner makes them.
  - Latency markers (PCL) and Reflex go through Streamline while it runs.
- **Frame rate with frame generation** shown in the window title and the F9
  panel, as Streamline counts the frames it presented.
- **Shader cache key unchanged.** The fork's shader cache fill code is moved
  out of `shader_cache.rs` (whose text is part of the cache key) into a new
  `shader_cache_fill.rs`, so a cache filled by recklessfish/CNF-Larp
  `78a390b6` stays valid and nothing is translated again.

### Install

You build larp yourself with the patch applied; there is no ready-made
download.

**1. Requirements**

- Windows 10/11 x64, git
- Rust via rustup (the repository pins its toolchain, 1.98.1; rustup fetches it)
- Visual Studio C++ build tools (a C++17 compiler)
- Windows SDK (for `dxc`, which compiles larp's replacement shaders)

**2. Get the source and apply the patch**

```
git clone https://git.gtahub.st/890uhjwg/CNF-Larp.git larp
cd larp
git checkout be5868be
git apply --whitespace=nowarn cnflarp-890uhjwg-be5868be-streamline-dlssg-mfg-20261206.patch
```

**3. Build**

```
cargo build --release --locked -p larp
```

The program is `target\release\larp.exe`; the build also compiles
`target\shader-replace\`. To run from another folder, copy `larp.exe` and the
`shader-replace` folder there together.

**4. Files beside `larp.exe`**

- `D3D12\D3D12Core.dll` and `D3D12\d3d12SDKLayers.dll`: Microsoft's Agility
  SDK runtime **1.620.2**, from the NuGet package `Microsoft.Direct3D.D3D12`
  (folder `build/native/bin/x64`). larp asks for this exact version; without
  the folder it makes no D3D12 device and stops at start.
- RTX 20 and 30 cards: **MFG Unlocker 1.7.2**'s DLL, renamed to `winmm.dll`.
  larp imports `winmm.dll`, so it is loaded at process start. Not needed on
  RTX 40/50 for 2x.

**5. NVIDIA Streamline files**

One folder with, from NVIDIA's Streamline SDK 2.14 (`bin/x64`):
`sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`,
`sl.pcl.dll`, and NVIDIA's `nvngx_dlss.dll` and `nvngx_dlssg.dll`. All are
signed by NVIDIA; Streamline loads only what is in this folder (no downloads).

**6. Run**

| Variable | Value |
|---|---|
| `LARP_DLSSG_STREAMLINE` | `1`: DLSS frame generation through Streamline |
| `LARP_DLSS_PATH` | the folder from step 5 (DLSS upscaling uses it too) |
| `LARP_FSR_PATH` | optional: the folder of `amd_fidelityfx_loader_dx12.dll`, for FSR frame generation instead |

Then start larp the way its own README says
(`larp.exe run <the title's exe> --execute`, with `--console series-s` or
`series-x` as you like).

**7. In the F10 menu**

- **Upscaler** `dlss`
- **Frame generator** `dlss`
- **Frame generation** `2x`, `3x` or `4x`

**8. Check that it runs**

The console prints `streamline     loaded from ...`, then
`Streamline: our swap chain is Streamline's proxy`; with frame generation on in
the world, `Streamline: DLSS frame generation switched ... on=true`. The frame
rate with frame generation shows in the window title
(`... fps (N with frame gen)`) and in green brackets in F9. On RTX 20/30, MFG
Unlocker's panel (Backspace) shows Game FG `DLSS (NVIDIA)` and FG state `On`.

### Known issues

- **Device removed crashes:** in testing on an RTX 3060, two runs with
  frame generation on (4x and 3x) ended after 15 to 20 minutes with "host GPU
  device removed". The cause is not known yet; it is not known whether they
  happen with frame generation off.
- **Low base frame rate:** frame generation is meant for roughly 40 fps or
  more; well below that, moving things blur and smear.
- **Overlays ghost:** larp's own F9/F10 overlays are drawn before frame
  generation and can ghost while they change.

### Status

Tested on an RTX 3060: MFG Unlocker accepts the Streamline route and DLSS
frame generation runs at 4x. Frame generation is meant for a base frame rate
of roughly 40 fps or more; well below that, moving things blur. larp's own
F9/F10 overlays are still drawn before frame generation and can ghost while
they change.

### Credits

- **VIctory** (Marvisak and contributors), the base of larp.
- **recklessfish/CNF-Larp** and **890uhjwg/CNF-Larp**, the forks this applies to.
- **VIctory-Hydra**: the Streamline ABI (`slfg/abi.rs`) and the way of
  handing the device and swap chain to Streamline.
- **darner (TrustNo1/Darner)**: the projection and frame generation constants.
- **MFG Unlocker** (dashdogy), someone else's mod; not included.

### License

GPL-3.0-or-later, as larp and the code it builds on.
