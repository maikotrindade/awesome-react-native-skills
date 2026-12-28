---
name: react-native-store-release-compliance
description: App Store and Google Play compliance for React Native apps as of December 2026 — Xcode and target API minimums, PrivacyInfo.xcprivacy, privacy labels, Data safety, permission strings, encryption export, and account deletion.
---

# Compliance

## Platform minimums

| Store | Requirement | Since |
|-------|-------------|-------|
| App Store | Built with Xcode 26 or later and an iOS 26 SDK | April 28, 2026 |
| App Store | Deployment target of iOS 13 or later | September 9, 2026 |
| App Store | Updated age rating questionnaire answered | January 31, 2026 |
| App Store (EU) | Verified trader status under the DSA | February 17, 2025 |
| Google Play | New apps and updates target API 36 (Android 16) | August 31, 2026 |
| Google Play | Existing apps target API 35 to stay visible to new users on newer Android versions | August 31, 2026 |
| Google Play | 16 KB page size support in native libraries, for apps targeting Android 15+ | November 1, 2025 |

Wear OS, TV, Automotive and XR have lower API targets. For the 16 KB check see [features-native-performance](../../react-native-performance/references/features-native-performance.md).

Raising the target SDK can change runtime behavior such as edge-to-edge layout, so prefer [upgrading React Native](../../upgrading-react-native/SKILL.md) or the Expo SDK over overriding one number.

## iOS privacy manifest

`PrivacyInfo.xcprivacy` declares why the app calls "required reason" APIs: UserDefaults, file timestamps, boot time, disk space and active keyboards.

```json
{
  "expo": {
    "ios": {
      "privacyManifests": {
        "NSPrivacyAccessedAPITypes": [
          {
            "NSPrivacyAccessedAPIType": "NSPrivacyAccessedAPICategoryUserDefaults",
            "NSPrivacyAccessedAPITypeReasons": ["CA92.1"]
          }
        ]
      }
    }
  }
}
```

- Bare apps edit `ios/<App>/PrivacyInfo.xcprivacy`, which the template already includes.
- Apple doesn't correctly read every manifest inside static CocoaPods dependencies. If an upload email reports `ITMS-91053`, copy the missing reason from that library's own `PrivacyInfo.xcprivacy` into the app's.
- Choose the reason that matches the actual use. Don't list codes just to pass validation.

## Data disclosures

| | App Store privacy labels | Play Data safety |
|---|---|---|
| Location | App Store Connect → App Privacy | Play Console → App content |
| Covers | Data collected by the app and its SDKs | Collected and shared data, encryption, deletion |
| Common misses | Crash logs, device IDs, product interaction | Same, plus data shared with ad or attribution SDKs |

List every SDK, open its published disclosure page, and take the union. Repeat this when you add an SDK. The privacy policy must be reachable by URL and from inside the app.

## Permissions

- Each iOS permission needs a purpose string that names the feature: "Take photos of receipts to attach to expenses". Vague text such as "needs camera access" gets rejected.
- Libraries can add Android permissions you don't use. Inspect the merged manifest and remove them:

```json
{
  "expo": {
    "android": {
      "blockedPermissions": ["android.permission.RECORD_AUDIO"]
    }
  }
}
```

- Google Play requires a declaration for sensitive permissions: background location, all-files access, SMS and call log, broad photo and video access, exact alarms. Prefer the system photo picker, which needs no permission.

## Export compliance

If the app only uses exempt encryption such as standard HTTPS, declare it once to skip the question on each build:

```json
{
  "expo": {
    "ios": {
      "config": { "usesNonExemptEncryption": false }
    }
  }
}
```

In bare apps set `ITSAppUsesNonExemptEncryption` to `false` in `Info.plist`. Get advice before doing this if you ship your own cryptography.

## Accounts

- **Deletion:** apps with sign-up must let users delete their account from inside the app. Google Play also requires a web link for the request.
- **Sign in with Apple:** apps offering third-party social login must also offer a login service that limits data to name and email, lets users hide their email, and doesn't track them. Sign in with Apple meets this.

## Sources

- [Apple: upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)
- [Apple: App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Google Play: target API level](https://developer.android.com/google/play/requirements/target-sdk)
- [Expo: privacy manifests](https://docs.expo.dev/guides/apple-privacy/)
