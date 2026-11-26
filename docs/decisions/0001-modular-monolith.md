# 0001 — Modular monolith for the API

**Date:** 2026-11-26 · **Status:** accepted · **Decided by:** Aura

## Context
Five business modules (payments, help desk, HR, CRM, billing) share one core: authentication, roles and audit log. One developer, about 15 hours a week.

## Decision
One Node.js + TypeScript + Express API, with one module per domain and clear boundaries between them. PostgreSQL with one schema per module.

## Alternatives considered
- **Microservices (one service per module):** more infrastructure, more deployments and network failures, and no real benefit at this size for one developer.

## Consequences
- One deployment, simple local setup and shared transactions.
- Modules must not read each other's tables directly; they talk through clear interfaces.
- If a module ever needs to scale on its own, it can be split out later. That is a future decision, only if it is needed.
