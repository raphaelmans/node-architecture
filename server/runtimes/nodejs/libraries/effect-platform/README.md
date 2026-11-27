# Effect Platform on Node.js

> How the `HttpApi` is served, how the process starts and stops, how host frameworks call application services, and how provider services call out over HTTP.

Core docs define the layers. This guide maps them onto `@effect/platform-node` and `effect/http`. Resolve exact signatures from the installed version's type declarations; `effect/http` and `effect/http-api` are marked unstable.

## Packages

| Package | Supplies |
| --- | --- |
| `effect` | Runtime, `Schema`, `Layer`, `effect/http`, `effect/http-api` |
| `@effect/platform-node` | `NodeHttpServer`, `NodeRuntime`, `NodeServices`, Node HTTP client |

Only the composition root and infrastructure layers import `@effect/platform-node`. Modules, contracts, and the kernel never do.

## Routes

The deployable merges every route source into one layer. The `HttpApi` is one source; provider-managed routes and health checks are others.

```typescript
// src/lib/shared/infra/http/routes.ts
import { Effect, Layer } from "effect"
import { HttpRouter, HttpServerRequest, HttpServerResponse } from "effect/http"
import { HttpApiBuilder, HttpApiMiddleware, HttpApiScalar } from "effect/http-api"
import { Api } from "@/api"

const ApiLive = HttpApiBuilder.layer(Api, { openapiPath: "/openapi.json" }).pipe(
  Layer.provide([UserModuleLive /* , other module layers */]),
  Layer.provide([AuthenticationLive, RateLimitLive, HttpApiMiddleware.layerProblemDetails()])
)

// Provider-managed endpoints keep their own protocol. See the controller boundary.
const ProviderRoutes = HttpRouter.use(Effect.fn(function*(router) {
  yield* router.add("*", "/api/auth/*", Effect.gen(function*() {
    const request = yield* HttpServerRequest.HttpServerRequest
    const web = yield* HttpServerRequest.toWeb(request)
    const response = yield* Effect.promise(() => auth.handler(web))
    return HttpServerResponse.fromWeb(response)
  }))
  yield* router.add("GET", "/healthz", Effect.succeed(HttpServerResponse.text("ok")))
}))

export const Routes = Layer.mergeAll(ApiLive, ProviderRoutes, HttpApiScalar.layer(Api, { path: "/docs" })).pipe(
  Layer.provide(HttpRouter.cors({ allowedOrigins: ["https://app.example.com"], credentials: true }))
)
```

