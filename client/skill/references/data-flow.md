# Data Flow Slice

Use this slice for the generated API client, the Promise boundary, feature APIs, TanStack Query adapters, mutation sequencing, and query keys.

## Contents

- [Canonical chain](#canonical-chain)
- [Boundary contracts](#boundary-contracts)
- [Query and mutation ownership](#query-and-mutation-ownership)
- [Query keys](#query-keys)
- [Create flow](#create-flow)
- [Transport choices](#transport-choices)
- [Review checklist](#review-checklist)

## Canonical Chain

```text
components
  -> query adapter
    -> featureApi
      -> clientApi
        -> network
```

Effect is confined to the last two links:

```text
components / query adapter      plain TypeScript, Promises, AppError
---------------------------------------------------------------- Promise boundary
featureApi                      runs effects through one runner, maps to feature models
clientApi                       generated from the shared contract: encode, send, decode, typed errors
```

Query adapters and components never import Effect. Logging and analytics branch from their owning layers; they do not become extra hops or extra business parameters.

## Boundary Contracts

`clientApi` is the API client generated from the shared contract definition, exposed as one service. There is no hand-written transport wrapper, no path strings, and no response parsing. It owns:

- base URL, credential attachment, and any global retry or timeout policy;
- encoding requests and decoding responses and declared errors with the contract schemas;
- a client-side counterpart for every server gate the contract marks as required for clients. A cookie-session application forwards the request unchanged; a token application reads the current token at call time and never captures one at construction.

The **API runner** is the single Promise boundary. One function converts an effect into a Promise, classifies every failure into `AppError`, reports non-declared failures once, and rethrows cancellation as an abort. It is built once in the composition root over one managed runtime that provides the client service.

`featureApi` is a plain object of functions created by `make<Feature>Api(run)`. Its inferred type, `<Feature>Api`, is the port the query adapter depends on. It owns:

- which endpoint an operation calls and how arguments map to path, query, and payload;
- contract type to feature model mapping through pure helpers;
- composing several endpoint calls into one operation when the feature needs it.

It does not own paths, methods, parsing, status handling, error normalization, reporting, cache behavior, or analytics. There is no separate interface, class, or injected error normalizer per feature; `run` is the only required dependency.

Return the decoded contract type directly when the feature only reads it. Map to a plain feature model when the value crosses a serialization boundary (hydration, storage, messaging), and keep that mapping reusable by server prefetch.

Effect imports are limited to the client service module, the runner, the error module, feature `api.ts`, feature `schemas.ts`, and pure helpers that touch contract types.

## Query and Mutation Ownership

Keep query/mutation units single-purpose. Query adapters own:

- query functions and stable keys;
- dependency guards and composed loading/error state;
- invalidation, optimistic updates, and cache patches;
- retry policy;
- reusable success analytics when the mutation owns that occurrence.

Forward the server-state library's cancellation signal to the feature function so a cancelled query interrupts the request.

Prefer hook-owned invalidation for reusable mutation behavior. A business coordinator may own route-local `mutate -> sync -> navigate` sequencing, but it calls a named operation (a `useMod<Feature>Sync()` hook in `sync.ts`, or an export of `hooks.ts`); it never embeds direct cache-client operations or concrete keys in TSX. A hybrid keeps shared invalidation in the mutation hook and exposes route-local additions through such a sync hook.

- Default order: mutate, run required invalidations (in parallel with `Promise.all` when several scopes change; await a single one directly), then navigate. Immediate navigation is a documented exception whose destination tolerates briefly stale cache.
- Prefer deterministic key scopes over broad cache wipes, and invalidate a whole list scope rather than individual pages.
- Compose independent query units in a `useMod*` hook that aggregates loading/error state; do not merge unrelated concerns into one "god hook". Gate dependent queries with explicit prerequisite checks.
- Edit/update forms await invalidation of the active query, then re-sync from refreshed data; do not reset to empty defaults. Invalidation already refetches active matches, so call `refetch()` only when invalidation is configured not to refetch, the target is disabled/inactive, or the flow skips invalidation.
- Paginated lists keep the previous page as placeholder data to avoid layout shift. Debounce text search (about 300 ms) and feed the debounced value to the query while the input keeps the raw value; gate short searches with `enabled`. Shareable filter, search, and offset-page state lives in the URL (replace history for filters, push for tabs and modals); keep the filter object serializable and include every result-changing value.
- Effect's own reactive server-state layer (Effect Atoms) is not used; do not mix it with TanStack Query for the same data.

Optimistic updates cancel in-flight refetches, take an exact snapshot, apply an immutable patch, roll back on error, and always invalidate after settle. If rollback semantics are unclear, use explicit invalidation. Every cache patch is immutable: direct transforms for shallow changes, Immer's `produce` for nested or multi-step patches.

## Query Keys

There is one key strategy: plain, hierarchical, feature-owned key factories in `src/common/query-keys/<feature>.ts` (optional shared normalization helpers in `shared.ts`). Keeping them in `common/` lets cross-feature cache-sync modules coordinate without importing feature internals. The generated client is not a cache and produces no keys.

```ts
export const featureQueryKeys = {
  all: ["feature"] as const,
  lists: () => [...featureQueryKeys.all, "list"] as const,
  list: (filters: Filters) => [...featureQueryKeys.lists(), filters] as const,
  details: () => [...featureQueryKeys.all, "detail"] as const,
  detail: (id: string) => [...featureQueryKeys.details(), id] as const,
};
```

- Include every result-changing dependency.
- Key values are plain data: use the encoded form of contract values (the id string, an ISO date string), never date-time objects, options, redacted values, or class instances. Build the key from the same plain inputs the hook receives, before they are decoded or branded for the request.
- Keep structured values in the key; TanStack Query hashes object members deterministically, so do not sort or stringify them.
- Normalize only when the server treats representations as semantically equivalent, and share that normalization with request mapping.
- List endpoints return `{ items, nextCursor }`. The cursor is the page parameter of an infinite query, not part of the key.
- Keys stay key-only; the query function lives in the query adapter. Components never construct keys inline.

## Create Flow

```text
CreateForm.onSubmit
  -> await feature mutation(input)
  -> featureApi.create(input)
  -> runner -> generated client
  -> network
  <- contract decoding + feature model, or AppError
  +-> completion analytics after success
  +-> cache update/invalidation
  -> toast/navigation
```

Do not pass logger, trace context, pathname, or analytics context through `create(input)`. Adapters and injected ports own that context.

## Transport Choices

There is one transport for application-owned requests: the generated client. Do not introduce a second HTTP wrapper, RPC client, or schema system beside it. A streaming or non-JSON response is declared in the contract and consumed through the same client.

For selected provider-native authentication APIs such as Better Auth, compose the configured SDK as an auth-specific transport behind focused feature APIs. Do not model native auth endpoints in the contract definition. Map results/errors into app-facing values; if provider-reactive session hooks are used, isolate them in integration hooks with one session-state owner and reconcile application caches on identity changes. The API client needs only the resulting cookie or token.

External APIs and realtime channels that are not part of the application contract use focused client wrappers under `src/common/clients/`, decode their payloads at the adapter boundary, and construct `AppError` there.

On a server-rendering metaframework, server prefetch runs the capability in process through the server's own runtime and the same controller the HTTP path reaches; it does not call the application's API over HTTP. See the metaframework slice.

## Review Checklist

- Components do not call transport or inline query definitions.
- The client is generated from the shared contract; no path strings or manual parsing exist on the client.
- One managed runtime and one runner per browser application; nothing else runs effects.
- Feature API functions return Promises and reject only with `AppError`.
- Query adapters depend on the `<Feature>Api` type and import no Effect module.
- Cache operations and concrete keys stay outside TSX; keys are plain data.
- The cancellation signal is forwarded to the feature function.
- Failed API calls have one reporting owner, the runner; declared errors are not reported.
- Completion analytics emits only after meaningful success.
- The composition root owns all provider and runtime construction.

## Official Implementation References

- [Effect documentation](https://effect.website/docs)
- [TanStack Query React documentation](https://tanstack.com/query/latest/docs/framework/react/overview)

TanStack Query owns server-state synchronization, the Effect-generated client supplies transport and decoding, and the feature API keeps both out of components. Resolve exact Effect client, runtime, and failure-inspection APIs from the installed version (the package's bundled `AGENTS.md` and type declarations), and TanStack utilities from current version-matched sources.

## Derivation Sources

Derived from the source repository's client-api-architecture, server-state-tanstack-query, query-keys, conventions, React server-state patterns, and Next.js API client documents. These paths are provenance only in an installed skill.
