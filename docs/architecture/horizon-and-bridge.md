# Horizon and the Mezo → Base bridge

**Owner:** Aurove Base Architect  
**Source repository:** [`aurove/horizon`](https://github.com/aurove/horizon) (public, MIT)

## Purpose

Horizon is Aurove’s cross-chain vault and liquidity extension. It takes ID20 representations of Mezo positions, wraps them in ERC-4626 vaults, bridges the vault shares to Base with Wormhole NTT, and places those shares in Aero concentrated-liquidity pools.

The underlying veNFT positions remain in Aurove custody on Mezo. Horizon transports tokenised economic representations, not the original veNFTs.

Public tagline used by Horizon: locked on Mezo, liquid elsewhere.

## Workspace shape

Horizon is a pnpm workspace with independently maintained packages:

| Package | Role |
| --- | --- |
| `contracts` | ERC-4626 `Vault`, `VaultFactory`, and Base `VaultPeer` |
| `wormhole` | NTT configuration and CLI helpers |
| `aero` | Minimal Slipstream / CL200 deployment for Base Sepolia |

## ERC-4626 over ID20

Each Horizon vault accepts one eligible ID20 asset and issues transferable vault shares. Unlike Aurove’s fixed 1:1 ID20 wrapping, ERC-4626 shares use an exchange rate set by vault assets and share supply. As attributable ID20 yield is compounded into the vault, assets per share can rise.

Wave 2 managed vaults on Mezo testnet are `avBTCv` over ID20 `avBTCm`, and `avMEZOv` over ID20 `avMEZOm`.

Yield is generated, claimed, and compounded on Mezo. Bridged shares on Base give exposure to vault value; they do not move Mezo Earn reward-claiming to the destination chain.

## Wormhole NTT: Mezo → Base

Horizon uses a hub-and-spoke model:

- canonical vault-share supply on Mezo;
- locking on Mezo;
- burn / mint of a `VaultPeer` representation on Base Sepolia for testnet;
- return path: burn on Base, unlock on Mezo, redeem ERC-4626 shares for ID20.

NTT amounts must fit configured limits and Wormhole wire precision. Bridge security depends on Wormhole configuration, peer sealing, and rate limits. See [`docs/security/threat-model.md`](../security/threat-model.md).

## Minimal Slipstream CL deployment on Base Sepolia

On Base Sepolia, bridged Horizon vault shares are paired with MUSD in Aero Slipstream CL200 pools (`avMEZOv`–MUSD and `avBTCv`–MUSD). Users can trade or provide concentrated liquidity without moving the original veNFTs off Mezo.

This is a **minimal** Aero integration. It demonstrates pool create, seed, swap, and LP on testnet. It does not yet operate Aero gauges, voting, or emissions.

Canonical mainnet MUSD and Base Sepolia demo MUSD are different contracts. Testnet addresses must not be treated as mainnet facts.

## Status

| Item | State |
| --- | --- |
| Mezo testnet vaults | Deployed for Wave 2 |
| Base Sepolia peers and NTT | Deployed and demonstrated |
| Aero CL200 pools on Base Sepolia | Created and seeded for the demo |
| Testnet dApp bridge / swap UI | Live at `https://testnet.aurove.xyz` |
| Mainnet Mezo and Base endpoints | Not deployed |
| Gauges, veAERO / sAERO, emissions | Omitted |

Horizon’s own public notes describe the software as experimental and not audited for production unless a later assessment is published.

## What is still missing for full Aero integration

The Base extension cannot treat Horizon’s current Aero package as complete. Missing or undecided items include:

- mainnet deployment of Mezo vaults, Base peers, and NTT;
- a fully documented Mezo → Base → Mezo user lifecycle, including return-leg regression coverage;
- Aero **gauges** for Horizon pools, if Aurove wants emissions rather than unstaked CL liquidity;
- **voting** with sAERO / permanent stakes, including root and leaf voter paths;
- **emissions** and reward routing back to vaults or users;
- a decision on whether Horizon remains the Base strategy, or whether Aurove deploys natively on Base over sAERO;
- post-22 October 2026 Aero / MetaDEX interface mapping (legacy Aerodrome assumptions are obsolete on Base);
- production security review of vault accounting, NTT configuration, and Slipstream integration.

## Related reading

- [`target-architecture.md`](target-architecture.md)
- [`docs/project/overview.md`](../project/overview.md)
- [`docs/research/dromos-labs/slipstream.md`](../research/dromos-labs/slipstream.md)
- [`docs/research/dromos-labs/migration.md`](../research/dromos-labs/migration.md)
