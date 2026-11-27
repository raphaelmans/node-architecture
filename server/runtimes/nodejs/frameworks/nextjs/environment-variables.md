# Next.js Server Configuration

> Validate private build and server runtime inputs with `Config` at the lifecycle that consumes them.

Apply the [server configuration contract](../../../../core/configuration.md). The corresponding [client Next.js guide](../../../../../client/frameworks/reactjs/metaframeworks/nextjs/environment.md) owns browser build and runtime exposure.

No route, page, or action reads `process.env`. A separate environment-validation library is not needed on the server. If the client side of the deployable uses one for browser build variables, keep it there; do not make it a second source of truth for server values.

## Build and Runtime Separation

`PrivateBuildConfig` contains only private values consumed while Next.js builds: prerender or static-generation data access, code generation, or another build-executed integration whose value can change the artifact. Validate it with its own `Config` in the build-time code that consumes it.

`ServerRuntimeConfig` contains values consumed by the running server. `ServerRuntimeConfig.layer` sits at the bottom of the shared runtime's layer graph ([Route Handlers](./route-handlers.md#shared-runtime)).

- Next.js imports server modules during `next build`. The runtime graph must not be built at import time: `ManagedRuntime.make` and `toWebHandler` are lazy and build on first use, so a build without runtime secrets succeeds. Do not add a top-level `runtime.runPromise(...)` or any other import-time effect.
- Because the graph builds lazily, validate runtime configuration before traffic by building it at server start. Use the version-appropriate Next.js startup hook (instrumentation) to run a trivial effect on the runtime, so missing configuration fails the instance instead of the first request.
- A page that prerenders with application data runs the runtime during build. Its required values are then build inputs: classify them in `PrivateBuildConfig`, supply them to the build, and account for them in cache identity. Otherwise mark the route dynamic.
- One `Config` declaration may be composed into both lifecycle schemas. Build and runtime still receive their values independently.

## Publication and Deployment Side Effects

Credentials that only authorize source-map upload, artifact publication, or deployment are not cached build inputs. Model publication as a separate task that consumes the completed build output, runs even when the build is restored from cache, and receives its credentials without adding them to build cache identity. Retrieve the installed task runner's current documentation for the mechanism. If a value both changes generated output and authorizes publication, split it into two fields classified by consumer.

## Tests

In addition to the [core configuration tests](../../../../core/configuration.md#documentation-and-tests):

- Do not place server-secret placeholders in browser test setup.
- Verify a production build without runtime-only credentials.
- Verify that server start fails when a required runtime value is absent.

## Review Checklist

- [ ] Build and runtime fields are classified by actual consumption
- [ ] Runtime-only secrets are not required by `next build`
- [ ] No import-time effect builds the runtime graph
- [ ] Runtime configuration is validated at server start, not on first request
- [ ] Output-affecting build values influence build cache identity
- [ ] Publication credentials belong to a separate side-effect task

## Official References

- [Next.js: Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js: Instrumentation](https://nextjs.org/docs/app/guides/instrumentation)
- [Next.js Configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js)
