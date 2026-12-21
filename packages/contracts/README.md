# `@aurove/base-contracts` (placeholder)

This package will hold Base-extension smart contracts **after** architecture ADRs are approved.

Until then it stays empty of implementation. Do not add Solidity, Foundry, or Hardhat scaffolding here merely to fill the directory.

## Future role

- Clean-room contracts for the chosen Base option (Horizon extension, native sAERO deployment, or hybrid).
- Aurove conventions: pnpm workspace, Foundry tests, Hardhat deployment, OpenZeppelin where appropriate.
- No vendored Dromos Restricted Use or ACE BUSL-1.1 source.

## Blocked on

- [`docs/architecture/target-architecture.md`](../../docs/architecture/target-architecture.md)
- A decision ADR from [`docs/adr/0000-template.md`](../../docs/adr/0000-template.md)
- Security invariants for the chosen option in [`docs/security/invariants.md`](../../docs/security/invariants.md)

See [`docs/adr/0001-monorepo-layout.md`](../../docs/adr/0001-monorepo-layout.md).
