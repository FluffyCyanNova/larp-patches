# larp-patches

Patches for **larp** (CNF-Larp, a fork of the VIctory compatibility layer).

## `cnflarp-890uhjwg-be5868be-streamline-dlssg-mfg-20261206.patch`

Applies to **890uhjwg/CNF-Larp** at commit `be5868be`.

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

### Apply and build

```
git checkout be5868be
git apply --whitespace=nowarn cnflarp-890uhjwg-be5868be-streamline-dlssg-mfg-20261206.patch
cargo build --release --locked -p larp
```

### Use

Environment:

| Variable | Value |
|---|---|
| `LARP_DLSSG_STREAMLINE` | `1` turns the Streamline route on |
| `LARP_DLSS_PATH` | folder with `sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll`, `nvngx_dlss.dll`, `nvngx_dlssg.dll` (NVIDIA's signed Streamline SDK files) |

For RTX 20/30 cards: MFG Unlocker's DLL beside `larp.exe` as `winmm.dll`
(larp imports winmm, so it loads at process start).

In the F10 menu: **Frame generator** `dlss`, **Frame generation** `2x`, `3x`
or `4x`.

The console says `streamline loaded from ...`, then
`Streamline: our swap chain is Streamline's proxy`; with frame generation on,
`Streamline: DLSS frame generation switched ... on=true`.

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
