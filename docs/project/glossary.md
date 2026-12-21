# Glossary

Concise definitions used across this monorepo. Expand a term only when a study guide needs more precision.

| Term | Definition |
| --- | --- |
| **veNFT** | A voting-escrow NFT representing a locked token position. On Mezo, Aurove currently works with veBTC and veMEZO. On Aero, voting-escrow positions are `sAERO`. |
| **sAERO** | Aero voting-escrow representation of locked AERO. Permanent stakes are a first-class Aero concept and are central to iaeroProtocol’s vault design. |
| **Tranche** | An Aurove ERC-1155 share class for a slice of a managed ve position. Live Aurove deposits currently land in the managed tranche for the asset variant. |
| **ID20** | Aurove’s immutable 1:1 ERC-20 wrapper over a Ledger ERC-1155 tranche. Horizon vaults accept eligible ID20 assets. |
| **Relay (PT/YT)** | Aero MetaDEX pooled `sAERO` voting-weight product. Depositors receive a principal token (PT, withdraw right) and a yield token (YT, reward accumulator). Distinct from 40-Acres “Relayer” accounts. |
| **Slipstream CL** | Aero concentrated-liquidity AMM (factory, pools, gauges, position manager, router, quoters). Horizon currently uses Slipstream CL200 pools on Base Sepolia. |
| **Root Voter / LeafVoter** | Aero MetaDEX voting split: a root `Voter` coordinates allocation; each chain has a `LeafVoter`. Cross-chain messages use Hyperlane root/leaf orchestrators. |
| **AeroStakeVault** | iaeroProtocol vault on Base that holds permanent Aero stakes, allows keeper voting inside Safe-set limits, and cannot be used by the keeper to move stakes. |
| **Portfolio Account** | 40-Acres diamond-proxy account that holds a user’s collateral, debt, and reward settings. Facets are registered centrally. |
| **Relayer** | 40-Acres account that holds collateral **without** a loan and routes claimed rewards according to a user strategy. Not the same as Aero Relay. |
| **Wormhole NTT** | Wormhole Native Token Transfers. Horizon uses NTT to move ERC-4626 vault shares from Mezo to Base (lock on Mezo, burn/mint peer representation on Base). |

## Naming cautions

- **Relay** (Aero PT/YT) and **Relayer** (40-Acres no-debt account) are different products.
- **AERO** after 22 October 2026 is the Aero token, not legacy Aerodrome AERO. Always check the contract address.
- **Gauge** in Aurove ID20 (`Id20Gauge`) is an Aurove reward gauge, not an Aero Slipstream `CLGauge`.

## Related reading

- [`overview.md`](overview.md)
- [`docs/research/comparison-matrix.md`](../research/comparison-matrix.md)
