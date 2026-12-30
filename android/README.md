# Belajar AI Android

Android wrapper for the existing AI Lab learning website.

## Implementation

- Native host: Kotlin + Android WebView.
- Website: the original `AI.html`, copied unchanged to `app/src/main/assets/www/index.html`.
- Local website delivery through AndroidX `WebViewAssetLoader`.
- Browser storage (DOM storage/localStorage) remains enabled so learning progress and assessment history stay on the device.
- External links are opened by Android instead of navigating away inside the app.
- Android Back returns to the website's Beranda view before exiting.
- Minimum Android version: Android 6.0 (API 23).
- Target SDK: 35.

## Build

Requires JDK 17 and Gradle 8.9.

```bash
gradle assembleDebug
```

APK output:

```
app/build/outputs/apk/debug/app-debug.apk
```

## Notes

The website is bundled in the APK and its learning/assessment logic does not require a hosted website. Google Fonts are external resources, so the system font fallback is used when offline. Updating the website requires copying the updated source HTML into the Android assets and releasing a new APK.
