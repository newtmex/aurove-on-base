# Study guide: iaero rewards and staking tokens

**Owner:** Aurove Staking & Lending Analyst  
**Primary public source:** [`iaeroProtocol/iaero`](https://github.com/iaeroProtocol/iaero)

## Purpose

Understand iaeroProtocol’s weekly harvest, the published split, and the staking tokens used after the November 2026 staking migration.

## Seed facts from public iaero documentation

Weekly harvest split:

| Share | Destination |
| --- | --- |
| 80% | iAERO stakers, paid in USDC |
| 8% | LIQ stakers, paid in USDC |
| 2% | Treasury |
| 10% | Peg reserve |

Public docs also describe the same economics as 80% to iAERO stakers, 10% to the LIQ treasury router (of which 80% goes to LIQ stakers and 20% to treasury), and 10% to the peg reserve. Those two descriptions match: 80% of 10% is 8%, and 20% of 10% is 2%.

Staking tokens after the November 2026 update:

| Token | Role |
| --- | --- |
| `xiAERO` | Stake iAERO and claim USDC |
| `aXiAERO` | Stake iAERO and auto-compound |
| LIQ staking | Public docs: streamed USDC via `LIQStakingUSDC` from 12 November 2026 |

Legacy products (stiAERO, Auto-USDC Vault, legacy LIQ distributor) are documented as retired or legacy. Do not treat them as the current design.

Rewards vary with votes and market prices. Public docs state there is no fee to stake, withdraw, claim, or compound; the protocol fee is the 5% deposit fee.

## Questions for the analyst

1. How are multi-token Aero rewards converted into USDC before the split?
2. Where do leaf-chain rewards enter the harvest?
3. How do `xiAERO` and `aXiAERO` differ in claim versus compound behaviour?
4. What is the peg reserve for, and who can use it?
5. How does this USDC harvest differ from Aurove’s rebase distribution in ERC-1155 tranche units?
6. Would a Base Aurove design keep in-kind tranche rewards, convert to USDC, or offer both?

## Comparison prompt

Aurove currently distributes rebase growth as tranche units through `RewardSink` / `InstantRewards`, with ID20 gauges harvesting in ID20. iaero converts voting rewards into USDC for stakers. Neither model should be assumed superior until the Base Architect records the product goal.

## Output expected

A harvest-flow note, a staking-token table, and a rewards-routing question list for [`docs/architecture/target-architecture.md`](../../architecture/target-architecture.md).

## Related reading

- [`README.md`](README.md)
- [`docs/architecture/aurove-core.md`](../../architecture/aurove-core.md)
- [`docs/research/comparison-matrix.md`](../comparison-matrix.md)
