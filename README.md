# Awesome React Native Skills

A curated set of AI skills for building production React Native apps in 2026, distributed as a Claude Code marketplace plugin. Each section is a self-contained skill with a `SKILL.md` entry point and topical references under `references/`.

## Install

### Claude Code

```
/plugin marketplace add maikotrindade/awesome-react-native-skills
/plugin install awesome-react-native-skills@awesome-react-native-skills
```

### Cursor

Cursor loads Agent Skills from `~/.cursor/skills/` (all projects) or `.cursor/skills/` (one project).

```bash
git clone https://github.com/maikotrindade/awesome-react-native-skills.git
mkdir -p ~/.cursor/skills
cp -r awesome-react-native-skills/skills/* ~/.cursor/skills/
```

To scope the skills to a single project, copy them into `<project>/.cursor/skills/` instead.

### OpenAI Codex CLI

Codex loads skills from `~/.codex/skills/` (or `$CODEX_HOME/skills/`).

```bash
git clone https://github.com/maikotrindade/awesome-react-native-skills.git
mkdir -p ~/.codex/skills
cp -r awesome-react-native-skills/skills/* ~/.codex/skills/
```

Restart Cursor or Codex after copying so the new skills are picked up.

## Skills

### [react-native-core](skills/react-native-core/)

Native primitives and platform APIs that ship with React Native.

| Reference | Description |
|-----------|-------------|
| [core-components](skills/react-native-core/references/core-components.md) | View, Text, Image, TextInput, ScrollView — fundamental UI building blocks |
| [core-layout](skills/react-native-core/references/core-layout.md) | Flexbox layout system for positioning and aligning components |
| [core-styling](skills/react-native-core/references/core-styling.md) | StyleSheet API for creating and organizing component styles |
| [features-animations](skills/react-native-core/references/features-animations.md) | Built-in Animated API — timing, spring, composition |
| [features-easing](skills/react-native-core/references/features-easing.md) | Easing functions for custom animation curves |
| [features-touch-handling](skills/react-native-core/references/features-touch-handling.md) | Pressable, Touchable components, gesture responders |
| [features-keyboard](skills/react-native-core/references/features-keyboard.md) | Keyboard API, dismiss handling, KeyboardAvoidingView |
| [components-ui](skills/react-native-core/references/components-ui.md) | Modal, Switch, ActivityIndicator, RefreshControl |
| [features-lists](skills/react-native-core/references/features-lists.md) | FlatList and SectionList for large scrollable lists |
| [features-colors-theming](skills/react-native-core/references/features-colors-theming.md) | Colors, PlatformColor, Appearance API, dark mode |
| [features-platform-apis](skills/react-native-core/references/features-platform-apis.md) | Linking, Dimensions, Platform detection, AppState |
| [features-network](skills/react-native-core/references/features-network.md) | Fetch API for HTTP requests |
| [features-statusbar](skills/react-native-core/references/features-statusbar.md) | Status bar appearance, style, visibility |
| [features-share-vibration](skills/react-native-core/references/features-share-vibration.md) | Native share dialog and device vibration |
| [features-timers](skills/react-native-core/references/features-timers.md) | setTimeout, setInterval, requestAnimationFrame |
| [features-platform-specific](skills/react-native-core/references/features-platform-specific.md) | ToastAndroid, DrawerLayoutAndroid, ActionSheetIOS |
| [features-accessibility](skills/react-native-core/references/features-accessibility.md) | Screen reader support, labels, roles, states |
| [features-transforms](skills/react-native-core/references/features-transforms.md) | 2D and 3D transforms — rotate, scale, translate, skew |
| [features-new-architecture](skills/react-native-core/references/features-new-architecture.md) | Fabric, JSI, TurboModules — default since RN 0.76, the only architecture since 0.82 |
| [best-practices-debugging](skills/react-native-core/references/best-practices-debugging.md) | React Native DevTools, LogBox, Dev Menu |

### [react-native-ecosystem](skills/react-native-ecosystem/)

Production ecosystem libraries that sit on top of React Native.

