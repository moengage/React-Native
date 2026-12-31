# Release Date

## Release Version

- Android
  - [patch] Added support for building with AGP 8. Requires Kotlin `2.2` or above

# 01-12-2026

## 7.2.1

- Android
  - updating `android-bom` to `4.7.1`

- iOS
  - updating `MoEngagePluginCards` to `4.04.1`

# 19-11-2026

## 7.2.0

- Android
  - updating `android-bom` to `4.7.0`

- iOS
  - updating `MoEngagePluginCards` to `4.04.0`
# 20-10-2026

## 7.1.0

- Updated `react-native-moengage` peer dependency to `^13.0.0`
- Android
  - updating `android-bom` to `4.6.0`
  - Updating `gradle-config-plugin` to `2.0.2`
- iOS
  - Updated `MoEngage-iOS-SDK` to `11.04.0`
  - Updated `MoEngageCards` to `6.03.00`

# 01-10-2026

## 7.0.0

- Removed old architecture support
- Android
  - AGP version updated from `8.13.2` to `9.1.1`
  - Kotlin version updated from `1.9.23` to `2.3.20`
  - `android-bom` version updated from `2.3.1` to `4.4.0`
  - compile and target sdk updated to `36`
- iOS
  - Added experimental Swift Package Manager support for React Native 0.87+ — the package now ships a `Package.swift` consumed by React Native's SPM autolinking (`npx react-native spm`). CocoaPods integration is unchanged.
  - Updated `MoEngage-iOS-SDK` to `11.02.0`
  - Updated `MoEngageCards` to `6.02.00`
  - Declared the iOS plugin pod as a static framework. The MoEngage iOS SDK now links its app-only modules statically, and CocoaPods rejects a target using `use_frameworks!` whose transitive dependencies include statically linked binaries — without this, `pod install` fails for integrating apps.

# 12-08-2026

## 6.6.1

- Android
  - Handled a case where updating from a version below 14.09.00 failed to update the storage schema

# 02-07-2026

## 6.6.0

- Android
  - updating `android-bom` to `2.3.0`
- iOS
  - updating `MoEngagePluginCards` to `3.11.0`

# 11-06-2026

## 6.5.1

- Android
  - Downgrading Compile Java Version to 17
  
# 07-05-2026

## 6.5.0

- Android
  - updating `android-bom` to `2.2.2`
- iOS
  - Updated `MoEngage-iOS-SDK` to `10.12.0`

# 15-04-2026

## 6.4.0

- Android
  - updating `android-bom` to `2.1.0`
    - AGP version updated from `8.7.3` to `8.13.2`
    - Migrating the common gradle configuration to the gradle config
- iOS
  - Updated MoEngageCards to `5.01.11`

# 09-02-2026

## 6.2.0

- License Update
- Android
  - updating `android-bom` to `1.5.1`
- iOS
  - `MoEngage-iOS-SDK` version updated to `10.10.0`

# 19-11-2025

## 6.1.0

- Android
  - Moving the internal native dependencies to bill-of-materials (BOM) for better version management.
- iOS
  - `MoEngage-iOS-SDK` version updated to `10.08.0`

# 17-10-2025

## 6.0.5

- Android
  - `cards-core` version updated to `3.1.3`
- iOS
  - `MoEngageCards` version updated to `5.01.5`

# 11-09-2025

## 6.0.4

- iOS
  - MoEngageCards version updated to `5.01.4`
- Android
  - `cards-core` version updated to `3.1.2`

# 07-08-2025

## 6.0.3

- Android
  - `cards-core` version updated to `3.1.1`

# 29-07-2025

## 6.0.2

- iOS
  - `MoEngagePluginCards` version updated to `3.3.2`

# 17-07-2025

## 6.0.1

- Updated peer dependency `react-native-moengage` to `12.0.0`

# 17-07-2025

## 6.0.0

- Added Accessibility support in cards
- Android
  - Min SDK Version updated to `23`
  - Compiled SDK Version updated to `35`
- iOS
  - `MoEngagePluginCards` version updated to `3.3.1`
  - Minimum iOS deployment target updated to `13`

# 16-04-2025

## 5.1.1

- iOS
  - `MoEngagePluginCards` version updated to `2.3.2`

# 24-03-2025

## 5.1.0

- Android
  - Added support for AGP `8.7.3` and above
  - `cards-core` version updated to `2.4.0`
- iOS
  - `MoEngagePluginCards` version updated to `2.3.0`

# 11-03-2025

## 5.0.3

- iOS
  - Fix build when `use_frameworks` enabled in `Podfile`

# 29-01-2025

## 5.0.2

- Android
  - `cards-core` version updated to `2.3.2`
- iOS
  - `MoEngagePluginCards` version updated to `2.2.0`

# 25-11-2024

## 5.0.1

- Android
  - `cards-core` version updated to `2.3.1`
- iOS
  - `MoEngagePluginCards` version updated to `2.1.1`

# 30-09-2024

## 5.0.0

- Added support for Cards fetch on login
- Breaking Changes

|                    Then                     |                     Now                      |
| :-----------------------------------------: | :------------------------------------------: |
| ReactMoEngageCards.setAppOpenSyncListener() | ReactMoEngageCards.setSyncCompleteListener() |

- iOS
  - `MoEngageCards` version updated to `4.18.0`

# 07-08-2024

## 4.0.0

- iOS
  - `MoEngageCards` version updated to `4.17.1`
  - Pinned plugin dependency version

# 31-07-2024

## 3.1.0

- Fixing the typescript configuration warnings.
- Android
  - `cards-core` version updated to `2.2.0`
  - Added support for AGP `8.4.0` and above
  - Kotlin version updated to `1.9.23`
  - Compile SDK version updated to `34`
- iOS
  - `MoEngageCards` version updated to `~>4.17.0`

# 03-07-2024

## 3.0.2

- Android
  - `cards-core` version updated to `2.0.1`
- iOS
  - `MoEngageCards` version updated to `~>4.16.0`

# 14-05-2024

## 3.0.1

- BugFix
  - Adding backward compatibility support for react-native version with react-native-moengage `10.x.x`

# 07-05-2024

## 3.0.0

- Added support for Turbo Architecture
- Android
  - Making `cards-core` dependecies as implementation

# 08-04-2024

## 2.1.0

- iOS
  - MoEngageCards dependency updated to `4.16.0` and above.

# 18-03-2024

## 2.0.1

- iOS
  - MoEngageCards dependency updated to `4.15.1` and above.
- Android
  - Support for MoEngage Core 13.00.00 and above
  - Added support for AGP `8.2.2` and above

# 12-02-2024

## 1.2.1

- Android
  - Support for Java 17

# 29-01-2024

## 1.2.0

- iOS
  - MoEngageCards dependency updated to `4.14.0` and above.

# 29-11-2023

## 1.1.0

- Android
  - Add support for AGP `8.0.2` and above
  - Upgrade Kotlin Version to 1.7.10
- iOS
  - MoEngageCards dependency updated to `4.12.0` and above.

# 31-08-2023

## 1.0.1

- Fixing the core version in peerDependencies

# 31-08-2023

## 1.0.0

- MoEngage Cards Support
