# FrameTrim Development Log

Progress notes for **FrameTrim** by **DGNLab**. Updates are posted as major milestones are built and verified.

---

## 2026-12-20 — Third Verified Game (Custom DX12 Engine), In-Game HUD & Crash Safeguards

**Added**
- **Engine-Agnostic Ray-Traced Shadow Optimization:** Extended automatic DirectX 12 optimization to custom (non-Unreal) engines with ray-traced shadows, preserving foliage transparency and leaving original `16x Anisotropic` texture filtering completely untouched.
- **Lower-Overhead Adaptive Shading & Smoother Frame Delivery:** Merged adaptive shading updates into a single per-update submission at half-rate on stationary frames, cutting update overhead while keeping frame lows responsive.
- **Built-In In-Game Performance HUD:** Added a sleek real-time overlay displaying `FPS`, `Frametime`, `1% Low`, `GPU`, `VRAM`, `CPU`, and `RAM` with compact mode and corner placement shortcuts.
- **Automatic Crash Watchdog:** Automatically switches to **Safe Mode** if a game exits abnormally twice in a row shortly after launch, preserving calibration so users can return to **High FPS** in one click.

**Verified on *Shadow of the Tomb Raider*** (`Custom Engine · DX12 · 2560×1440 · Ultra · 16x Anisotropic · RT Shadows: Ultra · DLSS Off`)
- **Average FPS:** **59 → 63 FPS (+4 FPS / +6.8%)**
- **Frames Rendered:** **9,244 → 9,913 (+669 frames / +7.2%)**
- **GPU Average:** **60 → 65 FPS (+5 FPS / +8.3%)**
- **GPU 95% (Low):** **44 → 49 FPS (+5 FPS / +11.4%)**
- **GPU Min / Max:** **41 / 109 → 44 / 123 FPS (+3 / +14 FPS)**
- **CPU Render 95% / Min:** **65 / 11 → 69 / 60 FPS (+4 / +49 FPS)**
- Verified cleanly with `0` runtime errors.
- *Note:* Gains are smaller than in full-RT titles (*Wukong* / *Bright Memory*) because *Shadow of the Tomb Raider* uses ray tracing only for shadows (~15% of frame time), while ~85% is traditional rasterization and heavy 1440p Ultra VRAM bandwidth (~6.8 GB / 8 GB). Without lowering resolution, preset, or `16x Anisotropic` filtering, improvements scale with the share of optimizable workload.

---

## 2026-12-20 — Second Verified Game (UE4) & Adaptive Shading Improvements

**Added**
- **Content-Aware Adaptive Shading:** Dynamically adapts shading detail across flat vs. high-detail regions in High FPS Mode while keeping sharp edges and center focus intact.
- **Texture Filtering Efficiency:** Added balanced texture filtering optimizations in High FPS Mode to reduce memory bandwidth pressure.

**Verified on *Bright Memory: Infinite Benchmark*** (`UE4 · DX12 · 2560×1440 · Ray Tracing`, per-frame CSV)
- **Average FPS (time-weighted):** **27.3 → 33.4 FPS (+6.1 FPS / +22.3%)**
- **Low 5th:** **21.8 → 25.8 FPS (+4.0 FPS / +18.2%)**
- **Low 1st:** **20.3 → 23.4 FPS (+3.2 FPS / +15.6%)**
- **Total Frames Rendered:** **1,874 → 2,291 (+417 frames / +22.3%)**
- Verified cleanly with `0` runtime errors.

---

## 2026-12-19 — Smoother Frame Pacing, Persistent Caching & Auto-Updates

**Added**
- **Persistent Pipeline Caching:** Remembers compiled graphics and compute pipelines across launches to reduce shader compilation stutters, with automatic refresh when GPU drivers or hardware change.
- **Lower Latency & Frame Pacing:** Tightens frame delivery and prioritizes critical rendering threads to keep minimum frame rates steady.
- **Windows 11 Background-Throttling Protection:** Helps keep games running at full responsiveness when launched through FrameTrim.
- **Seamless Core Updates:** Future launcher updates upgrade already-calibrated games automatically without forcing recalibration.
- **Improved UI Safety:** Added a confirmation prompt before removing calibration, pointing users to **Stock Mode** for quick A/B comparisons.

**Verified on *Black Myth: Wukong Benchmark Tool*** (`1440p · High · DLSS 75 · Full RT: Very High`)
- Seamless auto-update upgraded the existing calibration with zero recalibration required.
- All runtime, latency, and caching features verified cleanly with `0` errors.
- **FG Off:** **Avg 33 FPS / Max 37 FPS / Min 29 FPS / Low 5th 31 FPS / VRAM 5.3 GB** *(up from Stock Avg 26 / Min 22 / Low 5th 23)*.
- **FG On (warm cache):** **Avg 57 FPS (+21.3%) / Max 67 FPS (+24.1%) / Min 52 FPS (+26.8%) / Low 5th 53 FPS (+26.2%) / VRAM 5.8 GB** *(up from Stock Avg 47 / Max 54 / Min 41 / Low 5th 42)*.

---

## 2026-12-19 — Reduced Overhead, Stutter Elimination & VRAM Improvements

**Added**
- **Streamlined Runtime:** Significantly reduced CPU overhead during normal gameplay to eliminate mid-run stutter spikes.
- **Ray Tracing Efficiency Tuning:** Improved ray tracing execution efficiency without changing visual quality.
- **OS Power-Throttling Safeguards:** Reduces sudden frame-time drops caused by background power-saving rules on Windows 11.

**Impact (vs. earlier FrameTrim build)**
- Minimum FPS jumped from **17 FPS → 28 FPS** (eliminating the mid-run stutter spike).
- VRAM dropped from **5.8 GB → 5.2 GB** (below Stock's 5.3 GB).
- With Frame Generation On: **Avg 47 → 56 FPS (+19.1%)**, **Low 5th 42 → 53 FPS (+26.2%)**, **0 MB extra VRAM**.

---

## Core 1.0 — Per-Game Calibration & Launcher MVP

- Built desktop launcher with automatic Steam & manual DX12 game discovery.
- Added anti-cheat detection and write-locking for protected titles (e.g., *VALORANT*).
- Shipped local calibration workflow producing **Safe (Lossless)**, **Balanced**, and **High FPS** profiles.
- Added **Stock Mode** toggle to compare Stock vs FrameTrim without losing calibration.
