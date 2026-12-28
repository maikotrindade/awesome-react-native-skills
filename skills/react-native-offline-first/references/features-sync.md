---
name: react-native-offline-first-sync
description: Two-way sync for React Native over SQLite — transactional outbox, idempotent push, retry with backoff, cursor-based delta pull, tombstones, conflict resolution, and expo-background-task.
---

# Sync

Uses the `notes`, `outbox` and `syncState` tables from [core-local-database](core-local-database.md).

```
write → [row + outbox entry, one transaction] → UI updates from the database
sync  → push outbox in order → pull changes since cursor → apply → save cursor
```

## Local writes

```ts
// sync/write.ts
import * as Crypto from 'expo-crypto';
import { db } from '../db/client';
import { notes, outbox } from '../db/schema';

export function saveNote(input: { id?: string; title: string; body: string }) {
  const note = { ...input, id: input.id ?? Crypto.randomUUID(), updatedAt: Date.now() };

  db.transaction((tx) => {
    tx.insert(notes)
      .values(note)
      .onConflictDoUpdate({ target: notes.id, set: note })
      .run();
    tx.insert(outbox)
      .values({ opId: Crypto.randomUUID(), entityId: note.id, kind: 'upsert', payload: note })
      .run();
  });
}
```

The Drizzle expo-sqlite driver is synchronous. Use `.run()` inside a non-async callback; an `async` callback commits before its awaits finish.

Delete by setting `deletedAt` and queueing a `delete` entry. Removing the row would let the next pull bring it back.

## Push and pull

```ts
// sync/engine.ts
import { asc, eq } from 'drizzle-orm';
import { api, HttpError } from '../api/client';
import { db } from '../db/client';
import { notes, outbox, syncState } from '../db/schema';

let running: Promise<void> | null = null;

/** Safe to call from anywhere: concurrent calls share one run. */
export function sync(): Promise<void> {
  running ??= push()
    .then(pull)
    .finally(() => {
      running = null;
    });
  return running;
}

async function push() {
  for (;;) {
    const op = db
      .select()
      .from(outbox)
      .where(eq(outbox.status, 'pending'))
      .orderBy(asc(outbox.seq))
      .limit(1)
      .get();
    if (!op) return;

    try {
      await api.push(op.payload, { kind: op.kind, idempotencyKey: op.opId });
      db.delete(outbox).where(eq(outbox.seq, op.seq)).run();
    } catch (error) {
      const permanent =
        error instanceof HttpError &&
        error.status >= 400 &&
        error.status < 500 &&
        ![401, 408, 429].includes(error.status);

      db.update(outbox)
        .set({ attempts: op.attempts + 1, status: permanent ? 'failed' : 'pending' })
        .where(eq(outbox.seq, op.seq))
        .run();
      if (!permanent) throw error; // stop here and keep the order; the caller retries later
    }
  }
}

async function pull() {
  for (;;) {
    const cursor = db.select().from(syncState).where(eq(syncState.key, 'notes')).get()?.value;
    const page = await api.pull({ since: cursor });

    db.transaction((tx) => {
      const dirty = new Set(
        tx.select({ id: outbox.entityId }).from(outbox).all().map((row) => row.id),
      );
      for (const remote of page.changes) {
        if (dirty.has(remote.id)) continue; // a local edit is still waiting to be pushed
        tx.insert(notes).values(remote).onConflictDoUpdate({ target: notes.id, set: remote }).run();
      }
      tx.insert(syncState)
        .values({ key: 'notes', value: page.cursor })
        .onConflictDoUpdate({ target: syncState.key, set: { value: page.cursor } })
        .run();
    });

    if (!page.hasMore) return;
  }
}
```

`api` and `HttpError` are your own HTTP client. When a skipped record's local edit is finally pushed, the server must return or re-emit the merged record, or the skipped change is lost.

## Server contract

- **Idempotency:** store each key and return the original result for a repeat.
- **Cursor:** an opaque, server-issued sequence. Device clocks are wrong too often to use as a cursor.
- **Tombstones:** return deleted records with `deletedAt`. If old tombstones are purged, answer stale cursors with "full resync required".
- **Ordering:** apply the changes and save the cursor in one transaction, as above.

## Conflicts

| Strategy | Use for | Risk |
|----------|---------|------|
| Last write wins, by server arrival | Preferences, single-user data | Silently drops the earlier edit |
| Field-level merge | Forms and records with independent fields | Fields that depend on each other can disagree |
| Version check (`409` when the base version is old) | Stock, bookings, money | Needs UI for the user to resolve |
| CRDT (Yjs, Automerge) | Collaborative text | Larger payloads and a new data model |

Send the version each edit was based on. Without it the server can't detect a conflict.

## When to sync

```ts
// sync/triggers.ts
import NetInfo from '@react-native-community/netinfo';
import { AppState } from 'react-native';
import { sync } from './engine';

let attempt = 0;
let timer: ReturnType<typeof setTimeout> | undefined;

export function requestSync() {
  clearTimeout(timer);
  sync().then(
    () => {
      attempt = 0;
    },
    () => {
      const delay = Math.min(60_000, 1000 * 2 ** attempt++) * (0.5 + Math.random() / 2);
      timer = setTimeout(requestSync, delay);
    },
  );
}

export function startSyncTriggers() {
  const app = AppState.addEventListener('change', (s) => {
    if (s === 'active') requestSync();
  });
  const net = NetInfo.addEventListener((s) => {
    if (s.isConnected) requestSync();
  });
  return () => {
    app.remove();
    net();
    clearTimeout(timer);
  };
}
```

Also call `requestSync()` after each local write.

## Background sync

```ts
// sync/background.ts — import from the app entry file so the task is defined at startup
import * as BackgroundTask from 'expo-background-task';
import * as TaskManager from 'expo-task-manager';
import { sync } from './engine';

const TASK = 'background-sync';

TaskManager.defineTask(TASK, async () => {
  try {
    await sync();
    return BackgroundTask.BackgroundTaskResult.Success;
  } catch {
    return BackgroundTask.BackgroundTaskResult.Failed;
  }
});

export const enableBackgroundSync = () =>
  BackgroundTask.registerTaskAsync(TASK, { minimumInterval: 60 }); // minutes
```

- The interval is a minimum. The OS waits for enough battery and a network connection; Android's floor is 15 minutes.
- iOS stops running tasks after the user swipes the app away, until it is opened again.
- Tasks don't run on the iOS simulator. In a debug build on a device, call `BackgroundTask.triggerTaskWorkerForTestingAsync()`.
- The database must be migrated before the task touches it. A task can start the app without rendering `DatabaseGate`, so return early when migrations haven't run.

## Sources

- [expo-background-task](https://docs.expo.dev/versions/latest/sdk/background-task/)
