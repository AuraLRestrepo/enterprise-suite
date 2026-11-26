# 0003 — npm workspaces instead of pnpm

**Date:** 2026-11-26 · **Status:** accepted · **Decided by:** Aura

## Context
A monorepo needs a package manager with workspaces. Versions checked on 2026-11-26: Node 22.23.1, npm 10.9.8.

## Decision
Use npm workspaces. I already use npm, and I do not want to add a new tool in the first week of the project.

## Alternatives considered
- **pnpm:** faster installs, less disk space and stricter handling of dependencies (a package cannot use a library it did not declare). It costs an extra installation step and learning small differences.

## Consequences
- Zero learning cost, so the time goes into the project.
- I give up pnpm's speed and strictness. If installs become slow or undeclared dependencies cause problems, this decision should be reviewed.
