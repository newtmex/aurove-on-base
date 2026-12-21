# ADR 0003: SaeroVoteVault — ledger-only sAERO custody

## Status

Accepted (user-directed first Base contract)

## Context

Aurove on Mezo keeps managed veNFT custody behind a **ledger**-gated manager (`VeNftManager`): deposit and withdraw paths are not open to arbitrary EOAs, while vote maintainers may forward votes through allow-listed voters.

On Base, Aero represents staked AERO as **sAERO** ERC-721 positions on VotingEscrow. Extending Aurove-style voting on Base needs a custodial vault that can hold those NFTs and call the root `Voter.allocate` surface without vendoring Dromos Restricted Use source.

Architecture options A/B/C in [`target-architecture.md`](../architecture/target-architecture.md) remain open for the full product. This ADR records the first concrete contracts package choice for custody and vote forwarding only.

## Decision

1. Ship `SaeroVoteVault` in `packages/contracts` (`newtmex/aurove-on-base-contracts`).
2. Custody model: **ledger-only** `deposit` / `withdraw` of sAERO NFTs (plus `onERC721Received` only when the ledger is operator or previous owner).
3. Voting model: owner-managed **vote maintainer** allow-list; maintainers call vault `allocate`, which forwards to Aero root `Voter.allocate` while the vault owns the NFT.
4. No fungible share token, no reward harvest, and no Hyperlane-funded multi-chain allocate in v1.
5. Integrate via clean-room vendor interfaces and published Base addresses; never vendor Dromos or ACE BUSL source.

## Consequences

- Product contracts exist under `packages/contracts` ahead of a full Option A/B/C ADR; scope stays narrow (custody + allocate).
- A future Base `Ledger` (or equivalent) can be wired as the vault `ledger` without changing the NFT custody rule.
- Fork tests against Base mainnet gate the allocate ABI shape (`0xf02e634e` nested gauge dispatches).

## Licence / security impact

- Public repository remains free of Dromos Restricted Use and ACE BUSL-1.1 source.
- Vote maintainers can redirect emissions for vault-held stakes; keep the allow-list tight and prefer a Safe or similar for `owner` / `ledger` in production.

## References

- [`packages/contracts/README.md`](../../packages/contracts/README.md)
- [`docs/research/iaero/permanent-stakes-vault.md`](../research/iaero/permanent-stakes-vault.md)
- [`docs/research/dromos-labs/voting-escrow-saero.md`](../research/dromos-labs/voting-escrow-saero.md)
- app.aero.xyz/docs/security (VotingEscrow / Voter addresses)
