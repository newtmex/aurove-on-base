# Target architecture — Base extension design template

**Owner:** Aurove Base Architect  
**Status:** template only. No option is selected.

Use this page to compare designs. Fill evidence from Cartographer maps, Dromos-Labs study guides, iaero and 40-Acres notes, and the security templates. Escalate the choice to Levi.

## Design options

### Option A — extend Horizon’s bridge-and-pool architecture

Keep Mezo as custody and yield home. Deepen the existing Horizon path: ERC-4626 over ID20, Wormhole NTT to Base, Aero Slipstream liquidity, and later gauges / voting / emissions if required.

| Prompt | Notes to complete |
| --- | --- |
| What stays on Mezo? | |
| What is bridged? | |
| Which Aero interfaces are required on Base? | |
| How do rewards return to Mezo holders? | |
| Mainnet blockers | |
| Licence / security impact | Wormhole trust; Aero interface coupling; no Dromos vendoring |

### Option B — native Aurove deployment on Base over sAERO

Deploy Aurove-style tranching, wrapping, and reward routing against Aero voting escrow on Base. Mezo positions would not be the primary inventory.

| Prompt | Notes to complete |
| --- | --- |
| What is the Base collateral primitive (`sAERO`, permanent stake, other)? | |
| How do weekly boundaries map from Mezo to Aero? | |
| Which core contracts would be re-implemented clean-room? | |
| How does this interact with existing Mezo Aurove users? | |
| Licence / security impact | Clean-room Aero integration; private core must not be pasted into this public repo |

### Option C — hybrid

Combine a Horizon Mezo → Base representation path with a native Base Aurove deployment over sAERO. Define which user journeys use which path, and how the two inventories stay economically distinct.

| Prompt | Notes to complete |
| --- | --- |
| Which assets use Horizon, and which use native Base Aurove? | |
| Shared components (SDK, dApp, security reviews) | |
| Double-counting or UX confusion risks | |
| Licence / security impact | Two trust boundaries: Wormhole NTT and native Aero custody |

## Voting and Relay

Complete after Dromos-Labs and iaero study.

| Question | Option A | Option B | Option C |
| --- | --- | --- | --- |
| Who holds voting power on Aero? | | | |
| Root Voter versus LeafVoter responsibilities | | | |
| Permanent stakes versus decaying locks | | | |
| Whether Aurove should use Aero Relay (PT/YT) | | | |
| Keeper voting, if any, and Safe bounds | | | |
| Comparison with iaero `AeroStakeVault` | | | |

## Rewards routing

| Question | Option A | Option B | Option C |
| --- | --- | --- | --- |
| Where are rebase / fee / bribe rewards claimed? | | | |
| Weekly harvest cadence | | | |
| Whether rewards stay as Aurove tranche / ID20 units or convert (for example to USDC) | | | |
| Protocol fee and collector model | | | |
| Cross-chain reward return path | | | |

## Liquidity

| Question | Option A | Option B | Option C |
| --- | --- | --- | --- |
| Which pools (Slipstream CL, tick spacing, quote asset) | | | |
| Whether Aurove deploys its own zap router on Base | | | |
| Gauge staking versus unstaked LP | | | |
| Horizon CL200 testnet lessons to keep or discard | | | |

## Lending (“beyond”)

Lending is optional and undecided.

| Question | Option A | Option B | Option C |
| --- | --- | --- | --- |
| Is ID20 `LoanBook` sufficient, or is a separate credit product required? | | | |
| Self-repaying USDC loans against sAERO / voting-escrow collateral? | | | |
| Portfolio Account or Relayer-style reward routing? | | | |
| Liquidation and utilisation policy | | | |
| ACE / BUSL-1.1: study only, never vendor | | | |

## Cross-cutting requirements

- Clean-room implementation. No Dromos Restricted Use or BUSL-1.1 source in this repository.
- High-level public notes for private Aurove repositories.
- Explicit governance: 48-hour Safe timelock on Mezo core today; Base governance must be designed, not assumed.
- Security review before any mainnet claim. Horizon currently states it is experimental.
- ADR required before `packages/contracts`, `packages/sdk`, or `packages/app` receive implementation.

## Decision record

When Levi chooses an option, open an ADR from [`docs/adr/0000-template.md`](../adr/0000-template.md) and link it here.

| Field | Value |
| --- | --- |
| Chosen option | Undecided |
| ADR | — |
| Date | — |

## Related reading

- [`horizon-and-bridge.md`](horizon-and-bridge.md)
- [`docs/project/overview.md`](../project/overview.md)
- [`docs/research/comparison-matrix.md`](../research/comparison-matrix.md)
- [`docs/security/threat-model.md`](../security/threat-model.md)
