# Commander-os.1

The Fleet Commander Android app, as it was uploaded: the project is not unpacked in this repository, it sits whole inside a zip.

## What is here

`.github/workflows/FleetCommanderAndroid (1).zip` - 99 KB, 56 files, dated 2026-08-09. Inside it is a complete Android Studio project, `FleetCommanderAndroid/`:

- `build.gradle.kts`, `settings.gradle.kts`, `gradle/wrapper/`
- `app/build.gradle.kts` - `namespace` and `applicationId` `com.mosaab.fleetcommander`, `versionName` 1.0
- `app/src/main/java/com/mosaab/fleetcommander/MainActivity.kt` (11 KB) - a WebView app that serves `app/src/main/assets/www/` through `WebViewAssetLoader`
- `app/src/main/assets/www/index.html` (68 KB) - the UI, `<title>Fleet Commander OS | النظام المتكامل</title>`
- `app/src/main/res/` - launcher icons and `xml/file_paths.xml`
- its own `.github/workflows/build-apk.yml`, which builds a debug APK when that folder is uploaded as a repository

The zip's own header calls the project `MSB-2026-0002 · Fleet Commander OS · built for Mosaab` and explains the upload-then-download-the-APK steps.

## Why this matters

A zip is not a project. GitHub cannot build it, Actions cannot see inside it, and a clone of this repository has no buildable source at its root.

To make it a working repository, unzip `FleetCommanderAndroid/` at the root so `build.gradle.kts` and `app/` sit at the top level, and delete the zip in the same commit.

## CI

The only workflow at the repository root was GitHub's starter template: it ran on every push, printed "Hello, world!", and did nothing else. It is removed in the same change as this README.
