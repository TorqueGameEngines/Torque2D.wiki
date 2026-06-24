> **The build instructions have moved.** Torque2D now uses a single CMake-based build for every platform.
>
> See **[Building from Source](Building)** for the current Android build — the engine is compiled as `libtorque2d.so` through Gradle → CMake (NDK), targeting arm64-v8a, from `engine/compilers/android-studio` (`./gradlew assembleDebug`). The previous Eclipse / `ndk-build` / `Android.mk` workflow is obsolete and has been removed.

---

## Android runtime & scripting notes

> ⚠️ The notes below predate the 4.0 CMake migration and the on-device runtime has **not yet been re-verified**. Treat them as a starting point and confirm against the current engine.

These are platform-specific behaviors to keep in mind when building a game for Android (they are about *running* on Android, not about compiling the engine):

- **Back button:** `main.cs` defines an `androidBackButton` callback (one parameter: true/false for button down/up). By default it quits Torque when pressed; override it to suit your game.
- **Splash screen:** the splash is a Java dialog that must be dismissed from script. Call `hideSplashScreen()` when your game has finished loading.
- **Fonts:** fonts work from desktop-generated cache, from on-device system fonts (which vary by device/Android version), and from custom TTFs dropped into `assets/fonts`. On-device font lookup is by partial name (e.g. "Droid" matches the first device font containing that word). Call `dumpFontList()` to print available fonts to LogCat.
- **Lifecycle callbacks:** Android delivers three platform callbacks in addition to `androidBackButton` — `onAndroidResignActive` (app sent to background), `onAndroidBecomeActive` (app regains focus), and `onAndroidWillTerminate` (fired before the general `onExit`, before shutdown). The engine does **not** auto-pause audio when backgrounded; script that yourself.
