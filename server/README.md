# Backend Architecture Documentation

> Canonical backend architecture for Effect-native services: layered application services, one schema-first `HttpApi` contract, and typed errors.

On this branch Effect 4.x is the application runtime ([ADR 0010](../docs/adr/0010-adopt-effect-as-the-application-runtime.md)). Server roles apply in both canonical repository topologies. Single-project examples use `src/lib/*`; monorepo placement follows the shared [monorepo architecture](../monorepo/core/architecture.md) without changing inward dependency direction.

See [../README.md](../README.md) for the source-repo overview and [../legacy/README.md](../legacy/README.md) for historical references.

Installable agent interface: [Server Architecture Skill](./skill/SKILL.md), including its [workspace coordination slice](./skill/references/workspace.md).

## Focus

- Every inward layer is an Effect service; `Layer` is the only wiring mechanism
- One `HttpApi` definition, built from `Schema`, is the contract for server, client, and OpenAPI
- Transport-neutral controllers between every adapter and application logic
- Expected failures are typed values declared on the contract; everything else is a defect the client never sees
- Transactions through `sql.withTransaction`, with no handle threaded through signatures
- Logging, tracing, and request context carried by the fiber
- Configuration declared with `Config` and materialized once at the composition root

## Technology Stack

| Concern | Technology |
| ------- | ---------- |
| Application runtime | Effect 4.x |
| Platform | Node.js with `@effect/platform-node` |
| Contracts and validation | Effect `Schema`, `effect/http-api` |
| API transport | `HttpApi` server and generated `HttpApiClient`; OpenAPI derived |
| Database | PostgreSQL |
| Persistence | `effect/sql` with `@effect/sql-pg`; Supabase data API as an optional alternative layer |
| Logging and tracing | Effect `Logger` and spans; OTLP export |
| AI and workflows | `effect/ai`, `effect/workflow` |
| Authentication | Better Auth or Supabase Auth behind the `Authentication` gate |
| Host framework | None, or Next.js |
| Testing | Vitest with `@effect/vitest` |

Several Effect modules used here are marked unstable. Resolve exact signatures from the installed version before writing code.

## Canonical Navigation

### Core

| Document | Description |
| -------- | ----------- |
| [Core Index](./core/README.md) | Architecture summary, folder structure, document index |
| [Server Scaffolding Contract](./core/scaffolding.md) | Safety, evidence, access, atomicity, and boundary policy |
| [Conventions](./core/conventions.md) | Layer responsibilities, service shape, composition, kernel rules |
| [Controllers](./core/controllers.md) | Transport-neutral capability boundary shared by every adapter |
| [API Contracts (Schema-First)](./core/api-contracts-schema-first.md) | The `HttpApi` definition as the single contract |
| [OpenAPI Generation](./core/openapi-generation.md) | Derived document, docs UI, committed artifact |
| [API Response](./core/api-response.md) | Unwrapped success bodies, status codes, pagination |
| [Endpoint Naming](./core/endpoint-naming.md) | Group, endpoint, and path naming |
| [Error Handling](./core/error-handling.md) | Public errors, defects, wire format, rules by layer |
| [Transaction](./core/transaction.md) | Atomicity ownership, `withTransaction`, side effects |
| [Configuration Boundaries](./core/configuration.md) | `Config` schemas, lifecycle validation, narrow injection |
| [Tenancy](./core/tenancy.md) | Product workspaces, memberships, invitations, tenant isolation |
| [Authorization](./core/authorization.md) | Application policy and enforceable data boundaries |
| [RBAC](./core/rbac.md) | Roles and permissions; application-owned branch scopes |
| [AI Boundaries](./core/ai-boundaries.md) | Model gateway, agent tools, and workflow activities as adapters |
| [Server Layer Testing](./core/testing-service-layer.md) | Testing standard for each layer |
| [Observability](./core/observability.md) | Trace correlation, spans, async propagation |
| [Logging](./core/logging.md) | Operational logging contract and ownership |
| [Product Analytics](./core/product-analytics.md) | Typed analytics events and delivery |
| [ID Generation](./core/id-generation.md) | Identifier strategy |
| [Rate Limiting](./core/rate-limiting.md) | Tiers, identifiers, the `RateLimit` gate |
| [Async Jobs + Outbox](./core/async-jobs-outbox.md) | Transactional enqueue and retries |
| [Event Patterns](./core/event-patterns.md) | Domain event logs, outbox, side-effect procedures |
| [Webhook Architecture](./core/webhook/README.md) | Inbound webhook handling and idempotency |
| [Webhook Testing](./core/webhook/testing/README.md) | Webhook testing strategy and simulator guidance |

