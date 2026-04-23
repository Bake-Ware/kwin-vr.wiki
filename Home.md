# kwin-vr

KWin fork adding a VR/XR compositor mode. Foundation for a **VR-native desktop OS** — the next paradigm after terminal and 2D windowed.

## Thesis

Monitor-free personal computing. Apps in free 3D space, local or streamed, no rectangular monitor boundaries. Windows created maximize/minimize/close/snap/virtual-desktops; we need the equivalent for 3D. Meta caps you at 3 windows. SteamVR snaps to your wrist. Apple is closest but costs $3500 and weighs a pound. This runs on cheap XR glasses + an SBC in your pocket. FOSS. Compositor-level, so every Wayland app works natively.

## Design principles

1. **Monitors are dead.** Virtual monitor is backplane (spawn surface, size ref), never the stage.
2. **The HUD is home.** Viewport-locked 2D surface — taskbar, PIP, perf overlay, widgets.
3. **Physical monitors coexist gracefully.** Passthrough means both worlds visible; manage the seam.
4. **Windows are the surfaces.** Pinning windows together gives structure — no separate primitive layer.
5. **Natural language is the OS.** LLM as a first-class interaction model.
6. **Runs on whatever you got.** Orange Pi 5B + Xreal Air up to a gaming rig. Includes Arch-in-WSL bubbling a VR shell to Windows.

## Branches

- `upstream-6.6.3-raw` — Aleksandrov's VR plugin on KWin 6.6.3 (base)
- **`6.6.3_vr_main`** — current known-good baseline. Cut from `a7c3f2face` (last commit before work surfaces). Stable, autostarts, fast. New work branches here.
- `6.6.3_vr_bake` — **archived**. Prior integration branch; rolled back 2026-04-20 after work-surfaces-era QML stress hard-froze the system on VR mode entry. Tag `archive/6.6.3_vr_bake_pre_rollback` marks the last commit (`acba70807b`, PR #12 head) for reference. Do not merge into main.

## Pages

See the sidebar. High-traffic entry points:

- [Setup](Setup) — per-GPU install paths + launch scripts
- [Regression Guards](Regression-Guards) — behaviors that must not break on `6.6.3_vr_main`
- [Branches & Feature Delta](Branches-and-Feature-Delta) — port queue + workflow
- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — **superseded**, kept for history

## Tracking

Issues labeled `epic`, `pivot`, `gut`, `feature`, `deferred`, `regression-guard`, `bug`.

Pivot epic [#1](https://github.com/Bake-Ware/kwin-vr/issues/1) and the WindowGroup/lateral plan are dead. Replaced by **natural-drag dock + stack** ([#14](https://github.com/Bake-Ware/kwin-vr/issues/14)) — shipped on `6.6.3_vr_main` via `feat/window_dock`. Drag a window mostly over another → stacks; edge overlap → snap-dock; drag any member out → detaches. See [Dock & Stack](Dock-and-Stack) for the full model. Issues #4–#8 stale; close or rewrite.
