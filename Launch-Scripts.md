# Launch Scripts

Two reference scripts in `/home/bake` until an install script lands. They wrap Monado start + DBus activate and handle the stop path cleanly.

## `start-vr.sh`

Fixes hidraw perms on Xreal Air, cleans stale state, starts Monado with the AMD-path env, waits for compositor init, activates VR via D-Bus. Stop mode reverses it.

```bash
#!/bin/bash
# Start KWin-VR with Xreal Air glasses
# Usage: start-vr.sh [start|stop]

ACTION="${1:-start}"

export XDG_RUNTIME_DIR=/run/user/$(id -u)
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus

stop_vr() {
    echo "Stopping VR..."
    dbus-send --session --dest=org.kde.kwinvr --type=method_call /KwinVr \
        org.freedesktop.DBus.Properties.Set string:"org.kde.kwinvr" string:"vrActive" variant:boolean:false 2>/dev/null
    pkill -9 monado-service 2>/dev/null
    sleep 1
    rm -f "$XDG_RUNTIME_DIR/monado_comp_ipc" 2>/dev/null
    systemctl --user stop monado.service monado.socket 2>/dev/null
    echo "VR stopped."
}

start_vr() {
    # Fix hidraw permissions
    for h in /dev/hidraw*; do
        vendor=$(cat /sys/class/hidraw/$(basename $h)/device/uevent 2>/dev/null | grep HID_NAME)
        if echo "$vendor" | grep -q "Vendor Air"; then
            sudo chmod 666 "$h" 2>/dev/null
        fi
    done

    stop_vr

    # Start Monado manually (socket activation deadlocks on this setup)
    echo "Starting Monado..."
    VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/radeon_icd.x86_64.json \
    VK_LOADER_LAYERS_DISABLE='VK_LAYER_NV_*' \
    XRT_COMPOSITOR_FORCE_WAYLAND_DIRECT=1 \
    XRT_COMPOSITOR_FORCE_GPU_INDEX=0 \
    XRT_COMPOSITOR_COMPUTE=false \
    WAYLAND_DISPLAY=wayland-0 \
    XRT_NO_STDIN=1 \
    monado-service &
    MONADO_PID=$!

    echo "Waiting for Monado compositor..."
    for i in $(seq 1 15); do
        if grep -q "vblank" /proc/$MONADO_PID/fd/1 2>/dev/null || \
           [ -S "$XDG_RUNTIME_DIR/monado_comp_ipc" ]; then
            break
        fi
        sleep 1
    done
    sleep 2

    echo "Activating VR mode..."
    dbus-send --session --dest=org.kde.kwinvr --type=method_call /KwinVr \
        org.freedesktop.DBus.Properties.Set string:"org.kde.kwinvr" string:"vrActive" variant:boolean:true

    echo "VR active. Use '$0 stop' to stop."
}

case "$ACTION" in
    start) start_vr ;;
    stop)  stop_vr ;;
    *)     echo "Usage: $0 [start|stop]" ;;
esac
```

### Why manual Monado launch?

Socket activation (`monado.socket`) deadlocks on the sparky laptop setup. Launching `monado-service` directly with the env inline sidesteps it. On the NVIDIA rig, prefer `systemctl --user start monado.service` (see [NVIDIA setup](Setup-NVIDIA-Xreal-Air)).

### Why `pkill -9` + `rm monado_comp_ipc`?

Monado leaves stale compositor IPC sockets on crash. `systemctl stop` alone doesn't clean them; next start fails with "socket already exists." Manual cleanup ensures idempotent restart.

## `test-vr.sh`

Timed activation — activate for N seconds, then deactivate. Useful for quick smoke tests without walking back to the keyboard.

```bash
#!/bin/bash
# Test VR with auto-shutoff after $1 seconds (default 10)
TIMEOUT=${1:-10}
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus

echo "=== Starting VR test (${TIMEOUT}s timeout) ==="

systemctl --user stop monado.service 2>/dev/null
systemctl --user restart monado.socket

dbus-send --session --dest=org.kde.kwinvr --type=method_call /KwinVr \
  org.freedesktop.DBus.Properties.Set string:"org.kde.kwinvr" string:"vrActive" variant:boolean:true

echo "VR activated, waiting ${TIMEOUT}s..."
sleep $TIMEOUT

echo "Stopping VR..."
dbus-send --session --dest=org.kde.kwinvr --type=method_call /KwinVr \
  org.freedesktop.DBus.Properties.Set string:"org.kde.kwinvr" string:"vrActive" variant:boolean:false
systemctl --user stop monado.service 2>/dev/null

echo "=== VR test complete ==="
```

Usage:

```bash
./test-vr.sh         # 10s default
./test-vr.sh 30      # 30s
```

## See also

- [Setup](Setup)
- [Setup — AMD iGPU (CachyOS laptop)](Setup-AMD-iGPU-CachyOS)
- [Setup — NVIDIA + Xreal Air](Setup-NVIDIA-Xreal-Air)
