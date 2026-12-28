---
name: react-native-observability-symbolication
description: Readable production stack traces in React Native — Hermes source maps, Sentry Debug IDs, dSYM and R8 mapping upload, EAS Build and EAS Update, and manual symbolication.
---

# Symbolication

A release crash can involve three layers, each with its own mapping file:

| Layer | Mapping file | Without it |
|-------|--------------|------------|
| JavaScript (Hermes) | Source map (`.map`) | `index.android.bundle:1:482913` |
| iOS native | dSYM | Raw memory addresses |
| Android native | R8 `mapping.txt`, NDK symbols | `a.b.c()` |

## Sentry with Expo

1. Config plugin, which uploads during native release builds:

```json
{
  "expo": {
    "plugins": [
      [
        "@sentry/react-native/expo",
        {
          "url": "https://sentry.io/",
          "organization": "my-org",
          "project": "my-app"
        }
      ]
    ]
  }
}
```

2. Metro plugin, which gives each bundle and its source map the same Debug ID:

```js
// metro.config.js
const { getSentryExpoConfig } = require('@sentry/react-native/metro');

module.exports = getSentryExpoConfig(__dirname);
```

Bare projects use `withSentryConfig` from the same module around their existing config.

3. Auth token. Never commit it or prefix it with `EXPO_PUBLIC_`:

```bash
eas env:set --name SENTRY_AUTH_TOKEN --value <token> --environment production --visibility sensitive
```

`secret` visibility also works for EAS Build, but such values can't be pulled locally to upload maps after `eas update`. Local `npx expo run:*` builds read the token from `.env.local`; Xcode and Android Studio builds need it as an environment variable.

## EAS Update

Native builds upload maps automatically. OTA bundles do not, so run this after every update:

```bash
eas update --channel production --environment production
eas env:exec production 'npx @sentry/expo-upload-sourcemaps dist'
```

`dist` is the output folder of `eas update`. The scoped package needs `@sentry/react-native` 8.9.0 or later. Chain both commands in one CI job so the upload can't be forgotten.

## Crashlytics

- **Android:** the Crashlytics Gradle plugin uploads `mapping.txt` for minified release builds.
- **iOS:** set Debug Information Format to `DWARF with dSYM File` for Release.
- **JavaScript:** source maps are not supported. Archive the map of every release and symbolicate by hand.

## Symbolicating by hand

```bash
npx metro-symbolicate index.android.bundle.map < stacktrace.txt
```

The map must come from the exact build that crashed. For Hermes builds use the final composed map, not the intermediate Metro one.

## Verify

1. Install a **release** build. Debug builds are symbolicated by Metro and prove nothing.
2. Trigger a JS error and a native crash (`Sentry.nativeCrash()`).
3. Relaunch, then confirm file names and line numbers in both events.
4. Publish an update to a test channel and repeat the JS error.

| Symptom | Cause |
|---------|-------|
| JS frames show `index.android.bundle:1:N` | Metro plugin missing, or upload skipped because the token was absent |
| Readable in store builds, broken after an OTA update | Upload step missing after `eas update` |
| iOS frames show addresses only | dSYM missing for that build UUID |

Keep `.map` files off public hosting; see [core-secrets-bundle](../../react-native-security/references/core-secrets-bundle.md).

## Sources

- [Uploading source maps with Expo](https://docs.sentry.io/platforms/react-native/guides/expo/sourcemaps/uploading/expo/)
