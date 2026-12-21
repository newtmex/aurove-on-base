# Aurove core — high-level architecture

**Owner:** Aurove Protocol Cartographer  
**Source repository:** `aurove/core` (private)  
**Public rule:** keep this page architectural. Do not paste private source, storage layouts, secrets, or environment values.

## Purpose

`aurove/core` is the liquid tranching and reward-distribution layer on Mezo voting-escrow positions. Users deposit ERC-20 assets or existing veNFTs and receive fungible ERC-1155 tranche shares. Those shares are backed by vault-custodied inventory inside a Mezo managed position. Shares can transfer, become reward-eligible at the next weekly boundary, and can be redeemed for underlying inventory when Mezo permits the required managed withdrawal.

The ID20 wrapper and gauge layer sits on top of these primitives; see [`id20.md`](id20.md).

## Principal contracts

| Contract | High-level role |
| --- | --- |
| `Ledger` | ERC-1155 accounting, deposits, redemptions, and fee governance. UUPS. |
| `Vault` | Custodies inventory, deploys per-variant manager and sink, harvests free managed rewards. UUPS. |
| `VeNftManager` | Tracks one managed veNFT aggregation target; governance and rebase claim. |
| `RewardSink` | Holds ERC-1155 reward units for one managed tranche and adapts `InstantRewards` to ledger balance changes. |
| `InstantRewards` | Instant reward index with lazy epoch activation. Newly minted units activate at the next weekly boundary. |
| `AuroveTimelockController` | Thin wrapper around OpenZeppelin `TimelockController` for Safe-driven governance. Minimum delay is 48 hours or longer. |

Tooling: Foundry, Hardhat 2, OpenZeppelin 5.4, pnpm, solc 0.8.28.

## Tranching flow

1. A user deposits an ERC-20 asset or a veNFT through the `Ledger`.
2. The `Vault` takes custody and places the position into the Mezo managed aggregation target tracked by `VeNftManager`.
3. The `Ledger` mints ERC-1155 tranche shares equal to the locked (or received) amount.
4. Newly minted units stay reward-inactive until the next weekly boundary.
5. Redemption burns shares and releases vault inventory when Mezo managed-position rules allow it.

Aurove does not add a separate settlement window of its own. Mezo’s managed-position timing remains authoritative.

## Weekly boundaries

Reward eligibility is epoch-based. Units minted in an epoch remain inactive for that epoch and activate at the boundary into the next epoch. Time passing does not itself create rewards; a reward notification updates the index. This weekly model is a coupling point: Mezo epoch rules and any future Aero weekly cadence must be mapped explicitly rather than assumed identical.

## Rebase reward distribution

At a high level:

1. A rebase claim is made against the Mezo rewards distributor into the managed lock.
2. The vault accounts inventory growth for vault-custodied ids only.
3. The ledger mints that growth as tranche units to the `RewardSink`.
4. The sink takes any protocol fee and notifies the instant reward index.
5. Holders later claim accrued ERC-1155 reward units from the sink.

Foreign deposits into the same managed position do not mint Aurove shares. Only vault-custodied inventory is counted.

## Mezo coupling points to re-map for Base

Core talks to Mezo through interfaces under `contracts/vendor/mezo/interfaces/`. A Base / Aero deployment cannot reuse those interfaces unchanged. The Cartographer should treat the following as re-map candidates:

| Interface file | Coupling |
| --- | --- |
| `IVotingEscrow.sol` | Lock, managed deposit, split / withdraw semantics |
| `IVoter.sol`, `IBaseVoter.sol`, `IBoostVoter.sol`, `INonStakingVoter.sol` | Vote, bribe, and fee claim paths |
| `IRewardsDistributor.sol` | Rebase / distributor claims |
| `IReward.sol`, `IFreeManagedReward.sol` | Gauge and free managed reward harvest |
| `ICLGauge.sol`, `ICLGaugeFactory.sol`, `IFactoryRegistry.sol` | Concentrated-liquidity gauge wiring |

For Aero, the corresponding public study targets are voting escrow (`sAERO`), root / leaf voters, Slipstream gauges, and reward contracts. Those Aero contracts are under the Dromos Restricted Use License 1.0 and must be studied clean-room; see [`docs/research/dromos-labs/`](../research/dromos-labs/README.md).

## Governance timelock

`AuroveTimelockController` assigns proposer, canceller, and executor roles to the configured Safe and leaves default admin on the timelock itself. Ledger ownership transfer to the timelock is an explicit migration, not an automatic deployment side-effect. Any Base extension that keeps upgradeable core contracts needs an equally explicit governance story.

ID20 contracts are immutable; core `Ledger` and `Vault` are UUPS. That split must stay visible in the Base design.

## Checklist for the Protocol Cartographer

- [ ] Confirm the live managed-tranche model versus any unused epoch arguments on deposit entry points.
- [ ] Document weekly-boundary and Mezo managed-withdrawal constraints without publishing private operational runbooks.
- [ ] Produce a Base re-map table from each `contracts/vendor/mezo/interfaces/` file to the Aero / MetaDEX public interface of the same role.
- [ ] Record which core contracts are UUPS, which are beacon proxies, and which authorities can upgrade them.
- [ ] Note test approach at a high level: Forge unit, fork, and invariant tests.
- [ ] Hand the Mezo → Aero coupling table to the Aurove Base Architect and the Aurove Security Engineer.
- [ ] Re-pin `aurove/core` in [`references/README.md`](../../references/README.md) after each study pass.

## Related reading

- [`id20.md`](id20.md)
- [`docs/project/current-state.md`](../project/current-state.md)
- [`docs/security/invariants.md`](../security/invariants.md)
