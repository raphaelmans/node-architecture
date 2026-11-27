# Telemetry Slice

Use this slice for operational logging, spans and trace correlation, exporters, event/function naming, product analytics, privacy, and telemetry tests.

## Separate the Concerns

| Concern | Mechanism | Purpose |
| --- | --- | --- |
| Operational logs | Effect's logging functions with a logger layer | debugging, failures, significant operational events |
| Distributed traces | Effect spans, exported over OTLP | cross-layer and cross-service causality and latency |
| Metrics | Effect metrics, exported over OTLP | rates, latency, resource usage |
| Product analytics | A typed analytics service | user and business behavior |
| Audit trail | Durable application records | security and compliance actions |

Transaction propagation is separate and automatic. Do not merge these into a telemetry locator or a generic execution context, and do not route log records to analytics vendors or analytics events to the log backend.

## What Effect Removes

- No logger port, logger injection, or per-request child logger. Application code calls the logging functions; the logger layer chosen at the composition root is the adapter.
- No request-context store. Spans, log annotations, and the current actor travel in the fiber.
- No hand-written request lifecycle logging. The HTTP server creates a span per request and logs each response; do not log request start or add your own completion record.
- No manual trace-header parsing in application code.

## Logging

- The message is a short human sentence; structured data goes in annotations. Annotating a larger effect annotates every log inside it; the authentication gate attaches the actor once per request and a tenancy-resolving service annotates the organization.
- Levels: error for unexpected failures, warning for expected-but-notable failures and degraded paths, info for significant business events, debug for development detail. Set the sink and minimum level once at the composition root from configuration.
- Ownership: the HTTP server logs responses and defects; gates log rejections worth operating on; use cases and services log significant business events once where they happen; provider services log outbound failures and exhausted retries; controllers and repositories log nothing routinely.
- Log each failure once. Pass the cause as data rather than stringifying it, add context at one meaningful boundary without changing the outcome, and do not catch a defect only to log it.
- A failing sink never fails the effect that logged.

## Correlation

The trace is the correlation identifier. There is no separate application request id.

- The HTTP server continues an incoming W3C trace context and otherwise starts a trace; Effect's HTTP client propagates it on outbound calls. Verify both on the installed version when cross-service correlation is promised.
- Responses carry no correlation id in the body. When support tooling needs one, add a router-level middleware that copies the trace id to a response header.
- Built-in console formats may not print trace identifiers. Export logs over OTLP, or use a stdout logger that adds trace and span ids when the platform collects stdout only.
- Never treat a client-supplied trace value as identity, authorization, a rate-limit key, or a business identifier.
- A worker invocation is a new processing boundary with its own trace. Every hand-off the application persists (outbox row, queue message) stores the W3C trace carrier in one `trace_carrier` field, while a workflow payload carries scope only because the cluster engine persists the starting span's trace context itself; the consumer attaches the rebuilt producer span to its own span as a link, and parents under it only when the hand-off is synchronous. Never reuse a producer's span as though it were still active. Each invocation and each retry is its own span, annotated with the job id.

## Naming

- Method span: stable `<Service>.<method>` from the traced-function name; this is the default instrumentation for controller, use-case, service, and repository methods. Use the untraced form for hot trivial helpers.
- Custom step span: low-cardinality verb and object.
- Operational event: stable past-tense dotted `<entity>.<action>` name in the OpenTelemetry event-name attribute.
- Every annotation key is a registered OpenTelemetry attribute or a constant from one application-owned reverse-domain namespace (not `app.*` or `otel.*`, which OpenTelemetry reserves) defined once in the `APP_ATTRIBUTES` registry and set at project setup. Custom keys always come from that registry; do not invent keys inline, build names dynamically, or repeat trace and span ids in annotations.
- Identifiers, outcomes, and free text belong in attributes, never in span or event names.
- Failures are recorded on the span that raised them; do not add error attributes by hand.

## Exporters

Choose exporters and resource identity once at the composition root from configuration, and provide the observability layer outermost so everything is traced. Effect's lightweight OTLP modules are the default for new projects; use the OpenTelemetry SDK integration when the deployable must share an existing SDK setup. Exclude health checks from tracing at the server rather than downstream. The backend is a project decision; the naming and propagation rules are not.

## Product Analytics

- Events are a closed, schema-defined tagged union: an unknown name or wrong property is a compile error, and the same schema encodes an event into an outbox row. Names are `snake_case` past tense; never reuse a name with new semantics.
- Application code depends on one analytics service whose track operation cannot fail. Each destination is an adapter that maps the event to a vendor payload with its own timeout and retry; destinations run independently; with none enabled, provide a no-op layer chosen from configuration modes.
- The use case or service that owns the outcome tracks it after the outcome is certain, never inside a transaction body and never from controllers, handlers, or repositories.
- Delivery: best effort after the transaction by default; a bounded in-process dropping buffer with a scoped consumer, owned by the analytics layer, when it must not delay the response (not an after-commit callback, which the transaction waits for, and not a bare fork; a full buffer drops and a crash loses what is buffered); an outbox job with a stable event id passed to de-duplicating destinations when it must not be lost.
- Collect only fields needed for an explicit product question and honor consent and retention before calling a destination.

## Redaction and Failure Safety

Secrets are redacted values from the moment they are decoded and print as redacted in logs, causes, and JSON. There is no key-based scrubber for arbitrary annotations, so choose fields deliberately: never log passwords, tokens, authorization or cookie headers, session ids, full bodies, payment details, or invitation tokens; prefer internal identifiers over personal data; do not log a whole record or provider response for convenience. Add application-specific secret header names to the HTTP server's redaction list. Public error messages are not a place for diagnostics.

## Review Checklist

- No logging SDK import, logger dependency, or request-context store in application code.
- Logger, level, exporters, and resource identity are chosen once at the composition root.
- Production logs are trace-correlated.
- Methods carry stable span names; no identifiers or outcomes in span or event names.
- Annotation keys are registered names or namespaced constants.
- Each failure is logged once with its cause as data.
- Outbox rows and queue messages persist a trace carrier; consumers link to the producer span.
- Analytics events are a typed union behind one service; tracking cannot fail and never runs in a transaction.
- Tests assert level, annotations, and typed events through recording layers, never message text.

## Official Implementation References

- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
- [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Effect documentation](https://effect.website)

Resolve logger, tracer, exporter, and trace-context APIs from the installed Effect version.

## Derivation Sources

Derived from logging, observability, product analytics, and event pattern guidance. Exact paths and fingerprints are maintained outside the portable skill package.
