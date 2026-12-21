# ADR 0002: Upstream references, no clones, no restricted vendoring

## Status

Accepted

## Context

The Base extension depends on understanding Aurove’s own repositories and three external systems: Dromos-Labs Aero / MetaDEX, iaeroProtocol, and 40-Acres. Two of those external systems carry licences that forbid or tightly restrict production use:

- Dromos Restricted Use License 1.0 on `metadex-public` and `metadex-slipstream-public`;
- BUSL-1.1 on `40-Acres/ace`.

Cloning those trees into this public monorepo would create vendoring risk, licence risk, and review noise. Copying private Aurove source would also leak internals.

## Decision

1. Study upstream repositories **read-only**.
2. **Never clone** upstream repositories into this repository, including as submodules.
3. Record upstream URLs and pinned commit SHAs in [`references/README.md`](../../references/README.md).
4. **Never copy, paste, or vendor** code under the Dromos Restricted Use License 1.0 or BUSL-1.1.
5. Write all guides as clean-room documentation and study notes.
6. Keep `aurove/core` and `aurove/id20` notes high-level because this monorepo is public.

Local checkouts used for reading must live outside this tree and must not be committed.

## Consequences

- Researchers cite SHAs rather than “latest main”.
- Pull requests that add upstream source, even “for convenience”, must be rejected.
- Clean-room implementation, if later approved, starts from Aurove requirements and public interface behaviour.
- The Monorepo Steward checks new pull requests for accidental vendoring.

## Licence / security impact

- This ADR is the operational control for the licence rules in [`docs/research/dromos-labs/licensing.md`](../research/dromos-labs/licensing.md) and [`docs/research/40-acres/ace.md`](../research/40-acres/ace.md).
- SHA pinning makes later audits and study notes reproducible.
- The no-clone rule also reduces the chance of committing upstream `.env` examples or keys.

## References

- [`AGENTS.md`](../../AGENTS.md)
- [`0001-monorepo-layout.md`](0001-monorepo-layout.md)
- [`references/README.md`](../../references/README.md)
