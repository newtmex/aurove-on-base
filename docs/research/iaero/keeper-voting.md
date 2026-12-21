# Study guide: keeper voting

**Owner:** Aurove Staking & Lending Analyst  
**Primary public source:** [`iaeroProtocol/iaero`](https://github.com/iaeroProtocol/iaero) — voting strategy and vault documentation

## Purpose

Understand how iaeroProtocol automates Aero voting across chains while keeping the keeper inside limits that the protocol Safe sets on-chain.

## Seed facts from public iaero documentation

- The automated keeper votes main stake **#1584**, held by `AeroStakeVault` on Base.
- As of December 2026, public docs list **seven** voting chains: Base, Ethereum, Optimism, Arbitrum, Robinhood, Ink, and Elysium.
- The Safe sets allowed chains, per-chain share limits, pool caps, live-pool rules on Base, and fixed reward recipients.
- The keeper cannot raise those limits or move the stake.
- Public docs describe a planning loop: forecast pool rewards, optimise the split, simulate the transaction, then send votes through the vault.
- On Base, the vote cooldown is documented as 169,200 seconds (47 hours) at the time of the December 2026 notes. Re-verify before relying on that figure.
- Leaf-chain rewards collect in a leaf reward vault, are sold, and are bridged back to Base for the weekly harvest.

## Questions for the analyst

1. Which decisions are on-chain limits, and which are off-chain keeper policy?
2. What can go wrong if the keeper key is compromised, given that the keeper cannot move stakes?
3. How are cross-chain votes expressed on Aero’s root / leaf voter system?
4. How does iaero’s seven-chain set compare with Dromos-Labs’ published deployment footprint?
5. If Aurove ever ran a keeper, which Safe bounds would be mandatory?
6. How does this differ from Aurove `VeNftManager` allow-listed vote maintainers on Mezo?

## Security prompts

Hand these to the Aurove Security Engineer:

- keeper key custody and rotation;
- Safe threshold and recovery delay;
- fixed reward recipients versus arbitrary claim destinations;
- simulation-before-send as an operational control, not an on-chain guarantee;
- leaf-chain reward custody before bridging to Base.

## Output expected

A keeper permission matrix, a chain table, and a short note on what Aurove should not copy blindly. Link findings to [`docs/security/threat-model.md`](../../security/threat-model.md).

## Related reading

- [`permanent-stakes-vault.md`](permanent-stakes-vault.md)
- [`docs/research/dromos-labs/voters-crosschain.md`](../dromos-labs/voters-crosschain.md)
