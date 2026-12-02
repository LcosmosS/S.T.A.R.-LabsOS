# STAR-LabsOS v0.1 — Specification Freeze

**Status:** Proposed freeze — architecture decision accepted; implementation details remain subject to validation  
**Product name:** STAR-LabsOS  
**Version:** 0.1  
**Architecture target:** x86_64  
**Base distribution:** Fedora 45  
**Release posture:** Private engineering release first  
**Document role:** Normative product and requirements baseline

## 1. Product identity and purpose

STAR-LabsOS is an independent Fedora-based desktop operating system for scientific research, astronomy, mathematical computation, security research, software development, and general desktop use.

The name is derived from **S.T.A.R.-Labs — Symbolic Topological Arithmetic Relativity**, the user's separate research project. STAR-LabsOS is a distinct operating-system project. The shared name establishes provenance and branding; it does not make the OS a component of, or require the OS to implement, the mathematical research project.

The distribution must provide a coherent, branded desktop rather than a lightly themed Fedora spin.

## 2. Normative language

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are used as requirement strengths.

## 3. Frozen product decisions

The following decisions are accepted for v0.1:

1. Fedora 45 is the base distribution.
2. The target is a bootable, installable x86_64 live ISO.
3. STAR-LabsOS will implement a **truly bespoke Wayland compositor**.
4. The compositor and desktop shell are STAR-LabsOS-owned components. Hyprland, Mutter/GNOME, and KWin/Plasma are reference points for capabilities and interaction patterns, not the v0.1 compositor backends.
5. The desktop experience combines keyboard-driven tiling and workspace workflows with conventional desktop affordances associated with KDE Plasma and GNOME.
6. The distribution includes a research-oriented software profile combining Fedora Scientific Lab, Fedora Astronomy Lab, Fedora Security Lab, and SageMath, subject to package availability, licensing, dependency and image-size review.
7. NVIDIA proprietary drivers and Steam are opt-in post-install components, not forced into the base image.
8. The distribution uses the user's supplied canonical branding assets without redrawing or silently replacing them.
9. ISO size target is approximately 6–7 GB.
10. Installation-time target is approximately one minute, treated as a measured stretch target rather than a guarantee.
11. Builds must be reproducible to the extent supported by the Fedora build inputs and tooling, with manifests, hashes, build logs and qualification receipts.
12. The first release is a private engineering build. Public release follows qualification.

## 4. Product requirements

### 4.1 Base OS and boot

- MUST use Fedora 45 x86_64 as the v0.1 base.
- MUST boot on UEFI systems.
- SHOULD support legacy boot only if it does not materially complicate the initial release.
- MUST provide a live environment and an installation path.
- MUST record the Fedora release, repository state, package NEVRAs, build inputs and resulting ISO SHA-256.
- MUST NOT silently drift to a later Fedora release during a v0.1 build.
- MUST document lifecycle/EOL implications and establish a migration plan before the project adopts a later Fedora base.

### 4.2 STAR-Labs compositor

- MUST be an independently implemented Wayland compositor with STAR-LabsOS-owned source code and release/version identity.
- MUST NOT simply launch or rebrand Hyprland, Mutter, or KWin as the compositor.
- MUST provide window creation, mapping, focus, stacking, geometry, output management, input routing and session lifecycle.
- MUST support both tiling and floating windows.
- MUST provide keyboard-driven control and configurable keybindings.
- MUST provide multiple workspaces, workspace switching and workspace-to-output behavior.
- MUST provide scratchpad functionality.
- MUST support common Wayland client protocols needed by a practical desktop, with a documented protocol support matrix.
- MUST support GTK and Qt application interoperability through standard Wayland protocols and documented compatibility paths.
- MUST provide clipboard, primary selection where supported, drag-and-drop, screenshots/screencopy, notifications integration, lock-screen integration and display configuration.
- MUST support XWayland for legacy applications where feasible; limitations must be documented.
- MUST provide robust crash handling and a recovery path to a text console or fallback session.
- MUST have automated protocol, lifecycle and regression tests before being designated production-ready.

**Implementation foundation:** Smithay (Rust) is the leading candidate framework for protocol, backend and rendering infrastructure. This is a technical recommendation, not a frozen dependency. A short architecture spike must compare Smithay with viable alternatives and record the decision before implementation is committed. Framework use is compatible with a bespoke compositor: STAR-LabsOS owns the compositor policy, behavior, integration, source and release.

### 4.3 Desktop shell and interaction model

The STAR-Labs shell is a separate, branded desktop component integrated with the compositor.

It MUST provide:
- A dock or panel with pinned and running applications.
- A taskbar/workspace indicator.
- An application launcher with search.
- A system tray/status area and quick settings.
- Window actions including close, minimize and maximize where supported by the shell/compositor window model.
- Notifications and notification history or a documented minimal notification experience.
- Theme switching and wallpaper selection.
- Settings entry points for displays, input, audio, networking and appearance, using suitable system services.
- A terminal-centric workflow and fast terminal launch.

