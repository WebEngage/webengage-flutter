## CHANGE LOG

### Version 1.1.1 (Dec 15, 2026)
- **Swift Package Manager:** the minimum iOS version is now **15.0** (was 13.0), matching `webengage-ios-sdk` 2.1.3 and later, which SPM resolves by default and which requires iOS 15. Apps whose deployment target is already 15.0 or higher see no change. Apps on iOS 13 or 14 that use SPM should stay on 1.1.0.
- **CocoaPods:** no change; the minimum stays iOS 13.0.
- No Dart API changes. No Android changes.

### Version 1.1.0 (Nov 2, 2026)
- **Swift Package Manager:** added support for `webengage-ios-sdk` **2.x** (WebEngage iOS SDK **7.x**). The supported range is now `1.0.0 ..< 3.0.0`.
- **CocoaPods:** now depends on `WebEngage/Location` only, so apps no longer pull in unrelated WebEngage modules (such as Inspector, added in iOS SDK 7.1.0).

### Version 1.0.0 (May 7, 2026)
- Initial Release
