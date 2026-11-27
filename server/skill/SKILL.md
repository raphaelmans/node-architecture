---
name: server
description: Apply this repository's Effect-native server architecture when designing, explaining, reviewing, testing, scaffolding, implementing, or refactoring backend features in an Effect-based TypeScript server. Use for services and layers, transport-neutral controllers, use cases, repositories, transactions, schema-first HTTP API contracts, declared errors, configuration, telemetry, authentication, authorization, webhooks, jobs, AI and workflow adapters, and host or provider integration. Route each request through the smallest relevant architecture slices. Do not use for client-only work or for servers that do not use Effect.
---

# Server Architecture

This skill targets TypeScript servers whose application runtime is Effect. Every inward layer is an Effect service, contracts are Effect Schema inside one HTTP API definition, and composition is done with layers. A repository that does not use Effect should use the main-branch `$server` skill. Never convert non-Effect server code implicitly; adopting Effect is a migration the user must request.

For Next.js or standalone Node.js server local startup, Portless setup, or worktree origins, select `runtimes` and coordinate with installed `$development` when available.

Route server work through modular architecture slices. Load only the references required by the task, compose slices when concerns cross boundaries, and preserve the user's requested operation: explanation, diagnosis, review, planning, or implementation.

## Start

1. Inspect the target repository, requested files, applicable instructions, and installed stack before proposing changes. Confirm Effect is present and record the installed `effect` and `@effect/*` versions; they must be on one release line.
2. Determine whether the user asked to explain, diagnose, review, plan, implement, or refactor. Do not turn a read-only request into a mutation.
3. Select the smallest relevant slice set from the routing table.
4. Read every selected reference completely before acting.
5. Apply provider or host guidance only when that technology is present or explicitly requested.
6. Resolve exact Effect APIs from the installed version before writing code: its bundled `node_modules/effect/AGENTS.md`, the `ai-docs` examples beside it, and the package type declarations. The HTTP API, SQL, persistence, workflow, cluster, AI, and RPC modules are marked unstable and may change in a minor release. This skill records ownership, rationale, and decision criteria; it does not fix signatures, and names it mentions are pointers to verify, not syntax to copy.
7. For other version-sensitive host, dependency, configuration, lifecycle, module-format, build, or deployment decisions, retrieve current version-applicable primary documentation before acting. Treat vendor API symbols, framework-owned filenames, configuration keys, flags, and migration recipes as version-sensitive even when repository examples or training data state them confidently.
8. If the detected host or provider has no named slice, apply core guidance and derive the integration from repository evidence and official resources; do not reject it merely because it is unlisted.
9. For implementation, verify the narrowest meaningful boundary first and preserve unrelated user changes.

## Route Slices

| Slice | Load when the task involves | Reference |
| --- | --- | --- |
| `scaffolding` | `$server scaffold`, foundation bootstrap, repository-aware public capability generation, dependency preflight, layout adaptation | [references/scaffolding.md](references/scaffolding.md) |
| `foundations` | kernel boundaries, modules, services and layers, controllers, use cases, repositories, composition, configuration, folder structure | [references/foundations.md](references/foundations.md) |
| `workspace` | single-project/monorepo topology, contract/capability/adapter packages, app composition, or cross-package coordination | [references/workspace.md](references/workspace.md) |
| `contracts` | the HTTP API definition, Schema records and payloads, public errors, response shapes, pagination, endpoint naming, the derived OpenAPI document | [references/contracts.md](references/contracts.md) |
| `data-flow` | handler-to-repository flow, reads/writes, transactions, persistence, IDs, repository boundaries, request-time requirements | [references/data-flow.md](references/data-flow.md) |
| `operations` | jobs, outbox, events, rate limiting, cron, webhooks, retries, idempotency, side-effect timing, model calls, agent tools, workflows | [references/operations.md](references/operations.md) |
| `security` | authentication gates, sessions, authorization, cookies, redirects, keys, RLS, secrets, security headers | [references/security.md](references/security.md) |
| `telemetry` | Effect logging, spans and trace correlation, exporters, event naming, product analytics, privacy | [references/telemetry.md](references/telemetry.md) |
| `testing` | layer-by-layer tests with test layers, in-memory transport tests, real-database tests, webhook fixtures and simulators | [references/testing.md](references/testing.md) |
| `runtimes` | serving and process lifecycle on Node.js, the web handler and shared runtime, Next.js as a host, outbound HTTP, FormData, caching, cron, and provider integration | [references/runtimes.md](references/runtimes.md) |

