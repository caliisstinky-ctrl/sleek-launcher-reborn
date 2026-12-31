# Sleek Launcher Reborn

First test build **v0.2.0** (`com.sleeklauncherreborn.app`), built from scratch.

Minimal by default, powerful by choice: clean AMOLED home with clock, search,
pinned favorites and a dock; searchable app drawer with staggered icon fade-in;
long-press home editor; settings with sticky live preview (grid columns, icon
size, labels, accent, animations); wallpaper image picker; optional root /
KSUWebUI section, off by default, root checked only on explicit tap.

## Install
Install `sleek-launcher-reborn-v0.2.0.apk`, then set it as Home app
(Settings → Apps → Default apps → Home app) or pick it when pressing Home.

## Build
`./build.sh` — manual aapt2/javac/d8/zipalign/apksigner pipeline,
JDK 17 + Android SDK 34 via JAVA_HOME/ANDROID_HOME (see Setup below). Debug-signed; successive
builds keep the same key so they install over this one.

## Not yet / untested
- Untested on a real device (first test build).
- Dynamic wallpaper APIs planned for beta; v0.2.0 has the image picker only.
- KSUWebUI: host preview surface + explicit-tap root check only; real module
  WebUI loading needs on-device testing with Magisk/KernelSU setups.
- Beta goal: feedback from at least 50 testers before calling it finished.

Credit: Cali.

## Setup / build

Credit: Cali.

Requirements: JDK 17+, `zip`, and the Android SDK with platform
`android-34` and build-tools `34.0.0`. Point the scripts at your SDK with
`ANDROID_HOME` (or `ANDROID_SDK_ROOT`); `JAVA_HOME` is optional if `javac`
is on your `PATH`.

```sh
export ANDROID_HOME="$HOME/Android/Sdk"   # adjust to your SDK location
./setup.sh --check   # verify JDK + Android SDK only
./setup.sh           # verify, then build via build.sh / Gradle if present
```

If the executable bit was not preserved when this repo was pushed/uploaded,
run `chmod +x setup.sh build.sh` first, or invoke them as `bash setup.sh`.

The build is debug-signed with a locally generated debug keystore
(`debug.keystore`, git-ignored — never commit a real signing key). The
resulting APK is written under `build/` (or
`app/build/outputs/apk/debug/` for the manual/Gradle layout).