| Reference | Description |
|-----------|-------------|
| [core-navigation](skills/react-native-ecosystem/references/core-navigation.md) | React Navigation v7 — NativeStack, tabs, drawer, typed routes |
| [core-state-management](skills/react-native-ecosystem/references/core-state-management.md) | Zustand, Jotai, Redux Toolkit — devtools and persistence |
| [core-data-fetching](skills/react-native-ecosystem/references/core-data-fetching.md) | TanStack Query v5 + Axios — queries, mutations, offline |
| [core-typescript](skills/react-native-ecosystem/references/core-typescript.md) | Strict config, component typing, navigation typing, zod |
| [features-reanimated](skills/react-native-ecosystem/references/features-reanimated.md) | Reanimated 4 — CSS animations, shared values, layout animations, v3 migration |
| [features-worklets](skills/react-native-ecosystem/references/features-worklets.md) | react-native-worklets — runtimes, scheduleOnUI/scheduleOnRN, background work |
| [features-gesture-handler](skills/react-native-ecosystem/references/features-gesture-handler.md) | Gesture Handler 3 — gesture hooks, composition, v2 migration |
| [features-flashlist](skills/react-native-ecosystem/references/features-flashlist.md) | FlashList v2 — recycling rules, masonry, chat lists, v1 migration |
| [features-storage](skills/react-native-ecosystem/references/features-storage.md) | MMKV, AsyncStorage, Expo SecureStore — choosing |
| [features-permissions](skills/react-native-ecosystem/references/features-permissions.md) | react-native-permissions — check, request, rationale |
| [features-push-notifications](skills/react-native-ecosystem/references/features-push-notifications.md) | FCM + APNs via Firebase, token registration |
| [best-practices-accessibility](skills/react-native-ecosystem/references/best-practices-accessibility.md) | a11y props, screen reader testing, focus management |
| [advanced-deep-linking](skills/react-native-ecosystem/references/advanced-deep-linking.md) | Universal Links, App Links, React Navigation linking |

### [react-native-expo](skills/react-native-expo/)

Expo toolchain — Router, EAS, modules, SDK upgrades.

| Reference | Description |
|-----------|-------------|
| [core-expo-router](skills/react-native-expo/references/core-expo-router.md) | File-based routing, layouts, route groups, API routes |
| [core-eas](skills/react-native-expo/references/core-eas.md) | EAS Build/Update/Submit/Deploy overview, eas.json |
| [features-eas-build](skills/react-native-expo/references/features-eas-build.md) | Build profiles, dev client, local builds, device install |
| [features-eas-update-deploy](skills/react-native-expo/references/features-eas-update-deploy.md) | OTA updates, EAS Hosting, CI/CD YAML workflows |
| [features-expo-modules](skills/react-native-expo/references/features-expo-modules.md) | create-expo-module, module DSL, config plugins |
| [features-upgrading](skills/react-native-expo/references/features-upgrading.md) | SDK 53–58 breaking changes, upgrade flow, doctor |
| [best-practices-ui](skills/react-native-expo/references/best-practices-ui.md) | expo-image, responsiveness, NativeTabs, navigation |
| [best-practices-data](skills/react-native-expo/references/best-practices-data.md) | fetch vs React Query, expo-secure-store, env vars |

### [react-native-reusables](skills/react-native-reusables/)

shadcn/ui-style components with NativeWind v4 and RN Primitives.

| Reference | Description |
|-----------|-------------|
| [core-overview](skills/react-native-reusables/references/core-overview.md) | What RNR is, differences from shadcn/ui |
| [core-installation](skills/react-native-reusables/references/core-installation.md) | CLI vs manual setup, PortalHost, dependencies |
| [core-customization](skills/react-native-reusables/references/core-customization.md) | components.json, global.css, tailwind.config, theme.ts |
| [features-components-overview](skills/react-native-reusables/references/features-components-overview.md) | Button, Input, Dialog, variants, asChild |
| [features-text-and-icons](skills/react-native-reusables/references/features-text-and-icons.md) | TextClassContext inheritance, Icon wrapper for Lucide |
| [features-forms-controls](skills/react-native-reusables/references/features-forms-controls.md) | Label, Input, Select, Checkbox, react-hook-form |
| [features-overlays-portals](skills/react-native-reusables/references/features-overlays-portals.md) | PortalHost, Dialog/Popover, contentInsets |
| [features-registry-cli](skills/react-native-reusables/references/features-registry-cli.md) | init, add, doctor; custom registries |
| [features-blocks](skills/react-native-reusables/references/features-blocks.md) | Auth blocks, Clerk integration |
| [best-practices-adding-components](skills/react-native-reusables/references/best-practices-adding-components.md) | CLI preference, path aliases, cn helper |
| [best-practices-troubleshooting](skills/react-native-reusables/references/best-practices-troubleshooting.md) | doctor, log levels, PortalHost, aliases |

### [otf-ui-native](skills/otf-ui-native/)

Free MIT React Native components for Expo apps on iOS, Android, and web, with shared component names and design tokens across OTF's native and web SDKs. Component props differ by platform.

