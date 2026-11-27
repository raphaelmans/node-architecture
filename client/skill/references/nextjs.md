# Next.js Slice

For local process setup, Portless, or concurrent worktree origins, coordinate with installed `$development nextjs` when available. Keep browser configuration ownership here. Development tooling supplies the existing app-origin variable before startup; application source and schemas stay unaware of the proxy. Preserve same-origin relative browser calls.

Use this slice for Next.js App Router ownership, SSR/RSC boundaries, route params, access composition, environment variables, the API client runtime, in-process server prefetch and hydration, realtime adapters, and Next.js-specific Vitest setup.

## Contents

- [App Router ownership](#app-router-ownership)
- [Convention leaves](#convention-leaves)
- [Routing and request context](#routing-and-request-context)
- [Runtime composition](#runtime-composition)
- [Transport integration](#transport-integration)
- [Environment and tests](#environment-and-tests)
- [Review checklist](#review-checklist)

## App Router Ownership

For scaffolding, load the generic and React contracts first, then detect the installed Next.js/React/Node versions, router mode, config module format, Server/Client boundaries, environment integration, and build setup. Retrieve version-applicable official Next.js documentation for configuration, lifecycle, caching, environment, and production-build behavior before generating those boundaries.

In a workspace, also load `workspace`. Treat all `src/*` paths below as relative to the selected Next.js app, and consume activated internal packages through public exports using current version-matched Next.js/build-system guidance.

- Use the detected router's current route and route-handler file conventions.
- Pages and layouts are metaframework composition boundaries, not feature business layers.
- Route groups partition layouts and access policies; exact group names remain project-specific.
- Parse and validate route params/search params in the smallest page/layout boundary, then pass typed values into feature components.
- Keep a central `appRoutes` API for links and redirects, with a colocated route policy registry for access classification.
- Keep fast request-boundary redirects and header propagation (such as `x-pathname`) in the framework's current interception boundary, with authoritative session and authorization checks in the appropriate server boundary. Route families are typically public, guest-only, protected, owner, and admin.
- The application API is mounted by one catch-all route handler under `src/app/api/`; provider-managed auth routes, when selected, are mounted beside it.
- Preserve the existing supported `next.config` module format; never put ESM syntax or top-level `await` in a CommonJS config.

Resolve the installed version's route-param and search-param shapes at the page/layout boundary and keep route parsing out of feature components. Current official documentation owns whether those values are synchronous, asynchronous, or otherwise wrapped.

## Convention Leaves

Read [Next.js Access Control](nextjs/access-control.md) together with [React Access Control](react/access-control.md) for protected SSR/RSC data, access hydration, or organization/branch navigation. It adds request/rendering isolation; it does not replace the React UI contract or the server's capability authorization.

Read [Next.js Routing Convention](nextjs/routing.md) before acting when the task involves `appRoutes`, route policies, internal links or redirects, dynamic path builders, route params, search params, nuqs, or URL-backed filters, pagination, tabs, and modal state.

Do not load that leaf for unrelated environment, transport, realtime-provider, composition-root, or test-runner work. When the request first requires a state-ownership decision, keep `state-realtime` loaded; the routing leaf owns the Next.js implementation after URL state is selected.

## Routing and Request Context

SSR/RSC composes features; it does not bypass client boundaries. Server prefetch may use query options and hydration, but client components still consume feature/query APIs rather than transport primitives.

Keep pathname, cookies, headers, trace context, and actor context at metaframework or transport boundaries. Do not add them to feature inputs unless the public business contract independently requires them.

## Runtime Composition

```text
common/runtime/browser.ts
  -> application-scoped logger, analytics, transport, feature APIs

common/runtime/request.ts
  -> request-scoped dependencies only when they capture request context
```

Provider and feature runtime modules expose specific ports/accessors. They never construct hidden singletons or return the complete runtime container.

Place the shared contract definition in the resolved topology boundary: the local module path in one project or an activated contract package when cross-package. The server implements it and the client's API client is generated from it.

## Transport Integration

The canonical chain remains:

```text
components -> query adapter -> featureApi -> clientApi -> network
```

There is one transport, generated from the shared contract definition, and two execution paths that end in the same controller and the same feature model:

```text
Browser:  hook -> featureApi -> API runner -> generated client (HTTP) -> mounted API -> controller
Server:   page/layout -> feature server module -> server runtime -> controller   (no HTTP)
```

Browser path:

- The core browser composition root (`createBrowserRuntime`, the cached `getBrowserRuntime`, and accessors such as `getUserApi`) applies unchanged; Next.js adds only deltas. The module is marked client-only (`import "client-only"`) and Server Components, route handlers, and server actions never import it. It builds the managed runtime lazily, on first use, never at module scope.
- Use the same-origin mounted API (`baseUrl: "/api"`); take another origin from `BrowserBuildConfig`.
- With a cookie session the client side of the authentication gate forwards the request unchanged (no token; `fetch` sends the cookie). With a bearer token it reads the current token at call time and never captures one at construction.
- There is no API provider component. The server-state cache provider is the only data provider; hooks reach feature APIs through `api.runtime.ts` and import no Effect module.

Server path:

- A Server Component must not call the application's own API over HTTP. A server-only module per feature (`features/<feature>/server.ts`, marked `server-only`) runs the capability in process through `runServer` (`src/lib/shared/infra/run-server.ts`, owned by the server's Next.js route-handler guidance; coordinate with installed `$server`). `runServer` resolves the actor through `requireActor`, which is wrapped in React `cache` so one render resolves the session once, provides it as `CurrentActor`, and normalizes failures with the same `toAppError`, so it rejects with the same `AppError` type. Nothing request-scoped is stored in the server runtime.
- Only Server Components, layouts, and route-level loaders import `server.ts`; hooks and components never do.
- Call the controller, not a service or repository, so capability authorization is not bypassed.
- Map with the same pure helper the browser feature API uses, and share the query key, so prefetched and browser-fetched data are interchangeable. Never place a record with server-only fields in the cache.

Hydration:

- Create a server-state cache client per request on the server; never share one across requests.
- Dehydrated values and keys are plain serializable data, not decoded Effect values.
- Give the browser cache client a non-zero default stale time so hydrated data is not refetched immediately.
- Use an error-swallowing prefetch when the client may retry, and an error-propagating fetch when the page must react on the server (not found, forbidden) by branching on `AppError._tag`.
- When both a server prefetch and a client hook exist, share the key and stale settings through the feature's `query-options.ts`; each side supplies its own query function.

Mutations go through the browser path. A Server Action used for a progressive-enhancement form calls the same controller through the server runner and returns a plain serializable result, with a declared failure as `{ ok: false, _tag, message }`; it does not call the API over HTTP and returns neither Effect values nor `AppError` instances.

Provider-managed auth clients and their mounted endpoints stay outside the contract definition and the generated client; the API client needs only the resulting cookie or token.

For Supabase realtime, construct the client in the composition root, keep channels/status/filter mapping in the adapter, validate rows as unknown, and map them to domain events before React sees them. Database publication, grants, replica identity, and RLS remain reviewed server migrations.

## Environment and Tests

Use one deployable-owned logical environment boundary with distinct typed surfaces: public `BrowserBuildConfig`, build-only private `PrivateBuildConfig`, `ServerRuntimeConfig`, and optional public `BrowserRuntimeConfig`. T3 Env is a supported outer Next.js adapter when detected or selected; it is never an inward architecture dependency. Its executable schemas are Effect `Schema` values passed through the Standard Schema bridge (confirm against the installed version); otherwise decode an explicit object of statically referenced variables. Effect `Config` serves only the server runtime surface. A private variable read by any build path belongs to `PrivateBuildConfig` and the build's cache identity; reuse its field declaration if the server also consumes it.

Detect the installed Next.js, environment-adapter, TypeScript, and module-system versions. Retrieve their current official documentation before choosing runtime maps, public-variable conventions, configuration-module syntax, import strategy, build-time validation wiring, schema split/unification, or standalone-output packaging. These implementation details must not be inferred from this skill, repository examples, or training memory.

Use one physical implementation only when it preserves lifecycle validation and server/browser isolation. Split modules when private/server schemas or runtime-only validation would otherwise become client-reachable or build-required. Validate only genuine build inputs during the build; validate runtime-only server values before dependent server work. Browser runtime resources validate when dependent browser work begins.

Executable schemas are authoritative; `.env.example` is a checked projection of environment-backed fields. Validation permits unrelated ambient variables and exposes only declared normalized values. Outer composition maps these surfaces into focused configuration/ports instead of exporting a global env object.

Extend the core test contract with compatible React/Next.js integration, a Node-default environment, explicit browser-like opt-in for client tests, scoped fake configuration for import-time validation, and any server-only marker shim required by the installed runner/framework combination.

The shim is not an import-safety check. Keep a Next.js build or equivalent boundary validation in CI. Keep server-secret placeholders out of the global browser-like test setup so accidental server imports in client code still fail. Test `api.ts` with the shared `makeTestApi` helper and hooks by mocking `api.runtime.ts`; test a feature `server.ts` through its controller and mapping helper separately.

## Review Checklist

- App Router files own route parsing, layouts, SSR/RSC, and access composition only.
- Routing tasks load the routing convention leaf; unrelated Next.js tasks do not.
- Feature code remains independent of route shape and transport providers.
- Browser infrastructure is composed once; request context cannot leak through an SSR singleton.
- The shared contract definition is isomorphic; the server implements it and the client is generated from it.
- The generated client and the managed runtime stay behind the feature/data-flow architecture; one client-only composition root builds the runtime lazily.
- Server prefetch calls controllers in process through `runServer`, which resolves and provides the request's actor; no self-HTTP.
- Browser and server paths share the mapping helper and the query key; prefetched models and keys are plain data.
- Query/cache mechanics stay in feature hooks or sync modules.
- Environment exposure and version-specific runtime wiring are explicit and validated at the lifecycle that consumes each value.
- Split environment schemas preserve the client/server import boundary when variable names are sensitive.
- Standalone output includes every required environment-adapter dependency according to the installed framework's packaging contract.
- Next.js tests extend, rather than replace, core behavioral and Vitest rules.

## Official Implementation References

- [Next.js documentation](https://nextjs.org/docs)
- [Effect documentation](https://effect.website/docs)
- [TanStack Query advanced SSR](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [T3 Env for Next.js](https://env.t3.gg/docs/nextjs)
- [Vitest guide](https://vitest.dev/guide/)

Next.js owns routing, rendering, request-boundary, configuration, and build conventions; the Effect-generated API client, T3 Env, and Vitest are documented specializations at their respective outer boundaries. Resolve exact Effect APIs from the installed version's bundled `AGENTS.md` and type declarations. Keep those roles and rationale while deriving their exact integration from the target versions.

## Derivation Sources

Derived from the broad source repository documents under the Next.js metaframework directory, plus the React and core contracts they extend. Opinionated routing details are progressively disclosed through the routing convention leaf. These paths are provenance only in an installed skill.
