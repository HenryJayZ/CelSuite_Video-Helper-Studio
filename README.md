<p align="center">
  <img src="icon.png" width="130" style="border-radius: 50%;" alt="CelSuite Video Helper Studio"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RELEASE-v2612.5.0-06b6d4?style=for-the-badge" alt="release"/>
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS%20%7C%20LINUX-0067c0?style=for-the-badge" alt="platform"/>
  <img src="https://img.shields.io/badge/GUI-PYSIDE6%20LGPL-6ccb5f?style=for-the-badge" alt="gui"/>
  <img src="https://img.shields.io/badge/LICENSE-PROPRIETARY-8a8a8a?style=for-the-badge" alt="license"/>
</p>

# CelSuite VHS (Video Helper Studio)

**Liquid Glass & Cyan Weave screen recording studio: responsive controls, real-time STFT spectral noise suppression, hardware-accelerated capture, floating mini-dock with mic mute hotkey, and full post-production tools.**

<div align="center">
  <img src="banner.webp" width="100%" style="max-width: 820px; border-radius: 14px;" alt="CelSuite Video Helper Studio banner"/>
</div>

## Overview

**CelSuite Video Helper Studio (`CelVHS`)** delivers modern screen capture, crisp low-latency microphone denoising, and built-in media tools in a calm 16:9 Liquid Glass workspace designed to stay fast even on modest hardware:

- **Animated Reactor Studio Deck:** Interactive Azure Blue reactor button (with customizable orb colors and low-CPU animation presets) paired with quick recording presets and stereo live VU meters.
- **Real-Time 513-Band STFT Spectral Noise Suppressor + 3-Step Mic Wizard:** Suppresses computer fans, AC hum, and mic hiss live with zero neural model bloat, guided Before/After comparison playback, live gain scaling, and instant Mute Mic toggle (`F7` / custom hotkey).
- **Floating Mini-HUD & Compact Tools:** Draggable always-on-top mini controller with live timer, Pause/Resume, Stop, SVG Mute Mic toggle synced with keybind, Instant Snapshot (`F8`), Screen Draw Pen (`F9`), Mini-HUD (`F10`), and detachable borderless Floating Teleprompter with collapse control.
- **Hardware-Accelerated & Pause-Ready Capture:** Auto-probes NVENC, VAAPI, QSV, AMF, or falls back to clean OpenCV/MSS frames with a true monotonic wall-clock timer (zero clock drift) and stitch-free Pause/Resume.
- **Media Vault & Widescreen Player:** Full-bleed viewport with in-app Fullscreen (`F11`) + floating quick actions, native file drag-and-drop into VLC or file explorers, "Open in Default Player", Safe Trash protection, and full unclipped clip filenames.
- **AV Sync Studio & Render Queue:** Fine-tune audio offset, extract WAV, trim highlights, export GIFs, adjust playback speed, or minimize active FFmpeg renders into a compact bottom-right progress pill with audio chime + Done confirmation.
- **Liquid Glass Customization & Vector UI:** 50 custom vector `.svg` icons (zero legacy emojis), customizable CelWeave wallpaper dimmer and opacity, animated pill toggles across categorized Settings, and calm Windows 11 style acoustic feedback chimes.

## Downloads & Releases

Automated CI builds are published for both **Windows** and **Linux** (portable single-file binaries, ultra-compressed `.7z` standalone bundles for fast cold startup, plus a universal Linux `.AppImage`).

**[Download Release v2612.5.0](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/latest)**

| Platform | Edition | Format | Asset |
| :--- | :--- | :--- | :--- |
| Windows | Single-File Portable | `.exe` | [Download Windows EXE](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Windows.exe) |
| Windows | Standalone Fast-Boot Archive (LZMA2 Ultra) | `.7z` | [Download Windows `.7z`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Windows-Portable.7z) |
| Linux | Universal AppImage (x86_64) | `.AppImage` | [Download Linux AppImage](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-x86_64.AppImage) |
| Linux | Single-File Portable | `.bin` | [Download Linux `.bin`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Linux.bin) |
| Linux | Standalone Fast-Boot Archive (LZMA2 Ultra) | `.7z` | [Download Linux `.7z`](https://github.com/HenryJayZ/CelSuite_Video-Helper-Studio/releases/download/v2612.5.0/CelSuite_VHS-v2612.5.0-Linux-Portable.7z) |

### Portable vs Standalone `.7z` vs `.AppImage`

- **Onefile (`.exe` / `.bin`):** Single standalone executable with zero folder clutter; extracts runtime libraries cleanly on first run.
- **Standalone Archive (`.7z`):** Compressed with 7-Zip LZMA2 Ultra (`-mx=9`). Extract once and launch `CelSuite_VHS` directly with zero temp-extraction startup delay.
- **Linux AppImage (`.AppImage`):** Universal self-contained package (`chmod +x *.AppImage && ./*.AppImage`) built on Ubuntu 22.04 baseline for maximum compatibility across modern Linux distros.

## Quick Setup

1. Download your preferred package for **Windows** or **Linux** above.
2. On **Linux**: run `chmod +x CelSuite_VHS-v2612.5.0-x86_64.AppImage` (or `.bin`) before launching; extract `.7z` with `7z x` if using the standalone bundle.
3. Open **Audio & Voice -> Launch Mic Test & Denoise Wizard** on first launch to sample your room noise floor cleanly.
4. Click **REC** (or press `Ctrl+Alt+R`). Toggle mic mute anytime with `F7` (customizable in Settings) or via the floating dock icon.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and detailed release notes.

## License

Proprietary software, copyright (c) 2026 HenryJayz. All rights reserved. Redistribution of unmodified official binaries is permitted; redistributing modified binaries or claiming authorship is prohibited.

<div align="center">
  <img src="banner_footer.webp" width="100%" style="max-width: 820px; border-radius: 14px;" alt="CelSuite Video Helper Studio footer"/>
</div>
