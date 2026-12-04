# STAR-LabsOS nested compositor PoC

**Status: scaffold only — not yet an executable compositor.**

This crate is the isolated implementation workspace for ADR-001's nested-backend proof of concept. It is deliberately separate from the future shell, greeter, installer, and image build.

## Scope of this first slice

- Pin Smithay to the published `0.7.0` release.
- Enable only the nested Winit backend, OpenGL renderer, and Wayland frontend features.
- Keep direct DRM/KMS, libinput/udev, XWayland, shell IPC, and production window-management policy out of this first slice.
- Establish the crate boundary and build prerequisites before importing/adapting the upstream minimal example.

## Important limitation

This commit does **not** yet implement a Wayland display, accept or render client surfaces, route input, or pass ADR-001.7.1. It is a dependency/workspace scaffold only. The next commit on this branch must add the actual nested server loop and a repeatable test-client procedure. Do not treat this scaffold as evidence that Smithay has passed the decision gate.

## Toolchain

Smithay 0.7.0 uses Rust edition 2024 and declares Rust 1.88 as its minimum supported compiler. Use a current stable Rust toolchain meeting that minimum.

## Build

From this directory:

```bash
cargo check --locked
```

The lockfile is generated and committed by the first successful build in the target Fedora 45 development environment. This repository change has not been built in that environment yet.

## Upstream reference

The implementation is to be based on Smithay's published `examples/minimal.rs`, not on an existing desktop compositor. Upstream example and API documentation:

- https://docs.rs/crate/smithay/0.7.0/source/examples/minimal.rs
- https://docs.rs/smithay/0.7.0/smithay/

Smithay is infrastructure. STAR-LabsOS must own its compositor process, policies, configuration, tests, and release identity.
