# Caching + Revalidation (Next.js)

> Next.js App Router cache conventions for server-rendered pages and data.

## Scope

Use this for metaframework-specific caching behavior (`revalidate`, cache tags, on-demand invalidation).

## Choose the Cache Model First

Next.js 16 has two cache models. Do not mix their examples without explicitly
declaring which model the application uses.

### Cache Components enabled (current model)

```ts
import { cacheLife, cacheTag } from "next/cache";

export async function getFeatured() {
  "use cache";
  cacheLife("hours");
  cacheTag("home:featured");
  return fetchFeatured();
}
```

### Cache Components disabled (previous model)

Only in this model, use route/page `revalidate` and `unstable_cache`:

```ts
export const revalidate = 3600;

const getFeatured = unstable_cache(
  async () => fetchFeatured(),
  ["home-featured"],
  { tags: ["home:featured"], revalidate: 3600 },
);
```

## On-Demand Invalidation

Use server actions or secure admin endpoints to invalidate:

- `revalidatePath(path)` for route-level refresh
- `revalidateTag(tag, "max")` for stale-while-revalidate shared refresh
- `updateTag(tag)` when a Server Action requires read-your-own-writes behavior

Guard invalidation endpoints/actions with auth/role checks.

## Tag Naming Convention

Use stable namespace tags:

- `<surface>:<resource>` (for example `home:featured`)
- Avoid per-request random tag names.

## Ownership Rules

- Next.js cache functions are host APIs. Call them only from host code: a cached data function, a server action, or a secured route. Controllers, services, and use cases never import `next/cache`.
- A cached function reads through a controller on the shared runtime ([Route Handlers](./route-handlers.md)). Never cache a result that depends on the actor under a tag shared across actors.
- The host code that triggers a mutation owns invalidating the affected tags or paths, after the controller call succeeds.
- A mutation that arrives through the mounted `HttpApi` does not pass through host code. If such a mutation must invalidate a Next.js cache, have the client call a server action instead, or expose a small secured invalidation route the client or an outbox consumer calls. Do not import `next/cache` into a handler layer.
- Keep invalidation near mutation entrypoints, not scattered across UI.

## Failure Handling

- Log an invalidation failure at the host edge with `Effect.logWarning` inside the runtime, or the host's logger. Do not fail the mutation because of it.
- Mutation success must not depend on invalidation success for correctness.

## References

- [Next.js Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Caching without Cache Components (previous model)](https://nextjs.org/docs/app/guides/caching-without-cache-components)
- [`revalidateTag`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- [`updateTag`](https://nextjs.org/docs/app/api-reference/functions/updateTag)
