# Current state of Aurove

This inventory is high-level. `aurove/core` and `aurove/id20` are private. Do not expand this page with secrets, environment values, private keys, or unpublished operational detail.

Pinned SHAs live in [`references/README.md`](../../references/README.md).

## `aurove/core` (private)

Liquid tranching and reward-distribution layer on Mezo veNFTs.

| Item | Verified fact |
| --- | --- |
| Role | Users deposit assets or veNFTs and receive fungible ERC-1155 tranche shares backed by vault-custodied inventory in a Mezo managed position |
| Principal contracts | `Ledger` (ERC-1155, UUPS), `Vault` (UUPS), `VeNftManager`, `RewardSink`, `InstantRewards`, `AuroveTimelockController` |
| Tooling | Foundry + Hardhat 2 + OpenZeppelin 5.4 + pnpm |
| Compiler | solc 0.8.28 |
| Governance | `AuroveTimelockController` wraps OpenZeppelin `TimelockController`; minimum delay is 48 hours or longer; proposer / canceller / executor roles sit with the configured Safe |
| Mezo coupling | External Mezo interfaces live under `contracts/vendor/mezo/interfaces/` and must be re-mapped for any Base / Aero target |

Further architecture notes: [`docs/architecture/aurove-core.md`](../architecture/aurove-core.md).

## `aurove/id20` (private)

Immutable 1:1 ERC-20 wrapper over Ledger ERC-1155 tranches.

| Item | Verified fact |
| --- | --- |
| Wrapper | `AuroveId20` |
| Factory | `Id20Factory` deploys one wrapper + gauge pair per recorded tranche |
| Gauge | `Id20Gauge` with `LoanBook` and `RewardsBook` |
| Periphery | `AuroveZapRouter` with `SwapAdapter` and `LiquidityAdapter` |
| Upgrade model | ID20 package contracts are ordinary immutable deployments (no ID20 proxies, beacons, owners, pause controls, or upgrade paths) |

Further architecture notes: [`docs/architecture/id20.md`](../architecture/id20.md).

## `aurove/horizon` (public)

pnpm workspace that bridges ERC-4626 vaults over ID20 from Mezo to Base.

| Item | Verified fact |
| --- | --- |
| Workspace packages | `contracts`, `wormhole`, `aero` |
| Vaults | ERC-4626 vaults over eligible ID20 assets |
| Bridge | Wormhole Native Token Transfers (NTT) from Mezo to Base |
| Liquidity | Aero Slipstream CL200 pools on **Base Sepolia** |
| Omitted today | Gauges, veAERO / sAERO voting, and emissions |
| Mainnet | Not deployed yet |
| Licence | MIT |

Further architecture notes: [`docs/architecture/horizon-and-bridge.md`](../architecture/horizon-and-bridge.md).

## `aurove/dapp` (public)

User-facing application.

| Item | Verified fact |
| --- | --- |
| Stack | Next.js 16, wagmi, viem, RainbowKit, Uniswap v3 SDK |
| Testnet surface | `https://testnet.aurove.xyz` (Horizon bridge and Base swap flows are exposed on the testnet app) |

The dApp is not the design authority for the Base extension. Contract and architecture ADRs come first.

## What this monorepo is not

- It is not a clone of `aurove/core`, `aurove/id20`, or Horizon.
- It does not vendor Dromos-Labs or 40-Acres ACE source.
- It does not yet contain Base contracts, an SDK, or a production app.

## Related reading

- [`overview.md`](overview.md)
- [`glossary.md`](glossary.md)
- [`docs/security/invariants.md`](../security/invariants.md)
