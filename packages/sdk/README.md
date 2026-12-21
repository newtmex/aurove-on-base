# `@aurove/base-sdk` (placeholder)

This package will hold the TypeScript SDK for the Base extension **after** architecture ADRs are approved.

Until then it stays empty of implementation.

## Future role

- Typed clients for approved Base contracts, Horizon bridge flows, and Aero pool interactions.
- Shared ABIs and address books generated from this monorepo’s own deployments, not from vendored upstream trees.
- Aurove conventions: pnpm, viem-friendly TypeScript, no secrets in source.

## Blocked on

- Contract interfaces from `packages/contracts`
- [`docs/architecture/target-architecture.md`](../../docs/architecture/target-architecture.md)
- [`docs/adr/0001-monorepo-layout.md`](../../docs/adr/0001-monorepo-layout.md)
