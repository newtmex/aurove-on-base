# Upstream references

**Owner:** Aurove Monorepo Steward

This table records upstream repositories studied for the Aurove on Base project. **Do not clone these repositories into this tree.** Study them read-only and pin the commit SHA you actually read.

Observed default-branch HEADs below were recorded on **21 December 2026** as bootstrap pins. Re-verify and update the SHA when a study pass uses a newer commit. Leave a note in the SHA column if a repository cannot be read.

| Repository | URL | Visibility | Licence (as observed) | Pinned commit SHA | Notes |
| --- | --- | --- | --- | --- | --- |
| `aurove/core` | https://github.com/aurove/core | Private | Undeclared on GitHub | `cc11b38388b2fb2eb498b655fcf3a8bfbdf92f2a` | High-level notes only in this public monorepo |
| `aurove/id20` | https://github.com/aurove/id20 | Private | Undeclared on GitHub | `a69b21ea653e2c8fa592fa197762a3907d143007` | High-level notes only in this public monorepo |
| `aurove/horizon` | https://github.com/aurove/horizon | Public | MIT | `72f8d51efa28e60835029d4e3679f9aaadfd9543` | Mezo → Base Sepolia testnet path |
| `aurove/dapp` | https://github.com/aurove/dapp | Public | Undeclared on GitHub | `c5f086723af80cce4b5222395744e01a9fa19277` | Next.js 16 application |
| `dromos-labs/metadex-public` | https://github.com/dromos-labs/metadex-public | Public | Dromos Restricted Use License 1.0 (file SPDX controls) | `2ce1816b20948c26a2eec52419c9eccac3857136` | Study only; never vendor |
| `dromos-labs/metadex-slipstream-public` | https://github.com/dromos-labs/metadex-slipstream-public | Public | Dromos Restricted Use License 1.0 (file SPDX controls) | `f99f2095918cab69eafeffa2c3d0a8762de737b7` | Study only; never vendor |
| `iaeroProtocol/iaero` | https://github.com/iaeroProtocol/iaero | Public | Undeclared on GitHub | `32fd6452190d20cd21b0c5547e12008cc616cae5` | Documentation root |
| `iaeroProtocol/PerpBond` | https://github.com/iaeroProtocol/PerpBond | Public | Undeclared on GitHub | `79f6105ecfbd72b5ed73341a0c7444f248971a96` | Perpetual bond reference |
| `40-Acres/loan-contracts` | https://github.com/40-Acres/loan-contracts | Public | Undeclared on GitHub | `ee101df5fb6072ff7733714f2b0e802bd71a8cb4` | Do not vendor |
| `40-Acres/docs` | https://github.com/40-Acres/docs | Public | MIT | `ee66fe881a6c1a93bbbd0da50eae355bea8137cf` | Public product documentation |
| `40-Acres/ace` | https://github.com/40-Acres/ace | Public | BUSL-1.1 | `11b7c60e32bf69ad9cf65466640a806a008e794a` | Study only; never vendor |

## Aero Base mainnet anchors (studied 21 December 2026)

Public addresses from [Aero Security docs](https://app.aero.xyz/docs/security). Re-verify before production use. Clean-room ABI only — do not vendor Dromos source.

| Contract | Address | Notes |
| --- | --- | --- |
| AERO token | `0x3f5bF3EdAc59d650D8fDf9657a71F2f904A3a4Ee` | Post-merger token |
| VotingEscrow (sAERO) | `0xBF7977E1521e9a3032bf7243Ee4712f311f13915` | ERC-721 stakes |
| Voter (root) | `0x49d7d4f17Ec56Ef8fA04E464AF5D1A4942CC31e6` | `allocate` selector `0xf02e634e` |
| LeafVoter | `0x382409fad8503FbCdbB27A4211551fa03e884078` | Shared leaf address |

`VeNftManager` and `Vault` live in `packages/contracts` (submodule `newtmex/aurove-on-base-contracts`). See [`docs/adr/0003-saero-vote-vault.md`](../docs/adr/0003-saero-vote-vault.md).

## Additional iaeroProtocol repositories

Record SHAs here when these are studied:

| Repository | URL | Pinned commit SHA |
| --- | --- | --- |
| `iaeroProtocol/iaero-frontend` | https://github.com/iaeroProtocol/iaero-frontend | |
| `iaeroProtocol/iaero-sweeper` | https://github.com/iaeroProtocol/iaero-sweeper | |
| `iaeroProtocol/ChainProcessingBot` | https://github.com/iaeroProtocol/ChainProcessingBot | |

## Pinning rules

1. Use the full 40-character commit SHA.
2. Update this table in the same pull request as the study notes that depend on the new SHA.
3. If a file’s SPDX header differs from the repository licence, follow the file header and still do not copy restricted files.
4. Never commit upstream source, even in `references/`.

## Related reading

- [`docs/adr/0002-upstream-references-no-clone.md`](../docs/adr/0002-upstream-references-no-clone.md)
- [`AGENTS.md`](../AGENTS.md)
