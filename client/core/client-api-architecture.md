# Client API Architecture (`components -> query adapter -> featureApi -> clientApi`)

Define the standard way the client calls backend endpoints with strict separation of concerns, substitutable boundaries, and predictable cache behavior.

Construction and runtime lifetimes follow [Client Composition Root](./composition-root.md).

## Core Rule

Components never talk to transport directly.

Application-owned API IO happens through this chain:

`components -> query adapter -> featureApi -> clientApi -> network`

Effect is confined to the last two links. `clientApi` is generated from the shared `HttpApi` definition; `featureApi` runs Effect programs and returns Promises. Query adapters and components never import `effect`.

```text
components / query adapter      plain TypeScript, Promises, AppError
---------------------------------------------------------------- Promise boundary
featureApi                      runs effects through one runtime, maps to feature models
clientApi (ApiClient service)   generated HttpApiClient: encode, send, decode, typed errors
```

For provider-managed authentication endpoints, the provider's native SDK may implement an auth-specific client transport behind the feature API. Preserve the provider protocol; do not model it in the `HttpApi`. Project results and errors into application-facing values. Components still consume app-facing APIs and hooks.

Operational logging and product analytics branch from the layer that owns the occurrence. They do not add hops or metadata parameters to this data flow.

```text
api runner ---------> AppLogger          # transport, contract, and unexpected failures (once)
mutation/workflow --> ProductAnalytics   # typed event after meaningful success
```

## Contracts

Request, response, and error schemas are not owned by any client layer. They are the `HttpApi` definition described in [Server API Contracts: Schema-First](../../server/core/api-contracts-schema-first.md).

- Single-project topology: import from `src/lib/api.ts` and `src/lib/modules/<module>/shared/contracts/`.
- Monorepo topology: import the same roles from the activated contract package's public exports.

The client never imports a controller, service, repository, layer, or any `effect/sql` or server-only module.

## Layers

### 1) `clientApi`: the generated client

`clientApi` is `HttpApiClient` for the shared `Api`, exposed as one service. There is no hand-written transport wrapper, no path strings, and no response parsing code.

```ts
// src/common/api/api-client.ts
import { Context, Layer, Redacted } from "effect"
import { FetchHttpClient, HttpClient, HttpClientRequest } from "effect/http"
import { HttpApiClient, HttpApiMiddleware } from "effect/http-api"
import { Api } from "@/lib/api"
import { Authentication } from "@/lib/shared/kernel/gates"

export interface ApiClientOptions {
  readonly baseUrl: string
  readonly getToken: () => Redacted.Redacted | undefined
}

export class ApiClient extends Context.Service<ApiClient, HttpApiClient.ForApi<typeof Api>>()(
  "app/client/ApiClient"
) {
  // Requires an HttpClient, so tests can supply a stub fetch.
  static readonly layerNoDeps = (options: ApiClientOptions) =>
    Layer.effect(
      ApiClient,
      HttpApiClient.make(Api, {
        transformClient: (client) =>
          client.pipe(HttpClient.mapRequest(HttpClientRequest.prependUrl(options.baseUrl)))
      })
    ).pipe(
      Layer.provide(
        HttpApiMiddleware.layerClient(Authentication, ({ next, request }) => {
          const token = options.getToken()
          return next(token === undefined ? request : HttpClientRequest.bearerToken(request, token))
        })
      )
    )

  static readonly layer = (options: ApiClientOptions) =>
    this.layerNoDeps(options).pipe(Layer.provide(FetchHttpClient.layer))
}
```

Owns:

- base URL, credential attachment, and any global retry or timeout policy (`transformClient`);
- encoding requests and decoding responses with the contract schemas;
- typed failures: the endpoint's declared errors, plus transport and decode failures.

Does not own:

- feature models, cache behavior, product analytics, or UI concerns.

A client middleware layer is required for every server middleware declared `requiredForClient`. Cookie-session applications attach no token; the middleware forwards the request unchanged and `fetch` sends the cookie.

### 2) The API runner: the Promise boundary

