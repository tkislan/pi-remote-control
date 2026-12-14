---
status: accepted
date: 2026-12-13
---

# Authenticate the extension with an API key

## Context and Problem Statement

The relay is public ([0004](0004-connect-with-a-websocket-the-extension-opens.md)), so it has to know
which connections come from the owner's machines. How does the extension prove that?

## Considered Options

- An API key in the `Authorization` header
- Pairing with a short-lived code, as zerray/pi-remote-control does

## Decision Outcome

Chosen option: an API key, sent as `Authorization: Bearer <key>` with the request that opens the
WebSocket. The relay can check it before it accepts any message, and the key stays out of the URL,
which servers and proxies often log.

The key has no permissions of its own to configure: it allows whatever the extension needs. The owner is
the only user for now.

If the key is wrong, the relay accepts the connection and closes it at once with code 4401.

### Consequences

- `new WebSocket(url, { headers })` sends the header in Pi 1.10.0, both from npm and as the standalone
  Bun binary. The `headers` option is not part of the WebSocket standard, and browsers do not have it, so
  the web UI needs another way to log in.
- The key authenticates the extension, not the relay. Only the relay's TLS certificate does that, so the
  extension connects over `wss://`. Plain `ws://` is for a relay on the same machine during development.
- The relay must not refuse a wrong key with a 401. When Pi runs on Node, the extension cannot tell that
  from an unreachable relay: both are an empty error and close code 1006.
