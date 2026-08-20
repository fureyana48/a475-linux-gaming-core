# A475 Linux Gaming Core

Technical documentation for the Gaming Layer deployed on Lenovo ThinkPad A475.

## Scope
- Fedora Linux 43 KDE Plasma Desktop
- Linux Mint 22.3
- Hardware target: AMD PRO A10-9700B, Radeon R7 Graphics, 16 GB RAM

## Layer Model
```text
A475
├── Core Layer (frozen)
│   ├── Fedora 43
│   └── Mint 22.3
└── Gaming Layer
    ├── Mesa / RADV
    ├── Steam
    ├── Lutris
    ├── Wine / DXVK
    ├── GameMode
    └── MangoHud
```

**Status: COMPLETE / VALIDATED**

The Gaming Layer does not modify the frozen Core Layer.
