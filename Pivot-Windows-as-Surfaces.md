# Pivot: Windows as Surfaces

**Branch:** lands incrementally onto `6.6.3_vr_bake` via per-issue PRs
**Epic:** [#1](https://github.com/Bake-Ware/kwin-vr/issues/1)

Work surfaces (curved UV-projection onto primitives) were an early attempt to give windows structure in space. The windows themselves are already the surfaces we need. Pinning two windows together makes the second a face on the first.

## Sequence

Each step is a build-green commit, merged in order.

| # | Issue | What | Status |
|---|-------|------|--------|
| 1 | [#2](https://github.com/Bake-Ware/kwin-vr/issues/2) | Gut work-surface code | ✅ landed via [PR #10](https://github.com/Bake-Ware/kwin-vr/pull/10) |
| 2 | [#3](https://github.com/Bake-Ware/kwin-vr/issues/3) | `WindowGroup` scaffold (data model only) | ✅ landed via [PR #12](https://github.com/Bake-Ware/kwin-vr/pull/12) |
| 3 | [#4](https://github.com/Bake-Ware/kwin-vr/issues/4) | Pin-to-window mode | next |
| 4 | [#5](https://github.com/Bake-Ware/kwin-vr/issues/5) | Stack mode | |
| 5 | [#6](https://github.com/Bake-Ware/kwin-vr/issues/6) | Camera-pin mode (PIP-lite) | |
| 6 | [#7](https://github.com/Bake-Ware/kwin-vr/issues/7) | Lasso right-drag select | |
| 7 | [#8](https://github.com/Bake-Ware/kwin-vr/issues/8) | Restore stashed (RadialMenu restyle + `followRecenterOnFocus`) | |

## Group model — lateral

Decided 2026-04-17 after the gut PR review. Overrides earlier "tree / parent = topmost" wording in #3.

- `WindowGroup` is a `Node` with members list, mode (`Pinned`/`Stacked`/`Camera`), own anchor transform (centroid), own geometry for the thumbtack handle.
- Members are siblings — no parent-child window relation. Each window orients to the camera independently.
- Always-visible thumbtack at the group anchor; drag/select target for the whole group.
- Window in at most one group (set membership, not tree).
- Wayland transients stay attached to their normal Wayland parent — group membership is a separate concern.

### Why lateral

Overloading the parent relation conflicts with the existing transient chain. Lateral keeps Wayland semantics clean and lets each window face the user independently.

## Group modes

| Mode | Behavior |
|------|----------|
| **Pinned** | Members rigid-attached to the group anchor (centroid). Drag offsets preserved at group creation. Group moves as one body via the thumbtack. |
| **Stacked** | Top-left aligned across members (reuses pseudomirror stacking values). Top window faces the camera when focused; peeks angle-offset so titlebars are visible. Click titlebar to promote, drag out to detach. |
| **Camera** | Group node sibling to `hudNode` under the XR camera. 1:1 head tracking (vs `VrFollowMode` lag). PIP-lite. |

## Lasso (cone select)

- Right-click drag draws a ghost cone from the camera, base ~0.5 m out.
- Any window plane intersecting the cone is selected.
- Release opens a selection-aware radial; lasso over an existing group offers merge / join.
- Cancel: Esc OR release outside the lasso.

## Persistence

- JSON, global (kconf store).
- Best-effort restore by binary / wm_class on session start.

## Other decisions

- Pseudomirror attachment is mutually exclusive with grouping. Drag a window onto a pseudomirror = leaves the group, becomes a normal screen-mirrored window.
- Group dissolve = members float singularly in place (no prior-pose restore).
- Radial group actions inline at top when selection > 0.

## What stayed

- `SpaceAllocator3D` — still the free-space primitive; no longer treats work surfaces as blockers.
- `VrFollowMode` — untouched; `focusOn` is central to the new flow.
- `KwinPseudoOutputMirror` — physical displays remain mirror-pinned.
- `CurvedPlaneGeometry` — HUD-only, distinct from the removed cylinder/sphere meshes.

## Scaffold (post #3)

`WindowGroup.qml` = `Node` with `groupId`, `members[]`, `mode` enum (`Pinned`/`Stacked`/`Camera`), centroid anchor + `addMember`/`removeMember`/`hasMember`/`recomputeAnchor`. `WindowGroupRegistry.qml` (singleton) = `groups[]` + `registerGroup`/`unregisterGroup`/`findById`/`findContaining`, auto-mints `wg_<ts>_<rand>` ids. `XrScene` runs an empty `Repeater3D` over the registry (parents groups under `allWindowsGrabHandle`) and exposes `Group` / `Ungroup` radial stubs that log only. Real grouping starts at #4. Single-window grouping intentionally not creatable yet — group creation lands with #7 (lasso).

## Tracked alongside

- [#11](https://github.com/Bake-Ware/kwin-vr/issues/11) — auto-floated window loses titlebar when host pseudomirror hidden. Pre-existing on `6.6.3_vr_bake`; surfaced during gut testing. Fix during or after this branch.
- [#13](https://github.com/Bake-Ware/kwin-vr/issues/13) — taskbar selection does not trigger focus pan. Pre-existing; likely fix is hooking `focusOn` to a generic `activeWindowChanged` signal. Affects regression-guards focus-pan claim.
