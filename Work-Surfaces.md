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

## Control tab

A theme-styled folder-tab widget at the **top-right** of every window and every surface. Sits above the window/surface top edge, short (not full-width), right-justified, shaped like a file-folder tab. Always visible. Applied unconditionally by the VR wrapper to all windows — SSD-decorated, Wayland-native borderless, everything — so behavior is consistent regardless of client decoration preference. The wrapper treats VR mode as its own UX layer.

Matches the user's KDE Plasma theme via `PlasmaComponents3` / `PlasmaCore` / `Kirigami` imports — no custom styling, system theme Just Works.

### Contents (identical for window-tab and group-tab)

Left → right:

1. **Grip** — large handle icon on the left side of the tab. Together with any non-icon pixel on the tab, this area = drag affordance.
2. **Curvature button** (`∿`) — click opens a slider popup. Slider popup live-binds to the curvature value this tab controls (window override for window-tab, surface curvature for group-tab).
3. *(future)* **Transparency button** (`◫`) — same popup-slider pattern as curvature.
4. *(future)* **PIP button** (`□`) — click opens a 4-corner picker. Pick corner → pin window as PIP to that viewport corner.
5. *(future)* **Pin button** — toggles window/group pin state.

Tab width is content-driven. Today it fits grip + one button; grows as future buttons land.

**Close is NOT on the tab.** Close stays on the existing SSD decoration (for decorated windows) and the radial menu path. Borderless windows without SSD close can still be closed via radial/keybind — explicitly accepted.

### Drag affordance

- Any non-icon pixel on the tab = drag handle.
- Grip icon is a visual hint for the draggable region, not a separate hit target.
- Dragging a window-tab = drags that window. If the window is in a surface, Shift during drag detaches; plain drag = group-rigid drag of the surface (carries siblings).
- Dragging a group-tab = group-rigid drag of the surface, always. No per-window detach from group-tab.

### Curvature resolution (final)

- **Window-tab slider** → sets that window's `curvatureOverride` only. Never touches surface or siblings.
- **Group-tab slider** → sets surface curvature AND clears all member windows' overrides. "Flatten to surface" is implicit in adjusting the group slider. No separate flatten button needed — setting the group value IS flattening.

This gives the "what you set is what changes" invariant — no hidden modifiers, no Alt-held behavior.

### Placement

- Tab rendered as a child `Node` of the window delegate (for window-tab) or the surface node (for group-tab).
- Positioned at top-right of its owner's bounding rect in local space.
- Height: `KWinVRConfig.windowControlTabHeight` world-px (default 28).
- Width: content-driven, capped at `windowControlTabMaxWidth` (default 180 px).
- Rides the curve — its own geometry bends with the owner's curvature tangent at the top edge.
- Stack siblings: tab shown only on the top-of-stack window (siblings are occluded by cascade anyway).
- Group-tab only exists when `surface.members.length > 1`. Single-member surfaces show only their window-tab.

### Pickray + hit-testing

- Tab is a separate pickable `Node` sibling of the window plane, with its own `grabHandle: null` semantics (non-icon area → falls through to drag, icon regions → absorb click for button action).
- Button popups (curvature slider, PIP picker) are additional Nodes instantiated on click, anchored to the tab, dismissed on click-outside or second click on their originating button.
- PlasmaComponents3.Slider VR-cooperation is the main risk — flagged as open question #3; fallback is a custom slider widget using same Kirigami.Theme colors.

## Config keys

New kcfg entries in `kwinvr.kcfg`:

```xml
<entry name="defaultWindowCurvature" type="Double">
  <label>Default curvature for VR windows and work surfaces</label>
  <default>0.0</default>
  <min>0.0</min>
  <max>6.0</max>
</entry>

<entry name="windowControlTabHeight" type="Int">
  <label>Height of the per-window/group VR control tab in display pixels</label>
  <default>28</default>
  <min>20</min>
  <max>48</max>
</entry>

<entry name="windowControlTabMaxWidth" type="Int">
  <label>Maximum width of the VR control tab in display pixels</label>
  <default>180</default>
  <min>120</min>
  <max>320</max>
</entry>

<entry name="workSurfaceGroupDragModifier" type="String">
  <label>Modifier key for detach-drag vs group-drag (one of: Shift, Ctrl, Alt, Meta)</label>
  <default>Shift</default>
</entry>
```

