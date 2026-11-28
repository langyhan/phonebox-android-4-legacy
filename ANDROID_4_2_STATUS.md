# Android 4.2 (API 17) compatibility status

**Status: not supported yet. This branch is an assessment, not an Android 4.2 APK.**

The upstream PhoneBox Android app currently targets Android 5.0+ (minimum API 21). Do not lower `minSdk` to 17 by itself: that would claim support without making the application runnable on Jelly Bean.

## Why a real port is needed

- `androidx.webkit:webkit:1.12.1` and the current application source rely on API 21-era Android/WebView capabilities. `WebViewAssetLoader`, modern `WebResourceRequest` interception, and `evaluateJavascript` are not available in the stock Android 4.2 WebView/API surface.
- The panel uses JavaScript modules and modern JavaScript syntax. Android 4.2's bundled WebView is substantially older and cannot be assumed to run the current panel. This affects the editor-independent phone UI, not just presentation.
- The Kotlin/Android build and app use modern platform APIs and Java 17 bytecode/tooling. An API-17 build needs a deliberate compatibility layer and API guards, not just a Gradle setting change.
- Android 4.2's TLS and CA store are obsolete. Wi-Fi pairing and TLS certificate pinning must be tested against a current desktop agent without disabling TLS verification or weakening pairing checks.

## Required work before declaring support

1. Implement a separate Jelly Bean Android shell using APIs and dependencies that can actually run on API 17; retain the existing API 21+ app unchanged.
2. Replace or transpile the panel's ES modules and unsupported JavaScript/CSS features for the legacy WebView, with automated compatibility checks.
3. Provide a secure local asset origin and request interception/proxy implementation compatible with API 17. Preserve the existing panel-origin restrictions, pairing validation, TLS pinning, and USB key protections.
4. Review every app API and manifest component for API 17 availability. Make optional modern features unavailable gracefully rather than invoking unsupported classes or permissions.
5. Build with the documented toolchain, run unit/lint checks, and test the APK on an Android 4.2 device/emulator with a current desktop agent over both ADB USB and Wi-Fi pairing.
6. Document known feature limitations and publish an APK only after those tests pass.

## Current supported build

The regular Android build remains API 21+ and uses the upstream PhoneBox desktop agent. See [the development guide](docs/DEVELOPMENT.md) for build instructions. The `minSdk = 21` setting is intentionally unchanged until the port and tests above are complete.
