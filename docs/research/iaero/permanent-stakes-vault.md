# Study guide: permanent stakes and AeroStakeVault

**Owner:** Aurove Staking & Lending Analyst  
**Primary public source:** [`iaeroProtocol/iaero`](https://github.com/iaeroProtocol/iaero) documentation

## Purpose

Understand how iaeroProtocol holds permanent Aero stakes, how deposits mint iAERO, and how that custody model compares with Aurove’s `VeNftManager`.

## Seed facts from public iaero documentation

Verify against the pinned documentation SHA.

- `AeroStakeVault` holds iAERO’s Aero stakes and allows them to be voted only inside limits set by the protocol Safe.
- Deposits go through `AeroStakeDeposit v2`, which accepts AERO or an existing Aero stake, sends the stake into the vault, and mints iAERO and LIQ.
- Deposit minting follows a **one-way** rule: **95%** of the AERO as iAERO to the depositor, **5%** as iAERO to the treasury, plus a LIQ bonus.
- iAERO cannot be redeemed for AERO.
- As of 18 December 2026, public docs state that the vault held 13 permanent stakes totalling 4,869,807.83 AERO, including main stake #1584.
- The keeper can vote and claim rewards to fixed addresses. The keeper cannot move a stake, change a setting, or raise a limit.
- The Safe can withdraw a stake from the vault. Public docs also describe a delayed recovery path for a lost Safe.
- The vault is documented as having no upgrade path and no generic call function.

## Questions for the analyst

1. What exactly becomes permanent on deposit: new AERO locks, existing stakes, or both?
2. How does one-way liquidity change user risk compared with Aurove redemption?
3. Which vault roles exist (Safe, keeper, depositor), and what can each role never do?
4. How are reward recipients fixed per chain?
5. What happens if the Safe withdraws a stake?
6. Which of these controls are product choices Aurove might study, and which would conflict with Aurove’s redeemable tranche model?

## Comparison with Aurove `VeNftManager`

| Topic | Aurove `VeNftManager` (Mezo) | iaero `AeroStakeVault` (Base) |
| --- | --- | --- |
| Underlying | Mezo managed veNFT aggregation | Permanent Aero `sAERO` stakes |
| User claim | Redeemable ERC-1155 tranche / ID20, subject to Mezo withdrawal rules | Liquid iAERO; no protocol redemption |
| Voting | Allow-listed maintainers and voters on the manager | Automated keeper inside Safe limits |
| Upgrade model | Beacon proxy owned through Ledger | Public docs: no vault upgrade path |
| Fee | Aurove protocol fee on rebase funding | 5% deposit fee in iAERO |

Keep this comparison high-level. Do not paste private Aurove source.

## Output expected

A vault role table, a deposit-flow note, and a Cartographer-ready comparison with `VeNftManager`. Feed open questions to the Base Architect.

## Related reading

- [`keeper-voting.md`](keeper-voting.md)
- [`rewards.md`](rewards.md)
- [`docs/architecture/aurove-core.md`](../../architecture/aurove-core.md)
- [`docs/research/dromos-labs/voting-escrow-saero.md`](../dromos-labs/voting-escrow-saero.md)
