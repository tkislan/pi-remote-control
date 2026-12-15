---
status: superseded by 0012
date: 2026-12-13
---

# Catch up by session entry ID

## Context and Problem Statement

The control center shows whole sessions, including what happened before it connected. Connections drop, and
the relay has to end up with everything exactly once after every reconnect. Who remembers what is missing?

## Considered Options

- The relay names the last session entry it has, and the extension sends the ones after it
- The extension keeps a buffer of what it could not send

## Decision Outcome

Chosen option: the last entry ID. Pi already stores every session as a list of entries with fixed IDs, so
the extension needs no buffer, and catching up works after a restart of Pi or of the relay too.

- On every connect, the relay names the last entry it has for the session. The extension sends all later
  entries, or all entries if the relay has none or names one that the session does not contain.
- The model's text and thinking, and the output of running tools, are also streamed while they are written.
  Streamed output is neither stored nor repeated after a reconnect: the finished message arrives as an entry.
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
- Pi's message events carry no entry ID. `turn_end` is the first event that links streamed text and tool output
  to their entries.
- Entries form a tree, because the user can go back to an earlier point in a session. The relay has to keep
  each entry's `parentId`, and the extension has to report the current position, which is not an entry.
- The relay can receive an entry that it already has, for example when two Pi processes took turns in the same
  session. It has to store each entry once, by session ID and entry ID: an entry ID alone is not unique.
