# Setup — NVIDIA + Xreal Air

Getting VR mode working on `6.6.3_vr` with an NVIDIA GPU and Xreal Air via USB-C DP-alt.

**Tested on:** RTX 2070, NVIDIA driver 590.x, CachyOS (Arch-based), Monado v25.1.0, Qt 6.10+.

## Architecture

The `6.6.3_vr` branch uses **DRM leasing** (not the `6.5.5_vr` custodian). Flow:

1. KWin marks the glasses output **leasable** (auto-detected by EDID)
2. Monado starts in **Wayland DRM lease** mode and requests a lease from KWin
3. KWin grants the lease — Monado now owns the glasses display
4. VR mode activates via `Ctrl+Meta+J` or D-Bus

## Prerequisites

- `monado-service` at `/usr/bin/monado-service`
- OpenXR loader (`libopenxr_loader.so`)
- Monado's `xreal_air` driver compiled in (`monado-service` lists `xreal_air` builder)
- Qt6 Quick3DXr module

## Step 1 — OpenXR runtime JSON

System default at `/etc/xdg/openxr/1/active_runtime.json` may point to WiVRn. The KWin VR plugin has its own override:

```bash
kwriteconfig6 --file kwinvr --group General --key openXrRuntimeJson /usr/share/openxr/1/openxr_monado.json
```

Verify:

```bash
grep openXrRuntimeJson ~/.config/kwinvr
# openXrRuntimeJson=/usr/share/openxr/1/openxr_monado.json
```

> **Warning:** the KCM settings panel may wipe this key if you save settings. Re-add after using the settings UI.

## Step 2 — Monado systemd service

`~/.config/systemd/user/monado.service`:

```ini
[Unit]
Description=Monado OpenXR Runtime
After=graphical-session.target

[Service]
Type=simple
ExecStart=/usr/bin/monado-service
Restart=on-failure
RestartSec=3
TimeoutStopSec=5
KillMode=mixed

Environment=XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT=1
Environment=XRT_NO_STDIN=1
Environment=WMR_SLAM=false

# NVIDIA
Environment=XRT_COMPOSITOR_COMPUTE=false
Environment=XRT_COMPOSITOR_FORCE_GPU_INDEX=0
Environment=GBM_BACKEND=nvidia-drm
Environment=__GLX_VENDOR_LIBRARY_NAME=nvidia
```

| Var | Value | Why |
|-----|-------|-----|
| `XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT` | `1` | Selects `direct_wayland` target = DRM lease mode. **Correct one.** |
| `XRT_COMPOSITOR_FORCE_WAYLAND` | ❌ | Regular Wayland surface — black rectangle on monitor, not glasses. |
| `XRT_COMPOSITOR_FORCE_XCB` | ❌ | Old custodian-era workaround, incompatible with DRM leasing. |
| `XRT_COMPOSITOR_COMPUTE` | `false` | Disables compute compositor on NVIDIA |
| `XRT_COMPOSITOR_FORCE_GPU_INDEX` | `0` | Pin to primary GPU |
| `TimeoutStopSec` | `5` | Monado ignores SIGTERM while holding Vulkan/DRM. Without this: 90s logout hang. |
| `KillMode` | `mixed` | SIGTERM main, SIGKILL children after timeout |

Reload:

```bash
systemctl --user daemon-reload
```

## Step 3 — Disable the custodian (if present)

If you previously used `6.5.5_vr` with the custodian:

```bash
systemctl --user stop kwin-vr-custodian
systemctl --user disable kwin-vr-custodian
systemctl --user mask kwin-vr-custodian
```

The custodian calls `requestActivateProfile()` which doesn't exist on the upstream plugin — causes D-Bus errors.

## Step 4 — Monado config

`~/.config/monado/config_v0.json` does **not** control builder selection. Only valid `active` values are `"none"`, `"tracking"`, `"remote"`. Builder selection is automatic: if Xreal Air USB VID `3318` is present, `xreal_air` builder claims it with `estimate->certain.head = true`.

