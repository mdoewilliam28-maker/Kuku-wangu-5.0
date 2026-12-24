# Kuku Wangu 5.0 — Offline Android build

This Android package wraps the existing Kuku Wangu web interface in an Android WebView.

## Offline-first / no account login
- No sign-in screen, account creation, employee authentication, or online login is included.
- The app opens directly to the existing interface.
- The existing app's local/offline behavior is retained as far as provided by its HTML/JavaScript source.
- No cloud sync or cross-device data sharing is included in this offline build.

## Build
A push to main or a manual run of **Build Kuku Wangu 5.0 Debug APK** in GitHub Actions runs `gradle assembleDebug` and uploads `app-debug.apk` as the `Kuku-Wangu-5.0-APK` artifact.

## Important
This is a packaging build of the existing interface, not a verified feature-complete enterprise rewrite. Test data entry, persistence, backup/export, and Android compatibility on-device before relying on it. Keep the original APK and its data until the new build is tested.