One function converts an Effect program into a Promise, normalizes every failure to `AppError`, and reports non-domain failures once.

```ts
// src/common/api/run-api.ts
import { Cause, Exit, type Effect, type ManagedRuntime } from "effect"
import { type AppError, toAppError } from "@/common/errors/app-error"
import type { ApiClient } from "./api-client"

export type RunApi = <A, E>(
  effect: Effect.Effect<A, E, ApiClient>,
  options?: { readonly signal?: AbortSignal | undefined }
) => Promise<A>

export const makeRunApi = (
  runtime: ManagedRuntime.ManagedRuntime<ApiClient, never>,
  report: (error: AppError) => void
): RunApi =>
async (effect, options) => {
  const exit = await runtime.runPromiseExit(effect, options)
  if (Exit.isSuccess(exit)) return exit.value
  if (Cause.hasInterruptsOnly(exit.cause)) {
    throw options?.signal?.reason ?? new DOMException("Aborted", "AbortError")
  }
  const error = toAppError(exit.cause)
  if (error.kind !== "declared") report(error)
  throw error
}
```

`runPromiseExit` is used instead of `runPromise` so the whole `Cause` is classified in one place, including defects and interruption. See [Error Handling](./error-handling.md) for `toAppError`.

### 3) `featureApi`: endpoint-scoped functions

One plain object per feature. Each function selects an endpoint, maps the decoded contract type to the feature model when they differ, and returns a Promise.

```ts
// src/features/user/api.ts
import { Effect } from "effect"
import { ApiClient } from "@/common/api/api-client"
import type { RunApi } from "@/common/api/run-api"
import { UserId } from "@/lib/shared/kernel/ids"
import { toUserView } from "./helpers"

export const makeUserApi = (run: RunApi) => ({
  getById: (id: string, signal?: AbortSignal) =>
    run(
      ApiClient.use((api) => api.users.getById({ params: { id: UserId.make(id) } })).pipe(
        Effect.map(toUserView)
      ),
      { signal }
    ),
  list: (input: { readonly cursor?: string | undefined }, signal?: AbortSignal) =>
    run(ApiClient.use((api) => api.users.list({ query: { cursor: input.cursor } })), { signal })
})

export type UserApi = ReturnType<typeof makeUserApi>
```

```ts
// src/features/user/helpers.ts
import { DateTime } from "effect"
import type { User } from "@/lib/modules/user/shared/contracts"
import type { UserView } from "./types"

export const toUserView = (user: typeof User.json.Type): UserView => ({
  id: user.id,
  email: user.email,
  name: user.name,
  createdAt: DateTime.formatIso(user.createdAt)
})
```

Owns:

- which endpoint an operation calls and how its arguments map to `params`, `query`, and `payload`;
- contract type to feature model mapping (pure helpers);
- composing several endpoint calls into one operation when the feature needs it.

Does not own:

- paths, HTTP methods, parsing, or status handling (the contract does);
- error normalization or reporting (the runner does);
- cache behavior, React hooks, or product analytics.

`UserApi` is the port the query adapter depends on. There is no separate `I<Feature>Api` interface or class.

#### Feature models and serializable data

Decoded contract types contain Effect values such as `DateTime.Utc` and branded strings. Return the decoded type directly when the feature only reads it. Map to a plain feature model when the value must be structurally serializable: anything dehydrated across a server-render boundary, persisted to storage, or posted between contexts. Keep the mapping in a pure helper (`helpers.ts`) so a server prefetch can reuse it.

### 4) Query adapter (server state and cache management)

Owns:

- query and mutation definitions, query keys, invalidation, optimistic updates;
- typed product analytics after a successful reusable mutation when this layer owns the action.

Depends on:

- the feature API type (`UserApi`), never `ApiClient`, the runner, or `effect`.

Pass TanStack Query's `signal` to the feature function so a cancelled query interrupts the request.

### 5) Components

Own UI composition, loading and error wiring, form orchestration, and UI-only product events. They do not own query definitions, IO, or routine operational logging.

