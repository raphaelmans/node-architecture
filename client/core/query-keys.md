# Query Keys

TanStack Query cache behavior depends on **stable query keys**.

## Strategy

Every feature defines plain, structured key objects. There is one key strategy: the generated `ApiClient` is not a cache and produces no keys, and there are no transport-generated keys to interoperate with.

```typescript
// src/common/query-keys/<feature>.ts
export const featureQueryKeys = {
  all: ["feature"] as const,
  lists: () => [...featureQueryKeys.all, "list"] as const,
  list: (filters: Filters) => [...featureQueryKeys.lists(), filters] as const,
  details: () => [...featureQueryKeys.all, "detail"] as const,
  detail: (id: string) => [...featureQueryKeys.details(), id] as const,
};
```

Keys are hierarchical so invalidation can target one entry, one family, or the whole feature.

## Why keys live in `common/`

Store keys in `src/common/query-keys/<feature>.ts` so that:

- query adapters use them consistently
- cross-feature query/cache-sync modules (shared widgets, nav, dashboards) can coordinate without importing feature internals

## Where to put keys

```
src/common/query-keys/
  shared.ts           # optional semantic normalization utilities
  <feature>.ts        # per-feature key definitions
```

## Key Values Must Be Plain Data

Keys are hashed and may be dehydrated. Put plain JSON values in them: strings, numbers, booleans, arrays, and plain objects.

- Use the encoded form of contract values in keys: the id string, an ISO date string. Do not put `DateTime`, `Option`, `Redacted`, or class instances in a key.
- Build the key from the same plain inputs the hook receives, before they are decoded or branded for the request.

## Input Normalization

TanStack Query hashes serializable object members deterministically, so object key order does not require custom sorting or serialization. Keep structured values in the key.

Normalize a value only when the server/domain treats multiple representations as the same input. For example, trim a search term if the endpoint also trims it. Do not lowercase IDs, case-sensitive search terms, or arbitrary user input merely for cache stability.

When semantic normalization is required, apply it in the key builder and the request mapping through one shared pure helper so the cache key describes the request that is actually sent.

## Cursor Pagination

List endpoints return `{ items, nextCursor }`. The cursor is the page parameter, not part of the key:

```typescript
useInfiniteQuery({
  queryKey: featureQueryKeys.list(filters),
  queryFn: ({ pageParam, signal }) => featureApi.list({ ...filters, cursor: pageParam }, signal),
  initialPageParam: undefined as string | undefined,
  getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
});
```

## Using With TanStack Query

### Invalidation

```typescript
await queryClient.invalidateQueries({ queryKey: featureQueryKeys.lists() });
await queryClient.invalidateQueries({ queryKey: featureQueryKeys.detail(id) });
```

### Cache update from a mutation

```typescript
queryClient.setQueryData(featureQueryKeys.detail(id), updated);
```

### Orchestrated multi-query invalidation

Use a `useMod<Feature>Sync()` hook in the feature's `sync.ts` (see `client/core/client-api-architecture.md`).

## Rules

- Keys must be serializable and stable.
- Include every query-function dependency that changes the result.
- Apply only domain-approved semantic normalization; do not stringify structured key inputs.
- Keep keys **key-only** (no `queryFn`). `queryFn` lives in the query adapter layer.
- Components never construct keys inline; they call query adapter hooks or exported cache-sync operations.