| Reference | Description |
|-----------|-------------|
| [SKILL.md](skills/otf-ui-native/SKILL.md) | Add `@otfdashkit/ui-native` to an Expo app and wrap its root in `OTFProvider`. |
| [Getting started](skills/otf-ui-native/references/getting-started.md) | Install the package, configure the provider, and check native props before reusing web examples. |
| [Components and docs](https://otf-kit.dev/components?utm_source=directory&utm_medium=organic&utm_campaign=awesome-rn-skills&utm_content=2026-10-31-awesome-rn-skills-ui-native) | Browse the component gallery and setup docs. |

### [react-native-performance](skills/react-native-performance/)

Deep performance work — measurement, profiling, optimization.

| Reference | Description |
|-----------|-------------|
| [core-fps-rerenders](skills/react-native-performance/references/core-fps-rerenders.md) | FPS measurement, React Compiler, Concurrent React, worklets |
| [core-bundle-size](skills/react-native-performance/references/core-bundle-size.md) | Ruler, Emerge, source-map-explorer, tree shaking, R8, Hermes mmap |
| [features-tti](skills/react-native-performance/references/features-tti.md) | TTI methodology, cold-start markers, react-native-performance |
| [features-native-performance](skills/react-native-performance/references/features-native-performance.md) | TurboModule threading, view flattening, 16 KB alignment |
| [features-memory](skills/react-native-performance/references/features-memory.md) | JS leaks, native reference cycles, JNI refs, smart pointers |
| [best-practices-profiling](skills/react-native-performance/references/best-practices-profiling.md) | DevTools, Flashlight, Instruments, Android Profiler, Perfetto |

### [react-native-testing](skills/react-native-testing/)

Deep React Native Testing Library reference (v13 sync, v14 async). For end-to-end flows, see [react-native-e2e-testing](#react-native-e2e-testing).

| Reference | Description |
|-----------|-------------|
| [core-patterns](skills/react-native-testing/references/core-patterns.md) | Query priority, render/screen, userEvent vs fireEvent, waitFor |
| [reference-v13-api](skills/react-native-testing/references/reference-v13-api.md) | v13 API — sync render, React 18, fireEvent sync |
| [reference-v14-api](skills/react-native-testing/references/reference-v14-api.md) | v14 API — async render, React 19, v13→v14 migration |
| [best-practices-anti-patterns](skills/react-native-testing/references/best-practices-anti-patterns.md) | Wrong queries, waitFor misuse, missing await |

### [react-native-security](skills/react-native-security/)

Client-side hardening — secure storage, secrets, network, auth, integrity, OWASP MASVS.

| Reference | Description |
|-----------|-------------|
| [core-secure-storage](skills/react-native-security/references/core-secure-storage.md) | expo-secure-store, react-native-keychain, biometric-gated items, encrypted MMKV v4 |
| [core-secrets-bundle](skills/react-native-security/references/core-secrets-bundle.md) | What ships in the bundle, `EXPO_PUBLIC_` rules, backend proxies, source maps, R8 |
| [features-network-security](skills/react-native-security/references/features-network-security.md) | ATS, network security config, public key pinning and rotation |
| [features-authentication](skills/react-native-security/references/features-authentication.md) | OAuth + PKCE, token lifecycle, biometric unlock |
| [features-device-integrity](skills/react-native-security/references/features-device-integrity.md) | Jailbreak/root signals, App Attest, Play Integrity, screen capture |
| [best-practices-masvs](skills/react-native-security/references/best-practices-masvs.md) | OWASP MASVS v2 mapped to React Native, release checklist |

### [react-native-offline-first](skills/react-native-offline-first/)

Local-first data — SQLite, persisted caches, mutation queues and sync.

| Reference | Description |
|-----------|-------------|
| [core-choosing](skills/react-native-offline-first/references/core-choosing.md) | Persisted cache vs SQLite with an outbox vs a sync engine |
| [core-local-database](skills/react-native-offline-first/references/core-local-database.md) | expo-sqlite, Drizzle schema, migrations, live queries, SQLCipher |
| [features-offline-cache](skills/react-native-offline-first/references/features-offline-cache.md) | NetInfo, persisted TanStack Query cache, resumable mutations |
| [features-sync](skills/react-native-offline-first/references/features-sync.md) | Outbox, idempotent push, delta pull, conflicts, background sync |
| [best-practices-offline](skills/react-native-offline-first/references/best-practices-offline.md) | Offline UX, sign-out, test scenarios, troubleshooting |

### [react-native-observability](skills/react-native-observability/)

Production monitoring — crash reporting, symbolication, tracing, analytics and consent.

| Reference | Description |
|-----------|-------------|
| [core-crash-reporting](skills/react-native-observability/references/core-crash-reporting.md) | Sentry vs Crashlytics, init, error boundaries, handled errors |
| [core-symbolication](skills/react-native-observability/references/core-symbolication.md) | Source maps, dSYMs, R8 mappings, EAS Build and EAS Update uploads |
| [features-tracing-release-health](skills/react-native-observability/references/features-tracing-release-health.md) | Navigation tracing, sampling, crash-free sessions, rollout decisions |
| [best-practices-analytics-privacy](skills/react-native-observability/references/best-practices-analytics-privacy.md) | Typed events, consent and ATT, scrubbing, replay masking |

### [react-native-store-release](skills/react-native-store-release/)

Shipping to the App Store and Google Play — signing, compliance, rollout and review.

| Reference | Description |
|-----------|-------------|
| [core-versioning-signing](skills/react-native-store-release/references/core-versioning-signing.md) | Build numbers, runtime version, upload keys, certificates, EAS Submit, fastlane |
| [core-compliance](skills/react-native-store-release/references/core-compliance.md) | SDK minimums, privacy manifest, privacy labels, Data safety, permissions |
| [features-tracks-rollout](skills/react-native-store-release/references/features-tracks-rollout.md) | TestFlight, Play tracks, staged rollout, halting, hotfix choices |
| [best-practices-review](skills/react-native-store-release/references/best-practices-review.md) | Pre-submission checklist, common rejections, responding to review |

### [react-native-monetization](skills/react-native-monetization/)

In-app purchases, subscriptions and ads — StoreKit, Play Billing, RevenueCat, AdMob.

| Reference | Description |
|-----------|-------------|
| [core-choosing](skills/react-native-monetization/references/core-choosing.md) | When store billing is required, expo-iap vs RevenueCat, product types |
| [core-expo-iap](skills/react-native-monetization/references/core-expo-iap.md) | Products, purchase flow, finishing transactions, restore, plan changes |
| [features-revenuecat](skills/react-native-monetization/references/features-revenuecat.md) | Entitlements, offerings, custom and hosted paywalls, identity |
| [features-ads-consent](skills/react-native-monetization/references/features-ads-consent.md) | AdMob setup, UMP consent, ATT, test ads |
| [best-practices-validation-testing](skills/react-native-monetization/references/best-practices-validation-testing.md) | Server verification, subscription states, sandbox testing, troubleshooting |

### [react-native-i18n](skills/react-native-i18n/)

Internationalization — locale detection, i18next, plurals and `Intl` formatting, RTL, translation workflow.

| Reference | Description |
|-----------|-------------|
| [core-setup](skills/react-native-i18n/references/core-setup.md) | expo-localization / react-native-localize, i18next init, typed keys, language switching |
| [features-formatting](skills/react-native-i18n/references/features-formatting.md) | CLDR plurals, `Intl` numbers/dates/relative time on Hermes, polyfills |
| [features-rtl](skills/react-native-i18n/references/features-rtl.md) | `I18nManager`, `start`/`end` styles, mirroring, reload on direction change |
| [best-practices-workflow](skills/react-native-i18n/references/best-practices-workflow.md) | Key naming, i18next-cli extraction, pseudo-localization, per-app language |

### [react-native-e2e-testing](skills/react-native-e2e-testing/)

End-to-end testing with Maestro — flows, selectors, CI on EAS Workflows and GitHub Actions.

| Reference | Description |
|-----------|-------------|
| [core-maestro](skills/react-native-e2e-testing/references/core-maestro.md) | Install, testID selectors, core commands, running locally, Maestro Studio |
| [features-advanced-flows](skills/react-native-e2e-testing/references/features-advanced-flows.md) | Subflows, env, JavaScript, permissions, deep links, sign-in shortcuts |
| [features-ci](skills/react-native-e2e-testing/references/features-ci.md) | E2E build profile, EAS Workflows `type: maestro`, GitHub Actions emulators/simulators |
| [best-practices-stability](skills/react-native-e2e-testing/references/best-practices-stability.md) | Flakiness fixes, test data, coverage choices, Maestro vs Detox |

### [react-native-native-modules](skills/react-native-native-modules/)

Native code on the New Architecture — Turbo Modules, Fabric components, library authoring.

| Reference | Description |
|-----------|-------------|
| [core-choosing](skills/react-native-native-modules/references/core-choosing.md) | Turbo Module vs Fabric vs Expo Modules vs Nitro, local vs library |
| [core-turbo-modules](skills/react-native-native-modules/references/core-turbo-modules.md) | Spec, Codegen, type mapping, Kotlin and Objective-C++, Swift, events |
| [features-fabric-components](skills/react-native-native-modules/references/features-fabric-components.md) | `codegenNativeComponent`, props, events, commands, Android and iOS views |
| [best-practices-library-authoring](skills/react-native-native-modules/references/best-practices-library-authoring.md) | create-react-native-library, builder-bob, testing, Expo config plugin, publishing |

### [react-native-brownfield-migration](skills/react-native-brownfield-migration/)

Incremental adoption of React Native or Expo inside existing native iOS/Android apps.

| Reference | Description |
|-----------|-------------|
| [quick-start](skills/react-native-brownfield-migration/references/quick-start.md) | Shared preflight and path-selection gate (Expo vs bare) |
| [expo-create-app](skills/react-native-brownfield-migration/references/expo-create-app.md) | Scaffold a new Expo app before brownfield setup |
| [expo-quick-start](skills/react-native-brownfield-migration/references/expo-quick-start.md) | Expo plugin setup and packaging readiness |
| [expo-ios-integration](skills/react-native-brownfield-migration/references/expo-ios-integration.md) | Expo iOS packaging and host startup integration |
| [expo-android-integration](skills/react-native-brownfield-migration/references/expo-android-integration.md) | Expo Android packaging, publish, and host integration |
| [bare-quick-start](skills/react-native-brownfield-migration/references/bare-quick-start.md) | Bare React Native baseline setup |
| [bare-ios-xcframework-generation](skills/react-native-brownfield-migration/references/bare-ios-xcframework-generation.md) | Bare iOS XCFramework generation |
| [bare-android-aar-generation](skills/react-native-brownfield-migration/references/bare-android-aar-generation.md) | Bare Android AAR generation and publish |
| [bare-ios-native-integration](skills/react-native-brownfield-migration/references/bare-ios-native-integration.md) | Bare iOS host integration |
| [bare-android-native-integration](skills/react-native-brownfield-migration/references/bare-android-native-integration.md) | Bare Android host integration |

### [upgrading-react-native](skills/upgrading-react-native/)

Full React Native upgrade workflow — rn-diff-purge diffs, dependencies, React, Expo SDK alignment.

| Reference | Description |
|-----------|-------------|
| [upgrading-react-native](skills/upgrading-react-native/references/upgrading-react-native.md) | Router — choose the right upgrade path |
| [upgrade-helper-core](skills/upgrading-react-native/references/upgrade-helper-core.md) | Core Upgrade Helper workflow and reliability gates |
| [upgrading-dependencies](skills/upgrading-react-native/references/upgrading-dependencies.md) | Dependency compatibility checks and migration planning |
| [react](skills/upgrading-react-native/references/react.md) | React and React 19 upgrade alignment rules |
| [react-native-0-89](skills/upgrading-react-native/references/react-native-0-89.md) | 0.89 breaking changes and Swift Package Manager |
| [expo-sdk-upgrade](skills/upgrading-react-native/references/expo-sdk-upgrade.md) | Expo SDK-specific upgrade layer (conditional) |
| [upgrade-verification](skills/upgrading-react-native/references/upgrade-verification.md) | Manual post-upgrade verification checklist |
| [monorepo-singlerepo-targeting](skills/upgrading-react-native/references/monorepo-singlerepo-targeting.md) | Monorepo and single-repo command scoping |

### [github](skills/github/)

GitHub workflow patterns for React Native repos using `gh` CLI — PRs, stacked PRs, squash merge, rebase.

| Reference | Description |
|-----------|-------------|
| [stacked-pr-workflow](skills/github/references/stacked-pr-workflow.md) | Merge stacked PRs into main as individual squash commits |

### [github-actions](skills/github-actions/)

GitHub Actions patterns for React Native iOS simulator and Android emulator cloud builds with downloadable artifacts.

| Reference | Description |
|-----------|-------------|
| [gha-ios-composite-action](skills/github-actions/references/gha-ios-composite-action.md) | Composite `action.yml` for iOS simulator `.app.tar.gz` builds |
| [gha-android-composite-action](skills/github-actions/references/gha-android-composite-action.md) | Composite `action.yml` for Android emulator `.apk` builds |
| [gha-workflow-and-downloads](skills/github-actions/references/gha-workflow-and-downloads.md) | End-to-end workflow wiring plus `gh` and REST download commands |

## How to use

Install via the marketplace commands above, or point Claude (or your agent harness) directly at this repo and load the skill whose section matches your task. The `SKILL.md` at the root of each section is the entry point; it cross-links to deeper references and to sibling skills.

## Contributing

Fixes, updates and new skills are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the file conventions, checks and commit rules.

## License

[GNU GPL v3.0](LICENSE)
