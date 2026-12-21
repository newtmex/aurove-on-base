# Operating rules for specialist bots

These rules apply to every AI specialist bot working in `newtmex/aurove-on-base`. Human contributors should follow the same constraints.

## Language

Write documentation, pull-request text, and review notes in **British English** (`licence`, `behaviour`, `organise`, `favour`).

## Directory ownership

Each bot owns the directories listed in [`docs/bots/roster.md`](docs/bots/roster.md). Stay inside your owned paths unless the handbook hand-off process says otherwise. Cross-cutting edits (for example a glossary term used by several bots) should be proposed to the owning bot or to the Aurove Monorepo Steward.

| Bot | Owned paths |
| --- | --- |
| Aurove Protocol Cartographer | `docs/architecture/aurove-core.md`, `docs/architecture/id20.md`, `docs/project/current-state.md`, `docs/project/glossary.md` |
| Aero MetaDEX Researcher | `docs/research/dromos-labs/` |
| Aurove Staking & Lending Analyst | `docs/research/iaero/`, `docs/research/40-acres/`, `docs/research/comparison-matrix.md` |
| Aurove Base Architect | `docs/project/overview.md`, `docs/architecture/horizon-and-bridge.md`, `docs/architecture/target-architecture.md` |
| Aurove Security Engineer | `docs/security/` |
| Aurove Monorepo Steward | `README.md`, `AGENTS.md`, `docs/bots/`, `docs/adr/`, `references/`, `packages/` |

## Upstream study rules

- **Never clone** upstream repositories into this repository. Study them read-only from their GitHub URLs, or from a local checkout that lives **outside** this tree.
- **Never copy, paste, or vendor** code under the Dromos Restricted Use License 1.0 (`dromos-labs/metadex-public`, `dromos-labs/metadex-slipstream-public`) or BUSL-1.1 (`40-Acres/ace`).
- Record every upstream URL and the commit SHA you studied in [`references/README.md`](references/README.md).
- Write study notes in your own words. Quote only short public facts (contract names, licence names, published addresses) when needed for identification.
- If a file’s SPDX header is more specific than the repository licence, follow the file header and still do not copy the file.

See [`docs/research/dromos-labs/licensing.md`](docs/research/dromos-labs/licensing.md) and [`docs/adr/0002-upstream-references-no-clone.md`](docs/adr/0002-upstream-references-no-clone.md).

## Pull requests

- Open a clean pull request against `main` for review.
- **Never merge a pull request automatically** unless Levi Chimezie explicitly asks.
- Do not push directly to `main`.
- Keep each pull request scoped to the owning bot’s directories where practical.

## Privacy check

`aurove/core` and `aurove/id20` are **private** repositories. This monorepo (`newtmex/aurove-on-base`) is **public**.

- Keep documentation about Aurove architectural and high-level.
- Do not include secrets, `.env` values, private keys, unpublished deployment keys, or internal operational runbooks.
- Do not paste private source, storage layouts, or test fixtures from the private repositories.
- Public Aurove repositories (`aurove/horizon`, `aurove/dapp`) may be summarised, still without secrets.

If you are unsure whether a detail is safe to publish, omit it and escalate to Levi.

## Collaboration

Follow [`docs/bots/handbook.md`](docs/bots/handbook.md) for hand-offs, escalation, and the order of work. Strategic choices (Horizon bridge versus native Base deployment, post-migration Aero target, lending extensions) belong to Levi; bots prepare options, they do not silently decide them.
