# Interaction Model

How input, selection, the transform gizmo, window snapping, and the HUD fit together on the `6.6.3_vr_bake` branch.

> **Heads up:** the `WorkSurface*` references below (§4, §5) are the code targeted for removal in [#2 Gut work-surface code](https://github.com/Bake-Ware/kwin-vr/issues/2). This page will be revised once the [pivot](Pivot-Windows-as-Surfaces) lands; selection, gizmo, picking, and HUD sections stay valid.

## 1. Input flow

All VR input routes through a single `MouseArea` in `Main.qml` driven by `KwinVrInputDevice` via `KwinVrInputFilter`. The press handler has strict priority:

```
onPressed priority:
  1. Super+Click         → selectObjectAtCursor() (toggle gizmo)
  2. Both-click (L+R)    → selectObjectAtCursor() (toggle gizmo)
  3. Release if grabbed  → cancel current grab
  4. Gizmo handle click  → start gizmo drag
  5. Meta+Click          → grabDesktop()
  6. Work surface face   → trySelectWorkSurface() (HUD bar)    [legacy]
  7. Empty space click   → grabAllIfEmptySpace() (grab everything)
  8. Radial menu         → fallback
```

Key state tracked in `Main.qml`:

| Property | Type | Purpose |
|----------|------|---------|
| `heldButtons` | int | bitwise button state — both-click detection |
| `emptySpaceGrabbed` | bool | click+hold on empty = grab all |
| `gizmoDragActive` | bool | gizmo handle being dragged |
| `bothClicked` | bool | suppress release handling after both-click / Super+click |

### Scroll behavior

`scrollGrab()` in `XrScene.qml` works on **any** grabbed object — windows, surfaces, mirrors, or the entire workspace (`allWindowsGrabHandle`). Pushes/pulls along the ray via `pickRay.grabMoveClamped()`.

## 2. Selection

Two parallel selection mechanisms:

### `selectedSurfaceId` (string) — HUD bar controls *(legacy)*

- Set by single-clicking a `WorkSurfaceFace`
- Shows the 6-button HUD control bar (Grab, Face, Scale±, Del, Dup)
- Drives `WorkSurfaceFace.selected` via delegate binding
- **Removed by pivot:** work-surface faces go away; picking retargets to windows

### `selectedNode` (Node) — universal gizmo selection

- Set by **Super+Click** or **both-click** (L+R simultaneously)
- **Toggles** — clicking already-selected deselects
- Works on windows, work surfaces, mirrors — anything in the scene
- Dynamically creates `TransformGizmo3D` parented to the selected node

Selection logic in `selectObjectAtCursor()`:

1. Walk `lastAllPicks` in distance order
2. Skip objects with `handleId` (gizmo handles)
3. Walk parent chain looking for `grabHandle`
4. Verify target under `allWindowsGrabHandle` via `isSceneObject()`
5. Toggle — if target === `selectedNode`, deselect

### Gizmo lifecycle

```javascript
onSelectedNodeChanged: {
    if (_gizmoInstance) { _gizmoInstance.destroy(); ... }
    if (selectedNode) {
        _gizmoInstance = gizmoComponent.createObject(selectedNode, {
            targetNode: selectedNode,
            isWindow: !!(selectedNode as KwinApplicationWindow),
            isFlatGeometry: isWin || (shapeType === 0)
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
| `isFlatGeometry: true` | Z translate/scale handles hidden. Z rotation kept. |

### Drag mechanics

Gizmo handles get **pick priority** — `tryGizmoHandlePress()` scans **all** picks for `handleId`, not just the closest. This means handles remain clickable even when scene geometry is in front.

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

## 4. Work surface snapping *(legacy — gutted by pivot)*

**Snap-on-release** — windows snap to faces only on grab release, not during hover.

Flow in `VrWindowManipulation.qml`:

1. During grab: `lookForScreenToPut()` detects face hover
   - Sets `_pendingSnapFace` + `_pendingSnapAppWin`
   - Sets `face.hovered = true` (visual highlight)
2. On grab release: `snapOnRelease` Connections fires
   - Calls `face.attachWindow(appWin)`
   - Clears pending state

`WorkSurfaceFace` API: `attachWindow` / `detachWindow`, `relayout` (via `WorkSurfaceLayoutEngine`), `uvToLocalPosition`. States: hovered (bright cyan), selected (blue), has windows (green), default (dim cyan). `ZStacker` for depth within a face.

Layout modes: Masonry, Grid, Stacking, Freeform, Cover.

## 5. Work surface shapes *(legacy — gutted by pivot)*

Defined as `Component` instances in `XrScene.qml`, loaded per delegate:

| Shape | Type | Faces |
|-------|------|-------|
| wsPlane | 0 | 1 front face |
| wsCube | 1 | 6 (front/back/left/right/top/bottom) |
| wsCylinder | 2 | 1 wrap face + 2 caps, ghosted cylinder |
| wsPyramid | 3 | 4 angled faces + 1 base |
| wsSphere | 4 | 6 (cube-mapped), ghosted sphere |

Ghosted geometry uses `"#18ffffff"` semi-transparent material.

## 6. HUD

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

### HUD control bar *(legacy — gutted by pivot)*

6-button bar (`wsControlsBar`) for selected work surfaces: Grab, Face Me, Scale+, Scale–, Delete, Duplicate. Model + Texture sourceItem (`Row` of rectangles). UV-based click detection in `tryClickWorkSurfaceControls()`. `pickable: visible` prevents phantom picks when hidden.

## 7. Pick system

### `VrPicking.qml`

- `rayPickAll()` each frame via `onSceneTransformChanged`
- `lastAllPicks` — all hits in distance order
- `acceptedPickObject()` — checks `onPick` convention (object can refuse)
- `hoveredObject` — first accepted pick
- `hoveredGrabHandle` — `hoveredObject?.grabHandle`

### Priority rules

1. **Gizmo handles** (`handleId`) — scanned across all picks, not just closest
2. **Objects with `onPick`** — interactive elements (windows, screens, HUD bar)
3. **`WorkSurfaceFace` models** — pickable but NO `onPick`, so they don't steal picks from windows *(legacy)*
4. **Objects without `onPick`** — accepted by default

### Conventions

- `onPick(pick): bool` — accept/refuse being picked
- `grabHandle` property — what to grab when grabbed
- `handleId` property — marks gizmo handles for priority picking
- `parent3d` property — links 2D items to 3D parent for event routing

## 8. Known issues & future work

- **Both-click (L+R) unreliable** through the VR input pipeline. Super+Click is the reliable path.
- **Occlusion / click-through.** Objects behind others can intercept clicks. Deferred bug.
- **Position persistence.** Work surface delegates always call `spaceAllocator.findFreePosition()` on creation, ignoring saved transforms *(legacy — gutted)*.
- **Radial menu visual refresh.** Covered by [#8 Restore stashed](https://github.com/Bake-Ware/kwin-vr/issues/8).
- **Window-to-face texturing.** Dead concept — replaced by windows-as-surfaces.
- **Window docking.** Delivered by the [pivot](Pivot-Windows-as-Surfaces) as group modes.

## 9. File index

| File | Role |
|------|------|
| `Main.qml` | Input handler — mouse/key, both-click, gizmo drag wiring |
| `XrScene.qml` | Main scene — selection, grab, HUD, gizmo lifecycle |
| `TransformGizmo3D.qml` | Split gizmo — move/rotate/scale handles, drag logic |
| `WorkSurfaceFace.qml` | Per-face window container *(legacy)* |
| `VrWindowManipulation.qml` | Window move / snap-on-release |
| `VrPicking.qml` | Per-frame ray picking, `onPick` convention |
| `Xray.qml` | Grab ray — relative pose tracking, push/pull |
| `VrFocusControl.qml` | Hub — picking → pointer → cursor → manipulation |
| `windowmodelfilter.{cpp,h}` | C++ filters: Primary, HUD, OSD, Transient |
| `WorkSurfaceModel` (C++) | `QAbstractListModel` — CRUD + JSON persistence *(legacy)* |
| `WorkSurfaceLayoutEngine` (C++) | QML_SINGLETON — 5 layout modes *(legacy)* |
