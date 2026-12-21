# Study guide: 40-Acres Relayer

**Owner:** Aurove Staking & Lending Analyst  
**Public source:** [`40-Acres/docs`](https://github.com/40-Acres/docs) (`relayera`, `portfolio-accounts`)

## Purpose

Understand Relayer accounts: collateral held **without** a loan, with rewards routed by a user strategy.

Do not confuse this with Aero **Relay** (PT/YT). See [`docs/project/glossary.md`](../../project/glossary.md).

## Seed facts from public 40-Acres documentation

- A Relayer account holds collateral with no loan against it.
- Several times a week it claims rewards and runs the chosen strategy.
- A Relayer account is separate from the user’s borrower account. Each holds its own collateral and processes its own rewards.
- Public docs list supported Relayer assets including sAERO on Base (Aerodrome lineage), plus other markets on Optimism and Avalanche. Re-verify the live market list after the Aero migration.
- Rewards can be split across up to four destinations, with at least 20% each. Destinations include compounding into collateral, sending to a wallet, depositing to the lending vault, or repaying another loan on the same chain.
- A protocol fee is taken from Relayer rewards. Gas reimbursement is documented as capped at 5% of rewards.

## Questions for the analyst

1. What can a Relayer do that a borrower account cannot?
2. How are strategy percentages stored and enforced?
3. Who triggers reward processing, and what happens if processing is delayed?
4. How does Relayer compounding compare with iaero `aXiAERO` and with Aurove ID20 gauge harvest?
5. If Aurove added reward routing on Base, would it need a no-debt account type, or could gauges suffice?

## Output expected

A Relayer-versus-borrower comparison, a strategy table, and a note for the rewards-routing section of the target architecture.

## Related reading

- [`portfolio-accounts.md`](portfolio-accounts.md)
- [`docs/research/iaero/rewards.md`](../iaero/rewards.md)
- [`docs/research/dromos-labs/relay.md`](../dromos-labs/relay.md)
