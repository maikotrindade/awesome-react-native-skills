---
name: react-native-observability-analytics-privacy
description: Analytics and privacy practices for React Native — typed event layer, screen tracking with Expo Router, Firebase consent mode, App Tracking Transparency, event scrubbing, replay masking, and store disclosures.
---

# Analytics & Privacy

## One typed entry point

Components call your wrapper, never the vendor SDK. Swapping vendors or adding a consent check then touches one file.

```ts
// analytics.ts
import { getAnalytics, logEvent } from '@react-native-firebase/analytics';

type Events = {
  checkout_started: { item_count: number };
  search_performed: { result_count: number };
};

let allowed = false;
export const setAnalyticsAllowed = (value: boolean) => {
  allowed = value;
};

export function track<K extends keyof Events>(name: K, params: Events[K]) {
  if (!allowed) return;
  void logEvent(getAnalytics(), name as string, params);
}
```

- Name events `object_action` in `snake_case` and keep a tracking plan in the repo.
- Send counts, enums and IDs. Never send free text, emails or search queries.
- Track outcomes (`order_completed`), not every tap.

## Screen tracking with Expo Router

```tsx
import { useSegments } from 'expo-router';
import { useEffect } from 'react';

export function useScreenTracking(onScreen: (route: string) => void) {
  const route = `/${useSegments().join('/')}`; // template: /users/[id]

  useEffect(() => {
    onScreen(route);
  }, [route, onScreen]);
}
```

Call it once in the root layout with a stable callback. Avoid `usePathname()` here: it returns `/users/42`, which leaks IDs and splits the data.

## Consent

| Requirement | Applies to | Action |
|-------------|------------|--------|
| App Tracking Transparency | iOS, when data is linked across other companies' apps or sites, or IDFA is read | `requestTrackingPermissionsAsync()` from `expo-tracking-transparency` |
| GDPR / ePrivacy | Users in the EEA and UK | Opt-in before non-essential analytics; store the choice and allow withdrawal |
| Ads consent | Apps showing ads | See [features-ads-consent](../../react-native-monetization/references/features-ads-consent.md) |

First-party analytics that is never shared for tracking does not need the ATT prompt. It still needs a privacy label.

For Firebase, disable collection until the user answers. In `firebase.json`:

```json
{
  "react-native": {
    "analytics_auto_collection_enabled": false
  }
}
```

```ts
import { getAnalytics, setAnalyticsCollectionEnabled } from '@react-native-firebase/analytics';

export const applyConsent = (granted: boolean) =>
  setAnalyticsCollectionEnabled(getAnalytics(), granted);
```

## Scrubbing

```ts
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  sendDefaultPii: false,
  beforeSend(event) {
    delete event.request?.headers;
    delete event.request?.data;
    return event;
  },
  beforeBreadcrumb(breadcrumb) {
    if (breadcrumb.data?.url) {
      breadcrumb.data.url = String(breadcrumb.data.url).split('?')[0];
    }
    return breadcrumb;
  },
});
```

Client-side scrubbing keeps data from leaving the device. Add server-side rules as a second layer.

## Session replay

`Sentry.mobileReplayIntegration()` masks text, images and vectors by default. Keep those defaults and unmask only static content you have reviewed. Check a real recording of the login and payment screens before enabling it for users.

## Store disclosures

Crash and analytics SDKs collect data you must declare in App Store privacy labels and the Play Data safety form. See [core-compliance](../../react-native-store-release/references/core-compliance.md).

## Sources

- [Sentry: scrubbing sensitive data](https://docs.sentry.io/platforms/react-native/data-management/sensitive-data/)
- [React Native Firebase Analytics](https://rnfirebase.io/analytics/usage)
- [expo-tracking-transparency](https://docs.expo.dev/versions/latest/sdk/tracking-transparency/)
