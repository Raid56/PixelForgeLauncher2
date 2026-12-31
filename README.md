# PixelForge Launcher

A starter Android HOME launcher with a Rust/JNI core.

## Implemented in this starter
- Android HOME activity declaration and HOME role request.
- Installed launcher-app discovery and app launching.
- App drawer with search.
- Hide apps (launcher-level hiding only).
- Configurable 3–8 column grid.
- Toggleable dock and search entry point.
- System-following light/dark Material 3 theme.
- Rust JNI library for grid validation and app-name filtering, with Kotlin fallback.

## Not yet implemented
The requested icon-pack application, real AppWidgetHost widget placement, folders,
gesture action mapping, notification-listener badges, secure app-lock flow, wallpaper
effects, and backup/restore are not complete in this starter. The settings screen
identifies these as extension modules rather than pretending they work. They require
additional Android components, permission/role flows, and testing on device/OEM builds.

## Requirements
- Android Studio Ladybug or newer
- JDK 17
- Android SDK Platform 35
- Android NDK (for Rust build)
- Rust stable and cargo-ndk (for native library)

## Open and build
1. Open this folder in Android Studio.
2. Let Gradle sync and install the requested SDK components.
3. To build the Rust library, install targets and cargo-ndk:
   ```bash
   rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
   cargo install cargo-ndk
   ```
4. Set `ANDROID_NDK_HOME` to your installed NDK path.
5. Run `bash scripts/build-rust.sh` from the project root.
6. Build the APK from Android Studio using **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   Alternatively, after installing Gradle locally, generate a wrapper with `gradle wrapper`,
   then run `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).
7. APK output:
   `app/build/outputs/apk/debug/app-debug.apk`

If you skip the Rust build, the Kotlin fallback keeps the starter launcher functional.
To install the APK:
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
Then press Home and select PixelForge Launcher, or use Settings > Apps > Default apps > Home app.

## Notes
- Android 10+ is targeted (minSdk 29).
- Android and device manufacturers control some behavior. A third-party launcher cannot
  replace the system UI, status bar, lock screen, or navigation system.
- App hiding here only hides entries inside PixelForge; it does not disable or secure
  the installed apps.
- Do not treat the starter's app hiding as a security feature.
