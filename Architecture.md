# Architecture

Stub. Flesh out as branches land.

## Ground truth files

- `src/plugins/vr/qml/XrScene.qml` — scene composition, delegate state machines, radial menu handlers
- `src/plugins/vr/qml/KwinApplicationWindow.qml` — per-window delegate (transient chain, face/preview props)
- `src/plugins/vr/qml/VrWindowManipulation.qml` — grab/snap pipeline, `rayPickPseudoOutput`, snap-on-release
- `src/plugins/vr/qml/KwinPseudoOutputMirror.qml` — physical/virtual output surface
- `src/plugins/vr/qml/Main.qml` — top-level input handling
- `src/plugins/vr/vrfollowmode.{cpp,h}` — `focusOn` + `onFrame` override path
- `src/plugins/vr/spaceallocator3d.{cpp,h}` — angular free-space finder
- `src/plugins/vr/windowmodelfilter.{cpp,h}` — `PrimaryWindowModelFilter` and exclusions (critical — do not break)

## Subsystems to document

- [ ] Scene composition and state-machine flow in `XrScene.qml`
- [ ] `SpaceAllocator3D` search cone + placement rules
- [ ] `VrFollowMode` — focus pan vs camera-pin distinction
- [ ] `KwinPseudoOutputMirror` — physical vs virtual output split
- [ ] `PrimaryWindowModelFilter` — what is and isn't a "window" to the VR side
- [ ] HUD surface — camera-pinned curved plane, foundation for taskbar/PIP/minimap
- [ ] `WindowGroup` — once the pivot branch lands
