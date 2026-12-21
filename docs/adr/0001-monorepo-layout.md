# ADR 0001: Docs-first monorepo layout

## Status

Accepted

## Context

Aurove’s Base extension needs a single public home for research, architecture, security templates, and later implementation. Existing Aurove code lives in separate repositories: private `aurove/core` and `aurove/id20`, public `aurove/horizon` and `aurove/dapp`. Upstream Aero, iaero, and 40-Acres repositories must be studied without being vendored.

The project also needs a future code layout that matches Aurove’s existing conventions: pnpm workspaces, Foundry, and Hardhat.

## Decision

This repository is a **docs-first monorepo**.

Current layout:

```text
README.md
AGENTS.md
docs/
  project/
  architecture/
  research/
  security/
  adr/
  bots/
references/
packages/
  contracts/
  sdk/
  app/
```

Rules:

1. Documentation, study notes, and ADRs land before implementation.
2. `packages/sdk` and `packages/app` remain placeholders until architecture ADRs are approved. `packages/contracts` is a git submodule (`newtmex/aurove-on-base-contracts`) with Foundry pins matching grow/id20; `VeNftManager` + `Vault` are the first product contracts (see [`0003-saero-vote-vault.md`](0003-saero-vote-vault.md)).
3. Implementation packages follow Aurove’s pnpm + Foundry (+ Hardhat when needed) conventions rather than inventing a new toolchain.
4. Upstream repositories are referenced, never cloned into this tree.
5. Changes land through pull requests against `main`. Automatic merges are forbidden unless Levi explicitly asks.

## Consequences

- Specialist bots have a stable directory map; see [`docs/bots/roster.md`](../bots/roster.md).
- Reviewers can assess research quality before any Base contract exists.
- Implementation cannot silently start inside `docs/`.
- The public repository must stay free of private-repo source and secrets.

## Licence / security impact

- The layout includes `references/README.md` so upstream SHAs can be pinned without vendoring code.
- Dromos Restricted Use and ACE BUSL-1.1 material stays outside this tree.
- Placeholder package READMEs prevent accidental “empty implementation” claims.

## References

- [`AGENTS.md`](../../AGENTS.md)
- [`0002-upstream-references-no-clone.md`](0002-upstream-references-no-clone.md)
- [`packages/contracts/README.md`](../../packages/contracts/README.md)
