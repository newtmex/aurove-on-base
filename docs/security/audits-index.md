# Audits index

**Owner:** Aurove Security Engineer

This index lists known Aurove reviews and upstream reference audits. It is not a claim that any system is safe to deploy. Read the original reports. Do not copy audited source into this repository.

## Aurove

| Subject | Record | Notes |
| --- | --- | --- |
| ID20 | Historical report `docs/security/audit/ID20-security-review-2026-08-16.md` in the private `aurove/id20` repository | Describes a pre-remediation streaming gauge. Current ID20 accounting is the instant gauge model. Keep the report private; cite it only as an audit record. |
| Core | No public audit is recorded in this bootstrap | Commission and index a review before any production Base claim. |
| Horizon | Public Horizon notes state the software is experimental and should not be treated as audited or production-ready unless a later assessment is published | Wave 2 testnet only. |
| This monorepo | Documentation bootstrap; no contracts yet | Future `packages/contracts` require their own review. |

## Dromos-Labs / Aero MetaDEX (reference only)

These reports inform study. They do not licence reuse of Dromos code.

### `metadex-slipstream-public`

| Reviewer | Public location |
| --- | --- |
| ABDK | `audits/abdk/audit.pdf` |
| Trail of Bits | `audits/tob/audit.pdf`, `audits/tob/README.md` |

### `metadex-public`

Published reports under `audits/reports` include:

| Report file | Reviewer / series |
| --- | --- |
| `BlackthornPhase1.pdf`, `BlackthornPhase2.pdf`, `BlackthornPhase3.pdf` | Blackthorn |
| `BlackthornRelayPhase1.pdf` | Blackthorn (Relay) |
| `ChainSecurityApplicationLayer.pdf` | ChainSecurity |
| `ChainSecurityApplicationLayerRelay.pdf` | ChainSecurity (Relay) |
| `ChainSecurityApplicationLayerSlipstream.pdf` | ChainSecurity (Slipstream) |
| `ChainSecurityCoordinationLayer.pdf` | ChainSecurity |
| `SherlockContest.pdf` | Sherlock contest |
| `GregoAIScan.pdf` | Grego AI scan |
| `RileyHolterhusSoloAudit.pdf` | Solo audit |

Also read `audit.md` for accepted known behaviours. Pin the repository SHA when citing a report.

## 40-Acres (reference only)

| Subject | Record |
| --- | --- |
| Loan contracts | Four Sherlock audits listed on the public 40-Acres security page |
| ACE | Certora specifications under `verify/` covering the hub, custodian, title NFT, loan math, `AceVault`, and `RunwayHook`; plus a Kani proof. ACE is BUSL-1.1. |

Sherlock report links are published in [`40-Acres/docs` security notes](https://github.com/40-Acres/docs/blob/main/security.mdx). Re-check those links when updating this index.

## iaeroProtocol (reference only)

Public iaero documentation points to vault and voting-manager audit notes for legacy Aerodrome-era contracts. Index specific reports here when the Staking & Lending Analyst studies them. Confirm whether post-migration `AeroStakeVault` has a published review.

## Update rules

1. Add a row only after opening the original report or a stable public index.
2. Record the upstream SHA from [`references/README.md`](../../references/README.md).
3. Note scope, date, and whether findings were remediated, if the report says so.
4. Never paste exploit-ready detail into this public repository.

## Related reading

- [`invariants.md`](invariants.md)
- [`threat-model.md`](threat-model.md)
