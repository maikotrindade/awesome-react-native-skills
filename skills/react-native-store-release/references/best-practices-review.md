---
name: react-native-store-release-review
description: Pre-submission checklist and common App Store and Google Play rejections for React Native apps, with the guideline behind each one and how to respond.
---

# Review Checklist

## Before submitting

**Binary**
- [ ] Release build tested on a physical device on each platform, installed from TestFlight or the internal track
- [ ] Upgrade tested over the live store version, not only a clean install
- [ ] Launch works offline and with every permission denied
- [ ] Production API URLs, no staging banners, no test ads or sandbox keys
- [ ] iPad checked if `supportsTablet` is on; reviewers may run iPhone apps on iPad too
- [ ] Production stack traces are readable

**Listing**
- [ ] Screenshots show the current UI, at the sizes the store asks for
- [ ] Privacy policy and support URLs load without login
- [ ] Privacy labels and Data safety match the SDKs in this build
- [ ] Age rating and content questionnaires are current

**Review notes**
- [ ] Demo account that won't expire, with any 2FA disabled or explained
- [ ] Steps to reach features that depend on hardware, location or a paid plan
- [ ] Backend for the demo account stays up during review

## Common rejections

| Store | Rule | Trigger | Fix |
|-------|------|---------|-----|
| Apple | 2.1 App completeness | Crash, placeholder content, broken login | Reproduce on the device and OS in the message; update review notes |
| Apple | 2.3 Accurate metadata | Screenshots or text don't match the app | Update the listing; often no new build needed |
| Apple | 3.1.1 In-app purchase | Digital goods sold outside IAP | Add IAP; see [core-choosing](../../react-native-monetization/references/core-choosing.md) for regional exceptions |
| Apple | 4.2 Minimum functionality | App is a wrapped website | Add native value, not only a WebView |
| Apple | 4.8 Login services | Social login with no privacy-focused option | Add Sign in with Apple or an equivalent |
| Apple | 5.1.1 Data collection | Vague purpose string, forced sign-up, no account deletion | Rewrite strings; allow guest use where an account isn't needed |
| Google | Data safety | Form contradicts observed traffic | Correct the form, or remove the SDK |
| Google | Permissions | Sensitive permission without core use | Remove it, or submit the declaration with a video |
| Google | Target API level | Target SDK too low | Upgrade and rebuild |

## Responding

1. Read the exact guideline number and look at the attached screenshot.
2. If the reviewer missed something, reply in App Store Connect with steps or a screen recording. A reply needs no new build.
3. If they are right, fix that issue and resubmit without unrelated changes.
4. Appeal only when you can point to the guideline text that supports you.

A metadata-only rejection can be resubmitted with the same binary. Every new binary needs a new build number.

## Automating checks

Run these in CI so a release can't skip them:

```bash
npx expo-doctor
npx expo config --type introspect   # resolved permissions, plist and manifest values
```

Then run the end-to-end smoke flow against the release build; see [features-ci](../../react-native-e2e-testing/references/features-ci.md).
