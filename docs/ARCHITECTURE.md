# Gaming Layer Architecture

The A475 uses a layered configuration model:

1. Core Layer — frozen OS/system baseline.
2. Gaming Layer — gaming runtime and performance tooling.
3. Future workload layers — optional and independently versioned.

The Gaming Layer uses the AMDGPU kernel driver, Mesa RadeonSI OpenGL, and Mesa RADV Vulkan stack.

Primary runtimes:
- Steam
- Lutris
- Wine
- DXVK

Performance:
- GameMode
- MangoHud
