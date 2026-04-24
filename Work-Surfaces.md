# Work Surfaces

> **Status 2026-04-23:** design doc for `feat/work_surfaces` — not yet implemented. Supersedes the "snapped groups share curvature" scoping question that came out of the grab-world QoL pass. Reintroduces a group-as-container concept on top of the Dock & Stack snap model; **not** a revival of the earlier [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) plan (that one was lateral-group + TransformGizmo-based and is archived).

## Motivation

Dock & Stack (#14) ships snap/stack positioning but no persistent group concept — each window remembers only its `stackedOnto` ref, and docked windows share nothing but adjacency. That's a dead-end for three things users want together:

1. **Clustered drag.** Grabbing one window of a docked cluster should move the whole cluster rigidly.
2. **Shared curvature.** Docked/stacked windows should curve as one surface; individual curvature is a valid override, not the default.
3. **Group-level controls.** Close-all, flatten-group, relayout, move-as-one — these need a group noun.

The expedient path (propagate curvature through `stackedOnto` chains) only covers stacks, not docks. A real group requires explicit membership.

## Data model

### `WorkSurface`

New QML `Node` type. Ephemeral — created on first snap/stack of two solo windows, dissolved when membership drops to 1.

Properties:

| Property | Type | Purpose |
|----------|------|---------|
| `id` | string | Stable identifier for logging / telemetry only |
| `curvature` | real | Group-level curvature value (0.0–6.0, same units as `hudCurvature`) |
| `width`, `height` | real | Surface bounding extents in world units — derived from members' combined bounding box |
| `members` | list&lt;KwinApplicationWindow&gt; | Ordered membership list. Order matters for dock layout + bisection topology |
| `adjacency` | object | Map `windowId → [neighborId, edge]` — tracks which window is snapped to which on which side. Needed for bisection |
| `transform` | (implicit) | The surface Node's own position/rotation = the rigid group transform. Members pose relative to this |

### Window-side additions

On each `KwinApplicationWindow` (or its wrapper):

| Property | Type | Purpose |
|----------|------|---------|
| `workSurface` | WorkSurface or null | Null = solo window. Set on join, cleared on dissolve/detach |
| `surfaceUv` | vector2d | `(u, v)` position of window center on surface's manifold, 0..1 |
| `curvatureOverride` | real or null | Per-window curvature override. Null = follow surface |

### Curvature resolution

Effective curvature for a window's `CurvedPlaneGeometry`:

```
curvatureOverride ?? (workSurface ? workSurface.curvature : KWinVRConfig.defaultWindowCurvature)
```

Three-tier fallback: window → surface → global default.

## UV projection

Windows are rendered as curved planes **lying on the surface's manifold** — they are "chips" glued to the work surface at their UV location, oriented tangent to the surface at that point.

Concretely:
- `WorkSurface` defines a curved sheet of `width × height` with `curvature` arc angle.
- Each member window's world pose is derived from the surface's manifold evaluated at `surfaceUv`:
  - Position = surface's point-on-manifold at (u, v)
  - Rotation = surface's tangent frame at (u, v)
- Each window still uses its own `CurvedPlaneGeometry` (width, height, curvature), so the curve is continuous across the group — adjacent windows share the local curvature direction and appear as one bent canvas.

**Not** a true single-geometry composite (that would require a shader compositing multiple KWin thumbnails onto one mesh — expensive, out of scope). The "UV projection" is positional + rotational alignment of independent per-window geometries onto a shared virtual manifold. Visually indistinguishable at reasonable scales.

## Lifecycle

### Creation

Trigger: successful snap or stack between two **solo** windows A, B.

1. Instantiate `WorkSurface` S with `curvature = KWinVRConfig.defaultWindowCurvature`.
2. Compute bounding box → set `width`, `height`.
3. Assign UV positions to A and B based on their world positions → bounding-box local.
4. Set `A.workSurface = S`, `B.workSurface = S`.
5. Record adjacency edge `A↔B` with the snap side.
6. S's transform inherits the target window's world pose (so "target wins" = cluster anchors at target).

### Merge

Trigger: snap/stack between a solo window and a grouped window, or between two grouped windows.

- **Solo → grouped:** solo joins target's surface. New adjacency edge added. UV recomputed for the joiner only.
- **Grouped → grouped:** source surface dissolves; all its members migrate to target's surface. Target wins curvature, transform, and identity. Adjacency graph of source is added to target's.

### Detach

Trigger: a group member is dragged out and released in empty space (no snap target) **or** is closed.

1. Remove window from surface's `members` and `adjacency`.
2. Clear window's `workSurface` and `surfaceUv`.
3. If surface has 1 member left → dissolve (see below).
4. Else → run **bisection** on remaining adjacency graph.

### Bisection

Bisection runs on the surface's adjacency graph after a member leaves. Compute connected components:

- **One component** → surface continues with remaining members.
- **N components** → pick one (largest, or the one containing original transform anchor) as the continuing surface. Create N-1 new surfaces, one per other component. Each new surface:
  - Inherits parent surface's curvature.
  - Members have their `workSurface` reassigned.
  - Transform anchor = component's geometrically central member (or first member in order).
  - New adjacency = subgraph of parent's adjacency restricted to this component's members.

**Edge cases to test in v1** (user explicitly wants bisection in first pass for shakedown):

- Linear chain A-B-C, B closes → {A}, {C} both dissolve (solo surfaces are no-op), A and C become solo.
- Linear chain A-B-C-D, B closes → {A} dissolves, {C,D} continues.
- T-shape: B docked below A, C docked right of A, D stacked on A. A closes → {B}, {C}, {D}-stack (if D had siblings). All components form new surfaces or dissolve.
- Stack-only: A with stack [B, C, D]. A closes → stack promotes B to root (existing behavior), surface persists with {B, C, D}.
- Mixed: A docked left of B, C stacked on B. B closes → {A} solo, {C} solo (stack promotes C to root first → same as removing B entirely).

### Dissolution

When members.length drops to 1:
- The remaining window has its `workSurface` cleared, becomes solo.
- Its `surfaceUv` cleared.
- Its `curvatureOverride` is **preserved** (user-set overrides survive dissolution; the "default follow-surface" path simply no longer applies).
- Surface Node destroyed.

## Drag semantics

Two drag modes, user-selectable per-drag:

| Gesture | Behavior |
|---------|----------|
| Plain drag on window body | **Group rigid drag.** Entire surface transform moves. Members reparented under the grabbed window for the drag (same pattern as current stack-drag `_stackDragMembers`), restored on release. Snap re-evaluation applies to the **whole surface** vs other targets. |
| Shift+drag on window body | **Detach drag.** Window pulls out of the surface. On release in empty space → becomes solo (+ bisection on source). On release over a new snap target → normal snap flow (+ bisection on source if source still has >1 after removal). |
| Drag on dedicated handle (see control bar below) | Group rigid drag, regardless of modifier. Redundant-but-explicit path for users who don't want modifiers. |

Solo windows keep their existing single-window drag semantics — Shift is a no-op until they're in a surface.

## Control bar

A theme-styled control strip at the bottom edge of every window (solo or grouped). Always visible. Matches the user's KDE Plasma theme via `PlasmaComponents3` / `PlasmaCore` imports — same widgets used by the system everywhere else, so visual language stays consistent.

### Contents (v1)

Left → right:

1. **Drag handle** — grip icon, thick-cursor affordance. Dragging it = group-rigid drag (or window drag if solo).
2. **Curvature slider** — `PlasmaComponents3.Slider`, range 0.0–6.0, live-binds to effective curvature. On change:
   - If window is solo → sets `curvatureOverride`.
   - If window is in surface → by default sets the **surface curvature** (group-coherent intent). Alt-held during drag → sets window-local `curvatureOverride` instead. Tiny toggle next to slider switches the default mode if needed.
3. **Flatten** button (group context only) — resets surface curvature to 0 and clears all member overrides.
4. **Detach** button (group context only) — explicit pull-out-of-group action, equivalent to Shift+drag + release in empty space.
5. **Close** — standard close action (redundant with decorator close, but useful for undecorated windows).

### Placement

- Bar rendered in world space as part of the window's own geometry, below the window plane.
- Height: ~24 world-px at default ppu (tunable via `windowControlBarHeight` kcfg).
- Inherits window's curvature (lies on same manifold tangent).
- For stacked windows: control bar shown **only on the top-of-stack window** (siblings hidden). Stack siblings share the visible bar since they share the surface.
- For docked clusters: each window in the cluster gets its own bar (they're side-by-side, not overlapping).

### Theme sourcing

```qml
import org.kde.plasma.components as PlasmaComponents3
import org.kde.plasma.core as PlasmaCore
import org.kde.kirigami as Kirigami
```

Colors from `Kirigami.Theme`. Icons from `Kirigami.Icon` (system theme). Slider + buttons from `PlasmaComponents3`. No custom styling — the bar should look like a Plasma panel strip.

## Config keys

New kcfg entries in `kwinvr.kcfg`:

```xml
<entry name="defaultWindowCurvature" type="Double">
  <label>Default curvature for VR windows and work surfaces</label>
  <default>0.0</default>
  <min>0.0</min>
  <max>6.0</max>
</entry>

<entry name="windowControlBarHeight" type="Int">
  <label>Height of the per-window VR control bar in display pixels</label>
  <default>24</default>
  <min>16</min>
  <max>48</max>
</entry>

<entry name="workSurfaceGroupDragModifier" type="String">
  <label>Modifier key for detach-drag vs group-drag (one of: Shift, Ctrl, Alt, Meta)</label>
  <default>Shift</default>
</entry>
```

The grab-world QoL's `grabScroll*` keys continue to apply to both per-window and whole-world depth; they do not interact with curvature.

## Files to touch / create

**New:**
- `src/plugins/vr/qml/WorkSurface.qml` — the Node type + registry logic.
- `src/plugins/vr/qml/WindowControlBar.qml` — theme-styled control strip.

**Modified:**
- `src/plugins/vr/qml/XrScene.qml` — host a `WorkSurfaceRegistry` singleton. Update `cursorHoverObject`/`grab()` paths to be surface-aware (grab of a member → grab of the surface node).
- `src/plugins/vr/qml/WindowSnapManager.qml` — on snap apply, call into registry to join/merge/create. Teach snap evaluation to use surface bounding box (not single-window bbox) when the dragged thing is a surface member.
- `src/plugins/vr/qml/KwinSurfacedWindow3D.qml`, `src/plugins/vr/qml/KwinDecoratedSurfacedWindow3D.qml` — swap flat geometry for `CurvedPlaneGeometry` bound to effective curvature. Add the control bar at bottom. Add `surfaceUv` pose derivation when `workSurface` is set.
- `src/plugins/vr/qml/Main.qml` — Alt+wheel handler for window curvature override, Alt+Shift+wheel for surface.
- `src/plugins/vr/kwinvr.kcfg` — new entries.
- `src/plugins/vr/kcm/ui/` — default curvature spinbox + control bar height spinbox in appearance tab.

**Tests:**
- Add unit tests for `WorkSurfaceRegistry.bisect()` with the T-shape + mixed cases from the lifecycle section. Pure QML logic, should be straightforward with `autotests/`.

## Phases

### Phase 1 (ships as `feat/work_surfaces`)

- WorkSurface node + registry + lifecycle (create/merge/detach/bisect/dissolve).
- Curvature rendering on windows (flat delegates → curved).
- Default curvature kcfg + resolve chain.
- Group-rigid drag on plain grab; detach via Shift+drag.
- Control bar with: drag handle, curvature slider, flatten, detach, close.
- Alt+wheel / Alt+Shift+wheel.
- Bisection in **first pass** for shakedown.

### Phase 2 (follow-up)

- Persist per-window `curvatureOverride` across sessions (keyed by window resourceClass/resourceName).
- Snap preview telegraph shows surface-level outline, not single-window landing size.
- Nested surfaces (surface-in-surface) if layouts demand it.
- Control bar at **group level** (one bar for the whole surface, not per-window) as an option — useful for tight docked clusters.

## Open questions

- **UV recompute on layout change.** When user drags a docked chain's middle element, how do UVs of adjacent members shift? Probably: hold neighbor UVs fixed in surface space, let dragged element freely move, on release re-snap its UV to adjacency-implied position. Needs prototype.
- **Control bar hit-testing vs window body.** The bar lives below the window plane. Pickray hits — are bar widgets their own pick objects or part of window node? Probably separate `Node` siblings with their own `grabHandle: null` so they participate in the pick-test but don't trigger the grab-window path.
- **Slider in VR.** Plasma slider drag UX in VR — need to make sure `PlasmaComponents3.Slider` handles VR pointer events cleanly. Fallback: custom VR-friendly slider widget with the same visual style if stock one misbehaves.
- **Stack curvature.** When windows are stacked (cascade offset), curvature along the cascade axis gets weird. Maybe stacks flatten automatically? Or the cascade offsets are applied in surface-local tangent space? Flag for testing.

## Cross-links

- [Dock and Stack](Dock-and-Stack) — the snap model this builds on.
- [Interaction Model](Interaction-Model) — mouse/scroll bindings that will extend for curvature gestures.
- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — archived earlier attempt, **not** what this is.
