# Kuku Wangu 5.0 Android

Android WebView wrapper for the existing Kuku Wangu poultry manager web app.

## Build
GitHub Actions runs on pushes to main or manually from Actions → Build Kuku Wangu 5.0 Debug APK.
The workflow builds `app-debug.apk` and publishes it as the `Kuku-Wangu-5.0-APK` artifact.

## Important
This package currently wraps the existing offline-first web app. It does not yet implement the Supabase sign-in/employee-management UI or cloud sync. Existing browser localStorage data is not automatically migrated from another app installation.
