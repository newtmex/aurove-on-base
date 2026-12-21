# Study guide: voters and cross-chain orchestration

**Owner:** Aero MetaDEX Researcher  
**Upstream:** [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public)  
**Licence:** Dromos Restricted Use License 1.0. Study only. Do not copy source into this repository.

## Purpose

Aero voting is multi-chain. A single stake can allocate weight across chains. MetaDEX splits that responsibility between a root `Voter` and a per-chain `LeafVoter`, with Hyperlane message orchestrators carrying instructions between root and leaf.

Aurove on Mezo currently couples to Mezo voter interfaces. A Base extension that votes, claims bribes, or harvests gauge rewards must understand this root / leaf split before any adapter is designed.

## Components to study

| Component | Public location | Study focus |
| --- | --- | --- |
| Root `Voter` | `V3/src/voter/Voter.sol` | Allocation, chain selection, root-side accounting |
| `LeafVoter` | `V3/src/voter/LeafVoter.sol` | Per-chain gauge votes, local reward claims |
| Root message orchestrator | `V3/src/bridge/RootMessageOrchestrator.sol` | Outbound / inbound root messaging |
| Leaf message orchestrator | `V3/src/bridge/LeafMessageOrchestrator.sol` | Per-chain message handling |
| Hyperlane adapters | `V3/src/bridge/hyperlane/` | Transport assumptions and trust |

Also note `MessageOrchestrator.sol` and `RootLocalAdapter.sol` as supporting pieces. Read public NatSpec and deployment-address files; do not vendor the contracts.

## Seed facts

- iaeroProtocol publicly votes a permanent Aero stake across seven chains: Base, Ethereum, Optimism, Arbitrum, Robinhood, Ink, and Elysium. That is an application of Aero’s multi-chain voting, not an Aurove design.
- Dromos `foundry.toml` lists RPC endpoints for Arbitrum, Base, Celo, Optimism, Ethereum, Arc, Ink, and Robinhood. Deployment footprint is wider than Base alone; see [`migration.md`](migration.md).
- Horizon today does **not** vote. It only places bridged vault shares in Slipstream pools on Base Sepolia.

## Questions for the researcher

1. Which actions happen only on the root chain, and which happen on a leaf?
2. How is voting weight reserved or released when a cross-chain message is in flight?
3. What happens if a Hyperlane message is delayed, replayed, or delivered to the wrong leaf?
4. How are leaf rewards claimed, and where do they land?
5. How does this differ from Mezo’s voter model used by Aurove `VeNftManager`?
6. If Aurove votes from Base, which messages would a clean-room keeper or manager need to send?
7. What rate limits, allow-lists, or governance delays protect orchestrator configuration?

## Output expected

A root / leaf sequence diagram in prose or Mermaid, a trust-boundary list for Hyperlane, and a Mezo-versus-Aero voter comparison. No source excerpts. Hand security findings to the Aurove Security Engineer for [`docs/security/threat-model.md`](../../security/threat-model.md).

## Related reading

- [`voting-escrow-saero.md`](voting-escrow-saero.md)
- [`docs/research/iaero/keeper-voting.md`](../iaero/keeper-voting.md)
- [`docs/architecture/aurove-core.md`](../../architecture/aurove-core.md)
