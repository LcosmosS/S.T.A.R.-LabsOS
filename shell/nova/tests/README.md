# Nova tests

Reserved for automated tests and reproducible validation of the Nova shell.

Expected test layers include:

- Unit tests for shell state, settings, and presentation logic.
- UI/component tests for launcher, panel, dock, notifications, and settings.
- Integration tests for startup, shutdown, and shell/compositor lifecycle.
- Wayland interoperability tests against Horizon, including the documented shell-facing protocol/IPC contract.
- Accessibility, keyboard navigation, scaling, and multi-output checks.

Record test commands, runtime versions, fixtures, results, and known limitations. The presence of this directory does not imply that any tests exist or pass.
