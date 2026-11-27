# Async Jobs + Outbox

> Reliable background delivery: record the intent in the same transaction as the business write, deliver it afterwards, and make every delivery safe to repeat.

## Core Rule

When a write triggers an external side effect that must happen (email, SMS, push, an outbound webhook, an important product analytics event, starting a workflow), write the domain rows and the job row in the **same transaction**.

```typescript
const execute = Effect.fn("CreateReservation.execute")(
  function*(command: CreateReservationCommand) {
    const reservation = yield* reservations.create(command)
    yield* outbox.enqueue({
      kind: "reservation.created.owner-email",
      idempotencyKey: `reservation.created:${reservation.id}:owner:${reservation.ownerId}:email`,
      payload: { reservationId: reservation.id }
    })
    yield* sql.afterCommit(dispatcher.wake) // best-effort latency hint
    return reservation
  },
  sql.withTransaction,
  Effect.catchTag("SqlError", Effect.die)
)
```

`outbox.enqueue` takes no transaction argument. It issues SQL through the ambient `SqlClient`, so it joins the transaction the use case opened ([Transaction](./transaction.md)). A rollback removes the job; a commit guarantees it exists.

`dispatcher.wake` is only a hint to a dispatcher in the same process. It is lost if the process exits and never reaches another deployable, so the dispatcher must also poll.

## Job States

| State | Meaning |
| --- | --- |
| `PENDING` | Queued and ready |
| `SENDING` | Claimed by a dispatcher |
| `SENT` | Delivered; provider message id recorded |
| `FAILED` | Attempt failed; `next_attempt_at` set for a retry |
| `DEAD` | Attempts exhausted, or the failure is not retryable |
| `SKIPPED` | Intentionally not deliverable: target gone, channel disabled, payload obsolete |

