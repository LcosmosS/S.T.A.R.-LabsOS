# STAR-LabsOS compositor

This directory contains STAR-LabsOS-owned Wayland compositor work.

## Components

- `poc/` — isolated nested-backend proof of concept used to validate the compositor infrastructure decision in ADR-001.
- `horizon/` — planned product compositor implementation.

## Ownership boundary

Horizon is the compositor process and owns Wayland server responsibilities, surface lifecycle, scene composition, window-management policy, focus and input policy, workspace and scratchpad semantics, output management, and the documented control interface.

The shell is a separate Wayland client. Shell presentation and application-launching behavior do not belong in compositor policy.

## Status

The production Horizon implementation has not been created. The existing PoC is a scaffold and is not evidence that the ADR-001 acceptance criteria have passed. Keep ADR-001 Proposed until the required evidence is reviewed.

See [ADR-001](../docs/adr/ADR-001-compositor-foundation.md).
