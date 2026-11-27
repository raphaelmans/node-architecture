# State and Realtime Slice

Use this slice for choosing state ownership, Zustand, URL state, state machines, TanStack Query cache synchronization, and provider-neutral realtime subscriptions.

## Contents

- [State decision](#state-decision)
- [Client coordination state](#client-coordination-state)
- [URL state](#url-state)
- [Realtime boundaries](#realtime-boundaries)
- [Cache and reconnection](#cache-and-reconnection)
- [Review checklist](#review-checklist)

## State Decision

Choose the narrowest correct owner:

1. Async or IO-backed data: TanStack Query.
2. Form input and validation: the framework form abstraction.
3. Shareable, bookmarkable, back-button-relevant state: URL state.
4. Explicit states, guarded transitions, or complex workflows: a state machine.
5. Cross-component client-only coordination: a feature-owned store/provider.
6. Local and disposable presentation state: component-local state.

Never duplicate server entities into Zustand as an alternative source of truth. Store IDs, selections, and UI flags, then derive server objects from query data.

## Client Coordination State

Keep stores under `src/features/<feature>/stores/`; promote to `src/common/` only when several features share them. Use an application-scoped Zustand store for app-wide coordination and a context-backed vanilla store when each mounted subtree needs an isolated instance.

- Select primitives or narrow projections rather than the whole store.
- Use shallow comparison for multi-value projections when appropriate.
- Persist only an explicit allowlist through the installed store library's supported persistence selector.
- Do not render browser-storage state as authoritative before hydration in SSR applications.

Use a state machine (XState, under `src/features/<feature>/machines/`) when transitions, guards, and actions are the domain of the interaction rather than accumulating conditional `useState` branches. Test guards and actions separately from the machine definition.

## URL State

In Next.js, nuqs is the documented typed URL-state specialization for user-visible filters, search, pagination, tabs, and modal state.

When URL state is selected for a Next.js implementation, also read [Next.js Routing Convention](nextjs/routing.md). This slice decides state ownership; the convention leaf owns the application-specific route registry, query parser/serializer, page-boundary, and history approach.

- Replace the current history entry for filters, search, and pagination.
- Push a history entry for tabs or modals where back navigation matters.
- Centralize the feature's complete query representation rather than only parameter-name strings.
- Reset page state when result-changing filters change.
- Debounce free-text search before using it in a query key; do not debounce selects or toggles.
- Include every result-changing URL value in the query key.
- Never put secrets, large payloads, drafts, or disposable presentation state in the URL.
- nuqs parses query-string representation and defaults; the feature's Effect `Schema` still owns business and cross-field validity.

## Realtime Boundaries

```text
provider transport
  -> feature realtime API
    -> framework lifecycle adapter
      -> cache strategy
```

- The transport owns provider channels, filters, status mapping, retry/backoff, and outer payload validation.
- The feature realtime API validates capability payloads and maps provider rows into domain events.
- The lifecycle adapter owns subscribe/unsubscribe and reconnect-gap bookkeeping.
- The cache strategy applies a safe immutable patch or invalidates the smallest known scope.

Provider SDK types, database rows, channel objects, and SDK errors must not escape into feature hooks or components. The feature realtime API (`realtime-api.ts`, with its `realtime-api.runtime.ts` accessor) is constructed by the composition root and is application-scoped in the browser unless it captures subscriber-specific context; tests inject fake transports and never connect to a live provider.

Operational ownership: the transport adapter logs connection failures and retry exhaustion (sanitized channel/topic) through `AppLogger`; the feature realtime API reports invalid payloads or mapping failures; the lifecycle/cache coordinator reports only meaningful reconnect/resync outcomes. Retry/backoff stays in the transport; resynchronization stays in the coordinator.

## Cache and Reconnection

When an event carries enough state:

1. apply a pure immutable cache patch for immediate feedback;
2. invalidate the affected scope to reconcile with server truth.

When it only signals change, invalidate without fabricating a partial entity. Coalesce invalidation for bursty streams.

Reconnect policy:

- Initial connection does not imply a gap.
- After a connected subscription disconnects or errors, mark the scope potentially stale.
- On the next successful connection, invalidate affected scopes once.
- If ordering matters, carry a monotonic sequence/version and ignore stale events.

In React, one `useMod<Feature>RealtimeSync` hook per subscribing subtree subscribes inside an effect, returns idempotent teardown, resolves a stable composition-root-owned realtime API (never constructed during render), and keeps non-rendering connection bookkeeping in refs. If connection state is user-visible, expose a small derived UI state rather than the provider status enum. Test with a fake feature realtime API and a fresh server-state cache client; test pure event reducers separately.

For Supabase, construct the client in the composition root and inject it into a realtime adapter that owns channel names, filters, status mapping into the core connection-state union, provider-private payload validation, and idempotent channel removal. INSERT-only subscriptions fit only an intentionally append-only event log; entity tables relying on UPDATE/DELETE need their own event contract and reducer, decided per feature. Keep publication, replica identity, grants, and RLS in reviewed server/database migrations; client setup code must not apply production SQL. Live Supabase tests belong to the integration suite, not the client unit loop.

## Review Checklist

- Each piece of state has one authoritative owner.
- Server data is not duplicated into client stores.
- URL-visible state remains shareable and has intentional history behavior.
- Activated Next.js URL-state work loads the routing convention leaf.
- Provider payloads are validated and mapped before feature use.
- Cache patches are pure, safe, and followed by reconciliation.
- Reconnection recovers missed events without invalidating on the initial connection.
- Unsubscribe is idempotent and always called during teardown.
- Realtime failures have one operational owner and do not become product analytics.

## Official Implementation References

- [Zustand documentation](https://zustand.docs.pmnd.rs/)
- [Zustand persistence reference](https://zustand.docs.pmnd.rs/reference/middlewares/persist)
- [nuqs documentation](https://nuqs.dev/docs)
- [nuqs options](https://nuqs.dev/docs/options)
- [TanStack Query React documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Supabase Realtime documentation](https://supabase.com/docs/guides/realtime)

Zustand is the documented client-coordination specialization, nuqs owns typed URL state, TanStack Query owns server cache state, and Supabase Realtime is a reference event-delivery provider. Preserve those distinct ownership roles and keep database authorization server-owned if a library changes; retrieve the installed libraries' current option names and call shapes before implementation.

## Derivation Sources

Derived from the source repository's state-management, server-state, realtime, query-keys, React Zustand, React realtime, Next.js nuqs, and Supabase realtime documents. These paths are provenance only in an installed skill.
