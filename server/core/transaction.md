# Transaction Management

> The application decides what must commit together. `sql.withTransaction` makes it so, and participation is automatic.

## Choose the Atomicity Boundary

The service or use case that owns an invariant defines which changes succeed or fail together, and wraps them once. A single atomic statement needs no transaction wrapper.

For a data API that cannot share a transaction across calls ([ADR 0007](../../docs/adr/0007-use-atomic-repository-operations-where-transactions-cannot-be-shared.md)), define one purpose-specific repository operation that contains all required changes. A [Supabase implementation](../runtimes/nodejs/libraries/supabase/data-access.md) fulfils it with one database function; the [Effect SQL implementation](../runtimes/nodejs/libraries/effect-sql/README.md) may fulfil the same port with an internal transaction. Do not emulate a transaction with several HTTP calls or promise one transaction across different systems.

Protect authorization-critical membership, scope, and lifecycle preconditions through commit, not only in a preflight read. Persist required outbox or audit intent in the same transaction. External side effects stay outside it.

## How It Works

`SqlClient.withTransaction` runs an effect inside a transaction. The connection is carried in the fiber's context, so every query issued by that effect, in any service or repository it calls, uses the same transaction. Nothing is passed as a parameter.

```typescript
// RegisterUser, from Conventions
const persist = Effect.fn("RegisterUser.persist")(
  function*(input: NewUser) {
    const user = yield* users.register(input)       // UserRepository.insert joins
    yield* organizations.createPersonal(user.id)    // OrganizationRepository.insert joins
    return user
  },
  sql.withTransaction,
  Effect.catchTag("SqlError", Effect.die)
)
```

Transforms passed to `Effect.fn` after the generator wrap the whole body.

Only statements issued through the deployable's single `SqlClient` join the transaction. Anything else (another pool, a data API, a provider SDK, another query library) is an external effect; see [Side Effects](#side-effects).

- Any failure or defect in the body rolls back. Success commits.
- Interruption (a client disconnect, a timeout) rolls back.
- A nested `withTransaction` becomes a savepoint: the inner block can roll back without aborting the outer one.
- `withTransaction` adds `SqlError` to the error type for begin/commit failures. Those are defects for application code: `Effect.catchTag("SqlError", Effect.die)`.

No transaction handle or option is passed through signatures ([Conventions](./conventions.md#what-effect-removes)).

## Ownership

The service or use case that owns the invariant wraps once.

| Situation | Owner | Pattern |
| --- | --- | --- |
| Read | Nobody | Plain queries |
| Single-service write, one statement | Nobody | The statement is atomic |
| Single-service write, several statements | The service method | `sql.withTransaction` around the method body |
| Write across services | The use case | `sql.withTransaction` around the transactional section |

Because a nested transaction is a savepoint, a service method that owns its own transaction still composes correctly when a use case calls it inside a larger one. A service does not need to know whether it is the outermost transaction.

Repositories never call `withTransaction` to coordinate with another repository. A repository may use one internally only to fulfil a single declared atomic operation.

## Concurrency Inside a Transaction

A transaction owns one connection. Keep the body sequential and short. CPU-heavy work such as password hashing runs before the transaction opens, because it would hold a pooled connection while it computes. A fiber forked inside the body that outlives the transaction fails its next statement with a `SqlError`; do not fork background work from inside a transaction. For work that must run outside it, register it with `sql.afterCommit`.

## Side Effects

```text
BEGIN
  write domain rows
  write outbox / audit rows
COMMIT
then: sql.afterCommit callbacks (best effort)
```

- Never call an external service inside the transaction body. A rollback cannot undo it, and a slow provider holds a connection.
- If the effect must happen, persist an outbox row in the transaction and deliver it afterwards ([Async Jobs + Outbox](./async-jobs-outbox.md)).
- If loss is acceptable (waking a worker, invalidating a cache), register it with `sql.afterCommit`. Callbacks are discarded on rollback, run after a successful commit, and are lost if the process exits first. Keep them short.

```typescript
yield* sql.afterCommit(dispatcher.wake)
```

## Retrying

Retry only transient conflicts, on the outermost transaction, and only when the whole body is safe to repeat:

```typescript
body.pipe(
  sql.withTransaction,
  Effect.retry({
    while: (error) => error.reason._tag === "SerializationError" || error.reason._tag === "DeadlockError",
    times: 3,
    schedule: Schedule.exponential("10 millis").pipe(Schedule.jittered)
  })
)
```

Each attempt runs a fresh transaction. Retrying a nested transaction retries only its savepoint and cannot recover an aborted outer transaction. Never retry a `ConnectionError`: a commit that lost its connection may have committed. Do not retry on domain errors.

## Isolation and Locks

State the lock, constraint, or isolation level a write depends on in the code that depends on it. Setting them is driver detail: see [Effect SQL](../runtimes/nodejs/libraries/effect-sql/README.md). A check-then-write that is only correct under a lock must take that lock inside the same transaction. Prefer a database constraint plus a translated constraint error over a preflight read.

## Testing

See [Server Layer Testing](./testing-service-layer.md).

## Checklist

- [ ] Multi-statement writes are wrapped once, by the service or use case that owns the invariant
- [ ] No transaction handle or option is threaded through method signatures
- [ ] No external call or CPU-heavy work inside a transaction body
- [ ] Required side effects are outbox rows written in the same transaction
- [ ] No forked background work inside a transaction; best-effort follow-ups use `sql.afterCommit`
- [ ] Transient-conflict retries are explicit and scoped to idempotent bodies
- [ ] Rollback is covered by a test against a real database
