# Error Handling (Agnostic)

Conventions for handling errors across the client architecture.

## Core Rule: Normalize to `AppError`

UI code must not depend on Effect, HTTP, or provider error types. One function, `toAppError`, converts every failed call into an `AppError` at the Promise boundary. Application code branches on `AppError._tag` and `AppError.kind`.

## What the Generated Client Fails With

The typed client derived from the `HttpApi` definition fails with a closed, typed set. Verified against Effect 4.1:

| Situation | Failure value |
| --- | --- |
| The server returned an error the endpoint (or its middleware) declares | An instance of that error class, for example `UserNotFound`, `Unauthorized`, `RateLimited` |
| The server rejected an undecodable request (400 problem) | `BadRequestProblem` |
| The server failed to encode its own response (500 problem) | `InternalServerErrorProblem` |
| A server defect (500 with no body), or any undeclared status | `HttpClientError` with reason `StatusCodeError` |
| The request never completed: offline, DNS, CORS, timeout | `HttpClientError` with reason `TransportError` |
| A success body does not match the contract, or a request value cannot be encoded | `SchemaError` |
| A bug in client code inside the effect | A defect (no typed failure in the `Cause`) |

Declared errors arrive as `{ "_tag", "message", ...fields }` and are decoded into class instances, so `_tag` is the same stable code the server documents in [Server Error Handling](../../server/core/error-handling.md).

## App Error Contract (Single Source of Truth)

```ts
// src/common/errors/app-error.ts
import { Cause, Option } from "effect"
import type { HttpClientError } from "effect/http"

export type AppErrorKind =
  | "declared"         // the server's declared domain error; _tag is the server's tag
  | "invalid_request"  // 400 problem: the client sent something the contract rejects
  | "network"          // the request did not complete
  | "contract"         // a body failed to decode or encode against the contract
  | "unexpected"       // server defect, undeclared status, or client defect

export class AppError extends Error {
  readonly kind: AppErrorKind
  readonly _tag: string
  readonly status: number | undefined

  constructor(options: {
    kind: AppErrorKind
    _tag: string
    message: string
    status?: number | undefined
    cause?: unknown
  }) {
    super(options.message, { cause: options.cause })
    this.name = "AppError"
    this.kind = options.kind
    this._tag = options._tag
    this.status = options.status
  }
}

const GENERIC = "Something went wrong"

const hasTag = (u: unknown): u is { readonly _tag: string } =>
  typeof u === "object" && u !== null && "_tag" in u && typeof u._tag === "string"

export const toAppError = (cause: Cause.Cause<unknown>): AppError => {
  const failure = Cause.findErrorOption(cause)
  if (Option.isNone(failure) || !hasTag(failure.value)) {
    return new AppError({ kind: "unexpected", _tag: "Unexpected", message: GENERIC, cause })
  }
  const error = failure.value
  switch (error._tag) {
    case "HttpClientError": {
      const reason = (error as HttpClientError.HttpClientError).reason
      if (reason._tag === "TransportError") {
        return new AppError({
          kind: "network",
          _tag: "NetworkError",
          message: "Check your connection and try again.",
          cause: error
        })
      }
      const status = "response" in reason ? reason.response.status : undefined
      return new AppError({ kind: "unexpected", _tag: "Unexpected", message: GENERIC, status, cause: error })
    }
    case "SchemaError":
      return new AppError({ kind: "contract", _tag: "ContractViolation", message: GENERIC, cause: error })
    case "BadRequestProblem":
      return new AppError({
        kind: "invalid_request",
        _tag: "InvalidRequest",
        message: "The request was not valid.",
        status: 400,
        cause: error
      })
    case "InternalServerErrorProblem":
      return new AppError({ kind: "unexpected", _tag: "Unexpected", message: GENERIC, status: 500, cause: error })
    default: {
      const message = "message" in error && typeof error.message === "string" ? error.message : GENERIC
      return new AppError({ kind: "declared", _tag: error._tag, message, cause: error })
    }
  }
}
```

- `_tag` is the branching key. For `kind: "declared"` it is the server's tag. The client-generated tags are `NetworkError`, `InvalidRequest`, `ContractViolation`, and `Unexpected`.
- `message` is display-safe. Only declared errors carry the server's message; every other kind uses fixed client text.
- `cause` keeps the original value. For a declared error it is the decoded error class instance, so a caller that needs a typed field narrows with `instanceof`:

```ts
if (error.cause instanceof RateLimited) scheduleRetry(error.cause.retryAfterSeconds)
```

