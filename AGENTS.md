# pi-remote-control

An extension for the [Pi coding agent](https://pi.dev) that lets a control center follow and steer a
running Pi session: session activity goes out, prompts and commands come in.

The control center is a separate repository,
[pi-mission-control](https://github.com/tkislan/pi-mission-control), written by the owner of this
one: a relay with persistence, in Rust
([0002](docs/decisions/0002-write-the-control-center-in-rust.md)). It has no code yet.

How the two work together is decided. Read these before writing connection code, together with
[Pi behavior](docs/pi-behavior.md):

- [0003](docs/decisions/0003-speak-json-rpc-with-vscode-jsonrpc.md): JSON-RPC 2.0, through
  `vscode-jsonrpc`
- [0004](docs/decisions/0004-connect-with-a-websocket-the-extension-opens.md): over a WebSocket that the
  extension opens to the relay
- [0005](docs/decisions/0005-authenticate-the-extension-with-an-api-key.md): authenticated with an API key
- [0006](docs/decisions/0006-connect-automatically-from-environment-variables.md): configured with
  environment variables; main sessions connect automatically, subagents do not
- [0007](docs/decisions/0007-limit-remote-control-to-prompts-stop-clear-and-dialogs.md): the control center
  can send prompts, stop the agent, run `/clear`, and answer dialogs
- [0012](docs/decisions/0012-catch-up-by-last-entry-and-entry-count.md): after every connect, the extension
  sends what the relay is missing
- [0013](docs/decisions/0013-upload-subagent-sessions-from-their-files.md): it also uploads the session files
  of its subagents
- [0010](docs/decisions/0010-report-session-details-and-git-state.md): it also reports session details and
  the git state

The methods and their parameters are **not defined yet**. They will come from the OpenAPI schema that
pi-mission-control publishes
([0009](docs/decisions/0009-take-the-protocol-from-an-openapi-schema.md)). Do not invent
them while writing code: ask.

## Knowledge base

`docs/` is the project's memory. The next agent knows only what is in this repository, so keeping
`docs/` current is part of every task, in the same change as the code.

**Before you start**, read [`docs/README.md`](docs/README.md), the index, and open every entry that
touches your task.

**Before you finish**, write down what you decided or learned:

| What | Where |
| --- | --- |
| A choice between real alternatives that later work builds on | `docs/decisions/NNNN-short-title.md` |
| How something works that the code does not show: architecture, the protocol, Pi behavior found by testing, approaches that failed and why | `docs/<topic>.md` |
| A rule that every task has to follow | this file |

- Add each new file to the index with a one-line summary.
- A decision takes the next free number and the headings of
  [`0001`](docs/decisions/0001-run-typescript-source-without-a-build.md), which follow
  [MADR](https://adr.github.io/madr/). Never rewrite an accepted decision: add a new one and set the
  old one's status to `superseded by NNNN`.
- A topic page describes the present. Edit it in place and delete what is no longer true.
- Record what was verified or what the owner decided. Label anything else as an open question.
- Leave out what the code or `git log` already shows.
- When `docs/` and the code disagree, find out which one is right and fix the other.
- Do not keep project knowledge only in your tool's private memory.
- This repository is public: no credentials, internal hostnames, or personal data.

## Commands

```
npm ci
npm run typecheck
npm run lint
npm run format     # writes; npm run format:check only checks
npm run dev        # the pinned Pi version, with this extension loaded from source
```

There is no build step. CI runs the typecheck, the linter, and the format check, so run them before you
finish. After changing a `uses:` line in `.github/workflows/`, run
[`gh actions-lock`](https://github.com/github/gh-actions-lock), or CI fails.

There is no test script yet: the first test adds `"test": "node --test \"test/*.test.ts\""`, which needs no
test framework, and a CI step for it. Tests that need a relay use `ws` as a development dependency, because
Node has no WebSocket server. Ask before adding any other dependency.

## Writing the extension

The entry point is `src/index.ts`, named in `package.json` under `pi.extensions`.

Read the API in `node_modules/@earendil-works/pi-coding-agent/docs/extensions.md`, with working
examples in `examples/extensions/` of the same package. They match the installed version;
<https://docs.pi.dev/latest/extensions> may be ahead of it.

- Never open a socket, timer, or watcher in the factory function: Pi also runs it when no session
  starts. Open them in `session_start` and close them in a `session_shutdown` handler that is safe to
  run twice.
- `/new`, `/resume`, `/fork`, `/clone`, and `/reload` replace the extension instance:
  `session_shutdown` on the old one, then a new factory call and `session_start`. Keep session state
  inside the factory function: except on `/reload`, Pi reuses the loaded module, so module-level
  variables keep the old session's values. Pi does not close your connections, and a `pi` or `ctx`
  kept from the old instance throws when used.
- Add WebSocket handlers with `addEventListener`, not `ws.onmessage =`: the linter finds an unhandled promise
  only in the first form.
- Handle every socket `error` event and every promise rejection. Pi catches what an event handler
  throws, but an error from a later callback ends the Pi process and the user's session with it.
- `pi.sendUserMessage()` needs `deliverAs: "steer"` or `"followUp"` while the agent is running.
  Without it, Pi rejects the message.
- Check `ctx.hasUI` before dialogs and notifications, and `ctx.mode === "tui"` before anything that
  draws in the terminal. Pi also runs in RPC, JSON, and print modes.
- Packages that Pi supplies at runtime (`@earendil-works/pi-coding-agent`, `pi-agent-core`, `pi-ai`,
  and `pi-tui` in the same scope, and `typebox`) go in `peerDependencies` as `"*"` and in
  `devDependencies` with an exact version, never in `dependencies`.

## Security

Pi runs commands with the permissions of the user who started it and does not ask before every tool
call. Anyone who can send a prompt through this extension therefore has a shell on that machine.

- Connect over `wss://` and never turn off certificate checks: the certificate is the only proof that
  the other side is the real relay. Plain `ws://` is for a relay on the same machine.
- Never take the relay URL or the API key from the project folder. A cloned repository could otherwise
  send the session to someone else's relay.
- Validate every inbound message before using it.
- Keep credentials out of logs, error messages, and the session.
- Outbound session data holds prompts, file contents, and command output. Treat all of it as
  sensitive.