## File Layout (Feature Module)

```text
src/common/api/
  api-client.ts       # ApiClient service + layers
  run-api.ts          # RunApi Promise boundary
src/common/errors/
  app-error.ts        # AppError + toAppError

src/features/<feature>/
  api.ts              # make<Feature>Api(run) + <Feature>Api type
  api.runtime.ts      # re-exports the composition-root-owned instance (stable mock target)
  hooks.ts            # query adapter (TanStack Query hooks + cache ops)
  schemas.ts          # UI/form schemas composed from contract payload schemas
  types.ts            # feature models that differ from the contract type
  helpers.ts          # contract-to-model mapping + small pure utilities
  components/         # business + presentation components
```

Optional files (add when the feature requires them):

```text
  domain.ts           # feature-local pure domain rules
  sync.ts             # cache sync composition hooks (multi-query invalidation)
  realtime-api.ts     # realtime subscription API for the feature
  realtime-api.runtime.ts
  query-options.ts    # queryOptions() factories for prefetch
  stores/             # Zustand stores for client coordination state
  machines/           # state machines for complex interaction logic
  hooks/              # sub-folder when root hooks.ts becomes too large
```

Domain transform precedence:

- import contracts from the shared contract boundary;
- prefer module-level shared domain logic in `lib/modules/<module>/shared/domain.ts` when reused across runtimes;
- keep `domain.ts` or `helpers.ts` in the feature for logic that is not shared.

### `api.runtime.ts`: testability indirection

```ts
// src/features/user/api.runtime.ts
export { getUserApi } from "@/common/runtime/browser"
```

Hook and component tests mock this module. `api.ts` stays pure, and the composition root owns construction and lifetime.

### `sync.ts`: cache sync composition

Features with multi-query invalidation extract the orchestration:

```ts
// src/features/reservation/sync.ts
export function useModReservationSync() {
  const queryClient = useQueryClient()
  return {
    invalidateAll: () =>
      Promise.all([
        queryClient.invalidateQueries({ queryKey: reservationQueryKeys.all }),
        queryClient.invalidateQueries({ queryKey: availabilityQueryKeys.all })
      ])
  }
}
```

## Testability Contract

| Unit | Replace | Assert |
| --- | --- | --- |
| `helpers.ts` / `domain.ts` | Nothing | Pure mapping and rules |
| Shared contracts | Nothing | Accepted and rejected wire payloads, once, beside the contract |
| `api.ts` | `fetch`, through `ApiClient.layerNoDeps` | Request sent, real decoding, model mapping, `AppError` classification, single reporting |
| `hooks.ts` | The feature API (`api.runtime.ts`) | Keys, cache behavior, analytics on success |
| Business components | Feature hooks | Rendering and interaction |

Testing `api.ts` over a stubbed `fetch` exercises the real contract, so a wire change breaks the test rather than a hand-maintained fake. See [Testing](./testing.md).

## Conventions

- No hand-written response parsing. The generated client decodes with the contract.
- Contracts are imported, never copied into `features/`.
- Effect imports are limited to `common/api/`, `common/errors/`, feature `api.ts`, feature `schemas.ts`, and pure helpers that touch contract types.
- Cache rules live in the query adapter, never in components.
- One reporting owner for failed API calls: the runner. Declared domain errors are not operational failures and are not reported.
- Product analytics emits from the successful mutation or workflow owner.
- The composition root builds one `ManagedRuntime`, one runner, and each feature API. Feature modules do not create hidden singletons.
- Avoid "big data providers": share server data via the query cache and query keys.

## Checklist

- [ ] `ApiClient` is generated from the shared `Api`; no path strings or manual parsing on the client
- [ ] One `ManagedRuntime` and one runner per browser application
- [ ] Feature API functions return Promises and reject only with `AppError`
- [ ] Query adapters and components import no `effect` module
- [ ] Values crossing a serialization boundary are plain feature models
- [ ] Query `signal` is forwarded to the feature function
- [ ] `api.ts` tests stub `fetch`, not the generated client
