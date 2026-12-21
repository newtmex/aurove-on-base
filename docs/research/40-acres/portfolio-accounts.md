# Study guide: Portfolio Accounts

**Owner:** Aurove Staking & Lending Analyst  
**Public sources:** [`40-Acres/docs`](https://github.com/40-Acres/docs) (`portfolio-accounts`), [`40-Acres/loan-contracts`](https://github.com/40-Acres/loan-contracts)

## Purpose

Understand 40-Acres Portfolio Accounts: diamond-proxy user accounts whose facets are registered centrally.

## Seed facts from public documentation and the loan-contracts README

- A Portfolio Account is an on-chain account that holds collateral, tracks debt, and processes rewards. The user owns it.
- Public docs describe four account kinds: borrower, Relayer, fixed-fee, and Smart Wallet.
- Accounts are managed through `PortfolioManager`. Public docs state that the manager checks account validity at the end of each change; if the account is invalid, the whole transaction is cancelled.
- The loan-contracts README describes a hierarchical diamond-proxy pattern:
  - `PortfolioManager` deploys factories and enforces collateral;
  - `PortfolioFactory` + `FacetRegistry` exist per deployment type;
  - each user receives a `FortyAcresPortfolioAccount` diamond proxy.

Facets named in the public Aerodrome / Velodrome factory table include:

| Facet | Role |
| --- | --- |
| Collateral | Add / remove collateral, debt and max-loan views, enforcement |
| Lending | Borrow, repay, top-up |
| Voting | Vote, voting mode |
| Claiming | Claim fees, rebase, and related rewards |
| Migration | Migrate positions |
| Marketplace | List and buy veNFTs, including positions with loans |
| Rewards | Process rewards and apply the chosen strategy |
| Voting escrow | Increase lock, create lock, merge |
| ERC-721 receiver | Accept NFT collateral |

Other factory types register different facet sets. Do not assume every 40-Acres market uses the full Aerodrome facet list.

## Questions for the analyst

1. Why use a diamond proxy rather than a single immutable account contract?
2. How does `FacetRegistry` constrain which facets a market may use?
3. How is the end-of-transaction validity check expressed (collateral covers debt, and similar rules)?
4. How do borrower and Relayer accounts stay isolated?
5. What upgrade or facet-replacement powers does the manager retain?
6. Would Aurove need anything like a Portfolio Account, or can ID20 + gauges remain the user surface?

## Output expected

A facet map, a trust-boundary note for diamond upgrades, and a recommendation prompt for the Base Architect. No source excerpts.

## Related reading

- [`self-repaying-loans.md`](self-repaying-loans.md)
- [`relayer.md`](relayer.md)
- [`docs/project/glossary.md`](../../project/glossary.md)
