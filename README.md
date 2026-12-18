# HeadCamLink

**Wireless USB UVC Headcam Controller, Local Recorder & Ultra-Low-Latency Wi-Fi Webcam for Android & Windows**

Built for **facial motion capture (mocap)**, headrig setups, and external USB UVC cameras — record crisp, drop-free `.mp4` takes locally on your Android phone, start/stop remotely from your PC, auto-transfer recordings with SHA-256 verification, and stream ultra-low-latency video to a Windows Virtual Webcam.

Created by **Artem Danylov** — [artdanylov.com](https://artdanylov.com/) · [Buy me a coffee](https://artdanylov.com/donate)

---

## Features

### Android App (`com.artdanylov.headcamlink`)
- **USB UVC Camera Support**: Plug-and-play support for USB UVC headcams (including `0x0EDE:0x2076` native `1600×1200 / 1280×960 / 1024×768 @ 60/30 fps MJPEG`) and any standard UVC USB camera.
- **Drop-Free Local Recording**: Hardware H.264 + AAC `.mp4` recording (`4–30 Mbps`) directly on the phone — zero Wi-Fi frame drops.
- **Full Camera Controls** *(accessible both on Phone and from PC)*:
  - Dynamic **Resolution & FPS** (`60 fps` & low-light `30 fps` with `AutoExposurePriority`);
  - **Rotation** (`0° / 90° / 180° / 270°`) and **Mirror** (`None / Horizontal / Vertical / Both`);
  - **Black & White (Monochrome) Mode**: eliminates chroma noise so 100% of H.264 bitrate goes into luminance detail;
  - **One-Click `Preset: Mocap Crisp`**: sets `20 Mbps`, manual exposure (`~1/128s`), low gain, balanced sharpness/contrast, fixed white balance, and 50Hz anti-flicker;
  - **All Hardware UVC Controls**: Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance (Auto/Manual), Exposure (Auto/Manual), Gain, Backlight Compensation, Hardware Pan, Hardware Tilt, Hardware Roll, Focus, Zoom, Anti-Flicker + Reset Defaults.
- **Flexible Audio Recording**:
  - **`Mix All Connected Inputs`** — records & mixes audio simultaneously from all connected inputs (phone mic + USB camera mic + headset);
  - `Phone Built-in Mic`, `USB Audio`, any specific input device, or `No Audio`.
- **Automatic File Transfer**: Automatically uploads finished `.mp4` takes to your PC with **SHA-256 checksum verification**, retry queue, and optional auto-delete after delivery.
- **Ultra-Low-Latency Wi-Fi Liveview (UDP `:8767`)**: Packetized UDP JPEG push with zero TCP buffering (~20–50 ms on 5 GHz Wi-Fi).

### Windows PC Controller (`HeadCamLink_PC.exe`)
- **Zero-Config Auto-Pairing**: Automatically discovers your phone on Wi-Fi, pairs your PC IP, and syncs any pending recordings.
- **Remote Recording (`F9` Hotkey)**: One-click Start/Stop with auto-incrementing take names (`Take_001`, `Take_002`, ...).
- **Two-Way Studio Sync (Command API)**: Optionally trigger local Studio recording/stop/calibrate (Command API v2 on port `14053`) from **either** the PC app **or** the phone's `Sync Studio` toggle.
- **Live Preview + Windows Virtual Webcam**: Outputs the UDP stream directly to **OBS Virtual Camera** or **UnityCapture** (`pyvirtualcam`) so your USB headcam appears as a standard Windows webcam in any app.

---

## Quick Start

### 1. Download Ready-to-Use Binaries
Grab the latest **`HeadCamLink-v1.0.0.apk`** (Android) and **`HeadCamLink_PC.exe`** (Windows — no Python required) from **[GitHub Releases](https://github.com/artdanylov/HeadCamLink/releases)**.

### 2. Android Setup
1. Install `HeadCamLink-v1.0.0.apk` on your Android phone (Android 9–15).
2. Grant **Camera** and **Microphone** permissions.
3. Connect your USB UVC headcam via USB-C and approve the USB permission dialog.

### 3. Windows Setup
1. Connect your PC and Android phone to the same **5 GHz Wi-Fi** network.
2. Run **`HeadCamLink_PC.exe`**. Allow Windows Firewall access when prompted (TCP `8765`, UDP `8766`, UDP `8767`).
3. Your phone will appear and pair automatically within 1–2 seconds.
4. Press **`START RECORDING (F9)`** → **`STOP RECORDING (F9)`** — the `.mp4` file automatically transfers into the `recordings/` folder.

> **Virtual Webcam**: To use the *Output as Windows Virtual Webcam* checkbox, have **OBS Studio** (includes OBS Virtual Camera) or the free **UnityCapture** DirectShow driver installed.

---

## Recommended Mocap Camera Settings (`Preset: Mocap Crisp`)
- **Resolution**: `1280×960 @ 60 fps` (or `1600×1200 @ 60 fps` for maximum detail; `30 fps` only in dim lighting)
- **Bitrate**: `20–25 Mbps`
- **Auto Exposure**: `OFF`, **Exposure**: `~1/128s` (avoid motion blur on eyelids/lips)
- **Gain**: `0–25` (add headrig LED light instead of raising Gain)
- **Sharpness**: `25–40` (avoid oversharpening halos)
- **Auto White Balance**: `OFF` (fixed WB for stable skin tone)
- **Black & White (Monochrome)**: optional — removes color noise and maximizes H.264 sharpness

---

## Building From Source

### Android (`android_app/`)
- Requires JDK 17 + Android SDK 35 (`compileSdk = 35`, `targetSdk = 35`).
- Copy `android_app/keystore.properties.example` to `android_app/keystore.properties` for signed release builds.
- Run: `gradle assembleRelease bundleRelease`

### Windows PC App (`pc_app/`)
```powershell
cd pc_app
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python headcam_pc.py
```

---

## Privacy & Support
- **Privacy Policy**: [PRIVACY_POLICY.md](PRIVACY_POLICY.md) — zero telemetry, zero cloud servers, 100% local network.
- **Author**: Artem Danylov — [artdanylov.com](https://artdanylov.com/) · [Buy me a coffee](https://artdanylov.com/donate)