## Convention Leaves

Load only leaves matching the task, along with their parent slices. A leaf refines ownership and verification; it does not require installing a named library.

| Parent slice(s) | Leaf | Load when | Reference |
| --- | --- | --- | --- |
| `foundations` | `foundations/tenancy` | product workspaces, organization membership, invitations, tenant/resource scope | [tenancy](references/foundations/tenancy.md) |
| `security` | `security/authorization` | actor/resource access, ownership, capability policy, server enforcement | [authorization](references/security/authorization.md) |
| `security` | `security/rbac` | roles, resource/action permissions, delegated grants, scoped assignments | [RBAC](references/security/rbac.md) |
| `runtimes` + `data-flow` | `runtimes/effect-sql` | the SQL client layer, migrations, SQL repository layers, constraint translation, database tests | [Effect SQL](references/runtimes/effect-sql.md) |
| `runtimes` + `security` | `runtimes/better-auth` | Better Auth native routes, session-to-actor mapping, organization integration, database adapters, migration ownership | [Better Auth](references/runtimes/better-auth.md) |
| `operations` + `security` | `operations/ai-boundaries` | model calls, agent or MCP tools, workflow activities, run state, review suspension | [AI boundaries](references/operations/ai-boundaries.md) |
| `runtimes` + `operations` | `runtimes/effect-ai` | model provider layers, model selection and fallback, toolkits, agents, MCP servers, streaming | [Effect AI](references/runtimes/effect-ai.md) |
| `runtimes` + `operations` | `runtimes/effect-workflow` | durable workflow definitions, activities, timers, deferred values, engine and storage selection | [Effect Workflow](references/runtimes/effect-workflow.md) |
| `runtimes`; add `data-flow` for persistence or `security` for access | `runtimes/supabase` | Supabase data-API repositories and functions, or Auth/Storage/Realtime integration | [Supabase](references/runtimes/supabase.md) |

Product `workspace` means tenancy here; select the existing `workspace` slice only for repository/package topology. For organization RBAC, combine tenancy + authorization + RBAC. Effect SQL is the default persistence leaf; load Supabase only when its data API or services are actually used. For React/Next.js UI, coordinate with installed `$client` access-control leaves when available.

AI work loads `operations/ai-boundaries`, then `runtimes/effect-ai` for model calls and tools and `runtimes/effect-workflow` for durable multi-step work. Agent tools and workflow activities are adapters over the same controllers as HTTP.

Better Auth is an independent integration leaf. Its database adapter is selected independently of business persistence; do not load Supabase unless it is also used. Add tenancy/authorization/RBAC for organization features rather than loading them for login-only work.

Treat `scaffold`, `bootstrap`, `initialize`, and `generate structure` as aliases for `scaffolding`; `core`, `architecture`, `layers`, `service`, `module`, `config`, `configuration`, and `environment` as aliases for `foundations`; `workspace`, `package`, and `monorepo` as aliases for `workspace`; `schema`, `api`, `httpapi`, `openapi`, `dto`, and `error` as aliases for `contracts`; `transaction`, `database`, `repository`, and `persistence` as aliases for `data-flow`; `job`, `event`, `outbox`, `webhook`, `cron`, `workflow`, and `agent` as aliases for `operations`; `auth` as an alias for `security`; `logging`, `analytics`, `observability`, and `tracing` as aliases for `telemetry`; and `host`, `adapter`, `runtime`, `platform`, `next`, `sql`, and `supabase` as aliases for `runtimes`.

For a generic configuration/environment request, load `foundations`. Add `runtimes` only when the requested work must integrate with a detected or named host or provider.

When the user explicitly names slices, load those slices. Add another slice only when the task clearly crosses its boundary, and state the added slice briefly. Examples:

