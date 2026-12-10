# Session archive — undated

### YYYY-MM-DD — short title (commit abc1234)
- Goal:
- Changed: (files/areas)
- Verified: (commands/results)
- Open: (blockers/next steps)
```

---

## 1. What the app is

**Moodora** — offline-first React Native CLI app (`com.moodora.app`). Flow:

`Splash` (logo, ~1.9s) → `MoodSelection` (8 moods, 2-column grid) → `Quotes` (200 quotes per mood,
shuffled, single card with fade/scale animation, "Next" button, banner ad, interstitial every 5 quotes).

- 1600 quotes total in `quotes_bulk.json` (repo root), loaded through `src/features/quotes/data/quotes.ts`.
- No auth/backend. Dark "Noesis" theme (`src/theme/theme.ts`, background `#0B1026`).
- New Architecture + Hermes enabled.

## 2. Stack / versions

- React Native `0.88.0`, React `19.3.0`, TypeScript `^6.0.3`, RN CLI `20.2.0`
- `@react-navigation/native` `7.5.1` + `native-stack` `7.21.0`
- `react-native-google-mobile-ads` `^17.4.0`
- Android: minSdk 24, compileSdk 37, targetSdk 36, buildTools 37.0.0, Kotlin 2.2.0
- `versionCode 2`, `versionName "1.0.1"` (`android/app/build.gradle`); R8 + resource shrinking on for release

## 3. Ads (Android uses real AdMob IDs; iOS still Google TEST ids)

- Config: `src/config/env.ts` — `ads.enabled`, `useRemoteQuotes`, `apiBaseUrl`,
  banner + interstitial unit IDs, `interstitialEveryNQuotes: 5`.
- `src/features/ads/config/adsConfig.ts` — resolves per-platform unit IDs; `__DEV__` forces `TestIds.*`.
- Banner: `src/features/ads/components/AdBanner.tsx` (Quotes footer).
- Interstitial: `src/features/ads/hooks/useInterstitialBreak.ts` + trigger logic in
  `src/features/quotes/screens/QuotesScreen.tsx`. Shows on every 5th "Next", preloaded only,
  advances to the next quote after close, re-loads after `closed`, never retries on error.
- Android manifest has AdMob application ID with `xmlns:tools` + `tools:replace="android:value"`
  (missing it crashed the app on launch — fixed in `5b16ae2`).
- Android: real app ID in `app.json` (`react-native-google-mobile-ads.android_app_id`, injected into the manifest), plus real banner and interstitial unit IDs in `env.ts` (release builds only;
  `__DEV__` still forces test ads).
- iOS `Info.plist` has `GADApplicationIdentifier` (sample test ID); iOS unit IDs are still samples.
- Go-live instructions: `docs/ADS_GO_LIVE.md`.

## 4. Branding / icons

- Source logo: `src/assets/images/logo/moodora_logo.jpg` (1024×1024).
- Splash uses the logo + tagline; the old "NOESIS" wordmark was removed from the splash
  (MoodSelection header still shows "NOESIS").
- Android launcher: adaptive icon `mipmap-anydpi-v26/ic_launcher(.xml|_round.xml)` with
  `drawable-nodpi/ic_launcher_foreground.png`, background `#0B1026` in `values/colors.xml`;
  legacy + round mipmaps regenerated for all densities.
- iOS: all `AppIcon.appiconset` PNG sizes generated + `Contents.json` updated (unverified on Windows).

## 5. Docs

All documentation lives in `docs/`; only `README.md` and `AGENTS.md` stay at the repo root.

- `docs/COMMANDS.md`, `docs/HOW_TO_START_APP.md` (moved from root)
- `docs/ARCHITECTURE.md`, `docs/FEATURES.md`, `docs/SETUP.md`
- `docs/ADS_INTEGRATION.md`, `docs/ADS_GO_LIVE.md`
- `docs/BUILD_SIGNED_APK.md`

## 6. Signing / release builds

- Release signing wired in `android/app/build.gradle`; reads `android/keystore.properties`.
- Release keystore: `android/app/moodora-release.keystore` (alias `moodora`, CN=Moodora, valid ~10000 days).
- Credentials: `android/keystore.properties` (**gitignored** — never commit; back up keystore + password).
- **Backup status: NOT verified (2026-10-29).** Both files exist only on this machine. Back them up to a
  password manager + offline copy before any Play upload. Losing them blocks updates under the same identity.
