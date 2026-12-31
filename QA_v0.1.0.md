# QA audit — Sleek Launcher Reborn v0.1.0

- Fresh project `./sleek-launcher-reborn/`, package
  `com.sleeklauncherreborn.app`, versionCode 1 / versionName 0.1.0.
  No old launcher project/files/memory read or reused.
- Build: aapt2 + javac (UTF-8) + d8 + zipalign + apksigner, clean.
  Only deprecation note (overridePendingTransition-era APIs).
- `apksigner verify`: Verifies, v2 + v3 true, 1 signer (new debug key,
  kept in project for installs-over).
- `aapt2 dump badging`: label "Sleek Launcher Reborn", minSdk 26,
  targetSdk 34, sole permission SET_WALLPAPER, no INTERNET.
- Manifest xmltree: HOME + DEFAULT + LAUNCHER categories present,
  exported singleTop activity, `<queries>` MAIN/LAUNCHER for drawer.
- Settings audit — every control has a read site and visible effect:
  cols (home/drawer/preview grids), icon_dp (cell size), labels,
  accent (search/dock/banner/swatches), anims (fade/rise/banner),
  root_enabled (gates root card body), favorites (home + dock),
  wallpaper picker (WallpaperManager.setStream), reset (clears prefs).
- Root: single `su -c id` call site, only inside explicit-tap handler,
  15s timeout, granted/denied/timeout/missing all handled with text
  result. No background/boot/launch su. Root off by default.
- Crash guards: app loading, launch, app-info, wallpaper set, root
  check all try/caught with user-visible messages. Back on home is a
  no-op (launcher behavior); back from drawer/settings returns home.
- Previews: portrait 540x1170 mock renders in `previews/`
  (home/drawer/settings) — design previews, not device screenshots.
- Untested on device: install, default-home selection, drawer app
  list on real ROM, wallpaper set, root grant flow, gesture nav insets.
