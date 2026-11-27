# Telemetry Slice

Use this slice for client operational logging, browser debug scopes, Sentry, product analytics, consent, identity, correlation, redaction, and telemetry factory wiring.

## Contents

- [Separate ports](#separate-ports)
- [Operational logging](#operational-logging)
- [Ownership and correlation](#ownership-and-correlation)
- [Product analytics](#product-analytics)
- [Runtime assembly](#runtime-assembly)
- [Safety and tests](#safety-and-tests)

## Separate Ports

Keep four concerns distinct:

| Concern | Port or owner | Typical destination |
| --- | --- | --- |
| Runtime diagnostics | `AppLogger` | `debug`, console, optional Sentry |
| User/business behavior | `ProductAnalytics` | analytics adapter(s) |
| Trace correlation | runtime instrumentation | tracing backend |
| User notification | toast/UI facade | rendered UI |

Do not create a combined telemetry service or a controller solely for telemetry. Logging and analytics branch from existing owners without changing business DTOs or method signatures.

## Operational Logging

Application code depends on an OpenTelemetry-shaped port:

```ts
type LogAttributeValue =
  | string
  | number
  | boolean
  | readonly string[]
  | readonly number[]
  | readonly boolean[];

interface AppLogger {
  debug(event: LogEvent, message: string): void;
  info(event: LogEvent, message: string): void;
  warn(event: LogEvent, message: string): void;
  error(event: LogEvent, message: string): void;
  child(scope: string, attributes?: LogAttributes): AppLogger;
}
```

Callers supply severity via the method, stable `eventName`, readable message, occurrence attributes, and the original error when applicable. Adapters supply timestamps, normalized severity, resource/release/environment fields, instrumentation scope, trace context, safe route/actor context, and serialized exceptions.

Callers never set adapter-owned fields such as timestamps, trace/span ids, or release metadata. Attributes are telemetry-compatible primitives, not `Record<string, unknown>`. This port is client-only; server-side operational output is Effect's structured logger, which is unrelated to `AppLogger`.

Use dotted operational event names such as `<domain>.<operation>.<outcome>`. Never put IDs, URLs, timestamps, or other dynamic values in the name. Reuse OpenTelemetry semantic attributes where they apply, keep application attributes under one documented namespace with low-cardinality values, and define `APP_ATTRIBUTES` once with the same serialized names on client and server so cross-boundary concepts such as the trace id never get per-adapter keys.

Use ownership-first `debug` namespaces:

```text
app:<feature>:<area>:<severity>
```

`localStorage.debug` controls only the local sink. It must never affect remote collection. Outside development the local sink is off unless the public build flag `allowBreakGlassLogging` in `BrowserBuildConfig` is `true`; break-glass then affects local display only.

| Environment | Local `debug` sink | Remote sink |
| --- | --- | --- |
| Development | opt-in via `localStorage.debug` | off by default |
| Test | spy or no-op | off |
| Preview/staging | off or break-glass | non-production destination, sampled |
| Production | off; gated break-glass only | unexpected errors, `error`, selected `warn`, sampled `info` |

## Ownership and Correlation

Record a failure once:

- API runner: every failed API call that is not a declared domain error (network failure, contract violation, invalid request, server defect), one record per failed call. `toApiFailureRecord(error)` in `src/common/logging/api-failure.ts` is the single definition of that record (`api.request.failed` with the error tag, kind, and status); the composition root and tests call it as `logger.error(toApiFailureRecord(error), "API request failed")`.
- `clientApi`: optional transport instrumentation (duration, status) only when operationally useful.
- `featureApi`: nothing by default; it neither normalizes nor reports.
- A declared domain error is a product outcome, not an operational failure, and is not reported.
- query adapter: only a distinct final/cache outcome not already owned below.
- workflow/business component: a multi-step workflow outcome distinct from one transport call.
- framework error boundary: unhandled render/runtime exception.
- presentation component: no routine operational logging.

Do not call `featureApi.create(input, { logger, traceId, pathname })`. Inject the logger into emitting objects, establish runtime context once, and let instrumentation supply trace/span fields. Correlation with the server is W3C trace context; error bodies carry no correlation field, and the client's trace id is the support/debugging handle. `traceparent` propagation is optional until browser tracing is adopted; when enabled it lives in the generated client's transport instrumentation, never in feature methods.

Redact before fan-out so every sink shares one baseline; exception messages and stacks pass through redaction before remote export. Never log secrets, credentials, cookies, authorization headers, raw bodies by default, query-bearing URLs, payment data, unrestricted objects, or unapproved personal data.

## Product Analytics

Use a typed discriminated union or schema registry:

```ts
type ProductEvent =
  | { name: "profile_created"; properties: { source: "settings" | "onboarding" } }
  | { name: "checkout_completed"; properties: { plan: "starter" | "pro"; currency: string } };

interface ProductAnalytics {
  track(event: ProductEvent): void;
  identify(actor: { userId: string; accountId?: string }): void;
  reset(): void;
}
```

The port is synchronous for callers; adapters batch and swallow/report delivery failures so analytics never blocks submit, navigation, or a committed operation. Use past-tense `snake_case` event names with bounded properties, no dynamic identifiers in names, no raw form data, transport errors, or stack traces, and an intentional new version for a breaking schema change. Emit completion events only after the meaningful operation succeeds.

Owners: a successful mutation outcome belongs to the mutation hook or workflow that owns the action; page/screen views to the route/screen integration; UI-only interactions to the business component or a feature interaction hook. Presentation components receive callbacks. Workflow context such as `source` is injected into the mutation/workflow definition, never added to the input DTO or forwarded to the feature API unless the contract defines it as business data. Attempt events are separate occurrences. Keep durable financial, compliance, or critical business facts on the server/outbox path rather than browser-only analytics.

Adapters own consent gating, identity/session lifecycle, batching, retry, common context, vendor mapping, and non-fatal failure reporting. Call `identify` after identity is available and `reset` on logout/account reset; consent changes affect future delivery without feature changes. Do not send email or other PII as a default identifier. A debug analytics adapter still emits product events, not `AppLogger` records, and fan-out to several destinations belongs in a composite adapter, never feature code.

## Runtime Assembly

Use the canonical infrastructure paths:

```text
src/common/
  logging/
    types.ts
    attributes.ts
    factory.ts          # createAppLogger
    api-failure.ts      # toApiFailureRecord
    context.ts
    adapters/           # debug, console, noop, optional sentry
    wrappers/           # context, redaction, sampling
  analytics/
    types.ts
    factory.ts          # createProductAnalytics
    consent.ts
    adapters/           # noop, debug, <vendor>, composite when needed
  runtime/
    browser.ts
    request.ts
```

Do not place this infrastructure in a parallel `src/runtime/` or `src/lib/common/` tree.

```text
composition root
  -> BrowserBuildConfig -> focused public adapter values
  -> live consent policy -> createProductAnalytics(adapters, consent, logger)
  -> createAppLogger(sinks, context, redaction, sampling)
  -> one managed runtime providing the generated client service
  -> API runner (runtime, report -> logger.error(toApiFailureRecord(error), "API request failed"))
  -> make<Feature>Api(run)
```

- `BrowserBuildConfig` never owns mutable consent or another live runtime service. The analytics adapter receives a separate policy that observes current consent for future delivery.
- Browser instances are application-scoped.
- SSR instances are request-scoped only when they capture headers, cookies, actor, or trace context.
- Feature code receives `AppLogger` or `ProductAnalytics`, never `debug`, Sentry, a vendor SDK, or the runtime container.
- Development uses opt-in local `debug`; tests use spies/no-ops; production uses filtered remote errors/warnings and sampled records.
- Sentry is optional and covers unhandled exceptions/rejections, error-boundary exceptions, explicit unexpected errors, and filtered `error`/`warn` records. For one occurrence, capture either the exception or a structured log record, not both. Apply redaction, filtering, and sampling in its send hooks; never auto-forward every `console`/`debug` call or routine debug traffic.

## Safety and Tests

- Logging or analytics delivery failures must never alter business behavior.
- Test logger severity/event mapping, enrichment, redaction-before-fan-out, sampling, and non-fatal sink failures at adapter boundaries.
- Test analytics success-only emission, failure suppression, consent, identify/reset, and non-fatal delivery with a fake port.
- Feature tests assert only standardized records/events, not vendor formatting.
- Never initialize live telemetry vendors in unit tests.

## Official Implementation References

- [debug](https://github.com/debug-js/debug#readme)
- [Sentry for JavaScript](https://docs.sentry.io/platforms/javascript/)
- [OpenTelemetry JavaScript](https://opentelemetry.io/docs/languages/js/)

`debug` is the documented local diagnostic adapter, Sentry is an optional remote error and telemetry adapter, and OpenTelemetry supplies runtime correlation when selected. Preserve the separation between operational logging, product analytics, and runtime context if providers change; retrieve exact SDK setup and APIs from current official documentation.

## Derivation Sources

Derived from the source repository's logging, product-analytics, composition-root, error-handling, client API, React conventions, and Next.js overview and API client documents. These paths are provenance only in an installed skill.
