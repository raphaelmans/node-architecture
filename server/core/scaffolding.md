# Server Scaffolding Contract

Use this contract when bootstrapping missing server foundations or adding one complete public capability to an existing server repository. Its safety, evidence, and idempotency guarantees hold for any stack. On this branch the roles it creates are Effect artifacts: `Schema` contracts in an `HttpApi` definition, `Context.Service` layers, and `Layer` composition ([Conventions](./conventions.md)).

## Contents

- [Scope and commands](#scope-and-commands)
- [Safety contract](#safety-contract)
- [Evidence and preflight](#evidence-and-preflight)
- [Layout selection](#layout-selection)
- [Infrastructure concern and dependency policy](#infrastructure-concern-and-dependency-policy)
- [Contract and access discovery](#contract-and-access-discovery)
- [Foundation roles](#foundation-roles)
- [Capability roles](#capability-roles)
- [Application boundary selection](#application-boundary-selection)
- [Persistence, transactions, and effects](#persistence-transactions-and-effects)
- [Atomicity, idempotency, and conflicts](#atomicity-idempotency-and-conflicts)
- [Verification and report](#verification-and-report)
- [Runtime specializations](#runtime-specializations)

## Scope and Commands

Scaffolding remains an action of the `$server` architecture router:

```text
$server scaffold foundation
$server scaffold <module>/<operation>
$server scaffold <module>/<operation> using canonical layout
```

`foundation` creates only missing cross-capability infrastructure. `<module>/<operation>` creates one real public capability, the server portion of that operation's vertical slice, plus only its missing prerequisites. Never create disposable examples.

A repository that does not use Effect is not converted by a scaffold. Stop and report that this branch's server architecture requires Effect; adopting it is a migration the user must request explicitly. Do not initialize an application, install Effect or a host framework without approval, or rewrite existing modules merely to fit a documented example.

A foundation scaffold may proceed when its complete runtime-neutral role set is resolved. A public capability must resolve its complete contract-to-infrastructure flow before any files are written; never leave inward layers waiting for a future endpoint or durable layer.

## Safety Contract

- Complete evidence gathering, preflight, dependency approval, and plan validation before writing.
- Preserve unrelated and uncommitted changes.
- Never overwrite an existing file, including in canonical-layout mode.
- Reuse structurally compatible abstractions even when names differ.
- Do not create parallel controllers, error types, persistence ports, or composition roots merely to match canonical names.
- Do not generate what Effect replaces: factories, a container, `I*` interfaces, an error base class or formatter, a transaction manager or `tx` parameters, a logger port, a request-context store, a response envelope, a second schema library, or a second transport.
- Do not emit placeholder contracts, unresolved imports, fake persistence, TODO implementations, unknown-access endpoints, generated-file headers, or scaffold manifests.
- Fail closed before affected writes when an infrastructure concern, dependency, contract, policy, integration boundary, durable adapter, or authoritative source remains unresolved.

Patch a dirty target only when integration is narrow and unambiguous. Otherwise stop and ask for direction.

## Evidence and Preflight

Inspect before proposing installations or edits:

1. Detect the runtime, host (standalone Node server or a host framework mounting the web handler), build and dependency managers, the installed `effect` and `@effect/*` versions, module/package boundaries, and workspace layout.
2. Locate source roots, aliases/import roots, modules, composition roots, public adapters, tests, migrations, and generated artifacts.
3. Inspect the root `HttpApi`, existing groups, public errors, transport gates, `CurrentActor`, the `SqlClient` layer and migrations, configuration service, logging/observability layers, analytics, and tests through their public behavior.
4. Discover the requested operation, access policy, input/response contract, domain ownership, reads/writes, persistence needs, transaction boundary, side effects, and failure behavior.
5. Choose one service or one use case as the controller's application boundary.
6. Classify every planned boundary as `reuse`, `create`, `patch`, `blocked`, or `not-needed`.
7. Resolve the narrowest tests, static or compile checks, lint/format checks, and production build.

Use this evidence order:

1. The target repository, dependency locks, configuration, and installed types/source for current state.
2. This repository's core documents for architecture boundaries.
3. The installed Effect version's bundled `node_modules/effect/AGENTS.md`, `ai-docs`, and type declarations, then version-matched official documentation for other packages.
4. Official release notes or source code.
5. Non-primary sources only with explicit user approval.

Retrieve current primary sources whenever a decision depends on dependency compatibility, configuration syntax, runtime/framework APIs, request lifecycle, module format, build behavior, or deployment behavior. If sources are missing or contradictory, block only the affected scaffold before writing.

The `HttpApi` definition is the default transport. If the repository also exposes another Effect transport (for example RPC), ask which should expose the capability. Every transport reuses the same controller and schemas.

## Layout Selection

Default to adaptive placement. Preserve compatible repository paths, names, and runtime/framework idioms while enforcing core boundary ownership and dependency direction.

Canonical layout is stack-relative, not one universal directory tree. When explicitly requested, use the detected stack's documented canonical mapping. For an unlisted stack, derive a role-to-path mapping from repository evidence and authoritative guidance, show it for approval, and only then write.

```text
core role                  -> single-project canonical location
record, errors, group      -> modules/<module>/shared/contracts/
root HttpApi registration  -> lib/api.ts
transport handler          -> modules/<module>/http/<module>.handlers.ts
controller                 -> modules/<module>/controllers/<module>.controller.ts
service or use case        -> modules/<module>/services/ | use-cases/
repository/provider port   -> modules/<module>/repositories/ | providers/
module composition         -> modules/<module>/<module>.layer.ts
composition root           -> lib/server.ts
migration                  -> lib/shared/infra/migrations/
tests                      -> src/__tests__/ mirror
```

Canonical mode changes placement, never overwrite authority. Architectural roles take precedence over exact filenames.

When the resolved placement crosses workspace packages, `$monorepo` owns package creation, manifests, exports, dependency edges, and atomic cross-package coordination. Stop before partial server writes, resolve the topology through `monorepo/core/scaffolding.md`, then resume this contract inside the selected server app/package boundaries. A server-only change contained within existing packages remains owned here.

## Infrastructure Concern and Dependency Policy

Activate infrastructure concerns from requested behavior, not package presence:

| Infrastructure concern | Activation rule |
| --- | --- |
| Runtime wire validation | Serialized input or output crosses a trust boundary |
| Test tooling | A created boundary requires executable verification |
| Operational logging | Server diagnostics have an explicit owner |
| Request/trace context | Correlation must propagate through one execution |
| Outbound transport | An external provider call is required |
| Persistence | The operation promises durable state |
| Framework adapter | A public transport entrypoint is requested |
| API description | Derived from the `HttpApi` definition; never a separate artifact to scaffold unless the deployable commits `openapi.json` |
| Product analytics | The capability owns a meaningful behavioral event |
| Environment configuration | The deployable declares build- or runtime-consumed external values |

Effect modules fulfil these concerns ([Conventions](./conventions.md#what-effect-removes)). Driver and provider packages (`@effect/sql-*`, `@effect/platform-*`, `@effect/ai-*`) are still dependencies to resolve. Resolve each activated infrastructure concern as follows:

1. Reuse a compatible implementation already present.
2. Apply a documented specialization for the detected stack when available.
3. Otherwise retrieve current authoritative ecosystem guidance and derive the integration.
4. Resolve exact versions compatible with the installed graph.
5. Show the smallest exact install command, explain each dependency, and request approval.
6. Install only after approval and verify the resulting graph.

Never replace required validation with unchecked types, durable persistence with a production in-memory layer, integration with unresolved imports, or tests with unexecuted placeholders. `@effect/*` packages must match the installed `effect` version.

## Contract and Access Discovery

Use the first trustworthy contract source:

1. An existing endpoint, record, or schema in shared contracts.
2. A generated or authoritative API specification.
3. User-provided fields and behavior.

Reuse compatible partial pieces, but ask for missing behavior. A response is a record's `json` variant or an explicit schema; server-only fields are excluded with `Model.FieldOnly`. Declare every expected failure as a public error on the endpoint ([Error Handling](./error-handling.md)). Malformed input is rejected by the contract; do not scaffold parsing code.

Resolve access explicitly:

- `public`: no actor required;
- `authenticated`: a verified actor/session is required;
- `authorized`: authentication plus capability, ownership, tenant, or domain policy is required;
- `system`: a trusted job, webhook, service, or internal caller policy applies.

Transport gates are `HttpApiMiddleware` declared on the group: authentication (which provides `CurrentActor`), rate limiting, and other coarse admission checks. A `public` endpoint's group carries no authentication middleware and its controller method does not require `CurrentActor`. A `system` caller provides an explicit machine actor.

Controllers, services, or use cases own capability authorization ([Authorization](./authorization.md)): ownership, tenant membership, domain roles, target-resource lookup, and operation-specific permission invariants. Apply this test:

```text
if the rule must remain true through HTTP, a workflow, an agent tool, a CLI, or another transport:
  enforce it at or inward of the controller
else if the rule exists only to admit or shape one transport request:
  enforce it in transport middleware
```

Never pre-fetch domain resources or implement capability policy in middleware or a handler. Every alternate caller goes through the same controller.

## Foundation Roles

Create only missing roles:

```text
kernel                   ids, Actor + CurrentActor, cross-module public errors, gate keys, pagination
root contract            HttpApi with ProblemDetails middleware
configuration boundary   Config schema + ServerRuntimeConfig layer, for declared surfaces only
observability            Logger/exporter layer and attribute constants
transport gates          Authentication and RateLimit middleware layers, when activated
composition root         module layers + infrastructure layers; host entrypoint
tests                    verify every created public boundary
```

Do not add persistence, authentication, rate limiting, analytics, outbox, configuration variables, or provider services to a foundation-only scaffold unless the requested foundation activates them. When configuration is activated, follow the [configuration boundary](./configuration.md). Inward layers receive services, never a complete configuration object.

## Capability Roles

Every application-owned public capability preserves:

```text
endpoint in the module's HttpApiGroup (+ public errors)
  -> handler entry in HttpApiBuilder.group
    -> controller method
      -> one service method OR one use case
        -> repository/provider port
          -> SQL (or other) layer + migration
```

The endpoint declares input, success, status, errors, and gates. The handler calls one controller method. The controller method takes the decoded input, requires at most `CurrentActor`, returns exactly the contract's errors, and calls exactly one application boundary ([Controllers](./controllers.md)). The module layer and the composition root are patched so the graph has no open requirements.

Preserve existing compatible pagination contracts. Do not add a success envelope.

For selected provider-managed authentication/plugin endpoints, use [the documented native-handler boundary](./controllers.md#provider-managed-endpoints) instead of generating parallel endpoints and controllers. This does not exempt custom business operations or allow direct native routes to bypass required application policy.

## Application Boundary Selection

Choose a service for one-domain behavior and a self-contained read or write. Choose a use case only for multi-service orchestration, cross-service transactions, outbox coordination, or post-commit effects.

```text
one domain/repository/provider      -> controller -> service
multiple services/writes/effects   -> controller -> use case -> services
```

Do not create a use case for naming symmetry. Do not let a controller or handler orchestrate services. Resolve ambiguous domain ownership before writing.

## Persistence, Transactions, and Effects

When persistence is required but no durable layer exists, define the repository port and an in-memory test layer only as part of an explicitly approved foundation; a production capability remains blocked until durable persistence is resolved. Never imply durable behavior with process-local memory.

Do not scaffold transaction infrastructure. A multi-statement or multi-service write wraps its body in `sql.withTransaction`, owned by the service or use case that owns the invariant ([Transaction](./transaction.md)). For data APIs without shared transaction participation, use an application-owned atomic repository operation implemented by a database function. Repository records remain independent of the selected provider.

A capability that changes the schema includes its migration. Never edit an applied migration.

Classify effects before generating them:

- durable business effect -> transactional outbox or equivalent durable mechanism;
- operational diagnostic -> `Effect.log*`, best effort and non-fatal;
- product event -> `ProductAnalytics`, best effort unless explicitly durable;
- best-effort follow-up after a write -> `sql.afterCommit`;
- external effect that cannot safely retry -> after commit or through a durable worker.

Never perform an external network effect inside a transaction body.

## Atomicity, Idempotency, and Conflicts

On every run:

1. Resolve the complete requested boundary set before writing.
2. Compare required infrastructure concerns through public contracts, not filenames.
3. Reuse structural equivalents and report naming drift.
4. Create only missing files and patch compatible files narrowly.
5. Stop on incompatible or ambiguous contracts, errors, access policy, persistence, composition, or host integration.
6. Treat previously scaffolded files as ordinary maintained code, never generator-owned artifacts.

Foundation scaffolding is atomic within its resolved role set. A public capability is atomic across its complete contract-to-infrastructure flow.

## Verification and Report

Verify every created public boundary ([Server Layer Testing](./testing-service-layer.md)):

1. contract decoding and encoding, including absent server-only fields;
2. controller authorization and single-boundary delegation;
3. service or use-case behavior;
4. the real handlers and gates through the in-memory generated client, including one declared error and one defect on the raw wire;
5. repository behavior against the real database when a repository layer is generated;
6. type-check of the composition root (no open requirements), lint/format, and the production build.

Use real infrastructure only for infrastructure-owned guarantees. Do not mutate unrelated configuration to hide failures; distinguish scaffold-caused failures from pre-existing drift.

Report:

- detected runtime, host, installed Effect versions, layout mode, dependency/build manager, access policy, and persistence;
- authoritative sources consulted and their version applicability;
- dependencies approved, installed, declined, or blocked;
- roles and files reused, created, patched, blocked, or omitted;
- application-boundary and authorization ownership decisions;
- verification commands and outcomes;
- remaining user actions.

Do not commit a retrieval log or generator manifest.

## Runtime Specializations

- [Node.js scaffolding](../runtimes/nodejs/scaffolding.md)

For a host or runtime without a documented specialization, derive the entrypoint and serving integration from repository evidence and the installed Effect version's documentation. The inward roles do not change.
