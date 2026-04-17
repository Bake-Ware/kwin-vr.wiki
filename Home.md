# kwin-vr

KWin fork adding a VR/XR compositor mode. Part of a larger thesis: building the compositor foundation for a **VR-native desktop OS** — the next paradigm after terminal and 2D windowed.

Not a "VR window manager." No floating plants, no fake loft apartment, no three-window cap. Virtual monitor is backplane, not stage. Windows are floating-first. Unlimited spatial real estate.

## Pages

- [Pivot: Windows as Surfaces](Pivot-Windows-as-Surfaces) — current roadmap, `feat/windows_as_surfaces` branch plan
- [Architecture](Architecture) — stub; scene composition, delegates, allocator, follow-mode, pseudo-mirror
- [Regression Guards](Regression-Guards) — behaviors that must not break
- [Deferred](Deferred) — known scope explicitly parked

## Tracking

Work is tracked in [issues](https://github.com/Bake-Ware/kwin-vr/issues) with labels:
`epic`, `pivot`, `gut`, `feature`, `deferred`, `regression-guard`.

Currently-active epic: [#1 Windows-as-surfaces pivot](https://github.com/Bake-Ware/kwin-vr/issues/1).

## Hardware target

Spectrum from Orange Pi 5B + Xreal glasses + pocket keyboard up to a gaming rig. Includes Arch-in-WSL bubbling a VR shell to Windows. Design choices must not assume a specific HMD or GPU class.
