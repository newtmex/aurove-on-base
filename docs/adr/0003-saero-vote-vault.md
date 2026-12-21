# ADR 0003: VeNftManager + Vault — Mezo-named sAERO custody split

## Status

Accepted (user-directed first Base contracts; Mezo naming; Vault separate from manager)

## Context

Aurove on Mezo keeps managed veNFT vote forwarding behind `VeNftManager` and inventory custody behind `Vault` / `Ledger`. The manager is not Ownable. Deposit and withdraw are not manager duties.

On Base, Aero represents staked AERO as **sAERO** ERC-721 positions on VotingEscrow. The first Base product contracts should follow that Mezo split rather than a single multi-role vault or per-user Portfolio Account.

Architecture options A/B/C in [`target-architecture.md`](../architecture/target-architecture.md) remain open for the full product. This ADR records the manager + vault shape for custody and vote forwarding only.

## Decision

1. Ship `VeNftManager` and `Vault` in `packages/contracts` (`newtmex/aurove-on-base-contracts`), using Mezo names (not `Saero*` prefixes).
2. **`VeNftManager`**: single `mTokenId` — the first sAERO received via `safeTransferFrom` / `onERC721Received` becomes the managed token; a second transfer reverts; raw `transferFrom` does not register. Ledger owner controls vote-maintainer, swap-maintainer, and voter allow-lists, plus `setVault`. Vote maintainers call `allocate(voter, …)` only when `voter` is allow-listed.
3. **`Vault`**: ledger-owner `depositManaged` / `withdrawManaged`. Deposit pulls sAERO and safe-transfers into the manager. Withdraw calls `releaseManagedToVault` then transfers to the recipient. The manager has no public NFT rescue — only the registered Vault may release.
4. No fungible share token, no reward harvest, and no Hyperlane-funded multi-chain allocate in v1.
5. Clean-room vendor interfaces and published Base addresses only; never vendor Dromos or ACE BUSL source.

## Consequences

- Base ACL matches Mezo mentally: `allocate(voter, …)` ≈ Mezo `vote(voter, …)`; Vault owns deposit/withdraw; manager owns vote forwarding.
- Aero has no Mezo MANAGED empty-aggregation type; any sAERO may become `mTokenId` once.
- Fork tests against Base mainnet gate the allocate ABI shape (`0xf02e634e` nested gauge dispatches).

## Licence / security impact

- Public repository remains free of Dromos Restricted Use and ACE BUSL-1.1 source.
- Vote maintainers can redirect emissions for the managed stake; keep allow-lists tight and prefer a Safe-backed ledger in production.

## References

- [`packages/contracts/README.md`](../../packages/contracts/README.md)
- `aurove/core` `VeNftManager` / `Vault` / `IVeNftManager` (private; high-level only)
- [`docs/research/iaero/permanent-stakes-vault.md`](../research/iaero/permanent-stakes-vault.md)
- [`docs/research/dromos-labs/voting-escrow-saero.md`](../research/dromos-labs/voting-escrow-saero.md)
- [`docs/research/dromos-labs/relay.md`](../research/dromos-labs/relay.md) (Autopilot ≈ Relay pooled allocate)
- app.aero.xyz/docs/features/autopilot
