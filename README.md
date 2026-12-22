# Scavenging Runner — Android project

Portrait Android WebView wrapper for the existing Scavenging Runner V1.0 HTML5 game.

## Target
- Android 15 / API 35 target
- Minimum Android 6.0 / API 23
- Portrait, immersive full-screen gameplay
- Offline game assets bundled in `app/src/main/assets/index.html`
- WebView DOM storage enabled so coins, unlocked heroes and best score persist on-device

## Build APK in Android Studio
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`ScavengingRunnerAndroid`) as an existing project.
3. Allow Gradle sync and install any prompted Android build tools.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

For a signed release APK, use **Build → Generate Signed Bundle / APK** and create a signing key.

Package: `com.scavengingox.runner`

## Phase 2 visual and feel upgrade
- Animated running stride, arm swing, crouched slide pose, and jump shadow scaling.
- Layered jungle foliage, floating pollen motes, brighter coin highlights, and extra character details.
- Pause/resume and automatic pause when the app is backgrounded.
- Lightweight synthesized coin, jump, slide, pause, and collision sounds; no audio files required.
- Preserved the three-lane gameplay, hero roster, coin costs, unlock flow, and `scavengingRunnerSave` storage key.
- Canvas pixel ratio capped at 1.5 for balanced mobile rendering.

The APK still needs to be built with the Android Gradle toolchain. This package is source code, not a compiled APK.
