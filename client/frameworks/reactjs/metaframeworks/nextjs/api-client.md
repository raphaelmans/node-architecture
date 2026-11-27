# API Client (Next.js)

> How the generated `ApiClient`, the Promise boundary, server prefetch, and TanStack Query hydration fit into the App Router.

Core contract: [Client API Architecture](../../../../core/client-api-architecture.md). There is one transport, generated from the shared `HttpApi` definition.

## Two Execution Paths, One Feature Model

```text
Browser:  hook -> featureApi -> RunApi -> ApiClient (HTTP) -> /api/* -> handlers -> controller
Server:   page/layout -> feature server module -> server runtime -> controller   (no HTTP)
```

Both paths end in the same controller and produce the same feature model through the same pure mapping helper, so data prefetched on the server and data fetched in the browser are interchangeable in the query cache.

## Browser: ApiClient Runtime

[Client Composition Root](../../../../core/composition-root.md#browser-composition-root) owns `createBrowserRuntime`, the cached `getBrowserRuntime`, and the feature accessors such as `getUserApi`. Next.js changes only these lines:

```ts
// src/common/runtime/browser.ts
import "client-only";

// inside createBrowserRuntime
const apiRuntime = ManagedRuntime.make(
  ApiClient.layer({
    baseUrl: "/api",            // same-origin API mounted by the Next.js route handler
    getToken: () => undefined,  // cookie session: fetch sends the cookie
  }),
);
```

Rules:

- The module is client-only. Server Components, route handlers, and server actions never import it.
- Construct lazily, on first use, not at module scope. The runtime lives for the page.
- With a cookie session, the client side of the `Authentication` middleware forwards the request unchanged. With a bearer token, `getToken` reads the current token at call time; it never captures one at construction.
- `baseUrl` comes from `BrowserBuildConfig` when the API is on another origin ([Configuration](./environment.md)).
- There is no API provider component. `QueryClientProvider` is the only data provider; hooks reach feature APIs through `api.runtime.ts`.

## Hooks

Hooks are ordinary TanStack Query code with no Effect imports:

```ts
// src/features/user/hooks.ts
"use client";

export function useQueryUser(id: string) {
  return useQuery({
    queryKey: userQueryKeys.detail(id),
    queryFn: ({ signal }) => getUserApi().getById(id, signal),
  });
}
```

Errors are `AppError` (registered as TanStack Query's `defaultError`). See [React Error Handling](../../error-handling.md).

## Server: Prefetch Without HTTP

A Server Component must not call the application's own `/api` over HTTP. It runs the capability in process, through the server's `ManagedRuntime`, with the request's actor provided. The client-facing shape is a server-only module per feature:

```ts
// src/features/user/server.ts
import "server-only";
import { Effect } from "effect";
import { runServer } from "@/lib/shared/infra/run-server";
import { UserController } from "@/lib/modules/user/controllers/user.controller";
import { UserId } from "@/lib/shared/kernel/ids";
import { toUserView } from "./helpers";

export const fetchUserView = (id: string) =>
  runServer(
    UserController.use((users) => users.get({ id: UserId.make(id) })).pipe(
      Effect.map(toUserView),
    ),
  );
```

`runServer` is defined in [Next.js route handlers](../../../../../server/runtimes/nodejs/frameworks/nextjs/route-handlers.md#server-components). It is the in-process counterpart of `RunApi` and rejects with the same `AppError`.

Rules:

- Call the controller, not a service or repository. Capability authorization lives there, and the page must not bypass it.
- Map with the same helper the browser feature API uses (`toUserView`). Never place a record with server-only fields into the query cache; the helper selects the public fields.
- The actor is resolved per request and passed per call. Nothing request-scoped is stored in the server runtime.
- `server.ts` is imported only by Server Components, layouts, and route-level loaders. `hooks.ts` and components never import it.

## Hydration

```tsx
// src/app/(app)/users/[id]/page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const queryClient = new QueryClient();

  await queryClient.prefetchQuery({
    queryKey: userQueryKeys.detail(id),
    queryFn: () => fetchUserView(id),
  });

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <UserView id={id} />
    </HydrationBoundary>
  );
}
```

- Create a `QueryClient` per request on the server. Never share one across requests.
- The server prefetch and the client hook use the same key factory from `src/common/query-keys/<feature>.ts`.
- The dehydrated state crosses a serialization boundary, so cached values must be plain data. Feature models used in prefetched queries contain strings and numbers, not `DateTime`, `Option`, `Redacted`, or class instances. Keys follow the same rule ([Query Keys](../../../../core/query-keys.md)).
- Set a non-zero default `staleTime` on the browser `QueryClient` so hydrated data is not refetched immediately.
- `prefetchQuery` swallows errors and lets the client retry. When the page must react on the server (not found, forbidden), use `fetchQuery` and branch on the rejected `AppError`:

```ts
try {
  await queryClient.fetchQuery({ queryKey: userQueryKeys.detail(id), queryFn: () => fetchUserView(id) });
} catch (error) {
  if (error instanceof AppError && error._tag === "UserNotFound") notFound();
  throw error;
}
```

Use `query-options.ts` to share `queryKey` and stale settings between the server prefetch and the client hook when both exist; each side supplies its own `queryFn`.

## Mutations and Server Actions

Mutations go through the browser path (`useMutation` -> feature API -> HTTP). If a Server Action is used for a progressive-enhancement form, it calls the same controller through `runServer` and returns a plain, serializable result. A declared failure is returned as `{ ok: false, _tag, message }` ([Server Actions](../../../../../server/runtimes/nodejs/frameworks/nextjs/route-handlers.md#server-actions)); an `AppError` instance does not cross the action boundary. The action does not call `/api` and does not return Effect values.

## Provider-Managed Auth

The auth provider's native client and its mounted endpoints are outside the `HttpApi` and outside `ApiClient` ([Better Auth](../../../../../server/runtimes/nodejs/libraries/better-auth/README.md)). Keep one session-state owner; the API client only needs the resulting cookie or token.

## Testing

- `api.ts`: stub `fetch` with `makeTestApi` ([Testing](../../../../core/testing.md#feature-api-tests-apits)).
- `hooks.ts`: mock `api.runtime.ts`.
- `server.ts`: test the controller and the mapping helper separately; the module itself is a thin composition.

## Checklist

- [ ] One client-only composition root builds the `ManagedRuntime`, lazily
- [ ] No Server Component, route handler, or server action imports the browser runtime
- [ ] Server prefetch calls controllers in process with an explicit actor; no self-HTTP
- [ ] Browser and server paths share the mapping helper and the query key
- [ ] Prefetched feature models and keys are plain serializable data
- [ ] A per-request `QueryClient` on the server; non-zero default `staleTime` in the browser
- [ ] Hooks and components import no `effect` module
