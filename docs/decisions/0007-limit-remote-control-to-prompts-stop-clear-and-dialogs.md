---
status: accepted
date: 2026-12-13
---

# Limit remote control to prompts, stop, /clear, and dialogs

## Context and Problem Statement

Pi lets an extension do some things directly, some only through a workaround, and some not at all. What
does the control center need to do in a running session?

## Considered Options

- Prompts, stop, `/clear`, and answering dialogs
- The same without dialogs, showing only that Pi waits for an answer
- More: fork, resume, change the model, compact, start Pi

## Decision Outcome

Chosen option: prompts, stop, `/clear`, and dialogs. Dialogs are a requirement, because a session that
waits for an answer in the terminal cannot be steered from anywhere else. The owner accepts a best-effort
solution there.

- A prompt behaves as if it was typed into Pi: commands from extensions, skills, and prompt templates
  work in it. It holds only text for now, no images.
- The extension queues prompts that arrive while the agent works, and tells the control center that they are
  waiting. It hands them to Pi one at a time, each after the current response and its tool calls. A command
  from an extension does not wait: it runs at once, as it does when typed.
- Stop stops everything: the running agent, the waiting prompts, which are reported back as not sent, and an
  open dialog, which closes without an answer.
- Pi has no `/clear`, so the extension registers one. It does what Stop does, then starts a new session, as
  `/new` does.
- Dialogs from other extensions are shown in the terminal and in the control center at the same time. The
  first answer wins.

### Consequences

- Pi has a queue of its own, but an extension cannot take a prompt back out of it. The extension therefore
  never gives Pi more than the next prompt.
- Pi's own stop leaves a dialog open, so the extension has to close it, after it has stopped the agent.
  Starting a new session waits for that too: `/clear` would hang until somebody answers the dialog.
- An `editor` dialog cannot be closed from code. Its caller gets the answer, or none after a stop, but it stays
  in the terminal until the user closes it.
- Dialogs work by replacing methods on Pi's shared `ctx.ui` object, which Pi does not document. They need a
  test that runs against the pinned Pi version, so that an update that breaks them is noticed.
- `select`, `confirm`, `input`, and `editor` can be sent as data. A custom dialog can only be sent as the
  text it draws, and answered with key presses, so the web UI has to show terminal text and send keys.
- `/clear` ends one session and starts another with a new ID, over a new connection. The control center has
  to follow from the old one to the new one.

How Pi behaves here is described in [Pi behavior](../pi-behavior.md#dialogs).
