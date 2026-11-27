# Folder Structure (Agnostic)

This document describes framework-agnostic client directory conventions. The trees below are the single-project topology mapping; [monorepo architecture](../../monorepo/core/architecture.md) maps the same roles to deployable apps and activated packages.

## High-Level Structure

```text
src/
  <routes>/            # Metaframework-owned routes (Next.js: app/)
  common/              # App-wide shared utilities
    api/               # ApiClient service (generated client) + RunApi Promise boundary
    errors/            # AppError contract + toAppError
    query-keys/        # Server-state cache keys (cross-feature)
    toast/             # Toast facade + provider adapters
    logging/           # AppLogger + context/redaction/sampling + debug/Sentry adapters
    analytics/         # Typed ProductAnalytics + consent/identity + vendor adapters
    runtime/           # Browser/request composition roots; owns infrastructure lifecycle
    clients/           # Non-API client wrappers (external HTTP APIs, realtime)
  components/          # Shared UI components
  features/            # Feature modules (primary unit of organization)
  hooks/               # Global framework hooks (React only)
  lib/
    api.ts             # Root HttpApi definition (shared contract)
    shared/kernel/     # Browser-safe ids, public errors, pagination, gate keys
    modules/<module>/shared/
      contracts/       # Canonical client/server contracts (Schema + HttpApiGroup)
      domain.ts        # Optional cross-runtime pure domain logic
```

## Topology Mapping

| Client role | Single-project topology | Monorepo topology |
| --- | --- | --- |
| Client routes/features/common infrastructure | `src/*` | `apps/<client>/src/*` |
| Shared wire contracts | `src/lib/api.ts`, `src/lib/shared/kernel/*`, `src/lib/modules/<module>/shared/contracts/*` | `packages/contracts/<module>/*` when the contract crosses packages |
| Shared pure domain rules | `src/lib/modules/<module>/shared/*` | `packages/domain/<module>/*` only when genuinely cross-runtime/package |
| Shared UI | `src/components/*` | `packages/ui/<ui-system>/*` only when multiple client apps consume it |
| Client composition root | `src/common/runtime/*` | Remains owned by `apps/<client>` |

Do not extract app-local feature code merely because a workspace exists. Cross-package creation, manifests, exports, and dependency edges follow the [monorepo scaffolding contract](../../monorepo/core/scaffolding.md).

Metaframework-specific routing conventions:

- Next.js: `client/frameworks/reactjs/metaframeworks/nextjs/folder-structure.md`

## Feature Module Structure

```text
src/features/<feature>/
  components/
    <feature>-view.tsx          # business component (composition + wiring)
    <feature>-fields.tsx        # presentation components (render-only)
  api.ts                        # make<Feature>Api(run) + <Feature>Api type
  api.runtime.ts                # re-exports composition-root-owned API accessor (stable mock target)
  hooks.ts                      # query adapter (framework-specific)
  schemas.ts                    # UI/form schemas composed from shared contracts
  types.ts                      # feature models that differ from the contract type
  helpers.ts                    # contract-to-model mapping + small pure helpers
```

## Feature Starter Contract

Required files for a new feature:

- `components/<feature>-view.tsx` (business wiring/composition)
- `components/<feature>-fields.tsx` (presentation-only UI, if form/field heavy)
- `api.ts` (`make<Feature>Api(run)` + `<Feature>Api` type)
- `api.runtime.ts` (composition-root-owned API accessor for testability)
- `hooks.ts` (query adapter)
- `schemas.ts` (UI/form schemas composed from contract payload schemas)

Recommended files:

- `helpers.ts` for small pure transforms
- `types.ts` for feature-owned models

