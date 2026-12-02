# STAR-LabsOS v0.1 — Technical Design

**Status:** Architecture baseline for engineering review  
**Depends on:** `SPEC_FREEZE_v0.1.md`  
**Target:** Fedora 45 / x86_64  
**Release posture:** Private engineering build

## 1. Design objectives

STAR-LabsOS is a Fedora-based, installable desktop OS with a first-party desktop stack. Its defining technical feature is a STAR-Labs-owned Wayland compositor and shell, not a customized session assembled by launching Hyprland, Mutter or KWin.

The design separates compositor policy, shell presentation, greeter/session management, installer orchestration, hardware services and image construction. Existing Linux infrastructure should be reused where doing so does not surrender STAR-LabsOS product ownership.

## 2. System architecture

### 2.1 Layer model

1. **Firmware and hardware:** UEFI, CPU, GPU, storage, display and input devices.
2. **Fedora platform:** kernel, systemd, logind, udev, libinput, Mesa, firmware, PipeWire, NetworkManager, PAM and package services.
3. **Graphics/session foundation:** Wayland server infrastructure, DRM/KMS or nested backend, renderer and input routing.
4. **STAR-Labs compositor:** scene management, window lifecycle, focus, layouts, workspaces, scratchpad, output policy and compositor IPC.
5. **STAR-Labs shell:** panel/dock, taskbar/workspace indicator, launcher, tray, quick settings, notifications presentation, wallpaper and theme controls.
6. **System applications:** terminal, file manager, browser, settings, research tools and developer tools.
7. **Provisioning and lifecycle:** greeter, installer, first-boot setup, hardware detection, optional NVIDIA/Steam workflows and update policy.

The compositor and shell are separate processes. The compositor is responsible for display and window policy. The shell is a privileged-aware but unprivileged desktop client and must not duplicate compositor responsibilities.

### 2.2 Process and privilege boundaries

- Compositor: runs in the user graphical session with only the device/session permissions required by the selected backend.
- Shell: unprivileged user process; communicates through Wayland protocols and a narrowly scoped local IPC API.
- Greeter: delegates authentication to PAM and the selected display/session manager; it does not implement password storage or authentication.
- Installer UI: unprivileged presentation layer; privileged installation operations are delegated to established Fedora installation services.
- Hardware/first-boot service: narrow privileged operations with explicit user consent, auditable logs and idempotent actions.
- Agent integrations: no implicit root privileges; actions require user authorization and least-privilege interfaces.

## 3. Bespoke compositor design

### 3.1 Ownership

STAR-LabsOS owns compositor source, versioning, configuration schema, window-management policies, protocol support commitments, integration tests, packaging and release process. Hyprland, Mutter and KWin may be used as behavioral references, but are not runtime compositor backends for v0.1.

### 3.2 Framework strategy

Smithay (Rust) is the leading infrastructure candidate for Wayland protocol and backend/rendering building blocks. It is not a complete STAR-Labs compositor and does not supply the product's window-management behavior. The framework selection remains conditional on ADR-001 and a working proof of concept.

The compositor must keep STAR-Labs policy in project-owned modules rather than burying product behavior in framework adapters.

### 3.3 Logical modules

| Module | Responsibility |
|---|---|
| Backend adapter | Nested and direct DRM/KMS backends, session/device lifecycle |
| Protocol layer | Wayland globals, protocol versions, client lifecycle |
| Surface/scene manager | Surface trees, stacking, layer order, hit testing |
| Window manager | Tiling, floating, placement, geometry and window rules |
| Focus/input manager | Keyboard/pointer routing, focus policy and bindings |
| Workspace manager | Workspace lifecycle, output mapping and switching |
| Scratchpad manager | Hide/show, restore and focus semantics |
| Renderer integration | Buffer import, frame scheduling, damage and presentation |
| IPC service | Versioned local control interface for shell and tools |
| Configuration | Versioned config, validation, reload and defaults |
| Session/recovery | Startup, shutdown, lock integration and failure recovery |
| Diagnostics | Structured logs, tracing, crash data and support bundle |

### 3.4 Required behavior

