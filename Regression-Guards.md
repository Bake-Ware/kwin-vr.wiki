# Regression Guards

Behaviors working on `6.6.3_vr_main` (cut from `a7c3f2face`, pre-work-surfaces) that must not break as new work lands.

## Active guards

- **VR mode entry stability.** Compositor must not freeze when toggling VR mode. Smoke-test after every additive change to the QML scene — pre-WS baseline is the floor, do not regress.
- **Window scroll-depth.** Scroll wheel pushes/pulls grabbed detached windows along the ray. Clamped to configurable min/max distance via `pickRay.grabMoveClamped()`.
- **Window resize via modifier+scroll.** Shift+scroll = horizontal, Ctrl+scroll = vertical. Calls `KwinVrHelpers.windowResize()` on the grabbed VR window.
- **Pinch-to-resize.** `KwinVrInputFilter` pinch gestures uniform-scale the grabbed window.
- **Reattach to pseudomirror.** A grabbed VR-floating window dropped onto a `KwinPseudoOutputMirror` becomes screen-mirrored again (`client.vr = false`).
- **VrScreenFrame pickable.** Display frames intercept the pick ray so reattach works.
- **outputMap on Repeater3D.** `findPseudoOutputByOutput` works even when a pseudomirror is hidden (`parent: null`).

### Dock & Stack ([#14](https://github.com/Bake-Ware/kwin-vr/issues/14))

- **Snap action by ray UV.** Edge band → SnapLeft/Right/Above/Below; center → Stack. Telegraph ghost previews landing rect; release commits.
- **UV stable across stacked overlap.** UV computed via `pick.scenePosition` mapped to root's local frame, not raw `pick.uvPosition`, so action does not flip when ray crosses stack members.
- **Stack cascade reuses `zSurfaceMarginTop`.** Step is the existing surface-margin setting; no new kcfg.
- **Snap (L/R/A/B) lands at z=0.** Coplanar with target. Telegraph adds extra `step` in z to clear z-fighting.
- **Group-rigid root drag.** Grabbing a stack root reparents members under it via Qt scene graph. Members follow xray naturally; restored to `allWindowsGrabHandle` on release. Members never reparented when grabbing a stack member (member-grab = single detach).
- **Detach on grab-start.** Grabbing a stacked member immediately clears its `stackedOnto` and decrements above-siblings. Drop in space stays detached; drop on a target may re-stack via commit.
- **Click-up promotes deterministically.** `kwinInput.leftButton` true→false with no intervening `xray.grabbedObject` set = click. Promotes the focused window if stacked. No timers.
- **Stack-to-pseudomirror handoff.** A stack root flipped to `client.vr=false` (dropped on a pseudomirror) fans every member to its own pseudomirror via `client.vr=false` after restoring parents — no member orbiting in space.

## Test flow

Before each build-green commit, run:

1. Toggle VR mode on. Confirm scene loads, no freeze, autostarts within ~5s.
2. Spawn two terminals.
3. Grab one, scroll-push/pull, modifier+scroll resize.
4. Drag it back onto the virtual display mirror — confirm reattach.
5. Toggle VR mode off + on again. No leak, no slowdown.

Any regression here → back out before continuing.

## Lost behaviors (re-implementable on `6.6.3_vr_main`)

These existed on the archived `6.6.3_vr_bake` branch but are NOT on `6.6.3_vr_main`. Re-build cleanly when needed; do not cherry-pick:

- Auto-float on hidden output (windows from a hidden virtual display render nowhere).
- Focus pull / focus pan on activation (taskbar/alt+tab focus does not slide-to-front).
- Empty-space double-click toggle latch grab.
- TransformGizmo3D and the universal-selection gizmo flow.
- WindowGroup data scaffold + registry singleton.
- HUD surface (verify presence on main before relying on it; was part of post-WS work).

## Open follow-ups

- [#11](https://github.com/Bake-Ware/kwin-vr/issues/11) — auto-floated window loses titlebar when host pseudomirror is hidden. Closed-as-stale on rollback (relies on auto-float, which is gone). Re-file if/when auto-float is re-implemented.
- [#13](https://github.com/Bake-Ware/kwin-vr/issues/13) — taskbar selection does not pan focus. Closed-as-stale (focus pan is gone). Re-file alongside focus-pan re-implementation.
