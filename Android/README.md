# Mobile Server — Android (Android 10 / Redmi Note 7S Fork)

Android 10 (API 29) compatible build of Mobile Server, maintained by **Shubham Kumar Prusty** ([@TomBytee](https://github.com/TomBytee)) at [tombytee-lab/ai-server-note7s-build](https://github.com/tombytee-lab/ai-server-note7s-build).

Based on [`techjarves/mobile-server`](https://github.com/techjarves/mobile-server) and [`google-ai-edge/gallery`](https://github.com/google-ai-edge/gallery) (Apache 2.0).

## Build

Requires Android SDK 35 and JDK 17–21 (`minSdk = 29`, `targetSdk = 35`).

```bash
cd src
chmod +x gradlew
./gradlew :app:assembleRelease
```

### Split ABI Outputs

The build produces architecture-specific APKs to reduce install size and keep native tunnel binaries cleanly extracted (`android:extractNativeLibs="true"`):

| APK | Size | Target |
|-----|------|--------|
| `app-arm64-v8a-release.apk` | ~69 MB | **Redmi Note 7S** & 64-bit ARM (`arm64-v8a`) Android 10+ devices |
| `app-armeabi-v7a-release.apk` | ~35 MB | Older 32-bit ARM devices (without `arm64-v8a` tunnel binaries) |
| `app-universal-release.apk` | ~79 MB | Fallback for all devices |

Outputs are located at:
```text
src/app/build/outputs/apk/release/
```
