# iaeroProtocol research overview

**Owner:** Aurove Staking & Lending Analyst

iaeroProtocol is a liquid-staking protocol for Aero on Base. It is a **reference design**, not an Aurove dependency. Study public documentation and repositories; do not copy contracts into this monorepo unless a later licence review explicitly allows a specific file.

## Repositories

| Repository | Role |
| --- | --- |
| [`iaeroProtocol/iaero`](https://github.com/iaeroProtocol/iaero) | Public documentation root |
| [`iaeroProtocol/PerpBond`](https://github.com/iaeroProtocol/PerpBond) | Perpetual DeFi bond contracts |
| [`iaeroProtocol/iaero-frontend`](https://github.com/iaeroProtocol/iaero-frontend) | Frontend deployment |
| [`iaeroProtocol/iaero-sweeper`](https://github.com/iaeroProtocol/iaero-sweeper) | Multi-chain token multiswapper |
| [`iaeroProtocol/ChainProcessingBot`](https://github.com/iaeroProtocol/ChainProcessingBot) | Reward-token processing bot |
| Other bots | `TwitterBot`, `DiscordBot`, `ContractEventsBots` |

Pin SHAs in [`references/README.md`](../../../references/README.md). The bootstrap pin list requires `iaero` and `PerpBond`; record additional repositories when they are studied.

## Product summary (public docs)

iAERO locks AERO permanently on the user’s behalf and issues **iAERO**, a liquid token. Deposits are one-way: iAERO cannot be redeemed for AERO. Exit is by selling iAERO on the market.

Public documentation as of December 2026 describes:

- permanent Aero stakes held by `AeroStakeVault`;
- a 5% deposit fee (95% iAERO to the depositor, plus a LIQ bonus);
- automated keeper voting of the main stake across seven chains, inside Safe-set limits;
- a weekly harvest split of 80% to iAERO stakers in USDC, 8% to LIQ stakers, 2% to treasury, and 10% to the peg reserve;
- staking tokens `xiAERO` (claim USDC) and `aXiAERO` (auto-compounding).

## 22 October 2026 transition

On 22 October 2026 Aero replaced Aerodrome on Base. iaeroProtocol publicly records that its veAERO position was converted 1:1 into permanent Aero stake **#1584** on the Aero voting escrow:

`0xBF7977E1521e9a3032bf7243Ee4712f311f13915`

Re-verify that address before any Aurove design note treats it as current. Legacy Aerodrome contracts and pools are retired.

## Study guides

| Guide | Focus |
| --- | --- |
| [`permanent-stakes-vault.md`](permanent-stakes-vault.md) | `AeroStakeVault`, one-way deposit, comparison with Aurove `VeNftManager` |
| [`keeper-voting.md`](keeper-voting.md) | Seven-chain keeper voting under Safe bounds |
| [`rewards.md`](rewards.md) | Weekly harvest split and staking tokens |

## Why this matters to Aurove

iaero shows one live answer to “how can locked Aero voting power become a liquid Base product?”. Aurove’s Mezo design keeps redemption paths and 1:1 tranche accounting. Those choices differ. The comparison belongs in [`docs/research/comparison-matrix.md`](../comparison-matrix.md) and in the Base Architect’s options paper, not in an unreviewed copy of iaero mechanics.

## Related reading

- [`docs/research/dromos-labs/migration.md`](../dromos-labs/migration.md)
- [`docs/architecture/aurove-core.md`](../../architecture/aurove-core.md)
