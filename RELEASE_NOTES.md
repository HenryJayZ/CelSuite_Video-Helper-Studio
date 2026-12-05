<div align="center">
<img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Video-Helper-Studio/main/banner.webp" width="100%" style="border-radius: 14px; max-width: 820px;" />
</div>

# CelSuite Video Helper Studio - Release v2612.5.0

Minimal 16:9 Liquid Glass screen recording studio built on PySide6 LGPL: responsive Reactor controls, 513-band real-time STFT spectral noise suppression with Guided Mic Wizard, floating Mini-HUD mute toggle + custom keybind, widescreen Media Vault with drag-and-drop & fullscreen playback, and universal Windows + Linux builds.

---

## What's New in v2612.5.0

- **Redesigned Home, Header & 50 Vector SVG Icons:** Removed all legacy emojis in favor of crisp vector `.svg` artwork, added the bold black-outlined header **CelSuite VHS (Video Helper Studio)**, nerfed overly heavy sci-fi styling into a clean Azure Blue Reactor deck, and restored balanced 16:9 scaling with geometry memory.
- **Live Mic Mute + Floating Dock Button + Custom Keybind:** Added live microphone mute SVG toggle directly inside the Floating Mini-HUD dock and Home Quick Tools dock (`F7` default, customizable in Settings -> Audio & Voice) with sample-accurate silence frames so A/V sync never drifts.
- **Real-Time STFT Spectral Noise Suppressor + 3-Step Mic Wizard:** Clean NumPy 513-bin spectral gating + temporal Wiener denoiser suppresses fan/AC/hiss live with interactive Before/After room floor calibration.
- **True Monotonic Clock & Freeze Elimination:** Fixed recording HUD/timer freeze around 16s via pre-composited wallpaper caching and switched capture timing to monotonic system wall clock for exact duration accuracy.
- **Calm Windows 11 Acoustic Chimes:** Soft multi-harmonic studio chimes for start, pause, mute/click, and render completion.
- **Widescreen Media Vault & Drag-and-Drop:** Larger player viewport, in-app Fullscreen (`F11`) with floating tools, **Open with Default Player**, native drag-and-drop to VLC/explorers, and full unclipped clip filenames.
- **Floating Borderless Teleprompter:** Detachable, resizable always-on-top prompter window with quick collapse control.
- **Categorized Settings & Sync Render Progress:** Rebuilt Settings into 4 inviting tabs with animated pill switches and added live FFmpeg render progress bar, Minimize-to-Pill monitor, and Done confirmation inside Sync Studio.
- **Expanded Windows & Linux Packaging:** Now ships Windows `.exe` + `.7z` portable bundle alongside Linux `.bin`, `.7z` portable bundle, and universal `.AppImage`.

---

## Downloads

| Platform | Edition | Format | Download |
| :--- | :--- | :--- | :--- |
| Windows | Single-File Portable | `.exe` | [Download Windows EXE](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Windows.exe) |
| Windows | Standalone Archive (LZMA2 Ultra) | `.7z` | [Download Windows `.7z`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Windows-Portable.7z) |
| Linux | Universal AppImage (x86_64) | `.AppImage` | [Download Linux AppImage](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-x86_64.AppImage) |
| Linux | Single-File Portable | `.bin` | [Download Linux `.bin`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Linux.bin) |
| Linux | Standalone Archive (LZMA2 Ultra) | `.7z` | [Download Linux `.7z`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Linux-Portable.7z) |

---

<div align="center">
<img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Video-Helper-Studio/main/banner_footer.webp" width="100%" style="border-radius: 14px; max-width: 820px;" />
</div>
