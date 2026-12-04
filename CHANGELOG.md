# Changelog

## 1.0.1 — 2026-12-04

- Prepared the first non-beta release for Fab submission.
- Updated the plugin version and added documentation and Discord support links to the plugin descriptor.
- Runtime caching behavior is unchanged from 0.1.0; no new runtime fixes are claimed.
- Added a separate UE 5.8 Win64 package alongside UE 5.7, using shared source.
- Fresh Win64 Editor, Development, and Shipping builds passed on UE 5.7.4 and UE 5.8.4 without C++ changes. The owner confirmed standalone UE 5.8 operation, reduced game-thread load, and working console toggles. See VALIDATION.md for testing scope and outstanding checks.

## 0.1.0 — 2026-10-30

Initial beta release of Simple Megaplant Optimizer, displayed in Unreal Editor as Mega Plants Bounds Cache.

- Opt-in aggregate bounds caching for stationary CPU-instanced skinned foliage using Dynamic Wind.
- Configurable padding, console controls, diagnostics, and Blueprint refresh support.
- PCG lifecycle invalidation, runtime component discovery, and preservation of external bounds overrides.
- Win64 binaries built with UE 5.7.4, changelist 51494982.
- Fresh-project PIE smoke test and enable/disable console controls verified; See VALIDATION.md for outstanding tests.
