# Client Scaffolding Slice

Use this slice when the user invokes `$client scaffold`, asks to bootstrap missing client foundations, or requests one repository-aware feature operation. It applies to listed and unlisted client frameworks. Load the relevant architecture slices and derive stack-specific execution from repository evidence and current primary sources.

## Commands and Scope

```text
$client scaffold foundation
$client scaffold <feature>/<operation>
$client scaffold <feature>/<operation> using canonical layout
```

`foundation` creates only missing cross-feature infrastructure. A feature operation is the client portion of one operation's vertical slice: one real view-to-network flow plus only its missing prerequisites. Never generate example features or install a new application framework merely to match a known specialization.

An unlisted framework is not unsupported. Use the generic contract, inspect its repository conventions, retrieve current official framework/runtime resources, and derive the specialization. A framework-neutral foundation may proceed when its complete role set is resolved. A feature operation must resolve its complete UI/framework integration before any writes.

## Preflight Before Writes

1. Confirm the target API is Effect-based and locate its contract definition; then detect the installed Effect version, language, framework, runtime/metaframework, package/build manager, installed versions, module format, workspace, source root, routes/views, aliases, composition roots, and tests.
2. Inspect existing contract, validation, configuration, error, transport, server-state, form, telemetry, runtime, and test infrastructure through public behavior.
3. Discover the actual operation, trustworthy request/response contract, cache/synchronization identity, UI intent, and success/failure behavior.
4. Classify every required boundary as `reuse`, `create`, `patch`, `blocked`, or `not-needed`.
5. Retrieve current primary sources for version-sensitive dependency, configuration, lifecycle, module-format, build, and deployment decisions.
6. Resolve exact compatible dependencies, show the smallest exact install command and rationale, and ask for approval.
7. Validate the complete plan, install approved dependencies, verify the graph, and only then write.

Evidence priority:

```text
target repository + manifest/lock/config/installed types
  -> repository core architecture docs
    -> version-matched official documentation
      -> official release notes/source
        -> non-primary sources only with explicit approval
```

Fail closed on missing or contradictory evidence before affected writes. Do not persist a retrieval log or generator manifest.

## Safety and Atomicity

- Preserve unrelated and dirty work.
- Never overwrite, including canonical mode.
- Reuse structural equivalents despite naming differences.
- Do not create parallel transports, schema libraries, errors, telemetry, runtimes, feature APIs, or state layers.
- Do not emit placeholder DTOs, unresolved imports, fake endpoints, TODOs, generated headers, or scaffold metadata.
- Patch dirty files only when narrow and unambiguous.
- Treat prior scaffolded files as ordinary maintained code.

Foundation scaffolding is atomic within its resolved role set. A feature operation is atomic across its complete framework/view-to-network flow; do not write inner layers while a required UI/framework adapter remains unresolved.

## Layout Mode

Default to adaptive placement: preserve compatible repository paths and stack idioms while enforcing architectural roles.

Canonical layout is stack-relative. Use a documented specialization when available. For an unlisted stack, derive and show a role-to-path mapping for approval:

```text
shared wire contract       -> stack-native location
client transport           -> stack-native location
feature API                -> stack-native location
state/query adapter        -> stack-native location when activated
view/coordinator           -> stack-native location
composition root           -> stack-native location
tests                      -> stack-native location
```

Canonical mode changes placement, never overwrite authority.

In a workspace, load `workspace`. `$client` owns work inside resolved client app/package boundaries; `$monorepo` owns package creation, manifests, exports, dependency edges, and atomic cross-package changes. Stop before partial client writes when that coordination is required.

## Infrastructure Concern Resolution

Activate only behavior the requested scaffold needs:

