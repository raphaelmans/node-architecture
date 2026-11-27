# Client Architecture Diagrams (ASCII)

This file is a visual companion to the written docs in `client/core/` and `client/frameworks/`.

Path labels use the single-project topology. In a monorepo, substitute activated contract/domain/UI packages and keep client features plus composition in the deployable client app; the arrows and ownership do not change.

---

## 1) Documentation Structure (This Repo)

```
client/
  README.md
  diagrams.md

  core/                           # framework-agnostic
    README.md
    onboarding.md
    architecture.md
    conventions.md
    composition-root.md
    configuration.md
    client-api-architecture.md
    validation-schema.md
    domain-logic.md
    server-state-tanstack-query.md
    query-keys.md
    state-management.md
    error-handling.md
    access-control.md
    logging.md
    product-analytics.md
    testing.md
    testing-vitest.md
    realtime.md
    folder-structure.md
    scaffolding.md

  frameworks/                      # framework-specific
    README.md
    reactjs/
      README.md
      overview.md
      conventions.md
      composition-react.md
      environment.md
      server-state-patterns-react.md
      error-handling.md
      access-control.md
      forms-react-hook-form.md
      realtime-react.md
      ui-shadcn-radix.md
      state-zustand.md
      scaffolding.md
      metaframeworks/
        nextjs/
          README.md
          overview.md
          routing-convention.md
          routing-ssr-params.md
          environment.md
          folder-structure.md
          url-state-nuqs.md
          access-control.md
          api-client.md
          realtime-supabase.md
          testing-vitest.md
          scaffolding.md

legacy/
  client/                         # detailed historical references (non-canonical)
    01-zod-schema-architecture.md
    ...
```

---

## 2) Runtime Structure (Layers + Data Flow)

Key rule:

- Components never call transport (HTTP) directly.

Preferred call chain:

```
UI interaction
  |
  v
[Route layer (metaframework)]
  - SSR/RSC, params/searchParams parsing
  - composes feature business components
  |
  v
[Feature business component]
  - orchestrates sections, form wiring, loading/error UI
  - calls query adapter (does NOT call transport)
  |
  v
[Query adapter (server/IO state)]
  - defines queryKey + useQuery/useMutation
  - owns invalidation / optimistic updates
  - emits typed success analytics when it owns the action
  - depends on the <Feature>Api type; imports no effect module
  |
  v
[featureApi boundary]
  - one per feature domain: make<Feature>Api(run) -> plain object of Promise functions
  - selects the endpoint and maps arguments
  - maps contract type -> feature model
  - runs Effect programs through RunApi (the Promise boundary)
  |
  v
[RunApi (Promise boundary)]
  - runs the effect on the one ManagedRuntime
  - normalizes every failure: Cause -> AppError (toAppError)
  - reports non-declared failures once
  |
  v
[clientApi = ApiClient (generated HttpApiClient)]
  - derived from the shared HttpApi definition
  - base URL, credential attachment, retry/timeouts (if global)
  - encodes requests, decodes responses and declared errors with the contract
  - typed failures: declared errors, transport, decode
  |
  v
Network
```

Where the hard rules live:

```
Contract decoding:         clientApi (generated from the HttpApi definition)
Promise + AppError boundary: RunApi
Cache + invalidation:      query adapter
Transport details:         clientApi (implementation varies)
Route parsing + SSR:       metaframework docs (Next.js)
Wire contract source:      resolved module-local or contract-package boundary
Operational logging:       AppLogger -> debug/Sentry adapters
Product analytics:         ProductAnalytics -> consent-aware adapter(s)
Dependency lifecycle:      client composition root + named factories
```

Shared contract flow:

```text
src/lib/api.ts + src/lib/modules/<module>/shared/contracts/*   (HttpApi definition)
                         |
             +-----------+-----------+
             |                       |
             v                       v
      generated ApiClient     HttpApi handlers (HttpApiBuilder.group)
      encodes + decodes       decode input, encode output + declared errors
             |                       |
             v                       v
      featureApi -> model     controller
                                      |
                                      v
                               use case/service
```

The shared module contains wire contracts only. Database entities stay server-side; form schemas and view models stay client-side.

---

## 3) State Management (Decision Flow)

Use this as a PR review checklist.

```
What kind of state is it?

1) Is it async / IO / server-derived?
   -> Server-state cache (TanStack Query)

2) Is it shareable/bookmarkable via URL?
   -> URL state adapter (Next.js: nuqs)

3) Is it form state (validation + dirty/submission state)?
   -> Form library (React: react-hook-form)

4) Does it have explicit states, guarded transitions, or a complex workflow?
   -> State machine (XState)

5) Is it shared UI coordination state (client-derived)?
   -> Store/provider (React: Zustand)

6) Is it local and ephemeral?
   -> Component-local state
```

Rule of thumb:

```
Do NOT duplicate server/IO state into a store.
Store only IDs/flags and derive server objects from the query cache.
```

---

## 4) Logging, Analytics, and Correlation

```text
Client composition root
  |
  +--> createAppLogger() ---------> debug sink (local)
  |                          \----> Sentry sink (optional/filtered)
  |
  +--> createProductAnalytics() -> consent -> analytics adapter(s)
  |
  +--> ManagedRuntime(ApiClient.layer) -> makeRunApi(runtime, report -> AppLogger)
  |
  +--> make<Feature>Api(runApi)
```

```text
Create mutation
  -> featureApi
  -> RunApi -> ApiClient -> server
  <- typed result / AppError -------> AppLogger record (non-declared failures only)
  +-> ProductAnalytics success event
  +-> cache update
  -> toast/navigation
```

```text
Common context (route/release/trace/safe actor)
  -> logger adapter enrichment
  -> analytics adapter identity/consent

Never:
  business DTO + { logger, analytics, traceId, runtimeContainer }
```

---

## 5) Edit/Update Form Success Flow (External Data Re-Sync)

```text
Edit/Update Form (reads external query data)
  |
  v
useForm(...) + useQueryProfileCurrent()
  |
  +--> useProfileFormSyncFromQueryData({ data: query.data, reset })
  |       - whenever query.data changes:
  |         reset(mapQueryDataToFormDefaults(query.data))
  |
  v
onSubmit = useCatchErrorToast(async () => {
  await updateMut.mutateAsync(payload)
  await onSubmitInvalidateQueries()    // active matches refetch during invalidation
  // optional navigation
})
  |
  v
query.data refreshes from server
  |
  v
sync hook runs reset(...) with fresh values
  |
  v
UI now matches persisted server truth
(same state as page refresh; checkbox/config values included)
```

Rules:

- Edit/update forms do not reset to empty defaults on success.
- Success path re-syncs from refreshed external data.
- Keep each unit single-responsibility:
  - `onSubmitInvalidateQueries`: invalidation only
  - `useProfileFormSyncFromQueryData`: query-data -> form reset only
- Add explicit `query.refetch()` only for a documented exception: invalidation is configured not to refetch, the target is disabled/inactive but must refresh immediately, or the flow skips invalidation.
