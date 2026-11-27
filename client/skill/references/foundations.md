# Foundations Slice

Use this slice for architecture boundaries, feature placement, composition roots, dependency lifetimes, and cross-runtime domain placement.

## Contents

- [Decision order](#decision-order)
- [Layer ownership](#layer-ownership)
- [Feature structure](#feature-structure)
- [Factories and lifetimes](#factories-and-lifetimes)
- [Configuration boundaries](#configuration-boundaries)
- [Domain placement](#domain-placement)
- [Review checklist](#review-checklist)

## Decision Order

For scaffolding, treat the roles below as portable contracts rather than universal filenames. Preserve compatible placement in the target repository. A documented framework specialization may supply a canonical mapping; for an unlisted framework, derive and approve that mapping from repository evidence and current official guidance before writing.

Single-project and monorepo topologies are equal canonical mappings. Load `workspace` when roles cross package boundaries; the TypeScript/React paths below remain the single-project specialization rather than a requirement to colocate a workspace.

Place behavior by asking, in order:

1. Is it transport-specific (base URL, credential attachment, retry/timeout wiring)? Put it in the generated `clientApi` service or the metaframework boundary.
2. Is it endpoint selection, argument mapping, or contract-to-model mapping? Put it in the feature API. Error classification belongs to the API runner, never to a feature.
3. Is it a serialized client/server contract? Put it in the resolved shared-contract boundary: the owning module locally or an activated contract package when cross-package.
4. Is it query, mutation, or cache behavior? Put it in the query adapter.
5. Is it a pure cross-runtime rule? Put it in the owning module's shared domain boundary; extract a domain package only for genuine cross-runtime/package reuse.
6. Is it client-only view-model logic? Keep it in the feature's `domain.ts` or `helpers.ts`.
7. Is it UI workflow orchestration? Keep it in the business component or a justified composed hook.
8. Is it render-only? Keep it in a presentation component.

Promote feature code to `common` only when multiple features use it, no one feature owns it, and a stable contract exists.

## Layer Ownership

```text
route/page
  -> business component
    -> query adapter
      -> feature API
        -> client API
          -> network
```

- Routes own params, layouts, SSR/RSC boundaries, and access composition.
- Business components own form setup, loading/error wiring, navigation, and route-local sequencing through named query/cache operations.
- Query adapters own server-state lifecycle and cache mechanics.
- Feature APIs own endpoint selection, argument mapping, and contract-to-model mapping. They run effects through the injected runner and return Promises.
- The API runner owns the Promise boundary, failure classification into `AppError`, and one report per non-declared failure.
- The client API is generated from the shared contract definition and owns encoding, decoding, base URL, credentials, and global retry.
- Effect stays at this edge: the generated client, the runner, and schemas use it; query adapters, components, stores, and UI do not.
- Presentation components receive props or form context and render.
- Providers coordinate app-wide ports; they do not fetch and redistribute server entities.

Do not add a client controller merely to add another hop. Add a workflow abstraction only when a real multi-step UX flow benefits from an independently testable coordinator.

## Feature Structure

The following TypeScript/React-shaped paths are the documented React specialization. Other frameworks map the same ownership roles to their native view, state, composition, and test conventions instead of copying these filenames.

Keep cross-feature infrastructure under `src/common/`:

```text
src/common/
  api/            # generated client service + API runner
  errors/
  query-keys/
  toast/          # provider-neutral toast facade + adapter
  logging/
  analytics/
  runtime/
    browser.ts
    request.ts
  clients/
```

Do not create a parallel top-level `src/runtime/` or `src/lib/common/` infrastructure tree when this architecture is being applied.

```text
src/features/<feature>/
  components/
    <feature>-view.tsx
    <feature>-fields.tsx
  api.ts
  api.runtime.ts
  hooks.ts
  schemas.ts
  types.ts
  helpers.ts
```

Add only when justified:

- `domain.ts` for feature-local pure rules;
- `sync.ts` for multi-query cache coordination;
- `realtime-api.ts` and `realtime-api.runtime.ts` for subscriptions;
- `query-options.ts` for prefetch/RSC query options;
- `stores/` for feature-owned coordination state;
- `machines/` for explicit complex interaction state;
- a `hooks/` directory when the root hook file is no longer cohesive.

`api.runtime.ts` exposes a composition-root-owned accessor and stable mock target. It must not construct a hidden singleton.

## Factories and Lifetimes

Use factories for dependency-heavy or swappable infrastructure:

```text
createAppLogger(config)
createProductAnalytics(config)
one managed runtime providing the generated client service
makeRunApi(runtime, report)        # the API runner
make<Feature>Api(run)
```

Logging and analytics stay plain factories. Only the API transport is an Effect layer; the composition root is the single place that turns it into a runtime, and nothing outside it runs effects or imports the runtime.

The composition root owns construction order and lifecycle. Inject specific dependencies: a feature API receives the runner and nothing else by default.

In the browser, `src/common/runtime/browser.ts` owns `createBrowserRuntime(...)` and a module-cached `getBrowserRuntime()`; other modules import specific accessors such as `getAppLogger`, `getProductAnalytics`, or `getUserApi`. Only that module sees the complete runtime object, the `ManagedRuntime`, and the runner. The `ManagedRuntime` builds its layer once on first use and lives for the page; call `dispose()` only at a real teardown (tests, microfrontend unmount). A feature's `api.runtime.ts` re-exports the accessor (or a `userApi` instance derived from it) as the stable mock target.

Server rendering does not call the application's own HTTP API: it runs the capability in process through the server's runtime with the request's actor and seeds the cache with the same feature model. The browser `ApiClient` runtime is never constructed on the server. Create a request-scoped logger only when it captures request context. If a deployment genuinely needs server-side HTTP to a separate API origin, build a request-scoped `ApiClient` runtime that reads that request's credentials and dispose it when the request ends.

Do not inject `{ runtime }` or expose `useRuntime()` as a service locator.

Lifetime defaults:

- Browser infrastructure: one application-scoped instance.
- Stateless SSR infrastructure: application-scoped when it captures no request or actor data.
- Request-contextual SSR infrastructure: one instance per request.
- Tests: one graph per test using the same factories with fakes, spies, or no-op adapters.

Never create factories for React components, schemas, pure helpers, simple hooks, or immutable values.

## Configuration Boundaries

Classify browser configuration by lifecycle:

- `BrowserBuildConfig` is public configuration embedded into browser output by the selected build tool.
- `BrowserRuntimeConfig` is an optional public resource loaded when dependent browser work begins; it is not an environment variable.

Decode browser configuration with Effect `Schema` from an explicit object whose public variables are referenced statically by name, so the bundler can inline them. Do not use Effect `Config` or an environment `ConfigProvider` in the browser: dynamic lookup reads nothing after bundling (`Config` is the server mechanism). Activate `BrowserRuntimeConfig` only for genuinely independent delivery (for example one artifact promoted across deployments); decode it when the dependent work begins, and let a failure block only that work rather than silently falling back to build values.

Executable schemas belong to the deployable application and are authoritative. `.env.example` is a checked, human- or agent-authored projection of environment-backed build fields. Validation accepts unrelated ambient variables but returns only declared normalized fields and never prints supplied values in errors.

External names stop at the configuration boundary. Composition maps typed surfaces into focused options or ports; reusable packages and framework providers never receive a complete environment/configuration object. Retrieve current framework/build-tool documentation before implementing exact loading, exposure, or module syntax.

Do not place live application dependencies in `BrowserBuildConfig`. Supply mutable consent policies, identity/session state, request context, stores, and other runtime services separately from focused build values. A singleton adapter may retain a live policy port, but it must not snapshot mutable user state from the build configuration.

## Domain Placement

Use this precedence:

1. Wire request/response/public error: the resolved isomorphic contract boundary (the root API definition, browser-safe kernel, and `src/lib/modules/<module>/shared/contracts/` in the single-project mapping, or an activated contract package when cross-package).
2. Cross-runtime pure rule or transform: the owning module's shared boundary, with a domain package activated only for genuine cross-runtime/package reuse.
3. Client-only feature rule or view model: `src/features/<feature>/domain.ts` or `helpers.ts`.

Shared code must remain isomorphic and side-effect free. It may import `effect` core modules, `effect/schema`, and the definition modules of `effect/http-api`. It must not import SQL or platform packages, server services or layers, server auth, environment access, browser globals, React, stores, or query hooks. The contract schema owns wire encoding; map to a plain feature model only where the client needs one.

## Review Checklist

- Every layer owns only its documented responsibility.
- Components do not call the API client, run effects, or use the server-state cache client directly.
- Feature APIs are created through `make<Feature>Api(run)`, consumed through the `<Feature>Api` type, and reject only with `AppError`.
- Query adapters and components import no Effect module.
- The composition root is the only owner of infrastructure lifecycle.
- No consumer receives the entire runtime container.
- Browser build/runtime surfaces remain distinct and only activated surfaces are scaffolded.
- Browser and SSR lifetimes cannot leak actor/request context.
- Shared domain code is safe in both client and server runtimes.
- Existing legacy code is reported, not broadly rewritten outside scope.

## Derivation Sources

This installed reference is derived from the source repository's client README, core README, onboarding, architecture, conventions, composition-root, folder-structure, domain-logic, and diagrams documents. These paths are provenance; do not attempt to load them from an installed skill.
