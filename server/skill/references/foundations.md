# Foundations Slice

Use this slice for server layering, services and layers, transport-neutral controllers, module structure, dependency direction, composition, kernel placement, configuration boundaries, and architectural reviews.

## Contents

- [Canonical flow](#canonical-flow)
- [Layer ownership](#layer-ownership)
- [Service shape](#service-shape)
- [Decision flow](#decision-flow)
- [Folder contract](#folder-contract)
- [Composition](#composition)
- [Kernel](#kernel)
- [Configuration boundaries](#configuration-boundaries)
- [Review checklist](#review-checklist)

## Canonical Flow

Effect is the application runtime, not one adapter among several. Every inward layer is an Effect service, contracts are Effect Schema, and composition is done with layers. Resolve exact APIs from the installed Effect version; this slice states ownership and shape.

For organization-backed product workspaces, membership, invitations, or resource scopes, load [tenancy](foundations/tenancy.md). This is distinct from the `workspace` topology slice. Authorization and RBAC are conditional security leaves, not mandatory foundations for every module.

Single-project and monorepo topologies are equal canonical mappings. Load `workspace` when roles cross package boundaries.

```text
transport handler
  -> controller
    -> one service OR one use case
      -> repository / provider service
        <- layer implementing that port
```

Return typed values in reverse. Transport, host, vendor, and database types stay at their owning boundaries.

## Layer Ownership

| Layer | Owns | Must not own |
| --- | --- | --- |
| Transport handler | wire decoding and encoding from the contract, transport gates, one controller call | capability authorization, command mapping, domain rules, repository calls |
| Controller | capability authorization against the current actor, contract-to-command mapping, choosing one service or use case | transport or host imports, status codes, transactions, multi-service orchestration, repository or vendor calls |
| Use case | coordinating more than one service or provider service, the transaction around that, outbox intent | transport concerns, direct repository calls, external calls inside the transaction |
| Service | one-domain rules and self-contained reads/writes, including the transaction around its own multi-statement write | request context, unrelated workflows |
| Repository | data access, mapping rows to application records, translating known constraint failures | business policy, coordinating a transaction with another repository |
| Provider service | one vendor or outbound dependency behind a port, with its retry and timeout policy | domain decisions |

Anything that crosses a trust boundary enters application code through a controller method, whatever the entrypoint kind: contract endpoint, foreign-protocol route (webhook, scheduler trigger, MCP server, UI-library stream), in-process host call (server-rendered component, server action, provider hook), agent tool, or workflow activity. Each admits the caller, decodes input with a schema, provides the current actor, and makes exactly one controller call. An in-process infrastructure loop with no actor decision, such as outbox delivery, may call a service directly, never a repository. An internal operation's controller method does not imply an HTTP endpoint. Provider-managed authentication/plugin endpoints are mounted beside the API through the provider's documented handler and keep its protocol; do not model them as endpoints or controllers, and do not let them bypass required application restrictions. See [Better Auth](runtimes/better-auth.md) when selected.

The contract now decodes input, encodes output, assigns status codes, and serializes declared errors. The controller keeps what remains: one place that decides whether this actor may run this operation, shared by every caller. Its one permitted pre-step is authorization: resolve the target, require access, then the one operation.

## Service Shape

- A service's declared type is its port. Implementations are layers attached to it: the production layer, an in-memory layer for tests kept beside the port, and others as needed. There are no paired interfaces and no factories.
- Resolve dependencies once, when the layer is built, not inside each method. Methods then require nothing at call time, or only request context.
- Only values that genuinely differ per request are request-time requirements: the current actor by default, plus the caller's own credential for an adapter that must act with it. Request-time requirements are satisfied by transport gates. If a handler's type shows an application service as a request-time requirement, a method resolved it at call time; move that resolution into the layer.
- Give every method a stable `<Service>.<method>` name through the traced-function form so it becomes a span.
- A method's error type lists only expected failures the caller can act on. Convert everything else to a defect at the point it stops being meaningful.
- Service keys are unique in the process and namespaced by module.
- A layer whose wiring only tests care about is exposed twice: one form with its requirements open and one with them provided.
- The current actor is a typed requirement, not ambient state: code that needs it cannot run until a gate, workflow activity, or entrypoint provides one.

## Decision Flow

AI tools and workflow business activities use controllers even for internal operations; see [AI boundaries](operations/ai-boundaries.md). Pure workflow sequencing and suspension need no controller.

```text
Is this an application-owned capability with any caller?
  yes -> add/reuse a controller method

Does it coordinate more than one service or provider service
(a cross-service transaction or cross-service outbox intent)?
  yes -> controller -> use case
  no  -> controller -> one service
```

Do not create pass-through use cases for reads or single-domain writes. Default to one controller service per module; split when operations stop sharing dependencies or ownership.

## Folder Contract

The documented single-project mapping. Other placements keep the same roles.

```text
src/
  lib/
    api (root contract definition)      browser-safe
    shared/
      kernel/                           ids, actor, cross-module public errors, gate keys, pagination
      infra/                            configuration service, SQL client, migrations, observability, gate layers,
                                        routes (API, foreign-protocol, provider-managed), host runtime, analytics destinations
    server (composition root)           module layers + infrastructure
    modules/<module>/
      shared/contracts/                 records, public errors, the module's API group (browser-safe)
      shared/domain                     optional pure domain functions
      controllers/
      use-cases/                        optional
      services/
      repositories/                     port plus its layers
      http/                             handlers for the module's API group
      providers/                        optional vendor-backed services
      <module> layer                    module composition
  server entrypoint or host mount
```

Split a controller, service, or repository file when it stops being one cohesive responsibility, not on a schedule. Keep repositories beside their module; shared infrastructure supplies clients and cross-cutting layers but owns no domain queries.

## Composition

- Each module exports one layer that provides its handlers with everything inward of them. The deployable's composition root merges module layers and supplies infrastructure once.
- Layers are shared by reference: one database-client layer value provided at the root is one pool. Do not construct the same resource layer twice.
- Only the composition root reads configuration and chooses infrastructure layers.
- Request- or session-scoped values are never root layers; gates provide them per request.
- A missing dependency is a compile error at the composition root. Treat an open requirement there as the signal, not something to cast away.
- Effects run only at the edge: the server entrypoint, the single shared runtime used by host code, and tests. Application code never runs an effect itself.

Dependency rules:

- Dependencies point inward: handler → controller → use case → service → repository port.
- Contracts and the kernel import nothing from server layers.
- Only a module's composition file and the composition root import concrete infrastructure layers.
- A module reaches another module through that module's service, never its repository.
- No layer below the transport handler imports HTTP server or API builder modules.

## Kernel

The kernel is the small, stable, browser-safe set of definitions every module may import: branded identifiers, the actor schema and current-actor key, cross-module public errors, transport-gate keys, and pagination schemas. It imports only Effect's core, schema, and API definition modules, and contains no layers. Gate keys are kernel; their implementations are server infrastructure. Add a concept only when several modules need it and it is stable.

One record declaration per entity produces its persistence and wire variants, so a server-only field is excluded from the wire by declaration rather than by a mapper. Use a separate explicit schema for projections and aggregates. If a record must not be importable by the client at all, keep it server-side and define an explicit wire schema.

## Configuration Boundaries

For local listener setup or worktree-specific origins, add `runtimes` and coordinate with installed `$development` when available.

The deployable owns a separate executable schema for each lifecycle surface: private build configuration and server runtime configuration. The host supplies the values; application code never fetches or refreshes environment-backed configuration over HTTP. On this stack the schema is an Effect configuration declaration exposed as a service. It declares only application-owned variables, ignores unrelated ambient ones, returns normalized framework-neutral fields, fails naming the variable and expectation but never the supplied value, and is the source of truth for a checked `.env.example` projection. Secrets are redacted values, unwrapped only at the call that needs them.

- The runtime configuration layer sits at the bottom of the composition root so a missing or malformed value fails startup before work is accepted. Nothing reads configuration lazily on a request path.
- Only the composition root and infrastructure layers built there read the configuration service. Controllers, use cases, services, repositories, and contracts never import it or the host environment. Reusable packages expose a layer constructor that takes normalized options.
- Model optional capabilities as explicit modes: disabled requires no provider configuration, enabled validates every field, and the composition root branches on the mode to choose a layer.
- Do not require runtime-only secrets during unrelated builds. A value that can change a build artifact belongs to private build configuration. When one variable is consumed in both lifecycles, declare it once inside the deployable and compose it into both schemas; each lifecycle still validates its own value. Credentials that only authorize publication or deployment are task-execution inputs, not build configuration: a separate side-effect task consumes them and still runs after a build cache hit.
- Configuration for a lazily activated job may be a separate schema and layer provided only to that job, so its failure does not block unrelated startup.
- When composition starts depending on an ambient variable a framework or tool reads itself, add it to the schema.
- The entrypoint chooses the configuration provider (environment, dotenv, mounted secret files). Tests replace the provider; they do not mutate the process environment. Verify valid, missing, malformed, defaulted, and mode cases, schema-to-example parity, startup failure before listening, and that failure messages name the variable but not its value.

## Review Checklist

- Transport and host types stop at the handler.
- Each controller method calls exactly one service or use case, after at most the authorization pre-step, and requires at most the current actor.
- Services resolve dependencies in their layer; no application service appears as a request-time requirement.
- Use cases exist only for genuine orchestration; the service or use case that owns the invariant wraps the transaction once.
- Repositories and provider services contain no business policy.
- No factory, container, paired interface, logger port, transaction parameter, or request-context store was introduced.
- Dependencies point inward; modules reach each other through services.
- Kernel and contract modules are browser-safe and contain no layers.
- The composition root compiles with no open requirements and is the only reader of configuration.
- No effect is run inside application code.
- New abstractions solve current complexity rather than anticipated complexity.

## Derivation Sources

Derived from the server indexes, core README, conventions, controller, configuration, transaction, and runtime-boundary guides. Exact source paths and fingerprints are maintained outside the portable skill package.
