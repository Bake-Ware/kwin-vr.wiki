# Setup

Hub for getting kwin-vr running until an install script lands. Paths diverge by GPU vendor — pick the one matching your rig.

## Pick a path

| Rig | Page |
|-----|------|
| AMD iGPU (CachyOS laptop, RADV) | [Setup — AMD iGPU (CachyOS laptop)](Setup-AMD-iGPU-CachyOS) |
| NVIDIA + Xreal Air (USB-C DP-alt) | [Setup — NVIDIA + Xreal Air](Setup-NVIDIA-Xreal-Air) |

## Common prerequisites

- Kernel + firmware that recognize your glasses' EDID (Xreal Air reports `3318:0424`)
- Monado ≥ 25.1.0 built with the `xreal_air` driver
- Qt 6.10+ with `Quick3DXr`
- KWin 6.6.3 built from this repo with `KWIN_BUILD_VR=ON`
- OpenXR loader (`libopenxr_loader.so`)
- `org.kde.kwinvr` D-Bus service present after KWin restart

## Shared config files

| File | Purpose |
|------|---------|
| `~/.config/kwinvr` | VR plugin config — `openXrRuntimeJson`, display settings |
| `/etc/xdg/openxr/1/active_runtime.json` | System OpenXR default (symlink) |
| `/etc/udev/rules.d/70-xreal-air.rules` | hidraw permissions for Xreal Air |
| `~/.config/systemd/user/monado.service` | Monado runtime launcher |
| `~/.config/monado/config_v0.json` | Monado runtime config (does NOT pick builder — that's automatic by USB VID:PID) |

## Trigger VR mode

Three paths. Any one works.

```bash
# D-Bus
qdbus6 org.kde.kwinvr /KwinVr org.freedesktop.DBus.Properties.Set org.kde.kwinvr vrActive true

# dbus-send alternative
dbus-send --session --dest=org.kde.kwinvr --type=method_call /KwinVr \
  org.freedesktop.DBus.Properties.Set string:"org.kde.kwinvr" string:"vrActive" variant:boolean:true

# Hotkey
Ctrl+Meta+J    # default, may need to be bound in KDE shortcuts
```

## Launch scripts

[Launch Scripts](Launch-Scripts) documents two reference scripts (`start-vr.sh` / `test-vr.sh`) that wrap the above plus hidraw perms, Monado start, socket cleanup.

## Build & install (common)

```bash
cd ~/kwin-vr
git checkout 6.6.3_vr_bake
mkdir -p build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build . -j$(nproc)
sudo cmake --install .
# Apply without logout:
dbus-send --session --dest=org.kde.KWin --type=method_call /KWin org.kde.KWin.replace
```

Monado (minimal drivers, Xreal Air enabled):

```bash
git clone --depth 1 -b v25.1.0 https://gitlab.freedesktop.org/monado/monado.git monado-build
cd monado-build && mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DXRT_BUILD_DRIVER_SURVIVE=OFF -DXRT_BUILD_DRIVER_REALSENSE=OFF \
  -DXRT_BUILD_DRIVER_DEPTHAI=OFF -DXRT_BUILD_DRIVER_EUROC=OFF \
  -DXRT_BUILD_DRIVER_HANDTRACKING=OFF -DXRT_BUILD_DRIVER_TWRAP=OFF \
  -DXRT_BUILD_DRIVER_STEAMVR_LIGHTHOUSE=OFF -DXRT_BUILD_DRIVER_SIMULAVR=OFF \
  -DBUILD_DOC=OFF -Wno-dev
cmake --build . -j$(nproc)
sudo cmake --install .
```

## Status: not an install script

These pages are a holding pattern. Once the port queue stabilizes (see [Branches & Feature Delta](Branches-and-Feature-Delta)), an install script will replace them. Until then, the per-GPU pages are the source of truth.
