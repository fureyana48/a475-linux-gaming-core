# Gaming Layer Setup Procedure

## Fedora
```bash
sudo dnf install -y steam lutris gamemode mangohud vulkan-tools mesa-dri-drivers mesa-vulkan-drivers
sudo tee /etc/gamemode.ini >/dev/null <<'EOF'
[general]
desiredgov=performance
igpu_desiredgov=performance
renice=0
ioprio=0
EOF
vulkaninfo --summary 2>/dev/null | grep -E 'deviceName|driverName'
gamemoded -t
```

## Mint
```bash
sudo apt update
sudo apt install -y steam lutris gamemode mangohud vulkan-tools mesa-vulkan-drivers mesa-vulkan-drivers:i386 wine wine32 wine64 winetricks
sudo tee /etc/gamemode.ini >/dev/null <<'EOF'
[general]
desiredgov=performance
igpu_desiredgov=performance
renice=0
ioprio=0
EOF
vulkaninfo --summary 2>/dev/null | grep -E 'deviceName|driverName'
gamemoded -t
```

## Acceptance Criteria
- AMD Radeon R7 detected as Vulkan physical GPU.
- Vulkan driver reports `radv`.
- GameMode reports `All Tests Passed!`.
