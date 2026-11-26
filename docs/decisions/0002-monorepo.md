# 0002 — One repository for everything (monorepo)

**Date:** 2026-11-26 · **Status:** accepted · **Decided by:** Aura

## Context
The shell, the microfrontends, the API and the mobile apps share code (Zod schemas and UI components) and are built together.

## Decision
A single repository with all applications and shared packages, plus the specifications and decision notes next to the code.

## Alternatives considered
- **One repository per module:** shared code would have to be duplicated or published as packages, and versions would drift between repositories.

## Consequences
- A change to a shared schema can be checked against every app in one place.
- The repository grows larger and needs a clear folder structure (see 0004).
