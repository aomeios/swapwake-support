# SwapWake Privacy Policy

**Last Updated:** 2026-12-05  
**Applies To:** SwapWake (iOS & Android, Bundle/Application ID `com.chris.swapwake`) and this official support website (`https://aomeios.github.io/swapwake-support/`).

## 1. Zero Personal Data Collection & 100% Offline Architecture
SwapWake is engineered as a strictly offline, local-first rotating shift alarm clock.
- **No Account Required:** SwapWake has no user registration, login, or cloud backend server.
- **Zero Tracking & Zero Ads:** `NSPrivacyTracking` is `false` on iOS; the Android edition requests zero `INTERNET` permission. Neither the app nor this website embeds third-party analytics, advertising SDKs, or tracking cookies.
- **On-Device Storage Only:** All shift cycle patterns, single-date overrides, offline holiday preferences, and optional stability diagnostics remain stored locally in your device's application sandbox (and App Group container solely for rendering the local Home Screen Widget). Android `allowBackup` is disabled (`false`) to prevent unintended cloud plaintext copies; you may export or import a local JSON backup file explicitly at any time.

## 2. System Permissions Used
- **Alarms & Notifications (`AlarmKit` on iOS 26.1+ / Local Notifications on iOS 17–25 / Exact Alarms on Android):** Used exclusively on-device to ring your scheduled shift alarms on time on the lock screen and deliver optional 5-minute gentle awake checks.
- **Zero Microphone or Camera Access:** SwapWake never records overnight audio, sleep sounds, or camera images.

## 3. In-App Purchases
One-time non-consumable purchase (`com.chris.swapwake.pro.lifetime`) and purchase restoration are processed directly by Apple App Store (`StoreKit 2`) or Google Play Billing. SwapWake never receives or stores your payment card details; only a locally verified entitlement flag is cached on-device so your Pro features work seamlessly in Airplane Mode.

## 4. Contact
For privacy inquiries or technical support, contact: **aomeios.support@gmail.com**
