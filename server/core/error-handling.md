# Error Handling

> Expected failures are typed values declared on the contract. Everything else is a defect that the client never sees.

## Two Channels

Effect separates failures by whether a caller can act on them.

| Kind | Raised with | Typed | Reaches the client as |
| --- | --- | --- | --- |
| Expected failure | `yield* new SomeError({...})` / `Effect.fail` | Yes, in the effect's error type | The declared error body and status |
| Defect | `Effect.die`, `Effect.orDie`, an uncaught throw | No | `500` with an empty body |

There is no central error mapper: an error is public because an endpoint declares it, and for no other reason.

## Public Errors

A public error is a `Schema.TaggedError` with an HTTP status, defined in shared contracts.

```typescript
// modules/user/shared/contracts/user.errors.ts
import { Schema } from "effect"
import { UserId } from "@/shared/kernel/ids"

export class UserNotFound extends Schema.TaggedError<UserNotFound>()(
  "UserNotFound",
  { message: Schema.String, userId: UserId },
  { httpApiStatus: 404 }
) {}

export class EmailAlreadyRegistered extends Schema.TaggedError<EmailAlreadyRegistered>()(
  "EmailAlreadyRegistered",
  { message: Schema.String },
  { httpApiStatus: 409 }
) {}
```

Rules:

- `_tag` is the stable machine code clients branch on. Name it for the domain condition (`UserNotFound`), not the status (`NotFound`). Renaming a tag is a breaking contract change.
- Every public error has `message: Schema.String`, written for the end user and safe to display.
- Extra fields are part of the public contract. Add one only when the client needs it to act (`retryAfterSeconds`, the conflicting `slug`). Never add `cause`, SQL, provider payloads, or stack text.
- Declare the error on each endpoint that can return it. An undeclared error in a handler is a compile error.
- Cross-module errors (`Unauthorized`, `Forbidden`, `RateLimited`) live in `shared/kernel/errors.ts`. Module errors live with the module's contracts.

### Wire Format

Verified against Effect 4.1:

```text
404  application/json          {"_tag":"UserNotFound","message":"User not found.","userId":"..."}
400  application/problem+json  {"type":"about:blank","title":"Bad Request","status":400,"detail":"Request validation failed"}
500  (empty body)
```

- A declared error serializes exactly its schema fields, with its `httpApiStatus`.
- Request decoding failures return `400`. Add `HttpApiMiddleware.ProblemDetails` to the root API so the body is an RFC 9457 problem instead of empty, and the response appears in the OpenAPI document and the generated client's error type.
- A defect returns `500` with no body. The cause is logged on the request span and never serialized.

Field-level validation detail is not echoed by default. If a form needs it, return a declared error carrying a safe, explicit list of `{ path, message }` issues rather than exposing raw schema output.

### Status Reference

| Status | Use for | Example tag |
| --- | --- | --- |
| 400 | Malformed or undecodable request (produced by the framework) | — |
| 401 | Missing or invalid credentials | `Unauthorized` |
| 403 | Authenticated but not permitted | `Forbidden` |
| 404 | Resource absent, or hidden from this actor | `UserNotFound` |
| 409 | Conflict with current state: duplicate, version mismatch | `EmailAlreadyRegistered` |
| 422 | Well-formed request that violates a business rule | `OrganizationHasActiveProjects` |
| 429 | Rate limit exceeded | `RateLimited` |
| 5xx | Never declared for application faults; produced by defects | — |

Declare a `502`/`503`/`504` error only when the client is expected to react to an upstream outage as a product behavior (for example "payment provider unavailable, try again"). Otherwise an upstream failure is a defect.

To hide existence from an unauthorized actor, fail with the not-found error, not `Forbidden`.

<a id="internal-errors"></a>

## Non-Public Failures

An expected failure that never crosses the transport stays server-side: define it beside the service that raises it, without `httpApiStatus`. It must be handled or converted before the controller returns, because the controller's error type must equal the contract's.

When one service has many failure reasons, wrap them in a single error with a `reason` union and handle reasons selectively:

```typescript
export class BillingError extends Schema.TaggedError<BillingError>()("BillingError", {
  reason: Schema.Union([CardDeclined, ProviderUnavailable, InvoiceLocked])
}) {}

billing.charge(order).pipe(
  Effect.catchReason(
    "BillingError",
    "CardDeclined",
    (reason) => Effect.fail(new PaymentDeclined({ message: "Your card was declined." })),
    Effect.die // every other reason is unexpected here
  )
)
```

## Rules By Layer

| Layer | Does |
| --- | --- |
| Repository | Translates known constraint failures (`Effect.catchReason("SqlError", "UniqueViolation", ...)`) into the domain error they mean. `Effect.orDie` for all other `SqlError`/`SchemaError`. |
| Provider service | Translates the vendor failures the domain reacts to; dies on the rest. Applies retry/timeout policy here, not in callers. |
| Service | Fails with domain errors. Never catches-and-rewraps unknown failures. |
| Use case | Lets domain errors propagate. A failure inside `sql.withTransaction` rolls back. |
| Controller | Returns exactly the contract's errors. Converts or dies on anything else. |
| Handler | Nothing. Encoding and status come from the contract. |

Never use `Effect.catch` or `Effect.catchCause` to swallow failures broadly in inward layers, and never convert a defect back into a public error. `Effect.orDie` is the deliberate, visible act of saying "this cannot be handled here".

## Safety Invariant

Raw library, SQL, provider, and stack text can reach a client only if someone puts it in a declared error's fields. Reviewing the fields of public error classes is therefore the whole audit surface.

- `SqlError`, `SchemaError`, `HttpClientError`, `AiError`, and other library errors never appear in an endpoint's `error` list or a controller's error type.
- Public `message` values are literals or built from validated domain values, never from `String(cause)`.
- Secrets are `Redacted`; they do not print in logs or error output.

## Logging Failures

- Defects are logged with the full `Cause` on the request span by the HTTP server.
- Do not log an expected failure again at each layer. If a domain failure is operationally interesting, log it once where it is raised.
- Use `Effect.tapCause` or `Effect.tapError` at a meaningful boundary to add context without changing the outcome. See [Logging](./logging.md).

## Retries

Retry belongs to the caller that knows the operation is idempotent: a provider service wrapping an outbound call, a workflow activity, or the client. Use `Effect.retry` with a `Schedule` and an explicit `while` predicate on the error tag. Retrying a transaction follows [Transaction](./transaction.md#retrying).

## Checklist

- [ ] Every expected client-visible failure is a `Schema.TaggedError` with `httpApiStatus` in shared contracts
- [ ] Each has a display-safe `message` and no internal fields
- [ ] Endpoints declare every error their controller method can return
- [ ] Root API uses `HttpApiMiddleware.ProblemDetails`
- [ ] Repositories translate known constraints and `orDie` the rest
- [ ] No library error type appears in a controller signature or endpoint definition
- [ ] No broad `Effect.catch` in inward layers
- [ ] A test asserts a defect yields `500` with no body, and a declared error yields its tag and status