Initial behavior must cover:
- Tiled and floating windows with deterministic layout.
- Keyboard-first focus movement and configurable bindings.
- Multiple workspaces and workspace-to-output behavior.
- Scratchpad hide/show and restore.
- Window rules and geometry constraints.
- Display configuration and output hotplug.
- Clipboard, primary selection where supported, drag-and-drop and screencopy.
- Lock-screen and notification integration points.
- XWayland where feasible, with explicit limitations.
- Recovery to TTY or a known safe session if compositor startup fails.

A protocol support matrix must record protocol name, version, implementation status, test coverage and known limitations.

### 3.5 Backend progression

1. **Nested development backend:** fast iteration inside an existing Wayland or X11 session.
2. **Direct DRM/KMS backend:** dedicated TTY/session on physical hardware.
3. **Headless backend:** deterministic CI and protocol/integration testing where supported.

Nested operation is not evidence of direct-hardware readiness.

## 4. STAR-Labs desktop shell

The shell is a separate Wayland client and should be independently restartable where possible.

### 4.1 Components

- Panel/dock with pinned and running applications.
- Taskbar and workspace indicator.
- Searchable application launcher.
- System tray/status area and quick settings.
- Notification display and history/minimal notification center.
- Theme and wallpaper controls.
- Session controls and lock/logout actions.
- Settings entry points for display, input, audio, network and appearance.
- Terminal quick-launch and terminal-centric workflow.

### 4.2 Shell/compositor interface

Use standard Wayland protocols for surfaces and presentation. Use a documented, versioned local IPC interface for compositor-specific actions such as workspace switching, window layout requests, scratchpad operations and querying permitted state.

The IPC boundary must:
- Be local-user scoped and permission checked.
- Validate every request and reject unknown versions/operations.
- Avoid exposing privileged system operations.
- Be documented with request/response schemas.
- Have integration tests independent of the shell UI.

The exact toolkit and IPC transport are open implementation decisions. Do not commit to a shell toolkit before a short prototype evaluates rendering, accessibility, packaging and maintainability.

## 5. Greeter and session management

The greeter is a branded front end, not a new authentication stack.

- Delegate authentication to PAM and established Fedora session services.
- Register STAR-LabsOS as the primary session.
- Keep credentials and authentication tokens out of shell processes and logs.
- Handle user selection, login, logout, session startup and failure.
- Provide a recovery path to a text console.
- Document display-manager integration and privilege boundaries.

Select and validate a Fedora 45-compatible display manager/session integration before implementation. The visual greeter may be bespoke while authentication remains delegated.

## 6. Installer architecture

The installer should use a STAR-Labs-owned UI/workflow over established Fedora installation and storage components. Anaconda is the initial backend candidate; verify the supported integration surface for the selected Fedora 45 build before committing.

Required stages:
1. Live-session entry.
2. Target disk selection and storage layout.
3. Encryption and boot mode choices where supported.
4. User/timezone setup.
5. Explicit destructive-operation confirmation.
6. Installation progress and structured logs.
7. Completion and reboot.

Do not reimplement partitioning, encryption or bootloader primitives without a reviewed technical reason. Support unattended Kickstart-based VM testing. A one-minute install is a stretch target and must be measured separately from first-boot and optional package/driver setup.

## 7. First boot and hardware configuration

A first-boot utility should:
- Confirm STAR-Labs session and branding.
- Offer theme selection.
- Detect GPU vendor/model and hybrid graphics.
- Offer NVIDIA driver installation with repository, licensing and Secure Boot warnings.
- Offer Steam installation.
- Offer optional research/developer package groups.
- Create user research directories.
- Provide hardware and system diagnostics.

The utility must be idempotent, log actions, distinguish required from optional packages and allow users to skip choices. Driver and Steam setup must not block initial desktop use.

## 8. Package and image composition

Maintain package manifests by purpose:

```text
packages/
  base.txt
  compositor.txt
  shell.txt
  greeter-installer.txt
  desktop-compat.txt
  science.txt
  astronomy.txt
  security.txt
  sagemath.txt
  developer.txt
  optional-gaming.txt
  optional-nvidia.txt
```

Every package entry should record package name/repository, required/optional/deferred status, reason, license/upstream, installed-size contribution where measurable, dependencies and validation test.

