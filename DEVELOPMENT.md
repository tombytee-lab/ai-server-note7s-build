# Development notes

> **Fork maintainer:** Shubham Kumar Prusty ([@TomBytee](https://github.com/TomBytee)) — [tombytee-lab/ai-server-note7s-build](https://github.com/tombytee-lab/ai-server-note7s-build) (Android 10 / API 29 edition).

## Build app locally

To successfully build and run the application through Android Studio, you need to configure it with your own HuggingFace Developer Application ([official doc](https://huggingface.co/docs/hub/oauth#creating-an-oauth-app)). This is required for gated model download functionality to work correctly.

After you've created a developer application:

1. In [`ProjectConfig.kt`](Android/src/app/src/main/java/com/server/edge/gallery/common/ProjectConfig.kt), replace the placeholders for `clientId` and `redirectUri` with the values from your HuggingFace developer application.

2. In [`app/build.gradle.kts`](Android/src/app/build.gradle.kts), modify the `manifestPlaceholders["appAuthRedirectScheme"]` value to match the redirect URL you configured in your HuggingFace developer application.

## Target compatibility

- `minSdk = 29` (Android 10)
- `compileSdk = 35` / `targetSdk = 35`
- Primary test target: **Redmi Note 7S** (`arm64-v8a`, Snapdragon 660, 4 GB RAM, 64 GB storage)
