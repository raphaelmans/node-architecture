# Operations Slice

Use this slice for background jobs, outbox delivery, domain event records, webhooks, idempotency, retries, rate limiting, scheduled triggers, and side-effect timing.

## Choose the Mechanism

| Need | Pattern | Durable |
| --- | --- | --- |
| Clients or other consumers must observe a state change | Domain event log written with the business state | Yes |
| An external effect must eventually happen | Transactional outbox | Yes |
| A follow-up that may be lost without harm | Side-effect procedure after commit | No |
| Fan-out inside one process of something already persisted | In-process publish/subscribe | No |
| Multi-step work with retries, timers, or a wait for a person | Durable workflow | Yes |

Anything not written to a table in the business transaction can be lost on a crash. Do not describe a documented design as production-ready until the consuming project proves migrations, concurrency behavior, retry paths, monitoring, and operational ownership. A formal event bus, separate read models, and event sourcing remain deferred; do not introduce them as a side effect of using Effect.

## Model Calls, Agent Tools, and Workflows

Load [the AI boundaries leaf](operations/ai-boundaries.md) when work calls a model, exposes operations to an agent or MCP client, or runs durable multi-step work, then [Effect AI](runtimes/effect-ai.md) or [Effect Workflow](runtimes/effect-workflow.md) for the mechanism. An engine sequences and suspends work; the operation each workflow activity performs, its atomicity, and its run state remain application-owned.

## Outbox and Jobs

Write the domain rows and the job row in the same transaction. The outbox service takes no transaction argument: it issues SQL through the ambient client, so it joins the transaction the use case opened. Each job row stores the W3C trace carrier of the producing span. An after-commit wake is only an in-process latency hint; the dispatcher must also poll.

- States are explicit: pending, claimed, delivered, failed-with-next-attempt, dead (exhausted or not retryable), and skipped (intentionally undeliverable).
- Each job carries a unique idempotency key derived from event type, entity, recipient, and channel; a repeated enqueue is a no-op. Pass the same key to providers that de-duplicate. An outbox is at-least-once; never claim exactly-once without provider-side de-duplication.
- The dispatcher is a service of a worker or server deployable with three operations: a bounded drain that repeats while batches come back full, a wake signal, and a run loop that drains, then waits for the poll interval or a wake, whichever comes first. A long-lived deployable forks the loop scoped to the layer; a host that cannot keep a fiber alive provides the service without the loop, and a scheduled trigger runs one bounded drain through a controller.
- Claim with one atomic statement so two dispatchers never hold one job; deliver outside any transaction; record outcomes in short statements; bound batch size, batches per drain, concurrency, per-delivery timeout, and attempts explicitly, counting a timed-out delivery as a retryable failure; back off on a fixed schedule; recover claims left behind by a dead dispatcher.
- Each batch is its own span. Record job id, kind, and provider message id, and link each delivery to its producer span from the stored trace carrier rather than parenting under it.
- The loop fiber is scoped to the layer, so stopping the runtime interrupts it; an interrupted delivery stays claimed until the lease sweep recovers it.
- Ownership: the use case decides what cross-service intent to enqueue (a single-domain service may enqueue an event owned entirely by its module); the outbox is a persistence port; the dispatcher decides how and when; a provider service classifies vendor failures as retryable or not; the deployable decides how the dispatcher is triggered. Delivery is an in-process infrastructure loop with no actor decision, so it calls a service directly, never a repository; work that needs an actor decision enters through a controller.

The application-owned table is the default when delivery outcomes are visible to the product or audited. Effect's persisted queue with a SQL store suits opaque retry work nobody queries; a durable workflow suits multi-step or waiting work, with the outbox still handing off the start; a broker or non-database queue only sits behind the outbox. Verify claim, retry, and transaction behavior of those unstable modules on the installed version, and never run two retry mechanisms for one job.

## Events and Side Effects

- Domain event log: append-only table written in the same transaction as the change by a persistence service; every state-changing operation of an evented entity emits; names are entity plus past-tense action; rows are records with a schema that consumers decode.
- Notifications: one job per recipient and channel with its own idempotency key; the in-app record is written directly in the transaction; a gone subscription revokes the target and ends as skipped.
- Side-effect procedure: one best-effort external call registered to run after commit (immediately when no transaction is open), bounded by a timeout, unable to fail the operation, living in the module's provider service. The transaction waits for after-commit callbacks, so keep them short.
- In-process publish/subscribe carries only already-persisted facts and never makes a business effect happen.
- Product analytics goes through its own service, never through logging: best effort after the transaction returns, a bounded in-process buffer owned by its layer when it must not delay the response, or an outbox job storing the canonical event when it must not be lost. A provider failure never rolls back a committed operation.
- Queries read and never change state; commands write. A module with distinct actor perspectives may split services while keeping contracts together.

