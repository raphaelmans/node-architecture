# Backend Core README

> Overview of the Effect-native backend architecture, with links to the document for each concern.

Architecture roles are topology-neutral. Folder examples show the single-project mapping; [monorepo architecture](../../monorepo/core/architecture.md) maps the same inward layers into applications and packages.

## Architecture Summary

Effect 4.x is the application runtime ([ADR 0010](../../docs/adr/0010-adopt-effect-as-the-application-runtime.md)). Every inward layer is a `Context.Service`, contracts are `Schema` values inside one `HttpApi` definition, and wiring is `Layer`.

```text
┌──────────────────────────────────────────────────────────────┐
│  Contract: HttpApi definition (Schema)                       │
│  decodes input, encodes output, declares errors and status   │
└──────────────────────────────┬───────────────────────────────┘
                               ▼
┌──────────────────────────────────────────────────────────────┐
│  Transport handler: HttpApiBuilder.group                     │
│  middleware gates provide CurrentActor; one controller call  │
└──────────────────────────────┬───────────────────────────────┘
                               ▼
┌──────────────────────────────────────────────────────────────┐
│  Controller (Context.Service, one method per operation)      │
└──────────────────────────────┬───────────────────────────────┘
              ├─ single-domain ──► Service ──► Repository ──► Database
              └─ orchestrated ───► Use Case ──► Service(s) ──► Repository(s)
                                      └─ owns sql.withTransaction + outbox intent
```

## Core Principles

| Principle | Description |
| --- | --- |
| One contract | The `HttpApi` definition is the only description of the wire; server, client, and OpenAPI derive from it |
| Requirements are types | A missing dependency or an undeclared error is a compile error |
| Expected failures are values | Typed errors for what callers can act on; defects for everything else |
| Layers are the composition root | No factories, no container, no service locator |
| Infrastructure is replaceable | A repository or provider is a port with layers; tests provide other layers |

## Layer Responsibilities

Each layer's form, ownership, and transaction role are in [Conventions](./conventions.md#canonical-layer-chain). A controller calls one use case when the operation coordinates more than one service or provider service, and one service otherwise.

## Data Flow

Records, wire and persistence variants, and server-only commands are in [Conventions](./conventions.md#records-contracts-commands).

## Folder Structure (Single-Project Mapping)

```text
src/
├─ app/api/[[...path]]/route.ts   # Next.js host option: mounts the web handler
├─ main.ts                        # Node host option: Layer.launch(ServerLive)
└─ lib/
   ├─ api.ts                      # Root HttpApi: all groups + API-wide middleware
   ├─ server.ts                   # Composition root: module layers + infrastructure
   ├─ shared/
   │  ├─ kernel/                  # Browser-safe: ids, actor, errors, gates, pagination
   │  └─ infra/
   │     ├─ config.ts             # ServerRuntimeConfig (Config schema + layer)
   │     ├─ sql.ts                # SqlClient layer
   │     ├─ migrations/           # SQL migrations
   │     ├─ observability.ts      # Logger + OTLP layers, attribute constants
   │     ├─ http/routes.ts        # HttpApi routes + foreign-protocol and provider-managed routes
   │     ├─ runtime.ts            # ManagedRuntime for in-process host calls (when a host is selected)
   │     ├─ gates/                # Authentication and RateLimit middleware layers
   │     └─ analytics/            # ProductAnalytics destinations
   └─ modules/<module>/           # See Conventions: Module Folder
```

The module tree is in [Conventions](./conventions.md#module-folder). Choose one host entrypoint. The inward tree does not change with the host.

## Documentation Index

| Document | Description |
| --- | --- |
| [Server Scaffolding Contract](./scaffolding.md) | Safety, evidence, access, atomicity, and boundary policy |
| [Conventions](./conventions.md) | Layers as services, composition, kernel, records |
| [Controllers](./controllers.md) | Transport-neutral capability boundary |
| [API Contracts (Schema-First)](./api-contracts-schema-first.md) | The `HttpApi` definition as the single contract |
| [OpenAPI Generation](./openapi-generation.md) | Derived document, serving, committed artifact |
| [API Response](./api-response.md) | Unwrapped success bodies, status codes, pagination |
| [Endpoint Naming](./endpoint-naming.md) | Group and endpoint names, client methods, paths |
| [Error Handling](./error-handling.md) | Declared errors, defects, wire format |
| [Transaction](./transaction.md) | `sql.withTransaction`, ownership, side effects |
| [Configuration Boundaries](./configuration.md) | `Config` schemas, modes, narrow injection |
| [Server Layer Testing](./testing-service-layer.md) | Test layers, in-memory transport tests, real-database tests |
| [Observability](./observability.md) | Spans, trace context, attribute namespace, exporters |
| [Logging](./logging.md) | `Effect.log*`, event naming, levels, redaction |
| [Product Analytics](./product-analytics.md) | Typed product events and destinations |
| [Tenancy](./tenancy.md) | Organizations, membership, isolation |
| [Authorization](./authorization.md) | Transport gates and capability authorization |
| [RBAC](./rbac.md) | Roles, permission catalog, scoped assignments |
| [ID Generation](./id-generation.md) | Branded, application-generated identifiers |
| [Rate Limiting](./rate-limiting.md) | Tiers, identifiers, the 429 contract |
| [AI Boundaries](./ai-boundaries.md) | Model gateway, agent tools, workflow activities |
| [Async Jobs + Outbox](./async-jobs-outbox.md) | Transactional enqueue and retries |
| [Event Patterns](./event-patterns.md) | Event logs, outbox, side-effect procedures |
| [Webhooks](./webhook/README.md) | Inbound webhook handling |
| [Webhook Testing](./webhook/testing/README.md) | Webhook testing strategy |
| [Effect Platform](../runtimes/nodejs/libraries/effect-platform/README.md) | Serving on Node, web handler |
| [Effect SQL](../runtimes/nodejs/libraries/effect-sql/README.md) | PostgreSQL client, migrations, repositories |
| [Effect AI](../runtimes/nodejs/libraries/effect-ai/README.md) | Model providers, toolkits, MCP |
| [Effect Workflow](../runtimes/nodejs/libraries/effect-workflow/README.md) | Durable workflows |
| [Better Auth](../runtimes/nodejs/libraries/better-auth/README.md) | Native auth routes and actor mapping |
| [Supabase](../runtimes/nodejs/libraries/supabase/README.md) | Auth, storage, and data-API integration |
| [Next.js](../runtimes/nodejs/frameworks/nextjs/README.md) | Hosting the web handler inside Next.js |

## Quick Reference

The canonical snippets live with their owners: [service, repository, and use-case shapes](./conventions.md#service-shape), [errors](./error-handling.md), [transactions](./transaction.md), [logging](./logging.md), and [product events](./product-analytics.md).

## Canonical Event-Driven Patterns

These patterns are canonical, and each consuming project must prove its own production readiness ([Event Patterns](./event-patterns.md)):

- Domain event log
- Notification outbox with retry and backoff
- Best-effort post-commit side effects
- Command/query separation in endpoint and client naming

## Non-Goals (Deferred)

- A formal event bus
- Separate read models or full CQRS
- Microservices
- A mandated telemetry backend (the propagation contract is defined; the exporter is project-specific)

## Checklist for New Modules

Use `$server scaffold <module>/<operation>` or follow the [Module Checklist](./conventions.md#module-checklist).
