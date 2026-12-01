# Public PC DirectStorage/GACL — rounds 11–14

Date: 2026-12-01. Continuation of [rounds 6–10](pc-directstorage-gacl-rounds-6-10.md). Public PC D3D12 and DirectStorage 1.4 experiments on RTX 5060 and WARP, using synthetic textures and repacked public DDS blocks. Public dependencies: [GACL](https://github.com/microsoft/Game-Asset-Conditioning-Library/tree/4411404a9917651a4ee55d050741739268b964c5) and [Zstandard](https://github.com/facebook/zstd/tree/f8745da6ff1ad1e7bab384bd1f9d742439278e99).

## Experimental ledger

| Round | Approved groups/checks added | Cumulative |
|---|---:|---:|
| Through round 10 | 5097 | 5097 |
| 11 — placed texture shapes and BC7 arrays | 352 | 5449 |
| 12 — cube publication and multiple consumers | 32 | 5481 |
| 13 — progressive mip/slice views | 64 | 5545 |
| 14 — progressive BC7 views | 32 | 5577 |

480 additional approved groups/checks. These are the local ledger's counting convention, not unique contracts or a probability of correctness. The previous unexpected failure-path result and 60 diagnostic observations remain separately recorded. Round 14 was initially prepared but blocked from runtime; it was subsequently executed successfully. Preparation checks are not counted again.

## Round 11 — placed texture shapes

352 approved checks across 112 generations, 1,296 subresources, 768 actual DirectStorage requests, 10,260,224 active bytes, 4,810,880 texels/voxels, 19,243,520 shader components and 96 alias reuses.

RGBA8_UINT 1D/2D arrays and 3D volumes used three mip levels, exact driver footprints and driver-specific allocation requirements. Typed shader loads matched an independent CPU oracle. The BC7 UNORM/sRGB array fixture used four/six slices and three mips, with 92 selected GACL Split and 148 plain Zstd subresources. Active BC rows and same-adapter shader loads matched ordinary upload. Previous consumer retirement and ordered alias barriers were required before reuse. This does not establish concurrent overlapping texture allocation safety, BC7 3D support or native Xbox layout.

## Round 12 — cubemap publication and lifetime

32/32 groups, 864 actual storage subresources, 864 axis-direction cube/mip samples (3,456 components), 1,184 modeled negative publication checks and 28 alias reuses. Six- and twelve-face RGBA8_UNORM resources used actual TextureCube/TextureCubeArray views. Publication was withheld until all required subresources completed successfully. Sixteen multi-consumer cases verified separate fence targets and delayed retirement; 17,031,168 total compared bytes include repeated reads.

The fixture establishes complete-view publication and copy-consumer lifetime within the tested scope, not seam filtering, BC cubemaps, arbitrary directional orientation, partial cubemap publication or general simultaneous shader/write access.

## Round 13 — progressive restricted views

64/64 generation groups, 320 stages, 1,024 actual storage requests, 8,355,840 uploaded active bytes, 2,496 modeled negative checks and 12,544 float4 samples. RGBA8_UNORM texture arrays progressively exposed initialized mip/slice rectangles, using point and linear LOD and actual view-relative dimensions. There were 56 alias reuses, 128 prior-view shader executions while the next upload was deliberately gated and 128 rechecks after expansion.

Require source integrity, exact generation identity, complete coverage of exposed subresources, status and producer completion, correct resource transitions, and retention of each descriptor until its last consumer. Restricted views change relative mip/slice addressing; they are not interchangeable with full views for every shader. The whole resource heap was already allocated, so no physical VRAM savings are demonstrated. Uploaded bytes are not all independently raw-readback compared in this round.

## Round 14 — progressive BC7 views

32/32 groups across four native runs, 160 publication stages, 512 actual storage requests (142 selected GACL Split and 370 plain Zstd), 1,044,480 active BC bytes exact, 8,960 float4 shader samples (35,840 components), 1,248 modeled negative publication checks, 28 alias reuses and 128 prior-view dispatches plus 128 rechecks.

BC7 UNORM/sRGB array fixtures used four slices, four mips and five progressively expanded views. SampleLevel and view dimensions matched same-adapter ordinary-upload reference; active BC rows matched after final stage. No proof of simultaneous active writes and reads, independent BC7 arithmetic, Xbox-specific swizzle equivalence or universal shader compatibility.

## Local evidence provenance

| Round | Manifest entries verified in local report | Manifest SHA-256 |
|---|---:|---|
| 11 | 32/32 | 65F13A21CA9105F3FF4D8D6A55BF8E9CA1C308F876A36A3470DCF4FEB931434C |
| 12 | 18/18 | 6290B536283ED6BD1612E0BBAC6AD2EF6733CEB62720F93D6F76F916C10D374C |
| 13 | 22/22 | 5EE9A7302A27CE9A181AD7E9E14FEB121134E2FB75AF2B295401F150EEAA5935 |
| 14 runtime | 15/15 | 4F889D882FB8BF6B8343FD14A93A8247A63D129BD253C013592F0967C318B875 |

Public references: [DirectStorage](https://github.com/microsoft/DirectStorage), [D3D12 resource barriers](https://learn.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12), [fence-based resource management](https://learn.microsoft.com/en-us/windows/win32/direct3d12/fence-based-resource-management), [DirectX specifications](https://github.com/microsoft/DirectX-Specs).

Curated summaries only; raw harnesses, local logs, SDK binaries and private application data are not distributed. Documentary coverage remains 335/353 (94.90%); 2/18 remaining references have related partial PC evidence, and zero exact Xbox gap contracts are fully validated. No native Xbox tests, actual application FPS gain or physical VRAM reduction are established. Later application-specific integration audits are outside this public validation ledger.