## Webhook Flow

A webhook is a foreign-protocol route: a provider's protocol, not an application-owned contract.

```text
provider request
  -> read raw body once
  -> verify signature against the raw bytes (reject before any decoding)
  -> parse the body once, then decode the event with a server-only schema union keyed on event type
  -> route provides an explicit machine actor
  -> provider controller: event -> command
  -> one use case in the owning domain module
  -> atomic idempotency write + business changes + outbox rows
  -> status tells the vendor whether to retry
```

- Default transport is a raw route mounted beside the API, because most signatures cover exact bytes; use a contract endpoint with verification middleware only when no byte-exact verification is needed. Webhooks stay out of the generated first-party client.
- The verifier is a service that receives its secret as a redacted value from configuration, uses the provider's algorithm with constant-time comparison and timestamp tolerance, and is never bypassed by environment. Tests provide a test verifier layer.
- Schemas declare only the fields the application uses, so additive vendor changes do not break the endpoint. The union's event type is the routing table; the compiler flags a missing branch.
- The route, as the caller, provides an explicit machine actor for the provider; the controller requires the current actor. Tenancy comes from data the application already holds, never from the payload.
- Idempotency is one atomic write on a unique provider key, never a read followed by an insert. Guard transitions against out-of-order delivery.
- Processed, duplicate, unsupported type, and non-retryable domain outcomes acknowledge success with a processed flag; an invalid signature is unauthorized; an undecodable supported payload is a bad request; a defect is a server error so the vendor retries. Bodies for failures are empty. Respond within the vendor's timeout; enqueue slow work.
- Never log the raw body, signature, or secret. Annotate the provider on logs and the event id and type on the span; warn once for a verification failure and once for an invalid payload.
- Apply flood protection with the shared rate limiter keyed on the provider, at the route.
- Webhook routes, event schemas, verifiers, and provider controllers live in one webhooks module with a folder per provider; use cases and idempotent writes live in the domain module that owns the data. Event schemas are server-only, never shared contracts.

## Rate Limiting

Rate limiting is a transport gate: middleware declared on the contract, enforced before any controller runs, backed by a shared store. Its key and error are contract, so the rejection appears in the OpenAPI document and the generated client's error type.

- Policies are named tiers (default, auth, mutation, sensitive) with quotas in one table in server infrastructure; an endpoint or group selects a stricter tier by annotation.
- Subject order: authenticated actor id, then a trusted network identifier, then a stable anonymous session id. Never a trace id or per-request value; with no stable subject, use a documented coarse bucket or reject by risk. Trust forwarded-address headers only from the deployment's own proxy.
- Order gates so authentication runs before the limiter and the limiter can see the actor; the last-declared middleware runs outermost, so verify ordering on the installed version. Throttle failed authentication separately where credential guessing matters.
- Scope the key to tier, operation, and subject, or to tier and subject when the limit is shared across operations. Record tier, subject class (not the raw value), and remaining quota as span attributes; do not log every rejection.
- Use a shared store in production; the in-memory store is for tests and single-instance development.
- Choose fail-closed or fail-open per tier, write it beside the tier table, and fail closed for auth and sensitive tiers.
- Business quotas are domain rules owned by a service, not rate limiting.
- API middleware covers contract endpoints only. A foreign-protocol route or provider-managed endpoint applies its own limit beside its credential check.

## Cron and Scheduled Triggers

A scheduled trigger is a foreign-protocol route: it authenticates the scheduler before any work with a secret or signature from validated configuration, compared in constant time (an unauthorized request gets an empty unauthorized response), provides an explicit machine actor, and makes one controller call, typically one bounded drain, that the controller authorizes for exactly what a scheduler may run. Every job is safe to run twice and concurrently, processes bounded batches, and stays within the platform's execution limit. A scheduled route is a host route, not part of the public contract. Prefer a long-running worker or durable scheduler when the deployable has one.

## Review Checklist

- Reliable side effects are outbox rows written in the business transaction.
- Dispatchers have atomic claim, bounded retry and delivery timeout, idempotency, terminal states, stuck-claim recovery, and monitoring.
- After-commit work tolerates loss, cannot fail the operation, and is bounded.
- Webhook verification precedes decoding and uses raw bytes; the body is parsed once; idempotency is atomic under concurrent delivery.
- Unsupported events are acknowledged without processing.
- Rate-limit subjects and cron identities cannot be spoofed; the failure mode is chosen and documented.
- No external call occurs inside a transaction.
- Every entrypoint that crosses a trust boundary provides an explicit actor and calls a controller; only an in-process infrastructure loop with no actor decision calls a service directly.

## Derivation Sources

Derived from async jobs/outbox, event patterns, rate limiting, webhook architecture, and Next.js cron guidance. Exact paths and fingerprints are maintained outside the portable skill package.
