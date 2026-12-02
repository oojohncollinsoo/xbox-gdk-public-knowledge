# The remaining 5.10%: experimental validation track

Snapshot: 2026-12-01, through completed PC validation round 14.

This track specifically addresses the 18 outstanding references in the frozen 353-entry documentary inventory. It is an independent research program, not an official Xbox GDK release or substitute for restricted documentation.

## Separate denominators

| Metric | Result | Interpretation |
|---|---:|---|
| Exact public articles reviewed | 335/353 (94.90%) | Original documentary coverage |
| Outstanding exact articles | 18/353 (5.10%) | Separate experimental research scope |
| Outstanding references classified using public corroboration | 18/18 (100%) | Identified scope and public analogues, not complete contract validation |
| Gap references with related PC hardware experiments | 2/18 (11.11%) | Partial experimental coverage; not complete equivalence |
| Remaining gap references without recorded targeted hardware validation | 16/18 (88.89%) | Pending |
| Exact Xbox gap contracts fully validated | 0/18 (0%) | Native ABI and behavior remain unverified |

The two partially tested references account for 0.57 percentage points of the original 353-entry inventory, but **must not be added** to the official 94.90% numerator. No probability of correctness or complete equivalence score is assigned.

## Experimental execution ledger

| Reference | Experiment | Result |
|---|---|---|
| DSTORAGE_REQUEST_OPTIONS | Public PC DirectStorage source/destination, codec selection, size, status, ordering, invalid combinations and recovery | PARTIAL_PASS — PC behavior only |
| DSTORAGE_SWIZZLE_MODE | Synthetic reversible GPU conditioning followed by official public PC GACL transform and inverse, BC texture and shader comparisons | PARTIAL_PASS — public PC analogue only |
| XLaunchNewGame | Public lifecycle corroboration | TEST_PENDING |
| XGameUiShowAchievementsAsync | Public UI corroboration | TEST_PENDING |
| XGameUiShowErrorDialogAsync | Public UI corroboration | TEST_PENDING |
| XGameUiShowMessageDialogAsync | Public UI/result corroboration | TEST_PENDING |
| XGameUiShowPlayerPickerAsync | Public selection/result corroboration | TEST_PENDING |
| XGameUiShowPlayerProfileCardAsync | Public UI corroboration | TEST_PENDING |
| XGameUIShowSendGameInviteAsync | Public invite UI corroboration | TEST_PENDING |
| XGameUiShowTextEntryAsync | Public text-entry/result corroboration | TEST_PENDING |
| XPackageIsPackagedProcess | Public package identity corroboration | TEST_PENDING |
| XSystemGetAppSpecificDeviceId | Public identity scope corroboration | TEST_PENDING |
| XSystemGetConsoleId | Public identity scope corroboration | TEST_PENDING |
| XSystemGetXboxLiveSandboxId | Public environment identity corroboration | TEST_PENDING |
| XUserAddOptions | Public user-selection corroboration | TEST_PENDING |
| XUserAddAsync | Public async user/result corroboration | TEST_PENDING |
| XUserFindControllerForUserWithUiAsync | Public device selection corroboration | TEST_PENDING |
| XUserFindControllerForUserWithUiResult | Public device result corroboration | TEST_PENDING |

## Hardware execution and progression

Initial independent validation used NVIDIA RTX 5060 (recorded driver 32.0.16.1742) and D3D12 WARP software reference. Eight fresh certified runs completed with native exit code zero, totaling 72 assertion groups: 32 regression groups and 40 new synthetic GPU permutation cases (20 per adapter). Independent intermediate and final readback comparisons covered 805,248 bytes. These synthetic permutations were not an implementation of Xbox-specific swizzle modes.

Subsequent public PC DirectStorage/GACL experiments expanded the research to 5,577 cumulative approved checks, including those 72 initial checks. The experimental program covered real public GACL encoding and PC runtime decoding, BC formats and texture consumption, queue independence, descriptor generations and integrity admission. One unexpected initial failure-path result and 60 separate diagnostic observations remain recorded. Counts include repeated cases and are not counts of unique Xbox APIs.

Initial fixture source SHA-256: CE9D461DE09D788DC3DA9E7891A27042213BD80DF3650FF9118E5AE332D54CE2. Synthetic permutation log SHA-256: WARP 4E7782DB133F0930EAAAFD0B7A6BAB27519BA8FB100B0B309FAA2D9BDFF2E1B3; RTX 660814EE1BFF2063595F321FFBAE6DB7FF2AFAA8AC678D5136D26F0030DF0EBE. These hashes identify local evidence; raw logs and binaries are not distributed in this update.

Rounds 6–10 added 312 approved groups, covering immutable generation admission, bounded retention, independent consumer fences, packed placed allocation and dynamic heap reuse. See [rounds 6–10](pc-directstorage-gacl-rounds-6-10.md). The same two gap references remain partially supported; these are deeper PC experiments rather than additional exact Xbox contract closures.

Rounds 11–14 added 480 approved groups/checks, covering placed texture shapes, cubemaps and progressive RGBA/BC7 mip/slice views. See [rounds 11–14](pc-directstorage-gacl-rounds-11-14.md). These deepen the same two partially supported references. Separately, [Win32 write-watch experiments](win32-write-watch-reservation-validation.md) recorded a warm-cache counterexample and are not included in the DirectStorage/GACL count.

See [the full PC experimental report](pc-directstorage-gacl-validation-20261201.md) for round counts, integrity failures, timings and limitations, and [the documentary corroboration register](documentary-corroboration-20261201.md) for public sources.

## Advancement rule

Use public sources and isolated authorized PC fixtures; record independently observable expectations, actual results, failures, version, hashes and residual unknowns. Only mark a reference experimentally addressed when a targeted related test is recorded. Keep partial PC evidence separate from exact Xbox contract validation. Never count an analogy, an assumed enum mapping or a successful PC run as certification of a proprietary console algorithm. No native Xbox tests or actual title performance improvements are claimed.

The next experimental coverage milestone is targeted evidence for the remaining 16 references where publicly documented PC contracts allow meaningful independent testing. Exact console-only contracts require appropriate authorized access and validation. The frozen documentary ledger remains unchanged.

## Supplementary evidence update — 2026-12-02

[Compute, transfer and ownership validation](pc-compute-transfer-ownership-20261202.md) records additional PC GPU/CPU fixtures, including successful tests and counterexamples. They are tracked separately from the 5,577 DirectStorage/GACL groups. No additional exact gap reference is closed: 18/18 publicly classified, 2/18 partially supported by related PC hardware tests, 0/18 exact Xbox-native validations. The documentary ledger remains 335/353 (94.90%).
