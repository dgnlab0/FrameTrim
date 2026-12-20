# FrameTrim Roadmap

Current status: **In Active Development** (targeting Steam release).

---

## Milestones

### Completed
- [x] Desktop launcher with automatic Steam & manual DX12 game detection
- [x] Anti-cheat auto-detection & write-lock safeguards
- [x] Per-game automatic calibration (`Safe / Lossless`, `Balanced`, `High FPS`)
- [x] 1-click **Stock Mode** (A/B testing without losing calibration)
- [x] Streamlined runtime layer with minimal gameplay overhead
- [x] Lossless ray tracing & shader efficiency optimizations
- [x] Windows 11 background-throttling protection
- [x] Improved frame pacing & lower input latency
- [x] Persistent pipeline caching across launches
- [x] Automatic core updates without requiring recalibration
- [x] Built-in real-time In-Game Performance HUD (`FPS`, `Frametime`, `1% Low`, `GPU`, `VRAM`, `CPU`, `RAM`)
- [x] Custom (non-Unreal) DX12 engine support with ray-traced shadow optimization
- [x] Automatic crash watchdog with Safe Mode fallback and 1-click recovery
- [x] GOG & Xbox library auto-discovery and `TR / EN` launcher language support

### In Progress
- [ ] Expanding real-world benchmarks across more UE4/UE5 & DX12 titles
- [ ] Collecting end-to-end input latency comparisons
- [ ] Further ray tracing VRAM and frame-time efficiency improvements

### Planned for Steam Release
- [ ] Guided onboarding & hardware/driver diagnostics
- [ ] Store packaging & compliance checks
- [ ] Closed beta testing with community-requested DX12 games
- [ ] Steam store page & wishlist launch

---

## Tested Games

| Game | Engine / API | Status | Notes |
| :--- | :--- | :---: | :--- |
| *Black Myth: Wukong Benchmark Tool* | UE5 / DX12 (Full RT) | ✅ Verified | **+26.9% Avg / +34.8% Low 5th** (FG Off), **+21.3% Avg / +26.8% Min / +26.2% Low 5th** (FG On) |
| *Bright Memory: Infinite Benchmark* | UE4 / DX12 (Ray Tracing) | ✅ Verified | **+22.3% Avg / +18.2% Low 5th / +15.6% Low 1st** (1440p) |
| *Shadow of the Tomb Raider* | Custom Engine / DX12 (RT Shadows) | ✅ Verified | **+6.8% Avg / +8.3% GPU Avg / +11.4% GPU 95% / CPU Render Min 11 → 60 FPS** (1440p, 16x Aniso untouched) |
| *VALORANT* | UE / Anti-Cheat | 🔒 Locked | Automatically detected and blocked by anti-cheat safeguards |

Want a specific single-player DX12 game tested? [Submit a Game Request](../../issues/new?template=game_request.md).
