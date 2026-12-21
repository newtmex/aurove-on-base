# Study guide: Relay (PT / YT)

**Owner:** Aero MetaDEX Researcher  
**Upstream:** [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public) — `V3/src/relay/`  
**Licence:** Dromos Restricted Use License 1.0. Study only. Do not copy source into this repository.

## Purpose

Relay pools `sAERO` voting weight and splits a depositor’s claim into:

- a **principal token (PT)** representing the withdraw right; and
- a **yield token (YT)** representing the reward accumulator.

This is not the same product as 40-Acres Relayer accounts, and it is not the same as Aurove ID20 wrapping. The Base Architect must keep those three ideas separate.

## Components to study

| Component | Public location | Study focus |
| --- | --- | --- |
| Relay base and factory | `RelayBase.sol`, `RelayFactory.sol`, `RelayFactoryRegistry.sol` | How a Relay is created and which tier it uses |
| `MaxiRelay` | `MaxiRelay.sol` | Maxi tier behaviour |
| `ProtocolRelay` | `ProtocolRelay.sol` | Protocol tier behaviour, including allow-list style controls |
| Entry points | `V3/src/relay/entrypoints/` | Deposit, withdraw, and reward routing |
| `Compounder` | `entrypoints/Compounder.sol` | Compounding path |
| `SingleConverter` | `entrypoints/SingleConverter.sol` | Single-asset conversion path |
| `MultiConverter` | `entrypoints/MultiConverter.sol` | Multi-asset conversion path |
| Tokens | `RelayToken.sol`, `RelayTokenVotes.sol` | PT / YT transfer and vote hooks |
| Leaf helpers | `V3/src/relay/leaf/` | Cross-chain Relay behaviour |

Public `audit.md` in `metadex-public` records accepted Relay behaviours (deposit queues, allow lists, reward settlement, lock extension). Read that file as a published note; do not copy surrounding source.

## Questions for the researcher

1. What does a depositor receive, and what can they transfer?
2. How do PT withdraw rights differ from YT reward rights?
3. How do `MaxiRelay` and `ProtocolRelay` differ in transferability, allow lists, and governance?
4. Who votes the pooled `sAERO`, and how is a governor or adapter constrained?
5. How do `Compounder`, `SingleConverter`, and `MultiConverter` change reward routing?
6. What happens to deposits and rewards when a Relay is closed?
7. Could Aurove use Relay as a liquidity or voting wrapper, or should Aurove keep its own tranche / ID20 model?
8. Which Relay behaviours would be unsafe to imitate without a clean-room specification?

## Comparison prompts

| Product | Backing | Liquid claim | Rewards |
| --- | --- | --- | --- |
| Aurove ID20 | Ledger ERC-1155 tranche | 1:1 ERC-20 | Gauge harvest in ID20 |
| iaero iAERO | Permanent Aero stakes in `AeroStakeVault` | Liquid iAERO; deposits are one-way | Weekly USDC to stakers |
| Aero Relay | Pooled `sAERO` | PT + YT | YT reward accumulator |
| 40-Acres Relayer | Voting-escrow / sAERO collateral, no loan | Account, not a fungible wrapper | Strategy-routed rewards |

## Output expected

A clean-room PT/YT explanation, a Maxi versus Protocol comparison, and a recommendation prompt for the Base Architect. No Solidity excerpts.

## Related reading

- [`voting-escrow-saero.md`](voting-escrow-saero.md)
- [`docs/research/comparison-matrix.md`](../comparison-matrix.md)
- [`docs/project/glossary.md`](../../project/glossary.md)
