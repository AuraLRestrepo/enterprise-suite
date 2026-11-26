# Enterprise Suite

**English** | [Español](README.es.md)

A portfolio project: an enterprise software suite built with microfrontends (Angular and React) on top of a modular Node.js API. It is built step by step, with specifications, decision notes and small commits, so the process is as visible as the result.

> **Status: work in progress.** Started on 2026-11-24. Nothing is finished yet; see the module table below for the real state.

## What it is

Five business modules sharing one core (authentication, roles and audit log):

- **Payments**: create, approve and reject transfers, with multi-level approval by amount and daily limits.
- **Help desk**: tickets, assignment, customer portal and agent console, with SLA deadlines that depend on priority.
- **Human resources**: employees, vacation requests and onboarding, with balance rules and manager approval.
- **CRM**: customers, pipeline, activities and reports, with valid state transitions only.
- **Billing and inventory**: products, stock movements and invoices. Stock never goes negative and invoice numbers are consecutive.

Two mobile apps (extras, built last, one flow each): an Ionic app for the HR flow and a React Native app for the Payments flow. Both are independent clients of the same API.

## Architecture

- An **Angular shell** (Native Federation) loads each module as a microfrontend. React modules are integrated through Web Components.
- One **modular monolith API** (Node.js, TypeScript, Express) with clear boundaries between modules.
- **PostgreSQL**, one schema per module.
- Designed to be multi-tenant and to plug into external accounting providers later (adapter interface, `tenant_id` on every table). No real integrations are implemented.

## Stack

| Piece | Technology |
|---|---|
| Shell and some modules | Angular |
| Other modules | React (Vite) |
| API | Node.js, TypeScript, Express |
| Database | PostgreSQL |
| Validation | Zod (shared schemas) |
| Tests | Vitest |
| Infrastructure | Docker Compose, GitHub Actions |
| Monorepo | npm workspaces |
| Mobile (later) | Ionic, React Native |

## How it is built

Each feature starts with a written specification in `specs/` (inputs, outputs, edge cases, acceptance criteria). Important choices are recorded in `docs/decisions/`. All the code is written by hand; AI tools are only used to review specifications and explain concepts, never to write the implementation.

## Repository structure

- `apps/`: shell, microfrontends, API and mobile apps
- `packages/`: shared schemas and UI components
- `specs/`: one specification per feature
- `docs/decisions/`: short architecture decision notes

## Roadmap

The first goal is a minimum presentable version: API core (login, roles, audit log), the shell with federation, and the Payments module with tests. Everything else is built afterwards, one module at a time.

| Module | State |
|---|---|
| Setup (repository, specs, database) | In progress |
| API core | Not started |
| Shell and federation | Not started |
| Payments | Not started |
| Help desk | Not started |
| Human resources | Not started |
| CRM | Not started |
| Billing and inventory | Not started |
| Mobile apps | Not started |

## Out of scope

Real payment gateways, real connections to external systems, legally valid electronic invoicing, and a UI to manage multiple companies. The project is not deployed publicly; progress is shown through short demo videos with invented sample data.

## License

See [LICENSE](LICENSE).
