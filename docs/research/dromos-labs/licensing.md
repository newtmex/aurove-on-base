# Dromos Restricted Use License 1.0 — project policy

**Owner:** Aero MetaDEX Researcher, with enforcement by the Aurove Monorepo Steward and Aurove Security Engineer.

## Scope

This policy covers:

- [`dromos-labs/metadex-public`](https://github.com/dromos-labs/metadex-public)
- [`dromos-labs/metadex-slipstream-public`](https://github.com/dromos-labs/metadex-slipstream-public)

Public READMEs state that new protocol files use the Dromos Restricted Use License 1.0 (`LicenseRef-Dromos-Restricted-Use-1.0`). That licence does **not** allow production use. Each version is described as converting to GPL-2.0-or-later five years after first public distribution. Interfaces may be MIT unless they inherit GPL. Inherited files keep their original licence. The SPDX header on each file controls for that file.

This page is an Aurove project policy, not a substitute for the upstream licence text. Read the upstream `LICENSE`, `NOTICE`, and `VERSIONS` files when studying a SHA.

## What the restriction means for Aurove

The public licence text states, among other limits:

- no production use of the software, any portion of it, or derivative works;
- no use of the software or a derivative to provide a product or service that substitutes for the software or offers substantially similar functionality.

Aurove’s Base extension is intended as a production protocol. Therefore Dromos source **cannot** be copied, adapted, vendored, or deployed as Aurove code.

## Clean-room rules

1. Study public repositories read-only. Never clone them into this tree.
2. Never copy, paste, or vendor Dromos source, tests, scripts, or generated artefacts.
3. Write study notes in original prose. Do not reconstruct contracts from memory of the source.
4. Record the upstream URL and commit SHA in [`references/README.md`](../../../references/README.md).
5. If a clean-room implementation is later approved, it must be specified from Aurove requirements and public interface behaviour, then written without Dromos source at hand.
6. Do not treat a future GPL conversion date as permission to use today’s restricted files in production.
7. BUSL-1.1 on `40-Acres/ace` is a separate restriction; see [`docs/research/40-acres/ace.md`](../40-acres/ace.md).

## Allowed

- Reading public READMEs, licence files, audit PDFs, and deployment-address lists.
- Recording contract names, published addresses, and high-level behaviour in study guides.
- Designing Aurove interfaces that interoperate with deployed Aero contracts as an external user or integrator, subject to Aero’s own terms and a later legal review.

## Forbidden

- Adding Dromos repositories as git submodules of this monorepo.
- Checking Dromos source into `packages/` or `docs/`.
- Asking a code-generation bot to “port” or “rewrite” a Dromos file line by line.
- Shipping a Base deployment that includes Dromos Restricted Use bytecode compiled from copied source.

## Related reading

- [`README.md`](README.md)
- [`docs/adr/0002-upstream-references-no-clone.md`](../../adr/0002-upstream-references-no-clone.md)
- [`AGENTS.md`](../../../AGENTS.md)
