# Logging

> Operational logging with `Effect.log*`: what to log, where, at which level, under which names, and what must never be logged.

## Principles

- Structured records for machines; readable output in development.
- Every request-scoped record correlates to its trace ([Observability](./observability.md)).
- Application code calls `Effect.log*`. It never imports a logging SDK and never receives a logger as a dependency. There is no `AppLogger` port: the `Logger` layer chosen at the composition root is the adapter.
- Server logs are for debugging and operations. Product behavior goes to [Product Analytics](./product-analytics.md). Security and compliance actions go to a durable audit trail.

| Server log | Product analytics |
| --- | --- |
| `Database connection failed` | `checkout_completed` |
| `Request completed` | `feature_used` |

## Writing a Log

```typescript
yield* Effect.logInfo("User created").pipe(
  Effect.annotateLogs({
    "otel.event.name": "user.created",
    [APP_ATTRIBUTES.targetUserId]: user.id
  })
)
```

- The message is a short human sentence. Structured data goes in annotations, not in the message string.
- `Effect.annotateLogs` applied to a larger effect annotates every log inside it. The authentication gate uses this to attach the actor once per request; the service that resolves tenancy attaches the organization.
- `Effect.withLogSpan("label")` adds a named duration to every log inside the effect.
- Logs emitted inside a span created by `Effect.fn` or `Effect.withSpan` belong to that span.
- A failing log sink never fails the effect that logged.

## Levels

| Level | Use for | Examples |
| --- | --- | --- |
| `logError` | Unexpected failures | Defects, exhausted retries, a dependency outage |
| `logWarning` | Expected but notable failures, degraded paths | Analytics destination failed, webhook signature rejected |
| `logInfo` | Request lifecycle and significant business events | Request completed, user created |
| `logDebug` | Development detail | Intermediate state, decoded input shape |

Set the sink and threshold once, at the composition root, from configuration. The full layer is in [Observability](./observability.md#exporters):

```typescript
Layer.mergeAll(
  Logger.layer([Logger.consolePretty()]),                       // development
  Layer.succeed(References.MinimumLogLevel, config.logLevel)
)
```

`Logger.layer` takes a list, so several sinks (stdout and OTLP export) can be active together.

## What to Log by Layer

| Layer | Log | Level |
| --- | --- | --- |
| HTTP server | One record per response with method, URL, status, duration. Built in; do not add your own. | info |
| HTTP server | Defects, with the full cause | error |
| Transport gate | Authentication and rate-limit rejections worth operating on | warning |
| Controller | Nothing routinely | — |
| Use case / service | Significant business events, once, where they happen | info |
| Provider service | Outbound failures, retries exhausted | warning / error |
| Repository | Nothing; queries are spans | — |

Do not log an expected failure at every layer it passes through. Do not log request start separately; the span carries the start time.

## Event Naming

Put a stable, low-cardinality event name in `otel.event.name`, past tense, dot-separated: `<entity>.<action>`.

| Event | When |
| --- | --- |
| `user.created`, `user.updated`, `user.deleted` | User lifecycle |
| `user.logged_in`, `user.logged_out`, `user.session_exchanged` | Authentication |
| `user.magic_link_requested`, `user.password_reset_requested`, `user.password_changed` | Credential flows; never log the email address |
| `organization.created`, `organization.member.added`, `organization.member.removed` | Membership |
| `payment.processed`, `payment.failed` | Payments |
| `product_analytics.delivery_failed` | A destination rejected an event |

Never put identifiers, outcomes, or free text in the event name.

## Field Names

Every annotation key is one of:

1. a registered OpenTelemetry attribute (`otel.event.name`, `error.type`, `user.id`, `http.route`, `code.function.name`);
2. a constant from the application namespace (`APP_ATTRIBUTES.*`, see [Observability](./observability.md#application-attribute-namespace)).

Do not invent keys inline. Do not repeat trace or span identifiers in annotations; correlation is attached by the logger.

| Log type | Required | Optional |
| --- | --- | --- |
| Operational event | `otel.event.name`, primary entity identifier | Related entity identifiers |
| Expected failure worth logging | `otel.event.name` or `error.type` (the error `_tag`) | Safe details |
| Unexpected failure | The cause | `error.type` |

Messages:

- Business events: past tense ("User created", "Order shipped").
- Failures: what failed ("Product analytics delivery failed").
- Avoid "Starting...", "Done", and sentences that restate the annotations.

## Logging Failures

```typescript
billing.charge(order).pipe(
  Effect.tapCause((cause) =>
    Effect.logError("Charge failed", cause).pipe(
      Effect.annotateLogs({ "otel.event.name": "payment.failed", "error.type": "CardDeclined" })
    ))
)
```

- Pass the `Cause` or error as an additional argument so the sink serializes its stack and nested causes. Do not stringify it into the message.
- `tapCause` and `tapError` add context without changing the outcome. Use them at one meaningful boundary.
- Defects that reach the HTTP server are logged there with the request span. Do not catch a defect only to log it.

## Sensitive Data

- Secrets are `Redacted` from the moment they are decoded (`Schema.Redacted`, `Config.Redacted`). A `Redacted` value prints as `<redacted>` in logs, causes, and JSON.
- Never annotate or log passwords, tokens, API keys, authorization or cookie headers, session identifiers, full request or response bodies, payment details, or invitation tokens.
- Prefer internal identifiers over personal data. Log a user id, not an email address or name.
- Do not log a whole record, payload, or provider response for convenience. Pick the fields.
- The HTTP server's request tracing redacts headers named in its redaction list; add application-specific secret header names there rather than logging around it.
- Public error `message` text is not a place for diagnostics, and diagnostics are not a place for user-facing text ([Error Handling](./error-handling.md)).

## Output

`Logger.consoleJson` emits one JSON object per record:

```json
{"message":"User created","level":"INFO","timestamp":"2026-11-27T15:58:10.198Z","annotations":{"otel.event.name":"user.created"},"spans":{"register":0,"http.span":2},"fiberId":"#3"}
```

The built-in console formats do not include trace identifiers. Choose one of these for correlation:

- Export logs over OTLP. The OTLP log record carries the active trace and span identifiers. This is the default recommendation.
- If the platform collects stdout JSON only, use the correlated stdout logger defined in [Observability](./observability.md#correlated-stdout-logs), which adds `trace_id` and `span_id`.

`Logger.consolePretty()` is the development format. `Logger.toFile` and `Logger.batched` exist for file and batching sinks.

## Testing

Provide a recording logger layer when a log is itself a requirement, and assert on level and annotations, never on message text. See [Server Layer Testing](./testing-service-layer.md#logging-and-analytics).

## Checklist

- [ ] No logging SDK import and no logger dependency in application code
- [ ] Logger and minimum level are chosen once, at the composition root, from configuration
- [ ] Production output is structured and trace-correlated (OTLP export or the correlated stdout logger)
- [ ] Significant business events use `otel.event.name` with `<entity>.<action>` naming
- [ ] Annotation keys are registered OpenTelemetry names or `APP_ATTRIBUTES` constants
- [ ] Each failure is logged once, with its cause passed as data
- [ ] Secrets are `Redacted`; no bodies, tokens, headers, or personal data in logs
- [ ] No per-request "started" logs; no logs in repositories or routine controller paths

## References

- [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
