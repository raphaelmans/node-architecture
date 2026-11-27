# Client Composition Root and Factories

> Core standard for constructing dependency-heavy client infrastructure with explicit ownership and testable lifetimes.

## Core Decision

Use factories for dependency-heavy, swappable infrastructure:

- `createAppLogger`
- `createProductAnalytics`
- the API runtime: one `ManagedRuntime` built from `ApiClient.layer(...)`, wrapped by `makeRunApi`
- `make<Feature>Api`

Logging and analytics stay plain factories. Only the API transport is an Effect layer; the composition root is the single place that turns it into a runtime.

Assemble them once in a client composition root. The composition root owns construction order and lifecycle; feature modules consume specific ports and never construct providers or receive the complete runtime container.

## Dependency Direction

```text
composition root
  |
  +-- createAppLogger(sinks, context, redaction, sampling)
  +-- createProductAnalytics(adapters, consent, logger)
  +-- ManagedRuntime.make(ApiClient.layer({ baseUrl, getToken }))
  +-- makeRunApi(runtime, report -> logger)
  +-- makeUserApi(runApi)
  +-- makeBillingApi(runApi)
```

The container/object returned during assembly is private to the composition root. Inject only the dependency a consumer declares:

```ts
makeUserApi(runApi);

// Do not:
makeUserApi({ everything });
```

## Factory Boundaries

Factories own:

- provider/vendor construction;
- adapter and wrapper composition;
- environment-specific strategy selection;
- dependency validation;
- safe defaults; and
- lifecycle setup/cleanup when required.

Factories return application ports, not vendor SDK types:

```ts
export function createAppLogger(config: LoggerConfig): AppLogger;
export function createProductAnalytics(
  config: AnalyticsConfig,
): ProductAnalytics;
export function makeRunApi(runtime: ApiRuntime, report: (error: AppError) => void): RunApi;
export function makeUserApi(run: RunApi): UserApi;
```

## Lifetime Rules

| Runtime | Default lifetime | Rule |
| --- | --- | --- |
| Browser | application-scoped single instance | Compose once; reuse logger, analytics, transport, and feature APIs |
| SSR | application-scoped when stateless | Safe only when the dependency contains no request/user context |
| SSR | request-scoped when contextual | Create per request when headers, cookies, actor, or trace context are captured |
| Unit test | per test | Build through the same factories with spies/fakes/no-op adapters |

Never store request/user context in an application-scoped SSR singleton. Contextual logging may read from request-local runtime context, but any dependency that closes over request values is request-scoped.

## Browser Composition Root

```ts
// src/common/runtime/browser.ts
export function createBrowserRuntime(input: {
  buildConfig: BrowserBuildConfig;
  consent: AnalyticsConsentPolicy;
  getToken: () => Redacted.Redacted | undefined;
}) {
  const { buildConfig, consent } = input;

  const logger = createAppLogger({
    sinks: createBrowserLogSinks(buildConfig),
    context: createBrowserLogContext(buildConfig),
    redaction: defaultClientRedaction,
  });

  const analytics = createProductAnalytics({
    adapters: createAnalyticsAdapters(buildConfig),
    consent,
    logger,
  });

  const apiRuntime = ManagedRuntime.make(
    ApiClient.layer({
      baseUrl: buildConfig.apiOrigin,
      getToken: input.getToken,
    }),
  );

  const runApi = makeRunApi(apiRuntime, (error) =>
    logger.error(toApiFailureRecord(error), "API request failed"),
  );

  const userApi = makeUserApi(runApi);

  return { logger, analytics, userApi };
}
```

`BrowserBuildConfig` supplies only public values fixed into the built artifact, such as an API origin or public analytics destination identifier. Pass live runtime dependencies alongside it. In particular, the consent policy must observe the user's current consent when delivery is attempted; it is not a build-time boolean or a field in the executable environment schema.

Cache the browser runtime only in this composition-root module:

```ts
let browserRuntime: ReturnType<typeof createBrowserRuntime> | undefined;

function getBrowserRuntime() {
  browserRuntime ??= createBrowserRuntime({
    buildConfig: readBrowserBuildConfig(),
    consent: createAnalyticsConsentPolicy(),
    getToken: readSessionToken, // returns undefined for cookie sessions
  });
  return browserRuntime;
}

export const getAppLogger = () => getBrowserRuntime().logger;
export const getProductAnalytics = () => getBrowserRuntime().analytics;
export const getUserApi = () => getBrowserRuntime().userApi;
```

