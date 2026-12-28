---
name: react-native-offline-first-best-practices
description: Offline UX and testing for React Native — sync status, failed changes, sign-out with unsynced data, test scenarios for flaky networks, and troubleshooting stale or duplicated records.
---

# Offline Testing & UX

## What the user sees

| State | Show |
|-------|------|
| Offline with data | Content as usual, with a small "Offline" note. No blocking modal |
| Offline, never loaded | An explanation and a retry button, not an endless spinner |
| Change not synced yet | Subtle pending mark on that item |
| Change rejected by the server | Visible error on the item with edit, retry and discard |
| Action that needs the server (payment, invite) | Disabled, with the reason |

Announce status changes to screen readers with `accessibilityLiveRegion` on Android and `AccessibilityInfo.announceForAccessibility` on iOS.

## Sign-out

1. Try a final sync.
2. If changes remain in the outbox, tell the user how many will be lost and let them cancel.
3. Clear the database, the persisted query cache and stored tokens.

Use one database file per account when users switch accounts often.

## Test scenarios

- [ ] Launch in airplane mode after a full kill
- [ ] Edit offline, kill the app, relaunch online: the change syncs once
- [ ] Drop the connection after the server commits but before the response arrives: no duplicate
- [ ] Edit the same record on two devices, then reconnect both
- [ ] Delete on one device while another edits
- [ ] Token expires while offline: sync resumes after refresh, and the outbox is intact
- [ ] Server rejects one change with `422`: later changes still go through
- [ ] Upgrade from the oldest supported version with a populated database
- [ ] Device clock set a day ahead

Test the engine in Jest with a fake `api`. Use a device for connectivity: airplane mode, or Network Link Conditioner on iOS.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| Restored cache disappears after minutes | `gcTime` lower than `maxAge` |
| Paused mutation never runs after a restart | No `setMutationDefaults` for its key, or `resumePausedMutations` not called |
| Duplicate records | Server ignores the idempotency key, or IDs are created on the server |
| Deleted item returns | Row removed locally with no tombstone or outbox entry |
| `no such table` on first launch | A query ran before migrations finished |
| Live query never updates | `enableChangeListener` missing, or the write used another connection without it |
| `database is locked` | Several connections writing at once; share one client |