## Step 5 — USB device must be present

Xreal Air exposes both a display (DP-alt) and USB HID. Monado's `xreal_air` builder probes by VID:PID.

**Gotcha:** when glasses switch display modes (2D ↔ SBS), USB may temporarily disappear. If Monado starts while USB is gone, it falls back to "Simulated HMD". Fix: unplug + replug, then start Monado.

```bash
lsusb | grep 3318
# Bus XXX Device XXX: ID 3318:0424 Vendor Air
```

## Step 6 — Verify leasable output

```bash
qdbus6 org.kde.kwinvr /KwinVr org.kde.kwinvr.leasableOutputs
```

Expected:

```
leasable: true
leased: false
manufacturer: Nreal
model: Air
name: Unknown-2
```

Glasses typically appear as `Unknown-2` on NVIDIA USB-C DP-alt — EDID vendor/model read, but connector name isn't recognized.

## Step 7 — Start Monado

```bash
systemctl --user start monado.service
journalctl --user -u monado.service --since="-10s" --no-pager | grep -E "Selected|Using builder|vblank|DRM"
```

Expected:

```
Selected xreal_air because it was certain it could create a head
Using builder xreal_air: Xreal Air
Using DRM node /dev/dri/card1
Started vblank event thread!
```

If you see "Simulated HMD", USB is missing (step 5).

## Step 8 — Activate VR

```bash
qdbus6 org.kde.kwinvr /KwinVr org.freedesktop.DBus.Properties.Set org.kde.kwinvr vrActive true
# or Ctrl+Meta+J
qdbus6 org.kde.kwinvr /KwinVr org.kde.kwinvr.vrActive   # → true
```

## Troubleshooting

**KWin crashes on VR activation (SIGSEGV in `VrPicking.qml` / `rayPickAll`).** `VrPicking.qml` calls `xrView.rayPickAll()` during QML init before the XR session exists. If `xrCreateInstance` fails (wrong runtime, Monado down), it segfaults. Fix: ensure Monado is running and healthy **before** activating VR. Check `journalctl --user -u monado.service`.

**"Failed to connect to socket `/run/user/1000/wivrn/comp_ipc`".** OpenXR loader is using WiVRn's runtime. Fix: set `openXrRuntimeJson` in kwinvr config (Step 1).

**"Atomic modeset test failed! Invalid argument".** NVIDIA DRM atomic modeset — usually non-fatal, VR may still work. If it hangs, check NVIDIA driver version.

**Black rectangle on monitor instead of glasses.** You're using `XRT_COMPOSITOR_FORCE_WAYLAND` instead of `XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT`. Former = regular Wayland window; latter = DRM leasing.

**90-second delay on logout.** Monado doesn't handle SIGTERM cleanly. Add `TimeoutStopSec=5` and `KillMode=mixed` (Step 2).

**"No builder selected in config".** Normal — config doesn't control builder. The next line matters: "Selected xreal_air because…". If it says "Selected legacy", USB device isn't found.

## Quick start (TL;DR)

```bash
# 1. OpenXR runtime
kwriteconfig6 --file kwinvr --group General --key openXrRuntimeJson /usr/share/openxr/1/openxr_monado.json

# 2. Create ~/.config/systemd/user/monado.service (see Step 2)
#    Keys: XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT=1, TimeoutStopSec=5

# 3. Plug glasses, verify USB
lsusb | grep 3318

# 4. Start Monado
systemctl --user daemon-reload
systemctl --user start monado.service

# 5. Verify xreal_air builder selected
journalctl --user -u monado.service --since="-5s" | grep Selected

# 6. Activate
qdbus6 org.kde.kwinvr /KwinVr org.freedesktop.DBus.Properties.Set org.kde.kwinvr vrActive true
```

## See also

- [Setup — AMD iGPU](Setup-AMD-iGPU-CachyOS)
- [Launch Scripts](Launch-Scripts)
- [Setup](Setup) — common prereqs + build/install
