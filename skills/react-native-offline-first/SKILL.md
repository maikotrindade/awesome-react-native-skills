---
name: react-native-offline-first
description: Offline-first data for React Native and Expo — expo-sqlite and Drizzle ORM as a local database, schema migrations, live queries, connectivity with NetInfo, persisted TanStack Query cache, outbox mutation queues, delta sync, conflict resolution, and background sync. Use when an app must read or write without a connection, store relational data on device, or sync local changes to a server.
metadata:
  author: maikotrindade
  version: "2026.12.0"
---

# React Native Offline-First

> Targets React Native 0.8x, Expo SDK 54–58, expo-sqlite 58, drizzle-orm 0.45 and TanStack Query v5. For key-value storage see [features-storage](../react-native-ecosystem/references/features-storage.md); for tokens see [core-secure-storage](../react-native-security/references/core-secure-storage.md).

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Choosing | Cached server state vs local database vs sync engine, and what each costs | [core-choosing](references/core-choosing.md) |
| Local database | expo-sqlite, WAL, Drizzle schema and live queries, bundled migrations, SQLCipher | [core-local-database](references/core-local-database.md) |

## Features

| Topic | Description | Reference |
|-------|-------------|-----------|
| Offline cache | NetInfo, `onlineManager`, persisted queries, paused mutations that survive a restart | [features-offline-cache](references/features-offline-cache.md) |
| Sync | Outbox, idempotency, delta pull, tombstones, conflicts, background sync | [features-sync](references/features-sync.md) |

## Best Practices

| Topic | Description | Reference |
|-------|-------------|-----------|
| Testing & UX | Offline states, failure cases to test, sign-out, troubleshooting | [best-practices-offline](references/best-practices-offline.md) |

## Key Recommendations

- **Start with a persisted cache** — add a database only when users write offline or query data locally
- **The UI reads local data** — the network updates the database, and the database updates the screen
- **Create IDs on the device** — UUIDs let a record exist before the server has seen it
- **Make every write idempotent** — a lost response means the same request is sent again
- **Commit the change and its outbox row together** — one transaction, or a crash loses the sync
- **Don't depend on background tasks** — the OS decides when they run; sync on foreground and reconnect too
