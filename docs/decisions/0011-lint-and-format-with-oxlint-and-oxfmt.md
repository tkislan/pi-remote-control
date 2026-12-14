---
status: accepted
date: 2026-12-13
---

# Lint and format with oxlint and oxfmt

## Context and Problem Statement

An unhandled promise rejection in an extension ends the user's Pi session, and the typecheck does not find a
promise that nobody handles. [0001](0001-run-typescript-source-without-a-build.md) left out a linter and a
formatter. Which ones should the repository use?

## Considered Options

- oxlint with its type-aware rules, and oxfmt
- oxlint and Biome's formatter
- Biome for both

## Decision Outcome

Chosen option: oxlint and oxfmt. They come from the same project, and oxlint's type-aware rules work with
TypeScript 7. Biome's formatter would be a second tool family for the same job.

- oxlint runs its `correctness` rules, plus `no-misused-promises`. `no-floating-promises` also rejects `void`,
  which hides a promise without handling its rejection.
- oxfmt uses its defaults and skips Markdown, where it would pad the tables to very long lines.
- CI runs the typecheck, the linter, and the format check on every push to `main` and every pull request. Its
  actions are locked with `gh actions-lock`, as in ha-screenshot.

### Consequences

- oxfmt is still at version 0.x, so an update can change the format. The exact version in `package.json`
  keeps that from happening by itself.
- The linter does not see an `async` function assigned to `ws.onmessage` and similar properties, because their
  type allows any return value. It does see one passed to `addEventListener`.
- `oxlint-tsgolint` has to fit both the oxlint and the TypeScript version, so update the three together.
