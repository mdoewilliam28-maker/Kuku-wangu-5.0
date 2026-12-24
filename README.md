# Kuku Wangu $

Unified Android poultry-records application built from the Kuku Wangu project.

## Current integration build

- Single app name and interface: **Kuku Wangu $**
- Simple egg launcher icon based on the icon in Kuku Wangu 2.2.
- Flock, egg, finance, feeding, health, care and reporting records.
- Local device storage with JSON backup and restore.
- Android file picker support for importing older JSON backups.
- Import support for Kuku Wangu 2.2 and Kuku Wangu 5.0 backup structures.
- Duplicate basic record flows are consolidated into one records area.

## Data migration

The APK files themselves do not contain the private records stored inside the old apps. Before replacing either old app, open its Settings/Backup screen and export a JSON backup. In Kuku Wangu $, open Reports and choose the legacy backup import field.

The importer converts common flock, egg, income/expense, health, vaccination and feeding records. Additional enterprise arrays (customers, stock, staff, orders, batches and feed logs) are retained in the imported backup archive so they are not silently discarded. They are not all exposed as editable screens in this first integration build yet.

Keep both original apps and their backups until you have checked the imported totals.

## Build

A push to `main` or a manual run of **Build Kuku Wangu $ Debug APK** in GitHub Actions runs `gradle assembleDebug` and uploads `app-debug.apk` as the `Kuku-Wangu-Dollar-APK` artifact.

Open the repository's Actions tab, select the latest successful build, and download the artifact.

## Important limitations

- This is an offline-first local-storage app; cloud sync and multi-device sharing are not configured.
- Existing private app data must be exported from the old app and imported; an APK cannot recover another app's private database by itself.
- The first integration build does not yet expose every enterprise module from 5.0 as an editable screen. Enterprise-only imported arrays are retained in the backup archive.
