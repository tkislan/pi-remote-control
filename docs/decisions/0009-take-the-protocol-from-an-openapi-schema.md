---
status: accepted
date: 2026-12-13
---

# Take the protocol from mission control's OpenAPI schema

## Context and Problem Statement

The extension is TypeScript and the relay is Rust, so they cannot share types
([0002](0002-write-the-control-center-in-rust.md)). Where is the protocol defined, and in what form?

## Considered Options

- The OpenAPI schema that pi-mission-control builds and publishes
- A protocol document in this repository

## Decision Outcome

Chosen option: the OpenAPI schema from pi-mission-control. The web UI needs that schema anyway, and one
definition generated from the Rust code cannot drift away from it.

### Consequences

- OpenAPI describes HTTP endpoints and has no place for messages on a WebSocket. The JSON-RPC messages have
  to go into the schema's `components.schemas`, each with its method name as a constant.
- A small OpenAPI 3.1 file written that way worked here: openapi-typescript 7.13 turned it into a
  TypeScript union, and `typebox/compile`, which Pi supplies, checked messages against the same file.
  Generating such a file from Rust is not tested.
- Of TypeBox, Pi supplies only `typebox`, `typebox/compile`, and `typebox/value`. Importing `typebox/schema`
  passes the typecheck, but Pi then fails to load the extension.
- openapi-typescript needs TypeScript 5, and this repository uses 7, so it cannot simply become a
  development dependency. Run through `npx` with its own TypeScript 5, it wrote types that TypeScript 7
  accepts.
- Until the schema is published, the methods and their parameters are not defined.
- The two sides do not exchange a protocol version. The owner left that for later, so for now a change that
  breaks the protocol needs both sides updated together.
