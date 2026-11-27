# Data-Flow Slice

Use this slice for handler-to-repository flow, service/use-case selection, transaction ownership, repository design, persistence, ID generation, request-time requirements, and result shapes.

## Request Flow

This is the application-owned capability flow. Selected provider-native authentication/plugin endpoints retain their own handler and protocol; use [Better Auth](runtimes/better-auth.md) when applicable.

```text
request
  -> transport gates: authenticate, rate limit, provide the current actor
  -> handler: contract-decoded input, one controller call
  -> controller: authorize the operation, map to a command
  -> one service or one use case
  -> repository / provider service
  -> typed result returns; the contract encodes it or the declared error
```

Nothing is threaded through this chain by hand: no request object, logger, trace id, transaction handle, or container. The actor is a typed request-time requirement; transaction, trace, and log context travel with the fiber.

Every entrypoint kind except a provider-managed endpoint (contract endpoint, foreign-protocol route, in-process host call) admits the caller, decodes input with a schema, provides the current actor, and makes one controller call. AI tools and workflow business activities enter through controllers too; they never expose repositories or select services. An in-process infrastructure loop with no actor decision, such as outbox delivery, may call a service directly, never a repository.

## Reads and Writes

For concrete persistence, load the [Effect SQL](runtimes/effect-sql.md) leaf by default, or [Supabase](runtimes/supabase.md) when its data API is used. Repository ports and records are application-owned; rows and provider types stay inside the layer.

- Read: controller -> one service -> repository. No transaction.
- Single-domain write, one statement: the statement is atomic; no wrapper.
- Single-domain write, several statements: the service method owns the transaction.
- Multi-service write: controller -> use case, which owns the transaction around the orchestration.
- Write plus required external effect: persist the business change and an outbox row in the same transaction, deliver after commit.

Services return application values, not transport shapes. The contract's encoding handles identifiers, timestamps, hidden fields, and status codes.

## Transactions

The SQL client runs an effect inside a transaction and carries the connection in the fiber's context, so every query issued by that effect, in any service or repository it calls, joins it. Only statements issued through the deployable's single SQL client join; another pool, a data API, a provider SDK, or another query library is an external effect. Nothing is passed as a parameter. There is no transaction manager, options object, or handle; do not add them.

- Failure, defect, or interruption in the body rolls back; success commits.
- A nested transaction is a savepoint, so a service that owns its own transaction still composes inside a use case's larger one.
- The service or use case that owns the invariant wraps once. Begin/commit failures surface as SQL errors that application code treats as defects, so a transactional section is its own traced function wrapped whole: `Effect.fn(name)(function*(){...}, sql.withTransaction, Effect.catchTag("SqlError", Effect.die))`.
- Repositories never open a transaction to coordinate with another repository. One may use a transaction internally only to fulfil a single declared atomic operation.
- A transaction owns one connection. Keep the body sequential and short, run CPU-heavy work such as password hashing before the transaction opens, and do not fork background work from inside it.
- Never call an external service inside the body. If the effect must happen, write an outbox row in the transaction. If loss is acceptable, register it with the client's after-commit hook, which is discarded on rollback and lost if the process exits.
- Retry only transient conflicts (serialization failure, deadlock), on the outermost transaction, and only when the whole body is safe to repeat. Each attempt runs a fresh transaction; retrying a nested transaction retries only its savepoint and cannot recover an aborted outer one. Never retry a lost connection during commit, since it may have committed, and never retry on domain errors. Other retries belong to the caller that knows the operation is idempotent (a provider service, a workflow activity, or the client), with an explicit predicate.
- State the lock, constraint, or isolation level a write depends on in the code that depends on it; setting them is driver detail in the [Effect SQL](runtimes/effect-sql.md) leaf. A check-then-write that is only correct under a lock takes that lock inside the same transaction. Prefer a database constraint plus a translated constraint error over a preflight read. Protect authorization-critical preconditions through commit, and persist required outbox or audit intent in the same transaction.

For a data API that cannot share a transaction across calls, define one purpose-specific repository operation containing every change and implement it with one database function; a SQL implementation may fulfil the same port with an internal transaction. Do not emulate a transaction with several HTTP calls or promise one transaction across different systems.

## Repository Boundary

- The port lives in the module and speaks application records.
- Absence is an optional value, not null and not an error. The service or controller decides whether absence is a failure.
- Translate a known constraint failure into the domain error it means, matching the exact constraint when a table has more than one. Let every other SQL or decoding failure become a defect; never expose it.
- Decode rows into records through the record schema; a row that does not fit is a defect.
- Scope every read and guarded write to its organization or resource in the statement itself. Authorization policy is owned by services and use cases; constraints, scoped queries, row-level policy, and atomic functions enforce it at the data boundary.
- Every interpolated value is a bound parameter; identifiers come from closed sets mapped in code.
- Each port ships an in-memory layer for tests beside it.
- A non-SQL implementation is another layer for the same port.

## ID Policy

- Every entity id is a branded UUID in the database's native type; an id of one entity cannot be passed as another.
- The application generates the id when the insert value is built, as part of the record declaration. Create and update payloads never accept a client-supplied entity id.
- Default to time-ordered UUIDs for new tables: better index locality and a usable cursor key. Use random UUIDs where creation time must not be inferable from the id. Rely on id ordering only for time-ordered tables.
- Keep a column default only as a fallback when rows are inserted outside the application.
- An id is never a secret. Idempotency keys, provider ids, and human-facing references are separate values in separate columns.
- Do not add a generic retry around a unique violation; it may be a business conflict. Translate the constraints you know; any other violation is a defect.

## Request-Time Requirements

Only the current actor is request-time by default, provided by the authentication gate. An adapter that must act with the caller's own credential (for example a user-scoped data-API client) adds that credential as a second request-time requirement provided by the same gate, and the requirement is visible in the port's type up to the controller. Pools, provider clients, and configuration are root layers and hold no per-request state.

Callers other than contract endpoints supply the actor explicitly: a foreign-protocol route provides an explicit machine actor (webhook, scheduler trigger) or the verified caller (MCP, UI stream) after its credential check, an in-process host call uses the actor the session verifier returns for the host's request headers, a workflow activity builds an execution identity from persisted scope, and an agent tool uses the actor of the invoking request or run. None reuses a browser token or a full-access system identity.

When an operation needs a transport effect such as a cookie, the controller returns a transport-neutral result and the handler or host performs the mutation.

## Review Checklist

- The handler calls one controller method and nothing else.
- The controller calls one application boundary, after at most the authorization pre-step, and returns exactly the contract's errors.
- The transaction is opened once by the owner of the invariant; nothing threads a handle.
- No external call, CPU-heavy work, or forked background work runs inside a transaction.
- Required side effects are outbox rows in the same transaction.
- Repositories return optional values for absence and translate only recognized constraints.
- Ids are branded, application-generated, and never client-supplied.
- Only the actor (and a caller credential where required) is request-time.

## Official Implementation References

- [Effect documentation](https://effect.website)
- [PostgreSQL error codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)

Effect's SQL modules are marked unstable. Resolve transaction, after-commit, repository-derivation, and error-reason APIs from the installed version.

## Derivation Sources

Derived from core flow, conventions, controllers, configuration, transaction, ID generation, and Supabase composition guides. Exact paths and fingerprints are maintained outside the portable skill package.
