&#x20;\<p align="center">   \<img src="Android/src/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="Mobile Server App Icon" width="112" /> \</p>

\<h1 align="center">Mobile Server — Android 10 / Redmi Note 7S Edition\</h1>

\<p align="center">
&#x20; Turn your Android 10+ phone into a private, offline-capable, OpenAI-compatible local AI server.\<br />
&#x20; Fork maintained by \<strong>Subham Kumar Prusty\</strong> (\<a href="[https://github.com/TomBytee](https://github.com/TomBytee)">@TomBytee\</a>) · \<a href="[https://github.com/tombytee-lab/ai-server-note7s-build](https://github.com/tombytee-lab/ai-server-note7s-build)">tombytee-lab/ai-server-note7s-build\</a>
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/tombytee-lab/ai-server-note7s-build/releases/tag/v1.0.12-note7s-android10](https://github.com/tombytee-lab/ai-server-note7s-build/releases/tag/v1.0.12-note7s-android10)">\<img src="[https://img.shields.io/badge/Release-v1.0.12--note7s--android10-2563EB?style=flat-square](https://img.shields.io/badge/Release-v1.0.12--note7s--android10-2563EB?style=flat-square)" alt="Release" />\</a>
&#x20; \<img src="[https://img.shields.io/badge/Android-10%2B%20(API%2029)-34A853?style=flat-square](https://img.shields.io/badge/Android-10%2B%20\(API%2029\)-34A853?style=flat-square)" alt="Android 10+ (API 29)" />
&#x20; \<img src="[https://img.shields.io/badge/ABI-arm64--v8a-F6B704?style=flat-square](https://img.shields.io/badge/ABI-arm64--v8a-F6B704?style=flat-square)" alt="arm64-v8a" />
&#x20; \<a href="LICENSE">\<img src="[https://img.shields.io/badge/License-Apache%202.0-EA4335?style=flat-square](https://img.shields.io/badge/License-Apache%202.0-EA4335?style=flat-square)" alt="Apache 2.0" />\</a>
\</p>

---

## 🎥 Watch the Setup & Demo Video

Watch the complete setup guide and live demonstration to see how to turn your Android phone into a local AI server.

[**▶ Watch the Setup & Demo Video**](https://youtu.be/9Dh3kKWFFjg)

---

## 💻 Web App Demo

Want to test it out without writing any code? We have hosted a sleek, glassmorphism-styled web interface for you!

🌐 [**Try the Live Web App Demo**](https://mobile-server-app.web.app/)

Just open the link, paste in your phone's Cloudflare or Ngrok tunnel URL, and start chatting instantly!

(The source code for this web app is also available in the `webapp-demo` folder.)

---

## About This Fork

This repository is an Android 10 (API 29) compatibility fork of [`techjarves/mobile-server`](https://github.com/techjarves/mobile-server) (which itself builds on [`google-ai-edge/gallery`](https://github.com/google-ai-edge/gallery)), adapted and maintained by **Subham Kumar Prusty** (`@TomBytee`) specifically to install and run reliably on older 64-bit devices such as the **Redmi Note 7S** (Snapdragon 660, Android 10, 4 GB RAM, 64 GB storage).

Upstream builds required Android 12 (`minSdk = 31`), preventing installation on Android 10 devices and hitting `POST_NOTIFICATIONS` issues on Android 10–12. All core features and upstream functionality remain intact.

---

## Features

- **OpenAI-Compatible Local API:** Embedded Ktor/Netty server exposing `/health`, `/v1/models`, and `/v1/chat/completions` (plus `/v1/completions`) directly on your phone.
- **Built-in Tunneling:** Expose your local server via **Cloudflare Tunnel** (`libcloudflared.so`) or **ngrok** (`libngrok.so`) without router port forwarding.
- **Background Foreground Service:** Keeps the server and loaded model alive with an ongoing notification and quick stop/unload actions.
- **On-Device Inference:** Powered by LiteRT-LM (`arm64-v8a`, compiled for API 26+) so prompts stay local on your phone.
- **Android 10 Ready:** Tested configuration for API 29 (`extractNativeLibs="true"`, `dataSync` foreground service type, and pre-Android-13 notification guards).

---

## Download & Install

Grab the pre-built APK from the [latest release (`v1.0.12-note7s-android10`)](https://github.com/tombytee-lab/ai-server-note7s-build/releases/tag/v1.0.12-note7s-android10):

| APK                                                                                                                                                          | Size    | Recommended For                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | --------------------------------------------------------------------- |
| [**app-arm64-v8a-release.apk**](https://github.com/tombytee-lab/ai-server-note7s-build/releases/download/v1.0.12-note7s-android10/app-arm64-v8a-release.apk) | \~69 MB | **Redmi Note 7S** & other 64-bit ARM (`arm64-v8a`) Android 10+ phones |
| [app-universal-release.apk](https://github.com/tombytee-lab/ai-server-note7s-build/releases/download/v1.0.12-note7s-android10/app-universal-release.apk)     | \~79 MB | Fallback universal APK for all ABIs                                   |

> **Tip:** Both `libcloudflared.so` and `libngrok.so` are packaged for `arm64-v8a`, so `app-arm64-v8a-release.apk` is the recommended download for Redmi Note 7S.
>
> *Note: The refreshed flat launcher icon in `main` is included in CI builds created after `v1.0.12-note7s-android10`.*

---

## What Was Fixed for Android 10 (Redmi Note 7S)

- Lowered `minSdk` / `android:minSdkVersion` from **31 (Android 12)** to **29 (Android 10)** in `build.gradle.kts`, main `AndroidManifest.xml`, and `worker/AndroidManifest.xml`.
- Fixed `checkNotificationPermissionAndStartDownload` in `Utils.kt` so model downloads start immediately on Android 10–12 instead of silently exiting on the `POST_NOTIFICATIONS` check.
- Guarded the `POST_NOTIFICATIONS` runtime check in `DownloadRepository.kt` with `Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU` so completion notifications work properly on Android 10.
- Verified `arm64-v8a` native libraries against Android 10 (API 29): `liblitertlm_jni.so` targets API 26 (`LIBC_O`), and `libcloudflared.so` / `libngrok.so` are statically linked `aarch64` executables executed from `nativeLibraryDir` with `android:extractNativeLibs="true"`.
- Added GitHub Actions APK artifact uploads ([`build_android.yaml`](.github/workflows/build_android.yaml)) and automated release publishing ([`publish_release.yaml`](.github/workflows/publish_release.yaml)).
- Refined the app launcher icon across all densities to match the flat geometric 2×2 style with a cleaner blue server-rack mark.

---

## Tips for Redmi Note 7S (4 GB RAM / 64 GB Storage)

- **Choose smaller quantized models:** Prefer **Gemma3-1B-IT q4** (\~555 MB download, \~2 GB peak RAM) over larger 3B–4B models to avoid low-memory kills.
- **GPU vs CPU backend:** If a model fails to initialize on the Adreno 512 GPU backend, switch its accelerator to **CPU** in the model settings.
- **Watch free storage:** Keep a few GB free for model weights and temporary download files.

---

## Use Cases

- **Local AI Coding Assistant:** Point [Continue.dev](https://continue.dev) or any OpenAI-compatible client to your phone's local URL or Cloudflare/ngrok tunnel URL.
- **Private Smart Home Integration:** Connect to Home Assistant or local scripts using standard `/v1/chat/completions` requests.
- **Browser Chat UI:** Connect any OpenAI-compatible web client directly to your phone.

---

## Build from Source

### Prerequisites

- Android SDK 35 (`compileSdk = 35`, `minSdk = 29`, `targetSdk = 35`)
- JDK 17–21 (CI uses Temurin JDK 21)

### Command Line

```bash
git clone https://github.com/tombytee-lab/ai-server-note7s-build.git
cd ai-server-note7s-build/Android/src
chmod +x gradlew
./gradlew :app:assembleRelease
```

Split APKs are written to:

```text
Android/src/app/build/outputs/apk/release/
```

### Android Studio

1. Open the `Android/src` folder in Android Studio.
2. Sync Gradle and build the `debug` or `release` variant.

See [Android/README.md](Android/README.md) and [DEVELOPMENT.md](DEVELOPMENT.md) for additional notes.

---

## Maintainer & Credits

- **Fork Maintainer (Android 10 / Redmi Note 7S edition):** **Subham Kumar Prusty**
  - GitHub / Social: **@TomBytee** ([github.com/TomBytee](https://github.com/TomBytee))
  - Repository: [tombytee-lab/ai-server-note7s-build](https://github.com/tombytee-lab/ai-server-note7s-build)
- **Upstream Fork:** [`techjarves/mobile-server`](https://github.com/techjarves/mobile-server) — built-in Ktor OpenAI-compatible server, Cloudflare/ngrok tunnel integration, and ABI split setup.
- **Original Project:** [`google-ai-edge/gallery`](https://github.com/google-ai-edge/gallery) by Google LLC — original Android app architecture and LiteRT-LM on-device inference UI.

See [NOTICE](NOTICE) for full attribution details.

---

## License

Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) for details.
