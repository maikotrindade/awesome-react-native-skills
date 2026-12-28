---
name: react-native-store-release
description: Shipping React Native and Expo apps to the App Store and Google Play — version numbers, iOS certificates and Android upload keys, EAS Submit and fastlane, privacy manifests, App Store privacy labels, Play Data safety, target SDK requirements, TestFlight, Play testing tracks, staged rollouts, and review rejections. Use when preparing a first submission, automating releases, or fixing a rejected or halted build.
metadata:
  author: maikotrindade
  version: "2026.12.0"
---

# React Native Store Release

> Store requirements as of December 2026, React Native 0.8x and Expo SDK 54–58. Stores change their rules every year, so check the linked pages before a submission. Build setup is in [core-eas](../react-native-expo/references/core-eas.md).

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Versioning & signing | Store versions vs build numbers, runtime version, upload keys, certificates, submitting with EAS or fastlane | [core-versioning-signing](references/core-versioning-signing.md) |
| Compliance | SDK minimums, privacy manifest, privacy labels, Data safety, permissions, account deletion | [core-compliance](references/core-compliance.md) |

## Features

| Topic | Description | Reference |
|-------|-------------|-----------|
| Tracks & rollout | TestFlight, Play tracks, phased and staged rollout, halting, hotfix choices | [features-tracks-rollout](references/features-tracks-rollout.md) |

## Best Practices

| Topic | Description | Reference |
|-------|-------------|-----------|
| Review checklist | Pre-submission checks, common rejections and how to resolve them | [best-practices-review](references/best-practices-review.md) |

## Key Recommendations

- **Never reuse a build number** — both stores reject duplicates, even after a failed upload
- **Test the exact binary you ship** — promote the tested build instead of rebuilding it
- **Always stage the rollout** — neither store can roll users back to an older binary
- **Declare what your SDKs collect** — labels cover third-party code too
- **Give reviewers a working account** — demo credentials and steps prevent the most avoidable rejection
- **Back up the Android upload key** — and enroll in Play App Signing so it can be reset
