# Fedora 43 Gaming Configuration

## Target
Lenovo ThinkPad A475 — Fedora Linux 43 KDE Plasma.

## Hardware / Graphics
- AMD PRO A10-9700B
- AMD Radeon R7 Graphics (RADV CARRIZO)
- 16 GB RAM
- 1366x768
- Kernel AMDGPU
- Mesa RadeonSI
- Mesa RADV

## Gaming Packages
```bash
sudo dnf install -y steam lutris gamemode mangohud vulkan-tools mesa-dri-drivers mesa-vulkan-drivers
```

## GameMode
Final `/etc/gamemode.ini`:
```ini
[general]
desiredgov=performance
igpu_desiredgov=performance
renice=0
ioprio=0
```

Normal desktop governor remains `schedutil`; GameMode requests `performance` for gaming.

## Validation
Vulkan reported:
```text
AMD Radeon R7 Graphics (RADV CARRIZO)
driverName = radv
```

GameMode:
```text
All Tests Passed!
```

**Status: PASS — COMPLETE**
