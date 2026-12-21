# Aurove on Base — Monorepo

This repository is the docs-first home for extending **Aurove** from Mezo to **Aero on Base and beyond**.

Aurove currently makes Mezo voting-escrow (veNFT) positions liquid through ERC-1155 tranches, ERC-20 ID20 wrappers, and a Horizon bridge into Base liquidity. The work in this monorepo studies Aero / MetaDEX, liquid-staking designs, and self-repaying loan systems so that Aurove can operate natively or hybrid-natively on Base after the 22 October 2026 Aerodrome → Aero transition.

Until architecture ADRs are approved, this tree holds research, architecture notes, security templates, and operating rules. `packages/sdk` and `packages/app` remain placeholders; `packages/contracts` is a Foundry submodule scaffold (`newtmex/aurove-on-base-contracts`) ready for Base implementation after ADRs land.

## Mission

Extend Aurove from Mezo to Aero on Base and beyond, without copying restricted-licence upstream code and without leaking private Aurove internals into a public repository.

## Quick navigation

| Area | Path | Purpose |
| --- | --- | --- |
| Operating rules | [`AGENTS.md`](AGENTS.md) | Rules for every specialist bot working in this repository |
| Project | [`docs/project/`](docs/project/overview.md) | Goal, current Aurove inventory, glossary |
| Architecture | [`docs/architecture/`](docs/architecture/aurove-core.md) | High-level Aurove maps and the Base target-design template |
| Dromos-Labs research | [`docs/research/dromos-labs/`](docs/research/dromos-labs/README.md) | Clean-room study guides for Aero / MetaDEX |
| iaeroProtocol research | [`docs/research/iaero/`](docs/research/iaero/README.md) | Permanent-stake vault, keeper voting, weekly harvest |
| 40-Acres research | [`docs/research/40-acres/`](docs/research/40-acres/README.md) | Self-repaying loans, Portfolio Accounts, Relayer, ACE |
| Comparison | [`docs/research/comparison-matrix.md`](docs/research/comparison-matrix.md) | Side-by-side primitives, voting, rewards, lending, licences |
| Security | [`docs/security/`](docs/security/invariants.md) | Invariants, threat model, audit index |
| Decisions | [`docs/adr/`](docs/adr/0000-template.md) | Architecture decision records |
| Bots | [`docs/bots/`](docs/bots/handbook.md) | Handbook and roster for the six specialist bots |
| Upstream pins | [`references/README.md`](references/README.md) | Upstream URLs and commit SHAs (no clones) |
| Packages | [`packages/`](packages/contracts/README.md) | Contracts Foundry submodule; SDK and app placeholders |

## Specialist bots

Six commissioned bots share this repository. Full ownership is in [`docs/bots/roster.md`](docs/bots/roster.md).

| Bot | Specialty |
| --- | --- |
| **Aurove Protocol Cartographer** | Maps `aurove/core` and `aurove/id20` at a high level |
| **Aero MetaDEX Researcher** | Studies Dromos-Labs Aero / MetaDEX and Slipstream |
| **Aurove Staking & Lending Analyst** | Studies iaeroProtocol and 40-Acres |
| **Aurove Base Architect** | Designs the Base extension options |
| **Aurove Security Engineer** | Invariants, threat model, audit trail |
| **Aurove Monorepo Steward** | Layout, ADRs, references, and pull-request hygiene |

## Key repository rules

1. **Docs first.** Architecture, research, and ADRs land before product implementation. `packages/contracts` is a Foundry submodule (Counter scaffold only); `packages/sdk` and `packages/app` stay placeholders until ADRs are approved.
2. **No vendored Dromos or BUSL code.** `dromos-labs/metadex-public` and `dromos-labs/metadex-slipstream-public` use the Dromos Restricted Use License 1.0, which forbids production use. `40-Acres/ace` uses BUSL-1.1. Never copy, paste, clone into this tree, or vendor code from those repositories. All guides here are clean-room documentation and study notes.
3. **Pull-request workflow.** Changes go through a pull request against `main`. Do not merge automatically unless Levi Chimezie explicitly asks.
4. **British English** in documentation and bot output.
5. **Privacy.** `aurove/core` and `aurove/id20` are private. This repository is public. Keep Aurove notes architectural and high-level. Never commit secrets, `.env` values, or private keys.
6. **Read-only upstream study.** Never clone upstream repositories into this tree. Record URLs and commit SHAs in [`references/README.md`](references/README.md).

## Status

Bootstrap documentation only. No Base contracts, SDK, or application code has been added. Horizon remains a Mezo → Base Sepolia testnet path; mainnet is not deployed.
