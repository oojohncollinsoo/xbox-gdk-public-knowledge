# Win32 write-watch reservation and generation experiments

Date: 2026-12-01. Independent CPU/Win32 observations on the local Windows PC. Public references: [GetWriteWatch](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-getwritewatch) and [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc).

## Cold reservation-aware probe experiment

Four separate 64 KiB MEM_WRITE_WATCH reservations with gaps were tested using 256 deterministic paired dirty masks and subsets, alternating order. An independent dirty-mask oracle and immediate reset verification passed all 256 pairs. In the uncached fixture, the baseline made 968 timed calls including 356 failures; the reservation-aware variant made 612 calls and rejected those 356 known-invalid parent probes before issuing them. Median query timing was 4.0 versus 3.0 microseconds; p95 8.8 versus 6.3 microseconds.

The fixture had a known reservation-owner map and no refusal cache. It did not establish safety across concurrent remapping or a general production ownership registry. Unknown ownership must fall back to the original probe. Preserve reset semantics.

## Counterexample: warm cache and address reuse

A second fixture used actual Windows write-watch calls, an independently modeled exact refusal cache, a reservation generation map, controlled same-address reuse and an unknown-map fallback. Across two variants and 64 cycles each, 1,280/1,280 oracle checks passed, including 128 same-address transitions and 128 unknown-map probes.

| Condition | Baseline calls | Reservation-aware calls |
|---|---:|---:|
| Cold | 192 (64 failures) | 128 (0 failures) |
| Warm | 896 | 896 |

The warm baseline had 448 cache hits; the candidate had 448 map-based rejections. There was no warm syscall reduction. Mean query time across separate cold/warm runs was 14.605 versus 15.029 microseconds (+2.9%, noisy, not counterbalanced). The initial compilation failed due to an integer type mismatch; corrected fixture compiled and executed successfully.

**Decision: do not promote the reservation-map optimization on these results alone.** A cold-only improvement is not evidence of incremental benefit over an existing warm refusal cache. Require a measured material cold-miss cost, safe generation ownership and complete invalidation semantics before reconsidering. Do not use virtual address alone as an allocation identity.

Two threads wrote separate pages and joined before query; concurrent reset/remapping, full production invalidation, GPU behavior and actual frame-time gains were not tested.

These CPU checks form a separate evidence track. They are not added to the 5,577 DirectStorage/GACL approved groups, do not close new Xbox reference gaps, and do not alter the documentary score. No application-specific source, binaries, paths or telemetry are published here.
