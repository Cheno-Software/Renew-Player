# R-Player

An MP4 and MP3 player for Linux and Android, built with Tauri v2.

## Features
- Open one or more MP4/MP3 files
- Queue with per-file remove and Clear
- Play bar, volume and fullscreen

## Downloads
GitHub Actions builds these:

| File | For |
|---|---|
| `R-Player_1.0.0_amd64_bundled.deb` | Linux, GStreamer included |
| `R-Player_1.0.0_amd64.deb` | Linux, installs GStreamer through apt |
| AppImage | Linux, runs without installing |
| `R-Player_1.0.0_arm64.apk` | Android (debug build) |

Install a `.deb` with `sudo apt install ./<file>.deb`.

## Playback
Videos play through the system web view. On Linux this uses GStreamer.
