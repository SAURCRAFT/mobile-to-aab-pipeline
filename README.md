# Capacitor Android Cloud CI (Mobile-to-AAB Pipeline)

Build signed Play Store `.aab` bundles and `.apk` files from any React + Capacitor project directly in GitHub Actions—no laptop or local Android Studio required.

## Features
- **On-Demand Builds:** Triggers on `workflow_dispatch` or commits containing `[build-apk]` to save CI minutes.
- **Zero-PC Workflow:** Designed for developers shipping from mobile/Termux.
- **Play Store Ready:** Compiles both `assembleDebug` (`.apk` for quick testing) and signed `bundleRelease` (`.aab` for Google Play Console).

## Setup
1. Copy `.github/workflows/android-build.yml` into your Capacitor project.
2. Add these GitHub Repository Secrets:
   - `ANDROID_KEYSTORE_BASE64` (Base64-encoded `.jks` keystore)
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
3. Push a commit with `[build-apk]` in the message or run manually from the **Actions** tab.
# mobile-to-aab-pipeline