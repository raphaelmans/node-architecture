# Server Scaffolding Slice

Use this slice when the user invokes `$server scaffold`, asks to bootstrap missing server foundations, or requests one repository-aware public capability for a `<module>/<operation>`. The safety, evidence, and idempotency guarantees are general; the roles it creates are Effect artifacts: schema contracts in one HTTP API definition, services with layers, and layer composition. Load the relevant architecture slices and derive execution from repository evidence and the installed Effect version.

## Commands and Scope

```text
$server scaffold foundation
$server scaffold <module>/<operation>
$server scaffold <module>/<operation> using canonical layout
```

`foundation` creates only missing cross-capability infrastructure. A public capability is the server portion of one operation's vertical slice: one real contract-to-infrastructure flow plus only its missing prerequisites. Never generate examples.

A repository that does not use Effect is not converted by a scaffold. Stop and report that this architecture requires Effect; adopting it is a migration the user must request explicitly. Do not initialize an application, install Effect or a host framework without approval, or rewrite existing modules to fit a documented example.

A foundation scaffold may proceed when its complete role set is resolved. A public capability must resolve its complete transport and durable behavior before any writes.

## Preflight Before Writes

1. Detect the runtime, host (standalone server or a host framework mounting the web handler), build and dependency managers, the installed `effect` and `@effect/*` versions, module/package boundaries, workspace layout, source roots, composition roots, and tests.
2. Inspect the root API definition, existing groups, public errors, transport gates, the current-actor key, the SQL client layer and migrations, the configuration service, logging/observability layers, analytics, and tests through public behavior.
3. Discover the operation, explicit access policy, input/response contract, domain ownership, reads/writes, persistence, transaction boundary, side effects, and failure behavior.
4. Select one service or one use case as the controller's application boundary.
5. Classify every required boundary as `reuse`, `create`, `patch`, `blocked`, or `not-needed`.
6. Resolve exact Effect APIs from the installed version's bundled guide, examples, and type declarations; retrieve version-matched primary sources for other packages.
7. Resolve exact compatible dependencies (all Effect packages on one release line), show the smallest exact install command and rationale, and ask for approval.
8. Validate the complete plan, install approved dependencies, verify the graph, and only then write.

Evidence priority:

```text
target repository + locks/config/installed types or source
  -> repository core architecture docs
    -> the installed Effect version's bundled guide, examples, and declarations;
       version-matched official documentation for other packages
      -> official release notes/source
        -> non-primary sources only with explicit approval
```

Fail closed on missing or contradictory evidence before affected writes. The HTTP API definition is the default transport; if the repository also exposes another Effect transport, ask which should expose the capability, and reuse the same controller and schemas. Do not persist a retrieval log or generator manifest.

## Safety and Atomicity

- Preserve unrelated and dirty work.
- Never overwrite, including canonical mode.
- Reuse structural equivalents despite naming differences.
- Do not create parallel controllers, error types, persistence ports, or composition roots.
- Do not generate what Effect replaces: factories, a container, paired interfaces, an error base class or formatter, a transaction manager or transaction parameters, a logger port, a request-context store, a response envelope, a second schema library, or a second transport.
- Do not emit placeholder contracts, unresolved imports, fake persistence, TODOs, unknown-access endpoints, generated headers, or scaffold metadata.
- Patch dirty files only when narrow and unambiguous.
- Treat prior scaffolded files as ordinary maintained code.

Foundation scaffolding is atomic within its resolved role set. A public capability is atomic across its complete contract-to-infrastructure flow; do not write inward layers while a required host mount or durable layer remains unresolved.

## Layout Mode

Default to adaptive placement: preserve compatible repository paths and idioms while enforcing architectural roles.

Canonical layout is stack-relative. Use the documented mapping when requested; otherwise derive and show a role-to-path mapping for approval:

```text
contract (record, errors, API group) -> browser-safe contract location
transport handlers                   -> module transport location
controller                           -> module location
service or use case                  -> module location
repository port + layers             -> module location
provider service                     -> module or shared infrastructure
module layer + composition root      -> module / deployable
migration                            -> shared infrastructure migrations location
tests                                -> mirrored test location
```

Canonical mode changes placement, never overwrite authority.

In a workspace, load `workspace`. `$server` owns work inside resolved server app/package boundaries; `$monorepo` owns placement, package creation, manifests, exports, dependency edges, and atomic cross-package changes. Placement resolves explicit scope first, then cohesive existing module ownership, then package defaults for a new monorepo module. Stop before partial server writes when that coordination is required.

## Infrastructure Concern Resolution

Activate only behavior the requested scaffold needs:

| Infrastructure concern | Activation rule |
| --- | --- |
| Runtime wire validation | Serialized data crosses a trust boundary |
| Test tooling | A created public boundary needs executable verification |
| Operational logging | Server diagnostics have an explicit owner |
| Request/trace context | Correlation must propagate through an execution |
| Outbound transport | An external provider call exists |
| Persistence | The operation promises durable state |
| Transport entry | A public entrypoint is requested |
| API description | Derived from the definition; a committed artifact only when the deployable has external consumers |
| Product analytics | A meaningful capability-owned behavioral event exists |
| Environment configuration | The deployable declares build- or runtime-consumed external values |

Effect's own modules fulfil most of these concerns; driver, platform, and provider packages are still dependencies to resolve. Reuse compatible repository implementations first, then a documented specialization, then current official guidance. Resolve exact versions and obtain dependency approval. Never replace required validation with unchecked data, durable persistence with a production in-memory layer, or tests with placeholders. Do not activate authentication, analytics, an outbox, rate limiting, workflows, AI, or persistence merely because a package is installed.

## Contract and Access Discovery

Use the first trustworthy contract source:

