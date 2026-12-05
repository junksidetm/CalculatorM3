# Version & Changelog History (`CalculatorM3`)

> Forked from [`gergelyvagujhelyi/CalculatorM3`](https://github.com/gergelyvagujhelyi/CalculatorM3) (`develop` branch, GPL-3.0) into `junksidetm/CalculatorM3`.
> Append-only changelog per workspace rules (`D:\code\GEMINI.md`).

---

### [v1.8.3-expressive - Tablet M3 Expressive Optimization & Signed R8 CI Build] - 2026-12-05 15:12:00 IST
- **Status:** Completed (100% — Verified on `3334d261` Lenovo TB-X304L)
- **Baseline Synced:**
  - Branched from upstream `gergelyvagujhelyi/CalculatorM3` `develop` (`a64c41e`), incorporating post-`v1.8.2` Material 3 Expressive updates (`44304f9` & `a64c41e`).
- **Optimizations Applied (`f8e7222`):**
  - `CalculatorScreen.kt`:
    - Pre-allocated cached `RoundedCornerShape` instances (`CompactRestShape`, `CompactPressedShape`, `NormalRestShape`, `NormalPressedShape`) and snapped scale/shape directly on `Build.VERSION.SDK_INT < Build.VERSION_CODES.S` instead of allocating corner shapes on every spring frame.
    - Enabled tablet portrait inline history (`aspectRatio < 1.6f || screenWidthDp >= 600`) and constrained portrait controls width (`widthIn(max = 560.dp)`) centered horizontally for `800×1280` displays.
    - Gated `ScientificRow` `animateContentSize()`, `DisplaySection` `cursorBlink` infinite transition, and fast preview fade transitions (`tween(60)`/`tween(40)`) for `SDK_INT < S`.
  - `camera/AiMenu.kt` & `camera/ScanComponents.kt`:
    - Gated tile bouncy springs, infinite `shimmer()`, and `rememberPulseScale()` on `Build.VERSION.SDK_INT >= Build.VERSION_CODES.S`.
  - `app/build.gradle.kts` & `.github/workflows/`:
    - Bumped `versionCode = 21`, `versionName = "1.8.3-expressive"`, enabled `isShrinkResources = true` alongside R8 `isMinifyEnabled = true`, added `.github/workflows/build.yml` (`testDebugUnitTest assembleRelease` with GitHub Secrets keystore signing), and moved `ci.yml` emulator `ui-tests` to `workflow_dispatch`.
- **CI/CD & Tablet Verification (`3334d261`, `pid=4565`, `ZERO FATAL ERRORS`):**
  - `CI` run `47504759970` (`unit-tests`, `lint`) and `Build Signed Release APK` run `47504759918` (`f8e7222`) succeeded; `app-release.apk` (`14,463,488` bytes) signed via `D:\code\lenovo\calculatorm3-release.jks`.
  - Installed on `3334d261`, ART-compiled (`speed-profile`), verified keypad taps `7 × 8 =` (`90 frames`, `50th: 20ms`, `90th: 31ms`, `Slow UI thread: 13`, `Slow issue draw commands: 54`, down from `88` on baseline `v1.8.2`) and warm `1 + 2 =` (`50th: 19ms`, `90th: 21ms`, `Slow UI thread: 9`), `0` runtime errors.
