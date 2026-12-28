---
name: react-native-store-release-tracks-rollout
description: Testing tracks and gradual rollout for React Native apps — TestFlight groups, Google Play internal, closed and production tracks, phased and staged releases, halting a release, and choosing between an OTA update and a new binary.
---

# Tracks & Rollout

## Testing tracks

| Track | Audience | Review | Notes |
|-------|----------|--------|-------|
| TestFlight internal | Up to 100 App Store Connect users | No | Available after processing |
| TestFlight external | Up to 10,000 by email or link | Beta review for the first build of a version | Builds expire after 90 days |
| Play internal | Up to 100 testers | Usually none | Available within seconds or minutes |
| Play closed | Lists or groups | Yes | Needed for new personal accounts |
| Play open | Anyone | Yes | Public listing |

Personal Play accounts created after November 13, 2023 can't publish to production until a closed test has had at least 12 testers opted in continuously for 14 days. Start it early, because it sets the earliest launch date.

## Promote, don't rebuild

Move the tested binary forward: assign the TestFlight build to the App Store version, or promote the Play release from internal to production. A rebuild can pick up different dependencies.

## Gradual rollout

| | App Store phased release | Google Play staged rollout |
|---|---|---|
| Steps | Fixed over 7 days: 1, 2, 5, 10, 20, 50, 100% | Any percentage you choose |
| Applies to | Automatic updates only; anyone can update manually | Selected share of users |
| Stop | Pause, for up to 30 days in total | Halt |
| First release | Not available | Not available |

EAS Submit can start a staged Play rollout:

```json
{
  "submit": {
    "staged": {
      "android": {
        "track": "production",
        "releaseStatus": "inProgress",
        "rollout": 0.05
      }
    }
  }
}
```

A workable schedule is 5% → 20% → 50% → 100%, at least a day apart. Move on only when crash-free sessions and ANRs match the previous release; see [release health](../../react-native-observability/references/features-tracing-release-health.md).

## When something breaks

Neither store can downgrade installed apps. Stop the rollout first, then pick the fix:

| Fault | Fix | Speed |
|-------|-----|-------|
| JS or assets, runtime unchanged | [EAS Update](../../react-native-expo/references/features-eas-update-deploy.md) | Minutes |
| Behind a remote flag | Turn the flag off | Minutes |
| Native code, permissions, SDK | New binary with a higher build number; request expedited review on iOS | Hours to days |
| Backend change broke old clients | Restore compatibility on the server | Your deploy time |

OTA updates may fix bugs but must not change the app's primary purpose or bypass review. Ship new features that need native code in a binary.

## Forced updates

Keep a minimum supported version on the server and compare it at launch. Show a blocking screen with a store link only below that minimum. Android can use Play in-app updates instead. Build this before the first release, because old versions can't be taught to check later.

## After release

- Tag the commit with version and build number.
- Archive source maps, dSYMs and R8 mappings; see [core-symbolication](../../react-native-observability/references/core-symbolication.md).
- Keep the previous runtime's update channel working until its users have moved on.

## Sources

- [Apple: phased release](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/)
- [Google Play: testing requirements for new personal accounts](https://support.google.com/googleplay/android-developer/answer/14151465)
