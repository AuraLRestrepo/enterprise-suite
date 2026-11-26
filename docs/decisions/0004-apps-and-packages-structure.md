# 0004 — Folder structure: `apps/` and `packages/`

**Date:** 2026-11-26 · **Status:** accepted · **Decided by:** Aura

## Context
The project has a shell, several microfrontends, an API and, later, two mobile apps. Some code (schemas, UI components) is used by more than one of them.

## Decision
- `apps/`: every application on its own, at the same level (shell, each microfrontend, the API, the mobile apps).
- `packages/`: code shared between applications.
- Rule: applications use packages; packages never import from an application.

I chose this because each microfrontend and the API can be separated and built independently inside `apps/`.

## Alternatives considered
- **`frontend/` and `backend/`:** it gives no natural place for shared code, and `frontend/` would contain several applications anyway.

## Consequences
- New modules are added as new folders in `apps/`, without moving anything.
- Applications are created only when it is their turn, not in advance.