`AppError` has no correlation member. Error bodies carry no request id; correlation is trace context ([Server Observability](../../server/core/observability.md)). Field errors are described under [Validation](#validation).

## Where Normalization Happens

Once per path, by the runner: `RunApi` in the browser ([Client API Architecture](./client-api-architecture.md#2-the-api-runner-the-promise-boundary)), `runServer` in process.

```text
Effect failure (Cause) -> toAppError -> rejected Promise<AppError> -> TanStack Query error -> UI
                              |
                              +-> one AppLogger record, unless kind is "declared"
```

- The runner uses `runPromiseExit` and maps the `Cause`. Plain `runPromise` would reject with the raw failure value (for example a `UserNotFound` or `HttpClientError` instance) and lose defects' classification, so it is not used at this boundary.
- A cancelled request (query `signal` aborted) is rethrown as an abort, not converted to `AppError`.
- Feature APIs, hooks, and components never call `toAppError` and never catch-and-rewrap.
- An in-process call (server render, server action) is a second instance of the same normalization. `runServer` applies the same `toAppError` to the server effect's `Cause`, so both paths reject with one type. `runServer` is defined in [Next.js route handlers](../../server/runtimes/nodejs/frameworks/nextjs/route-handlers.md#server-components).

Register `AppError` as TanStack Query's `defaultError` once so every query and mutation error is typed; see [React Error Handling](../frameworks/reactjs/error-handling.md#what-react-code-receives).

## Branching in UI

```ts
const mutation = useMutation({
  mutationFn: userApi.create,
  onError: (error) => {
    if (error._tag === "EmailAlreadyRegistered") {
      form.setError("email", { message: error.message })
      return
    }
    toast.error(error.message)
  }
})

if (query.error?._tag === "UserNotFound") return <NotFound />
```

| `_tag` / `kind` | Typical handling |
| --- | --- |
| `Unauthorized` | Session-expired flow owned by the auth feature |
| `Forbidden` | Permission message; do not retry |
| A module's not-found tag | Not-found state |
| A module's conflict or business-rule tag | Inline message near the action or field |
| `RateLimited` | Back off using the declared retry hint |
| `kind: "network"` | Offline message; retry is allowed |
| `kind: "invalid_request"`, `"contract"`, `"unexpected"` | Generic message; error boundary for queries that cannot render |

Branch on a specific `_tag` when the product reacts to that condition. Fall back on `kind` for everything else. Do not string-match messages.

## Validation

- Form input is validated before the request with a form schema composed from the contract payload schema ([Schema Validation](./validation-schema.md)). That is where field-level messages come from.
- The server's 400 problem carries no field detail by default. Reaching it means the client's schema and the contract disagree or the form was bypassed; treat it as `invalid_request` with a generic message.
- A business rule tied to a field (duplicate email, taken slug) is a declared error. Map its `_tag` to the field in the mutation's `onError`.
- If the server deliberately returns field issues, it does so as a declared error with an explicit `issues` field; read it from `error.cause`.

## Retry Policy

The query adapter owns retry. A sensible default:

```ts
retry: (failureCount, error) => error.kind === "network" && failureCount < 2
```

Never retry `declared`, `invalid_request`, or `contract` errors. Retry `unexpected` only for idempotent reads, if at all. Do not add a second retry layer in `transformClient` for the same failures.

## Reporting Handoff

| Failure | Operational owner |
| --- | --- |
| `network`, `invalid_request`, `contract`, `unexpected` | The API runner, once |
| `declared` | Nobody. It is a normal product outcome |
| Render-time exceptions | The framework error boundary |

Do not report the same handled error again from QueryClient defaults, hooks, forms, or components. Sentry, when enabled, is an `AppLogger` or error-boundary adapter. Product analytics never receives operational errors.

## Non-API Errors

Provider-managed auth SDKs, realtime clients, and storage adapters have their own failure types. Each adapter converts them to `AppError` at its own boundary with a client-owned `_tag`, using the same class. UI code sees one error type regardless of source.

## Notifications (Toast) Are a Facade Concern

Show errors through a toast facade so feature code is not tied to a toast library.

```text
src/common/toast/
  types.ts
  provider.ts
  adapters/
    <toast-lib>.ts
```

Framework-specific wiring:

- React forms: `client/frameworks/reactjs/forms-react-hook-form.md`
- React error handling facade: `client/frameworks/reactjs/error-handling.md`

## Checklist

- [ ] `toAppError` is called only by the runners (`RunApi`, `runServer`); non-API adapters construct `AppError` directly at their own boundary
- [ ] UI branches on `_tag` or `kind`, never on messages, status codes, or Effect types
- [ ] Only `declared` errors display a server-provided message
- [ ] TanStack Query's `defaultError` is registered as `AppError`
- [ ] Non-declared failures are reported once per path, by the runner; declared errors are not reported
- [ ] Retries are limited to `network` (and idempotent reads where chosen)
- [ ] A test covers each row of the failure table for at least one feature API
