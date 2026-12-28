---
name: react-native-monetization-expo-iap
description: In-app purchases and subscriptions with expo-iap 6 — config plugin, useIAP, fetching products, requesting purchases on iOS and Android, server verification, finishing transactions, and restore.
---

# expo-iap

```bash
npx expo install expo-iap
```

Add `"expo-iap"` to `plugins` in app config, then create a new development build.

## Subscription screen

```tsx
import { ErrorCode, type Purchase, useIAP } from 'expo-iap';
import { useEffect, useState } from 'react';
import { ActivityIndicator, Button, Text, View } from 'react-native';
import { verifyOnServer } from './api';

const SKUS = ['pro_monthly', 'pro_yearly'];

export function Subscribe({ accountId, onUnlocked }: { accountId: string; onUnlocked: () => void }) {
  const [message, setMessage] = useState<string>();

  const { connected, subscriptions, fetchProducts, requestPurchase, finishTransaction, restorePurchases } =
    useIAP({
      onPurchaseSuccess: (purchase) => void complete(purchase),
      onPurchaseError: (error) => {
        if (error.code !== ErrorCode.UserCancelled) setMessage('The purchase did not go through.');
      },
    });

  useEffect(() => {
    if (!connected) return;
    fetchProducts({ skus: SKUS, type: 'subs' }).catch(() => setMessage('Could not load plans.'));
  }, [connected, fetchProducts]);

  async function complete(purchase: Purchase) {
    if (purchase.purchaseState !== 'purchased') {
      setMessage('Your payment is pending. Access starts once it clears.');
      return;
    }
    try {
      await verifyOnServer(purchase); // the server grants the entitlement
      await finishTransaction({ purchase, isConsumable: false });
      onUnlocked();
    } catch {
      setMessage('We could not confirm the purchase yet. We will try again.');
    }
  }

  function buy(sku: string) {
    const product = subscriptions.find((item) => item.id === sku);
    const offerToken =
      product?.platform === 'android'
        ? product.subscriptionOffers.find((offer) => offer.offerTokenAndroid)?.offerTokenAndroid
        : undefined;

    requestPurchase({
      type: 'subs',
      request: {
        apple: { sku, appAccountToken: accountId },
        google: {
          skus: [sku],
          obfuscatedAccountId: accountId,
          subscriptionOffers: offerToken ? [{ sku, offerToken }] : [],
        },
      },
    }).catch(() => undefined); // reported through onPurchaseError
  }

  if (!connected) return <ActivityIndicator />;

  return (
    <View>
      {subscriptions.map((item) => (
        <Button key={item.id} title={`${item.title}: ${item.displayPrice}`} onPress={() => buy(item.id)} />
      ))}
      <Button title="Restore purchases" onPress={() => void restorePurchases()} />
      {message ? <Text accessibilityRole="alert">{message}</Text> : null}
    </View>
  );
}
```

`verifyOnServer` is your endpoint; see [best-practices-validation-testing](best-practices-validation-testing.md).

## Rules

- **The result arrives in the callback.** Don't grant access from the promise `requestPurchase` returns.
- **Order matters:** verify, grant, then finish. If the app dies before finishing, the store sends the transaction again at the next launch, so the server must accept repeats.
- **`isConsumable: true`** consumes the item on Android so it can be bought again. Using it for a permanent unlock lets the store sell it twice.
- **Pending is normal.** Cash payments and parental approval can take days. Show a message and grant nothing.
- **`accountId` must be a UUID** for `appAccountToken`. It links the transaction to your user. Never send an email address.
- **Android subscriptions need an offer token.** The example takes the first one; with several base plans, choose by `basePlanIdAndroid`.

## Listening at app level

Renewals, approved pending payments and redeemed codes can arrive while the paywall is closed. Mount one component near the root that owns `useIAP` and its callbacks, and let screens call it through context. Two mounted hooks would each process every purchase.

## Restore

`restorePurchases()` refreshes `availablePurchases`. Send those to the server to rebuild entitlements, and tell the user when nothing was found. Call it only from a button, because it can prompt for the store password on iOS.

## Changing plans

- **iOS:** buy another product in the same subscription group. StoreKit handles the upgrade or downgrade.
- **Android:** pass the current `purchaseToken` and replacement parameters in the `google` request. Otherwise the user ends up with two subscriptions.

Link to store subscription management for cancellation: `https://apps.apple.com/account/subscriptions` and `https://play.google.com/store/account/subscriptions`.

## Sources

- [expo-iap](https://github.com/hyochan/expo-iap)
- [Google Play: process purchases](https://developer.android.com/google/play/billing/integrate#process)
