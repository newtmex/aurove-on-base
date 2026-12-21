# Project overview

## Goal

Extend **Aurove** from Mezo to **Aero on Base and beyond**.

Today Aurove is a liquid tranching and reward-distribution layer on Mezo veNFTs. Horizon already bridges ERC-4626 vault shares over ID20 from Mezo to Base Sepolia and places them in Aero concentrated-liquidity pools. That path is a testnet demonstration. Mainnet is not deployed. Gauges, veAERO / sAERO voting, and emissions are omitted from the current Horizon Aero work.

The Base extension must decide how Aurove should sit on Aero after the 22 October 2026 Aerodrome → Aero migration, and how far “beyond” should go (voting, rewards routing, liquidity, and lending).

## Why we are studying these systems

| Upstream | Why it matters to Aurove |
| --- | --- |
| **Dromos-Labs** (`metadex-public`, `metadex-slipstream-public`) | Aero / MetaDEX is the target venue on Base: voting escrow (`sAERO`), root and leaf voters, Relay (PT/YT), Slipstream concentrated liquidity, and the Aerodrome → Aero migration. Study is mandatory; copying is forbidden. |
| **iaeroProtocol** | A live Base design that holds **permanent** Aero stakes, issues a liquid token, automates multi-chain voting under Safe limits, and harvests weekly rewards into USDC. Useful as a product and operations comparison with Aurove’s `VeNftManager`. |
| **40-Acres** | Self-repaying USDC loans against voting-escrow / sAERO collateral, diamond-proxy Portfolio Accounts, Relayer accounts, and the newer ACE lending hub. Relevant to the “beyond” lending question. |

All three are **reference systems**. Aurove must remain a clean-room design.

## Open strategic decisions

These decisions are **not** taken in this bootstrap. The Aurove Base Architect prepares options; Levi decides.

### 1. Bridge Mezo positions (Horizon) versus native Base deployment

- **Option A — extend Horizon.** Keep Mezo as the custody and yield home. Bridge tokenised representations to Base and deepen Aero integration (gauges, voting, emissions).
- **Option B — native Aurove on Base over sAERO.** Deploy Aurove-style tranching, wrapping, and reward routing against Aero voting escrow on Base.
- **Option C — hybrid.** Combine a Mezo Horizon path with a native Base Aurove deployment.

See [`docs/architecture/target-architecture.md`](../architecture/target-architecture.md).

### 2. Post-22 October 2026 Aero / MetaDEX target

Aerodrome on Base was replaced by Aero on 22 October 2026. Horizon’s current Aero notes still describe Slipstream CL200 pools on Base Sepolia. The Base extension must target the live Aero / MetaDEX interfaces (voting escrow, voters, Slipstream, Relay) rather than legacy Aerodrome assumptions.

### 3. Self-repaying loan and collateral extensions

Aurove ID20 already has a `LoanBook` for gauge credit and debt classification. That is not the same as 40-Acres-style self-repaying USDC loans against sAERO. Whether Aurove should add collateralised lending, Relayer-style reward routing, or neither is an open “beyond” decision.

## Constraints that bind every option

- Dromos Restricted Use License 1.0: study only; no production use of Dromos code; no vendoring.
- `40-Acres/ace` BUSL-1.1: study only; no vendoring.
- Private `aurove/core` and `aurove/id20`: high-level public notes only.
- Docs-first: no implementation packages until ADRs are approved.

## Related reading

- [`current-state.md`](current-state.md) — existing Aurove repositories
- [`glossary.md`](glossary.md) — shared terms
- [`docs/architecture/horizon-and-bridge.md`](../architecture/horizon-and-bridge.md)
- [`docs/research/comparison-matrix.md`](../research/comparison-matrix.md)
