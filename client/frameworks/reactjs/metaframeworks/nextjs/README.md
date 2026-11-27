# Next.js Documentation

For local startup, named HTTPS origins, and concurrent worktrees, use [Next.js with Portless](../../../../../development/frameworks/nextjs/README.md). Development tooling supplies the existing app-origin variable before startup; client configuration and browser visibility remain owned here.

> Next.js-specific conventions layered on top of `client/core/` and `client/frameworks/reactjs/`.

This section focuses on App Router patterns, routing/params, SSR/RSC considerations, server-side auth guarding, and the API client boundary used by React features (the `ApiClient` generated from the shared `HttpApi` definition).

Read order before using this folder:

1. [Client Core Onboarding](../../../../core/onboarding.md)
2. [ReactJS Index](../../README.md)
3. This Next.js folder

| Document | Description |
| --- | --- |
| [Next.js Client Scaffolding](./scaffolding.md) | Next.js specialization of the portable client scaffolding contract |
| [Overview](./overview.md) | App Router conventions, guards, route registry |
| [Access Control](./access-control.md) | React permission UX plus protected SSR/RSC and request/cache isolation |
| [Opinionated Routing Convention](./routing-convention.md) | `appRoutes`, route policies, boundary parsing, and nuqs integration |
| [Routing + SSR + Params](./routing-ssr-params.md) | Where route parsing/validation belongs |
| [Configuration](./environment.md) | Browser/private build, server runtime, optional browser runtime, and T3 Env adaptation |
| [Folder Structure (Next.js)](./folder-structure.md) | App Router file layout and route groups |
| [URL State (nuqs)](./url-state-nuqs.md) | Feature-owned query parser, loader, serializer, and history patterns |
| [Testing with Vitest — Next.js Additions](./testing-vitest.md) | Next.js-specific runner additions (`jsdom`, React plugin, `server-only` shim, env bootstrapping). Core runner: `client/core/testing-vitest.md` |
| [API Client](./api-client.md) | Generated `ApiClient` runtime, in-process server prefetch, and TanStack Query hydration |
| [Supabase Realtime Adapter](./realtime-supabase.md) | Provider-specific realtime adapter and server-setup boundary |
| [Client Operational Logging](../../../../core/logging.md) | Structured client logs, `debug`, optional Sentry |
| [Client Product Analytics](../../../../core/product-analytics.md) | Typed behavioral events and consent-aware adapters |
| [Client Composition Root](../../../../core/composition-root.md) | Factories and browser/request lifetimes |
| [React Server-State Cookbook](../../server-state-patterns-react.md) | Hook-owned cache effects plus coordinator sequencing through named sync operations |
| [Query Keys](../../../../core/query-keys.md) | Plain structured query key conventions (core) |
| [Form Standards (Legacy)](../../../../../legacy/client/09-standard-form-components.md) | Historical StandardForm reference |