It SHOULD provide:
- Omarchy-inspired workflow conventions without copying Arch-specific assumptions.
- A scratchpad UI and quick-drop launcher behavior.
- Consistent keyboard and pointer workflows.
- Accessibility support, including keyboard navigation, readable contrast and scalable UI.
- A shell API or documented IPC boundary so the shell can evolve independently of the compositor.

The shell MUST NOT be mistaken for a second compositor. The compositor owns display/window policy; the shell owns panels, launcher, notifications presentation and desktop controls.

### 4.4 Greeter and session management

- MUST provide a custom STAR-Labs-branded graphical greeter.
- MUST use a secure, established system session/login mechanism rather than implementing password authentication from scratch.
- MUST support user selection, password authentication, session startup and logout.
- MUST expose the STAR-Labs session as the primary session.
- MUST provide safe failure behavior if the compositor or shell fails.
- MUST not expose passwords or authentication tokens to shell processes or logs.
- MUST document display-manager/session integration and privilege boundaries.

A custom visual greeter is in scope; a novel authentication stack is not.

### 4.5 Installer

- MUST provide a STAR-Labs-branded installation experience.
- MUST install the tested Fedora-based system image to supported local storage.
- MUST support UEFI installation, bootloader setup, user creation and storage selection.
- MUST clearly identify destructive disk operations and require explicit confirmation.
- MUST provide installation logs and actionable failure reporting.
- MUST support offline installation of the base system; optional packages and drivers may require network access.
- SHOULD use established Fedora installation and storage components behind a STAR-Labs-owned UI/workflow where feasible.
- MUST NOT reimplement partitioning, encryption or bootloader primitives without a compelling, reviewed reason.

The installer frontend is bespoke in identity and workflow. Its underlying installation engine may be an established Fedora component. The implementation decision must be recorded in DESIGN.md and validated with destructive-operation safeguards.

### 4.6 Research and scientific environment

The target profile combines Fedora Scientific Lab content, Fedora Astronomy Lab content, Fedora Security Lab content and SageMath.

Core targets include Python, pip/venv/pipx, JupyterLab, NumPy, SciPy, SymPy, Matplotlib, pandas, scikit-learn, LaTeX basics, Git, Astropy, astroquery and FITS/astronomy utilities.

Additional candidates include R, Gnuplot, Maxima, Octave, Julia, Ripser/GUDHI, Plotly, Quarto and Pandoc.

Package inclusion is conditional on Fedora 45 availability, licensing, maintenance status, dependency closure, architecture support and ISO budget. The package policy must classify each item as base, optional group, external environment, or deferred.

### 4.7 Developer and agentic environment

The system SHOULD provide:
- Git and GitHub CLI.
- Python development and isolated environments.
- Node.js, npm and/or pnpm.
- Podman as the default container integration; Docker compatibility may be documented.
- Vim/Neovim and a graphical code editor option.
- Browser and web-app development tooling.
- Debugging, logs and system-inspection utilities.
- Hooks/integration points for local AI and development agents.

No agent service may receive elevated privileges by default. Agentic features MUST use explicit user authorization and least privilege.

### 4.8 Graphics, NVIDIA and gaming

- MUST include the open-source graphics baseline and firmware needed for supported hardware.
- MUST include Mesa/Vulkan userspace as appropriate.
- MUST detect NVIDIA hardware and explain the optional driver path.
- MUST NOT install proprietary NVIDIA kernel modules by default.
- MUST provide an opt-in post-install driver workflow, including repository and Secure Boot implications.
- MUST provide an opt-in Steam workflow.
- MUST document multilib, Vulkan, controller/input and Proton dependencies.
- MUST preserve a usable fallback/recovery path if proprietary driver installation fails.

The initial qualification systems are:
1. Acer Nitro 5 AN515-57-59EY, Intel Core i5 and NVIDIA GeForce GTX (exact GPU SKU to be recorded).
2. iBUYPOWER desktop, AMD Ryzen 7 and NVIDIA GeForce RTX 3060 Ti Lite.

### 4.9 Branding and canonical assets

The product identity is **STAR-LabsOS**. The research expansion is **S.T.A.R.-Labs — Symbolic Topological Arithmetic Relativity**.

Canonical assets:
- `ascii-art.json`: canonical terminal ASCII artwork. Preserve the original character data and geometry; do not redraw or normalize it without an explicit asset-version change.
- Lone-star image extracted from the user's larger original image: canonical star mark.
- `S.T.A.R.-Labs` text/banner image extracted from the same larger image: canonical wordmark/banner.

Required mapping:
- ASCII artwork: terminal display and text-mode identity where dimensions permit.
- Lone-star mark: terminal/fastfetch branding, greeter mark, launcher/app icon and compact identity use.
- Wordmark/banner: installer, welcome experience, wallpapers, login/boot artwork and documentation headers.
- Additional wallpaper themes: astronomy, physics and mathematics; the requested Aries-centered constellation with a forward-facing roaring lion outline is a planned signature wallpaper.

Asset source files MUST be preserved. Derived formats MUST be generated reproducibly and recorded with source and output hashes. Do not use generative recreation in place of the canonical source assets.

### 4.10 Build and release engineering