The grab-world QoL's `grabScroll*` keys continue to apply to both per-window and whole-world depth; they do not interact with curvature.

## Files to touch / create

**New:**
- `src/plugins/vr/qml/WorkSurface.qml` — the Node type + per-instance lifecycle.
- `src/plugins/vr/qml/WorkSurfaceRegistry.qml` — scene-level singleton hosting all active surfaces, with join/merge/detach/bisect/dissolve logic.
- `src/plugins/vr/qml/WindowControlTab.qml` — theme-styled folder tab. Used for both window-tab and group-tab (parameterized by scope).
- `src/plugins/vr/qml/CurvatureSliderPopup.qml` — Plasma slider popup anchored to the curvature button.

**Modified:**
- `src/plugins/vr/qml/XrScene.qml` — host `WorkSurfaceRegistry`. Update `cursorHoverObject`/`grab()` paths to be surface-aware (grab of a member with plain drag → grab the surface node).
- `src/plugins/vr/qml/WindowSnapManager.qml` — on snap apply, call into registry. Teach snap evaluation to use surface bounding box when dragged thing is a surface member. Detach on Shift+drag.
- `src/plugins/vr/qml/KwinSurfacedWindow3D.qml`, `src/plugins/vr/qml/KwinDecoratedSurfacedWindow3D.qml` — swap flat geometry for `CurvedPlaneGeometry` bound to effective curvature. Instantiate `WindowControlTab` as a child Node at top-right. Derive local pose from `workSurface.surfaceUv` when surface-parented.
- `src/plugins/vr/qml/Main.qml` — Alt+wheel on hovered window cycles through curvature values (quick-adjust without opening tab slider).
- `src/plugins/vr/kwinvr.kcfg` — new entries (see Config keys section).
- `src/plugins/vr/kcm/ui/` — default curvature spinbox + tab size spinboxes in appearance tab.

**Tests:**
- Add unit tests for `WorkSurfaceRegistry.bisect()` with the T-shape + mixed cases from the lifecycle section. Pure QML logic, should be straightforward with `autotests/`.

## Phases

### Phase 1 (ships as `feat/work_surfaces`)

- WorkSurface node + registry + lifecycle (create/merge/detach/bisect/dissolve).
- Curvature rendering on windows (flat delegates → curved).
- Default curvature kcfg + resolve chain (window override → surface → global default).
- Group-rigid drag on plain grab; detach via Shift+drag on window body.
- Control tab at top-right (identical spec for window-tab and group-tab): grip + curvature button + slider popup.
- Alt+wheel on hovered window = quick curvature nudge (bypasses popup).
- Bisection in **first pass** for shakedown — linear, T-shape, mixed-dock-stack cases all exercised.

### Phase 2 (follow-up)

- Transparency, PIP corner selector, pin buttons on the tab (design stub already in place).
- Slide-together on middle-detach (windows animate closed over the gap).
- Persist per-window `curvatureOverride` across sessions (keyed by resourceClass/resourceName).
- Snap preview telegraph shows surface-level outline, not single-window landing size.
- Nested surfaces (surface-in-surface) if layouts demand it.

## Resolved decisions (2026-04-23)

- **UV recompute on detach.** Other members stay put; UV recomputes for dragged element only, on release. Phase 2 considers "slide together" close-the-gap animation.
- **Control tab hit-testing.** Separate Node siblings of the window plane with non-icon area falling through to drag, icon regions absorbing clicks for actions.
- **Plasma slider in VR.** Flagged as open risk — fallback is a custom widget with `Kirigami.Theme` colors if stock one misbehaves in VR pointer space.
- **Stack cascade + curvature.** Cascade offsets applied in surface-local tangent frame at the stack base's UV, so cascades bend with the manifold.
- **Unconditional tab decoration.** VR wrapper adds the top-right tab to all windows regardless of client SSD preference. Close stays on decoration (or radial) — not duplicated on the tab.
- **Tab identical for solo and grouped windows.** No context-dependent buttons. Group-tab is a separate tab anchored to the surface bbox, shown only when members > 1.
- **Curvature semantics.** Window-tab slider sets window override only. Group-tab slider sets surface curvature AND clears member overrides. No modifiers, no hidden state.

## Cross-links

- [Dock and Stack](Dock-and-Stack) — the snap model this builds on.
- [Interaction Model](Interaction-Model) — mouse/scroll bindings that will extend for curvature gestures.
- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — archived earlier attempt, **not** what this is.
