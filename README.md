<div align="center">

# FrameTrim

**Automatic DirectX 12 & Unreal Engine 4/5 shader and frame-time optimizer for single-player PC games.**

[![Status](https://img.shields.io/badge/status-in%20development-orange)](ROADMAP.md)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20DirectX%2012-0078D4)](#how-it-works)
[![Release](https://img.shields.io/badge/steam-coming%20soon-1b2838)](ROADMAP.md)
[![Scope](https://img.shields.io/badge/scope-single--player%20only-2ea043)](#safety--anti-cheat-policy)

[Benchmarks](#benchmarks) · [How It Works](#how-it-works) · [Devlog](DEVLOG.md) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md)

</div>

> **Note:** This repository is the **public showcase & development tracker** for FrameTrim (by **DGNLab**). Source code is kept private while preparing for commercial release on Steam. **Star** ⭐ or **Watch → Custom → Releases** to follow progress, benchmarks, and beta news.

<p align="center">
  <img src="assets/launcher-ui.jpg" alt="FrameTrim Launcher UI" width="900">
</p>

---

## Benchmarks

**Test System:** Intel Core i5-13450HX · NVIDIA GeForce RTX 5060 Laptop GPU (8 GB VRAM) · 24 GB RAM · Windows 11  
**Game & Settings:** *Black Myth: Wukong Benchmark Tool* (`v1.0.3.14649`) — `2560×1440` · High Preset · DLSS `75` · Full Ray Tracing: `Very High` · DX12

### Frame Generation: Off

| Metric | Stock | FrameTrim | Gain |
| :--- | :---: | :---: | :---: |
| **Average FPS** | 26 FPS | **33 FPS** | **+7 FPS (+26.9%)** |
| **Maximum FPS** | 30 FPS | **37 FPS** | **+7 FPS (+23.3%)** |
| **Minimum FPS** | 22 FPS | **29 FPS** | **+7 FPS (+31.8%)** |
| **Low 5th** | 23 FPS | **31 FPS** | **+8 FPS (+34.8%)** |
| **VRAM Used** | 5.3 GB | **5.3 GB** | **0 MB extra** |

<table>
  <tr>
    <th>Stock (FG Off)</th>
    <th>FrameTrim (FG Off)</th>
  </tr>
  <tr>
    <td><img src="assets/wukong-fg-off-stock.png" alt="Black Myth Wukong Stock FG Off"></td>
    <td><img src="assets/wukong-fg-off-frametrim.jpg" alt="Black Myth Wukong FrameTrim FG Off"></td>
  </tr>
</table>

### Frame Generation: On

| Metric | Stock | FrameTrim | Gain |
| :--- | :---: | :---: | :---: |
| **Average FPS** | 47 FPS | **57 FPS** | **+10 FPS (+21.3%)** |
| **Maximum FPS** | 54 FPS | **67 FPS** | **+13 FPS (+24.1%)** |
| **Minimum FPS** | 41 FPS | **52 FPS** | **+11 FPS (+26.8%)** |
| **Low 5th** | 42 FPS | **53 FPS** | **+11 FPS (+26.2%)** |
| **VRAM Used** | 5.8 GB | **5.8 GB** | **0 MB extra** |

<table>
  <tr>
    <th>Stock (FG On)</th>
    <th>FrameTrim (FG On)</th>
  </tr>
  <tr>
    <td><img src="assets/wukong-fg-on-stock.png" alt="Black Myth Wukong Stock FG On"></td>
    <td><img src="assets/wukong-fg-on-frametrim.jpg" alt="Black Myth Wukong FrameTrim FG On"></td>
  </tr>
</table>

---

### Bright Memory: Infinite Benchmark (UE4 · DX12 · 2560×1440 · Ray Tracing)

Measured from the benchmark's built-in per-frame CSV output (same fixed-duration run).

| Metric | Stock | FrameTrim | Gain |
| :--- | :---: | :---: | :---: |
| **Average FPS** *(time-weighted)* | 27.3 FPS | **33.4 FPS** | **+6.1 FPS (+22.3%)** |
| **Low 5th** | 21.8 FPS | **25.8 FPS** | **+4.0 FPS (+18.2%)** |
| **Low 1st** | 20.3 FPS | **23.4 FPS** | **+3.2 FPS (+15.6%)** |
| **Total Frames Rendered** | 1,874 | **2,291** | **+417 (+22.3%)** |

---

## How It Works

FrameTrim combines **per-game automatic calibration** with a **lightweight DirectX 12 optimization layer** designed to reduce wasted GPU and CPU work without lowering your in-game graphics preset:

1. **Per-Game Automatic Calibration:** Profiles each game locally on your PC and generates tailored **Safe (Lossless)**, **Balanced**, and **High FPS** optimization profiles.
2. **Lightweight Runtime Layer:** Runs minimal overhead during normal gameplay so your CPU stays focused on the game.
3. **Ray Tracing & Shader Optimization:** Trims redundant rendering work and reduces shader compilation stutters across launches with persistent local caching.
4. **Smoother Frame Pacing & Lower Latency:** Protects game threads from Windows 11 background throttling and tightens frame delivery for more consistent lows and responsiveness.
5. **1-Click Stock Mode & Clean Uninstall:** Switch to **Stock Mode** anytime to A/B benchmark without losing calibration, or remove FrameTrim cleanly in one click.

---

## Safety & Anti-Cheat Policy

- FrameTrim is built **strictly for offline, single-player games**.
- Competitive / anti-cheat-protected titles (e.g., *VALORANT* and other anti-cheat games) are **automatically detected and locked** before any file is written.
- Never modifies game executables, save files, or online services.

---

## Follow Development

- **Devlog:** [`DEVLOG.md`](DEVLOG.md)
- **Roadmap & Tested Games:** [`ROADMAP.md`](ROADMAP.md)
- **FAQ:** [`FAQ.md`](FAQ.md)
- **Request a Game to Test:** [Open a Game Request issue](../../issues/new?template=game_request.md)
- **Reddit:** [u/dgnlabs](https://www.reddit.com/user/dgnlabs)
- **X (Twitter):** [@dgnlab](https://x.com/dgnlab)
