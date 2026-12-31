# Release Date

## Release Version

- Android
  - [patch] Added support for building with AGP 8. Requires Kotlin `2.2` or above

# 01-12-2026

## 8.2.1

- Android
  - updating `android-bom` to `4.7.1`

- iOS
  - updating `MoEngagePluginGeofence` to `5.04.1`

# 19-11-2026

## 8.2.0

- Android
  - updating `android-bom` to `4.7.0`

- iOS
  - updating `MoEngagePluginGeofence` to `5.04.0`
# 20-10-2026

## 8.1.0

- Updated `react-native-moengage` peer dependency to `^13.0.0`
- Android
  - updating `android-bom` to `4.6.0`
  - Updating `gradle-config-plugin` to `2.0.2`
- iOS
  - Updated `MoEngage-iOS-SDK` to `11.04.0`
  - Updated `MoEngageGeofence` to `6.02.2

# 01-10-2026

## 8.0.0

- Removed old architecture support
- Android
  - AGP version updated from `8.13.2` to `9.1.1`
  - Kotlin version updated from `1.9.23` to `2.3.20`
  - `android-bom` version updated from `2.3.1` to `4.4.0`
  - compile and target sdk updated to `36`
- iOS
  - Added experimental Swift Package Manager support for React Native 0.87+ — the package now ships a `Package.swift` consumed by React Native's SPM autolinking (`npx react-native spm`). CocoaPods integration is unchanged.
  - Updated `MoEngage-iOS-SDK` to `11.02.0`
  - Updated `MoEngageGeofence` to `6.02.0`
  - Declared the iOS plugin pod as a static framework. The MoEngage iOS SDK now links its app-only modules statically, and CocoaPods rejects a target using `use_frameworks!` whose transitive dependencies include statically linked binaries — without this, `pod install` fails for integrating apps.

# 12-08-2026

## 7.5.1

- Android
  - Handled a case where updating from a version below 14.09.00 failed to update the storage schema

# 02-07-2026

## 7.5.0

- Android
  - updating `android-bom` to `2.3.0`
- iOS
  - updating `MoEngagePluginGeofence` to `4.10.0`

# 11-06-2026

## 7.4.1

- Android
  - Downgrading Compile Java Version to 17
  
# 07-05-2026

## 7.4.0

- Android
  - updating `android-bom` to `2.2.2`
- iOS
  - Updated `MoEngage-iOS-SDK` to `10.12.0`

# 15-04-2026

## 7.3.0

- Android
  - updating `android-bom` to `2.1.0`
    - AGP version updated from `8.7.3` to `8.13.2`
    - Migrating the common gradle configuration to the gradle config
- iOS
  - Updated MoEngageGeofence to `6.00.7`

# 09-02-2026

## 7.2.0

- License Update
- Android
  - updating `android-bom` to `1.5.1`
- iOS
  - `MoEngage-iOS-SDK` version updated to `10.10.0`

# 19-11-2025

## 7.1.0

- Android
  - Moving the internal native dependencies to bill-of-materials (BOM) for better version management.
- iOS
  - `MoEngage-iOS-SDK` version updated to `10.08.0`

# 17-10-2025

## 7.0.4

- Android
  - `geofence` version updated to `5.0.3`
- iOS
  - `MoEngageGeofence` version updated to `6.00.3`

# 11-09-2025

## 7.0.3

- iOS
  -MoEngageGeofence version updated to `6.00.2`
- Android
  - `geofence` version updated to `5.0.1`

# 29-07-2025

## 7.0.2

- iOS
  - `MoEngagePluginGeofence` version updated to `4.2.2`

# 17-07-2025

## 7.0.1

- Updated peer dependency `react-native-moengage` to `12.0.0`

# 17-07-2025

## 7.0.0

- Android
  - Min SDK Version updated to `23`
  - Compiled SDK Version updated to `35`
- iOS
  - `MoEngagePluginGeofence` version updated to `4.2.1`
  - Minimum iOS deployment target updated to `13`

# 16-04-2025

## 6.1.1

- iOS
  - `MoEngagePluginGeofence` version updated to `3.3.2`

# 24-03-2025

## 6.1.0

- Android
  - Added support for AGP `8.7.3` and above
  - `geofence` version updated to `4.3.0`
- iOS
  - `MoEngagePluginGeofence` version updated to `3.3.0`

# 11-03-2025

## 6.0.4

- iOS
  - Fix build when `use_frameworks` enabled in `Podfile`

# 29-01-2025

## 6.0.3

- Android
  - Support for `moengage-android-sdk` `13.05.02` and above
- iOS
  - MoEngagePluginGeofence version updated to `3.2.0`.

# 25-11-2024

## 6.0.2

- iOS
  - MoEngagePluginGeofence version updated to `3.1.1`.
- Android
  - `geofence` version updated to `4.2.1`

# 30-09-2024

## 6.0.1

- iOS
  - MoEngageGeofence SDK version updated to `5.18.0`.

# 07-08-2024

## 6.0.0

- iOS
  - Pinned plugin dependency version
  - MoEngageGeofence SDK version updated to `5.17.1`.

# 31-07-2024

## 5.1.0

- Fixing the typescript configuration warnings.
- Android
  - `geofence` version updated to `4.2.0`
  - Added support for AGP `8.4.0` and above
  - Kotlin version updated to `1.9.23`
  - Compile SDK version updated to `34`
- iOS
  - MoEngageGeofence SDK version updated to `~>5.17.0`.

# 03-07-2024

## 5.0.2

- Android
  - `geofence` version updated to `4.0.2`
- iOS
  - `MoEngageGeofence` version updated to `~>5.16.0`

# 14-05-2024

## 5.0.1

- BugFix
  - Adding backward compatibility support for react-native version with react-native-moengage-geofence `5.x.x`

# 07-05-2024

## 5.0.0

- Added support for Turbo Architecture
- Android
  - Making `geofence` dependecies as implementation

# 08-04-2024

## 4.1.0

- iOS
  - MoEngageGeofence SDK version updated to `~>5.16.0`.

# 18-03-2024

## 4.0.1

- iOS
  - MoEngageGeofence SDK version updated to `~>5.15.0`.
- Android
  - Support for MoEngage Core 13.00.00 and above
  - Added support for AGP `8.2.2` and above

# 12-02-2024

## 3.6.1

- Android
  - Support for Java 17

# 29-01-2024

## 3.6.0

- iOS
  - MoEngageGeofence SDK version updated to `~>5.14.0`.

# 29-11-2023

## 3.5.0

- Android
  - Add support for AGP `8.0.2` and above
  - Upgrade Kotlin Version to 1.7.10
- iOS
  - MoEngageGeofence SDK version updated to `~>5.12.0`.

# 31-08-2023

## 3.4.3

- Fixing the core version in peerDependencies

# 31-08-2023

## 3.4.2

- iOS
  - MoEngageGeofence SDK version updated to `~>5.11.0`.

# 18-07-2023

## 3.4.1

- Adding Strict TypeCheck For TypeScript files
- Support for configuring the React-Native Plugin console logs

- iOS
  - MoEngageGeofence SDK version updated to `~>5.10.0`.

# 25-05-2023

## 3.4.0

- Android
  - Target & Compile SDK version updated to 33
- iOS
  - MoEngageGeofence SDK version updated to `~>5.8.0`.

# 16-02-2023

## 3.3.0

- Android
  - Adding Geofence Android Module to support start / stop geofence API
- iOS
  - Directory structure change
  - Added support for `stopGeofenceMonitoring` API.
  - MoEngageGeofence SDK version updated to `~>5.4.0`.

# 16-01-2023

## 3.2.0

- MoEngageGeofence SDK version updated to `~>5.2.0`.

# 28-10-2022

## 3.1.0

- MoEngageGeofence SDK version updated to `~>4.4.0`.

## 27-09-2022

### 3.0.0

- Support for iOS SDK version `8.3.1` and above, Geofence version `4.3.0` and above.

### 2.2.0

Release Date: 12th May 2022

- iOS
  - MOGeofence SDK version updated to `~>3.2.0`.
  - Base plugin version dependency updated to `~>2.3.0`.

### 2.1.0

Release Date: 16th September 2021

- iOS
  - MOGeofence SDK version updated to `~>3.1.0`.
  - Base plugin version dependency updated to `~>2.1.0`.

### 2.0.0

Release Date: 25th February 2021

- Native Dependencies updated to support MOGeofence `3.*` and above
- Deployment target set to iOS 10.0

### 1.0.0

Release Date: 7th August 2020

- Native Dependencies updated to support MOGeofence `2.*` and above
- Deployment target set to iOS 9.0
