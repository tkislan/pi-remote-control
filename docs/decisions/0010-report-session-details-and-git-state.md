---
status: accepted
date: 2026-12-13
---

# Report session details and git state

## Context and Problem Statement

The web UI lists sessions from several machines and projects, and should show what each one is working on.
Session entries hold neither the machine nor the state of the git repository. Where does that come from, and
when is it sent?

## Considered Options

For the git state:

- Run `git status` after tool calls and on a timer, and send the result when it changed
- Watch the files in `.git`, as Pi's footer does for the branch

## Decision Outcome

Chosen option: run `git status`. One command gives the branch, the commit, the distance to the upstream
branch, and the changed files. Watching `.git` shows a new branch, but not an edited file.

- On every connect, the extension sends the session's ID and name, the folder, the machine name, the model,
  and the Pi version.
- The git state is a separate notification. It is sent on every connect, and again whenever it changed. File
  contents and diffs are not part of it.
- The extension checks the git state after every tool call and every 10 seconds.

### Consequences

- The timer is needed because Pi reports nothing when the user changes the branch or a file outside the
  session.
- The command needs `--no-optional-locks`. Without it, `git status` can hold the index lock at the moment when
  the agent runs a git command of its own, and that command then fails.
- Only one check runs at a time, because `git status` can take longer than the interval in a large repository.
- Outside a git repository there is no git state, which the protocol has to allow.
