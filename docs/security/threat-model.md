# Threat model template

**Owner:** Aurove Security Engineer  
**Status:** template. Fill evidence as research lands. Do not treat empty cells as accepted risk.

## System sketch

Aurove today: Mezo custody and rewards, optional Horizon bridge of vault shares to Base Sepolia, minimal Aero CL pools.  
Aurove tomorrow: undecided among Horizon extension, native Base deployment over sAERO, or a hybrid. See [`docs/architecture/target-architecture.md`](../architecture/target-architecture.md).

## Trust boundaries

### 1. Mezo ↔ Base Wormhole NTT

| Item | Prompt |
| --- | --- |
| Assets crossing the boundary | Horizon ERC-4626 vault shares |
| Trusted components | Wormhole guardians / NTT managers, peer configuration, rate limits |
| Failure modes | Forged messages, mis-sealed peers, stuck transfers, decimal / precision errors |
| User impact | Unbacked Base shares, frozen redemptions, loss of bridge inventory |
| Evidence still needed | Mainnet NTT config, return-path tests, monitoring |

### 2. Aero interfaces

| Item | Prompt |
| --- | --- |
| Assets / rights | Pool liquidity, `sAERO` voting power, gauge rewards, bribes |
| Trusted components | Voting escrow, root / leaf voters, Slipstream factory / pool / gauge, reward contracts |
| Failure modes | Interface drift after migration, wrong token address (legacy Aerodrome versus Aero), gauge mis-accounting |
| Licence note | Interoperate with deployed Aero contracts; do not vendor Dromos source |
| Evidence still needed | Post-22 October 2026 address list pinned by SHA and on-chain verification |

### 3. Keeper voting permissions

| Item | Prompt |
| --- | --- |
| Actors | Aurove maintainers today; any future Base keeper |
| Reference | iaero keeper can vote and claim to fixed addresses, and cannot move stakes |
| Failure modes | Compromised keeper key, unbounded vote targets, reward claims to attacker addresses, Safe limit bypass |
| Required controls | On-chain bounds, fixed recipients, simulation, monitoring, key rotation |
| Evidence still needed | Whether Aurove will vote at all on Base |

### 4. Delegatecall zap routers

| Item | Prompt |
| --- | --- |
| Component | `AuroveZapRouter` with `SwapAdapter` and `LiquidityAdapter` |
| Failure modes | Adapter storage collision, unexpected `delegatecall` target, leftover approvals, refund denomination surprises |
| Base impact | A new Base zap must re-validate Aero factory, pool, and position-manager wiring |
| Evidence still needed | Adapter immutability statement and invariant tests |

### 5. Lending and liquidation risk

| Item | Prompt |
| --- | --- |
| Current Aurove | ID20 `LoanBook` credit classification; not a USDC lending market |
| Reference risk | 40-Acres reward shortfall, utilisation, collateral withdrawal rules; ACE default as title transfer |
| Failure modes | If lending is added: under-collateralisation, oracle or rate error, keeper failure, utilisation exhaustion |
| Decision needed | Whether “beyond” lending is in scope at all |

## Additional boundaries

- **Private versus public repositories.** This monorepo is public. Private core / ID20 detail must not cross into published docs.
- **Governance.** Safe + 48-hour timelock on Mezo core; Base governance is undesigned.
- **Frontend.** The dApp can mislead users about testnet versus mainnet, bridged versus native assets, and claimable rewards.

## Out of scope for this seed

- Formal verification of unwritten Base contracts.
- Production incident response runbooks.
- Legal advice on Dromos or BUSL licences beyond the project’s conservative no-vendor rule.

## Related reading

- [`invariants.md`](invariants.md)
- [`audits-index.md`](audits-index.md)
- [`docs/research/dromos-labs/licensing.md`](../research/dromos-labs/licensing.md)
