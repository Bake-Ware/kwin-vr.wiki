# Setup — AMD iGPU (CachyOS laptop, sparky)

Reference rig: CachyOS laptop, AMD Radeon 680M (iGPU) + NVIDIA RTX 3050 6GB (dGPU, disabled for VR), kernel `6.19.11-1-cachyos`, Qt 6.11.0, KWin 6.6.3 custom build, Xreal Air glasses (USB `3318:0424`).

**Last tested:** 2026-04-12. **Path:** DRM leasing via RADV-only.

## Status

### Working
- Builds cleanly from `upstream-6.6.3-raw` (`cmake + make -j16`)
- VR plugin installed + loading (`org.kde.kwinvr` D-Bus service active)
- `Qt6Quick3DXr` found, `KWIN_BUILD_VR=ON`
- Monado 25.1.0 from source (minimal drivers, Xreal Air enabled)
- OpenXR runtime configured (`/usr/share/openxr/1/openxr_monado.json`)
- KWin VR kcfg points to Monado runtime JSON
- Monado detects Xreal Air (`XRT_SUCCESS`, "Xreal Air Glasses" in head role)
- DRM lease: DP-1 (Xreal Air) leasable in KWin
- Qt 6.11 grouped-property `Binding` errors patched (see list below)
- NVIDIA dGPU excluded from Monado via `VK_ICD_FILENAMES` (prevents hard freeze)
- udev rules for Xreal Air hidraw

### Not working
- **Monado compositor hangs during Vulkan init.** Even with RADV-only and `XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT=TRUE`, Monado hangs after printing compositor env and never creates the Vulkan surface. Blocks VR mode entirely on this rig.

### Suspected cause

Monado's wayland-direct compositor path must:

1. Connect to KWin's Wayland display
2. Request a DRM lease on DP-1 via `wp_drm_lease_device_v1`
3. Use `vkGetDrmDisplayEXT` to get a Vulkan display from the leased DRM fd
4. Create a swapchain on that display

Hang appears to be in step 3 or earlier. Either RADV's `VK_EXT_acquire_drm_display` hangs when the output is already in use by KWin, or the DRM lease handshake isn't completing.

### Next to investigate

1. Does RADV support `VK_EXT_acquire_drm_display`?
   ```
   vulkaninfo | grep acquire_drm
   ```
2. Is KWin advertising `wp_drm_lease_device_v1`?
   ```
   wayland-info    # or weston-info
   ```
3. Run `kwinvr-xrtest` manually to see where it blocks:
   ```
   VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json \
   XDG_RUNTIME_DIR=/run/user/1000 \
   /usr/lib/libexec/kwinvr-xrtest
   ```
4. KDE System Settings → VR → Leasable Outputs: verify DP-1 checked.
5. Try glasses as **only** output (disable eDP-1, reboot with only glasses connected) — eliminates lease negotiation.
6. Vulkan DRM display extension support:
   ```
   vulkaninfo --json | jq '.devices[0].extensions' | grep drm
   ```

## Qt 6.11 compat patches

All grouped-property `Binding { target: ...; x: ...; y: ... }` blocks converted to `target/property/value` form:

| File | Line | What |
|------|------|------|
| `VrWindowManipulation.qml` | 56 | `pointerHandler.constraint` |
| `VrRayController.qml` | 32–37 | `xray.vrRay.length / baseColor / visible` |
| `VrCursorManager.qml` | 26–45 | `cursor3d.rotation / position / visible` (2 bindings, 6 properties) |
| `VrPointerHandler.qml` | 132 | `bridge3d.pointerPosition` |
| `XrScene.qml` | 211 | `pickRay.enabled` |
| `KwinDecoratedSurfacedWindow3D.qml` | 76 | `root.itemDepth` |

## NVIDIA dGPU notes

The RTX 3050 has persistent GSP heartbeat timeouts in the kernel log. When Monado tries to use it (via NVIDIA Vulkan ICD) the system **hard freezes**. The systemd drop-in below forces RADV-only to prevent this. Troubleshoot NVIDIA without Monado running.

```ini
# ~/.config/systemd/user/monado.service.d/amd-gpu.conf
[Service]
Environment=VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json
Environment=VK_LOADER_LAYERS_DISABLE=VK_LAYER_NV_*
Environment=XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT=1
Environment=XRT_COMPOSITOR_FORCE_GPU_INDEX=0
Environment=XRT_COMPOSITOR_COMPUTE=false
```

## See also

- [Setup — NVIDIA + Xreal Air](Setup-NVIDIA-Xreal-Air) — for the NVIDIA-primary path
- [Launch Scripts](Launch-Scripts) — `start-vr.sh` wraps the start/stop cycle
- [Setup](Setup) — common prereqs + build/install
