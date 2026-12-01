# Documentary corroboration and validation policy — 2026-12-01

The frozen system-reference inventory remains 353 entries: 335 fully reviewed/hash-verified and 18 identified without acquisition of exact authorized articles. This supplement classifies the 18 gaps without changing the documentary score.

Public corroboration of a purpose or related API is not proof of identical ABI, enum values, binary format, algorithm or native runtime behavior. PC reference tests validate the tested PC contracts only.

| Reference | Publicly corroborated scope | Classification |
|---|---|---|
| DSTORAGE_SWIZZLE_MODE | Texture conditioning and reverse transforms, with PC GACL as a conceptual analogue | Analogue |
| DSTORAGE_REQUEST_OPTIONS | Source, destination, codec and transform selection | Partial |
| XLaunchNewGame | Game lifecycle transition | Partial |
| XGameUiShowAchievementsAsync | Achievement presentation | Partial |
| XGameUiShowErrorDialogAsync | Asynchronous error dialog | Partial |
| XGameUiShowMessageDialogAsync | Message dialog with separate result | Partial |
| XGameUiShowPlayerPickerAsync | Player selection and results | Partial |
| XGameUiShowPlayerProfileCardAsync | Platform profile-card presentation | Partial |
| XGameUIShowSendGameInviteAsync | Invite UI and user confirmation | Partial |
| XGameUiShowTextEntryAsync | Text entry and result retrieval | Partial |
| XPackageIsPackagedProcess | Package identity, not full installation state | Partial |
| XSystemGetAppSpecificDeviceId | Application-scoped device identity | Partial |
| XSystemGetConsoleId | Console identity | Partial |
| XSystemGetXboxLiveSandboxId | Environment identity | Partial |
| XUserAddOptions | User-selection options | Partial |
| XUserAddAsync | Asynchronous user addition and result | Partial |
| XUserFindControllerForUserWithUiAsync | Controller selection interaction | Partial |
| XUserFindControllerForUserWithUiResult | Selected local device identity | Partial |

## Public source register

- [Xbox DirectStorage overview](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/console/storage/directstorage/directstorage-overview?view=gdk-2604)
- [DirectStorage texture shuffling sample overview](https://learn.microsoft.com/en-us/samples/microsoft/xbox-gdk-samples/directstoragetextureshuffling/)
- [PC DirectStorage developer guidance](https://github.com/microsoft/DirectStorage/blob/main/Docs/DeveloperGuidance.md)
- [PC request options](https://learn.microsoft.com/en-us/windows/win32/dstorage/dstorage/ns-dstorage-dstorage_request_options)
- [GACL](https://github.com/microsoft/Game-Asset-Conditioning-Library)
- [GDK asynchronous programming](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/async/async-whitepaper?view=gdk-2604)
- [XGameUI reference index](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xgameui/xgameui_members?view=gdk-2604)
- [XGame reference index](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xgame/xgame_members?view=gdk-2604)
- [XPackage reference index](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xpackage/xpackage_members?view=gdk-2604)
- [XSystem reference index](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xsystem/xsystem_members?view=gdk-2604)
- [XUser reference index](https://learn.microsoft.com/en-us/gaming/gdk/docs/reference/system/xuser/xuser_members)
- [Users and input devices](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/user/users-input-devices?view=gdk-2510)

Some links are mutable; consult the indicated version where available. No new exact restricted article acquisition or hash verification is claimed. No nonpublic declarations, enum layouts or proprietary swizzle permutations are reproduced here.

## Validation policy

1. Record the hypothesis, source, scope and remaining uncertainty.
2. Use an isolated fixture with public APIs and lawful synthetic or public sample data.
3. Test on applicable actual hardware against an independent oracle, including failures, cancellation and recovery where relevant.
4. Record versions, logs, exit codes, hashes and timing/resource measurements; retain unexpected results.
5. Distinguish documentary evidence, deduction, partial PC validation and verified behavior within the tested scope.
6. Do not promote exact console equivalence without appropriate authorized documentation and native validation. No extrapolation from PC test counts.

The accompanying [PC experimental report](pc-directstorage-gacl-validation-20261201.md) records new functional evidence separately. The documentary numerator remains 335 and the denominator 353. Global knowledge and functional compatibility remain unscored.
