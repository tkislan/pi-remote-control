# Knowledge base

What this project knows that its code does not show. [`AGENTS.md`](../AGENTS.md#knowledge-base) says
what belongs here and how to keep it current.

## Decisions

- [0001](decisions/0001-run-typescript-source-without-a-build.md): run the TypeScript source without
  a build; npm, Node 22 types, Pi as a peer dependency
- [0002](decisions/0002-write-the-control-center-in-rust.md): write the control center, a relay with
  persistence, in Rust instead of using zerray/pi-remote-control
- [0003](decisions/0003-speak-json-rpc-with-vscode-jsonrpc.md): speak JSON-RPC 2.0, with
  vscode-jsonrpc in the extension; what to watch for when using it
- [0004](decisions/0004-connect-with-a-websocket-the-extension-opens.md): the extension opens a
  WebSocket to the relay, with the global `WebSocket` client
- [0005](decisions/0005-authenticate-the-extension-with-an-api-key.md): authenticate the extension with
  an API key in the `Authorization` header
- [0006](decisions/0006-connect-automatically-from-environment-variables.md): connect main sessions
  automatically when the environment variables are set; keep subagents out
- [0007](decisions/0007-limit-remote-control-to-prompts-stop-clear-and-dialogs.md): what the control center
  can do in a session
- [0008](decisions/0008-catch-up-by-session-entry-id.md): superseded by 0012
- [0009](decisions/0009-take-the-protocol-from-an-openapi-schema.md): take the protocol from
  the OpenAPI schema that pi-mission-control publishes
- [0010](decisions/0010-report-session-details-and-git-state.md): what the extension reports about the session
  and its git repository, and when
- [0011](decisions/0011-lint-and-format-with-oxlint-and-oxfmt.md): lint with oxlint, format with oxfmt, and
  check both in CI
- [0012](decisions/0012-catch-up-by-last-entry-and-entry-count.md): what is sent, and how the relay catches up
  after a reconnect, by the last entry and the entry count
- [0013](decisions/0013-upload-subagent-sessions-from-their-files.md): the parent's extension uploads its
  subagents' session files

## Topics

- [Pi behavior](pi-behavior.md): subagents, dialogs, commands, and message storage, as found by testing
