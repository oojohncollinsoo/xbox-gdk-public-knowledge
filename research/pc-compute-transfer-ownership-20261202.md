# Public PC compute, resource ownership and transfer validation — 2026-12-02

This update summarizes completed local experiments recorded on December 1–2, 2026, using public Windows/D3D12 APIs and independent synthetic fixtures. It extends the [resource allocation and lifetime supplement](pc-resource-allocation-lifetime-supplement.md). Test counts are separate by fixture and must not be treated as additional unique Xbox contracts or added to the 5,577 DirectStorage/GACL groups. No private application code, binaries, assets, build identities or telemetry are included.

## Completed native GPU experiments

| Experiment | Verified result | Scope |
|---|---:|---|
| Dynamic UAV compute slots | 72/72 readbacks per run, two repeated runs | Real compute writes and independent consumer fences |
| Descriptor-change compute comparison | 96/96 comparisons | Exact dirty record indices and eight words per record |
| Parallel state prelude | 40,320 readbacks per worker strategy | Two repeated coverage sets, not distinct contracts |
| Differential upload | 96/96 readbacks | 3.75 GiB compared across sparse and dense workloads |
| Packed scratch-buffer provisioning | 2,256 compute readbacks | 329 MiB compared, 144 batches |

### Dynamic UAV slots
The RTX 5060 fixtures used a bounded active heap of 512 KiB, a separate idle heap, and a committed fallback. A fast slot was recycled while an unrelated consumer was gated. Both runs produced 7,916,544 exact bytes each, 36 aliases, 48 blocked observations, 12 idle heap releases and 12 committed fallbacks per run. A separate policy model passed 8,192 cases, including stale generations, independent fence targets, cap denial, unsealed retirement and the device-removed sentinel. Pressure was simulated, not actual OOM. Full logical compute overwrite was verified; general fresh-zero behavior, production concurrency and device recovery were not.

