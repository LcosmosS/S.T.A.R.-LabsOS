# STAR-LabsOS desktop shell

This directory contains the STAR-LabsOS-owned desktop shell, Nova.

Nova is a separate Wayland client process that runs on Horizon. It provides the user-facing desktop experience and communicates with the compositor through a documented, versioned local control interface.

## Ownership boundary

- Horizon owns compositor policy, window lifecycle, focus/input routing, workspaces, and output composition.
- Nova owns desktop presentation and shell interaction: panel/dock, taskbar/workspace presentation, launcher, system tray, notifications, shell settings, and related UI.

Do not move compositor policy into Nova or make the shell a compositor backend.

See [ADR-001](../docs/adr/ADR-001-compositor-foundation.md) for the compositor/shell process boundary.
