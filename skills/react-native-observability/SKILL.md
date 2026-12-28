---
name: react-native-observability
description: Production monitoring for React Native and Expo — crash and error reporting with Sentry or Firebase Crashlytics, error boundaries, source map and dSYM upload, navigation tracing, release health, session replay, analytics events, and tracking consent. Use when adding Sentry or Crashlytics, fixing unreadable production stack traces, tracking screen performance, or adding analytics.
metadata:
  author: maikotrindade
  version: "2026.12.0"
---

# React Native Observability

> Targets React Native 0.8x, Expo SDK 54–58, `@sentry/react-native` 8 and React Native Firebase 27. Covers what happens after release; to profile on your own device see [react-native-performance](../react-native-performance/SKILL.md).

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Crash reporting | Sentry vs Crashlytics, init, error boundaries, handled errors, user and tag context | [core-crash-reporting](references/core-crash-reporting.md) |
| Symbolication | Source maps, Debug IDs, dSYMs, R8 mappings, EAS Build vs EAS Update uploads | [core-symbolication](references/core-symbolication.md) |

## Features

| Topic | Description | Reference |
|-------|-------------|-----------|
| Tracing & release health | Expo Router and React Navigation tracing, sample rates, crash-free sessions, OTA context | [features-tracing-release-health](references/features-tracing-release-health.md) |

## Best Practices

| Topic | Description | Reference |
|-------|-------------|-----------|
| Analytics & privacy | Typed events, consent and ATT, scrubbing, replay masking, store disclosures | [best-practices-analytics-privacy](references/best-practices-analytics-privacy.md) |

## Key Recommendations

- **Initialize first** — call `Sentry.init` at module scope in the root layout, before any component renders
- **Verify symbolication before launch** — throw a test error from a release build and read the stack trace
- **Upload source maps after every OTA update** — native builds upload automatically, `eas update` does not
- **Error boundaries only catch render errors** — event handlers and promises need `try`/`catch` or the global handler
- **Sample in production** — `tracesSampleRate: 1.0` is for development
- **Leave `sendDefaultPii` off** — turn it on only when your privacy policy and store disclosures cover it
