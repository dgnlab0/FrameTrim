# Frequently Asked Questions

### Is FrameTrim open source?
No. FrameTrim is planned as a commercial **Steam** release by **DGNLab**. This repository serves as a public showcase, benchmark archive, roadmap, and development log so players can follow progress and request games to test.

### Will it get me banned in online games?
FrameTrim is strictly for **offline, single-player DX12 games** (including Unreal Engine 4/5 and other DirectX 12 engines). It includes built-in anti-cheat detection and automatically locks protected titles (such as *VALORANT*) before touching any file in the game directory.

### Does it lower my graphics quality?
FrameTrim provides four distinct modes so you stay in control:
- **Safe Mode (Lossless):** Focuses strictly on image-equivalent optimizations.
- **Balanced:** Adds conservative, visually clean performance tuning.
- **High FPS:** Full performance profile — used in the *Black Myth: Wukong* benchmarks on the main page.
- **Stock Mode:** Disables optimizations cleanly so you can A/B benchmark against vanilla performance without deleting your calibration.

### How is this different from Frame Generation / Lossless Scaling?
Frame Generation inserts interpolated frames *after* rendering. FrameTrim reduces actual GPU/CPU rendering cost and smooths frame pacing *before* frames reach the screen — so it **stacks cleanly with DLSS Frame Generation** (as shown in the FG On benchmark: **47 → 57 FPS**, **Min 41 → 52 FPS**, **Low 5th 42 → 53 FPS**).

### Do I need to recalibrate after FrameTrim updates?
No. Future launcher updates automatically upgrade existing game profiles without forcing recalibration.

### Does it modify my game saves or Steam files?
No. All generated profiles are kept separate and can be removed cleanly with a single click.

### How can I follow updates or suggest games?
- **Star** ⭐ or **Watch → Custom → Releases** on this repo
- Open a [Game Request issue](../../issues/new?template=game_request.md)
- Follow on Reddit ([u/dgnlabs](https://www.reddit.com/user/dgnlabs)) and X ([@dgnlab](https://x.com/dgnlab))
