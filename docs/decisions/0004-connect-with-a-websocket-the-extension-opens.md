---
status: accepted
date: 2026-12-13
---

# Connect with a WebSocket that the extension opens

## Context and Problem Statement

Pi runs on the user's machine, often behind a router or firewall. The relay has to be public in any
case, because the web UI needs to reach it. Both sides send JSON-RPC requests
([0003](0003-speak-json-rpc-with-vscode-jsonrpc.md)). Who connects to whom, and over what?

## Considered Options

- The extension opens a WebSocket to the relay
- The relay connects to the extension

## Decision Outcome

Chosen option: the extension opens a WebSocket to the relay. Only the relay has to be reachable, so the
user's machine needs no open port.

The extension uses the global `WebSocket`, which needs no dependency. On Node, Pi replaces Node's own client
with the one from its undici package. The `ws` package would add nothing the extension needs so far.

- After a lost connection, the extension tries again for as long as the session runs. It waits 1 second at
  first, then longer each time, up to 30 seconds.
- A session has one connection. When a second one opens for the same session, the relay keeps the new one and
  closes the old one with code 4409.
- The extension does not try again after 4409, or after 4401
  ([0005](0005-authenticate-the-extension-with-an-api-key.md)).

### Consequences

- Each WebSocket text message holds one JSON-RPC message, without the `Content-Length` header that
  vscode-jsonrpc writes to streams. `vscode-jsonrpc/node` has no WebSocket transport, so the extension
  needs a small reader and writer of its own.
- While the extension is disconnected, the control center cannot reach the session.
- Keeping the new connection also covers a dropped one that the relay has not noticed yet. Two Pi processes
  with the same session open would otherwise push each other out forever, so 4409 has to end the retries.
- The client is slow to give up on a relay that never answers: it was still connecting after 15 seconds
  on Node 22.19, Node 26, and Bun, tested outside Pi. The extension needs its own timeout.
- Pi's client on Node follows `HTTP_PROXY` and `HTTPS_PROXY`, which Node's own client does not. With a proxy
  set, even a `ws://` relay on the same machine is reached through it, and the proxy sees the API key.
  `NO_PROXY=localhost` prevents that.
- Node's client answers WebSocket pings without telling the extension. The relay can use pings to find
  dead connections, but the extension cannot: it needs a JSON-RPC request for that.
