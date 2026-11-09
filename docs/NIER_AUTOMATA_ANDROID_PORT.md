# NieR:Automata Switch to Android bring-up

## Scope and status

User report, 2026-11-09: an imported downloaded save allows entering the map, whereas starting through New Game does not reach that map in the reported test. On the map the user observes multiple graphical defects and very poor performance; controls work well. These are user observations, not an instrumented reproduction or measured frame-rate result. Preserve that imported save before further testing. Next work: reproduce the specific map and defects, capture reference frames, measure frame/GPU timings, and investigate New Game progression separately. The port remains `boots`, not validated playable.

Latest device result: the black title/background and black opening are resolved on the POCO F5 with Turnip. The title/logo and the opening ship, exhaust and clouds are visible. The profile remains `boots`: gameplay controls, colour accuracy against a reference, gameplay saves and long-session stability are not validated. The installed diagnostic APK under `.gamedump/NieRAutomata/turnip/` contains this fix; the older root APK does not.

Use [nx2android](https://github.com/shirai91/nx2android)'s standard porter pipeline for the player's Switch dump. This checkout is the Android base. The [nxnative NieR profile](https://github.com/seedds/nxnative/tree/main/dm/games/010056B015FE8000) supplies reference evidence for the engine and file formats; its Apple results do not establish Android compatibility.

Target: POCO F5 / Snapdragon 7+ Gen 2. On 2026-11-08 ADB reported model `23049PCD8G`, Android 15 / API 35, approximately 12 GB physical RAM and 61 GB free shared storage. The system Vulkan driver reports Adreno 725, Vulkan 1.1.128, geometry shaders and BC texture compression. USB debugging is authorized. The user authorized installation and validation of the isolated test package; installation and the full data transfer succeeded (8 min 13 s). The game reaches its frame loop and menus on the device.

Game: global Title ID `010056B015FE8000`, update 1.0.3 (`v131072`), SDK 12.3.9, PlatinumGames engine and NVN. Modules: `main`, `subsdk0` (NintendoSDK_movie), `sdk`. The DLC present is a content license. RomFS has 660 files, approximately 10.84 GB, including 30 CPK archives, USM movies and Wwise data.

## Local setup

Private machine paths and the user's original device note are in the locally excluded `LOCAL_SETUP.txt`. Dumps, keys, extraction, generated profiles and builds must remain ignored by Git.

The source drive uses exFAT. With the user's authorization, the three required dump files were copied to the user's NTFS Games directory. `.gamedump/NieRAutomata/` contains hard links to those copies; originals were retained.

ADB is installed in the standard per-user Android SDK `platform-tools` directory and that directory was added to the user's PATH. The NDK is managed by porter in the per-user nx2android toolchain directory. Python dependencies use `.venv`.

## Current pipeline

```powershell
.\.venv\Scripts\python.exe -m porter port .gamedump\NieRAutomata --debug --package org.nx2a.nierautomata.test --vulkan-driver <path-to-vulkan.ad07xx.so> -k <path-to-prod.keys>
```

Following the verified device boot, the data-only profile is in `nxnative/dm/games/010056B015FE8000/`, with status `boots`. Its tables contain hashes, locations and translation facts, without game content. The original provisional profile remains in the ignored build folder for comparison. Logs are under the adjacent `logs/` directory; the survey is in `010056B015FE8000_survey/survey.md`.

Extraction, update/DLC handling and all three module rewrites succeeded. The initial shader split returned zero shaders. The adapted reader resolved that blocker; the Vulkan translator then built all 1,241 shader variants with zero failures (1,225 keys plus 16 geometry topology variants), producing an 11.9 MiB bundle.

The shared reader has now been adapted from nxnative, without importing the upstream tree:

- `dm/gfx/tools/cpk.py` reads CRI UTF tables, including masked tables, TOC entries and CRILAYLA payloads.
- `shader_split.py` schedules CPK entries in bounded jobs and scans their contents recursively, including PlatinumGames DAT archives.
- `pg_sized_shader` recognizes a binding prefix followed by length-delimited NVN code and control sections by their boundaries and magics. It does not depend on a title ID or a filename.

Upstream's measured reference is 1,371 shader objects in five DATs inside `data000.cpk`, deduplicating to 1,225 keys (451 vertex, 739 pixel, 31 compute, four geometry). A local scan of these five DATs matches every object and unique-stage count exactly. The complete RomFS scan also matches: 1,225 shaders, 31 compute facts and 902 pairs, with no reader errors (12 min 24 s on this PC).

Four focused synthetic checks pass: plain/masked CPK TOC and stored payload, CRILAYLA literals/backreferences, graphics/compute object dispatch, and rejection of incomplete/unrelated shader objects. All ten shader-reader tests pass. After the SPIR-V changes, the full root suite ran 145 tests: one failure, three errors and 40 skips, matching the prior baseline problems. The architecture failure is an existing profile `01008CF01BAAC000` marked playable without `tested`; the errors require `python3`, `cc`, or the optional external-display Java/Android SDK setup. They are outside these changes.

## Generated artifacts

- The standard CLI build using the repository's `boots` profile completed on 2026-11-08: 1,225 shader keys, all 1,241 variants translated, host and APK built. The current root APK bundles Turnip without the validation layer: 29,421,101 bytes (28.06 MiB), ZIP CRC verified. The separately installed diagnostic APK retains the validation layer.
- Initial system-driver `NieRAutomataTheEndOfYoRHaEdition.apk`: 9,966,351 bytes (9.50 MiB), package `org.nx2a.nierautomata.test`, debug ARM64 host. Later builds with a bundled driver and validation layer are larger; see the Turnip section.
- `NieRAutomataTheEndOfYoRHaEdition-data/`: 682 manifest files, 11,725,885,818 bytes (10.92 GiB), beside the APK under `.gamedump/NieRAutomata/`.
- All 192 native sources compiled. Windows initially rejected the final link command with `WinError 206`; `build.py` now uses an explicitly Windows-quoted Clang response file. The actual response contains 32,929 bytes and the host links successfully from the checkout path with spaces.
- The APK ZIP passes CRC checking and contains an ELF64 AArch64 host (machine 183). The generated host header enables full controls and both CPU texture-upload rules. Signing and on-device acceptance are established by the successful Android install.
- After fixing the linker, the remaining standard porter stages were resumed locally using the already completed shader outputs, with an unchanged-bundle SHA-256 check. The ignored `resume_packaging.py` records that continuation. A fresh standard CLI port remains supported and re-runs the provisional split.

## Next steps

1. Real-data shader split completed; stage/key counts match the reference.
2. Translation, native host, APK and data pack completed. No translation failures, including geometry variants; rendering still needs device validation.
3. Review the provisional profile against the matching upstream build evidence. The provisional profile now includes full controls and CPU texture flush/dirty uploads from the matching upstream build evidence; its memory keys already match the 5 GB guest layout. Do not copy Apple-specific optimizations or enable 60 fps without Android evidence.
4. Installation authorization received for `org.nx2a.nierautomata.test` and its data pack. The standard porter installer accepted the APK and completed the data transfer. Existing packages were not replaced.
5. Start with the first log error or crash. Establish title rendering, one real 3D gameplay scene, movies and Wwise audio, controls and save persistence. Preserve the user's saves and avoid blind confirm inputs.
6. The profile is promoted with status `boots`, tested device/version and known gaps. Update the playable game lists only after correct gameplay and the required stability checks.

Android boot is established. The first observed 600 frames had a median frame interval near 33.3 ms, no red diagnostics and zero audio underruns; this is boot/menu evidence, not gameplay performance. The logo movies and automatic demonstration movie decode and display. The menu responds to overlay A. Native name entry and creation of an isolated `RecompTest` save succeeded; the slot survives app updates and relaunches. No usable 3D gameplay or gameplay-save round trip has been validated. A private backup of this test save was captured before Start Game.

Initial system-driver findings: title/menu text is visible, but the background and large logo remain black. Later entering the menu logs `SetRenderEnableConditional: the host draws anyway for now`. No crash or missing shader/pipeline is reported in that baseline. Captured colour passes before the UI are black. A sampled 1024x1024 ASTC UI atlas has 279,870 nonzero guest bytes out of 704,512 and decodes correctly in a GPU texture dump. Disabling face culling does not fix the symptom; that diagnostic switch was reverted.

Local evidence: `.gamedump/NieRAutomata/runs/first-boot/` contains screenshots, logs, the sampled atlas and pass dumps. `check_title_background.py` checks the empty background region and rejects the automatic attract movie by correlating the stationary copyright glyphs. Keep the port experimental until rendering and gameplay are checked.

## Turnip and Vulkan validation

The initial APK used the Qualcomm system driver. A second diagnostic APK uses [K11MCH1 Turnip v26 R8](https://github.com/K11MCH1/AdrenoToolsDrivers/releases/tag/v26.0.0-rc08), regular A6xx/A7xx asset, through the project's `--vulkan-driver` / adrenotools path. It is bundled per app; the system driver is unchanged. The device log confirms `Turnip Adreno (TM) 725`, Vulkan `1.4.335`, driver `25.99.99`. The diagnostic APK also carries Khronos validation layer `1.4.363.1`, making it approximately 54.5 MiB. Its files and captures are under `.gamedump/NieRAutomata/turnip/` and `runs/turnip-vvl/` respectively.

Turnip initially crashed while prewarming a passthrough geometry shader with unsupported `ShaderViewportMaskNV`. Android translation now requests a single-viewport fallback: retain the guest mask in private shader state and emit the primitive only when mask bit zero is set. Native-capability jobs keep their previous path. After rebuilding all 1,241 variants, that crash and the NVIDIA capability errors disappeared, including runs exceeding 3,600 menu frames.

Validation identified additional portable correctness problems:

- Unused `CullDistance[1]` plus `ClipDistance[8]` exceeded the device's combined limit of eight. The unused cull member is removed. Unused clip planes are now omitted too, including the input/output pair in software passthrough geometry; actual clip IO, transform feedback and native passthrough retain them. The clip/cull validation error disappears on the device. Five tests translate synthetic Maxwell shaders to check empty and clip-writing interfaces, guest mask stores of zero/one, and the native capability path.
- Imageless framebuffers named the image's full usage despite their attachment view narrowing usage through `VkImageViewUsageCreateInfo`. The framebuffer now records the returned view's actual usage, including cached views. The [VUID 04627](https://docs.vulkan.org/spec/latest/chapters/renderpass.html#VUID-VkRenderPassBeginInfo-framebuffer-04627) errors disappeared after rebuilding and reinstalling the host.
- Fixed in the subsequent diagnostic build: standalone software geometry passthrough forwarded 16 generic locations plus built-ins, exceeding `maxGeometryInputComponents=64` (VUID 06272). The bundle builder now retranslates non-XFB geometry with the union of fragment input locations (1–11 here, mask `0xffe`). Guest culling reads are tracked independently; transform-feedback jobs retain the conservative path. Jobs without the hint preserve the original behavior. A synthetic test checks the emitted input locations.
- Fixed in the subsequent diagnostic build: `R8G8B8A8_UINT` vertex fetches fed translated signed-integer inputs (VUID 08733). Pipeline variants now retype affected integer input variables and component pointers to the fetch type and bitcast loaded values back to the original register type. The fetch format retains its zero/sign extension; zero-buffer attributes also use the shader's numeric kind. `vk_spv_vertex.h` implements the rewrite. Its C regression checks both directions and whole-vector/component loads; it was compiled with the NDK and executed successfully on the POCO F5 (the host test skips without `cc`).

All 1,241 shader variants rebuilt successfully after these two fixes. The installed diagnostic APK reaches title and menus without either VUID, or any other Vulkan validation error in that phase. The guarded title-background check still fails, so these correctness fixes have not resolved the whole rendering problem. The separately stored standard root APK predates these latest interface fixes; the updated diagnostic APK is under `turnip/`.

The subsequent opening test also has zero Vulkan validation errors, but the four captures over 45 seconds remain black. The frame loop stays alive; the remaining red message is `SetRenderEnableConditional` (host draws unconditionally), which has not been established as the cause. Evidence is in `runs/interface-fixes/`, including `log-opening.txt`, `opening-45s.png` and the test report. The game was force-stopped immediately after capture. Six translator tests pass; the C signedness test passes on the device. The full suite now runs 147 tests with the same one architecture failure and three environment errors as the baseline, plus 41 skips (including the host C test without `cc`). No usable 3D or playable status is claimed.

The guarded title-background check still fails (mean 0, 0% nonblack in its ROI). Turnip is a tested backend, not a completed rendering fix or evidence of playable performance. The system-driver and Turnip screenshots are kept separately. Other games and the pinned Apple translator have not been revalidated in this session.

The latest diagnostic run reloaded `RecompTest` through Continue, Load Game and Start Game. Four opening captures across 45 seconds kept the same process ID but stayed black; the live frame loop continued. That run records only VUID 06272 (two reports) and VUID 08733 (three reports), with no viewport-mask capability error or present-submit failure. Logs report zero audio underruns; audible output has not been independently verified. The capture loop finished, the test process was stopped, and the temporary USB stay-awake setting was restored to its original value. The user requests closing the game whenever device testing does not require it, to avoid unnecessary heating.

## Missing 2D colour LUT: resolved

One guarded title-frame capture contains 52 intermediate colour/depth dumps. The title is visible in dump 33 and in the colour-composition shader's sampled input, but its pass 36 output (dump 49) is black. The shader pair is `f2fd6cfd0ff14a18` / `b41adaf519bed4dc`. A solid-fragment diagnostic covers the screen, ruling out absent fullscreen geometry. Forcing exposure to one does not recover it. The first alternative-module probe retained unused unsupported capabilities; a cleaned probe without them also fails, so that initial validation error is not treated as evidence about the shipping path.

The composition shader samples the same 256x16 RGBA8 colour LUT in two bindings. Its GPU dump is entirely black, while the matching guest storage contains 16,384 nonzero bytes. The Android initial-content decision only accepted block-compressed and 3D textures. `cpu_content_tex` now also accepts eligible CPU-filled uncompressed sampled textures, excluding depth/stencil, display/video textures, CPU-inaccessible pools, image/linear/compressible/sparse flags and storage overlapping an image already written by the GPU. This preserves GPU-produced contents rather than uploading stale CPU storage over them. No title-specific branch or permanent shader override is used.

After rebuilding/reinstalling, the log confirms upload of the actual LUT (serial 1614). The title's guarded ROI changes from mean 0 / 0% nonblack to mean 179.57 / 100% nonblack. The copyright detector now correlates edges rather than raw brightness, accepting the restored background while still rejecting a known attract-movie frame (correlation 0.008). Four opening captures across 45 seconds keep the same process and show the ship, exhaust and clouds. The game is force-stopped at capture completion; all diagnostic shader overrides are removed and the debug pipeline caches cleared.

`tests/test_vk_cpu_texture.py` extracts the actual decision and overlap helpers into a synthetic C harness. It fails on the old 2D decision, passes after the change, and checks zero storage, GPU overlap/non-overlap, depth, IMAGE, CPU_NO_ACCESS and compressed inputs. Compiled with the NDK and executed on the POCO F5. The full suite ran 148 tests, with the baseline one failure/three environment errors and 42 skips (host C compiler absent). Other titles have not been revalidated. Evidence is in `runs/title-passes/`, especially `fixed-title.png`, `opening-45s.png`, `log-opening.txt`, `lut-storage.bin`, `lut.ppm` and `statistics.json`.

## References and workflow

- [Architecture](ARCHITECTURE.md), [development guide](DEVELOPMENT_GUIDE.md), [port checklist](PORT_CHECKLIST.md).
- [Upstream NVN storage-content rules](https://github.com/seedds/nxnative/blob/main/dm/gfx/nvn/nvn_mtl.m) (`tex_storage_ok`, `tex_cpu_content`, GPU storage ownership). Only the relevant semantics were consulted; no upstream merge was performed.
- [nx2android development skill](../.claude/skills/nx2android-dev/SKILL.md), including [new profile](../.claude/skills/nx2android-dev/references/new-game-profile.md) and [device loop](../.claude/skills/nx2android-dev/references/device-loop.md).
- [Device debugging skill](../.claude/skills/switch-android-port/SKILL.md).
- [Upstream NieR evidence](https://github.com/seedds/nxnative/blob/main/dm/games/010056B015FE8000/README.md), [CPK reader](https://github.com/seedds/nxnative/blob/main/dm/gfx/tools/cpk.py), [shader split](https://github.com/seedds/nxnative/blob/main/dm/gfx/tools/shader_split.py).
- Other Switch to Android references: [LASRecompAndroid](https://github.com/mamcjr/LASRecompAndroid), [BOTWRecompAndroid](https://github.com/mamcjr/BOTWRecompAndroid).
- [POCO F5 specifications](https://www.mi.com/global/product/poco-f5/specs/).

Never commit game content, keys, signing material or local paths. Commit and push only when requested. Recheck upstream references before applying further changes; the Android fork remains independent.
