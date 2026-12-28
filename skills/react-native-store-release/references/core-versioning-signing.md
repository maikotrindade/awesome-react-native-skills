---
name: react-native-store-release-versioning-signing
description: Versioning, code signing and submission for React Native releases — versionCode and buildNumber, EAS remote versions, runtimeVersion, Play App Signing, iOS distribution certificates, eas submit, and fastlane.
---

# Versioning, Signing & Submission

## Version numbers

| | iOS | Android | Expo app config | Rule |
|---|---|---|---|---|
| Users see | `CFBundleShortVersionString` | `versionName` | `version` | You choose; raise it for each store release |
| Stores compare | `CFBundleVersion` | `versionCode` | `ios.buildNumber`, `android.versionCode` | Must be new for every upload |
| OTA compatibility | — | — | `runtimeVersion` | Must change when native code changes |

`versionCode` is one increasing integer across all tracks. A higher code on internal testing blocks a lower one in production.

### Expo

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "production": { "autoIncrement": true }
  }
}
```

With `remote`, EAS stores the build number and ignores the values in app config. If the app is already published, run `eas build:version:set` once so the count starts above the live build.

`"runtimeVersion": { "policy": "fingerprint" }` derives the runtime from native inputs, so an update can't reach an incompatible binary. The `appVersion` policy is simpler but relies on you raising `version` with every native change.

### Bare

Set `versionCode` and `versionName` in `android/app/build.gradle`, and `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in Xcode. In CI, derive the build number from the run number rather than committing it.

## Android signing

| Key | Held by | If lost |
|-----|---------|---------|
| App signing key | Google, under Play App Signing | Google keeps it |
| Upload key | You or EAS | Request a reset in Play Console |

- New apps ship as an `.aab` and must use Play App Signing.
- The React Native template signs release builds with the **debug** keystore. Replace it before the first upload.
- Services that check the signing certificate (Google Sign-In, Maps, App Links) need the SHA-256 of the **app signing key** from Play Console, not only the upload key. This is the usual reason a feature works locally and fails from the store.

Bare projects read credentials from `~/.gradle/gradle.properties` or CI secrets:

```groovy
// android/app/build.gradle
android {
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

## iOS signing

- A release needs an Apple Distribution certificate and an App Store provisioning profile for the bundle ID.
- Every extension (widget, notification service) has its own bundle ID and profile.
- Adding a capability changes the entitlements, so the profile must be regenerated.
- EAS creates and stores all of this; run `eas credentials` to inspect it. Bare teams share certificates with `fastlane match`.
- In CI, authenticate with an App Store Connect API key. Apple ID sessions expire and need two-factor codes.

## Submitting with EAS

```json
{
  "submit": {
    "production": {
      "ios": { "ascAppId": "1234567890" },
      "android": { "track": "internal", "releaseStatus": "completed" }
    }
  }
}
```

```bash
eas build --platform all --profile production --auto-submit
```

- iOS uploads go to TestFlight. Releasing still requires submitting for review in App Store Connect.
- Android needs the app created in Play Console and a Google service account key uploaded to EAS.
- Never commit the service account JSON.

## Submitting with fastlane

```ruby
# fastlane/Fastfile
platform :ios do
  lane :beta do
    setup_ci if ENV['CI']
    api_key = app_store_connect_api_key(
      key_id: ENV['ASC_KEY_ID'],
      issuer_id: ENV['ASC_ISSUER_ID'],
      key_content: ENV['ASC_KEY_CONTENT']
    )
    match(type: 'appstore', readonly: true, api_key: api_key)
    build_app(workspace: 'ios/MyApp.xcworkspace', scheme: 'MyApp')
    upload_to_testflight(api_key: api_key)
  end
end

platform :android do
  lane :internal do
    gradle(project_dir: 'android', task: 'bundle', build_type: 'Release')
    upload_to_play_store(track: 'internal')
  end
end
```

## Sources

- [Expo: app version management](https://docs.expo.dev/build-reference/app-versions/)
- [Expo: submit to the App Store](https://docs.expo.dev/submit/ios/) and [Google Play](https://docs.expo.dev/submit/android/)
- [Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)
