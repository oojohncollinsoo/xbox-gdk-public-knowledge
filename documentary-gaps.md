# DOCUMENTARY GAP AUDIT — 2026-12-01
Baseline: ROUND45_UI_SNAPSHOT_TRACE/FROZEN_SYSTEM_REFERENCE_FINAL.csv; DOC_FINAL_STATUS.json. Frozen 353 rows, 335 HASH_VERIFIED/REVIEWED, 18 VISIBLE_AUTHORIZATION_NOT_ACQUIRED/IDENTIFIED_ONLY. Do not overwrite baseline or relax its acquisition/hash gates.
Result: 18/18 outstanding rows classified; all 353 indexed (100% census), 335/353 fully reviewed (94.90%), no promotion. Public corroboration is not equivalent to exact full article review. No Xbox-native validation or title/build changes. No access to authorization-required articles asserted.

| Unit ID | Symbol | Official reference / scope | Remaining evidence |
|---|---|---|---|
| SYSREF-eb75dda9738e65b8 | DSTORAGE_SWIZZLE_MODE | DStorage index: texture swizzle operation | Exact enumeration, platform semantics and authorized article |
| SYSREF-838bd13912a1219f | DSTORAGE_REQUEST_OPTIONS | DStorage index: storage read options | Exact option contract and authorized article |
| SYSREF-a40775ef6d6f4de5 | XLaunchNewGame | Frozen index entry; launch lifecycle | Exact signature, lifecycle/error contract and authorized article |
| SYSREF-615c12992ecce4fc | XGameUiShowAchievementsAsync | XGameUI index: achievement presentation | Exact inputs/constraints and authorized article |
| SYSREF-032bc0adccbffc89 | XGameUiShowErrorDialogAsync | XGameUI index: system error dialog | Exact inputs/constraints and authorized article |
| SYSREF-065ea0e9206cd6b3 | XGameUiShowMessageDialogAsync | XGameUI index: custom message; public Result counterpart | Exact initiation contract and authorized article |
| SYSREF-74e089df5acd6595 | XGameUiShowPlayerPickerAsync | XGameUI index: user selection and matching result/count | Exact initiation contract and authorized article |
| SYSREF-17f40cb90acd454b | XGameUiShowPlayerProfileCardAsync | XGameUI index; XR-047 identifies profile-card API | Exact initiation contract and authorized article |
| SYSREF-cef9edbbef0699ac | XGameUIShowSendGameInviteAsync | Sending invites: system overlay and explicit confirmation | Exact initiation contract and authorized article |
| SYSREF-8c40d4fa1bc0639b | XGameUiShowTextEntryAsync | XGameUI index: text entry, result size and result; async model | Exact initiation contract and authorized article |
| SYSREF-874890e60a90e3e5 | XPackageIsPackagedProcess | XPackage index: installation identity boolean, not installation completion | Exact article review |
| SYSREF-f10388afe24fd90e | XSystemGetAppSpecificDeviceId | XSystem index: title-specific device identifier | Exact buffer/error/platform contract and authorized article |
| SYSREF-db771913e6e23f82 | XSystemGetConsoleId | XSystem index: console identifier | Exact buffer/error/platform contract and authorized article |
| SYSREF-9c6b5273e3214b21 | XSystemGetXboxLiveSandboxId | XSystem index: current sandbox identifier | Exact buffer/error contract and authorized article |
| SYSREF-e201cc4c5f73ad25 | XUserAddOptions | XUser index: addition options; public Simple User Model sample demonstrates default-user option | Complete enum values/option matrix and authorized article |
| SYSREF-fb15e65f005beb3e | XUserAddAsync | Public Microsoft LiveResources sample: async user addition with default-user option | Full behavior matrix and authorized article |
| SYSREF-b5031bd873793310 | XUserFindControllerForUserWithUiAsync | XUser index: controller identification dialog | Exact initiation contract and authorized article |
| SYSREF-cf2dbf67a3a5ce44 | XUserFindControllerForUserWithUiResult | XUser index: selected local device identifier | Exact result/error contract and authorized article |

Official references consulted (indexes and supporting sources, not claimed as newly acquired exact articles):
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/dstorage/dstorage_members?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xgameui/xgameui_members?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xpackage/xpackage_members?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xsystem/xsystem_members?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xuser/xuser_members?view=gdk-2610
https://learn.microsoft.com/en-us/gaming/gdk/docs/store/policies/xr/xr047?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/services/multiplayer/invites/how-to/live-invites-send?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xgameui/functions/xgameuishowmessagedialogresult?view=gdk-2604
https://learn.microsoft.com/en-us/gaming/gdk/docs/gdk-dev/overviews/error-handling?view=gdk-2610
https://github.com/microsoft/Xbox-GDK-Samples/blob/main/Kits/LiveTK/LiveResources.cpp
https://learn.microsoft.com/en-us/samples/microsoft/xbox-gdk-samples/simpleusermodel/
https://github.com/microsoft/GDK
https://learn.microsoft.com/en-us/gaming/gdk/docs/gdk-dev/development-downloads/access-resources?view=gdk-2610

Promotion gate: retain denominator 353. For every outstanding row, obtain exact official documentation via authorized access or an explicitly publicly licensed version of equivalent authority; hash source; record version, complete semantic review and residual ambiguities. Do not infer Xbox texture swizzle equivalence from PC D3D12 layouts. Do not count indexes or declaration-only matches as full coverage. GDKX resources require authorized developer access. Preserve separate public functional evidence and native runtime NOT_TESTED.