- MUST build in a controlled Fedora 45 build environment, preferably a dedicated VM.
- MUST use Kickstart, Lorax/livemedia-creator and version-controlled package manifests/configuration overlays unless a documented technical evaluation selects a better Fedora-supported method.
- MUST separate source assets, overlays, package groups, scripts, build outputs and qualification receipts.
- MUST generate SHA-256 manifests for the ISO and critical inputs.
- MUST record build environment, repository snapshots/metadata, package versions, command logs and build result.
- MUST run automated validation and VM boot/install qualification before hardware testing.
- MUST label engineering builds clearly and avoid implying production qualification before all release gates pass.

## 5. Performance and capacity targets

### 5.1 ISO size

Target: approximately **6–7 GB** for the distributable ISO.

This is a budget, not permission to omit required components silently. Package manifests must identify large contributors. If the complete research stack cannot fit, split optional research/security packages into selectable install groups or post-install repositories and document the trade-off.

### 5.2 Installation time

Target: approximately **60 seconds** from the user's final confirmation to begin installation to the first successful boot to the usable STAR-Labs desktop.

The measurement protocol MUST specify installation source, target storage, whether partitioning/user setup/bootloader are included, whether first-boot setup/updates/NVIDIA/optional software are excluded, number of repetitions and reporting statistic.

The one-minute target is a stretch goal. No guarantee is made across arbitrary storage devices or hardware. The system MUST remain correct and recoverable rather than sacrificing integrity to meet a time target.

## 6. Security and trust requirements

- Use Fedora security updates and supported system services.
- Apply least privilege to compositor, shell, installer and agent integrations.
- Separate privileged installation/hardware operations from unprivileged UI processes.
- Do not log credentials or secrets.
- Verify downloaded artifacts and package repository metadata using supported mechanisms.
- Document third-party repositories, proprietary components and license implications.
- Secure Boot signing workflow is deferred from v0.1 unless required by the qualification hardware; limitations must be explicit.
- Provide a recovery route if graphics session startup fails.

## 7. Scope boundaries

### In scope for v0.1
- Fedora 45 x86_64 live/installable ISO.
- Bespoke Wayland compositor and STAR-Labs shell.
- Custom branded greeter and installer experience.
- Tiling, floating, workspaces, scratchpad, dock, taskbar, launcher and system tray.
- Scientific, astronomy, security and SageMath software profile.
- Developer/agent tooling baseline.
- Canonical STAR-Labs branding.
- NVIDIA detection and opt-in driver workflow.
- Steam opt-in workflow.
- Build reproducibility and qualification artifacts.

### Deferred unless required to pass a v0.1 gate
- Immutable/atomic OS variant.
- Dedicated standalone package repository.
- Fully automated broad hardware matrix.
- Full Secure Boot third-party driver-signing service.
- Cloud provisioning and fleet management.
- Xbox Game Pass compatibility or anti-cheat guarantees.
- A promise of full feature parity with GNOME or KDE Plasma.
- A public production release before qualification.

## 8. Release gates

A v0.1 ISO is not release-qualified until all applicable gates pass:

1. **Build gate:** clean, documented build with package manifest and artifact hashes.
2. **Boot gate:** UEFI live boot on reference VM and both reference systems.
3. **Compositor gate:** protocol, focus, tiling/floating, workspace, scratchpad, output, input, clipboard and crash-recovery tests.
4. **Shell gate:** launcher, dock/taskbar, tray, notifications, settings entry points and theme changes.
5. **Greeter gate:** authentication/session lifecycle and failure handling.
6. **Installer gate:** safe disk selection, destructive confirmation, successful install, bootloader and first boot.
7. **Research gate:** representative SageMath, Jupyter, Python scientific, astronomy and security workflows.
8. **Graphics gate:** Intel/AMD baseline and NVIDIA opt-in workflow, including recovery.
9. **Gaming gate:** Steam opt-in install and documented Vulkan/Proton smoke test, if included in the release claim.
10. **Branding gate:** canonical assets used correctly and derived assets traceable.
11. **Performance gate:** ISO size measured; install-time protocol executed and results published.
12. **Reproducibility gate:** independent rebuild instructions and verification receipts.

A failed gate blocks the corresponding release claim. It must not be relabeled as passed based on a successful boot alone.

## 9. Open decisions that do not invalidate this freeze

The following are implementation decisions for DESIGN.md or subsequent architecture records:
- Smithay versus another compositor framework.
- Compositor language and rendering/backend choices.
- Exact Wayland protocol support levels.
- Shell toolkit and IPC protocol.
- Greeter/session manager integration.
- Installer engine and UI toolkit.
- Exact package selection and package-group boundaries.
- Exact Fedora repository snapshots and third-party repository policy.
- Exact GTX model in the Acer laptop.
- Secure Boot behavior on each reference machine.

These decisions MUST be recorded before the relevant implementation is treated as stable.

## 10. Change control

This document is the v0.1 requirements baseline. Any change to the base Fedora release, architecture, compositor ownership, core desktop requirements, package profile, branding canon, ISO budget or install-time measurement must be proposed as a versioned change with rationale, impact analysis and updated tests.

**Accepted architectural decision:** Option B — truly bespoke STAR-Labs Wayland compositor.
