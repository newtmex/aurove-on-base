# Study guide: Slipstream concentrated liquidity

**Owner:** Aero MetaDEX Researcher  
**Upstream:** [`dromos-labs/metadex-slipstream-public`](https://github.com/dromos-labs/metadex-slipstream-public)  
**Licence:** Dromos Restricted Use License 1.0. Study only. Do not copy source into this repository.

## Purpose

Slipstream is Aero’s concentrated-liquidity stack. Horizon already creates CL200 pools on Base Sepolia for bridged vault shares against MUSD. A fuller Aurove integration needs a clean-room understanding of pool creation, positions, gauges, routing, and quoting.

Public README: protocol contracts use Solidity **0.7.6**. Source lives under `contracts`.

## Components to study

| Component | Public location | Study focus |
| --- | --- | --- |
| `CLFactory` | `contracts/core/CLFactory.sol` | Pool creation, tick spacing, fee configuration |
| `CLPool` | `contracts/core/CLPool.sol` | Swap and liquidity accounting |
| `CLGauge` | `contracts/gauge/CLGauge.sol` | Staked liquidity and emissions |
| `CLGaugeFactory` | `contracts/gauge/CLGaugeFactory.sol` | Gauge deployment |
| `NonfungiblePositionManager` | `contracts/periphery/NonfungiblePositionManager.sol` | LP NFTs, mint, increase, decrease, collect |
| `SwapRouter` | `contracts/periphery/SwapRouter.sol` | Exact-input / exact-output routing |
| Quoters | `contracts/periphery/lens/` (`Quoter`, `QuoterV2`, mixed-route quoters, `Metaquoter`) | Off-chain and on-chain quotes |
| `LpMigrator` | `contracts/periphery/LpMigrator.sol` | Migration of LP positions |

Horizon’s current Aero package is a minimal Sepolia deployment. It is not a substitute for studying the public Slipstream interfaces.

## Audit history

Published Slipstream audits in the public repository:

| Reviewer | Location |
| --- | --- |
| ABDK | `audits/abdk/audit.pdf` |
| Trail of Bits | `audits/tob/audit.pdf` and `audits/tob/README.md` |

MetaDEX also publishes `ChainSecurityApplicationLayerSlipstream.pdf` under `metadex-public/audits/reports`. Index these in [`docs/security/audits-index.md`](../../security/audits-index.md). Audit reports do not grant a licence to copy Slipstream code.

## Questions for the researcher

1. How are pools identified (token pair, tick spacing, factory)?
2. What must a position manager guarantee for mint, increase, decrease, and collect?
3. How does `CLGauge` change the incentive picture versus unstaked LP, which is what Horizon currently demonstrates?
4. Which router and quoter should a future Aurove SDK call, and which are legacy?
5. How do Slipstream interfaces differ from the Mezo CL interfaces already used by `AuroveZapRouter`?
6. What did ABDK and Trail of Bits treat as in-scope, and which findings remain relevant after the Aero migration?
7. What clean-room adapter surface would Base Aurove need without vendoring Slipstream?

## Output expected

A component map, a Horizon-versus-full-Slipstream gap list, and audit pointers. No Solidity excerpts. Hand interface gaps to the Aurove Base Architect.

## Related reading

- [`docs/architecture/horizon-and-bridge.md`](../../architecture/horizon-and-bridge.md)
- [`docs/architecture/id20.md`](../../architecture/id20.md)
- [`migration.md`](migration.md)