Only the composition-root module can access the complete runtime object, the `ManagedRuntime`, and the runner. Other modules import specific accessors. Nothing outside this module calls `runPromise` or imports the runtime.

The `ManagedRuntime` builds its layer once, on first use, and lives for the page. Call `dispose()` only where the host has a real teardown (tests, microfrontend unmount).

Feature modules must not implement their own hidden singletons.

Do not merge an optional `BrowserRuntimeConfig` into this build-backed surface. If the application shell depends on runtime-delivered configuration, validate it before shell composition; when only one capability depends on it, that capability owns loading/validation and injects only its focused values or ports.

## Supplying Dependencies to UI Frameworks

Framework integration may expose specific stable ports created by the composition root:

```ts
registerAnalyticsPort(getProductAnalytics());
registerUserApi(getUserApi());
```

Prefer feature API runtime modules that re-export a composition-root-owned instance or accessor. They remain stable test-mock targets but do not construct the singleton themselves.

Do not expose `useRuntime()` returning every dependency. That is a service locator and hides actual dependencies.

## SSR / Request Composition

Server rendering does not call the application's own HTTP API. A server component or loader runs the capability in process through the server's `ManagedRuntime`, with the request's actor provided, and seeds the query cache with the same feature model the client would produce. See the Next.js mapping in [API Client](../frameworks/reactjs/metaframeworks/nextjs/api-client.md).

Consequences:

- The browser `ApiClient` runtime is never constructed on the server.
- Nothing request-scoped (cookies, actor, trace context) is captured in an application-scoped singleton. The actor is supplied per call.
- A request-scoped logger is created only when it captures request context:

```ts
export function createRequestRuntime(input: RequestRuntimeInput) {
  const logger = createAppLogger({
    sinks: input.sinks,
    context: createRequestLogContext(input.headers),
    redaction: defaultClientRedaction,
  });
  return { logger };
}
```

If a deployment genuinely needs server-side HTTP to a separate API origin, build a request-scoped `ApiClient` runtime whose `getToken` reads that request's credentials, and dispose it when the request ends.

## Testing

Tests call the same factories with test adapters:

```ts
const logSink = createLogSinkSpy();
const analyticsAdapter = createAnalyticsSpyAdapter();

const logger = createAppLogger({
  sinks: [logSink],
  context: createFixedLogContext(),
  redaction: defaultClientRedaction,
});

const analytics = createProductAnalytics({
  adapters: [analyticsAdapter],
  consent: allowAllConsent,
  logger,
});

const { runApi } = makeTestApi(respond, (error) =>
  logger.error(toApiFailureRecord(error), "API request failed"),
);
const userApi = makeUserApi(runApi);
```

`makeTestApi` builds the real `ApiClient` layer over a stubbed `fetch`; it is defined once in [Testing](./testing.md#feature-api-tests-apits). `toApiFailureRecord` is defined in [Operational Logging](./logging.md#api-failure-record).

This tests the same construction seams used by production without loading live vendors.

## Do Not Add Factories For

- UI components (including React components);
- schemas;
- pure domain/helpers;
- simple hooks with no construction lifecycle; or
- plain immutable value objects.

A factory is justified by dependency composition, runtime strategy, lifecycle, or test substitution—not by naming preference.

## Checklist

- [ ] Dependency-heavy infrastructure is created through named factories
- [ ] Exactly one `ManagedRuntime` provides `ApiClient` in the browser; only the composition root runs effects
- [ ] One composition root owns browser application-scoped instances
- [ ] SSR dependencies are request-scoped only when they capture request context
- [ ] Request/user state never leaks into an SSR application singleton
- [ ] Consumers receive specific ports, never the complete runtime container
- [ ] Provider/vendor construction remains inside factories/adapters
- [ ] Feature modules do not create hidden singletons
- [ ] Tests use the same factories with spies, fakes, or no-op adapters
- [ ] Components, schemas, pure helpers, and simple hooks do not get unnecessary factories

## Related Docs

- [Client Architecture](./architecture.md)
- [Client API Architecture](./client-api-architecture.md)
- [Operational Logging](./logging.md)
- [Product Analytics](./product-analytics.md)
- [Testing](./testing.md)
