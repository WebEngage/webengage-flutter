## CHANGE LOG

### Version 2.1.1 (Dec 15, 2026)

- **iOS:** now uses `webengage_flutter_ios` **2.1.1**. With Swift Package Manager, the minimum iOS version is now **15.0** (was 13.0), as required by `webengage-ios-sdk` 2.1.3 and later. CocoaPods is unchanged (iOS 13.0). See its changelog for details.
- **Location:** `webengage_flutter_location` **1.1.1** makes the same change.
- No Dart API changes. No Android changes.

### Version 2.1.0 (Nov 4, 2026)

- **iOS:** now uses `webengage_flutter_ios` **2.1.0**, which adds WebEngage iOS SDK **7.x** support through Swift Package Manager (supported range `1.0.0 ..< 3.0.0`). See its changelog for details.
- **Location:** `webengage_flutter_location` **1.1.0** adds the same support. SPM apps that use it must update to 1.1.0, or SPM stays on iOS SDK 6.x.
- **Android and platform packages:** now uses `webengage_flutter_platform_interface`, `webengage_flutter_android` and `webengage_flutter_web` **2.1.0**. Together they add WebEngage Android SDK **5.x** and Android Gradle Plugin **9** support. See each package's changelog for details.
- **Android SDK:** apps that pinned WebEngage Android SDK 4.x must move to 5.x.
- **Requires Flutter 3.27 or later** (Dart SDK constraint `>=2.18.6 <4.0.0`). Apps on older Flutter versions keep using 2.0.1.
- No Dart API changes.

### Version 2.0.1 (Aug 21, 2026)

- Added internal attribute handling in WebEngageJSBridge — we_ prefixed keys (e.g., we_first_name, we_email) are now routed to their dedicated SDK methods.

### Version 2.0.0 (May 7, 2026)

- Migrated to **Flutter federated plugin architecture** for improved modularity and platform separation.
- Added **Swift Package Manager (SPM) support** for iOS integration.
- Added **Web platform support** with full WebEngage JS SDK integration.
- Added thread safety for iOS platform channel callbacks.

#### ⚠️ Breaking Changes

##### iOS Import Change
- Swift import statement updated:
    - **Old:**
      ```swift
      import webengage_flutter
      ```
    - **New:**
      ```swift
      import webengage_flutter_ios
      ```

##### Location Plugin Separation
- Location-related functionality has been moved to a separate plugin.
- If you are upgrading from a version below 2.0.0 and using location features, add:
  ```yaml
  dependencies:
    webengage_flutter_location: ^1.0.0
  ```

##### Web Platform
- Web support is now available.

### Version 1.5.0 (July 18, 2024)

- Separated the location module from the core for iOS.

### Version 1.4.2 (Apr 17, 2024)

- The license has been updated and deprecated code has been removed.

### Version 1.4.1 (Jan 30, 2024)

- Implemented SDK security measures.

### Version 1.4.0 (Jan 29, 2024)

- Added SDK version tracking.
- Implemented SDK security measures.

### Version 1.3.1 (Jan 12, 2024)

- Resolved Android Gradle compatibility issue
- Fixed a bug affecting iOS user attributes

### Version 1.3.0 (Dec 19, 2023)

- Viber Channel Support Added
- Version tracking

### Version 1.2.4 (April 25, 2023)

- Isolate issue fixed :[#issue-32](https://github.com/WebEngage/webengage-flutter/issues/32), [#issue-24](https://github.com/WebEngage/webengage-flutter/issues/24)

### Version 1.2.3 (March 22, 2023)

- Plugin singleton issue fixed : [#issue-31](https://github.com/WebEngage/webengage-flutter/issues/31)

### Version 1.2.2 (March 13, 2023)

- iOS SDK updated to XCFramework
- Plugin has been updated to Singlton Instance

### Version 1.2.1 (October 31, 2022)

- Push callback in Background state
- jcenter moved to mavencentral
- Supports WebEngage Android SDK v4.+

### Version 1.2.0 (September 20, 2022)

- iOS XCFramework suppport
- Anonymous id callback

### Version 1.0.3 (August 10, 2021)

- Support for Flutter 2.2 (Null Safety)

### Version 1.0.2 (Februrary 11, 2021)

- Improvements for handling Push callbacks in killed state.
- Support for universal link (iOS)

### Version 1.0.1 (November 09, 2020)

- Fixes and README.md updates.
- Supports WebEngage Android SDK v3.18+
- Supports WebEngage iOS SDK v5.0+

### Version 1.0.0 (November 09, 2020)

- Initial Release.
- Supports WebEngage Android SDK v3.18+
- Supports WebEngage iOS SDK v5.0+
