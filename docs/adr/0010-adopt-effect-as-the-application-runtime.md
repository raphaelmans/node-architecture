---
status: proposed
---

# Adopt Effect as the application runtime

On the `effect` branch, Effect 4.x is the application runtime for server code and the contract, transport, and error substrate for client code. It replaces Zod, tRPC, hand-written dependency-injection factories, the transaction manager, the logger port and Pino, Drizzle, the Express/Hono/NestJS adapters, the AI SDK, and Mastra. `main` built each of those concerns by hand and connected them through application-owned ports; Effect supplies them as one type-checked system in which a contract definition yields the server's decoding, the client, and the OpenAPI document, expected failures are declared values, dependencies are compile-time requirements, and a transaction is joined without being passed. We accept a steep learning curve, a smaller hiring pool, and deep coupling to one vendor in exchange for removing most hand-built infrastructure and the drift between its parts.

React, Next.js, TanStack Query, React Hook Form, Better Auth, Supabase, and PostgreSQL are deliberately not replaced. Effect does not improve on them enough to justify the cost, and each stays behind the same application-owned boundary as before.

## Consequences

- The server core is no longer library-agnostic. It stays agnostic of the host framework, database driver, and vendors, but every inward layer is written against Effect. Leaving Effect means rewriting application code, not swapping an adapter.
- Several modules this branch depends on are still marked unstable in 4.x: HTTP API, SQL, persistence, workflow, AI, RPC, and reactivity. A minor release may change them. [ADR 0002](0002-keep-tool-specializations-thin-and-version-resolved.md) therefore applies to Effect itself: guidance states durable rules, and exact signatures are resolved from the installed version at execution time.
- Ecosystem adapters written for Zod, tRPC, Express, or the AI SDK are unavailable. A needed integration is written as an Effect service or bridged at the edge.
- New contributors must learn typed errors, layers, and generator-style effects before they can change application code. Review must watch for effects run outside the edge and for failures swallowed broadly.
- Roles, dependency direction, tenancy, authorization, and the earlier decisions remain. [ADR 0005](0005-mount-provider-managed-endpoints-natively.md), [0007](0007-use-atomic-repository-operations-where-transactions-cannot-be-shared.md), [0008](0008-keep-workflow-state-in-application-records.md), and [0009](0009-route-ai-adapters-through-controllers.md) hold unchanged in intent; only the mechanism that realizes them differs.
- The client keeps promises at its feature API boundary. Components, query adapters, and forms do not handle effects directly.
- The branch diverges from `main` in most canonical documents. Guidance that is independent of Effect must be changed on both.

## Considered Options

**Effect atoms for client server state (not adopted).** `effect/reactivity` (`Atom`, `AtomHttpApi`) with `@effect/atom-react` could replace TanStack Query and the Promise boundary together: components would read an `AsyncResult` typed with each endpoint's declared error union, queries would be derived from the endpoint with no feature API object or key factories, and caching, invalidation, optimistic updates, pagination, and hydration would live in one library. We keep TanStack Query because atoms put Effect types in components, so every UI contributor would need Effect fluency; the modules are unstable in 4.1 and `@effect/atom-react` requires React 19; TanStack Query's devtools, persistence plugins, and the existing patterns in these docs would be given up; and every feature's hooks and tests, plus non-`HttpApi` sources such as provider SDKs and realtime, would need rewriting. The choice is reversible because a feature's `api.ts` is the only file that would change shape. Revisit when the reactivity modules are stable and a team is prepared to write Effect in components. Do not mix the two for the same data.