Do not blindly install every package group from multiple Fedora Labs. Resolve overlap and conflicts. Large tools may be optional groups or isolated environments.

### 8.1 ISO budget

Target approximately 6–7 GB. Track compressed ISO size, installed footprint, live-session memory, package group contribution, caches, documentation and duplicate dependencies. Do not remove licenses, package metadata or required runtime components merely to hit the target. If necessary, move optional groups to post-install installation and document the trade-off.

## 9. Graphics and gaming policy

Base image:
- Kernel graphics support and firmware.
- Mesa and relevant Vulkan userspace.
- Hardware detection.
- No proprietary NVIDIA driver forced into the image.

Post-install:
- NVIDIA driver option.
- Steam option.
- Multilib/Vulkan/Proton dependencies as required.
- Optional GameMode and MangoHud.

Detect exact GPU and kernel/driver combination before offering a path. Do not claim Xbox Game Pass or anti-cheat compatibility without per-title evidence.

## 10. Canonical branding and design system

- Preserve original `ascii-art.json` character data and dimensions.
- Preserve the supplied lone-star and S.T.A.R.-Labs banner image files.
- Record source hashes and hashes for every derived output.
- Do not replace canonical assets with generated approximations.

Branding placements:
- Terminal: canonical ASCII artwork and/or lone-star mark.
- Greeter: lone-star mark and wordmark/banner.
- Installer and welcome: banner/wordmark.
- Launcher: compact lone-star mark.
- Wallpaper: banner where appropriate; dedicated artwork may be authored separately.
- Boot artwork: later-stage integration after boot reliability is stable.

The signature wallpaper direction is an Aries constellation centered in the composition with a forward-facing outline of a roaring lion behind it, plus additional astronomy, physics and mathematics themes. Maintain legibility for desktop icons and panels.

Create version-controlled design tokens for colors, typography, spacing, radii, icon sizes, motion and contrast. Use the same source of truth across shell, greeter and installer.

## 11. Build pipeline and repository structure

Build in a clean Fedora 45 VM. Pin the build environment and record repository metadata. Use Kickstart, Lorax and livemedia-creator unless an ADR selects an alternative.

Suggested structure:

```text
STAR-LabsOS/
├── README.md
├── SPEC_FREEZE_v0.1.md
├── DESIGN.md
├── compositor/
├── shell/
├── greeter/
├── installer/
├── services/
├── branding/
│   ├── canonical/
│   ├── derived/
│   └── wallpapers/
├── packages/
├── ks/
├── overlay/
├── scripts/
├── tests/
├── docs/
│   ├── ADR/
│   ├── PACKAGE_POLICY.md
│   ├── DRIVER_POLICY.md
│   ├── BUILD_REPRO.md
│   ├── COMPOSITOR_PROTOCOL_MATRIX.md
│   └── HARDWARE_MATRIX.md
└── receipts/
```

Build stages:
1. Validate source tree, manifests and asset hashes.
2. Resolve package sets against pinned Fedora 45 repositories.
3. Build compositor, shell, greeter and installer packages.
4. Construct live root filesystem.
5. Generate ISO.
6. Run ISO integrity and boot checks.
7. Run automated VM install and first-boot tests.
8. Produce hashes, package inventory, logs and qualification report.

Do not build a release ISO from mutable developer workstation state.

## 12. Testing and qualification

### 12.1 Compositor test levels

- Unit: layout, focus, workspace and configuration logic.
- Protocol: client connection, surface lifecycle, output and input protocols.
- Integration: GTK/Qt clients, shell, notifications, clipboard and XWayland.
- Hardware: Intel, AMD, NVIDIA and hybrid GPU cases.
- Soak: long-running multi-window sessions, hotplug, suspend/resume and repeated app launches.
- Recovery: compositor, shell and client crashes; invalid configuration.

### 12.2 Reference hardware

| System | Role | Required evidence |
|---|---|---|
| Acer Nitro 5 AN515-57-59EY | Laptop/hybrid graphics | Exact CPU/GPU IDs, Wi-Fi, suspend/resume, internal/external display, NVIDIA path |
| iBUYPOWER Ryzen 7 / RTX 3060 Ti Lite | Desktop/discrete NVIDIA | GPU/driver, multi-monitor, Vulkan, compositor stability, Steam smoke test |

