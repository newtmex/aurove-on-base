# Study guide: ACE lending hub

**Owner:** Aurove Staking & Lending Analyst  
**Upstream:** [`40-Acres/ace`](https://github.com/40-Acres/ace)  
**Licence:** **BUSL-1.1**. Study only. Never copy, paste, or vendor ACE source.

## Purpose

ACE is 40-Acres’ newer on-chain credit primitive. Public README material describes an immutable singleton hub, curator vaults, and a Runway launch stack. Aurove may study the design. Aurove may not reuse the code.

## Licence

The ACE `LICENSE` is Business Source License 1.1.

| Parameter | Public LICENSE value |
| --- | --- |
| Licensor | 40 Acres And A BTC, INC. |
| Additional Use Grant | None |
| Change Date | 2031-07-13 |
| Change License | GPL-2.0-or-later |

BUSL-1.1 allows copy, modification, and **non-production** use, subject to its terms. Production use requires a commercial licence unless the Change Date has passed for that version. This monorepo’s rule is stricter for day-to-day work: **do not vendor ACE code at all**.

Vendored third-party files inside ACE keep their own licences. That does not make ACE itself reusable.

## Seed facts from the public ACE README

- One immutable singleton holds every lending market. A market is a storage record keyed by its parameters.
- Lenders rest cash at a fixed price per unit of collateral. Borrowers draw for a fixed tenor.
- Default transfers title of the collateral to the funding lender; it is not a sale to a liquidator.
- `AceVault` is an ERC-4626 curator vault that lends into ACE markets. `AceVaultFactory` deploys and registers vaults.
- **Runway** is a token-launch stack: fixed-supply token, continuous clearing auction, Uniswap v4 pool at migration, and locked allocations that can be pledged as ACE collateral while still locked.
- `LaunchVault` lends opted-in auction refunds to a launch’s buyers against locked tokens.
- Public README: Solidity 0.8.36, EVM target Cancun.
- Formal verification: Certora specs under `verify/`, plus a Kani proof. Treat published properties as claims to read, not as an Aurove audit.

## Questions for the analyst

1. How does ACE tenor-and-title credit differ from 40-Acres self-repaying USDC loans?
2. What does “no utilisation cap” mean for lender exit liquidity, and how does that contrast with the 80% cap on the older loan vaults?
3. Which ACE pieces are relevant to Aurove “beyond” lending, and which (Runway, launch auctions) are out of scope?
4. What Certora properties are claimed, and which would Aurove need to restate independently?
5. Why must ACE remain a study-only reference under BUSL-1.1?

## Output expected

A short ACE architecture note, a contrast with self-repaying loans, and a licence reminder. No source excerpts. Index Certora material in [`docs/security/audits-index.md`](../../security/audits-index.md).

## Related reading

- [`README.md`](README.md)
- [`self-repaying-loans.md`](self-repaying-loans.md)
- [`docs/research/dromos-labs/licensing.md`](../dromos-labs/licensing.md)