- Add a JSON endpoint: `contracts` + `data-flow` + `testing`; add `runtimes` only when host mounting changes
- Bootstrap missing server foundations: `scaffolding` + `foundations` + `contracts` + `telemetry` + `testing` + `runtimes`
- Bootstrap or scaffold inside a workspace: add `workspace`; cross-package changes use the monorepo coordination contract
- Scaffold `users/create`: `scaffolding` first, then `foundations` + `contracts` + `data-flow` + `telemetry` + `testing` + `runtimes` + `runtimes/effect-sql`; add `security` or `operations` only when the capability activates them
- Migrate an Express, Hono, or tRPC route into the HTTP API: `foundations` + `contracts` + `runtimes` + `testing`
- Implement a Stripe webhook: `operations` + `security` + `telemetry` + `testing` + `runtimes`
- Add Supabase authentication: `security` + `runtimes` + `runtimes/supabase` + `testing`; add `data-flow` when roles or user provisioning use the database
- Add Better Auth: `security` + `runtimes` + `runtimes/better-auth` + `testing`
- Add an agent tool or durable workflow: `operations` + `security` + `operations/ai-boundaries` + `runtimes` + `runtimes/effect-ai` or `runtimes/effect-workflow` + `testing`
- Audit logs and analytics: `telemetry`; add `operations` for outbox-backed reliable delivery
- Explain environment validation: `foundations`; add `runtimes` when applying it to Next.js or another detected host

When invoked without a task, show the slice menu with two or three context-aware examples. Do not start an audit or implementation automatically.

When invoked as `$server scaffold ...`, read `scaffolding` first, then every architecture slice selected by the requested capability. Load `workspace` when a package/workspace boundary exists and load `runtimes` for the detected host. Complete repository, evidence, contract, access-policy, dependency, layout, persistence, atomicity, dirty-file, and verification preflight before writing. Ask for dependency-install approval when needed. If the repository does not use Effect, stop and report it. If required changes cross packages, stop before partial writes and apply the `$monorepo` coordination contract; otherwise remain within `$server`.

## Preserve These Invariants

- For application-owned capabilities, use `transport handler -> controller -> one service or one use case -> repository/provider service`. Provider-managed authentication/plugin endpoints mount their documented native handler beside the API and keep its protocol; custom business operations and required policy remain protected by application boundaries.
- Every inward layer is an Effect service with layers as implementations. Do not create factories, a container, paired interfaces, an error base class or formatter, a transaction manager or transaction parameters, a logger port, a request-context store, a response envelope, a second schema library, or a second hand-written transport.
- Resolve a service's dependencies when its layer is built. At call time a method requires at most the current actor (and, for an adapter that must act with the caller's own credential, that credential). Request-time requirements are satisfied by transport gates, not by layer provision.
- Controllers are one transport-neutral service per module with one method per operation. A method takes the contract's decoded input, returns exactly the contract's errors, enforces or delegates capability authorization, and calls exactly one service or use case after at most the authorization pre-step. It imports no transport or host module.
- Use a service for one-domain behavior and a use case for multi-service workflows, transaction ownership, and outbox coordination.
- One HTTP API definition built from Schema is the contract. The server implementation, the generated client, and the OpenAPI document derive from it. Contract and kernel modules stay browser-safe.
- Expected, client-visible failures are tagged errors declared on the endpoint and serialized as their declared fields. Everything else is a defect: an empty server error for the client and a logged cause for operators. No library error type appears in a controller signature or endpoint definition.
- Success bodies are unwrapped payloads with explicit status codes; lists are objects with a pagination contract.
- A transaction is opened once by the service or use case that owns the invariant and joined automatically by every statement issued through the deployable's single SQL client. No external call or CPU-heavy work runs inside it; required side effects are outbox rows written in it. Where a data API cannot share a transaction, use one purpose-specific atomic repository operation.
- Repositories own persistence only, return application records, model absence as an optional value, translate known constraint failures, and let other failures become defects.
- Configuration is declared once per lifecycle surface, materialized at the composition root before work is accepted, and reaches inward layers only as services built from it. Secrets are redacted values.
- Operational logs, traces, and typed product analytics are separate concerns. Correlation comes from the fiber's trace context, never from business inputs.
- Effects run only at the edge: the server entrypoint, one shared runtime for host code, and tests.
- Persist durable concepts, rationale, selection criteria, ownership, safety, and verification outcomes in this skill. Named libraries may remain as linked reference implementations; their currently correct syntax does not become a permanent skill rule.
- Do not introduce a library, provider, outbox, use case, workflow, agent, or abstraction merely because a reference mentions it. The target stack and behavior must justify it.

## Review and Change Discipline

For reviews and audits:

1. Report evidence with file and line references.
2. Separate contract violations, correctness or security risks, and optional improvements.
3. Explain the impact and owning layer.
4. Do not fix findings unless the user asks for changes.

For implementation and refactoring:

1. Preserve unrelated and in-progress changes.
2. Make new or modified files comply with the selected slices.
3. Keep compatibility migrations incremental.
4. Add or update tests at the same boundary as the behavior.
5. Run targeted checks first, then broader validation when justified.
