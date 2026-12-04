# Horizon source

Reserved for the Rust source code of the STAR-LabsOS Horizon compositor.

The implementation should be divided into explicit, testable modules for backend integration, Wayland protocol/client lifecycle, scene and surface management, window policy, focus/input, workspaces, scratchpad, rendering integration, IPC, configuration, session recovery, and diagnostics.

Keep product policy in STAR-LabsOS-owned modules. Smithay types and adapters should remain infrastructure boundaries rather than becoming the public product architecture.

No production source files have been added yet. The nested infrastructure PoC lives separately at `compositor/poc/`.
