# Study guide: self-repaying loans

**Owner:** Aurove Staking & Lending Analyst  
**Public sources:** [`40-Acres/docs`](https://github.com/40-Acres/docs), [`40-Acres/loan-contracts`](https://github.com/40-Acres/loan-contracts)

## Purpose

Understand 40-Acres self-repaying USDC loans against sAERO or voting-escrow collateral, including loan sizing and the utilisation cap.

## Seed facts from public 40-Acres documentation

- Collateral is deposited into a Portfolio Account. On the Aerodrome / Aero lineage that collateral is sAERO; on other markets it is a veNFT.
- The user borrows USDC up to a limit based on the rewards the collateral earns.
- 40-Acres votes on the user’s behalf, or the user may vote manually.
- Rewards are claimed and processed several times a week. After protocol fee, lender premium, and gas, the rest repays the loan.
- If rewards underperform, repayment simply takes longer. The public docs do not describe a classic price-based liquidation as the primary repayment path.
- Maximum borrow is documented as:

```text
Max Borrow = collateral amount × rewards rate × multiplier
```

- New loans cannot be opened if vault utilisation would go above **80%**. A single borrow cannot take more than the remaining room under that cap.

## Questions for the analyst

1. How are `rewards rate` and `multiplier` set, and who can change them?
2. How does sAERO collateral differ from discrete veNFT collateral?
3. What happens to voting rights while collateral is locked in the Portfolio Account?
4. How do origination fees, lender premium, and gas change the net repayment?
5. What partial-withdrawal rule applies while debt remains?
6. How does the 80% utilisation cap protect lenders?
7. How does this product differ from Aurove ID20 `LoanBook` credit classification?
8. Which risks would a clean-room Aurove lending design have to specify (oracle or rate risk, reward shortfall, keeper failure, utilisation)?

## Output expected

A loan-lifecycle note, the sizing formula with definitions, and a list of risks for the Security Engineer. No contract source.

## Related reading

- [`portfolio-accounts.md`](portfolio-accounts.md)
- [`relayer.md`](relayer.md)
- [`docs/architecture/id20.md`](../../architecture/id20.md)
- [`docs/security/threat-model.md`](../../security/threat-model.md)
