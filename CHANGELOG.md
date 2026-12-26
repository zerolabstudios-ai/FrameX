# Changelog

All notable releases of **FrameX by ZeroLab** are documented here.

## [v1.0.3] — Official ZeroLab Package ID (`com.zerolab.framex`)

### Changes
- **Official ZeroLab Package ID:** Migrated `applicationId` from `com.instantreplay.app` to **`com.zerolab.framex`** (`versionCode 4`) for clean official app-store publishing (APKPure, Uptodown, itch.io) while keeping all 10 custom launcher icon aliases intact.
- **Updated Runtime Integrity Guard:** Bound package verification to `com.zerolab.framex` with RSA-2048 APK Signature Scheme v3 (cert SHA-256: `372642dfda0bc52dded9fb702bef95ec956580517261ecd1ff4480f1c2a38836`).
- **100% Offline:** `android.permission.INTERNET` remains intentionally omitted. Zero ads, zero login.

> **Upgrade Note:** Because Android treats a new package ID as a separate app, `v1.0.3` installs alongside `v1.0.2`. Please uninstall `v1.0.2` after installing `v1.0.3`. All saved clips in `Movies/FrameX/` remain safe and untouched.

### Release Verification
- **File:** `FrameX_v1.0.3_Release.apk`
- **Package ID:** `com.zerolab.framex` (`versionCode 4`, `versionName 1.0.3`)
- **Size:** `5,372,822 bytes` (`5.12 MB`)
- **SHA-256:** `03ccb85a97b5f44acb63c132b11596c76089a9123aad63d8d98f05ad69e6e064`
- **VirusTotal (`0 / 68` Clean):** https://www.virustotal.com/gui/file/03ccb85a97b5f44acb63c132b11596c76089a9123aad63d8d98f05ad69e6e064

---

## [v1.0.2] — Hardened Android Release (Superseded by v1.0.3)

### Security & Size Improvements
- **79% Smaller APK (`5.12 MB`):** Full R8 shrinking, obfuscation, and repackaging reduced total APK size from `24.72 MB` to `5.12 MB` and DEX size from `24.05 MB` to `3.77 MB`.
- **APK Signature Scheme v3:** Signed with RSA 2048 using APK Signature Scheme v3 (`v1` disabled).
- **Backup Lockdown:** Disabled cloud backup and device transfer (`allowBackup="false"` with `data_extraction_rules.xml` and `backup_rules.xml`).
- **Hardened Runtime Integrity Guard:** Verifies official signing cert SHA-256, package name, non-debuggable flag, debugger/native `TracerPid` checks, and direct patcher/hooking classes while remaining compatible with rooted devices.
- **Release Log Stripping:** Removed `Log.v`, `Log.d`, and `Log.i` calls from release builds.

### Release Verification
- **File:** `FrameX_v1.0.2_Release.apk`
- **Size:** `5,372,806 bytes` (`5.12 MB`)
- **SHA-256:** `f95ca9f51f62baec9e14ab74cad8cb1ed5bd912163dfd1dcf924c9c8b23723f6`

---

## [v1.0.1] — Initial Android Release (Superseded by v1.0.3)

### Highlights
- **Rolling-buffer Instant Replay:** Silent background `ForegroundService` keeps the last `15s` or `30s` ready and saves to `Movies/FrameX` in under `0.5s`.
- **100% Offline Privacy:** Ships without `android.permission.INTERNET` in `AndroidManifest.xml`.
- **4 Audio Modes:** Internal device/game audio, microphone, mixed internal + mic/headset with gain control, or mute. Auto-mutes mic during active phone calls.
- **Floating Bubble & Quick Settings Tile:** Customizable overlay trigger and Android QS tile for saving over any app.
- **Built-in Lossless Trimmer:** Trim saved clips inside the Clips gallery without re-encoding.
- **Liquid Glass 120Hz UI:** Jetpack Compose interface with Keep-Alive instant tab switching and live 60fps ECG buffer pulse monitor.
- **13 Languages:** Arabic, English, German, French, Spanish, Japanese, Korean, Russian, Turkish, Hindi, Indonesian, Portuguese, and Chinese.
