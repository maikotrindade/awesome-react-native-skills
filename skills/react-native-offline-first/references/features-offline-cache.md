---
name: react-native-offline-first-offline-cache
description: Offline reads and simple offline writes in React Native with TanStack Query v5 — NetInfo and onlineManager, AppState focus, PersistQueryClientProvider, gcTime and maxAge, and mutations that resume after a restart.
---

# Offline Cache with TanStack Query

Query basics are in [core-data-fetching](../../react-native-ecosystem/references/core-data-fetching.md). This page covers what changes when the device is offline.

```bash
npx expo install @react-native-community/netinfo @react-native-async-storage/async-storage
npm install @tanstack/react-query @tanstack/react-query-persist-client @tanstack/query-async-storage-persister
```

## Connectivity and focus

```ts
// query/online.ts
import NetInfo from '@react-native-community/netinfo';
import { focusManager, onlineManager } from '@tanstack/react-query';
import { AppState } from 'react-native';

onlineManager.setEventListener((setOnline) =>
  NetInfo.addEventListener((state) => setOnline(!!state.isConnected)),
);

AppState.addEventListener('change', (status) => focusManager.setFocused(status === 'active'));
```

| NetInfo field | Meaning |
|---------------|---------|
| `isConnected` | A network interface is up. It is still true behind a captive portal |
| `isInternetReachable` | A probe request succeeded. It is `null` until the first check finishes |

Use either as a hint. Only a successful request proves the server is reachable, so always handle request failure.

## Persisted client

```tsx
// query/provider.tsx
import AsyncStorage from '@react-native-async-storage/async-storage';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';
import { QueryClient } from '@tanstack/react-query';
import { PersistQueryClientProvider } from '@tanstack/react-query-persist-client';
import type { ReactNode } from 'react';
import { type NewNote, postNote } from '../api/notes';
import './online';

const DAY = 24 * 60 * 60 * 1000;

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: { gcTime: 7 * DAY, staleTime: 60_000 },
  },
});

// Functions can't be serialized: restored mutations find theirs by key.
queryClient.setMutationDefaults(['notes', 'create'], {
  mutationFn: (note: NewNote) => postNote(note),
  retry: 3,
});

const persister = createAsyncStoragePersister({ storage: AsyncStorage });

export function QueryProvider({ children }: { children: ReactNode }) {
  return (
    <PersistQueryClientProvider
      client={queryClient}
      persistOptions={{ persister, maxAge: 7 * DAY, buster: 'v1' }}
      onSuccess={() => {
        void queryClient.resumePausedMutations().then(() => queryClient.invalidateQueries());
      }}
    >
      {children}
    </PersistQueryClientProvider>
  );
}
```

- `gcTime` must be at least `maxAge`. The default of 5 minutes discards restored data.
- Change `buster` whenever the shape of cached data changes.
- Exclude sensitive queries with `dehydrateOptions.shouldDehydrateQuery`; the cache is stored as plain text.
- The whole cache is one serialized value. If it grows past a few megabytes, move to a [local database](core-local-database.md).

## Offline mutations

```ts
// notes/useCreateNote.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import * as Crypto from 'expo-crypto';
import type { NewNote } from '../api/notes';

export function useCreateNote() {
  const client = useQueryClient();

  const mutation = useMutation<unknown, Error, NewNote, { previous?: NewNote[] }>({
    mutationKey: ['notes', 'create'], // mutationFn comes from setMutationDefaults
    scope: { id: 'notes' }, // run one at a time, in order
    onMutate: async (note) => {
      await client.cancelQueries({ queryKey: ['notes'] });
      const previous = client.getQueryData<NewNote[]>(['notes']);
      client.setQueryData<NewNote[]>(['notes'], (old = []) => [note, ...old]);
      return { previous };
    },
    onError: (_error, _note, context) => client.setQueryData(['notes'], context?.previous),
    onSettled: () => client.invalidateQueries({ queryKey: ['notes'] }),
  });

  return (title: string) => mutation.mutate({ id: Crypto.randomUUID(), title });
}
```

While offline the mutation has `isPaused: true` and resumes on reconnect. Use that flag to show "Waiting for connection" instead of a spinner.

Callbacks passed to `useMutation` are lost when the app restarts. Anything that must run for a resumed mutation belongs in `setMutationDefaults`.

This approach suits a handful of independent writes. For long offline sessions or dependent edits use an [outbox](features-sync.md).

## Sources

- [TanStack Query: React Native](https://tanstack.com/query/latest/docs/framework/react/react-native)
- [persistQueryClient](https://tanstack.com/query/latest/docs/framework/react/plugins/persistQueryClient)
