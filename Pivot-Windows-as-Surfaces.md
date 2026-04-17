# Pivot: Windows as Surfaces

**Branch:** `feat/windows_as_surfaces`
**Base:** `6.6.3_vr_bake` @ `95947c85b6`
**Epic:** [#1](https://github.com/Bake-Ware/kwin-vr/issues/1)

Work surfaces (curved UV-projection onto primitives) were an early attempt to give windows structure in space. The windows themselves are already the surfaces we need. Pinning two windows together makes the second one a face on the first.

## Sequence

Each step is a build-green commit.

| # | Issue | What |
|---|-------|------|
| 1 | [#2](https://github.com/Bake-Ware/kwin-vr/issues/2) | Gut work-surface code |
| 2 | [#3](https://github.com/Bake-Ware/kwin-vr/issues/3) | `WindowGroup` scaffold (data model only) |
| 3 | [#4](https://github.com/Bake-Ware/kwin-vr/issues/4) | Pin-to-window mode |
| 4 | [#5](https://github.com/Bake-Ware/kwin-vr/issues/5) | Stack mode |
| 5 | [#6](https://github.com/Bake-Ware/kwin-vr/issues/6) | Camera-pin mode (PIP-lite) |
| 6 | [#7](https://github.com/Bake-Ware/kwin-vr/issues/7) | Lasso right-drag select |
| 7 | [#8](https://github.com/Bake-Ware/kwin-vr/issues/8) | Restore stashed (RadialMenu restyle + `followRecenterOnFocus`) |

## Group modes

| Mode | Behavior |
|------|----------|
| **Pinned** | Children rigid-attached to parent's local frame. Parent is the grab handle. |
| **Stacked** | Ordered offset; only top fully visible, others peek titlebars. Click to promote, drag out to detach. |
| **Camera** | Group parent child of XR camera node. 1:1 head tracking (vs follow-mode lag). PIP-lite. |

## Design decisions

- Lasso shape: axis-aligned rect
- Group parent = topmost (closest to camera) at creation
- Stack direction: forward, parent closest
- Camera-pin default: bottom-right, 40% FOV
- Break group = children drop in place (no prior-pose restore)
- Tree not graph — window in at most one group
- Radial group actions inline at top when selection > 0

## What we kept

- `SpaceAllocator3D` — still the free-space primitive, just no longer treats work surfaces as blockers
- `VrFollowMode` — untouched; `focusOn` central to the flow
- `KwinPseudoOutputMirror` — physical displays remain mirror-pinned
