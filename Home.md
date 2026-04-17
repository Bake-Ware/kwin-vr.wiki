# kwin-vr

KWin fork adding a VR/XR compositor mode. Foundation for a **VR-native desktop OS** — the next paradigm after terminal and 2D windowed.

## Thesis

Monitor-free personal computing. Apps in free 3D space, local or streamed, no rectangular monitor boundaries. Windows created maximize/minimize/close/snap/virtual-desktops; we need the equivalent for 3D. Meta caps you at 3 windows. SteamVR snaps to your wrist. Apple is closest but costs $3500 and weighs a pound. This runs on cheap XR glasses + an SBC in your pocket. FOSS. Compositor-level, so every Wayland app works natively.

## Design principles

1. **Monitors are dead.** Virtual monitor is backplane (spawn surface, size ref), never the stage.
2. **The HUD is home.** Viewport-locked 2D surface — taskbar, PIP, perf overlay, widgets.
3. **Physical monitors coexist gracefully.** Passthrough means both worlds visible; manage the seam.
4. **Windows are the surfaces.** Pinning windows together gives structure — no separate primitive layer. (See [pivot](Pivot-Windows-as-Surfaces).)
5. **Natural language is the OS.** LLM as a first-class interaction model.
6. **Runs on whatever you got.** Orange Pi 5B + Xreal Air up to a gaming rig. Includes Arch-in-WSL bubbling a VR shell to Windows.

## Branches

- `upstream-6.6.3-raw` — Aleksandrov's VR plugin on KWin 6.6.3 (base)
- `6.6.3_vr_bake` — integration; features merge here after test. Pivot lands incrementally per-issue (gut [#2](https://github.com/Bake-Ware/kwin-vr/issues/2) ✅, group scaffold [#3](https://github.com/Bake-Ware/kwin-vr/issues/3) ✅).

## Pages

See the sidebar. High-traffic entry points:

- [Setup](Setup) — per-GPU install paths + launch scripts (until an install script lands)
- [Interaction Model](Interaction-Model) — input ladder, selection, gizmo, picking
- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — active roadmap
- [Regression Guards](Regression-Guards) — behaviors that must not break

## Tracking

Issues labeled `epic`, `pivot`, `gut`, `feature`, `deferred`, `regression-guard`, `bug`.
Active epic: [#1 windows-as-surfaces pivot](https://github.com/Bake-Ware/kwin-vr/issues/1) — gut ✅ ([#2](https://github.com/Bake-Ware/kwin-vr/issues/2) → [PR #10](https://github.com/Bake-Ware/kwin-vr/pull/10)), scaffold ✅ ([#3](https://github.com/Bake-Ware/kwin-vr/issues/3) → [PR #12](https://github.com/Bake-Ware/kwin-vr/pull/12)). Pin-to-window mode ([#4](https://github.com/Bake-Ware/kwin-vr/issues/4)) next.