### Runtime + Libraries

| Document | Description |
| -------- | ----------- |
| [Runtime Index](./runtimes/README.md) | Runtime hierarchy and dependency direction |
| [Node.js Runtime](./runtimes/nodejs/README.md) | Node.js libraries and hosts |
| [Node.js Scaffolding](./runtimes/nodejs/scaffolding.md) | Node.js implementation of the scaffolding contract |
| [Effect Platform](./runtimes/nodejs/libraries/effect-platform/README.md) | Serving, process lifecycle, web handler, managed runtime, outbound HTTP |
| [Effect SQL](./runtimes/nodejs/libraries/effect-sql/README.md) | PostgreSQL client, migrations, repository layers |
| [Effect AI](./runtimes/nodejs/libraries/effect-ai/README.md) | Model gateway providers, toolkits, MCP |
| [Effect Workflow](./runtimes/nodejs/libraries/effect-workflow/README.md) | Durable workflows and the cluster engine |
| [Better Auth](./runtimes/nodejs/libraries/better-auth/README.md) | Native auth routes, session-to-actor mapping, organization policy |
| [Supabase](./runtimes/nodejs/libraries/supabase/README.md) | Auth, storage, and data-API adapters |
| [Next.js](./runtimes/nodejs/frameworks/nextjs/README.md) | Next.js as a host: API mount, shared runtime, configuration, caching, security |

## Quick Start

1. Start with [./core/README.md](./core/README.md).
2. Use [./core/scaffolding.md](./core/scaffolding.md) or `$server scaffold ...` when bootstrapping missing foundations or a complete capability.
3. Read [conventions](./core/conventions.md), [contracts](./core/api-contracts-schema-first.md), [controllers](./core/controllers.md), and [error handling](./core/error-handling.md) before adding an endpoint or repository.
4. Add the runtime guides for what is selected: platform, SQL, an auth provider, a host.
5. Use [../legacy/server/overview.md](../legacy/server/overview.md) only for historical context.

## Layer Decision Flow

A controller calls one use case when the operation coordinates more than one service or provider service, and one service otherwise. See [Conventions](./core/conventions.md#canonical-layer-chain).

## Folder Contract

In the single-project topology, server-side code lives under `src/lib/` (`api.ts`, `shared/kernel/`, `shared/infra/`, `modules/<module>/`) and is the same with or without a host framework. The tree is in the [Core Index](./core/README.md#folder-structure-single-project-mapping). Examples may use alias shortcuts such as `@/shared/*` and `@/modules/*`.

In a monorepo topology, a new module places activated capability behavior in `packages/capabilities/<module>/`, concrete infrastructure layers in activated adapter packages, and cross-package contracts in `packages/contracts/<module>/` by default, even with one deployable consumer. Preserve a cohesive existing app-local module unless migration is explicit. See [Monorepo Package Boundaries](../monorepo/core/package-boundaries.md).

Client and server import the same contract definition. Client code never imports controllers, services, repositories, layers, or server-only commands.

## Error Contract Summary

- A public error is a `Schema.TaggedError` with an HTTP status, declared on each endpoint that can return it. It serializes as `{ "_tag", "message", ...declared fields }`.
- Repositories translate known database constraint failures into the domain error they mean; every other library error becomes a defect.
- An undecodable request returns `400` as an RFC 9457 problem.
- A defect returns `500` with an empty body. Raw provider, SQL, stack, or constraint text never reaches a client.
- There is no central error mapper and no success envelope.

## Historical Reference

Legacy backend material lives under [../legacy/server/overview.md](../legacy/server/overview.md). It is reference-only and not canonical.
