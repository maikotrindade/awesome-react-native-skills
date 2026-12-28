---
name: react-native-offline-first-choosing
description: Choosing an offline strategy for React Native — persisted TanStack Query cache, SQLite with a custom outbox, or a sync engine, compared by offline writes, data size, and backend requirements.
---

# Choosing an Offline Strategy

| | Persisted cache | SQLite + outbox | Sync engine |
|---|---|---|---|
| Example | TanStack Query + persister | expo-sqlite + Drizzle | PowerSync, WatermelonDB, Legend-State |
| Offline reads | Screens already visited | Everything synced | Everything synced |
| Offline writes | Simple, replayed in order | Yes, you control the rules | Yes, within the engine's model |
| Local search, joins, aggregates | No | Yes | Depends on the engine |
| Backend work | None | Push and pull endpoints | Engine's protocol or service |
| Main cost | Stale or missing screens | You own sync and conflicts | Dependency and schema constraints |

## Decision

1. Users only need to **see** recent data offline → persisted cache.
2. Users **create or edit** single records offline, conflicts are rare → persisted cache with paused mutations.
3. Users **work** offline for long periods, or need local search over thousands of rows → SQLite + outbox.
4. Several people edit the same records → evaluate a sync engine before building your own.

Storage is a separate choice. MMKV and AsyncStorage hold preferences and serialized caches; they are not a substitute for a database because every query loads the whole value.

## Questions to settle first

- Which entities work offline? List them; "everything" is rarely needed.
- How old may data be before the UI must say so?
- Who wins when the same field changed in two places?
- What happens to unsynced changes at sign-out?
- How much data can one account hold on the device?
