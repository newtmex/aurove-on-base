# ADR 0003: SaeroVeNftManager — Mezo-shaped sAERO manager

## Status

Accepted (user-directed first Base contract; refactored to match Mezo `VeNftManager`)

## Context

Aurove on Mezo keeps managed veNFT custody behind `VeNftManager`: one `mTokenId`, ledger-owner allow-lists, vote maintainers forwarding through allow-listed voters. The manager is not Ownable.

On Base, Aero represents staked AERO as **sAERO** ERC-721 positions on VotingEscrow. The first Base product contract should follow that Mezo manager architecture rather than a multi-NFT vault or per-user Portfolio Account.

Architecture options A/B/C in [`target-architecture.md`](../architecture/target-architecture.md) remain open for the full product. This ADR records the manager shape for custody and vote forwarding only.

## Decision

1. Ship `SaeroVeNftManager` in `packages/contracts` (`newtmex/aurove-on-base-contracts`).
2. **Single** `mTokenId`: the first sAERO received via `safeTransferFrom` / `onERC721Received` becomes the managed token; a second transfer reverts; raw `transferFrom` does not register.
3. **Ledger owner** (`IOwner(ledger).owner()`) controls vote-maintainer, swap-maintainer, and voter allow-lists (and may `rescueManagedToken` until a full Vault exists).
4. **Vote maintainers** call `allocate(voter, …)` only when `voter` is allow-listed; the manager forwards to Aero `Voter.allocate` with `mTokenId`.
5. No fungible share token, no reward harvest, and no Hyperlane-funded multi-chain allocate in v1.
6. Clean-room vendor interfaces and published Base addresses only; never vendor Dromos or ACE BUSL source.

## Consequences

- Base manager ACL matches Mezo `VeNftManager` mentally and in call structure (`allocate(voter, …)` ≈ `vote(voter, …)`).
- Aero has no Mezo MANAGED empty-aggregation type; any sAERO may become `mTokenId` once.
- `rescueManagedToken` is an explicit Base addition; Mezo keeps the managed NFT on the manager permanently via Vault/Ledger elsewhere.
- Fork tests against Base mainnet gate the allocate ABI shape (`0xf02e634e` nested gauge dispatches).

## Licence / security impact

- Public repository remains free of Dromos Restricted Use and ACE BUSL-1.1 source.
- Vote maintainers can redirect emissions for the managed stake; keep allow-lists tight and prefer a Safe-backed ledger in production.

## References

- [`packages/contracts/README.md`](../../packages/contracts/README.md)
- `aurove/core` `VeNftManager` / `IVeNftManager` (private; high-level only)
- [`docs/research/iaero/permanent-stakes-vault.md`](../research/iaero/permanent-stakes-vault.md)
- [`docs/research/dromos-labs/voting-escrow-saero.md`](../research/dromos-labs/voting-escrow-saero.md)
- app.aero.xyz/docs/security (VotingEscrow / Voter addresses)
