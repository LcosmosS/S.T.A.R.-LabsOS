# Horizon tests

Reserved for automated tests and reproducible qualification material for the production compositor.

Expected test layers include:

- Unit tests for layout, focus, workspace, scratchpad, and configuration logic.
- Integration tests for client lifecycle, surface handling, shutdown, and IPC.
- Protocol tests for required Wayland globals and shell-facing behavior.
- Backend tests for nested, headless where supported, and direct DRM/KMS paths.
- Hardware qualification receipts recording the tested system and graphics stack.

A test directory is not evidence of passing tests. Record commands, environment details, outputs, and known limitations with each qualification result.
