# Xbox GDK Public Knowledge

Independent, community-maintained research index for publicly documented Xbox GDK, Win32 and DirectX contracts. Not affiliated with Microsoft. This repository is not an SDK, emulator, game dump or implementation of confidential console interfaces.

## Snapshot — 2026-12-01

- 353 selected system-reference entries indexed; 335 acquired, hash-verified and semantically reviewed in the local research ledger (94.90% of this specific inventory).
- 18 references identified but exact documentation not acquired. No private or authorization-required articles are redistributed.
- 11 public repository trees inventoried (33,538 blob entries); 372 selected sources recorded in the baseline manifest. Counts do not imply exhaustive source review.
- Xbox-native runtime validation: NOT TESTED. Global knowledge/functional compatibility scores: UNSCORED. PC tests are independent reference fixtures, not Xbox equivalence or game compatibility proof.

## Research update — 2026-12-02

- All 18 outstanding references have supplemental public corroboration classifications; no exact article or native Xbox promotion.
- 5,577 approved PC experimental checks in the cumulative DirectStorage/GACL research ledger, with one unexpected initial negative-path result and 60 diagnostic observations tracked separately.
- New findings include BC7 Split, byte-exact texture consumption, independent queue ordering, descriptor retirement and trusted compressed-payload integrity admission.
- Rounds 6–10 added 312 approved groups: immutable admission, bounded generation retention, multi-consumer lifetime, packed placed heaps and selective reuse under fragmentation.
- Rounds 11–14 added 480 approved groups/checks: texture shapes, cubemap publication, progressive mip/slice views and BC7 streaming.
- Supplementary PC allocation/lifetime evidence: 768/768 final GPU readback checks, 2,304/2,304 CPU ownership comparisons and 8,960/8,960 adaptive membership checks; not added to the 5,577 DirectStorage/GACL ledger.
- New supplementary native PC evidence: dynamic UAV compute slots, descriptor-change counterexamples, parallel state recording, differential upload and packed scratch provisioning. CPU and Windows ownership/fault models remain separate from the 5,577 DirectStorage/GACL groups.
- [PC compute, transfer and ownership validation — 2026-12-02](research/pc-compute-transfer-ownership-20261202.md)
- [PC resource allocation and lifetime supplement](research/pc-resource-allocation-lifetime-supplement.md)
- [PC DirectStorage/GACL rounds 11–14](research/pc-directstorage-gacl-rounds-11-14.md)
- [Win32 write-watch validation and warm-cache counterexample](research/win32-write-watch-reservation-validation.md) (separate CPU evidence; not included in the GPU/storage ledger).
- [PC DirectStorage/GACL rounds 6–10](research/pc-directstorage-gacl-rounds-6-10.md)
- [PC DirectStorage/GACL validation report](research/pc-directstorage-gacl-validation-20261201.md)
- [Documentary corroboration and hardware validation policy](research/documentary-corroboration-20261201.md)

## Experimental track — remaining 5.10%

| Metric | Coverage |
|---|---:|
| Outstanding documentary references | 18/353 (5.10%) |
| Public corroboration classification | 18/18 (100%) |
| Related PC hardware validation (partial) | 2/18 (11.11%) |
| Exact Xbox gap contracts fully validated | 0/18 (0%) |
| Cumulative approved experimental checks | 5,577 |

The two partially tested references are `DSTORAGE_REQUEST_OPTIONS` and `DSTORAGE_SWIZZLE_MODE`. The remaining 16 await targeted hardware validation. These tests do not increase the official documentary score of 94.90% or certify proprietary Xbox semantics.

[Experimental execution ledger for the remaining 5.10%](research/experimental-gap-coverage-5-1-percent.md)

## Files

- `system-reference.csv`: reference identifiers, public URLs, acquisition/review state, source hashes and research summaries for acquired public articles only.
- `family-coverage.csv`: frozen reference coverage by API family.
- `public-source-manifest.csv`: publicly accessible upstream source URLs, pinned revisions and hashes; upstream source files are not redistributed.
- `documentary-gaps.md`: outstanding reference entries and evidence requirements.
- `source-inventory.json`: public repository tree inventory and pinned revisions.

## Evidence policy

Distinguish a public specification, author interpretation, isolated PC tests and native console validation. A hash records the acquired source version; it does not prove a contract is fully correct. Treat reference counts as scoped coverage, not universal GDK completeness. In particular, do not infer Xbox-specific tiling, swizzle or BCPack algorithms from PC DirectStorage or D3D12. Record ambiguities rather than inventing missing semantics.

## Public upstream references

- [Microsoft GDK](https://github.com/microsoft/GDK)
- [Xbox GDK Samples](https://github.com/microsoft/Xbox-GDK-Samples)
- [Microsoft Learn GDK system reference](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/gc-reference-system-toc)
- [DirectX specifications](https://github.com/microsoft/DirectX-Specs)
- [DirectX Graphics Samples](https://github.com/microsoft/DirectX-Graphics-Samples)
- [DirectStorage](https://github.com/microsoft/DirectStorage)
- [DirectXTex](https://github.com/microsoft/DirectXTex)
- [DirectX Shader Compiler](https://github.com/microsoft/DirectXShaderCompiler)

All upstream material remains subject to its respective license and copyright. This export contains indexes and original research summaries, not mirrored SDK files or third-party source code. No blanket license is asserted over upstream materials. Contributions must use publicly accessible, properly attributable sources and must not contain restricted documentation, secrets, proprietary binaries or unpublished game data.
