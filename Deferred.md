# Deferred

Scope explicitly parked. Not "won't do" — "not this branch."

See tracking issue [#9](https://github.com/Bake-Ware/kwin-vr/issues/9).

- **Tiling / grid auto-layout.** Deferred until group primitives (pin/stack/camera) are understood in use.
- **Rolodex / book stack styling.** Visual flourish beyond the simple offset stack. Add once stack UX is proven.
- **Alt-tab OSD pinned to HUD.** Tabbox is an `InternalWindow`; needs a narrow classifier that doesn't also swallow decorations.
- **Per-output hide toggle.** Today only the Virtual-T output can be hidden. Broadening is a separate design pass.
- **Monado / DRM lease cleanup.** Disabled outputs leave stale mirrors. Double-mirror bug tracked separately.
- **SBS wallpaper plugin.** Orphaned and removed from the repo. Not returning on this branch.
