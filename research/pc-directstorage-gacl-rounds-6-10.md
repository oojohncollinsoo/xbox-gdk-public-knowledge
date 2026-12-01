# Public PC DirectStorage/GACL — rounds 6–10

Date: 2026-12-01. Continuation of [rounds 1–5](pc-directstorage-gacl-validation-20261201.md). Independent experiments using public PC DirectStorage 1.4, D3D12, RTX 5060 and WARP, with synthetic data. Zstandard 1.5.7 pinned public source: [f8745da6](https://github.com/facebook/zstd/tree/f8745da6ff1ad1e7bab384bd1f9d742439278e99). No proprietary assets, native Xbox validation or application-specific performance claims.

| Round | Approved groups added | Cumulative |
|---|---:|---:|
| Prior rounds | 4785 | 4785 |
| 6 — immutable admission | 20 | 4805 |
| 7 — bounded generation retention | 16 | 4821 |
| 8 — multiple consumers | 192 | 5013 |
| 9 — packed placed heap | 72 | 5085 |
| 10 — dynamic heap fragmentation | 12 | 5097 |

312 additional approved groups. The earlier unexpected negative-path result and 60 diagnostic observations remain separately recorded. Group counts include repeated workloads and do not represent unique APIs or a probability of correctness.

## Round 6 — immutable admission

Four processes completed successfully, 20/20 groups; 480 real storage requests and 30 MiB exact readback. There were 1,536 negative/ownership checks, 192 cross-generation rejections and 3,145,728 valid plus 3,145,728 stale concurrent lookup observations. Seal an owned copy before checking trusted digest, framing and metadata; retain immutable backing through consumption. Reuse only if the generation and all metadata match. Do not apply this shortcut to mutable GPU-produced data.

For 768 repeated hot lookups, the isolated CPU median was 11,150.7 microseconds with repeated full validation versus 3.4 microseconds with already-held verified metadata. Initial sealing median was 11.8 microseconds in the RTX process. These are not comparable to frame-time savings; registry lookup, synchronization, allocation, I/O and initial copying costs are not all included. Format/mip/transform fields were modeled identity fields; actual requests were plain Zstd buffers.

## Round 7 — concurrent publication and bounded retention

16/16 groups, 4,096 generations and 256 MiB exact. 1,456 gated batches had a newer generation visible; 4,378 observations retained intact older tokens; 703 payload-byte backpressure observations. All tokens destroyed with zero retained accounted payload at completion. Publish validated immutable snapshots atomically, pin old references and bound live count and compressed payload bytes. Accounted bytes are not total process memory or VRAM; producer scratch and allocator overhead were excluded. No universal optimal queue depth or deadlock-freedom claim.

## Round 8 — multi-consumer GPU lifetime

192/192 groups, 1,344 DirectStorage requests, 168 MiB shared readback and 6 MiB independent readback. All 192 shared-resource holds and retirements satisfied their predicates; 96 independent resources retired while another consumer remained gated. Each consumer must reach its own fence target; values from independent fence domains cannot be compared or collapsed into a numeric maximum. Unrelated resources can retire independently when their own complete dependency set is satisfied. No unsafe early release was deliberately executed; no physical reclamation or device-removal proof.

## Round 9 — placed heap reuse

72/72 groups, 4,608 real storage requests, 1,396,703,232 bytes compared, 4,608 premature reuse rejections, and 2,148 old-to-new reuse activations. Respect GetResourceAllocationInfo alignment, all consumer fences and alias ordering before a new storage write.

For the controlled RTX depth-8 buffer workload, packed placed allocation median was 4.2 microseconds versus 279.4 microseconds for fresh committed allocation. Whole diagnostic run median was 34.270 versus 65.875 ms, excluding initial heap creation (438.8 microseconds median). Packed destination reservation was 1.25 MiB versus 2 MiB fixed slots (37.5% lower); sampled LOCAL increase was equal to committed allocation. Three repetitions, diagnostic readbacks and deliberate waits included. This is not a measured application FPS or VRAM saving, and textures were not tested in this round.

## Round 10 — selective heap reuse and fragmentation

12/12 groups, 384 waves, 4,032 real requests, 534,642,688 exact bytes, 1,274 allocations reusing retired fast ranges, 1,152 slow resources protected and 694 fragmentation denials. A 1 MiB heap with sixteen 64 KiB units was tested; independent interval and bitmap checks ensured no overlap and every wave ended fully free. A replacement may use a retired range without waiting for an unrelated slow resource, provided alias ordering and allocation constraints are satisfied.

For matched seeds per adapter, first-fit had 1,007 accepted and 182 fragmentation refusals; best-fit had 1,009 accepted and 165 fragmentation refusals. This small empty-per-wave fixture does not establish universal superiority or steady-state fragmentation performance. No texture shapes, residency pressure or device-removal stress were tested.

## Local evidence manifest provenance

| Round | Entries verified in local report | Manifest SHA-256 |
|---|---:|---|
| 6 | 16/16 | 4D4D58EA677F1ECEB1030D568DD2F45DFECD6488FB6ED730DC8FB462EFF89BE0 |
| 7 | 18/18 | 50B4C3E6F19DB94E341AB87E953905776CEF3A80BB7E71DBA692F42E4ACE9153 |
| 8 | 18/18 | 4A1E611CF6DE30324842FF6E6B2F627975D237C8135109117A7D4405F97ABDFE |
| 9 | 18/18 | 843C1ECBFF624B086B806E6A693B6C8DCD0DDE22662F3A57EA815F3011504CF3 |
| 10 | 11/11 | 64E7DA4C18E29F2341BFB13D9C4C34963CD51D6B651AEBCED2412EBB02B0922E |

Public reference links: [D3D12 fence-based resource management](https://learn.microsoft.com/en-us/windows/win32/direct3d12/fence-based-resource-management), [heap synchronization](https://learn.microsoft.com/en-us/windows/win32/direct3d12/user-mode-heap-synchronization), [resource barriers](https://learn.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12), [DirectStorage](https://github.com/microsoft/DirectStorage).

The reports are curated summaries of locally recorded experiments, not distribution of raw harnesses, SDK binaries or complete logs. Round 11 is not counted: no completed validation handoff was available at this snapshot. The documentary score remains 335/353 (94.90%); 2/18 outstanding references have related partial PC evidence, and zero exact Xbox gap contracts are certified. Native Xbox ABI and proprietary swizzle permutations remain unknown.
