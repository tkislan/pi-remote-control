---
status: accepted
date: 2026-12-13
---

# Run the TypeScript source without a build

## Context and Problem Statement

Pi loads extensions through [jiti](https://github.com/unjs/jiti), which runs TypeScript without
compiling it first. What is the least tooling this repository needs to write a typed extension?

## Considered Options

- Type-check only: Pi loads `src/`, and `tsc` runs with `noEmit`
- Compile to `dist/` and point Pi at the output

## Decision Outcome

Chosen option: type-check only. The code that is checked is the code that runs, and Pi can load a
plain checkout.

- npm with exact versions, as in [ha-screenshot](https://github.com/tkislan/ha-screenshot).
- `@types/node` stays on major 22 while `.nvmrc` pins a newer Node for development. The extension
  runs on the user's Node, and Pi supports 22.19 and later, so newer types would let through APIs that
  some users do not have. Pi's standalone binaries run extensions on Bun instead, which the types do
  not cover: try a runtime API there before relying on it.
- `@earendil-works/pi-coding-agent` is a peer dependency with the range `*`, because Pi supplies its
  own copy at runtime and a second one would duplicate its classes and registries. The exact version in
  `devDependencies` provides the types and the `pi` command for `npm run dev`.
- `skipLibCheck` is on because declarations among Pi's dependencies do not pass on their own: some
  import JSON without the attribute that `nodenext` requires, others use browser types.
- The package is `private`. The npm name `pi-remote-control` belongs to
  [another project](https://www.npmjs.com/package/pi-remote-control), so publishing to npm needs a new
  name. Installing from git or a local path does not.

### Consequences

- `@types/node` moves to a new major only when Pi raises its minimum Node version.
- No linter, formatter, or test framework is installed. Adding one is a new decision.
