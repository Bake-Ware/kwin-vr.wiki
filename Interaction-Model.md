# Interaction Model

> **Status 2026-04-20:** this page describes the archived `6.6.3_vr_bake` branch. The current baseline `6.6.3_vr_main` (cut from pre-work-surfaces `a7c3f2face`) is **simpler** — no `TransformGizmo3D`, no `WindowGroup`, no `selectedNode` flow, no `selectObjectAtCursor`, no auto-float, no focus pull/pan, no double-click latch grab. Sections on input ladder, picking convention, scroll/resize, pseudomirror reattach are still accurate at the file level (those QML files predate work surfaces). Sections on selection/gizmo/grouping describe lost-on-rollback behaviors and will need rewrite when re-implemented. See [Regression Guards](Regression-Guards) for what `6.6.3_vr_main` actually guarantees.
>
> **2026-04-23 update:** [Dock & Stack](Dock-and-Stack) adds natural-drag window grouping on top of `6.6.3_vr_main`. UV-banded snap actions (left/right/above/below + stack), group-rigid root drag, deterministic click-up promotion. See that page for the full model.
>
> **2026-04-23 QoL — grab-world bindings** (`feat/qol_grab_world`): empty-space mouse bindings in `Main.qml` now follow a simpler "grab-all with autorelease" model.
> - **Left-click empty, no motion → toggle grab-all (latch).** Acts like the radial's Grab All, but triggered directly. Subsequent press (anywhere) releases the latch; if the release-press lands on a window, the event is propagated so the window still receives the click.
> - **Left-click-drag empty → momentary grab-all.** Grab begins on press; release restores position-hold. Motion detected via `event.x/y` delta between press and release — any non-zero delta counts as a drag.
> - **Right-click empty → radial menu** (moved from left). `RadialMenu.qml` button count is now derived from `buttonLabels.length` so adding/removing entries doesn't require touching the Repeater model.
> - New XrScene aliases for Main.qml: `worldGrabbed` (bool, `pickRay.grabbedObject === allWindowsGrabHandle`) and `cursorHoverObject` (passthrough from `focusTracking`).
> - Window-hover clicks untouched — same `event.accepted = false` fallthrough as before.
>
> **2026-04-23 QoL — scroll on world grab** (`feat/qol_scroll_world_depth`): `scrollGrab()` in `XrScene.qml` now also moves the whole-world grab along the ray when `pickRay.grabbedObject === allWindowsGrabHandle`. Reuses the same `grabScrollSensitivity` / `grabScrollMinDistance` / `grabScrollMaxDistance` config keys as the per-window case. Resize paths (Shift/Ctrl + wheel) remain window-only — their guards on `KwinApplicationWindow` are unchanged.

