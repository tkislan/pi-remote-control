---
status: accepted
date: 2026-12-15
---

# Upload subagent sessions from their files

## Context and Problem Statement

The control center should show the subagents of a session, including the ones still running and what they are
doing. [0006](0006-connect-automatically-from-environment-variables.md) keeps subagents from connecting: the API
key is removed from the environment, and only `tui` and `rpc` sessions connect. The two most used subagent
extensions save each subagent as a Pi session file whose header names the parent's file in `parentSession`
([Pi behavior](../pi-behavior.md#subagents)). How does a subagent's session reach the relay?

## Considered Options

- The parent's extension reads its subagents' session files and uploads them
- Each subagent connects through the copy of this extension that runs in it
- Read each subagent extension's own records and events

## Decision Outcome

Chosen option: the parent's extension uploads the files. It works the same whether a subagent runs in the
parent's process or in another one, and subagents still never get the API key. pi-mission-control decided the
same in its
[0031](https://github.com/tkislan/pi-mission-control/blob/main/docs/adr/0031-sync-subagent-sessions-from-their-files.md).

- A subagent's session is a file anywhere in the folder beside the parent's file that is named after that file or
  after the parent's session ID, whose header names the parent's file, or the file of one of its subagents, in
  `parentSession`.
- The extension looks for them when the parent session starts, and watches for new files and new entries while it
  is open. It sends them over the parent's connection, naming the parent, and catches up the same way as for the
  parent ([0012](0012-catch-up-by-last-entry-and-entry-count.md)).
- Subagents still don't connect, and the relay doesn't send prompts to them.

### Consequences

- A subagent's text arrives when a message is finished, not while it is written.
- Forks and clones also name a parent in `parentSession`, but sit beside it rather than in its folder.
- A subagent that outlives the parent's Pi process catches up the next time the parent session is opened.
- Subagents kept only in memory, and files moved elsewhere through an extension's settings, aren't found.
- How both extensions store subagents was read in their source, not run. Tests should run them.
