# Nova — STAR-LabsOS desktop shell

Nova is the planned first-party desktop shell for STAR-LabsOS. Its executable/command name is `nova`.

Nova runs as a separate Wayland client on the Horizon compositor. It is responsible for the desktop's visible shell experience and user-facing controls; it does not implement the Wayland compositor or own window-management policy.

## Planned areas

- `src/` — shell application source.
- `config/` — user and system shell settings, defaults, and schema.
- `assets/` — icons, graphics, styles, and other shell-owned assets.
- `tests/` — unit, UI, integration, and compositor-interoperability tests.
- `packaging/` — future Fedora/RPM, desktop-entry, and session integration assets.

## Planned UI responsibilities

The initial product direction includes a panel/taskbar, dock or quick-launch behavior, application launcher, workspace presentation, system tray, notifications, theme selection, and shell settings. Exact interaction and visual specifications remain subject to design and implementation review.

## Current status

Directory and architecture scaffold only. No Nova executable, stable compositor IPC contract, package, or production UI is implemented yet.
