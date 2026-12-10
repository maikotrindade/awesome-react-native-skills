---
name: react-native-new-architecture
description: React Native New Architecture overview — Fabric renderer, JSI, TurboModules. Default since RN 0.76 and the only architecture since RN 0.82. What changed and what it means for your app code.
---

# New Architecture

React Native's New Architecture replaces the old JSON bridge with three components: **JSI**, **Fabric**, and **TurboModules**. It became the **default in RN 0.76** (late 2024), and since **RN 0.82** the legacy architecture can't be turned back on.

---

## What Changed

| Old Architecture | New Architecture |
|-----------------|-----------------|
| Async JSON serialization bridge | JSI — direct C++ bindings, synchronous calls |
| Shadow tree synced from JS thread | Fabric — layout on UI thread, synchronous |
| All native modules loaded at startup | TurboModules — lazy, Codegen-verified |
| Concurrent React features (React 18+) blocked | Full concurrent mode support |
| `useNativeDriver: true` opt-in needed | Reanimated 4 animations run on the UI thread by default |

---

## JSI (JavaScript Interface)

JSI replaces the JSON bridge with direct C++ function calls between JS and native code. Key implications:

- Native functions can be **called synchronously** from JS
- JS objects are **passed by reference** (no serialization)
- Powers MMKV's synchronous API, Reanimated's worklets, and TurboModules

No changes needed in your JS code — JSI is transparent unless you're writing native modules.

---

## Fabric Renderer

Fabric is the new native rendering system. It unifies the JavaScript shadow tree with the native view tree and runs layout on the UI thread.

**What changes for app code:**

```tsx
// useLayoutEffect fires synchronously (same as React DOM behavior)
useLayoutEffect(() => {
  // measurements are available immediately — no async round-trip
  const node = ref.current;
}, []);

// measure() returns synchronously on the UI thread (Reanimated 4 + react-native-worklets)
import Animated, { measure, useAnimatedRef } from 'react-native-reanimated';
import { scheduleOnUI } from 'react-native-worklets';
const aref = useAnimatedRef<Animated.View>();
scheduleOnUI(() => {
  'worklet';
  const layout = measure(aref); // synchronous on UI thread
});
```

Concurrent React features (React 19 on RN 0.78+) work as expected:

```tsx
import { startTransition, useDeferredValue, Suspense } from 'react';

// Non-urgent state updates — won't block user input
startTransition(() => setSearchQuery(text));

// Defer expensive renders
const deferred = useDeferredValue(query);
```

---

## TurboModules

TurboModules replace bridge-based native modules. They are:
- **Lazy-loaded** — module code doesn't initialize until first call
- **Codegen-verified** — TypeScript spec is used to generate native boilerplate
- **Interoperable** — old bridge-style modules still load through the interop layer, but should be migrated to a spec

Most app developers interact with TurboModules only through third-party libraries. You need to know about them if you write a custom native module.

### TurboModule TypeScript Spec

```ts
// NativeMyModule.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  getValue(key: string): string | null;
  setValue(key: string, value: string): void;
}

export default TurboModuleRegistry.getEnforcing<Spec>('MyModule');
```

---

## Verify New Architecture Is Active

```tsx
// In your app (development only)
import { TurboModuleRegistry } from 'react-native';
console.log('New Arch active:', !!TurboModuleRegistry.get('DevSettings'));
```

On RN 0.82+ there is nothing to configure: `newArchEnabled` in `android/gradle.properties` and `RCT_NEW_ARCH_ENABLED` in the Podfile are ignored, and setting them to `false` no longer opts out. Projects still on 0.76–0.81 can opt out with `newArchEnabled=false`, but that path ends at 0.82.

---

## Third-Party Library Compatibility

Most popular libraries support the New Architecture. Check [reactnative.directory](https://reactnative.directory) and filter by "New Architecture".

Current major versions of the core ecosystem (React Navigation, Reanimated 4, Gesture Handler 3, FlashList v2, MMKV v4, React Native Firebase, React Native Screens) all target the New Architecture; Reanimated 4 and MMKV v4 require it.

**Interop Layer**: Old-style bridge modules (`RCT_EXPORT_MODULE` / `ReactContextBaseJavaModule` without a Codegen spec) only run through the interop layer. Treat it as a migration aid, not a long-term home — see `react-native-native-modules/core-choosing.md`.

---

## LayoutAnimation on New Architecture (Android)

`LayoutAnimation` is **not compatible** with New Architecture on Android. Use Reanimated 4 layout transitions instead:

```tsx
// Old — breaks on Android with New Architecture
LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
setExpanded(true);

// New — works everywhere
import Animated, { LinearTransition } from 'react-native-reanimated';
<Animated.View layout={LinearTransition.springify()}>
```

---

## Concurrent React in Practice

```tsx
import { Suspense, startTransition } from 'react';

function SearchScreen() {
  const [input, setInput] = useState('');
  const [query, setQuery] = useState('');

  const handleChange = (text: string) => {
    setInput(text);           // urgent: input feels instant
    startTransition(() => {
      setQuery(text);         // non-urgent: results can wait
    });
  };

  return (
    <>
      <TextInput value={input} onChangeText={handleChange} />
      <Suspense fallback={<ActivityIndicator />}>
        <SearchResults query={query} />
      </Suspense>
    </>
  );
}
```
