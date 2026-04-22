# Pivot: Windows as Surfaces — SUPERSEDED 2026-04-20

> **Status:** the lateral-group + thumbtack + two-click "Pin To" + lasso plan described here is **abandoned**. Branch `6.6.3_vr_bake` was rolled back to `a7c3f2face` (pre-work-surfaces) as new baseline `6.6.3_vr_main` after WS-era code hard-froze the system on VR mode entry. Tag `archive/6.6.3_vr_bake_pre_rollback` marks the last bake commit.
>
> **Replacement direction:** natural-drag dock + stack on `feat/window_dock` off `6.6.3_vr_main`. Drag a window mostly over another → stacks; edge overlap → snap-dock side-by-side / top-bottom; drag any group member out → detaches. No radial creation, no thumbtack, no lasso.
>
> Page kept below for history of decisions and what NOT to do again.

---

**Branch:** lands incrementally onto `6.6.3_vr_bake` via per-issue PRs
**Epic:** [#1](https://github.com/Bake-Ware/kwin-vr/issues/1) — closed/stale

Work surfaces (curved UV-projection onto primitives) were an early attempt to give windows structure in space. The windows themselves are already the surfaces we need. Pinning two windows together makes the second a face on the first.

## Sequence (abandoned)

| # | Issue | What | Status |
|---|-------|------|--------|
| 1 | [#2](https://github.com/Bake-Ware/kwin-vr/issues/2) | Gut work-surface code | landed via [PR #10](https://github.com/Bake-Ware/kwin-vr/pull/10), now on archived branch |
| 2 | [#3](https://github.com/Bake-Ware/kwin-vr/issues/3) | `WindowGroup` scaffold (data model only) | landed via [PR #12](https://github.com/Bake-Ware/kwin-vr/pull/12), now on archived branch |
| 3 | [#4](https://github.com/Bake-Ware/kwin-vr/issues/4) | Pin-to-window mode | abandoned (caused freeze) |
| 4 | [#5](https://github.com/Bake-Ware/kwin-vr/issues/5) | Stack mode | rescoped under natural-drag dock plan |
| 5 | [#6](https://github.com/Bake-Ware/kwin-vr/issues/6) | Camera-pin mode (PIP-lite) | parked |
| 6 | [#7](https://github.com/Bake-Ware/kwin-vr/issues/7) | Lasso right-drag select | dropped |
| 7 | [#8](https://github.com/Bake-Ware/kwin-vr/issues/8) | Restore stashed (RadialMenu restyle + `followRecenterOnFocus`) | parked |

## Why this approach failed

WS-era code (TransformGizmo3D + curved-primitive geometry classes added in `efd102d5a9`) survived the gut PR #10 only partially. Combined with the new WindowGroup scaffold and the pin-to attempt, VR mode entry hard-froze the compositor with no QML error logs (suppressed by journald rate limit before flush). Pre-WS baseline (`a7c3f2face`) stable; post-WS scene (even after gut) unstable on the same Qt 6.11 + RADV stack.

Lesson: layered features on top of a fragile QML scene compound failure modes invisibly.

## Original decisions (for reference)

Group model was lateral (set, not tree); members siblings; centroid anchor + thumbtack handle; modes Pinned/Stacked/Camera; lasso cone-select for multi-pick; JSON kconf persistence; mutually exclusive with pseudomirror attachment.

Original details preserved in git history of this file pre-2026-04-20.
