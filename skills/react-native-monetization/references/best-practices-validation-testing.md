---
name: react-native-monetization-validation-testing
description: Verifying and testing purchases for React Native apps — App Store Server API and Google Play Developer API, server notifications, subscription states, sandbox and license testing, paywall review rules, and troubleshooting.
---

# Validation & Testing

## Server verification

`purchase.purchaseToken` holds the signed transaction (JWS) on iOS and the Play purchase token on Android. Send it with the product ID over an authenticated request.

| Step | App Store | Google Play |
|------|-----------|-------------|
| Verify | Check the JWS signature with Apple's App Store Server Library | Call `purchases.subscriptionsv2.get`, or the one-time product equivalent |
| Confirm app | `bundleId`, `environment` | Package name |
| Confirm buyer | `appAccountToken` equals the signed-in user | `obfuscatedExternalAccountId` equals the signed-in user |
| Prevent reuse | Unique `originalTransactionId` | Unique purchase token |
| Follow changes | App Store Server Notifications V2 | Real-time developer notifications (Pub/Sub) |

- Don't use Apple's `verifyReceipt` endpoint in new code. It is deprecated.
- Never put store API keys in the app.
- Handle repeated and out-of-order notifications: treat each one as a signal to fetch the current state from the store.
- Accept sandbox transactions on the production server but mark them, because App Review buys in the sandbox.

RevenueCat does this for you; consume its webhooks instead.

## Subscription states

| State | Access | Show |
|-------|--------|------|
| Active | Yes | — |
| Canceled, not yet expired | Yes, until the expiry date | "Ends on …" |
| Grace period | Yes | Ask to update payment |
| Billing retry / on hold | No | Ask to update payment |
| Paused (Android) | No | Resume date |
| Expired | No | Paywall |
| Refunded or revoked | No | — |

Access and auto-renew are separate facts. Storing one `isSubscribed` flag removes access from users who canceled but already paid.

## Paywall requirements

- [ ] Localized price from the store, billing period, and what happens after a trial
- [ ] The full billed amount is the most prominent price; a "per month" figure for a yearly plan is secondary
- [ ] Restore purchases button
- [ ] Links to terms of use and privacy policy
- [ ] A visible way to close it, unless the whole app is paid
- [ ] First in-app purchase submitted together with an app version

## Testing

| Environment | Use for |
|-------------|---------|
| StoreKit configuration file (Xcode) | Local iOS UI work with no network; its transactions fail real server checks |
| Sandbox Apple Account | Device testing against Apple's sandbox, with accelerated renewals |
| TestFlight | Release build; purchases are free and use the sandbox |
| Play license testers | Purchases without charge, with accelerated renewals |
| Play internal track | The store-signed build; the tester must have opted in |

Cover these cases: success, cancel, declined card, pending then approved, pending then rejected, app killed before `finishTransaction`, restore on a second device, upgrade and downgrade, refund, expiry while offline, and signing in as another user on the same device.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| Product list is empty on iOS | Paid Apps agreement unsigned, product metadata incomplete, wrong bundle ID, or created minutes ago |
| Product list is empty on Android | App not on a testing track, product inactive, or tester not opted in |
| Works in Expo Go preview, fails in a build | The library was mocked; test in a development build |
| Purchases are refunded after three days on Android | `finishTransaction` never ran, so the purchase wasn't acknowledged |
| Same purchase arrives at every launch | Verification keeps failing, so it is never finished |
| "Already owned" when buying again | A consumable was finished with `isConsumable: false` |

## Sources

- [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- [Google Play: subscription lifecycle](https://developer.android.com/google/play/billing/lifecycle/subscriptions)
