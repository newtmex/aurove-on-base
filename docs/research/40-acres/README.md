# 40-Acres research overview

**Owner:** Aurove Staking & Lending Analyst

40-Acres provides self-repaying loans against voting-escrow collateral. It is a **reference design** for the “beyond” lending question. It is not an Aurove dependency.

## Repositories

| Repository | Role | Licence notes |
| --- | --- | --- |
| [`40-Acres/loan-contracts`](https://github.com/40-Acres/loan-contracts) | Loan, vault, and Portfolio Account contracts | Public GitHub metadata did not declare an SPDX licence at bootstrap. Study read-only; do not vendor. |
| [`40-Acres/docs`](https://github.com/40-Acres/docs) | Public product documentation (Mintlify) | MIT |
| [`40-Acres/ace`](https://github.com/40-Acres/ace) | Newer ACE lending hub, curator vaults, Runway launch stack | **BUSL-1.1**. Study only. Never copy or vendor. Certora specs live under `verify/`. |

Pin SHAs in [`references/README.md`](../../../references/README.md).

## Security reviews

Public 40-Acres documentation lists **four Sherlock audits**. ACE’s README describes Certora specifications over the hub, custodian, title NFT, loan math, `AceVault`, and `RunwayHook`, plus a Kani proof. Index these in [`docs/security/audits-index.md`](../../security/audits-index.md).

## Study guides

| Guide | Focus |
| --- | --- |
| [`self-repaying-loans.md`](self-repaying-loans.md) | USDC loans against sAERO / veNFT collateral |
| [`portfolio-accounts.md`](portfolio-accounts.md) | Diamond-proxy Portfolio Accounts and facets |
| [`relayer.md`](relayer.md) | No-debt Relayer accounts and reward strategies |
| [`ace.md`](ace.md) | ACE hub, curator vaults, Runway, BUSL-1.1 |

## Why this matters to Aurove

Aurove ID20 already has a `LoanBook`, but that book classifies gauge credit and debt. It is not a USDC lending market. If Levi later wants self-repaying loans, collateralised borrowing, or Relayer-style reward routing on Base, 40-Acres is the main public comparison. Any such product must be specified clean-room.

## Related reading

- [`docs/research/comparison-matrix.md`](../comparison-matrix.md)
- [`docs/architecture/id20.md`](../../architecture/id20.md)
- [`docs/architecture/target-architecture.md`](../../architecture/target-architecture.md)
