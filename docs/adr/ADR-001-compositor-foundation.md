# ADR-001: Foundation for the STAR-LabsOS Bespoke Wayland Compositor

- **Status:** Proposed — pending proof-of-concept validation
- **Date:** 2026-12-02
- **Scope:** STAR-LabsOS v0.1
- **Related documents:** [SPEC_FREEZE_v0.1.md](../../SPEC_FREEZE_v0.1.md), [DESIGN.md](../../DESIGN.md)

## 1. Context

STAR-LabsOS v0.1 requires a genuinely bespoke Wayland compositor. It must be a first-party component with its own source, versioning, policy, configuration, tests and release identity. It must not merely launch or rebrand Hyprland, Mutter/GNOME or KWin/Plasma.

Required desktop behavior includes tiling and floating windows, keyboard-first control, multiple workspaces, scratchpad, multi-output and HiDPI support, clipboard and drag-and-drop, GTK/Qt interoperability, XWayland where feasible, and a documented shell control interface.

The compositor is a critical-path subsystem. A framework may provide protocol, device, rendering and backend primitives, but STAR-LabsOS must implement and own desktop policy and integration.

## 2. Decision drivers

1. Preserve accepted Option B: truly bespoke compositor.
2. Minimize low-level Wayland, DRM/KMS and input infrastructure that must be reimplemented.
3. Keep window-management policy and desktop behavior under STAR-LabsOS control.
4. Prefer a Rust-first implementation if technical evidence supports it.
5. Provide nested development and direct DRM/KMS hardware paths.
6. Establish a credible Intel, AMD and NVIDIA qualification route.
7. Keep protocol support explicit, testable and maintainable.
8. Avoid frameworks that impose an existing desktop shell or compositor UX.

## 3. Candidates considered

### 3.1 Smithay (Rust)

Smithay is a modular Rust library providing building blocks for Wayland compositors, including backend/session handling, input, graphics/rendering infrastructure, protocol helpers and XWayland integration.

**Advantages**
- Rust implementation aligns with memory-safety goals.
- Provides infrastructure without dictating desktop shell or window-management policy.
- Offers backend and protocol building blocks for nested and direct hardware development.
- Allows STAR-LabsOS to own scene, layout, focus, workspace, scratchpad and shell integration policy.

**Costs and risks**
- Smithay is not a complete compositor; STAR-LabsOS must implement policy and scene behavior.
- Requires Rust and Wayland expertise.
- NVIDIA, multi-GPU, synchronization, suspend/resume and external displays require target-hardware validation.
- Framework upgrades may require adaptation and regression testing.

### 3.2 wlroots (C)

wlroots provides modular Wayland compositor infrastructure, including DRM/KMS, libinput, nested backends, protocol implementations, renderer abstractions and XWayland support.

**Advantages**
- Broad compositor infrastructure and established ecosystem.
- C API and direct access to lower-level system components.

**Costs and risks**
- C implementation or a foreign-function boundary if the core is Rust.
- Upstream maintenance and canonical repository location must be tracked.
- Protocol compatibility and maintenance still require project-owned tests.

### 3.3 libweston

libweston provides reusable Weston compositor infrastructure through an API for building Wayland compositors.

**Advantages**
- Reuses substantial protocol and input/output infrastructure.
- Established compositor implementation.

**Costs and risks**
- Weston-oriented architecture may constrain desired design.
- API and long-term integration suitability require evaluation.
- STAR-LabsOS must still implement its own window-management policy.

### 3.4 Direct Wayland implementation

Direct implementation offers maximum control but imposes the greatest protocol, device, buffer, rendering, synchronization and input burden. This increases security and maintenance risk and is not justified for the initial v0.1 implementation.

## 4. Decision

**Recommend Smithay as the initial compositor infrastructure foundation, conditional on successful proof-of-concept validation.**

This selects Smithay as an infrastructure library, not as the STAR-LabsOS compositor itself. STAR-LabsOS owns:
- Compositor process and product identity.
- Scene graph and window lifecycle policy.
- Tiling/floating layout algorithms.
- Focus and input policy.
- Workspace and scratchpad semantics.
- Window rules and configuration schema.
- Shell IPC/API and integration.
- Protocol support commitments and compatibility matrix.
- Test suite, packaging, release process and user documentation.

Pin the selected Smithay version and explicitly select required features. Do not enable every optional backend or protocol by default.

**Decision gate:** Smithay is not irrevocably selected until the proof-of-concept criteria in Section 7 pass. If it fails a hard requirement, reopen this ADR and compare the failing requirement against wlroots and libweston using measured evidence.

## 5. Consequences

### Positive
- Avoids reimplementing foundational Wayland and device plumbing.
- Retains first-party ownership of compositor behavior and desktop experience.
- Supports nested development before direct-hardware testing.
- Enables Rust-first implementation and testable module boundaries.

### Negative
- STAR-LabsOS still owns substantial compositor engineering.
- Smithay API/feature evolution becomes a dependency-management concern.
- NVIDIA and multi-GPU compatibility remain project qualification responsibilities.
- Bespoke compositor development materially increases schedule and maintenance risk compared with reusing an existing compositor.

### Explicit non-goals
- Reimplementing the Linux kernel graphics stack.
- Replacing systemd, logind, udev, libinput, Mesa or NVIDIA drivers.
- Guaranteeing feature parity with Hyprland, GNOME or KDE Plasma.
- Claiming production readiness from a nested demo alone.

