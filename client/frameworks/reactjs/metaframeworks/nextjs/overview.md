# Next.js Architecture Overview

> Next.js-specific conventions and routing patterns for this frontend architecture.

## Purpose

This section documents **Next.js App Router** patterns that sit on top of the general frontend architecture. It focuses on:

- Route structure and layout groups
- Server-side auth guarding using `proxy.ts`
- Type-safe route definitions and redirects
- How the generated API client plugs into the client API architecture
- Where server-only code lives in the app

## Next.js Routing Model

```
┌─────────────────────────────────────────────────────────────┐
│                         App Router                          │
│                    (app/ directory)                         │
└─────────────────────────────┬───────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
┌─────────────────────────┐     ┌─────────────────────────────┐
│        Layouts          │     │         Pages               │
│  (route groups,         │     │  (server components)        │
│   guards, shells)       │     │                             │
└───────────┬─────────────┘     └─────────────────────────────┘
            │
            ▼
┌─────────────────────────┐
│   Feature Components    │
│  (business + data)      │
└─────────────────────────┘
```

## Core Patterns

| Concern | Pattern | Location |
| --- | --- | --- |
| Internal URL construction | `appRoutes` literals and dynamic builders | `src/common/routing/app-routes.ts` |
| Route access classification | Colocated route policy registry | `src/common/routing/route-policies.ts` |
| Auth guarding | `proxy.ts` (replaces middleware) | `src/proxy.ts` |
| Server auth checks | `server-session.ts`-style helpers | project-specific server layer (for example `src/lib/shared/infra/auth/server-session.ts`) |
| Layout groups | Route groups per access level | `src/app/(<group>)/...` |

## Backend IO in Next.js (Client Perspective)

Next.js typically owns:

- server routing + layouts (SSR/RSC)
- server-only integrations and secrets
- the API surface: the Effect `HttpApi` mounted through a catch-all `route.ts`, plus provider-managed routes

Client features consume backend data through the **client API architecture**:

- `client/core/client-api-architecture.md`

For the Next.js mapping (browser runtime, in-process server prefetch, hydration):

- `./api-client.md`

### Usage Guidelines

- Queries/mutations are defined in the query adapter layer (React: `src/features/<feature>/hooks.ts`).
- Query adapters depend on the `<Feature>Api` type, not transport clients, and import no `effect` module.
- Feature APIs are `make<Feature>Api(run)` factories returning Promise-based functions.
- The server handlers and the generated client share one `HttpApi` definition (`src/lib/api.ts` and `src/lib/modules/<module>/shared/contracts/`).
- Server Components prefetch by calling controllers in process, never by calling `/api` over HTTP.
- Components only wire loading/error/UI and never implement transport logic.
- Reusable invalidation is hook-owned. A component coordinator may sequence a named `useMod*Sync` operation for route/form-local orchestration without owning concrete keys or query-client mechanics.
- Prefer typed, injected interfaces at each layer to enable testing doubles.
- Create logger, analytics, the API `ManagedRuntime` and runner, and feature APIs in one client composition root.
- Keep browser instances application-scoped; create SSR/request instances only when they capture request context.

Decision matrix and scenarios:

- `client/frameworks/reactjs/server-state-patterns-react.md`

## Forms & Validation

Use shared form conventions for consistent UX:

- Use `react-hook-form` with an Effect `Schema` form schema through the Standard Schema resolver for all forms.
- Prefer StandardForm components (`client/frameworks/reactjs/forms-react-hook-form.md`).
- Use `mutateAsync` in submit handlers; avoid `mutate` in forms.
- Submit errors arrive as `AppError`.
- Map field-bound declared errors (by `_tag`) to form fields; use the root error or a toast for the rest.
- Never reset on error; reset on success only when the flow requires it.

## Route Types

Use route types to drive access control across the app:

- `public` — accessible to everyone
- `guest` — only unauthenticated users
- `protected` — authenticated users
- `owner` — authenticated + owner checks
- `admin` — authenticated + admin role

## Auth Guarding Flow

```
Request
  │
  ▼
proxy.ts
  │  ├─ refresh session
  │  ├─ set x-pathname header
  │  └─ redirect based on route type
  ▼
Layouts
  │  ├─ requireActor (redirects to sign-in without a session)
  │  └─ render the shell for the route type
  ▼
Pages + Features
```

## Request Metadata Flow

At metaframework boundaries, you may propagate request metadata for guards and diagnostics.

Common examples:

- `x-pathname` for layout/route guard context
- `traceparent` (W3C trace context) for cross-layer error/log correlation

Treat header names and exact mechanics as implementation details; the architecture rule is to keep this at boundaries, not in presentation components.

## Client Telemetry Runtime

```text
client composition root
  -> createAppLogger(debug sink, optional Sentry sink)
  -> createProductAnalytics(consent-aware adapter)
  -> ManagedRuntime(ApiClient.layer) + makeRunApi(runtime, report -> logger)
  -> make<Feature>Api(runApi)
```

Rules:

- browser infrastructure is created once and reused;
- SSR dependencies are request-scoped only when they close over headers, cookies, actor, or trace context;
- `localStorage.debug` controls only local browser output;
- Sentry and analytics vendors remain behind adapters/factories;
- components receive specific ports/hooks, never the complete runtime container; and
- transport tracing/correlation is injected at the `ApiClient` layer, not passed through feature inputs.

## Next.js-Specific Docs

| Document | Description |
| --- | --- |
| [React Server-State Cookbook](../../server-state-patterns-react.md) | Mixed invalidation ownership patterns and scenario matrix |
| [Opinionated Routing Convention](./routing-convention.md) | `appRoutes`, route policies, params, and query-state composition |
| [Routing + SSR + Params](./routing-ssr-params.md) | Route parsing, access control boundaries, and layout guard ownership |

## Checklist for New Routes

- [ ] Add the pathname literal or dynamic builder to `appRoutes`
- [ ] Use `appRoutes` for links, redirects, and router operations
- [ ] Add or update the colocated route policy when access classification changes
- [ ] Define a feature-owned query parser map when the route has shareable URL state
- [ ] Parse route input at the smallest page/layout boundary
- [ ] Ensure `proxy.ts` covers early access requirements
- [ ] Confirm layout guard for route group
- [ ] Confirm client runtime composition does not recreate application-scoped dependencies per render
- [ ] Confirm request-contextual SSR dependencies cannot leak context across requests