1. An existing endpoint, record, or schema in shared contracts.
2. A generated or authoritative API specification.
3. User-provided fields and behavior.

Ask for missing behavior. A response is a record's wire variant or an explicit schema, with server-only fields excluded by declaration; never infer a public response from a persistence shape. Declare every expected failure as a public error on the endpoint. Malformed input is rejected by the contract; do not scaffold parsing code. Do not add a success envelope; preserve existing compatible pagination contracts.

Require one explicit access policy: `public`, `authenticated`, `authorized`, or `system`.

Transport gates are contract middleware declared on the group: authentication, which provides the current actor, rate limiting, and other coarse admission checks. A public endpoint's group carries no authentication gate and its controller method requires no actor. A system caller provides an explicit machine actor.

The controller, service, or use case owns capability authorization: ownership, tenant membership, domain roles, target-resource lookup, and operation-specific permission invariants.

```text
must remain true for every entrypoint: contract endpoint, foreign-protocol route, host call, tool, workflow
  -> controller, service, or use case

exists only to admit one transport request
  -> transport gate
```

Never pre-fetch domain resources or implement capability policy in a gate or handler. Every alternate caller goes through the same controller.

## Foundation and Capability Roles

Create only missing foundation roles:

```text
kernel: branded ids, actor + current-actor key, cross-module public errors, gate keys, pagination
root API definition with problem-details handling for undecodable requests
configuration service for the activated lifecycle surface
logging / observability layer selection
route layer and server entrypoint or host mount
composition root
tests for created boundaries
```

Do not activate persistence, authentication, rate limiting, analytics, outbox, configuration variables, or providers without requested behavior. When configuration is activated, keep lifecycle schemas deployable-owned, ignore unrelated ambient variables, and let inward layers receive services, never a complete configuration object. Treat publication/deployment credentials as inputs to a separate side-effect task.

Every application-owned public capability preserves:

```text
endpoint in the module's API group (input, success, status, errors, gates)
  -> handler: one controller method
    -> controller method: decoded input, at most the current actor, exactly the contract's errors
      -> one service OR one use case
        -> repository port + durable layer / provider service
module layer and composition root patched so no requirement is open
```

Adding an operation to an existing module extends its files; it does not create parallel ones.

For selected provider-native authentication/plugin endpoints, mount the documented handler without generating endpoints or controllers. This boundary is limited to provider-managed behavior; custom application operations and directly reachable native endpoints must still enforce required policy. Load [Better Auth](runtimes/better-auth.md) or [Supabase](runtimes/supabase.md) when selected.

Use a service for one-domain behavior. Use a use case only for multi-service orchestration, cross-service transactions, outbox coordination, or post-commit effects. Do not create a use case for naming symmetry, and do not let controllers or handlers orchestrate services.

## Persistence, Transactions, and Effects

Load the selected persistence leaf: [Effect SQL](runtimes/effect-sql.md) by default, [Supabase](runtimes/supabase.md) when its data API is used. Keep application records and ports independent of the provider. Organization access work also loads the tenancy/authorization/RBAC leaves as relevant.

Do not scaffold transaction infrastructure. A multi-statement or multi-service write wraps its body in the SQL client's transaction, owned by the service or use case that owns the invariant. For data APIs without shared transaction participation, use an application-owned atomic repository operation implemented by a database function.

A persistence-promising public capability remains blocked until durable storage is resolved; an in-memory layer is a test double, never production behavior. A capability that changes the schema includes its migration (`src/lib/shared/infra/migrations/` in the documented mapping); never edit an applied migration.

Classify effects:

- durable business effect -> transactional outbox or equivalent durable mechanism;
- operational diagnostic -> Effect logging, best effort;
- product event -> the analytics service, best effort unless explicitly durable;
- best-effort follow-up after a write -> the after-commit hook;
- external effect that cannot safely retry -> after commit or a durable worker.

Never perform an external network effect or CPU-heavy work inside a transaction body.

## Known and Derived Specializations

For AI tools or workflow business activities, load [AI boundaries](operations/ai-boundaries.md) and the selected runtime leaf. Preserve the controller boundary for internal operations as well as public ones; pure engine control steps require no controller.

- For Node.js, load `scaffolding` + `runtimes` and apply the Node.js mapping: strict TypeScript (block a repository that cannot enable it), one Effect release line, standalone serving or a host mount. A public capability is atomic: if the host mount cannot be resolved, write no inward capability files.
- For Next.js, verify the installed version, require the Node.js runtime target, and apply the host mapping (the shared runtime file, the `runServer` helper for pages and actions, one catch-all route): created once per deployable, after which adding a capability touches no host file. Preserve existing provider-managed auth mounts and non-Effect routes, which take precedence by path.
- For another JavaScript runtime or host, keep the inward roles and derive the entrypoint and serving integration from repository evidence and the installed Effect version's documentation.

## Verification and Handoff

Verify every created public boundary:

1. contract decoding and encoding, including absent server-only fields;
2. controller authorization and single-boundary delegation;
3. service or use-case behavior;
4. the real handlers and gates through the in-memory generated client, including one declared error and one defect on the raw wire;
5. repository behavior against the real database when a repository layer is generated;
6. typecheck of the composition root with no open requirements, lint/format, and the production build, then start the deployable with its real commands: it fails fast on missing configuration, a host build does not require runtime-only secrets, and the new endpoint is served through the real mount.

Use real infrastructure only for infrastructure-owned guarantees. Do not mutate unrelated configuration to hide failures; distinguish scaffold-caused failures from pre-existing drift.

Report detected runtime, host, installed Effect versions, layout mode, tooling, access policy, and persistence; consulted sources and version applicability; dependency decisions; application and authorization ownership; reused/created/patched/blocked roles and files; verification outcomes; and remaining actions.
