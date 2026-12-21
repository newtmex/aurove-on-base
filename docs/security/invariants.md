# Invariants inventory

**Owner:** Aurove Security Engineer

This is a seed inventory. Private Aurove repositories must be studied without publishing secrets or source. Expand each item into a testable statement before any Base implementation.

## Existing Aurove core / ID20 invariants

### Upgrade and deployment model

- Core `Ledger` and `Vault` are UUPS proxies.
- `VeNftManager` and `RewardSink` are beacon proxies. Ledger owns the beacons.
- ID20 wrappers, gauges, factory, and zap router are immutable. They have no ID20-level upgrade path.
- A Base design must state, for every new contract, whether it is immutable, UUPS, beacon, or diamond — and who may upgrade it.

### Backing and accounting

- Deposit shares equal the locked or received amount.
- Rebase mints equal observed vault-inventory growth only.
- ID20 wrapper supply must never exceed configured ERC-1155 backing.
- ID20 `LoanBook` aggregates (debt, lent weight, pairwise loans) should remain consistent in a closed account set.
- Gauge reward payouts cannot exceed the accounted reserve.

### Time and eligibility

- Newly minted core units and new gauge reward units activate at the next weekly boundary.
- Rewards are notification-driven; time passing does not itself accrue yield.
- Mezo managed-withdrawal windows remain authoritative for redemption timing.

### Governance

- `AuroveTimelockController` uses a minimum delay of **48 hours** or longer.
- Proposer, canceller, and executor roles sit with the configured Safe.
- Ledger ownership transfer to the timelock is an explicit migration.

### Test approach

Aurove core uses Foundry tests, including unit, fork, and invariant suites. ID20 uses the same general Foundry + Hardhat toolchain. A Base extension should keep invariant tests as a first-class gate, not an afterthought.

## New Base-extension invariants to define

These are **open**. The Security Engineer should draft them with the Base Architect once an option is chosen.

| ID | Invariant to define | Why it matters |
| --- | --- | --- |
| B1 | Bridged Horizon share supply on Base cannot exceed locked canonical supply on Mezo | Wormhole NTT conservation |
| B2 | A Base peer mint or burn is possible only through the authorised NTT manager | Bridge trust boundary |
| B3 | Native Base Aurove shares, if issued, remain fully backed by vault-custodied `sAERO` or equivalent | Prevents unbacked liquid claims |
| B4 | Voting power used on Aero cannot exceed voting power Aurove actually custodies | Keeper / manager safety |
| B5 | Reward harvest cannot pay more than claimed Aero rewards minus documented fees | Solvency of sinks and gauges |
| B6 | Zap router `delegatecall` adapters cannot be replaced after deployment if the router is specified as immutable | Delegatecall trust |
| B7 | Any lending market cannot exceed its utilisation or collateral policy | If “beyond” lending is approved |
| B8 | No Dromos Restricted Use or ACE BUSL bytecode is introduced into Aurove deployments | Licence invariant |
| B9 | Public artefacts contain no private keys, `.env` values, or private-repo source | Privacy invariant |

## Related reading

- [`threat-model.md`](threat-model.md)
- [`audits-index.md`](audits-index.md)
- [`docs/architecture/aurove-core.md`](../architecture/aurove-core.md)
- [`docs/architecture/id20.md`](../architecture/id20.md)
