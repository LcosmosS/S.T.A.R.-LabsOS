# Nova source

Reserved for the Nova shell application source and its internal modules.

Keep the shell as an independently launched Wayland client. Source modules should separate application lifecycle, Wayland client integration, panel/dock, launcher, taskbar/workspace presentation, system tray, notifications, settings, and theme handling as those features are designed.

The implementation language, UI toolkit, crate/package boundaries, and public module APIs have not yet been frozen. The command name is `nova`; this scaffold does not provide that executable.