Optional (add when the feature's complexity justifies them):

- `sync.ts` for multi-query cache invalidation orchestration
- `realtime-api.ts` + `realtime-api.runtime.ts` for provider-neutral feature realtime subscriptions
- `query-options.ts` for TanStack Query `queryOptions()` factories (RSC/prefetch)
- `stores/` for client coordination state (Zustand — co-located with the feature)
- `machines/` for XState state machines (complex UI interaction logic)
- `hooks/` sub-folder when root `hooks.ts` becomes too large

Domain transform precedence (using the resolved topology mapping):

- import public API schemas/types from `lib/modules/<module>/shared/contracts/`
- prefer `lib/modules/<module>/shared/domain.ts` for cross-runtime reusable logic
- keep `src/features/<feature>/domain.ts` or `helpers.ts` for feature-local pure logic

Tests for these files go in `src/__tests__/features/<feature>/` — never colocated.
See Testing Layout below and `client/core/testing.md`.

## Ownership Boundaries by Path

- `src/features/<feature>/api.ts`: endpoint-scoped data access for one feature; runs Effect programs through the injected runner and returns Promises.
- Resolved shared-contract boundary: single source for the `HttpApi` definition, its request/response/error schemas, and their derived types; use the local module path in one project or an activated contract package when cross-package.
- `src/features/<feature>/schemas.ts`: client-only form/UI schemas; may compose shared input contracts but must not redefine wire responses.
- `src/features/<feature>/types.ts`: client models/view models; never ORM entities.
- `src/features/<feature>/api.runtime.ts`: stable re-export of a composition-root-owned API accessor for test mocking; it does not construct the instance.
- `src/features/<feature>/hooks.ts`: query/mutation/cache behavior.
- `src/features/<feature>/sync.ts`: multi-query cache invalidation orchestration.
- `src/features/<feature>/realtime-api.ts`: provider payload decoding/mapping into feature domain events behind the feature's realtime API type.
- `src/features/<feature>/components/*`: composition + rendering only.
- `src/features/<feature>/stores/*`: Zustand stores (co-located with feature).
- `src/features/<feature>/machines/*`: XState state machines.
- `src/common/query-keys/*`: cross-feature cache key contracts (plain structured keys).
- `src/common/api/*`: the `ApiClient` service generated from the shared `Api`, and the `RunApi` Promise boundary.
- `src/common/errors/*`: `AppError` contract + `toAppError`.
- `src/common/toast/*`: provider-neutral `ToastFacade.show({ variant, ... })` contract plus provider adapter.
- `src/common/logging/*`: OpenTelemetry-shaped `AppLogger` + contextual wrappers + local `debug` and optional remote Sentry adapters.
- `src/common/analytics/*`: typed `ProductAnalytics` + consent/identity lifecycle + debug/noop/vendor/composite adapters.
- `src/common/runtime/*`: composition roots that call infrastructure factories and own browser/request lifetimes; never imported as a service locator.
- `src/common/clients/*`: client wrappers for external APIs and realtime channels that are not part of the application `HttpApi`. Provider-private schemas may live with the adapter; canonical TanStack keys remain in `src/common/query-keys/*`.

## Testing Layout

Tests live in `src/__tests__/` and **mirror the source tree exactly**. Never colocate test files next to source files.

```text
src/
  __tests__/
    features/
      <feature>/
        api.test.ts       # stub fetch under ApiClient, assert decoding/mapping/AppError
        hooks.test.ts     # replace the feature API, assert query/invalidation behavior
        domain.test.ts    # pure table-driven tests (no mocks)
        helpers.test.ts   # pure table-driven tests (no mocks)
    common/
      errors/
        app-error.test.ts
      logging/
        logger.test.ts
        adapters/
          debug.test.ts
          sentry.test.ts
      analytics/
        analytics.test.ts
      runtime/
        browser.test.ts
    lib/
      modules/
        <module>/
          shared/
            contracts/
              <module>.contract.test.ts
            domain.test.ts
```

Full testing standard: `client/core/testing.md`.

## Cross-Feature Promotion Rules

Promote from feature-local to `src/common/*` only when all are true:

1. used in multiple features
2. not owned by one domain workflow
3. stable API contract is clear

Otherwise keep it in the feature module.
