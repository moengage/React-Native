# Release Date

## Release Version

- Android
  - [patch] Added support for building with AGP 8. Requires Kotlin `2.2` or above

# 20-10-2026

## 2.0.1

- Updated `react-native-moengage` peer dependency to `^13.0.0`
- Android
  - Updating `gradle-config-plugin` to `2.0.2`

# 01-10-2026

## 2.0.0

- Android
  - `android-bom` version updated from `2.3.1` to `4.4.0`
  - compile and target sdk updated to `36`
  - `com.google.firebase:firebase-messaging` version updated from `24.1.0` to `25.1.2`
  - Added support for firebase installation id.
  - Legacy FCM token is no longer forwarded to MoEngage on `onNewToken()`; apps must rely on Firebase Installation Id or have the installation-id meta-data enabled.

# 11-06-2026

## 1.2.0

- iOS
  - Internal improvements for testing.
  - Automated expo new cocoapods source integration
- Android
  - Downgrading Compile Java Version to 17

# 15-04-2026

## 1.1.1

- Android
    - Migrating the common gradle configuration to the gradle config

# 09-02-2026

## 1.1.0

- License Update
- Fixing the failing cases due to types/node version update
- Android
  - Compatibility changes for "Bundling `MoEFireBaseMessagingService` in Plugin's manifest to reduce integration steps for developers using FCM Push." in core plugin
- iOS
  - Added no-code SDK file based initialization

# 25-08-2025

## 1.0.1

- Remove `postinstall` hook to support project without typescript and [workaround yarn bug](https://github.com/yarnpkg/yarn/issues/7694).

# 29-07-2025

## 1.0.0

- Support for Expo Plugin