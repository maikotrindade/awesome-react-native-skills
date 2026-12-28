---
name: react-native-monetization
description: In-app purchases, subscriptions and ads for React Native and Expo — StoreKit 2 and Google Play Billing through expo-iap or RevenueCat (react-native-purchases), paywalls, entitlements, restore purchases, server-side validation, sandbox testing, and AdMob with UMP consent. Use when selling digital goods or subscriptions, building a paywall, validating purchases, or showing ads.
metadata:
  author: maikotrindade
  version: "2026.12.0"
---

# React Native Monetization

> Targets React Native 0.8x, Expo SDK 54–58, expo-iap 6, `react-native-purchases` 12 and `react-native-google-mobile-ads`. Every library here contains native code, so use a development build rather than Expo Go.

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Choosing | When store billing is required, expo-iap vs RevenueCat, product types | [core-choosing](references/core-choosing.md) |
| expo-iap | Products, purchase flow, finishing transactions, restore, Android offers | [core-expo-iap](references/core-expo-iap.md) |

## Features

| Topic | Description | Reference |
|-------|-------------|-----------|
| RevenueCat | Configure, entitlements hook, offerings, paywalls, user identity | [features-revenuecat](references/features-revenuecat.md) |
| Ads & consent | AdMob setup, UMP consent, ATT, privacy options, test ads | [features-ads-consent](references/features-ads-consent.md) |

## Best Practices

| Topic | Description | Reference |
|-------|-------------|-----------|
| Validation & testing | Server verification, store notifications, sandbox testing, paywall rules, troubleshooting | [best-practices-validation-testing](references/best-practices-validation-testing.md) |

## Key Recommendations

- **Grant access from the server's answer** — a purchase callback on the device can be forged
- **Finish a transaction only after granting it** — unfinished ones are redelivered, finished ones are not
- **Acknowledge on Android within three days** — Google refunds purchases that are not
- **Show store prices as returned** — use the localized price string, never a hard-coded amount
- **Always offer Restore purchases** — Apple requires it for restorable products
- **Ask for ads consent before loading ads** — check `canRequestAds` on every launch