- Play upload bundle: `release_apk/moodora-1.0.1-vc2.aab` (gitignored).
- Without `keystore.properties`, release falls back to the debug key (installs locally, not for Play).
- `.gitignore` includes `*.keystore`, `*.jks`, `android/keystore.properties`, `/test_apk/`.
- Test APK location: `test_apk/moodora-release.apk` (built and signature-verified with
  `build-tools\36.1.0\apksigner`; `37.0.0`'s `apksigner.jar` is corrupt on this machine).
- Last test APK: 68.6 MB, SHA-256 `C02DB094B00A206C530A3E729DB085480F2FA6B15C7C313C0B94CF5884CFD81A`.
- Release signature differs from debug, so uninstall `com.moodora.app` before switching between
  release and `npm run android` (debug) builds.

## 7. Verification status

- `npm run verify` (typecheck + lint + Jest) passes.
- `assembleDebug`/`installDebug` and `assembleRelease` both succeed.
- Release APK installs and launches on emulator (Pixel_7a, API 37); banner + interstitial show "Test Ad".
- Interstitial verified: ad appears on 5th quote and resumes at `6 / 200`.
- iOS: **not built or verified** (no macOS/Xcode in this environment).

## 8. Environment quirks (Windows/PowerShell)

- `adb`: `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe`; `JAVA_HOME` = Android Studio JBR.
- PowerShell 5.1: no `&&`, no `head`/`tail`/heredocs. Use `Select-Object -Last N`, `Get-Content -Tail`.
- Redirect long build/log output to `C:\Users\Optimus\AppData\Local\Temp\opencode\*.out`.
- Screenshots: `adb shell screencap -p /sdcard/x.png` then `adb pull` (`exec-out > file` corrupts PNG).
- Use `uiautomator dump` + `adb pull` to inspect UI; tap via `adb shell input tap X Y`.
- First Metro bundle after `start:reset` can take ~90s; a white screen then is not a crash.

## 9. Known issues / caveats

- Android uses production AdMob IDs; emulators still get "Test Ad" creatives (AdMob treats them as test devices).
- Splash tagline typo "BREATH. REFLECT. RESET." (should be BREATHE); mood screen header says "NOESIS" not Moodora.
- No in-app privacy policy link yet (Play requires one): https://usman-builds.github.io/moodora-privacy-policy/
- Native SIGILL in Google WebView `onTrimMemory` when the app is backgrounded (reproduced 100% on the
  Android 17 preview emulator `android-37.1 ps16k`, pre-release WebView 149.0.7827.5; also without opening
  Quotes). Originates in the AdMob SDK's WebView, not app code. Unconfirmed on stable devices — check on a
  real phone / stable emulator image and in Play Console vitals.
- `versionCode 1` / `1.0` was uploaded to Play internal testing; `2` / `1.0.1` is built, not yet uploaded.
- Play "deprecated edge-to-edge APIs" notice may persist: our theme params are removed, but React Native 0.88
  `WindowUtil.kt` still calls `statusBarColor`/`navigationBarColor`/`SHORT_EDGES`. Needs an upstream RN update.
- iOS side unverified (icons, Info.plist, pods).
- Root README/AGENTS links point into `docs/`.
- `test_apk/` is intentionally untracked/ignored; the APK is shared manually (cloud/USB), not via GitHub.
- Windows line-ending warnings from Git (`LF will be replaced by CRLF`) are expected, not errors.

## 10. Next steps (ideas)

- **Back up the release keystore + password** (see section 6) — do this before anything else.
- Test real Android ads on a release build on a physical device; add iOS AdMob app/unit IDs when ready.
- Upload `1.0.1` to Play and check the optimization / edge-to-edge notices.
- Later: in-app privacy policy link, fix splash typo + NOESIS header.
- Verify iOS build on macOS.
- Optional: settings screen, favorites/history, share quote, daily quote notification.
- When this log grows: follow the rotation policy at the top of this file.

---

## Session log (newest last — append new entries below)

