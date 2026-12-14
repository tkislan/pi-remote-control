---
status: accepted
date: 2026-12-13
---

# Connect automatically from environment variables

## Context and Problem Statement

The extension needs the relay's URL and the API key, and it has to know which sessions to connect.
Subagents make the second part harder: many of them are Pi sessions of their own that load the same
extensions, and they would fill the control center with sessions nobody started by hand.

## Considered Options

- Connect every main session when the environment variables are set
- Connect a session only after the user runs a command in it, as zerray/pi-remote-control does

## Decision Outcome

Chosen option: connect automatically when both `PI_MISSION_CONTROL_URL` and `PI_MISSION_CONTROL_API_KEY`
are set. Without them the extension does nothing. There is no configuration file for now.

Pi does not say whether a session is a subagent, so the extension keeps them out in three ways:

- It removes the API key from `process.env` as soon as it has read it, so a Pi process started by this one
  does not get the key.
- It connects only in the `tui` and `rpc` modes, not in `print` or `json`.
- It holds one connection per process, which belongs to the session that started first.

Pi's footer shows whether the session is connected. If the relay rejects the key, the extension also shows one
message in the terminal.

### Consequences

- Removing the key also hides it from the commands the agent runs, which otherwise get Pi's whole
  environment. This prevents accidents, not a deliberate search: the agent can still read whatever file
  sets the variable.
- After `/reload` the module runs again and the variable is gone, so the key has to be kept on
  `globalThis`.
- A subagent that opens its own terminal window or multiplexer pane gets the environment of that window.
  If the variables are set there, it connects like any other session (not tested).

How Pi behaves here is described in [Pi behavior](../pi-behavior.md#subagents).
