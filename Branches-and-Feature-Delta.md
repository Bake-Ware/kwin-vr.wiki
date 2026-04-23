# Branches & Feature Delta

How features move between branches and why we don't bulk-port.

## Branches

| Branch | Role |
|--------|------|
| `upstream-6.6.3-raw` | Aleksandrov's VR plugin on KWin 6.6.3 + Bake's SBS wallpaper plugin (base) |
| `6.5.5_vr` | Bake's 13 feature commits on KWin 6.5.5 (source) |
| **`6.6.3_vr_main`** | **Current integration baseline.** Cut from `a7c3f2face` (pre-work-surfaces) as known-good after VR-mode freeze rollback 2026-04-20. New feature branches start here. |
| `6.6.3_vr_bake` | **Archived.** Prior integration branch; rolled back due to WS-era QML stress freezing VR mode entry. Tag `archive/6.6.3_vr_bake_pre_rollback` marks the last commit (`acba70807b`, PR #12 head). Do not merge into main. |

## Workflow

Each feature ports in isolation using git worktrees:

1. **Branch** — create `vr_<ID>` (e.g. `vr_A9`) from `upstream-6.6.3-raw`
2. **Port** — implement feature on that branch
3. **PR** — open against `6.6.3_vr_bake` (or `upstream-6.6.3-raw` for the first)
4. **Review** — Bake reviews the diff, understands every change
5. **Test** — Bake builds and tests with glasses on the CachyOS rig
6. **Merge** — merge to `6.6.3_vr_bake` once confirmed working
7. **Next** — next feature branches from the updated `6.6.3_vr_bake`

`6.6.3_vr_bake` stays stable at all times. If a feature breaks VR, we know exactly which branch introduced it. Features depending on earlier ones (e.g. A2 PIP depends on A9 shortcuts) branch from `6.6.3_vr_bake` after their dependency merges.

### Why not bulk port

VR features can't be verified by tests or type-checking alone — they require physically wearing the glasses. A broken feature buried in 104 changed files is a debugging nightmare. **One feature at a time = one variable at a time.**

## Priority legend

- 🔴 Port now — needed for daily use
- 🟡 Port soon — quality of life, workflow depends on it
- 🟢 Port later — nice to have
- ⚪ Skip/deprecated — 6.6.3_vr handles differently or no longer needed
- ✔️ Complete — ported and tested

## Port queue

Features in port order. Each includes branch name, deps, touched files.

### Active

| # | ID | Name | Branch | Depends | Pri | Status |
|---|----|----|-------|---------|-----|--------|
| 1 | A9 | VR shortcuts component | `vr_A9` | — | 🔴 | not started |
| 2 | A5 | Shift+Arrow resize while grabbing | `vr_A5` | A9 | 🔴 | not started |
| 3 | A6 | Window curvature defaults + per-window | `vr_A6` | A9 | 🔴 | not started |
| 4 | B3 | Vulkan RHI dmabuf import fix | `vr_B3` | — | 🔴 | test first — may not be needed on 6.6.3 |
| 5 | D10 | Scroll-while-grabbed depth control | `vr_D10` | A5 | 🔴 | not started |
| 6 | A13 | Click toggle mode | `vr_A13` | — | 🟡 | not started |
| 7 | A14 | Empty-space drag moves all windows | `vr_A14` | — | 🟡 | not started |
| 8 | A12 | Workspace distance slider | `vr_A12` | — | 🟡 | not started |
| 9 | A16 | Head-as-mouse cursor lock | `vr_A16` | A9 | 🟡 | not started |
| 10 | A2 | PIP (Picture-in-Picture) | `vr_A2` | A9, A6 | 🟡 | not started |
| 11 | A1 | Vignette overlay | `vr_A1` | — | 🟡 | not started |
| 12 | A3 | Radial menu | `vr_A3` | A9 | 🟡 | not started |
| 13 | A10 | Window controls toolbar | `vr_A10` | A6, A2 | 🟡 | not started |
| 14 | A7 | Window position persistence | `vr_A7` | — | 🟡 | not started |
| 15 | A17 | MangoHud-style sysinfo HUD | `vr_A17` | — | 🟢 | not started |
| 16 | A15 | Immersive mode | `vr_A15` | A2, A6 | 🟢 | not started |
| 17 | B1 | VR profile system | `vr_B1` | DRM-lease research | 🟡 | blocked |
| 18 | B2 | Xreal hot-plug reliability | `vr_B2` | B1 | 🟡 | not started |

### Parked / later

| ID | Name | Pri | Deps |
|----|------|-----|------|
| D7 | VinYET focus occlusion | 🟡 | — |
| D8 | Focus-distance pull | 🟡 | — |
| D9 | Work surfaces | ⚪ | superseded by pivot |
| D1 | Spatial window decomposition | 🟢 | A6 |
| D2 | SSH / custom window transport | 🟡 | core stable |
| D3 | Eye tracking (ESP32-S3) | 🔴 | Monado gaze |
| D4 | Gaze-driven foveated streaming | 🟢 | D3 + D2 |
| D5 | Remote host visual identity | 🟢 | D2 |
| D6 | Keyboard-only spatial positioning | 🟡 | A9 |
| D11 | Per-headset auto-start | 🟡 | B1 |
| D12 | SBS stereo wallpaper | ✔️ | on upstream-6.6.3-raw |
| C1 | Install script | 🟢 | all features stable |
| C4 | Udev rules | 🟡 | — |
| C7 | Monado Xreal patches | 🟡 | test vanilla first |

### Complete (on `upstream-6.6.3-raw`)

| ID | Name |
|----|------|
| A4 | Pointer offset |
| A8 | Gaze reclaim |
| D12 | SBS wallpaper plugin |

### Complete (on `6.6.3_vr_main`)

| ID | Name |
|----|------|
| #14 | [Dock & Stack](Dock-and-Stack) |

## Shared files map

Files touched by multiple features. When porting, add only the lines for the current feature — later features will add theirs.

| File | Features |
|------|---------|
| `Main.qml` | A9, A5, A6, A13, A14, A16, A2, A3, A15 |
| `XrScene.qml` | A5, A6, A14, A16, A2, A1, A3, A10, A7, A15, A17 |
| `Xray.qml` | A5, A6, A7, D10 |
| `kwinvr.kcfg` | A6, A13, A14, A1, A15, A17, B1 |
| `kwinvr.cpp/h` | B3, B1, B2 |
| `CMakeLists.txt` | A6, A13, A1, A2/A10, A17, B1 |
| `GeneralSetup.qml` | A6, A14, A1 |

## kcfg entries by feature

| Feature | Entries |
|---------|---------|
| A6 | `defaultCurvature` |
| A13 | `leftClickToggle`, `middleClickToggle`, `rightClickToggle` |
| A14 | `emptySpaceDragMovesWindows` |
| A1 | `vignetteEnabled`, `vignetteFadeWidth` |
| A15 | `immersiveMode`, `hudDistanceFraction`, `hudVerticalAngle`, `hudScale` |
| A17 | `sysInfoEnabled`, `sysInfoPositionX/Y`, `sysInfoDistance`, `sysInfoWidth` |
| B1 | `autoStart` |
| D10 | `scrollGrabDepthEnabled` |

## Open questions

1. **DRM leasing overlap** — how does upstream Display Leasing interact with B1 profile system? Research before porting B1.
2. **B3 needed?** — test `upstream-6.6.3-raw` on CachyOS rig first. If windows render in VR, B3 can be skipped.
3. **Monado vanilla** — does CachyOS rig work without the Xreal Air patch?
4. **Qt 6.11** — does it fix the dmabuf/Vulkan RHI issues B3 patches around?

## Relationship to the pivot (now superseded)

The pivot ([Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces)) was abandoned 2026-04-20 after the rollback. Status:

- **D9 Work surfaces** — dead. Gut landed in PR #10 on the archived bake branch. Pre-WS `6.6.3_vr_main` baseline never had work surfaces in the first place.
- **A3 Radial menu** — present in the pre-WS source. Restyle work parked.
- **Natural-drag dock + stack** ([#14](https://github.com/Bake-Ware/kwin-vr/issues/14)) — ✔️ merged to `6.6.3_vr_main`. `feat/window_dock` keeps for branch history. See [Dock & Stack](Dock-and-Stack).
- Other features remain as listed in the port queue — re-baseline against `6.6.3_vr_main` (smaller surface area than archived bake).
