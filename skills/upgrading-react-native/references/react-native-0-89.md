---
name: upgrading-react-native-0-89
description: Upgrading to React Native 0.89 — Swift Package Manager default, breaking changes, and CocoaPods migration commands.
---

# Upgrading to React Native 0.89

React 19.3, Metro 0.88. Source: [React Native 0.89 release post](https://reactnative.dev/blog/2026/12/09/react-native-0.89). Node.js 22.13.0+ is required [since 0.87](https://reactnative.dev/blog/2026/08/11/react-native-0.87).

## Required for every app

Add `@react-native/community-cli-plugin` to `devDependencies`, at the same version as `react-native`. It is no longer auto-detected.

## Swift Package Manager (iOS)

SPM is the default for new Community CLI apps created on macOS. Pass `--skip-spm` to `init` to use CocoaPods. Existing apps stay on CocoaPods until they migrate.

| Task | Command |
|------|---------|
| Migrate a CocoaPods app | `npx react-native spm add --deintegrate` |
| Revert to CocoaPods | `npx react-native spm deinit`, then `pod install` |
| Sync after upgrading an SPM app | `npx react-native spm update` |
| Generate `Package.swift` for a library that lacks one | `npx react-native spm scaffold` |

- `pod install` stops with an error on an SPM app.
- `run-ios` and `build-ios` sync Swift packages before building.
- Upgrading an SPM app from 0.88: add the CLI plugin, run `spm update`, then **Product → Clean Build Folder** in Xcode once. Otherwise the first build can fail with `failed to emit precompiled module`.
- 0.87–0.88 had SPM as experimental, with a different syntax (`spm --deintegrate`).

## Breaking changes

| Area | Change | Action |
|------|--------|--------|
| Android | `targetSdk` 37 | Update and test on API 37 |
| Android | Gradle plugin minimum Kotlin API 2.1 (bundled 2.3.21) | Upgrade Kotlin |
| Android | `rncore.h` removed | Include `FBReactNativeSpec.h`, call `FBReactNativeSpec_ModuleProvider` |
| Android | Pre-generated JNI codegen in libraries fails | Regenerate with 0.89 codegen |
| Android | `DefaultNewArchitectureEntryPoint` flags (`bridgelessEnabled`, `fabricEnabled`, `turboModulesEnabled`, `concurrentReactEnabled`, `isConfigurationValid`) and 3-arg `load(...)` removed | Delete usages |
| iOS | `RCTNativeAnimatedModule`, `RCTTimingModule`, `RCTBridge` initializers removed | Update native code and libraries |
| iOS | `bridgelessEnabled` removed from `RCTRootViewFactoryConfiguration` | Delete it |
| iOS | Swift `constantsToExport` override must return `[AnyHashable : Any]` | Drop the `!` |
| iOS | `contentInsetAdjustmentBehavior="automatic"` treats `contentContainerStyle` padding as a minimum at safe-area edges | Check list spacing |
| JS | `TextInput` `blurOnSubmit` removed | Use `submitBehavior` |
| JS | `View` `hasTVPreferredFocus`, `ScrollView` `unstable_getScrollParent` removed | Delete or reimplement |
| JS | `@react-native/assets-registry` removed | `AssetRegistry` from `react-native`, plus `@react-native/asset-utils` |
| JS | `SectionList` `scrollToLocation` accounts for section and sticky headers | Remove manual offsets |
| JS | Explicit `fadeDuration` on new `Image`s is now honored | Check image transitions |
| Metro | Custom resolvers must forward unhandled `metro:` specifiers to `context.resolveRequest`; `exports` resolution changed | Update resolver, check subpath imports |

This is the app-facing subset. See the release post for C++ and framework-level changes.

## Library compatibility

Check each native library's supported range before upgrading. Reanimated 4.7, for example, lists 0.86–0.88.
