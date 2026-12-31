# Release Date

## Release Version

- Android
  - [patch] Added support for building with AGP 8. Requires Kotlin `2.2` or above

# 01-12-2026

## 2.2.1

- Android
  - updating `android-bom` to `4.7.1`

- iOS
  - updating `MoEngagePluginPersonalize` to `2.4.1`

# 19-11-2026

## 2.2.0

- Android
  - updating `android-bom` to `4.7.0`

- iOS
  - updating `MoEngagePluginPersonalize` to `2.4.0`
# 20-10-2026

## 2.1.0

- Updated `react-native-moengage` peer dependency to `^13.0.0`
- Android
  - updating `android-bom` to `4.6.0`
  - Updating `gradle-config-plugin` to `2.0.2`
- iOS
  - Updated `MoEngage-iOS-SDK` to `11.04.0`
  - Updated `MoEngagePersonalization` to `1.5.0`
# 01-10-2026

## 2.0.0

- Removed old architecture support
- Android
  - AGP version updated from `8.13.2` to `9.1.1`
  - Kotlin version updated from `1.9.23` to `2.3.20`
  - `android-bom` version updated from `2.3.1` to `4.4.0`
- iOS
  - Added experimental Swift Package Manager support for React Native 0.87+ — the package now ships a `Package.swift` consumed by React Native's SPM autolinking (`npx react-native spm`). CocoaPods integration is unchanged.
  - Updated `MoEngage-iOS-SDK` to `11.02.0`
  - Updated `MoEngagePersonalization` to `1.4.0`
  - Declared the iOS plugin pod as a static framework. The MoEngage iOS SDK now links its app-only modules statically, and CocoaPods rejects a target using `use_frameworks!` whose transitive dependencies include statically linked binaries — without this, `pod install` fails for integrating apps.

# 12-08-2026

## 1.1.1

- Android
  - Handled a case where updating from a version below 14.09.00 failed to update the storage schema

# 02-07-2026

## 1.1.0

- Android
  - updating `android-bom` to `2.3.0`
- iOS
  - updating `MoEngagePluginPersonalize` to `1.1.0`

# 11-06-2026 

## 1.0.2

- Android
  - Downgrading Compile Java Version to 17

- iOS
  - updating `MoEngagePluginPersonalize` to `1.1.0`
# 19-05-2026

## 1.0.1

- Removing the snapshot build from android module.

# 08-05-2026

## 1.0.0

- Added personalization feature module and support.