How input, selection, the transform gizmo, picking, and the HUD fit together on `6.6.3_vr_bake` after the [gut PR](https://github.com/Bake-Ware/kwin-vr/pull/10) landed.

## 1. Input flow

All VR input routes through a single `MouseArea` in `Main.qml` driven by `KwinVrInputDevice` via `KwinVrInputFilter`. The press handler has strict priority:

```
onPressed priority:
  1. Toggle-grab latch active → drop grab, consume click
  2. Super+Click               → selectObjectAtCursor() (toggle gizmo)
  3. Double-click empty space  → grabAllIfEmptySpace() + latch toggle
  4. Both-click (L+R)          → openRadialMenuAtCursor()
  5. Release if grabbed        → cancel current grab
  6. Gizmo handle click        → start gizmo drag
  7. Meta+Click                → grabDesktop()
  8. Empty-space left click    → grabAllIfEmptySpace() (press-and-hold)
  9. Radial menu               → fallback
```

Key state tracked in `Main.qml`:

| Property | Type | Purpose |
|----------|------|---------|
| `heldButtons` | int | bitwise button state — both-click detection |
| `emptySpaceGrabbed` | bool | press-and-hold empty-space grab |
| `emptySpaceGrabToggled` | bool | double-click latched grab |
| `gizmoDragActive` | bool | gizmo handle being dragged |
| `bothClicked` | bool | suppress release after Super+click / both-click |

### Scroll behavior

`scrollGrab()` in `XrScene.qml` works on **any** grabbed object — windows, mirrors, or the entire workspace (`allWindowsGrabHandle`). Pushes/pulls along the ray via `pickRay.grabMoveClamped()`.

## 2. Selection

`selectedNode` (Node) — universal gizmo selection.

- Set by **Super+Click** or **both-click** (L+R simultaneously).
- **Toggles** — clicking already-selected deselects.
- Works on windows, mirrors — anything in the scene under `allWindowsGrabHandle`.
- Dynamically creates `TransformGizmo3D` parented to the selected node.

Selection logic in `selectObjectAtCursor()`:

1. Walk `lastAllPicks` in distance order.
2. Skip objects with `handleId` (gizmo handles).
3. Walk parent chain looking for `grabHandle`.
4. Verify target under `allWindowsGrabHandle` via `isSceneObject()`.
5. Toggle — if target === `selectedNode`, deselect.

### Gizmo lifecycle

```javascript
onSelectedNodeChanged: {
    if (_gizmoInstance) { _gizmoInstance.destroy(); ... }
    if (selectedNode) {
        const isWin = !!(selectedNode as KwinApplicationWindow)
        _gizmoInstance = gizmoComponent.createObject(selectedNode, {
            targetNode: selectedNode,
            isWindow: isWin,
            isFlatGeometry: isWin
        })
        if (isWin) _gizmoInstance.windowResizeRequested.connect(...)
    }
}
```

Dynamic (not `Loader3D`) because the gizmo must be **parented to the selected node** so it moves/rotates with it. `Loader3D` can't reparent its item.

## 3. `TransformGizmo3D`

Split into three widget groups around the object:

```
                    [Z Rotate - center]
                          ●
  [X Rotate]
      ●        ┌─────────────────┐
               │   Selected Obj  │
               │                 │
               └─────────────────┘
                    [Y Rotate]
                       ●
  [Move]                          [Scale]
  ↕ arrows                       □ cubes
  bottom-left                     bottom-right
```

### Handle layout

| Group | Position | Handles |
|-------|----------|---------|
| Move | `(-groupSpacing, groupOffsetY, groupOffsetZ)` | XYZ arrows (cylinder+cone) |
| Rotate X | `(-groupSpacing*1.3, 0, groupOffsetZ)` | Red disk, center-left |
| Rotate Y | `(0, groupOffsetY*0.6, groupOffsetZ)` | Green disk, center-bottom |
| Rotate Z | `(0, 0, groupOffsetZ)` | Blue disk, dead center |
| Scale | `(groupSpacing, groupOffsetY, groupOffsetZ)` | XYZ cubes + uniform center |

All handles: `depthBias: -200` (render on top), `pickable: true` (or `!root.isFlatGeometry` for Z), `handleId` property for pick-system identification.

### Context-aware behavior

| Property | Effect |
|----------|--------|
| `isWindow: true` | Scale handles emit `windowResizeRequested(dw,dh)` instead of setting `scale`. Connected to `KwinVrHelpers.windowResize()`. |
| `isFlatGeometry: true` | Z translate/scale handles hidden. Z rotation kept. Today every selectable scene object is flat (windows, mirrors). |

### Drag mechanics

Gizmo handles get **pick priority** — `tryGizmoHandlePress()` scans **all** picks for `handleId`, not just the closest. Handles remain clickable even when scene geometry is in front.

Continuous drag uses ray-plane intersection each frame:

```
Connections on pickRay.onSceneTransformChanged (enabled: gizmoDragging)
  → KwinVrHelpers.rayPlaneIntersection(ray, dragPlaneCenter, cam.forward)
  → convert to allWindowsGrabHandle space
  → transformGizmo.updateDrag(localPos)
```

Drag plane is camera-facing, fixed at the pick-hit position from drag start.

### Rotation

- Linear sensitivity: `perpDelta.length() * 1.0` degrees per world-unit
- 5° snap increments
- Quaternion from axis-angle, applied via `KwinVrHelpers.multiplyQuaternions()`

## 4. Window detach to VR

`VrWindowManipulation.qml` handles the screen ↔ VR transition:

- **Screen → VR.** `VrBarrierConstraint` watches windows being moved on a real screen. When the cursor goes `windowDetachMargin` past the screen edge, `detachWindowToVR()` fires: grab + align to ray, set `client.vr = true`, restore prior maximization.
- **VR → screen.** While a vr-floating window is grabbed, `lookForScreenToPut` per-frame ray-picks for a `KwinPseudoOutputMirror`. If found, the window's logical pointer moves to the mirror's UV coordinate, `sendClientToScreen` re-homes the window, and `client.vr = false`.

Snap-to-face is gone with the gut. There is no per-face hover preview; the only "drop here" target now is a pseudomirror.

## 5. HUD

Camera-pinned content under `hudNode` (child of `XrCamera`).

### HUD window filter (C++)

`HudWindowFilter` in `windowmodelfilter.cpp` routes window types to HUD:

| Type | Flag |
|------|------|
| Notification, CriticalNotification | `showNotifications` |
| OnScreenDisplay | `showOsd` |
| Dock, Tooltip | `showDock` |
| AppletPopup | `showAppletPopup` |
| Dialog, Splash | `showDialog` |
| Resource class contains `ksmserver` / `logout` | `showDialog` |

Transient children inherit parent routing. `PrimaryWindowModelFilter` excludes all HUD types from the 3D scene view.

Camera-pin window groups will live as siblings to `hudNode` once #6 lands.

## 6. Pick system

### `VrPicking.qml`

- `rayPickAll()` each frame via `onSceneTransformChanged`
- `lastAllPicks` — all hits in distance order
- `acceptedPickObject()` — checks `onPick` convention (object can refuse)
- `hoveredObject` — first accepted pick
- `hoveredGrabHandle` — `hoveredObject?.grabHandle`

### Priority rules

1. **Gizmo handles** (`handleId`) — scanned across all picks, not just closest.
2. **Objects with `onPick`** — interactive elements (windows, screens, HUD overlay windows).
3. **Objects without `onPick`** — accepted by default.

### Conventions

- `onPick(pick): bool` — accept/refuse being picked.
- `grabHandle` property — what to grab when grabbed.
- `handleId` property — marks gizmo handles for priority picking.
- `parent3d` property — links 2D items to 3D parent for event routing.

## 7. Radial menu

`openRadialMenuAtCursor()` walks picks for a `grabHandle` under `allWindowsGrabHandle` and stores it as `radialMenuTargetNode`. Menu items today:

- **Transform** — when there is a target, sets it as `selectedNode` (gizmo).
- **Done** — when a node is selected, clears the gizmo.
- **Group** (#3 stub) — when there is a target. Currently logs only; real flow lands with #4.
- **Ungroup** (#3 stub) — when target is in a `WindowGroupRegistry` group. Currently logs only.
- Always: **Park Ray**, **Recenter**, **Grab All**, **Follow** toggle, **Blend** toggle.

Lasso (multi-select) entries land with #7.

## 8. Known issues & future work

- **Both-click (L+R) unreliable** through some VR input pipelines. Super+Click is the reliable path.
- **Occlusion / click-through.** Objects behind others can intercept clicks. Deferred bug.
- **Auto-floated window loses titlebar** when its host pseudomirror is hidden — see [#11](https://github.com/Bake-Ware/kwin-vr/issues/11). Drag back to a pseudomirror to restore.
- **Taskbar selection does not pan focus** — see [#13](https://github.com/Bake-Ware/kwin-vr/issues/13). Alt+tab and gizmo selection do; taskbar path skips `focusOn`.
- **Radial menu visual refresh.** Covered by [#8 Restore stashed](https://github.com/Bake-Ware/kwin-vr/issues/8).
- **Window docking / grouping.** Scaffold landed ([#3](https://github.com/Bake-Ware/kwin-vr/issues/3) → [PR #12](https://github.com/Bake-Ware/kwin-vr/pull/12)) — `WindowGroup` Node + registry singleton + radial stubs (no behavior yet). Modes (`Pinned`/`Stacked`/`Camera`) and lasso land in #4–#7. See [pivot](Pivot-Windows-as-Surfaces).

## 9. File index

| File | Role |
|------|------|
| `Main.qml` | Input handler — mouse/key, both-click, gizmo drag wiring |
| `XrScene.qml` | Main scene — selection, grab, HUD, gizmo lifecycle, radial menu |
| `TransformGizmo3D.qml` | Split gizmo — move/rotate/scale handles, drag logic |
| `VrWindowManipulation.qml` | Window move + screen↔VR transition |
| `VrPicking.qml` | Per-frame ray picking, `onPick` convention |
| `Xray.qml` | Grab ray — relative pose tracking, push/pull |
| `VrFocusControl.qml` | Hub — picking → pointer → cursor → manipulation |
| `KwinPseudoOutputMirror.qml` | Physical / virtual output surface |
| `windowmodelfilter.{cpp,h}` | C++ filters: Primary, HUD, OSD, Transient |
