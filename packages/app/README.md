# `@aurove/base-app` (placeholder)

This package will hold the Base-extension application **after** architecture ADRs are approved.

Until then it stays empty of implementation. The existing public Aurove dApp remains in [`aurove/dapp`](https://github.com/aurove/dapp).

## Future role

- User interface for the chosen Base flows (bridge, native Base Aurove, or hybrid).
- Stack alignment with the current dApp where sensible: Next.js, wagmi, viem, RainbowKit.
- Clear separation of testnet and mainnet, and of Mezo-custodied versus Base-native assets.

## Blocked on

- SDK and contract packages
- [`docs/architecture/target-architecture.md`](../../docs/architecture/target-architecture.md)
- [`docs/adr/0001-monorepo-layout.md`](../../docs/adr/0001-monorepo-layout.md)