Record exact CPU, GPU PCI IDs, firmware, storage, RAM, display topology, kernel and driver versions. Capture the Acer's exact GTX model before driver qualification.

### 12.3 Installation performance protocol

Start timing at the user's final confirmation to begin installation and stop at the first successful boot to the usable STAR-Labs desktop. Report separately:
- Base install duration.
- First-boot configuration duration.
- Optional driver/software duration.
- Total elapsed time.

Run at least five trials per reference system after the workflow is stable. Report median and range with hardware/storage details. The ~60-second target must not weaken verification or disk safety.

## 13. Security boundaries

- Greeter delegates authentication to PAM/system services.
- Installer privileged actions are isolated from UI.
- Compositor runs with only required device/session permissions.
- Shell and user applications run unprivileged.
- Hardware and package-management services expose narrow, authenticated operations.
- Agent integrations run without implicit root privileges.
- Secrets are never written to logs.
- IPC endpoints enforce local-user ownership/permissions.
- Third-party repositories and proprietary packages are disclosed.

## 14. Engineering sequence

### Phase 0 — Architecture spikes
- Select compositor framework through ADR-001 and proof of concept.
- Prove nested startup and map protocol requirements.
- Prove shell-to-compositor IPC.
- Evaluate greeter and installer integration paths.
- Produce ADRs and risk register.

### Phase 1 — Minimal bootable desktop
- Fedora 45 minimal image.
- STAR-Labs compositor displays a terminal/client.
- Keyboard/pointer input and output configuration.
- Basic tiling/floating and focus.
- Minimal STAR-Labs shell panel and launcher.
- Recovery to TTY.

### Phase 2 — Desktop feature set
- Workspaces and scratchpad.
- Dock/taskbar/tray/notifications.
- Theme and wallpaper manager.
- GTK/Qt integration and XWayland decision.
- Accessibility and multi-monitor behavior.

### Phase 3 — Greeter and installer
- Branded greeter integrated with PAM/session management.
- Branded installer UI over selected Fedora backend.
- Automated install tests and recovery handling.

### Phase 4 — Research and developer profile
- Scientific, Astronomy, Security and SageMath package groups.
- Jupyter and developer environment.
- First-boot setup and research directory initialization.

### Phase 5 — Hardware and gaming qualification
- Intel/AMD baseline.
- NVIDIA opt-in driver path.
- Steam/Vulkan/Proton smoke tests.
- Suspend/resume and multi-monitor testing.

### Phase 6 — ISO qualification
- 6–7 GB budget report.
- Install-time benchmark.
- VM and both reference-system qualification.
- Asset verification.
- Build receipts and private engineering release.

## 15. Principal risks

| Risk | Impact | Mitigation |
|---|---|---|
| Bespoke compositor scope | High schedule and stability risk | Small testable increments; no premature production claims |
| NVIDIA/Wayland behavior | High compatibility risk | Exact GPU matrix, opt-in driver, recovery session and fallback TTY |
| Fedora package churn | Reproducibility risk | Pin repositories/metadata and record package NEVRAs |
| Desktop feature expectations | Scope expansion | Explicit STAR-Labs features; no parity promises |
| Research stack image size | ISO budget risk | Package tiers, overlap analysis and optional groups |
| One-minute installation | Performance risk | Defined benchmark; preserve data integrity |
| Custom installer | Data-loss/security risk | Established Fedora storage components and destructive-operation safeguards |
| Agent tooling | Privilege/security risk | Least privilege, explicit consent and auditable actions |

## 16. Definition of v0.1 success

A v0.1 engineering release is successful when:
- The image builds from documented inputs.
- It boots and installs through the STAR-Labs experience.
- The bespoke compositor and shell provide the declared minimum feature set.
- The greeter and installer behave safely.
- Scientific, astronomy, security and SageMath profiles pass representative tests.
- NVIDIA and Steam paths are optional and tested to the extent claimed.
- Canonical branding is preserved.
- ISO size and installation performance are measured.
- Release claims are backed by qualification receipts.

A bootable ISO alone is not a successful STAR-LabsOS v0.1 release.