## 6. Initial technical shape

- **Language:** Rust.
- **Framework candidate:** Smithay.
- Keep compositor policy in STAR-LabsOS modules, not hidden in shell/theme code.
- Keep the shell as a separate Wayland client process.
- Use a versioned, local-user IPC interface for desktop controls.
- Use structured logs and tracing for input, layout, rendering and protocol lifecycle events.

### Backend sequence

1. Nested development backend inside an existing Wayland/X11 session.
2. Direct DRM/KMS backend from a dedicated TTY/session on physical hardware.
3. Headless backend for deterministic CI and protocol testing where supported.

The nested backend is a development aid, not a substitute for direct-hardware validation.

### Initial subsystem boundaries

| Subsystem | STAR-LabsOS responsibility |
|---|---|
| Backend adapter | Smithay backend integration and device lifecycle |
| Protocol layer | Wayland globals, versions and client lifecycle |
| Scene | Surface tree, layer order, output scene and hit testing |
| Window manager | Tiling/floating, placement, rules and geometry |
| Focus/input | Focus policy, bindings and input routing |
| Workspace | Workspace lifecycle, output mapping and switching |
| Scratchpad | Hide/show and restore semantics |
| Renderer integration | Frame scheduling, damage, buffer import and presentation |
| IPC | Authenticated local control API |
| Configuration | Versioned configuration, validation and reload |
| Session/recovery | Startup, shutdown, lock integration and failure recovery |
| Diagnostics | Logs, traces, crash reports and support bundle |

## 7. Proof-of-concept acceptance criteria

Smithay is not accepted until a version-controlled executable and test report pass these mandatory criteria.

### 7.1 Nested backend
- Starts as a nested compositor in a supported host session.
- Creates a Wayland display and accepts a test client.
- Displays a client surface correctly.
- Handles keyboard and pointer input.
- Exits cleanly and releases nested resources.

### 7.2 Core window policy
- Supports at least two managed windows.
- Demonstrates deterministic tiling.
- Transitions a window between tiled and floating states.
- Demonstrates predictable keyboard focus movement.
- Demonstrates at least two workspaces and moving a window between them.
- Demonstrates scratchpad hide/show and restoration.

### 7.3 Protocol and shell boundary
- Runs a minimal STAR-Labs shell client as a separate process.
- Exposes only documented compositor controls over local IPC.
- Demonstrates required panel/layer surface support.
- Demonstrates clipboard transfer between two test clients.
- Records implemented and missing protocol support.

### 7.4 Direct hardware
- Starts through direct DRM/KMS on at least one Intel or AMD graphics system.
- Records GPU PCI ID, kernel, Mesa, firmware, renderer and output mode.
- Demonstrates display hotplug or documents a reproducible limitation.
- Provides a TTY recovery path if startup fails.

NVIDIA is a separate high-priority qualification gate. No NVIDIA compatibility claim follows from passing the initial proof of concept.

### 7.5 Quality
- Unit tests cover layout and workspace logic.
- Integration tests cover client lifecycle and compositor shutdown.
- Logs contain no credentials or secrets.
- Invalid configuration fails safely and reports a useful error.
- A repeatable build command and dependency lockfile are included.

## 8. Implementation plan

1. Create the compositor crate/workspace.
2. Pin Smithay and explicitly select Cargo features.
3. Build a nested backend executable.
4. Implement minimal surface handling and render a test client.
5. Add keyboard/pointer handling and focus.
6. Add tiling/floating policy.
7. Add workspaces and scratchpad.
8. Add shell client and IPC protocol.
9. Add direct DRM/KMS backend.
10. Publish proof-of-concept receipts and review this ADR.

Do not begin full greeter, installer or wallpaper integration until nested compositor criteria 7.1–7.3 pass.

## 9. Reconsideration triggers

Reopen this decision if:
- Smithay cannot meet a mandatory protocol/backend requirement without extensive project-specific forks.
- A required Fedora 45 dependency cannot be packaged or maintained acceptably.
- Direct DRM/KMS fails on supported Intel/AMD hardware after reasonable debugging.
- NVIDIA qualification reveals a blocker that cannot be addressed within project constraints.
- Upstream maintenance or licensing changes materially.
- The proof of concept demonstrates that another candidate materially reduces risk while preserving bespoke architecture.

## 10. References

- Smithay: https://github.com/Smithay/smithay
- Smithay API documentation: https://docs.rs/smithay/latest/smithay/
- Smithay Wayland helpers: https://docs.rs/smithay/latest/smithay/wayland/
- Smithay backend helpers: https://docs.rs/smithay/latest/smithay/backend/
- wlroots: https://github.com/swaywm/wlroots
- libweston: https://wayland.pages.freedesktop.org/weston/toc/libweston.html

## 11. Decision record

| Field | Value |
|---|---|
| Decision | Recommend Smithay as initial infrastructure foundation |
| Architectural ownership | STAR-LabsOS |
| Compositor type | Bespoke Wayland compositor |
| Framework status | Conditional pending proof of concept |
| Hyprland/Mutter/KWin as compositor backends | Rejected |
| Re-evaluation | After proof-of-concept results or reconsideration trigger |
