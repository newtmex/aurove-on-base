# ADR 0000: Template

Copy this file to `docs/adr/NNNN-short-title.md`. Use the next unused number. Do not rewrite accepted ADRs; supersede them with a new record.

## Status

Proposed | Accepted | Superseded | Rejected

## Context

What problem or decision is in front of the project? Which repositories, chains, and constraints apply? Link the research notes that inform the decision.

## Decision

State the choice in one or two paragraphs. If options were compared, name the chosen option and the rejected alternatives.

## Consequences

What becomes easier, harder, or newly required? Include follow-up work for Cartographer, researchers, architect, security, and steward.

## Licence / security impact

- Does the decision require reading Dromos Restricted Use or ACE BUSL-1.1 code? If so, restate the no-copy rule.
- Does the decision change trust boundaries (bridge, Aero interfaces, keepers, zaps, lending)?
- Does the decision risk publishing private `aurove/core` or `aurove/id20` detail?
- Which invariants in [`docs/security/invariants.md`](../security/invariants.md) must be added or updated?

## References

- Related ADRs
- Research notes
- Upstream SHAs from [`references/README.md`](../../references/README.md)
