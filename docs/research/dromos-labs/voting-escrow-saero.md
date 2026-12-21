# Study guide: VotingEscrow and sAERO

**Owner:** Aero MetaDEX Researcher  
**Upstream:** [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public) — `V3/src/core/VotingEscrow.sol`  
**Licence:** Dromos Restricted Use License 1.0. Study only. Do not copy source into this repository.

## Purpose

Aurove’s current inventory is Mezo veNFTs. On Aero, the corresponding primitive is voting escrow represented as **`sAERO`**. Any native Base design, and any Horizon path that later votes or stakes, depends on a correct reading of this contract’s public behaviour.

## Seed facts to verify at the pinned SHA

Confirm each item against the public repository and against live Aero documentation. Record the SHA in [`references/README.md`](../../../references/README.md).

- Aero voting escrow on Base is publicly identified by iaeroProtocol as `0xBF7977E1521e9a3032bf7243Ee4712f311f13915`. Re-verify on-chain before any design note treats that address as current.
- Aero supports **permanent stakes** as well as time-locked positions. iaeroProtocol’s vault holds permanent stakes and states that the protocol does not plan to unlock them.
- Public Aero / MetaDEX materials describe a distinguished **token 0** permanent position. Treat token 0 as a study target: who owns it, whether it can be transferred, and how it participates in voting.
- Delegation, where present, is described in project notes as **permanent-only**. Verify the exact rule from public interfaces and NatSpec without copying implementation code.

## Questions for the researcher

1. How does a user create a decaying lock versus a permanent stake?
2. What changes when a lock is converted to permanent?
3. How is voting power computed for decaying versus permanent positions?
4. What are the transfer, split, merge, and withdraw constraints?
5. How does `sAERO` interact with the root `Voter`?
6. Which behaviours differ from Mezo voting escrow as used by `aurove/core`?
7. What must a clean-room Aurove adapter re-specify without importing Dromos code?

## Comparison prompts

| Topic | Mezo / Aurove today | Aero `sAERO` (to verify) |
| --- | --- | --- |
| Position type | veNFT (veBTC / veMEZO) | `sAERO` voting-escrow NFT |
| Managed aggregation | Aurove `VeNftManager` + Mezo managed deposit | Permanent stakes; Relay pooling is a separate product |
| Weekly / epoch rules | Mezo managed-position windows | Aero vote cooldown and epoch rules |
| Custody | Aurove `Vault` on Mezo | User, Relay, or third-party vault (for example iaero `AeroStakeVault`) |

## Output expected

A clean-room note covering creation, permanence, voting power, transfer limits, and the Mezo differences. No Solidity excerpts. Link findings to [`docs/architecture/target-architecture.md`](../../architecture/target-architecture.md).

## Related reading

- [`voters-crosschain.md`](voters-crosschain.md)
- [`relay.md`](relay.md)
- [`docs/research/iaero/permanent-stakes-vault.md`](../iaero/permanent-stakes-vault.md)
