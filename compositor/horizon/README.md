# Horizon — STAR-LabsOS compositor

Horizon is the planned first-party Wayland compositor for STAR-LabsOS.

It is a bespoke compositor product, not a rebranded existing desktop environment. Smithay may supply low-level Wayland, backend, input, and rendering infrastructure subject to ADR-001 validation; STAR-LabsOS retains ownership of the compositor process, policy, configuration, tests, packaging, and release identity.

## Planned areas

- `src/` — compositor implementation.
- `config/` — versioned compositor configuration and defaults.
- `tests/` — unit, integration, protocol, and hardware-qualification tests.
- `packaging/` — future Fedora/RPM and session integration assets.

## Relationship to the PoC

The experimental nested Smithay crate remains in `compositor/poc/`. It is intentionally separate from Horizon's production source tree. Do not promote PoC code or claim the framework decision is accepted without passing the ADR-001 gates.

## Current status

Architecture and directory scaffold only. No production compositor implementation, stable IPC contract, package, or hardware qualification is provided by this directory yet.
