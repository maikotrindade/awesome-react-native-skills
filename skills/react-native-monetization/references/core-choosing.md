---
name: react-native-monetization-choosing
description: Choosing how to charge in a React Native app — when App Store and Google Play billing is required, regional link-out rules, expo-iap 6 versus RevenueCat 12, and mapping product types.
---

# Choosing a Billing Setup

## Is store billing required?

| Selling | Use |
|---------|-----|
| Digital content, features or subscriptions used in the app | In-app purchase |
| Physical goods, or services delivered outside the app | Stripe, Apple Pay or Google Pay. In-app purchase is not allowed for these |
| One-to-one live services between two people (tutoring, consultations) | Either |
| Access bought elsewhere (reader apps, multiplatform services) | May be honored in the app; rules on mentioning it vary |

Linking out to a web checkout depends on the storefront. On Apple's United States storefront, apps may include buttons and links to other purchase methods without an entitlement. Other regions need an entitlement or don't allow it. Google Play runs separate programs by region. These rules change often, so read guideline 3.1 and the Play payments policy before building a web flow, and switch it by storefront rather than by device locale.

## Library

| | expo-iap | RevenueCat (`react-native-purchases`) |
|---|---|---|
| What it is | Client for StoreKit 2 and Play Billing | Client plus hosted backend |
| Receipt validation | You build it | Included |
| Entitlements across platforms | You build it | Included |
| Renewals, refunds, grace periods | You handle store notifications | Included, with webhooks |
| Paywalls and experiments | You build them | Hosted, editable without a release |
| Cost | Free, plus your backend | Percentage of revenue above a free tier |
| Pick it when | You have a backend team or strict data rules | You want subscriptions working soon |

`react-native-iap` comes from the same project as expo-iap and suits bare apps that don't use Expo modules. Don't install two billing libraries: both would listen for, and finish, the same transactions.

## Product types

| Need | App Store | Google Play |
|------|-----------|-------------|
| Buy repeatedly (coins) | Consumable | One-time product, consumed |
| Buy once (unlock) | Non-consumable | One-time product, acknowledged |
| Recurring | Auto-renewable subscription in a group | Subscription → base plans → offers |

- Put mutually exclusive tiers in one App Store subscription group, or a user can hold two at once.
- Product IDs can't be reused after deletion. Leave prices and versions out of them.
- Model access as **entitlements** (`pro`), not product IDs. Monthly, yearly and promotional products can then all grant `pro`.

## Before any code works

- App Store Connect: Paid Apps agreement signed, tax and banking complete, products at least "Ready to Submit".
- Play Console: payments profile set up, products active, and a build with the billing library uploaded to a testing track.

## Sources

- [App Review Guidelines, section 3.1](https://developer.apple.com/app-store/review/guidelines/#in-app-purchase)
- [Google Play payments policy](https://support.google.com/googleplay/android-developer/answer/9858738)
- [Expo: in-app purchases](https://docs.expo.dev/guides/in-app-purchases/)