| Infrastructure concern | Activation rule |
| --- | --- |
| Runtime validation | Serialized data crosses a trust boundary |
| Server state | Remote query, mutation, cache, or subscription exists |
| Forms | Non-trivial validated input workflow exists |
| Operational logging | Boundary diagnostics have an explicit owner |
| Remote reporting | Production reporting is explicitly required |
| Product analytics | A meaningful feature-owned behavioral event exists |
| Transport | The feature calls an external/server boundary |
| Browser build configuration | The deployable declares public values consumed while producing browser output |
| Browser runtime configuration | Public browser values must be delivered independently of the build |
| Tests | A created public boundary needs executable verification |

Do not choose packages in the generic slice. Reuse compatible repository implementations first, then a documented stack specialization, then current official ecosystem guidance. Resolve exact versions and obtain dependency approval. Package-specific fallbacks belong to the selected specialization; never replace required validation, remote-state ownership, or tests with ad hoc code.

## Contract Discovery

Use the first trustworthy source:

1. The existing shared `HttpApi` definition (Effect `Schema`): the endpoint, its payload, success, and declared errors.
2. A generated or authoritative API specification, for an API the application does not own.
3. An existing handler's request and response schema.
4. User-provided fields and behavior.

Ask for missing details. Never infer wire types from view names or persistence entities. If the endpoint is missing from the contract definition, adding it is a server-contract change: add it only when no canonical contract exists and enough is known, following the server scaffolding contract through installed `$server` (and `$monorepo` when the contract package changes), rather than inventing a client-side copy. Do not add a second schema library or a hand-written transport beside the generated client. UI/form schemas compose the contract payload rather than copy it.

## Foundation and Feature Roles

Create only missing foundation roles:

```text
application errors (AppError + single classifier)
operational logging port
generated client service + API runner
composition root (owns the one managed runtime)
configuration boundary when activated
product analytics when activated
tests for created boundaries
```

Add request scope only when the client performs server rendering and a dependency captures request-bound state. Hide providers behind narrow ports/factories and inject specific dependencies or normalized configuration rather than a runtime container/environment object. Do not scaffold browser runtime loading unless independent delivery is required.

Keep live dependencies such as consent, identity, request context, and stores outside `BrowserBuildConfig`; compose them alongside focused build values at runtime.

For server-backed features preserve:

```text
view or interaction adapter
  -> state/query adapter when activated
    -> feature API
      -> API runner -> generated client
        -> network
```

The generated client decodes responses with the contract; do not hand-write parsing. Normalize failures once at the API runner, and keep cache/synchronization mechanics out of presentation code. Use the smallest orchestration owner; require one server-owned workflow endpoint for atomic remote mutations.

## Known and Derived Specializations

- For React, load `scaffolding` + `react`. The React specialization resolves runtime validation to Effect `Schema` through the shared contract, server state to TanStack Query, non-trivial forms to React Hook Form through the app-owned `schemaResolver`, local logging to an existing logger or `debug` behind `AppLogger`, component tests to the existing runner plus React Testing Library, and transport to the generated `HttpApiClient` over platform `fetch` exposed as `ApiClient`. Do not activate a package merely because it is installed, and do not infer build-tool plugins merely because Vitest is used. The only safe fallbacks are narrow: an API the application does not own (no `HttpApi` definition) may use platform `fetch` behind an adapter in `common/clients/`; declined optional analytics may use a typed no-op adapter; declined remote reporting leaves local logging only. A serialized-contract, server-state, complete-UI, or required-test boundary stays blocked when its infrastructure cannot be resolved.
- For Next.js, load `scaffolding` + `react` + `nextjs` and verify router, Server/Client boundaries, config format, environment behavior, and the production build against installed versions.
- For any other framework, keep `scaffolding` loaded, add the architecture slices the operation activates, inspect repository conventions, retrieve official sources, and derive the integration. Never stop merely because the stack lacks a named slice.

## Verification and Handoff

Run focused tests for every generated contract and boundary, then the repository's type/compile checks, touched-file lint/format checks, and relevant production build.

Report detected stack/layout/tooling/transport, consulted sources and version applicability, dependency decisions, reused/created/patched/blocked roles and files, verification outcomes, and remaining actions.
