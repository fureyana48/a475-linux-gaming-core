# Linux Mint 22.3 Gaming Configuration

## Target
Lenovo ThinkPad A475 — Linux Mint 22.3.

## Hardware / Graphics
- AMD PRO A10-9700B
- AMD Radeon R7 Graphics (RADV CARRIZO)
- 16 GB RAM
- RADV Vulkan

## Gaming Packages
```bash
sudo apt update
sudo apt install -y steam lutris gamemode mangohud vulkan-tools mesa-vulkan-drivers mesa-vulkan-drivers:i386 wine wine32 wine64 winetricks
```

## GameMode
Mint initially had no `/etc/gamemode.ini`. Final configuration:
```ini
[general]
desiredgov=performance
igpu_desiredgov=performance
renice=0
ioprio=0
```

## Final Observed Versions
- Steam 1:1.0.0.79~ds-2
- Lutris 0.5.14-2
- GameMode 1.8.1-2build1
- MangoHud 0.6.9.1-2build1
- Mesa Vulkan 25.2.8-0ubuntu0.24.04.2
- Wine 9.0~repack-4build3
- Wine32/Wine64 9.0~repack-4build3
- Winetricks 20240105-2

## Validation
```text
AMD Radeon R7 Graphics (RADV CARRIZO)
driverName = radv
All Tests Passed!
```

**Status: PASS — COMPLETE**
