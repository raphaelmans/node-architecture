# Event-Driven Patterns

> Practical patterns for domain events, side effects, and asynchronous delivery, without a formal event bus.

These are canonical design patterns. A consuming project may call them production-ready only after its migrations, concurrency behavior, retry paths, and integration tests pass.

## Choosing a Pattern

| Need | Pattern | Durable |
| --- | --- | --- |
| Clients or other consumers must observe a state change | Domain event log | Yes |
| An external effect must eventually happen | Outbox | Yes |
| A follow-up that may be lost without harm | Side-effect procedure via `sql.afterCommit` | No |
| Fan-out inside one process (cache refresh, live stream to connected clients) | `PubSub` | No |

Anything not written to a table in the business transaction can be lost on a crash. Choose a non-durable pattern only when that is acceptable.

## Domain Event Log

For state whose changes must be visible in real time or audited, append to an event table in the same transaction as the change.

```text
domain write + event row (one transaction) -> database change feed / realtime provider -> clients
```

```typescript
export class AvailabilityEvents extends Context.Service<AvailabilityEvents, {
  reservationBooked(input: SlotChange): Effect.Effect<void>
  reservationReleased(input: SlotChange): Effect.Effect<void>
}>()("app/availability/AvailabilityEvents") {}
```

- The writer is a persistence service, not a domain service. It joins the caller's transaction automatically; a rollback writes no event and broadcasts nothing.
- The table is append-only: rows are inserted, never updated or deleted by application code.
- Every operation that changes the state emits: create, cancel, expire, confirm, reject.
- Event names use `<entity>.<past_tense_action>` (`reservation.cancelled`).
- An event row is an application record with a `Schema`; consumers decode it, they do not trust its shape.

Use it when clients need live visibility, several independent consumers react to the same change, or the transition history has audit value. See [Client Realtime](../../client/core/realtime.md).

## Notification Outbox

```text
use case -> enqueue job rows (in the transaction) -> afterCommit wake -> dispatcher -> provider
```

Follow [Async Jobs + Outbox](./async-jobs-outbox.md). Notification specifics:

- Enqueue one job per recipient and channel (email, SMS, web push, mobile push), each with its own idempotency key `{event}:{entity}:{role}:{user}:{channel}`.
- Write the in-app inbox record directly in the same transaction; it needs no job.
- Map provider outcomes deliberately: a gone subscription or unregistered device revokes the target and ends the job as `SKIPPED`; a transient failure backs off and retries; exhaustion is `DEAD`.

## Product Analytics Delivery

Product analytics events go through the `ProductAnalytics` service ([Product Analytics](./product-analytics.md)), never through logging.

- Best-effort events may be sent after commit when loss is acceptable.
- Important state-change events are outbox jobs written in the business transaction.
- A provider failure never rolls back a committed operation.
- The outbox stores the canonical event; provider-specific mapping belongs to the dispatcher's provider services.

## Side-Effect Procedures

A best-effort follow-up to a committed write: one external call, no retry, failure acceptable (posting a system chat message, warming a cache).

```typescript
// inside the use case's transaction body
yield* sql.afterCommit(
  chat.postReservationCreated(reservation.id).pipe(
    Effect.timeout("3 seconds"),
    Effect.catchCause((cause) => Effect.logWarning("chat message not posted", cause))
  )
)
```

- Register it with `sql.afterCommit` so it runs only if the transaction commits, and never inside it. Outside a transaction it runs immediately.
- The callback must not fail: catch and log the cause, and bound it with a timeout. `withTransaction` waits for callbacks, so keep them short.
- Callbacks are discarded on rollback and lost if the process exits before they run.
- Put the procedure in the module's provider service. The use case decides that it happens; the provider service knows how.

| Use a side-effect procedure | Use the outbox |
| --- | --- |
| Loss is acceptable | Delivery must eventually happen |
| One external call | Multi-channel or multi-recipient fan-out |
| No retry | Retry with backoff and terminal states |
| Outcome is not shown to anyone | Outcome is queryable |

## In-Process PubSub

Effect's `PubSub` broadcasts values to subscribers inside one process. It is not durable, not shared between instances, and drops everything on restart. Use it only to fan out something already persisted (for example, pushing committed event-log rows to connected streaming clients), published from `sql.afterCommit`. Never use it as the mechanism that makes a business effect happen.

## Command/Query Separation

- **Transport.** `GET` endpoints read; `POST`/`PATCH`/`PUT`/`DELETE` endpoints write. A read endpoint never changes state. See [Endpoint Naming](./endpoint-naming.md).
- **Controller.** Each method is one operation and calls one service (reads, single-service writes) or one use case (orchestrated writes).
- **Service.** A module with distinct actor perspectives may split services (`ReservationService` for players, `ReservationOwnerService` for owners). They share repositories and keep separate commands, errors, and rules. Wire contracts stay together in the module's `shared/contracts/`.
- **Client.** Queries and mutations are separate functions on the feature API, so cache invalidation follows writes explicitly.

## Not Implemented

These remain deferred. Do not introduce them as a side effect of adopting Effect:

- A formal, durable event bus or pub/sub system
- Separate read models or materialized projections (full CQRS)
- Event sourcing as the system of record (`effect/eventlog` exists; adopting it is a separate decision)

## Checklist

- [ ] Durable patterns write their row inside the business transaction
- [ ] Event tables are append-only and named `<entity>.<past_tense_action>`
- [ ] Every state-changing operation of an evented entity emits
- [ ] Must-happen effects use the outbox, not `afterCommit`
- [ ] `afterCommit` callbacks are bounded, cannot fail, and tolerate loss
- [ ] `PubSub` carries only already-persisted facts
- [ ] Read endpoints do not write
- [ ] Production readiness is demonstrated by migrations, concurrency tests, and retry-path tests in the consuming project
