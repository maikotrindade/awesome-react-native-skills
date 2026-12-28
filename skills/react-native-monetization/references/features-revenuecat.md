---
name: react-native-monetization-revenuecat
description: Subscriptions with RevenueCat's react-native-purchases 12 — configuration, entitlement hook, offerings and packages, purchase errors, hosted paywalls, restore, and linking purchases to users.
---

# RevenueCat

```bash
npx expo install react-native-purchases react-native-purchases-ui
```

In the dashboard: add products, attach them to an **entitlement** (`pro`), and group them as packages in an **offering**. The app reads the current offering, so plans can change without a release.

## Configure once

```ts
// billing/configure.ts
import { Platform } from 'react-native';
import Purchases from 'react-native-purchases';

export function configureBilling() {
  const apiKey = Platform.select({
    ios: process.env.EXPO_PUBLIC_RC_IOS_KEY,
    android: process.env.EXPO_PUBLIC_RC_ANDROID_KEY,
  });
  if (!apiKey) throw new Error('Missing RevenueCat API key');
  Purchases.configure({ apiKey });
}
```

Call it at startup before any other `Purchases` call. These public SDK keys may ship in the app; secret keys (`sk_`) belong on the server only.

RevenueCat's Test Store key lets you try purchases before the store products exist. Use it in development only and ship the platform keys.

## Entitlement hook

```ts
// billing/useIsPro.ts
import { useEffect, useState } from 'react';
import Purchases, { type CustomerInfo } from 'react-native-purchases';

/** undefined while loading */
export function useIsPro() {
  const [isPro, setIsPro] = useState<boolean>();

  useEffect(() => {
    const update = (info: CustomerInfo) => setIsPro('pro' in info.entitlements.active);

    Purchases.addCustomerInfoUpdateListener(update);
    Purchases.getCustomerInfo().then(update, () => setIsPro(false));
    return () => {
      Purchases.removeCustomerInfoUpdateListener(update);
    };
  }, []);

  return isPro;
}
```

Treat `undefined` as loading so paying users never see the paywall flash. Customer info is cached, so this works offline after the first fetch.

## Custom paywall

```tsx
import { useEffect, useState } from 'react';
import { Alert, Button, View } from 'react-native';
import Purchases, { type PurchasesPackage } from 'react-native-purchases';

export function Paywall({ onUnlocked }: { onUnlocked: () => void }) {
  const [packages, setPackages] = useState<PurchasesPackage[]>([]);

  useEffect(() => {
    Purchases.getOfferings()
      .then((offerings) => setPackages(offerings.current?.availablePackages ?? []))
      .catch(() => Alert.alert('Could not load plans'));
  }, []);

  async function buy(selected: PurchasesPackage) {
    try {
      const { customerInfo } = await Purchases.purchasePackage(selected);
      if ('pro' in customerInfo.entitlements.active) onUnlocked();
    } catch (error) {
      const { code } = error as { code?: string };
      if (code !== Purchases.PURCHASES_ERROR_CODE.PURCHASE_CANCELLED_ERROR) {
        Alert.alert('The purchase did not go through');
      }
    }
  }

  async function restore() {
    try {
      const info = await Purchases.restorePurchases();
      if ('pro' in info.entitlements.active) onUnlocked();
      else Alert.alert('No previous purchase found');
    } catch {
      Alert.alert('Could not restore purchases');
    }
  }

  return (
    <View>
      {packages.map((item) => (
        <Button
          key={item.identifier}
          title={`${item.product.title}: ${item.product.priceString}`}
          onPress={() => void buy(item)}
        />
      ))}
      <Button title="Restore purchases" onPress={() => void restore()} />
    </View>
  );
}
```

## Hosted paywall

```ts
import RevenueCatUI, { PAYWALL_RESULT } from 'react-native-purchases-ui';

/** Resolves true when the user has `pro` afterwards. */
export async function requirePro() {
  const result = await RevenueCatUI.presentPaywallIfNeeded({
    requiredEntitlementIdentifier: 'pro',
  });
  return (
    result === PAYWALL_RESULT.NOT_PRESENTED || // already entitled
    result === PAYWALL_RESULT.PURCHASED ||
    result === PAYWALL_RESULT.RESTORED
  );
}
```

## Identity

- Call `Purchases.logIn(userId)` after sign-in and `Purchases.logOut()` at sign-out. Purchases made while anonymous move to the account on `logIn`.
- Use an opaque ID. An email address is guessable and is personal data.
- For content served by your backend, check the entitlement there through webhooks or the REST API. The client check only controls the UI.

## Sources

- [Configuring the SDK](https://www.revenuecat.com/docs/getting-started/configuring-sdk)
- [Displaying paywalls](https://www.revenuecat.com/docs/tools/paywalls/displaying-paywalls)
