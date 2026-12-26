<p align="center">
  <img src="./assets/banner.png" alt="FrameX by ZeroLab — Instant Replay for Android" width="100%" />
</p>

<h1 align="center">FrameX by ZeroLab</h1>

<p align="center">
  <strong>Save what just happened on your screen, after it happens.</strong><br/>
  Created by <strong>ZeroLab</strong> • Rolling-buffer Instant Replay for Android 10–16 • 100% Offline • Saves in under 0.5s
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%2010%E2%80%9316-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android 10-16" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-00b4d8?style=flat-square&logo=shield&logoColor=white" alt="100% Offline" />
  <a href="https://github.com/zerolabstudios-ai/FrameX/releases/latest"><img src="https://img.shields.io/github/v/release/zerolabstudios-ai/FrameX?style=flat-square&color=2563EB&label=Version" alt="Latest Version" /></a>
  <a href="https://github.com/zerolabstudios-ai/FrameX/releases"><img src="https://img.shields.io/github/downloads/zerolabstudios-ai/FrameX/total?style=flat-square&color=10B981&label=Downloads" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Languages-13%20Locales-6366F1?style=flat-square" alt="13 Languages" />
</p>

<p align="center">
  <a href="https://github.com/zerolabstudios-ai/FrameX/releases/download/v1.0.3/FrameX_v1.0.3_Release.apk">
    <img src="https://img.shields.io/badge/⬇%20Direct%20APK%20Download%20(v1.0.3%20·%205.12%20MB)-2563EB?style=for-the-badge" alt="Direct APK Download v1.0.3" />
  </a>
  &nbsp;
  <a href="https://framex-app.vercel.app">
    <img src="https://img.shields.io/badge/Official%20Website-0A1020?style=for-the-badge" alt="Official Website" />
  </a>
  &nbsp;
  <a href="https://github.com/zerolabstudios-ai/FrameX/releases/latest">
    <img src="https://img.shields.io/badge/Release%20Notes-10B981?style=for-the-badge" alt="Release Notes" />
  </a>
  <a href="https://www.virustotal.com/gui/file/03ccb85a97b5f44acb63c132b11596c76089a9123aad63d8d98f05ad69e6e064">
    <img src="https://img.shields.io/badge/VirusTotal-0%2F68%20Clean-22c55e?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal 0/68 Clean" />
  </a>
</p>

---

## Preview

<p align="center">
  <img src="./assets/preview.gif" alt="FrameX Instant Replay Demo" width="280" />
  &nbsp;&nbsp;&nbsp;
  <img src="./assets/screen-home.png" alt="FrameX Live Buffer UI" width="220" />
  &nbsp;&nbsp;&nbsp;
  <img src="./assets/screen-clips.png" alt="FrameX Clips Gallery" width="220" />
</p>

<p align="center">
  <img src="./assets/screen-radial.png" alt="FrameX Floating Bubble & Radial Menu" width="220" />
  &nbsp;&nbsp;&nbsp;
  <img src="./assets/screen-health.png" alt="FrameX Device Health 95/100 & Optimal Preset" width="220" />
</p>

---

## How Rolling Buffer Works

Regular screen recorders force you to hit record beforehand and fill your storage with hours of empty footage. **FrameX** runs a lightweight circular ring buffer in the background that continuously holds only the last **15 or 30 seconds** (and up to 15 minutes in Pro).

Whether a message vanishes, a feed refreshes before you catch a post, a funny moment happens on a call, or you land a clutch in PUBG, CODM, or Free Fire: tap the floating bubble once and FrameX writes the last buffer window directly to `Movies/FrameX` in under **0.5 seconds**.

<div dir="rtl">

### ملخص سريع بالعربي

بدل ما تسجّل الشاشة بالساعات وتملى مساحة الموبايل بفيديوهات فاضية، **FrameX** بيشتغل بنظام **الذاكرة الحلقية (Rolling Buffer)** في الخلفية ويحتفظ بآخر **15 أو 30 ثانية** بس بشكل متواصل. أول ما تحصل لقطة مهمة على الشاشة — سواء رسالة اتمسحت، بوست اختفى، لحظة مضحكة، أو كلتش في لعبة — تضغط ضغطة واحدة على الفقاعة العائمة، والفيديو يتحفظ فوراً في `Movies/FrameX` في أقل من **0.5 ثانية** بصوت داخلي ومايك وبدون إنترنت نهائياً.

</div>

---

## Features

| Feature | Details |
| :--- | :--- |
| **Instant Replay Ring Buffer** | Continuous background `ForegroundService` (`15s` / `30s` free; `60s`, `5m`, `10m`, `15m` in Pro). Saves clips in `< 0.5s`. |
| **4 Audio Modes** | Internal Device / Game Audio, Microphone, Internal + Mic/Headset mixing with gain control, or Mute. Auto-mutes mic during active phone calls. |
| **Floating Bubble & QS Tile** | Customizable floating overlay button plus an Android Quick Settings tile so you can trigger saves over any app. |
| **Built-in Lossless Trimmer** | Review clips inside the Clips tab and trim start/end points without re-encoding or losing sharpness. |
| **Liquid Glass 120Hz UI** | Built with Jetpack Compose, live 60fps ECG buffer pulse monitor, and instant Keep-Alive tab switching. |
| **Thermal & Battery Guards** | Steps down bitrate automatically if device temperature spikes, plus optional Auto Do-Not-Disturb while buffering. |
| **13 Built-in Languages** | Arabic, English, German, French, Spanish, Japanese, Korean, Russian, Turkish, Hindi, Indonesian, Portuguese, and Chinese. |