Each row carries `kind`, `payload`, `idempotency_key` (unique), `attempt_count`, `next_attempt_at`, and `trace_carrier`, the W3C trace carrier of the producing span ([Observability](./observability.md#async-and-queue-boundaries)).

## Idempotency

Derive `idempotencyKey` from event type, entity or event identifier, recipient, and channel. The unique constraint plus `ON CONFLICT DO NOTHING` makes a repeated enqueue a no-op. Pass the same key to the provider when it supports idempotent requests.

An outbox gives at-least-once delivery. Do not claim exactly-once for an external effect unless the provider de-duplicates on the key.

## Dispatcher

The dispatcher is a service of a worker (or server) deployable. `drain` claims a batch, delivers with bounded concurrency and a per-delivery timeout, records each outcome, and repeats while batches come back full. `run` drains, then waits for the poll interval or a wake signal, whichever comes first.

```typescript
const BATCH = 25

export class OutboxDispatcher extends Context.Service<OutboxDispatcher, {
  readonly drain: Effect.Effect<void>   // one bounded pass
  readonly wake: Effect.Effect<void>    // in-process latency hint
  readonly run: Effect.Effect<never>    // drain, wait, repeat
}>()("app/outbox/OutboxDispatcher") {
  static readonly layer = Layer.effect(
    OutboxDispatcher,
    Effect.gen(function*() {
      const outbox = yield* Outbox
      const delivery = yield* Delivery
      const signal = yield* Queue.sliding<void>(1)

      const handle = Effect.fn("OutboxDispatcher.handle")(function*(job: OutboxJob) {
        yield* delivery.deliver(job).pipe(
          Effect.timeoutOrElse({
            duration: "30 seconds",
            orElse: () => Effect.fail(new DeliveryFailed({ retryable: true }))
          }),
          Effect.matchEffect({
            onSuccess: () => outbox.markSent(job.id),
            onFailure: (error) =>
              outbox.markFailed(job.id, error.retryable ? backoffSeconds[job.attemptCount - 1] ?? null : null)
          }),
          Effect.annotateLogs({ [APP_ATTRIBUTES.outboxJobId]: job.id, [APP_ATTRIBUTES.outboxKind]: job.kind })
        )
      })

      const batch = Effect.gen(function*() {
        const jobs = yield* outbox.claim(BATCH)
        yield* Effect.forEach(jobs, handle, { concurrency: 5, discard: true })
        return jobs.length
      }).pipe(Effect.withSpan("OutboxDispatcher.batch"))

      const drain = batch.pipe(
        Effect.repeat({ while: (claimed) => claimed === BATCH, times: 20 }), // a full batch means more is ready
        Effect.asVoid
      )

      const run = drain.pipe(
        Effect.catchCause((cause) => Effect.logError("outbox drain failed", cause)),
        Effect.andThen(Effect.race(Effect.sleep("5 seconds"), Queue.take(signal))),
        Effect.forever
      )

      return OutboxDispatcher.of({ drain, wake: Effect.asVoid(Queue.offer(signal, undefined)), run })
    })
  )
}

// Long-lived deployable: fork the loop for the lifetime of the layer
export const OutboxDispatcherLive = Layer.effectDiscard(
  Effect.gen(function*() {
    const dispatcher = yield* OutboxDispatcher
    yield* Effect.forkScoped(dispatcher.run)
  })
).pipe(Layer.provideMerge(OutboxDispatcher.layer))
```

Rules:

- **Claim atomically.** One atomic claim statement moves ready rows (`PENDING`, or `FAILED` with `next_attempt_at <= now()`) to `SENDING`, increments `attempt_count`, and returns them. Two dispatchers never hold the same job. Its locking clause is driver detail ([Effect SQL](../runtimes/nodejs/libraries/effect-sql/README.md)).
- **Deliver outside any transaction.** Record the outcome in a separate short statement.
- **Bound everything.** Batch size, batches per drain, concurrency, per-delivery timeout, and attempts are explicit numbers, not library defaults. A timed-out delivery is a retryable failure.
- **Back off.** Retryable failures set `next_attempt_at` from a fixed schedule (for example 1, 5, 15, 60, 360 minutes). Exhaustion or a non-retryable failure is terminal.
- **Recover stuck claims.** A row left in `SENDING` past a lease (the dispatcher died) returns to `FAILED`. Include that in the claim query or a periodic sweep.
- **Shut down cleanly.** The fiber is scoped to the layer, so stopping the runtime interrupts the loop. An interrupted delivery leaves the row `SENDING` for the lease sweep.
- **Link, do not continue.** Each batch is its own span. Record the job id, kind, and provider message id, and link each delivery to its producer span from `trace_carrier` rather than parenting under it.

A host that cannot keep a fiber alive provides `OutboxDispatcher.layer` without the loop, and a scheduled trigger runs one bounded `drain`. The claim logic is the same.

## Ownership

- The **use case** decides what cross-service intent to enqueue. A single-domain service may enqueue an event owned entirely by its module.
- The **outbox** is a repository-like service (`Outbox`): a persistence and delivery-intent port, not a domain service.
- The **dispatcher** decides how and when to deliver. It calls a provider service (`Delivery`) that translates vendor failures into `retryable` or not.
- The **deployable** decides how the dispatcher is triggered: long-lived layer, scheduled trigger, or queue consumer.
- Delivery is an in-process infrastructure loop with no actor decision, so it calls a service directly. Work that needs an actor decision enters through a controller ([Entrypoint Kinds](./controllers.md#entrypoint-kinds)).

## Alternatives in Effect

| Option | What it gives | Use when |
| --- | --- | --- |
| Application outbox table (this doc) | Business-visible states, per-recipient rows, provider ids, queryable by support and product screens | Default for notifications and any delivery whose outcome the product shows or audits |
| `PersistedQueue` from `effect/persistence` with the SQL store | A durable queue with claim locks, attempts, a retry schedule, de-duplicated offers, and dead-lettering, without writing the table or claim query | The job is opaque retry work nobody queries. With the SQL store on the same database, an offer made inside `sql.withTransaction` is part of that transaction. Its table is infrastructure, not an application record |
| `effect/workflow` | Durable multi-step execution with retries, timers, and suspension | The work has several steps or waits. The outbox still hands the start to the engine; see [AI Boundaries](./ai-boundaries.md) |
| `PersistedQueue` with a Redis store, or an external broker | Throughput and fan-out | Only with the outbox in front: an enqueue to another system is not atomic with the database write |

`effect/persistence` and `effect/workflow` are marked unstable. Verify claim, retry, and transaction behavior on the installed version before relying on them, and do not run two retry mechanisms for the same job.

## Testing

- Use case: with an in-memory `Outbox`, assert the job is enqueued with the expected key, and not enqueued when the operation fails.
- Atomicity: against a real database, fail after the domain write and assert neither row exists.
- Claim: run two concurrent claims and assert disjoint results.
- Dispatcher: with a fake `Delivery`, cover success, retryable failure with backoff, a timed-out delivery, exhaustion, non-retryable failure, a wake before the poll interval, and a duplicate delivery of the same key. Drive time with `TestClock`.

## Checklist

- [ ] Job row written inside the same `sql.withTransaction` as the domain write
- [ ] Unique `idempotency_key` built from type, entity, recipient, channel
- [ ] One atomic claim statement; stuck `SENDING` rows are recovered
- [ ] Delivery happens outside transactions with explicit timeout, concurrency, and attempt bounds
- [ ] Terminal states are explicit: `SENT`, `DEAD`, `SKIPPED`
- [ ] `sql.afterCommit` wake-up is an optimisation; polling drains without it
- [ ] Dispatcher runs as a scoped layer or from a scheduled trigger, and each batch has its own span linked to its producers
- [ ] No exactly-once claim without provider-side de-duplication
