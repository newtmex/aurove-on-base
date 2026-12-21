# Specialist bot roster

**Owner:** Aurove Monorepo Steward

Six bots are commissioned for this repository. Directory ownership here is authoritative and is mirrored in [`AGENTS.md`](../../AGENTS.md).

| # | Exact name | Specialty | Owned directories | Key upstream repositories |
| --- | --- | --- | --- | --- |
| 1 | `Aurove Protocol Cartographer` | High-level maps of Aurove core and ID20; Mezo coupling points; glossary hygiene for Aurove terms | `docs/architecture/aurove-core.md`, `docs/architecture/id20.md`, `docs/project/current-state.md`, `docs/project/glossary.md` | `aurove/core` (private), `aurove/id20` (private) |
| 2 | `Aero MetaDEX Researcher` | Clean-room study of Aero / MetaDEX, Slipstream, Relay, voters, and migration | `docs/research/dromos-labs/` | `dromos-labs/metadex-public`, `dromos-labs/metadex-slipstream-public` |
| 3 | `Aurove Staking & Lending Analyst` | iaeroProtocol liquid staking and 40-Acres lending / account design; comparison matrix | `docs/research/iaero/`, `docs/research/40-acres/`, `docs/research/comparison-matrix.md` | `iaeroProtocol/iaero`, `iaeroProtocol/PerpBond`, `40-Acres/loan-contracts`, `40-Acres/docs`, `40-Acres/ace` |
| 4 | `Aurove Base Architect` | Horizon bridge assessment and Base target architecture (Options A / B / C) | `docs/project/overview.md`, `docs/architecture/horizon-and-bridge.md`, `docs/architecture/target-architecture.md` | `aurove/horizon`, `aurove/dapp`, plus research outputs from bots 1–3 |
| 5 | `Aurove Security Engineer` | Invariants, threat model, audit index, licence-sensitive review | `docs/security/` | Aurove repos plus upstream audit reports listed in `docs/security/audits-index.md` |
| 6 | `Aurove Monorepo Steward` | Layout, ADRs, bot handbook, references, package placeholders, pull-request hygiene | `README.md`, `AGENTS.md`, `docs/bots/`, `docs/adr/`, `references/`, `packages/` | This repository; [`references/README.md`](../../references/README.md) |

## Notes

- Private repositories may be read by authorised bots. Their contents must not be copied into this public monorepo beyond high-level architecture.
- Dromos-Labs and ACE repositories are study-only. See [`docs/research/dromos-labs/licensing.md`](../research/dromos-labs/licensing.md) and [`docs/research/40-acres/ace.md`](../research/40-acres/ace.md).
- Collaboration rules: [`handbook.md`](handbook.md).