### Descriptor change detection: counterexample
An independent native probe of a publicly available compute algorithm ([upstream PR 348](https://github.com/readmet3xt-lab/foxhound/pull/348)) matched the CPU oracle in 96/96 ordinary comparisons, but won only 2/12 timing groups. Two additional counterexamples were observed:
- An overflowed output cap returned 131,072 changes for a 65,536-record capacity, while retrying the same input produced zero changes because the shadow had already advanced.
- A GPU comparison, followed by a CPU-only change and then another GPU comparison, produced zero reported changes where the authoritative CPU oracle expected 4,096.

These witnesses are limited to the tested algorithm and fixture; they are not proof of failure in every upstream runtime path. A candidate requires authoritative generation identity, transactional shadow advancement, reconciliation after fallback and overflow, and end-to-end equivalent benchmarking. No unconditional GPU offload recommendation.

### Parallel command-list state recording
Two native worker strategies each completed 120 chains, 40,320 readback checks and 10,321,920 compared bytes. Independent allocators/lists, planned state transitions and fences were used. Creating threads per job lost all six workload groups. Persistent workers won only the largest tested group (8 lists x 128 transitions: 173.9 to 135.4 microseconds, 22.14% lower local recording time). All other persistent-worker groups were slower. Keep serial fallback and require real workload distribution, allocator lifetime and job ownership before selecting parallelism. These timings exclude GPU execution and full application work.

### Differential upload
Native RTX testing compared full upload with a changed-range path across 16 and 64 MiB immutable initialized buffers. All 96 readbacks matched (4,026,531,840 bytes). Counterbalanced median times include CPU comparison, upload, recording, submission and completion, but exclude reset/readback validation.

| Buffer | Workload | Full (us) | Differential (us) |
|---|---|---:|---:|
| 16 MiB | Unchanged | 3281 | 2077 |
| 16 MiB | Sparse | 3213 | 1993 |
| 16 MiB | Moderately dirty | 3073 | 3127 |
| 16 MiB | Fully dirty | 3106 | 3786 |
| 64 MiB | Unchanged | 11901 | 6020 |
| 64 MiB | Sparse | 11919 | 7409 |
| 64 MiB | Moderately dirty | 11875 | 12242 |
| 64 MiB | Fully dirty | 11826 | 14341 |

Sparse cases benefit in this fixture; dense cases regress. No universal threshold or application frame improvement follows. Require a trusted baseline generation, valid complete read, correct ordered upload, and invalidation when a writer or failed read changes the ownership contract.

### Packed scratch provisioning
Across widths 64/128/256 KiB and batch counts 4/8/16, 2,256 full compute readbacks passed; 344,981,504 bytes compared, 672 heap reference pins and 1,056 gated-sibling observations. The fixture used fresh non-overlapping aligned ranges, one residency/activation operation per packed batch, and actual reader fences. All nine controlled creation/residency/activation comparisons favored packed provisioning. At 128 KiB x16, median selected operation time was 5,174 versus 378 microseconds. This excludes compute execution and validation; no physical memory or application frame gain is proven.

A separate Rust/D3D12 smoke fixture passed 384 admission boundary comparisons, 24 batches/96 objects with exact widths and non-overlap checks, and 18 additional batches to a 32 MiB cumulative creation cap. The latter objects were not individually read back. Cumulative allocated bytes are not current resident memory. No real driver OOM or device-removal recovery was injected.

## Additional CPU and Windows validation

| Fixture | Recorded result |
|---|---|
| Async worker ownership and injected panic | 256 worker cases |
| Differential range planning | 3,456/3,456 comparisons; 16,384 modeled state sequences |
| Partial scatter progress notification | 504/504 mock scenarios, 57 partial notices |
| Adaptive resource identity collection | 2,880/2,880 comparisons; large repetitive patterns regressed |
| Transactional differential read | 1,536 exact comparisons, 1,536 rejected partial reads, 256 dense fallbacks, 65,536 modeled baseline sequences |
| Actual Windows read faults and recovery | 128 fault rejections and 128 restored exact reads; 114 nonzero partial prefixes |
| Pending-write interval planning | 6,144/6,144 comparisons and independent byte-coverage checks |
| List-local lookup cache | 524,288 modeled operations; random workloads regressed |
| Bounded page-grouping reservation | 3,072/3,072 grouping comparisons; 76,832 budget checks |
| Exact page epoch oracle | 49,152/49,152 stable-snapshot comparisons |

The pending-write interval model uses an eight-entry inline buffer with spill, preserving clipping, sorted gap traversal and excluded ranges. Local median planning times were 29.5 to 4.8 ns for one interval, 128.5 to 44.6 ns for eight, and 1,112.4 to 873.3 ns for 64. These are nanosecond-scale CPU model measurements; no mutex/GPU/copy cost was measured. The exact page-epoch fixture also demonstrated conservative misses with approximate tracking, not concurrent production correctness. Do not replace an authoritative exact owner solely from a model.

## Public references and limits

- [D3D12 CreatePlacedResource](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12device-createplacedresource)
- [Fence-based resource management](https://learn.microsoft.com/en-us/windows/win32/direct3d12/fence-based-resource-management)
- [Resource barriers](https://learn.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12)
- [ReadProcessMemory](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-readprocessmemory)
- [DirectStorage](https://github.com/microsoft/DirectStorage)

The above results are curated from completed local reports, not independently rerun for this publication. Repeated variants are not new unique contracts. Prepared but unexecuted shader tests and application-specific integration claims are excluded. The optional D3D12 debug layer was unavailable for the relevant native fixtures; no debug-layer pass is claimed.

The frozen documentary inventory remains 335/353 (94.90%). The remaining 18 references retain their public corroboration classifications, two have related partial PC hardware evidence, and zero exact Xbox-native gap contracts are fully validated. The main experimental ledger remains 5,577 approved DirectStorage/GACL groups through round 14; supplemental GPU/CPU counts are tracked separately.
