---
status: accepted
date: 2026-12-15
---

# Catch up by the last entry and the entry count

## Context and Problem Statement

[0008](0008-catch-up-by-session-entry-id.md) had the relay name the last entry it has, and the extension send
what follows it. Two Pi processes can have the same session open, and each writes entries that the other does
not see until it reopens the session. When only one of them is connected, the other one's entries can end up
before the relay's last entry in the session file, and are never sent. A session ID can also repeat: Pi uses
the one given with `--session-id`, in any folder and after the session was deleted.

## Considered Options

- The relay names the last entry it has, as in 0008
- The relay names the last entry it has and how many entries it has
- The relay sends the IDs of all entries it has
- The extension keeps a buffer of what it could not send

## Decision Outcome

Chosen option: the last entry and the count. One number and one comparison find the entries that the last ID
alone misses. pi-mission-control decided the same in its
[0027](https://github.com/tkislan/pi-mission-control/blob/main/docs/adr/0027-sync-sessions-by-last-entry-and-count.md).

- A session is identified by its session ID together with the `timestamp` of its session header, which stays
  the same when the session is continued. The extension sends the header when it announces the session.
- On every connect, the relay names the last entry it has for the session and how many entries it has. If the
  session's entry at that position has that ID, the extension sends the entries after it. Otherwise it sends all
  entries, and the relay skips those it already has.
- The model's text and thinking, and the output of running tools, are also streamed while they are written,
  and are not stored. The extension gives each answer a random live ID, sends it with every piece, and sends it
  again with the answer's entry, so the relay knows which streamed answer the entry replaces. Tool output is
  identified by its tool call ID. After a reconnect, only new pieces are sent. pi-mission-control's
  [0030](https://github.com/tkislan/pi-mission-control/blob/main/docs/adr/0030-continue-streamed-answers-after-a-reconnect.md)
  has the reasons.
- Notifications that extensions show with `ctx.ui.notify` are sent too, because many commands report their
  result only there. Footers and widgets are not.
- Nothing is left out or masked. The owner accepts that the relay sees file contents and command output.
- The relay rejects a prompt for a session that is not connected instead of keeping it for later, so a
  forgotten prompt cannot run hours afterwards.
- Every prompt has an ID, and the extension ignores an ID it has already handled. A prompt that is sent
  again because the reply got lost runs only once.

### Consequences

- An entry does not exist yet when Pi reports the finished message. See
  [Pi behavior](../pi-behavior.md#messages-and-entries).
- A streamed answer's entry is the first assistant entry added after `message_end`. A test compares it with
  `messageEntryId` in `turn_end`, which names it too but arrives only after the answer's tools have finished.
- Entries form a tree, because the user can go back to an earlier point in a session. The relay has to keep
  each entry's `parentId`, and the extension has to report the current position, which is not an entry.
- While two Pi processes have a session open, each one's entry count differs from the relay's, so each sends the
  whole session again after every reconnect.
