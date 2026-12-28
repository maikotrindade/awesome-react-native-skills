---
name: react-native-observability-crash-reporting
description: Crash and error reporting in React Native — choosing Sentry 8 or Firebase Crashlytics 27, initialization, error boundaries including Expo Router's, handled errors, and user context.
---

# Crash Reporting

## Choosing

| | `@sentry/react-native` 8 | `@react-native-firebase/crashlytics` 27 |
|---|---|---|
| Native crashes | Yes | Yes |
| JS errors with source maps | Yes | JS stacks reported, no source map support |
| Tracing, replay, logs | Yes | No (separate Firebase Performance product) |
| Expo Go | JS errors only | Not supported, needs a development build |
| Pick it when | JS errors matter most, which is the usual case | The team already works in Firebase |

Run one crash reporter. Two SDKs compete for the same native signal handlers.

## Sentry setup

The wizard installs the package and patches Metro, app config and the root layout:

```bash
npx sentry@latest wizard reactNative
```

Manual setup starts with `npx expo install @sentry/react-native`, then:

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN, // public by design
  enabled: !__DEV__,
  environment: process.env.EXPO_PUBLIC_APP_ENV ?? 'production',
  tracesSampleRate: 0.1,
});

function RootLayout() {
  return <Stack />;
}

export default Sentry.wrap(RootLayout);
```

The config plugin and Metro plugin are covered in [core-symbolication](core-symbolication.md).

## Error boundaries

React boundaries catch errors thrown during rendering, lifecycle methods and constructors. They do not catch event handlers, timers or promises.

```tsx
import * as Sentry from '@sentry/react-native';
import { Button, Text, View } from 'react-native';
import { Checkout } from './Checkout';

export function CheckoutScreen() {
  return (
    <Sentry.ErrorBoundary
      fallback={({ resetError }) => (
        <View accessibilityRole="alert">
          <Text>Checkout failed to load.</Text>
          <Button title="Try again" onPress={resetError} />
        </View>
      )}
    >
      <Checkout />
    </Sentry.ErrorBoundary>
  );
}
```

Place one at the root and one around each independent feature, so a broken widget doesn't blank the app.

### Expo Router

`export { ErrorBoundary } from 'expo-router'` handles the error itself, so Sentry never sees it. Wrap the boundary:

```tsx
import { ErrorBoundary as RouterErrorBoundary } from 'expo-router';
import * as Sentry from '@sentry/react-native';

export const ErrorBoundary = Sentry.wrapExpoRouterErrorBoundary(RouterErrorBoundary);
```

From SDK 8.17.2, `getSentryExpoConfig(__dirname, { autoWrapExpoRouterErrorBoundary: true })` in `metro.config.js` wraps every re-export at build time.

## Handled errors

Unhandled errors and rejections are reported automatically. Errors you catch are not:

```ts
import * as Sentry from '@sentry/react-native';

export async function submitOrder(orderId: string, send: () => Promise<void>) {
  try {
    await send();
  } catch (error) {
    Sentry.captureException(error, {
      tags: { feature: 'checkout' },
      extra: { orderId },
    });
    throw error; // let the UI show its error state
  }
}
```

Don't report expected failures such as offline requests, validation errors or user cancellation. They bury real crashes.

## User context

```ts
import * as Sentry from '@sentry/react-native';

export const identify = (userId: string) => Sentry.setUser({ id: userId }); // opaque ID, no email
export const clearIdentity = () => Sentry.setUser(null); // on sign-out
```

## Crashlytics setup

```bash
npx expo install @react-native-firebase/app @react-native-firebase/crashlytics
```

Add both packages to `plugins` in app config. Use the modular API; the namespaced `crashlytics()` style is deprecated since v22.

```ts
import { getCrashlytics, log, recordError, setUserId } from '@react-native-firebase/crashlytics';

const crashlytics = getCrashlytics();

export async function reportError(error: Error, userId: string) {
  await setUserId(crashlytics, userId);
  log(crashlytics, 'checkout: payment rejected');
  recordError(crashlytics, error);
}
```

Crashlytics sends reports on the next app launch, so relaunch after a test crash.

## Sources

- [Sentry for Expo](https://docs.sentry.io/platforms/react-native/guides/expo/)
- [Sentry error boundary](https://docs.sentry.io/platforms/react-native/integrations/error-boundary/)
- [React Native Firebase Crashlytics](https://rnfirebase.io/crashlytics/usage)
