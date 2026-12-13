---
status: accepted
date: 2026-12-13
---

# Speak JSON-RPC, with vscode-jsonrpc in the extension

## Context and Problem Statement

The extension is TypeScript and the control center is Rust ([0002](0002-write-the-control-center-in-rust.md)),
so they need a message format that both languages handle well. The owner chose JSON-RPC 2.0. Both sides
start requests: the control center sends prompts, and the extension reports session activity. Which
library should the extension use?

## Considered Options

- [vscode-jsonrpc](https://github.com/microsoft/vscode-languageserver-node/tree/main/jsonrpc)
- [json-rpc-2.0](https://github.com/shogowada/json-rpc-2.0)
- rpc-websockets, jayson, or @metamask/json-rpc-engine

## Decision Outcome

Chosen option: vscode-jsonrpc. Either side can call the other, requests can be cancelled, and it has no
dependencies. It is also the most used of these packages and is maintained by Microsoft.

json-rpc-2.0 is the fallback. It needs less code to connect and has request timeouts, but no
cancellation, and it depends on one maintainer. The others bring five or more dependencies each, and
rpc-websockets is under the LGPL.

### Consequences

Seen when testing version 10.0.2:

- Import from `vscode-jsonrpc/node`. With the bare package name, messages fail with "No runtime
  abstraction layer installed". The `/node` entry also works in Pi's standalone Bun binary.
- Requests still waiting when the connection closes never settle until `dispose()` is called.
- Requests have no timeout of their own.
- Parameters are not checked at runtime, whatever their TypeScript type says.
- The message of an error thrown in a request handler is sent to the other side.
- It drops batch requests without a reply, so the protocol cannot use them.
- Cancelling sends a `$/cancelRequest` notification with the request's `id`, as in the Language Server
  Protocol. JSON-RPC itself does not define this, so the control center has to implement it.

For the control center: the server in the Rust crate jsonrpsee 0.26 accepts only calls and
notifications, so it cannot call the extension and receive the reply.
