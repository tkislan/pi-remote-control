# Pi behavior

What testing showed and Pi's documentation does not say. Tested with Pi 1.10.0 in a terminal, as the npm
package on Node 26 and as the standalone Bun binary, and in RPC mode with the npm package. Check it again
when the pinned Pi version changes.

## Subagents

- Nothing marks a session as a subagent. `PI_CODING_AGENT=true` does not help: Pi sets it in its own process
  too.
- Some subagents are separate processes. Pi's own example starts `pi --mode json -p --no-session`, which
  inherits the environment. A variable deleted from `process.env` while the extension loads is missing from
  the agent's bash commands and from child processes started with the default environment.
- Others run inside the same process, through the SDK. They share `process.env` and `globalThis` with the
  main session, and run in `print` mode with `ctx.hasUI` false unless their host sets something else.
- `/new` keeps the loaded module. `/reload` runs it again, but `globalThis` survives.
- The two most used subagent extensions, `pi-subagents` 0.90.0 and `@tintinweb/pi-subagents` 0.27.0, save each
  subagent as a session file whose header names the parent's file in `parentSession`, in a folder beside the
  parent's file named after it or after its session ID. Read in their source, not tested. pi-mission-control's
  [notes on subagents](https://github.com/tkislan/pi-mission-control/blob/main/docs/kb/pi-subagents.md) have more.

## Dialogs

Every extension in a session gets the same `ctx.ui` object, so an extension can replace its methods in
`session_start` and sees the dialogs that other extensions open. Wrap it again in every `session_start`.

| Dialog | Remote answer |
| --- | --- |
| `select`, `confirm`, `input` | Return the remote answer to the caller, and close the local dialog with the `signal` option |
| `editor` | Same, but it takes no `signal`: the editor stays open in the terminal until the user closes it |
| `custom` | Wrap the factory to get the component. `render(width)` returns the lines it draws, with terminal color codes, and `handleInput(data)` takes key presses. Pi's `question.ts` example could be answered this way. Terminal only |

Not covered: Pi's own screens, such as the `/resume` picker, which do not use `ctx.ui`, and dialogs opened
before the wrapper is in place.

## Commands

- Starting a new session is possible only from a command handler. Code outside one, such as a socket
  handler, can run a command that an extension registered with
  `pi.sendUserMessage("/name", { expandPromptTemplates: true })`. Pi's built-in commands cannot be run that
  way: `/compact` was sent to the model as text.
- A command runs at once, even while the agent works. Starting a new session there stops the busy one and ends
  the shell command it was running. If a dialog is open, the new session starts only after it is answered.

## Prompts and stop

- `pi.sendUserMessage()` returns nothing, and Pi reports a prompt that it cannot run only on the local
  screen. Without a model, the extension saw the `input` event and then nothing.
- `ctx.abort()` works from a socket handler. It ended the running shell command, and `agent_settled`
  followed with `aborted: true`.
- A prompt that was queued when `ctx.abort()` ran is not cancelled. In a terminal, Pi moves it into the local
  input field, unsent. In RPC mode, Pi runs it after the stop.
- `ctx.abort()` does not close an open dialog. The session stays busy until somebody answers it. Calling
  `ctx.abort()` and then closing the dialog without an answer ended the run, and the command that Pi's
  `permission-gate.ts` was asking about did not run.
- An extension can hold the queue itself. A prompt sent with `deliverAs: "steer"` from a `turn_end` handler
  reached the model together with the tool results of that turn, or continued the run when there were none.

## Messages and entries

- Pi emits `message_end` before it stores the message. The entry and its ID exist only after the handlers
  have returned; a `setTimeout` of 0 was enough. `turn_end` comes later and has the IDs: `messageEntryId` for
  the model's message, `toolResultEntryIds` for the tool results.
- `ctx.sessionManager.getEntries()` returns entries in the order they were added, so everything after a known
  ID is what came later.
- Extensions get no event for a new entry as such. Labels and entries from other extensions appear without
  one, so look for new entries whenever any event arrives.
- Going back in the session tree without a summary adds no entry. Only `session_tree` and
  `ctx.sessionManager.getLeafId()` show the new position.
- Two Pi processes can have the same session open. Both then report the same session ID, but each has entries
  that the other does not.
