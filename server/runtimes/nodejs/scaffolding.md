# Node.js Server Scaffolding

This guide implements the [server scaffolding contract](../../core/scaffolding.md) for a Node.js repository on the Effect branch.

Inside a workspace, apply server roles within the resolved app, capability, and adapter packages. `$monorepo` coordinates package creation, exports, dependency edges, task ownership, and cross-package atomicity before Node.js files are written.

## Preflight

In addition to core preflight:

1. Detect the installed Node.js version, TypeScript configuration, module format, package manager, workspace package, source root, aliases, and build output.
2. Detect the installed `effect` version and every `@effect/*` package. All must be on the same release line. Read `node_modules/effect/AGENTS.md` and the type declarations for that version before generating code; several modules used here are marked unstable.
3. Detect the host (standalone or a host framework), authentication provider, persistence, and test infrastructure.
4. Inspect the lockfile for exact current state.
5. Retrieve version-applicable official documentation for Node.js, the host, and every activated provider when configuration, lifecycle, module loading, or deployment behavior affects the scaffold.

Effect requires TypeScript with `strict` enabled. Do not scaffold into a JavaScript-only repository or one that cannot enable `strict`; report the blocker instead.

A repository without Effect follows the [core rule](../../core/scaffolding.md#scope-and-commands): stop and report. Once the user has approved adopting Effect, scaffold new modules beside the existing server code and bridge at the edge ([migration note](./frameworks/README.md)); never convert existing modules implicitly.

## Canonical Role Mapping

Adaptive mode preserves compatible placement. The canonical single-project layout is the [core folder structure](../../core/README.md#folder-structure-single-project-mapping). Node.js adds:

```text
src/
├── main.ts                          # standalone entrypoint: Layer.launch + NodeRuntime.runMain
└── lib/shared/infra/
    ├── http/routes.ts               # merged Routes layer: HttpApi + provider-managed routes
    ├── runtime.ts                   # memo map, ManagedRuntime, web handler (host frameworks, serverless)
    ├── run-server.ts                # requireActor + runServer (Next.js host only)
    └── migrations/<id>_<name>.ts    # Effect SQL migrations
```

## Infrastructure Concern Resolution

| Concern | Node.js mapping |
| --- | --- |
| Wire validation and contracts | `Schema` inside the `HttpApi` definition |
| Dependency wiring | `Layer`; no factories or container |
| HTTP server | `@effect/platform-node` `NodeHttpServer`, or the host's web handler |
| Persistence | [Effect SQL](./libraries/effect-sql/README.md) with `@effect/sql-pg`; a new production database selection requires approval |
| Configuration | `Config` behind `ServerRuntimeConfig` |
| Logging and tracing | `Effect.log*`, `Effect.fn` spans, a `Logger` layer; OTLP export only when configured |
| Request context | Fiber context; no `AsyncLocalStorage` adapter |
| Identifiers | Branded `Schema`; ids generated on insert by the record model |
| Outbound HTTP | `effect/http` `HttpClient` inside a provider service |
| Test tooling | Vitest with `@effect/vitest` |
| Authentication | Detected provider behind the `Authentication` gate layer |

Do not activate authentication, analytics, an outbox, rate limiting, workflows, AI, or persistence merely because a package is installed. Activate what the requested capability needs.

A serialized contract, complete capability, or durable operation remains blocked if its required tests, host integration, or persistence cannot be resolved.

## Foundation Mapping

Create only what is missing:

```text
shared/kernel/ids, actor, errors, gates, pagination
shared/infra/config          ServerRuntimeConfig for variables this deployable consumes
shared/infra/sql             SqlClient layer and migrator                  (when persistence is activated)
shared/infra/migrations/     migration files                               (when persistence is activated)
shared/infra/gates           Authentication / RateLimit layers             (when activated)
shared/infra/observability   logger and optional OTLP layers
shared/infra/http/routes     HttpApi routes + provider-managed routes
lib/api.ts                   root HttpApi with ProblemDetails
main.ts or host mount        composition root
tests                        focused tests for every created boundary
```

Configuration, pools, and provider clients are root layers. What may be request-time is defined in [conventions](../../core/conventions.md#request-time-versus-build-time-requirements).

## Capability Mapping

```text
modules/<module>/shared/contracts/<module>.model.ts
modules/<module>/shared/contracts/<module>.errors.ts
modules/<module>/shared/contracts/<module>.api.ts     + added to lib/api.ts
modules/<module>/controllers/<module>.controller.ts
modules/<module>/services/<module>.service.ts
modules/<module>/use-cases/<operation>.use-case.ts    # orchestration only
modules/<module>/repositories/<module>.repository.ts  # persistence only
modules/<module>/providers/<provider>.ts              # integration only
modules/<module>/http/<module>.handlers.ts
modules/<module>/<module>.layer.ts                    + provided at the composition root
shared/infra/migrations/<id>_<name>.ts                # when the schema changes
__tests__/<mirrored boundary>.test.ts
```

Adding an operation to an existing module extends these files; it does not create parallel ones. The gate layer authenticates; the controller, service, or use case enforces ownership, tenant, role, and operation-specific authorization.

## Host Specializations

- Standalone: [Effect Platform](./libraries/effect-platform/README.md)
- [Next.js](./frameworks/nextjs/scaffolding.md)

A public capability is atomic: if the host mount cannot be resolved, do not write inward capability files.

## Verification

1. Typecheck. A missing layer, an undeclared error, or an unimplemented endpoint fails here.
2. Run the focused tests: service, use case, controller, the in-memory `HttpApi` test, and repository tests against a real database when persistence changed.
3. Run touched-file lint and format checks.
4. Run the production build and start the deployable with its real commands. Confirm it fails fast on missing configuration and serves the new endpoint.
