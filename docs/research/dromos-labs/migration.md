# Study guide: Aerodrome migration and multi-chain footprint

**Owner:** Aero MetaDEX Researcher  
**Upstream:** [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public) — `V3/src/migration/`  
**Licence:** Dromos Restricted Use License 1.0. Study only. Do not copy source into this repository.

## Purpose

On 22 October 2026 Aero replaced Aerodrome on Base. Aurove’s Base work must target post-migration Aero, not legacy Aerodrome contracts. MetaDEX also publishes a multi-chain deployment footprint beyond Base.

## Components to study

| Component | Public location | Study focus |
| --- | --- | --- |
| `AerodromeMigration` | `V3/src/migration/AerodromeMigration.sol` | Aerodrome v2 → Aero / MetaDEX v3 on Base |
| `Migration` | `V3/src/migration/Migration.sol` | Shared migration behaviour |
| `VelodromeMigration` | `V3/src/migration/VelodromeMigration.sol` | Parallel Velodrome path (Optimism lineage) |
| Deployment addresses | `deployment-addresses/` | Per-chain published addresses |
| Slipstream LP migrator | Slipstream `contracts/periphery/LpMigrator.sol` | LP position migration |

## Seed facts

- iaeroProtocol publicly records that its veAERO position was converted 1:1 into a permanent Aero stake on the Aero voting escrow at `0xBF7977E1521e9a3032bf7243Ee4712f311f13915`.
- Legacy Aerodrome AERO and new Aero AERO are different tokens. Always check the address.
- iaeroProtocol states that old Aerodrome pools were drained and should not be used.
- Horizon’s Wave 2 work used Aero Slipstream on Base Sepolia; mainnet Horizon is not deployed. Testnet and mainnet Aero addresses must not be mixed.

## Multi-chain footprint to verify

Public Dromos configuration and iaeroProtocol voting notes together point at a footprint that includes at least:

| Chain | Why it appears |
| --- | --- |
| Base | Aero home chain; Aurove’s primary target |
| Ethereum | MetaDEX / Aero leaf or related deployment |
| Optimism | MetaDEX / Velodrome lineage |
| Arbitrum | MetaDEX leaf |
| Ink | MetaDEX leaf |
| Robinhood | MetaDEX leaf |
| Arc | Listed in MetaDEX Foundry RPC endpoints |

iaeroProtocol’s live keeper voting also includes **Elysium**, which is an application-level voting destination rather than a chain named in the user’s original Dromos footprint list. Record both lists and do not collapse them.

Celo also appears in MetaDEX Foundry RPC configuration. Confirm whether it is a live Aero deployment before treating it as in-scope.

## Questions for the researcher

1. What does `AerodromeMigration` convert (tokens, locks, LP, gauges)?
2. Which Aerodrome contracts are retired on Base?
3. How should Aurove documentation refer to pre- and post-migration addresses?
4. Which chains have a `LeafVoter` and Slipstream deployment?
5. Does Horizon’s Base Sepolia Aero stack match current mainnet Aero interfaces?
6. What migration risks remain for users who still hold legacy Aerodrome positions?

## Output expected

A migration timeline, a retired-versus-live address policy, and a chain footprint table with SHAs. No source excerpts.

## Related reading

- [`README.md`](README.md)
- [`voters-crosschain.md`](voters-crosschain.md)
- [`docs/research/iaero/README.md`](../iaero/README.md)
- [`docs/architecture/horizon-and-bridge.md`](../../architecture/horizon-and-bridge.md)
