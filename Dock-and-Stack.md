# Dock & Stack

Natural-drag window grouping for VR-floating windows. Replaces the abandoned [Pivot](Pivot-Windows-as-Surfaces) plan (lateral group + thumbtack + lasso). Shipped on `6.6.3_vr_main` via merge of `feat/window_dock` (issue [#14](https://github.com/Bake-Ware/kwin-vr/issues/14)).

## What it does

While dragging a VR-floating window, ray-pick another VR window to choose an action by where on its plane the ray hits:

| Hit zone (UV) | Action |
|---------------|--------|
| Left edge band  | **SnapLeft**  — dragged lands beside target on left, height-matched |
| Right edge band | **SnapRight** — dragged lands beside target on right, height-matched |
| Top edge band   | **SnapAbove** — dragged lands above target, width-matched |
| Bottom edge band| **SnapBelow** — dragged lands below target, width-matched |
| Center          | **Stack** — dragged lands on target's plane, cascade-offset |

`edgeBand` default `0.25` (UV fraction). A translucent telegraph ghost previews the landing rect during drag.

## Stack model

Each window tracks two properties on its `KwinTransientWindow` Node:

| Property | Type | Meaning |
|----------|------|---------|
| `stackedOnto` | Node \| null | Reference to the stack anchor (root). `null` → not stacked. |
| `stackIndex`  | int | Cascade depth. `1` = first child, increments per add. |

The "anchor" / "root" is the member with `stackedOnto === null`. All cascade math is relative to it.

### Cascade pose (target-local)

```
offset = (step * idx, -step * idx, step * idx)
step   = KWinVRConfig.zSurfaceMarginTop
```

Right + down + forward in target's local frame. Units are virtual-monitor-pixels / `ppu` (window-px-per-unit), same coord system the rest of the scene uses. Tunable via existing **Window Spacing** KCM — `zSurfaceMarginTop` already controls surface plane margin and now reuses for stack step.

Snap (L/R/A/B) lands at `z = 0` (coplanar with target). Telegraph ghost adds another `step` of z so it always clears z-fighting against both the target plane and any landed stack member.

## Flow

```
                      ┌──────────────────┐
                      │ user grabs win   │
                      └────────┬─────────┘
                               ▼
                ┌───────────────────────────┐
                │ kwinInput.leftButton=true │
                │ _dragStartedThisPress=false│
                └─────────┬─────────────────┘
                          ▼
              ┌──────────────────────────┐
              │ xray.grabbedObject set   │
              │ _dragStartedThisPress=true│
              │ if member: detach        │
              │ if root + members:       │
              │   reparent members under │
              │   grabbed (rigid drag)   │
              └──────────┬───────────────┘
                         ▼
            ┌─────────────────────────────┐
            │ each pick frame: _scan()    │
            │  → _resolveTargetWindow     │
            │  → _stackRoot (skip own)    │
            │  → recompute UV vs root     │
            │  → _setIntent + telegraph   │
            │  → surface adhesion (skate) │
            └─────────┬───────────────────┘
                      ▼
        ┌───────────────────────────────────┐
        │ release (xray.grabbedObject=null) │
        └─────┬─────────────────────────────┘
              ▼
   ┌────────────────────────┐  ┌──────────────────────────┐
   │ if intent != None:     │  │ kwinInput.leftButton=false│
   │   _commitSnap (resize, │  │ if !_dragStartedThisPress │
   │   write pose, set      │  │   → promote focused if    │
   │   stackedOnto/Index)   │  │     stacked               │
   │ _releaseStackDrag      │  └──────────────────────────┘
   │   (restore parents)    │
   └────────────────────────┘
```

## Components

### `WindowSnapManager.qml`

Owns intent state, ray-pick scanning, stack bookkeeping. Wired in `XrScene.qml` with `xray`, `picking`, `kwinInput`, and `windowsRepeater`.

Key functions:

- `_scan()` — per-pick-update target detection. UV recomputed via `target.mapPositionFromScene(pick.scenePosition)` so UV is stable across stacked overlap (different members might be the closest pick frame-to-frame).
- `_computeLandingPose(target, dragged, action, stackIdx)` — single source for telegraph + commit poses.
- `_nextStackIndex(target, dragged)` — counts existing stack-mates, excludes dragged.
- `_stackRoot(w)` — walks `stackedOnto` chain to anchor.
- `_detachFromStack(w)` — clears w's stack ref + decrements above-siblings + reposition.
- `_repositionStack(rootW)` — re-writes scene poses for every member of root's cascade.
- `promoteStackMember(w)` — member case shifts siblings down so w takes top idx; root case swaps roles with current top member, anchored at oldRoot's pose so the stack stays in place visually.
- `_captureStackDrag(grabbed)` / `_releaseStackDrag()` — group-rigid drag via Qt parenting.
- `_promoteFocusedIfStacked()` — finds the active window and promotes it.
- `_commitSnap(dragged, target, action)` — final write on release: detach prior stack, resize, position+rotation, set new stack state.

### `KwinTransientWindow.qml`

- Adds `stackedOnto: var` and `stackIndex: int` properties.
- (No focus-promote signal — the click trigger lives in `WindowSnapManager._clickWatcher`.)

### `XrScene.qml`

Telegraph ghost (`Model { source: "#Rectangle" … }`) parented under `allWindowsGrabHandle`, position bound to `snapManager.landingLocalOffset` mapped through `currentTarget` to scene, plus `+zSurfaceMarginTop` z bump to clear z-fighting.

## Interactions with the existing flow

### Detach on grab-start

A stack member grabbed → `_detachFromStack(grabbed)` runs **immediately** in the grab-watcher. Drag intent = "take this out". If the user drops on another target, snap-commit may re-stack. If they drop in space, the member stays detached (no commit needed).

### Group-rigid root drag

Only ROOTs trigger `_captureStackDrag`. Members are reparented under the grabbed root via Qt scene-graph parenting. xray moves grabbed; members follow via transform inheritance — no per-frame compute, no double-rotation when `VrFollowMode` rotates `allWindowsGrabHandle`. On release, members restored to original parent (`allWindowsGrabHandle`) preserving scene pose.

### Pseudomirror handoff

Dragging a stack root onto a pseudomirror flips `client.vr=false` on the root (existing pseudomirror reattach flow). The vr-watcher in `WindowSnapManager` catches this transition and fans out: each captured member is restored to its original parent **and** has its own `client.vr` flipped false, so KWin places every stack member onto its respective pseudomirror. No member is left mid-air.

### Click vs drag (deterministic)

No timers. Click distinguished from drag via:

- `kwinInput.leftButton` true → press: arm `_dragStartedThisPress = false`
- `xray.grabbedObject` becomes non-null → set `_dragStartedThisPress = true`
- `kwinInput.leftButton` false → release: if `!_dragStartedThisPress`, it was a click → promote focused window if stacked

`xray.grabbedObject` is the deterministic drag-start signal because `VrWindowManipulation` only grabs once KWin transitions a window into `client.move` (= drag detected). Pure click never grabs.

### Click-up promotion semantics

- Member focused on click-up → promote to top of cascade (siblings above it shift down 1)
- Root focused on click-up → swap roles with current top member; old root becomes top idx, top member becomes new root and is moved to old root's pose so the cascade stays in place visually
- Lone window (no stack relation) → no-op

## Settings

Reuses existing **Window Spacing** KCM:

| Setting | Role in dock+stack |
|---------|---------------------|
| `zSurfaceMarginTop` | Stack cascade step (x/y/z per member) + plane lift for surface adhesion |

No new entries.

## Limits / known gaps

- Multi-level stack (root stacked onto another root) is not specifically modeled. `_stackRoot` walks the chain so behavior is defined, but cascade math repositions only direct children.
- Promote-on-click does not animate — instant snap to new pose.
- Telegraph ghost uses solid `DefaultMaterial` translucent rect; styling matches the rest of the scene's debug overlays (no design pass yet).
- Stack drag of a root onto a pseudomirror sends every member to its own pseudomirror — no option yet to "keep grouped on the screen".

## File index

| File | Role |
|------|------|
| `src/plugins/vr/qml/WindowSnapManager.qml` | All snap/stack/promote/drag-follow logic |
| `src/plugins/vr/qml/KwinTransientWindow.qml` | `stackedOnto` + `stackIndex` properties |
| `src/plugins/vr/qml/XrScene.qml` | Manager wiring + telegraph ghost |
| `doc/DOCK_AND_STACK_WIP.md` | In-tree spec + implementation notes |

## See also

- [Regression Guards](Regression-Guards) — behaviors that must keep working
- [Interaction Model](Interaction-Model) — broader input + picking flow
- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — superseded plan, retained for history
