# Android Development Scope

This document is the source of truth for platform scope on this development branch.

## Product target

The deliverable for this branch is an installable Android APK. Windows and desktop Linux builds, installers, bundles, packaging, and release artifacts are out of scope. Do not spend development time on them unless the owner explicitly changes the target.

The current validation target is Android ARM64 (arm64-v8a) using:
- Android SDK platform 35
- Android Build Tools 35.0.0
- Android NDK 28.1.13356709
- Java 17
- The Gradle wrapper shipped in this repository

The current CI workflow is .github/workflows/android.yml. It must be the only platform build workflow triggered by pushes to this development branch.

## Android-specific files and directories

### App build, packaging, and Android toolchain

- android/Android.mk
- android/AndroidManifest.xml
- android/build.gradle
- android/gradle.properties
- android/gradle/wrapper/
- android/gradlew
- android/make.sh
- android/make_deps.sh
- android/generate_assets.sh
- android/ANDROID.md
- android/src/main/java/
- android/icon*.png, android/icon_adaptive_*.png, android/banner.png
- cmake/Toolchain-android.cmake
- .github/workflows/android.yml
- tools/android_builder.sh

### Android-specific native entry points and platform adapters

- src/main_android.cpp
- src/io/assets_android.cpp
- src/io/assets_android.hpp
- src/states_screens/dialogs/init_android_dialog.cpp
- src/states_screens/dialogs/init_android_dialog.hpp
- src/utils/progress_bar_android.cpp
- src/utils/progress_bar_android.hpp
- lib/irrlicht/source/Irrlicht/CIrrDeviceAndroid.cpp
- Android-specific SDL sources and Gradle integration under lib/sdl2/

### Android UI and touch assets

- data/gui/dialogs/android/
- data/gui/icons/android/
- data/skins/*/data/gui/icons/android/

### Android native dependencies

The Android dependency build consumes source dependencies extracted into lib/ from the SuperTuxKart Android dependency archive. The Android dependency builder creates ABI-specific outputs under android/deps-<ABI>/ and Android runtime libraries under android/mesa/<ABI>/.

Do not treat every file under lib/ as Android-only: most libraries are shared or contain platform-specific subdirectories. Keep dependency patches limited to the exact Android build path and pin external source revisions where reproducibility requires it.

## Shared source policy

The engine and most of src/, lib/, data/, and cmake/ are shared across platforms. They are not Android-owned merely because Android uses them.

A shared file may be changed only when:
1. The fix is required for Android functionality or fixes a real cross-platform defect in shared game logic.
2. The change preserves non-Android behavior, using existing platform guards where appropriate.
3. It is reviewed for side effects on the Android target and does not add Windows/Linux work to this branch.

Do not move shared files into android/. Build files, source paths, asset paths, and conditional compilation depend on their current locations. This document groups their ownership and review rules without changing those paths.

## Explicitly out of scope

- .github/workflows/windows.yml and Windows packaging/installer steps
- .github/workflows/linux.yml and desktop Linux packaging
- Windows MSVC, MinGW, Linux desktop, and cross-platform desktop bundle work
- Changes made solely to improve Windows/Linux builds
- Windows or Linux ZIP artifacts

Do not add this development branch to the push triggers of the Windows or Linux workflows. Keep those workflows available for upstream/default-branch use and manual invocation, but do not use them for this Android-focused branch.

## Required Android validation before delivery

1. Download and prepare the matching game assets.
2. Build all required ARM64 native dependencies and fail immediately if any required static or runtime library is missing.
3. Build the Android debug APK.
4. Verify that the APK exists, is non-empty, is a valid ZIP, and has the expected package metadata and ARM64 ABI.
5. Install and launch the APK on an Android device or emulator and verify startup, assets, touch controls, audio, and at least one complete race.
6. Only after those checks pass, prepare the final APK artifact for delivery.

A successful native dependency build alone is not an APK build. A successfully packaged APK alone is not proof of correct gameplay; device/emulator testing is still required.