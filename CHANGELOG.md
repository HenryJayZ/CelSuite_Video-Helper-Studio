# Changelog

## v2612.5.0

- **Redesigned Home & Studio Layout:** Clean Azure Blue animated Reactor button, default 16:9 geometry persistence, responsive button/viewport scaling, and clutter-free Quick Overlays dock.
- **Professional Vector SVG Engine:** Replaced all legacy emojis across the interface with 50 crisp scalable `.svg` icons and upgraded the header title to "CelSuite VHS (Video Helper Studio)" with high-contrast black text outline.
- **Live Mic Mute & Customizable Keybind:** Added vector Mic Mute toggle to both the Floating Mini-HUD dock and Home Quick Tools dock with timeline-locked silent frames, VU meter zeroing, and a configurable keybind (`F7` default) in Settings -> Audio & Voice.
- **Real-Time 513-Band STFT Spectral Noise Suppressor + Guided Mic Wizard:** Zero-bloat NumPy spectral gating and temporal Wiener denoiser with a 3-step calibration wizard and Before/After listening preview.
- **Monotonic Wall-Clock Timer & Freeze Fix:** Recording timer now tracks `time.monotonic()` elapsed duration accurately (zero frame-rate drift), and pre-composited wallpaper caching eliminates paint-event UI stalls at ~16s.
- **Calm Windows 11 Acoustic Chimes:** Replaced older synthetic tones with soft multi-harmonic startup, pause, click, and completion chimes.
- **Media Vault Overhaul:** Widescreen preview viewport, in-app Fullscreen (`F11`) with floating quick controls, "Open in Default Player" button, native drag-and-drop (`text/uri-list`) onto VLC or file managers, and full filename labels.
- **Floating Borderless Teleprompter:** Detachable, resizable always-on-top prompter window with top collapse toggle (`^`), opacity, speed, and font controls.
- **Inviting Categorized Settings & Animated Toggles:** Organized settings into 4 clean tabs (`Capture & Video`, `Audio & Voice`, `Theme & Button`, `Behavior & Folder`) with smooth animated pill switches.
- **Sync Studio Render Queue:** Live FFmpeg render progress bar, explicit "Done" confirmation state, and Minimize-to-Pill background progress indicator at bottom-right.
- **CI Multi-Distribution Packaging:** Automated Windows (`.exe` + `.7z`) and Linux (`.bin` + `.7z` + universal `.AppImage`) builds via Nuitka & GitHub Actions.

## v269.29.0

- Initial Liquid Glass & Cyan Weave release, AV Sync Studio, trim/WAV/GIF/speed/frame-snap post tools, Teleprompter, Diagnostics Console, Safe Trash, and initial Windows/Linux onefile builds.