- A provider-managed route is added to the router directly. It is never an `HttpApiEndpoint` and never passes through a controller ([provider-managed endpoints](../../../../core/controllers.md#provider-managed-endpoints)).
- Do not read the request body before handing the request to a provider handler that needs it.
- CORS origins come from validated configuration. Never reflect an arbitrary request origin when `credentials` is true.
- Security headers that the host platform does not already set are added with a router middleware, once, at this layer.

## Long-Running Server

```typescript
// src/main.ts
import { NodeHttpServer, NodeRuntime } from "@effect/platform-node"
import { Effect, Layer } from "effect"
import { HttpRouter } from "effect/http"
import { createServer } from "node:http"

const ServerLive = Layer.unwrap(Effect.gen(function*() {
  const config = yield* ServerRuntimeConfig
  return HttpRouter.serve(Routes).pipe(
    Layer.provide(NodeHttpServer.layer(createServer, { port: config.port }))
  )
})).pipe(Layer.provide(InfraLive))

Layer.launch(ServerLive).pipe(NodeRuntime.runMain)
```

`InfraLive` is the deployable's infrastructure in one layer, used by every entrypoint on this page:

```typescript
// src/lib/server.ts
export const InfraLive = Layer.mergeAll(SqlLive, ObservabilityLive).pipe(
  Layer.provideMerge(ServerRuntimeConfig.layer)
)
```

- `Layer.launch` builds the whole graph, then keeps it alive. An open requirement is a compile error on this line.
- `ServerRuntimeConfig.layer` is at the bottom, so invalid configuration fails before the port opens ([Configuration](../../../../core/configuration.md)).
- `NodeRuntime.runMain` handles `SIGINT`/`SIGTERM` by interrupting the program. Interruption closes the layer scope: the server stops accepting connections, in-flight requests finish or are interrupted, then pools and exporters release in reverse build order. Do not register your own signal handlers or call `process.exit` in application code.
- Every resource that needs cleanup is acquired with `Effect.acquireRelease` inside a layer. That is the whole shutdown mechanism.
- A worker or job runner is the same shape: a layer of background fibers (`Layer.effectDiscard` with `Effect.forkScoped`) launched with `Layer.launch`.

## Web Handler

Serverless platforms and host frameworks take a `(Request) => Promise<Response>` function. It lives in the same file as the shared runtime so both use one memo map.

```typescript
// src/lib/shared/infra/runtime.ts
import { Layer, ManagedRuntime } from "effect"
import { HttpRouter, HttpServer } from "effect/http"

export const memoMap = Layer.makeMemoMapUnsafe()

export const runtime = ManagedRuntime.make(AppLayer, { memoMap })

export const { handler, dispose } = HttpRouter.toWebHandler(
  Routes.pipe(Layer.provide(HttpServer.layerServices), Layer.provide(InfraLive)),
  { memoMap }
)
```

- `Routes` is the merged route layer above. `AppLayer` is the controller layers host code calls, plus `SessionVerifier`, with `InfraLive` already provided.
- The shared `memoMap` makes the handler and the runtime build each layer once, so they share one `SqlClient` pool and one set of provider clients.
- Both are built once per process at module scope, lazily on first use.
- Call `dispose` where the platform gives a shutdown hook. On platforms that freeze or kill instances without one, keep pools small and prefer a pooled connection endpoint.
- [Next.js](../../frameworks/nextjs/route-handlers.md) mounts `handler` from one catch-all route.

## Calling Services From Host Code

Code that is not an Effect (a Server Component, a server action, a framework hook, a legacy callback) is an in-process host call ([entrypoint kinds](../../../../core/controllers.md#entrypoint-kinds)). It runs a controller method on the shared `runtime`.

```typescript
// host edge
export const getUser = (id: UserId, actor: Actor) =>
  runtime.runPromise(
    UserController.use((controller) => controller.get({ id })).pipe(
      Effect.provideService(CurrentActor, actor)
    )
  )
```

- One runtime per process.
- Host code calls a controller and provides `CurrentActor` explicitly.
- `runtime.runPromise` rejects with the raw failure. An edge that must branch on a declared error handles it inside the effect or uses `runPromiseExit`; the Next.js [`runServer`](../../frameworks/nextjs/route-handlers.md#server-components) wrapper does the latter.
- This is the only place `run*` appears outside the entrypoint and tests.

## Outbound HTTP

A vendor or internal HTTP dependency is a provider service. Callers see a port and domain errors, never `HttpClient` types.

```typescript
export class Rates extends Context.Service<Rates, {
  latest(currency: string): Effect.Effect<Rate, RatesUnavailable>
}>()("app/billing/Rates") {
  static readonly layer = (options: { readonly baseUrl: string; readonly apiKey: Redacted.Redacted }) =>
    Layer.effect(Rates, Effect.gen(function*() {
      const client = (yield* HttpClient.HttpClient).pipe(
        HttpClient.mapRequest((request) => request.pipe(
          HttpClientRequest.prependUrl(options.baseUrl),
          HttpClientRequest.bearerToken(Redacted.value(options.apiKey)),
          HttpClientRequest.acceptJson
        )),
        HttpClient.filterStatusOk,
        HttpClient.retryTransient({ schedule: Schedule.exponential(100), times: 3 })
      )

      const latest = Effect.fn("Rates.latest")(function*(currency: string) {
        return yield* client.get(`/rates/${currency}`).pipe(
          Effect.flatMap(HttpClientResponse.schemaBodyJson(Rate)),
          Effect.timeout("5 seconds"),
          Effect.mapError(() => new RatesUnavailable())
        )
      })

      return Rates.of({ latest })
    })).pipe(Layer.provide(FetchHttpClient.layer))
}
```

- Decode every response with a `Schema`. An undecodable vendor response is a failure at this boundary, not a surprise three layers in.
- Retry, timeout, and base URL live in the provider layer, configured once. Retry only idempotent requests; give a non-idempotent call an idempotency key the vendor honors or do not retry it.
- Translate the failures the domain reacts to; let the rest die ([Error Handling](../../../../core/error-handling.md)).
- The layer constructor takes normalized options. It does not read configuration.
- Outbound requests carry the active trace context, so a provider call appears as a child span of the request that made it.

## Checklist

- [ ] One `Routes` layer merges the `HttpApi`, provider-managed routes, and health checks
- [ ] Provider-managed routes are added to the router, not modeled as endpoints
- [ ] CORS origins and cookie settings come from validated configuration
- [ ] The entrypoint is `Layer.launch(...).pipe(NodeRuntime.runMain)` with no custom signal handling
- [ ] Resources are acquired in layers with `acquireRelease`
- [ ] At most one `ManagedRuntime` per process, sharing its memo map with the web handler
- [ ] Host code calls controllers and provides `CurrentActor`
- [ ] Each outbound dependency is a provider service with schema-decoded responses, bounded retry, and a timeout

## Sources

- `node_modules/effect/AGENTS.md` and `node_modules/effect/ai-docs/` in the installed version
- [Effect documentation](https://effect.website)
