# Public PC resource allocation and lifetime — supplementary validation

Date: 2026-12-01. Independent public D3D12 experiments and isolated CPU models. This supplement is separate from the 5,577 approved DirectStorage/GACL groups in the primary experimental ledger. No application-specific source, binaries, telemetry or restricted console material is included.

## Small GPU buffer placement: allocation-only probe

On an RTX 5060, eleven D3D12 allocation-info queries covering widths of 16 through 262,145 bytes returned 64 KiB alignment; reported allocation size rounded up in 64 KiB steps in this fixture. This is placement information, not physical residency proof.

For batches of 16 resources, elapsed CPU creation times in one fixed-order experiment were:

| Buffer width | Committed | Fresh heap plus placed |
|---|---:|---:|
| 256 bytes | 5,306 us | 610 us |
| 64 KiB | 5,517 us | 469 us |
| 256 KiB | 5,797 us | 619 us |

No GPU commands were submitted in this probe. Sampled DXGI LOCAL usage did not establish a VRAM saving on this adapter. Allocation-info size, committed memory accounting, actual residency and retained heap capacity are distinct measurements.

Public upstream research context: [Foxhound PR 331](https://github.com/readmet3xt-lab/foxhound/pull/331). Its device-specific reported savings must not be generalized to another GPU or taken as validation of an unrelated allocator.

## Fence-safe placed-buffer reuse

A native D3D12 fixture on the RTX 5060 compared committed creation and placed allocation over a bounded 1,703,936-byte heap. Six buffer widths were used, from 256 bytes to 256 KiB. Three counterbalanced repetitions, four waves per mode and two independent DIRECT consumers were tested. One consumer was deliberately gated, alternating which queue was delayed. The lease predicate required both independent fence targets before overlap could be reused.

Final fixture version: 768/768 readback checks, 60,407,808 compared bytes, 24/24 modeled premature-reuse rejections and 144 actual alias reuses. No deliberately unsafe early alias was issued. The earlier versions repeated the same coverage and are not added to the count.

| CPU measurement | Median |
|---|---:|
| Committed creation of 64 buffers | 18.907 ms |
| Placed creation of 64 buffers | 0.294 ms |
| Placed creation plus heap setup and alias recording | 0.681 ms |

The creation-only reduction was 98.45%; the selected combined CPU operations were 96.40% lower than committed creation. These are bounded fixture measurements, not end-to-end GPU execution or frame-time improvements. The logical bytes were overwritten by COPY commands, not UAV compute dispatches; no general scratch initialization or physical VRAM benefit is proven. The optional D3D12 debug layer was unavailable; no debug-layer pass is claimed. Dynamic per-slot compute reuse, pressure trimming, failure and device-removal recovery remain open.

## CPU ownership model: releasing outside a mutex

An isolated Rust fixture compared dropping eligible cache-owned resources under a mutex against extracting the same entries under lock and dropping them synchronously after unlocking. 2,304/2,304 deterministic comparisons passed, with 174,243 eligible detaches per variant, identical selected identities/bytes/counts and no premature release of pinned references. Each object dropped once. A controlled blocked destructor demonstrated that the candidate allowed another map lock acquisition.

This is a model of ownership and mutex scope, not proof of real D3D12 destructor behavior, resource retirement or concurrent publication safety. Before adopting this pattern, establish that a new cache entry need not wait for the old destructor's side effects. Preserve actual GPU lifetime dependencies and avoid deferred destruction without bounded ownership.

## CPU search policy: retain negative results

An adaptive membership-index model passed 8,960/8,960 checks with the optimization enabled and disabled. A workload with 2,048 candidate entries and 512 membership queries showed up to 83.94% local reduction in selected patterns, but an 18.7% regression in a pattern with initially expensive misses followed by cheap hits. Earlier rejected variants are not approvals. This demonstrates workload sensitivity: use measured distributions, preserve order, duplicates and exact identity, and keep the original fallback. No unconditional speedup or application frame improvement is established.

## Scope and next gates

Public sources: [CreatePlacedResource](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12device-createplacedresource), [D3D12 fence-based resource management](https://learn.microsoft.com/en-us/windows/win32/direct3d12/fence-based-resource-management), [resource barriers](https://learn.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12).

These results were curated from local completed experiment reports, not independently replicated for this publication. The original 5,577 DirectStorage/GACL count remains unchanged. Supplementary checks are listed in their own units and must not be summed as unique contracts. The follow-up compute fixture was not counted because no completed validation report was available.

Documentary coverage remains 335/353 (94.90%). Two of the 18 outstanding references have partial related PC experimental evidence; exact native Xbox equivalence remains unverified.
