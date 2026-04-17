# Regression Guards

Behaviors working on `6.6.3_vr_bake` that must not break as the pivot branch progresses.

- **Auto-float.** Window whose host output is hidden flips `client.vr=true` and re-places via `SpaceAllocator3D`. One-way; re-showing the host does not snap back.
- **Focus pull.** On activation (taskbar, alt+tab, gizmo), focused window slides along its cam→window ray to sibling-average depth and faces the camera. Restored on defocus.
- **Focus pan.** `VrFollowMode.focusOn(node, camera)` animates world rotation to center the focused window at `followSpeed`. Works while the normal `camera` binding is null-gated (hover/grab/menu). Re-faces the override every frame so handle rotation doesn't drift orientation. Coverage gap: taskbar activation does **not** fire it ([#13](https://github.com/Bake-Ware/kwin-vr/issues/13)) — alt+tab and gizmo selection do.
- **World grab.** Double-click empty space latches past release; any press drops. Single click+hold = press-and-hold grab.
- **Space allocator search cone capped at 90°.** No spawns behind the user.
- **Pseudo-mirror.** Un/re-registers with allocator + follow-mode on hide/show.

## Test flow

Before each build-green commit, run:

1. Enter VR
2. Spawn two terminals
3. Alt-tab between them
4. Toggle virtual display hide

Any regression here → back out before continuing.

## Open follow-ups

- [#11](https://github.com/Bake-Ware/kwin-vr/issues/11) — auto-floated window loses titlebar when host pseudomirror is hidden. Pre-existing bug; fix during or after the pivot branch.
- [#13](https://github.com/Bake-Ware/kwin-vr/issues/13) — taskbar selection does not pan focus. Pre-existing; likely fix is hooking `focusOn` to a generic `activeWindowChanged` signal.
