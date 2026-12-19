# FrameTrim Development Log

Progress notes for **FrameTrim** by **DGNLab**. Updates are posted as major milestones are built and verified.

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
