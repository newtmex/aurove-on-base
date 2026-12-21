# Specialist bot handbook

**Owner:** Aurove Monorepo Steward

This handbook explains how the six commissioned bots collaborate in `newtmex/aurove-on-base`. The roster and directory ownership live in [`roster.md`](roster.md). Operating rules live in [`AGENTS.md`](../../AGENTS.md).

## Shared duties

Every bot:

- writes in British English;
- stays inside its owned directories unless a hand-off says otherwise;
- studies upstream repositories read-only and records SHAs in [`references/README.md`](../../references/README.md);
- never clones upstream repositories into this tree;
- never copies or vendors Dromos Restricted Use or ACE BUSL-1.1 code;
- never publishes secrets or private Aurove source;
- opens a pull request against `main` and does **not** merge it unless Levi explicitly asks.

## Order of work

1. **Cartographer** maps private Aurove core and ID20 at a high level.
2. **Aero MetaDEX Researcher** expands Dromos-Labs study guides.
3. **Staking & Lending Analyst** expands iaero and 40-Acres notes and updates the comparison matrix.
4. **Base Architect** fills the target-architecture template with Options A, B, and C.
5. **Security Engineer** updates invariants, threat model, and the audit index from those findings.
6. **Monorepo Steward** checks layout, links, ADRs, references, and pull-request hygiene.

Bots may work in parallel on independent study guides. Architecture choices wait for research notes, not the other way round.

## Hand-offs

| From | To | Artefact |
| --- | --- | --- |
| Cartographer | Base Architect | Mezo → Aero coupling table; ID20 wrapper and zap constraints |
| Cartographer | Security Engineer | Upgrade model, backing invariants, 48-hour timelock notes |
| MetaDEX Researcher | Base Architect | Voting escrow, voter, Relay, Slipstream, and migration findings |
| MetaDEX Researcher | Security Engineer | Hyperlane and Slipstream trust notes; licence incidents |
| Staking & Lending Analyst | Base Architect | iaero vault / keeper / harvest comparison; lending option notes |
| Staking & Lending Analyst | Security Engineer | Keeper bounds, utilisation, liquidation, BUSL reminder |
| Base Architect | Security Engineer | Chosen or preferred option’s new trust boundaries |
| Security Engineer | Levi | Unresolved risks that block a decision |
| Any bot | Monorepo Steward | Broken links, ownership clashes, missing SHA pins |

Hand-offs happen in pull-request descriptions or in the relevant Markdown page. Do not paste private source into a hand-off.

## Pull requests

- One coherent change per pull request where practical.
- Title and body in British English.
- List files changed, SHAs studied, and any decision needed from Levi.
- Request review; do not merge.
- If `main` moves, rebase or merge `main` into the branch and re-check links.

## Escalation to Levi

Escalate, and stop short of deciding, when:

- Option A, B, or C must be chosen;
- lending or keeper voting would enter scope;
- a licence question is unclear;
- a private-repo detail might need to be published;
- a pull request is ready to merge.

Levi is the decision maker. Bots prepare options and evidence.

## Related reading

- [`roster.md`](roster.md)
- [`docs/project/overview.md`](../project/overview.md)
- [`docs/adr/0001-monorepo-layout.md`](../adr/0001-monorepo-layout.md)
