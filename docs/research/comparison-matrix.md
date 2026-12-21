# Comparison matrix

**Owner:** Aurove Staking & Lending Analyst

This table contrasts Aurove with the three reference systems. It is a seed for later study, not a design decision. Licences bind what Aurove may reuse.

| Dimension | Aurove (`core` / `id20` / `horizon`) | Dromos-Labs (Aero / MetaDEX) | iaeroProtocol | 40-Acres |
| --- | --- | --- | --- | --- |
| **Primary chain today** | Mezo; Horizon testnet path to Base Sepolia | Base home chain, with multi-chain voters and deployments | Base, voting across seven chains | Base and other veNFT markets; ACE README cites Ethereum fork tests |
| **Core primitive** | Mezo veNFT → ERC-1155 tranche | `sAERO` voting escrow, including permanent stakes | Permanent Aero stakes held by `AeroStakeVault` | sAERO / veNFT collateral in Portfolio Accounts; ACE uses pledged collateral titles |
| **Liquidity / wrapper** | 1:1 ID20 ERC-20; Horizon ERC-4626 vault shares | Relay PT/YT; Slipstream CL LP NFTs | Liquid iAERO; deposits are one-way | Account-based; marketplace for veNFTs; ACE curator vaults are ERC-4626 |
| **Voting / delegation** | `VeNftManager` allow-lists on Mezo | Root `Voter`, per-chain `LeafVoter`, Hyperlane orchestrators; Relay governor path | Keeper votes inside Safe limits | Protocol vote optimiser or manual vote; voting facet on Portfolio Accounts |
| **Reward routing** | Rebase growth as tranche units; ID20 gauge harvest; Horizon compounds on Mezo | Gauge emissions, bribes, Relay YT accumulator, converters / compounder | Weekly harvest to USDC: 80% iAERO stakers, 8% LIQ, 2% treasury, 10% peg reserve | Rewards repay loans or follow Relayer strategies |
| **Lending / collateral** | ID20 `LoanBook` is gauge credit/debt, not a USDC market | Not a lending protocol | No redemption; market exit only | Self-repaying USDC loans; 80% utilisation cap; ACE tenor loans with title transfer on default |
| **Cross-chain** | Wormhole NTT of Horizon vault shares | Hyperlane root/leaf messaging | Leaf rewards sold and bridged to Base | Portfolio Accounts documented as same address per chain; not Aurove’s bridge |
| **Upgrade model** | Core UUPS + beacons; ID20 immutable | Study per contract; do not copy | Public docs: vault has no upgrade path | Portfolio diamonds and facets; ACE hub described as immutable |
| **Licence constraints** | Private core/id20; public Horizon MIT; public dApp | **Dromos Restricted Use License 1.0** — no production use; never vendor | Public docs repo; confirm each code repository before any reuse | Docs MIT; ACE **BUSL-1.1**; loan-contracts licence undeclared at bootstrap — do not vendor |

## How to use this matrix

1. Cartographer and researchers update cells only with verified, high-level facts.
2. The Base Architect uses the matrix when filling [`docs/architecture/target-architecture.md`](../architecture/target-architecture.md).
3. The Security Engineer uses the licence and upgrade rows when updating [`docs/security/threat-model.md`](../security/threat-model.md).
4. Do not add source excerpts to “improve” a cell.

## Related reading

- [`docs/project/glossary.md`](../project/glossary.md)
- [`dromos-labs/licensing.md`](dromos-labs/licensing.md)
- [`40-acres/ace.md`](40-acres/ace.md)