---

## Privacy & Security (100% Offline)

FrameX operates completely on your device. This is enforced at the Android OS level:

- **Zero `INTERNET` permission:** `android.permission.INTERNET` is absent from `AndroidManifest.xml`. The app physically cannot open network sockets, upload clips, or send telemetry.
- **Local storage only:** Saved videos go straight to your device's `Movies/FrameX` folder and stay under your control.
- **Zero ads & zero accounts:** Install the APK and start buffering immediately.
- **Transparent permissions:** Only requests standard Android permissions required for capture (`MediaProjection`, `ForegroundService`, `RECORD_AUDIO`, and `SYSTEM_ALERT_WINDOW` for the floating bubble).
- **Hardened release build:** Signed with APK Signature Scheme v3, `allowBackup=false` with strict data extraction rules, full R8 shrinking/obfuscation, and runtime tamper verification.

<div dir="rtl">

### الخصوصية والأمان (100% بدون إنترنت)

- التطبيق **لا يطلب صلاحية الإنترنت (`INTERNET`)** في نظام أندرويد من الأساس — يعني مستحيل يرفع أي فيديو أو يبعت أي بيانات لأي سيرفر.
- كل المقاطع بتتحفظ محلياً على جهازك فقط داخل مجلد `Movies/FrameX`.
- بدون تسجيل حساب، بدون تتبع، وبدون أي إعلانات.

</div>

---

## Direct Installation (Android 10+)

1. Download the signed APK from **[GitHub Releases (Latest)](https://github.com/zerolabstudios-ai/FrameX/releases/latest)** (`FrameX_v1.0.3_Release.apk`, `5.12 MB`) or **[framex-app.vercel.app](https://framex-app.vercel.app)**.
2. Open the downloaded `.apk` file and allow **"Install unknown apps"** for your browser/file manager if prompted.
3. Launch **FrameX**, grant the **Display over other apps** and **Screen capture** permissions, pick your buffer duration (`15s` or `30s`), and tap **Start Replay Buffer**.
4. *(Recommended)* Tap **Allow** on the Unrestricted Battery prompt so your phone's OEM battery manager keeps the background buffer alive during heavy apps or games.

### Fixing "Restricted setting" on Android 13 / 14 / 15 / 16

If Android grays out **Display over other apps** with *"Controlled by restricted setting"* (a standard Android security prompt for sideloaded APKs):

1. Open your phone's **Settings → Apps → FrameX**.
2. Tap the **⋮ menu** (top-right corner) or the **"Remove restriction?"** banner at the top/bottom of the App Info page.
3. Choose **Allow / Remove restricted settings** (confirm with PIN/fingerprint if asked).
4. Return to **FrameX** and toggle **Display over other apps** ON to enable the Floating Bubble.

<div dir="rtl">

### حل مشكلة التقييد في أندرويد 13 / 14 / 15 / 16 (`Restricted setting`)

لو ظهرلك إن صلاحية **«الظهور فوق التطبيقات»** مقيدة أو مقفولة بسبب التثبيت من خارج المتجر، حلها في ثانيتين:

1. افتح **إعدادات الموبايل ← التطبيقات ← FrameX**.
2. اضغط على **القائمة (⋮)** أعلى الشاشة، أو اضغط على تنبيه **«إلغاء التقييد / Remove restriction»**.
3. اختار **السماح بالإعدادات المقيّدة / Remove**.
4. ارجع لـ **FrameX** وفعّل صلاحية **الزرار العائم** بشكل طبيعي.

</div>

**Verify APK Integrity (SHA-256)**

```text
File:       FrameX_v1.0.3_Release.apk
Package ID: com.zerolab.framex (versionCode 4)
Size:    5,372,822 bytes (5.12 MB)
SHA-256: 03ccb85a97b5f44acb63c132b11596c76089a9123aad63d8d98f05ad69e6e064
```

**VirusTotal Scan (`0 / 68` Clean):** [View Official VirusTotal Report](https://www.virustotal.com/gui/file/03ccb85a97b5f44acb63c132b11596c76089a9123aad63d8d98f05ad69e6e064)

---

## Free vs. Pro

| Tier | Included |
| :--- | :--- |
| **FrameX Free** | `15s` & `30s` buffers, `720p/60fps` & `1080p/60fps` (H.264), all 4 audio modes, Floating Bubble, Lossless Trimmer, 13 languages, zero ads. |
| **FrameX Pro** *(Coming Soon)* | `60s`–`15m` buffers, `90 FPS` & `2K 1440p`, H.265/HEVC encoding, watermark toggle, 6 UI themes, 6 bubble skins, and 10 switchable app icons. |

---

## Feedback & Community

- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/zerolabstudios-ai/FrameX/issues)
- **Website:** [framex-app.vercel.app](https://framex-app.vercel.app)
- **YouTube:** [ZeroLab Channel](https://www.youtube.com/channel/UClkbZWA-_uqz6NRFFUb0mgA)
- **TikTok:** [@zero.labs5](https://www.tiktok.com/@zero.labs5)
- **Instagram:** [@zerolabstudios](https://www.instagram.com/zerolabstudios/)
- **Contact:** `zerolabstudios@gmail.com`

---

<p align="center">
  Built by <strong>ZeroLab</strong>
</p>
