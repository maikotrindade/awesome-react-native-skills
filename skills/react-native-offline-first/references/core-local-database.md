---
name: react-native-offline-first-local-database
description: Local relational storage in React Native with expo-sqlite 58 and drizzle-orm 0.45 — WAL, schema, bundled migrations, live queries, transactions, indexes, and SQLCipher encryption.
---

# Local Database

```bash
npx expo install expo-sqlite expo-crypto
npm install drizzle-orm
npm install -D drizzle-kit babel-plugin-inline-import
```

`npm install drizzle-orm` installs 0.45. The 1.0 release candidate changes the migration format, so check its upgrade guide before copying the setup below.

## Schema

```ts
// db/schema.ts
import { index, integer, sqliteTable, text } from 'drizzle-orm/sqlite-core';

export const notes = sqliteTable(
  'notes',
  {
    id: text('id').primaryKey(), // UUID created on the device
    title: text('title').notNull(),
    body: text('body').notNull().default(''),
    updatedAt: integer('updated_at').notNull(), // epoch ms
    deletedAt: integer('deleted_at'), // tombstone, null when live
  },
  (table) => [index('notes_updated_at_idx').on(table.updatedAt)],
);

export const outbox = sqliteTable('outbox', {
  seq: integer('seq').primaryKey({ autoIncrement: true }),
  opId: text('op_id').notNull().unique(), // idempotency key
  entityId: text('entity_id').notNull(),
  kind: text('kind', { enum: ['upsert', 'delete'] }).notNull(),
  payload: text('payload', { mode: 'json' }).notNull(),
  attempts: integer('attempts').notNull().default(0),
  status: text('status', { enum: ['pending', 'failed'] }).notNull().default('pending'),
});

export const syncState = sqliteTable('sync_state', {
  key: text('key').primaryKey(),
  value: text('value').notNull(),
});
```

## Client

```ts
// db/client.ts
import { drizzle } from 'drizzle-orm/expo-sqlite';
import { openDatabaseSync } from 'expo-sqlite';
import * as schema from './schema';

const sqlite = openDatabaseSync('app.db', { enableChangeListener: true });
sqlite.execSync('PRAGMA journal_mode = WAL; PRAGMA foreign_keys = ON;');

export const db = drizzle(sqlite, { schema });
```

WAL lets reads continue during a write. `foreign_keys` is off by default in SQLite and must be set on every connection.

## Migrations

```ts
// drizzle.config.ts
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  dialect: 'sqlite',
  driver: 'expo',
  schema: './db/schema.ts',
  out: './drizzle',
});
```

The generated `.sql` files must be bundled:

```js
// metro.config.js
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);
config.resolver.sourceExts.push('sql');

module.exports = config;
```

```js
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [['inline-import', { extensions: ['.sql'] }]],
  };
};
```

Run `npx drizzle-kit generate` after each schema change and commit the `drizzle/` folder. Apply migrations before any screen queries the database:

```tsx
import { useMigrations } from 'drizzle-orm/expo-sqlite/migrator';
import type { ReactNode } from 'react';
import { Text } from 'react-native';
import migrations from '../drizzle/migrations';
import { db } from './client';

export function DatabaseGate({ children }: { children: ReactNode }) {
  const { success, error } = useMigrations(db, migrations);

  if (error) return <Text>Could not open local data: {error.message}</Text>;
  if (!success) return null; // keep the splash screen up
  return children;
}
```

- Never edit a migration that has shipped. Users upgrade from any older version, so each file must still run in order.
- An OTA update can carry a migration, but rolling the update back does not undo it. Keep changes additive: add columns first, drop them a release later.

Without Drizzle, use `SQLiteProvider` with an `onInit` that checks `PRAGMA user_version`.

## Live queries

```tsx
import { desc, isNull } from 'drizzle-orm';
import { useLiveQuery } from 'drizzle-orm/expo-sqlite';
import { FlatList, Text } from 'react-native';
import { db } from './client';
import { notes } from './schema';

export function NoteList() {
  const { data } = useLiveQuery(
    db.select().from(notes).where(isNull(notes.deletedAt)).orderBy(desc(notes.updatedAt)).limit(100),
  );

  return (
    <FlatList data={data} keyExtractor={(n) => n.id} renderItem={({ item }) => <Text>{item.title}</Text>} />
  );
}
```

`useLiveQuery` needs `enableChangeListener: true`. It re-runs when the queried table changes, so keep queries limited and indexed. Pass a dependency array as the second argument when the query uses props or state.

## Raw expo-sqlite

- `runAsync`, `getAllAsync` and the `db.sql` tagged template bind parameters safely.
- `execAsync` does not escape anything. Never interpolate user input into it.
- Wrap bulk inserts in one transaction. Separate commits are much slower.
- `withTransactionAsync` can pick up unrelated queries that run while it is open. Use `withExclusiveTransactionAsync` when that matters.

## Encryption

Set `"useSQLCipher": true` in the `expo-sqlite` config plugin, rebuild, then set the key before any other statement:

```ts
import * as Crypto from 'expo-crypto';
import * as SecureStore from 'expo-secure-store';
import { openDatabaseSync } from 'expo-sqlite';

export function openEncrypted() {
  let key = SecureStore.getItem('db-key');
  if (!key) {
    key = Array.from(Crypto.getRandomBytes(32), (b) => b.toString(16).padStart(2, '0')).join('');
    SecureStore.setItem('db-key', key);
  }
  const sqlite = openDatabaseSync('secure.db', { enableChangeListener: true });
  sqlite.execSync(`PRAGMA key = "x'${key}'"`); // hex generated above, not user input
  return sqlite;
}
```

SQLCipher can't open an existing plain database in place. Create a new file and copy the data. If the key is lost, so is the data, so handle the open failure by resyncing.

## Sources

- [expo-sqlite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- [Drizzle with Expo SQLite](https://orm.drizzle.team/docs/connect-expo-sqlite)
