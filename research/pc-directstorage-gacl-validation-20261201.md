# Public PC DirectStorage / GACL validation — 2026-12-01

Independent experimental report, using public PC APIs and controlled synthetic or public DDS samples. Hardware: NVIDIA RTX 5060 and D3D12 WARP (software reference). DirectStorage PC SDK 1.4.0; local runtime version 1.4.2611.2305. These observations are not Xbox-native validation, an official Microsoft specification, or proof of equivalent proprietary console formats.

## Upstream references

- [DirectStorage](https://github.com/microsoft/DirectStorage)
- [PC request options](https://learn.microsoft.com/en-us/windows/win32/dstorage/dstorage/ns-dstorage-dstorage_request_options)
- [GACL pinned source](https://github.com/microsoft/Game-Asset-Conditioning-Library/tree/4411404a9917651a4ee55d050741739268b964c5)
- [Zstandard pinned source](https://github.com/facebook/zstd/tree/f8745da6ff1ad1e7bab384bd1f9d742439278e99)
- [D3D12 specifications](https://github.com/microsoft/DirectX-Specs)

## Cumulative experimental ledger

| Stage | Approved checks added | Cumulative | Scope |
|---|---:|---:|---|
| 1 | 234 | 234 | Queue contracts, public GACL forward/runtime inverse, file-to-texture |
| 2 | 328 | 562 | Shader sampling, BC texture data, batching |
| 3 | 2676 | 3238 | Independent queues and public DDS blocks |
| Initial hardware equivalence regression | 72 | 3310 | Synthetic/reference tests, not native Xbox |
| 4 | 1354 | 4664 | BC7 Split and descriptor retirement |
| 5 | 121 | 4785 | BC7 shader consumption (56), negative-path expectations (5), trusted admission (60) |

These are the original ledger's approved-check counting convention, not unique API contracts or a statistical probability of correctness. One unexpected result in the initial negative-path matrix is excluded from approved checks but retained below. Sixty additional diagnostic observations are not counted as approvals.

## Results

- Stage 1: 234/234 expected checks, 6,909,504 bytes verified. Match transform metadata to the actual encoding; reject invalid codec/queue combinations before submission. PC SDK options size was 16 bytes in the tested version.
- Stage 2: 328/328 checks; 505,344 texels matched ordinary upload on the same adapter; 6,656 requests in the batching experiment. On the tested RTX workload, batch size 16 reduced median issue time from 65.5 to 20.5 microseconds relative to size 1. Larger batches did not necessarily reduce completion time.
- Stage 3: 2,676/2,676 checks; 240 dual-queue cases, including 192 observed independent B readbacks before releasing A; 2,436 DDS readbacks across both adapters. Weighted Zstandard size reduction for the selected GACL experiment was 10.80%; 193 samples worsened. Choose transforms by content.
- Stage 4: 1,354/1,354 checks. Full BC7 corpus: 640 samples per adapter, 474 selected Split and 166 selected no transform. 12.17% aggregate compressed-size reduction relative to the matched public Zstandard encoder, not VRAM or frame-time savings. Descriptor retirement: 2,560 generations and 2,621,440 DWORDs matched. On one RTX run per depth, four slots required one observed wait versus 255 with one slot. This is an isolated workload, not a statistically robust performance benchmark.
- Stage 5: 56/56 BC7 texture-chain checks, covering 728,448 texels across both adapters, including UNORM/sRGB, mip levels and array slices; shader Load was compared with ordinary upload on the same adapter.

## Negative results: success is not data integrity

An initial six-case error attribution matrix yielded five expected outcomes. One truncated memory-backed Zstandard request unexpectedly returned S_OK on the tested RTX configuration. Subsequent isolated diagnostics on 64 KiB fixtures found 18 RTX and two WARP observations in which S_OK accompanied incorrect decoded bytes. These local observations are version- and workload-specific, not a claim about every device, driver or stream.

A separate trusted-manifest admission experiment passed 60/60 checks: 48 invalid inputs rejected before enqueue and 12 valid/recovery inputs decoded exactly. The fixture required a known single-frame payload, trusted compressed length and SHA-256, matching frame size and declared output size. A digest derived from the same untrusted bytes at admission is not a trusted reference. Do not reject legal multi-frame containers using a single-frame-only assumption.

CPU hot-buffer median admission times for tested payload sizes 1,931, 20,516 and 65,546 bytes were approximately 1.2, 10.1 and 31.8 microseconds, respectively. This is not a measured frame-time improvement. Validate off the critical path where feasible and prove the bytes remain immutable until consumed.

## Engineering guidance within the tested scope

- Separate storage status, producer ordering, consumer retirement and data integrity.
- Match codec, selected transform, format, mip, slice, bounds and resource generation before publication.
- Retire descriptors and backing resources only after their relevant consumers have finished; bound the number of live slots.
- Do not infer that a completion fence proves a successful request or correct payload.
- Measure queue depth, latency and resource lifetime on the actual target workload before choosing a policy.

## Provenance and limitations

Local evidence reports record manifest verification of 27/27 entries for stage 3, 29/29 for stage 4 and 38/38 for stage 5. Stage 4 manifest SHA-256: 11299CFC5FC935E822B4C4B192AE2C85A6DB3581C886EBA0826BFE995B2B880E. Stage 5 manifest SHA-256: 4866BDF058BE1007F37BBE21E12EC6C4D53BE7845B72CECBD5F35A2EC8BAEA21.

This publication is a curated report from local evidence records, not a release of the raw logs, fixtures, SDK binaries or full reproducibility harness. Independent replication remains desirable. Xbox-native ABI, proprietary texture swizzle and console decompression equivalence are NOT VERIFIED. No title integration or frame-time gain is claimed. Documentary coverage remains 335/353 (94.90%). A subsequent immutable-admission stage is not counted because no completed report was available.
