# Validation and release checklist

## 1.0.1 release preparation — 2026-12-04

- Version metadata updated to 1.0.1, beta flag removed, and documentation/support URLs added. Runtime C++ source is unchanged from 0.1.0.
- Fresh UE 5.7.4 Win64 BuildPlugin: SUCCESS for UnrealEditor Development, UnrealGame Development, and UnrealGame Shipping using Visual Studio 2022 toolchain 14.44.35229 and Windows SDK 10.0.22621.0.
- The owner reports no bug reports received since the beta. This does not verify the outstanding runtime cases below.
- Fresh UE 5.8.4 (changelist 58902052) Win64 BuildPlugin: SUCCESS for UnrealEditor Development, UnrealGame Development, and UnrealGame Shipping with the same runtime source, toolchain 14.44.35229 and Windows SDK 10.0.22621.0. No C++ compatibility changes were needed.
- On 2026-12-04, the owner confirmed successful project building and standalone operation in the copied UE 5.8 MegaPlantOP demo, reduced game-thread load with caching, and working off/on console toggles. Its runtime source was hash-verified against the repository and both binary packages. The tested project retains 0.1.0 metadata; 1.0.1 changes version/documentation metadata, not runtime code.
- The owner observed approximately 11 ms in the UE 5.7 scene versus 25 ms in UE 5.8 for a draw-related timing. The exact metric and cause have not been established; this is not a controlled benchmark or evidence of a cache regression. Configuration/engine comparisons remain separate work.
- Standalone Editor-launched testing does not establish packaged-game runtime correctness; that and the edge cases below remain unverified.
- Fab submission is being prepared; no Fab approval or publication is claimed.

## Extraction

- Extracted from the existing UE 5.7 MinimapSystem bounds-cache implementation on 2026-10-30.
- Added standalone module, settings, and world subsystem; no minimap, navigation, vehicle, quest, or UI dependency.
- Original minimap implementation remains in place.
- Standalone Unreal Automation Tool BuildPlugin: SUCCESS (2026-10-30). Compiled Win64 UnrealEditor Development, UnrealGame Development, and UnrealGame Shipping with UE 5.7.4 (changelist 51494982), Visual Studio 2022 toolchain 14.44.35229 and Windows SDK 10.0.22621.0. No minimap module was included in the build host.
- Fresh-project PIE smoke test completed on 2026-10-30 in MegaPlantOP using the precompiled Win64 plugin and matching UE 5.7.4 engine. The user reported successful testing and working console controls.
- Reviewed Output Log evidence from Foliage_Test: four eligible Dynamic Wind components, with instance counts 17,907 / 17,546 / 17,549 / 17,600. Enabling cached all four; disabling changed PreviousCached=4 to CurrentCached=0; re-enabling cached all four again. The log also shows startup using ProjectSetting=On and ConsoleOverride=-1.
- Packaged-game runtime testing and the edge cases below remain unverified. Original integrated-plugin performance measurements are not fresh standalone performance measurements.

## Tests still required in the fresh project

- Check actor/component exclusion tags and existing external overrides.
- Check World Partition stream-in/out and PCG regeneration, cancellation, and cleanup.
- Check custom same-count instance edits followed by Blueprint refresh.
- Capture other hardware/scene details and fresh measurements before making standalone performance claims.

Compilation alone does not establish runtime performance, visual correctness, platform compatibility beyond the compiled target, or FAB readiness.

