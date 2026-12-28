---
name: react-native-observability-tracing-release-health
description: Production performance tracing and release health in React Native — Sentry's Expo Router and React Navigation integrations, time to initial display, custom spans, sampling, crash-free sessions, and rollout decisions.
---

# Tracing & Release Health

## Expo Router

```tsx
import { isRunningInExpoGo } from 'expo';
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  integrations: [
    Sentry.expoRouterIntegration({ enableTimeToInitialDisplay: !isRunningInExpoGo() }),
  ],
  enableNativeFramesTracking: !isRunningInExpoGo(),
});
```

The integration finds the navigation container itself. Transactions are grouped by template (`/users/[id]`). Concrete paths and params are attached only when `sendDefaultPii` is on.

`Sentry.wrapExpoRouter(useRouter())` links each navigation to the `push`, `replace` or `prefetch` call that started it.

## React Navigation

```tsx
import { NavigationContainer, createNavigationContainerRef } from '@react-navigation/native';
import * as Sentry from '@sentry/react-native';
import { RootNavigator } from './RootNavigator';

const navigationRef = createNavigationContainerRef();
const navigationIntegration = Sentry.reactNavigationIntegration({
  enableTimeToInitialDisplay: true,
});

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  integrations: [navigationIntegration],
});

export default function App() {
  return (
    <NavigationContainer
      ref={navigationRef}
      onReady={() => navigationIntegration.registerNavigationContainer(navigationRef)}
    >
      <RootNavigator />
    </NavigationContainer>
  );
}
```

## Custom spans

```ts
import * as Sentry from '@sentry/react-native';

export const syncInbox = (run: () => Promise<void>) =>
  Sentry.startSpan({ name: 'inbox.sync', op: 'task' }, run);
```

Measure user-visible work such as sync, image upload or checkout, not every function.

## Sampling

| Option | Development | Production starting point |
|--------|-------------|---------------------------|
| `tracesSampleRate` | `1.0` | `0.05`–`0.2`, adjusted to volume |
| `profilesSampleRate` (relative to traces) | `1.0` | `0.1` or off |
| `replaysSessionSampleRate` | `1.0` | `0`–`0.1` |
| `replaysOnErrorSampleRate` | `1.0` | `1.0` |

Errors are not affected by `tracesSampleRate`.

## Release health

Session tracking is on by default and gives crash-free sessions and users per release. Compare each release with the previous one at a similar adoption level, because early adopters skew the first hours.

- **Watch crashes and ANRs separately.** Google Play lowers visibility past its [Android vitals](https://developer.android.com/topic/performance/vitals) bad-behavior thresholds: 1.09% user-perceived crash rate and 0.47% user-perceived ANR rate, overall.
- **Separate OTA updates.** One native version can run several JS bundles. Filter by update ID before blaming a store release.
- **Alert on change, not count.** Useful alerts: a new issue in the latest release, a regression of a resolved issue, crash-free sessions below your target.

## When a rollout goes wrong

1. Halt the staged rollout; see [features-tracks-rollout](../../react-native-store-release/references/features-tracks-rollout.md).
2. JS-only fault: roll back or republish with [EAS Update](../../react-native-expo/references/features-eas-update-deploy.md).
3. Native fault: ship a new binary. An OTA update can't change native code.

## Sources

- [Sentry Expo Router instrumentation](https://docs.sentry.io/platforms/react-native/guides/expo/tracing/instrumentation/expo-router/)
- [Sentry React Navigation instrumentation](https://docs.sentry.io/platforms/react-native/tracing/instrumentation/react-navigation/)
