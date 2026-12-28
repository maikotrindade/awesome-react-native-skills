---
name: react-native-monetization-ads-consent
description: AdMob ads in React Native with react-native-google-mobile-ads — config plugin, UMP consent before initialization, App Tracking Transparency, privacy options entry point, test ads, and child-directed apps.
---

# Ads & Consent

```bash
npx expo install react-native-google-mobile-ads
```

```json
{
  "expo": {
    "plugins": [
      [
        "react-native-google-mobile-ads",
        {
          "androidAppId": "ca-app-pub-xxxxxxxx~aaaaaaaa",
          "iosAppId": "ca-app-pub-xxxxxxxx~bbbbbbbb",
          "delayAppMeasurementInit": true,
          "userTrackingUsageDescription": "Used to show you more relevant ads."
        }
      ]
    ]
  }
}
```

App IDs contain `~` and ad unit IDs contain `/`. A missing app ID crashes the app at launch.

Minified Android builds also need a keep rule for the consent SDK, or the form fails only in release:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-build-properties",
        {
          "android": {
            "extraProguardRules": "-keep class com.google.android.gms.internal.consent_sdk.** { *; }"
          }
        }
      ]
    ]
  }
}
```

Bare apps add the same rule to `android/app/proguard-rules.pro`.

## Consent, then initialize

```ts
// ads/start.ts
import mobileAds, { AdsConsent } from 'react-native-google-mobile-ads';

let started: Promise<boolean> | undefined;

/** Resolves true when ads may be requested. */
export function startAds(): Promise<boolean> {
  started ??= (async () => {
    try {
      await AdsConsent.gatherConsent(); // shows the form only where required
    } catch {
      // Offline or misconfigured: fall through to the last known consent state.
    }
    const { canRequestAds } = await AdsConsent.getConsentInfo();
    if (canRequestAds) await mobileAds().initialize();
    return canRequestAds;
  })();
  return started;
}
```

Create the messages under Privacy & messaging in AdMob first. Google requires a certified consent platform to serve personalized ads in the EEA, the UK and Switzerland; UMP is one.

Let users change their choice later:

```tsx
import { useEffect, useState } from 'react';
import { Button } from 'react-native';
import { AdsConsent, AdsConsentPrivacyOptionsRequirementStatus } from 'react-native-google-mobile-ads';

export function AdPrivacyButton() {
  const [required, setRequired] = useState(false);

  useEffect(() => {
    AdsConsent.getConsentInfo().then(
      (info) =>
        setRequired(
          info.privacyOptionsRequirementStatus === AdsConsentPrivacyOptionsRequirementStatus.REQUIRED,
        ),
      () => setRequired(false),
    );
  }, []);

  if (!required) return null;
  return <Button title="Ad privacy choices" onPress={() => void AdsConsent.showPrivacyOptionsForm()} />;
}
```

## App Tracking Transparency

Reading the IDFA on iOS needs the ATT prompt. Turn on the IDFA message in AdMob and UMP shows an explanation followed by the system prompt, in the right order. Without it, call `requestTrackingPermissionsAsync()` from `expo-tracking-transparency` after consent and before `initialize()`. Never block features when the user declines.

## Showing ads

```tsx
import { BannerAd, BannerAdSize, TestIds } from 'react-native-google-mobile-ads';

const unitId = __DEV__ ? TestIds.BANNER : (process.env.EXPO_PUBLIC_BANNER_UNIT_ID ?? TestIds.BANNER);

export function Banner() {
  return <BannerAd unitId={unitId} size={BannerAdSize.ANCHORED_ADAPTIVE_BANNER} />;
}
```

- Use `TestIds` in development. Clicking your own live ads can suspend the AdMob account.
- Render ads only after `startAds()` resolves `true`, and never for users who paid to remove them.
- Keep banners away from buttons, and don't show an interstitial at launch or on exit.
- Grant a rewarded ad's reward in the earned-reward event, not when the ad closes. For rewards with real value, use server-side verification.

## Children

For child-directed apps, set `tagForChildDirectedTreatment` with `setRequestConfiguration` before initializing, and don't show the ATT prompt. Apple's Kids category and Google's Families policy restrict which ad SDKs are allowed at all.

## Disclosures

Declare ads and advertising identifiers in the privacy labels and Data safety form, and publish `app-ads.txt` on the developer website listed in the stores. See [core-compliance](../../react-native-store-release/references/core-compliance.md).

## Sources

- [React Native Google Mobile Ads: user consent](https://docs.page/invertase/react-native-google-mobile-ads/european-user-consent)
