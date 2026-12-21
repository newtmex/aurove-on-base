# Dromos-Labs research overview

**Owner:** Aero MetaDEX Researcher

> **Licence warning.** `dromos-labs/metadex-public` and `dromos-labs/metadex-slipstream-public` use the **Dromos Restricted Use License 1.0**. That licence forbids production use. Never copy, paste, clone into this repository, or vendor any code from those repositories. These pages are clean-room study notes only. See [`licensing.md`](licensing.md).

## Repositories

| Repository | Role | Compiler (public README) |
| --- | --- | --- |
| [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public) | MetaDEX / Aero contracts: AMM pools, voting escrow, gauges, rewards, cross-chain messaging, Metarouter, and Relay | Solidity 0.8.36, Prague EVM. Source lives under `V3/src`. |
| [`dromos-labs/metadex-slipstream-public`](https://github.com/dromos-labs/metadex-slipstream-public) | Concentrated-liquidity contracts: pools, gauges, position management, routing, quoting, and configurable swap / fee hooks | Solidity 0.7.6. Source lives under `contracts`. |

Pin the SHAs you study in [`references/README.md`](../../../references/README.md). Study read-only. Do not add these trees as submodules.

## Why Aurove studies MetaDEX

Aero replaced Aerodrome on Base on 22 October 2026. Horizon already uses Slipstream CL pools on Base Sepolia, but omits gauges, voting, and emissions. A native or hybrid Aurove deployment on Base must understand:

- voting escrow and `sAERO`, including permanent stakes;
- root `Voter` and per-chain `LeafVoter`;
- Hyperlane root / leaf message orchestrators;
- Relay pooled voting weight (PT / YT);
- Slipstream CL factory, pools, gauges, position manager, router, and quoters;
- Aerodrome → Aero migration and the multi-chain footprint.

## Study guides in this directory

| Guide | Focus |
| --- | --- |
| [`voting-escrow-saero.md`](voting-escrow-saero.md) | `VotingEscrow.sol`, `sAERO`, permanent stakes |
| [`voters-crosschain.md`](voters-crosschain.md) | Root voter, leaf voter, Hyperlane orchestrators |
| [`relay.md`](relay.md) | Relay PT/YT, Maxi versus Protocol tiers, converters |
| [`slipstream.md`](slipstream.md) | Concentrated liquidity and audit history |
| [`migration.md`](migration.md) | Aerodrome v2 → v3 on Base; multi-chain footprint |
| [`licensing.md`](licensing.md) | Restricted-use policy and clean-room rules |

## Public audit pointers

MetaDEX public reports live under `audits/reports` in `metadex-public` (including Blackthorn, ChainSecurity, Sherlock contest, and other published reviews). Slipstream reports live under `audits/abdk` and `audits/tob`. Index them in [`docs/security/audits-index.md`](../../security/audits-index.md). Read reports as published documents; do not copy accompanying source trees.

## Related reading

- [`docs/research/comparison-matrix.md`](../comparison-matrix.md)
- [`docs/architecture/target-architecture.md`](../../architecture/target-architecture.md)
