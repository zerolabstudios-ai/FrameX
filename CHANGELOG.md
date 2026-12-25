# Changelog

All notable releases of **FrameX by ZeroLab** (created by **Atef**) are documented here.

## [v1.0.1] — Official Android Release

### Highlights
- **Rolling-buffer Instant Replay:** Silent background `ForegroundService` keeps the last `15s` or `30s` ready and saves to `Movies/FrameX` in under `0.5s`.
- **100% Offline Privacy:** Ships without `android.permission.INTERNET` in `AndroidManifest.xml`.
- **4 Audio Modes:** Internal device/game audio, microphone, mixed internal + mic/headset with gain control, or mute. Auto-mutes mic during active phone calls.
- **Floating Bubble & Quick Settings Tile:** Customizable overlay trigger and Android QS tile for saving over any app.
- **Built-in Lossless Trimmer:** Trim saved clips inside the Clips gallery without re-encoding.
- **Liquid Glass 120Hz UI:** Jetpack Compose interface with Keep-Alive instant tab switching and live 60fps ECG buffer pulse monitor.
- **Thermal & Battery Guards:** Automatic bitrate step-down under high temperature, plus optional Auto Do-Not-Disturb while buffering.
- **13 Languages:** Arabic, English, German, French, Spanish, Japanese, Korean, Russian, Turkish, Hindi, Indonesian, Portuguese, and Chinese.

### Requirements
- Android 10–16 (`minSdk 29`, `targetSdk 36`)

### Release Verification
- **File:** `FrameX_v1.0.1_Release.apk`
- **Size:** `25,917,743 bytes` (`24.72 MB`)
- **SHA-256:** `9d692a526d7c0b2de4264f4af04e45ffec07a832aaa5a30b992ecc0cb23ac5ff`
