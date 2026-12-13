---
status: accepted
date: 2026-12-13
---

# Write the control center in Rust

## Context and Problem Statement

This extension needs a control center to connect to: a relay that also stores data.
[zerray/pi-remote-control](https://github.com/zerray/pi-remote-control) already does something very
similar for its own iOS app, with a TypeScript daemon and SQLite. Is there a reason to build another?

## Considered Options

- Use or fork zerray/pi-remote-control
- Build the relay and persistence in Rust

## Decision Outcome

Chosen option: build them in Rust, in
[pi-mission-control](https://github.com/tkislan/pi-mission-control), because the owner wants that part
in Rust. This repository holds only the Pi extension, which stays in TypeScript because Pi loads
extensions as TypeScript or JavaScript.

### Consequences

- The two sides cannot share TypeScript types, so the protocol needs a definition that both languages
  can follow. Its form and its home are still open.
- Persistence belongs to the control center, not to this extension.
- zerray's [decision records](https://github.com/zerray/pi-remote-control/tree/main/docs/adr) cover
  problems this project will meet too, such as pairing, session replacement, and transcript loading.
  Read them before deciding the same question here.
