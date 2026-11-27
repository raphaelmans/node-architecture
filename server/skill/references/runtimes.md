# Runtimes Slice

For local startup and concurrent worktree origins, coordinate with installed `$development` using its Next.js or Node.js mapping as appropriate. A standalone server must consume the assigned port at its actual listener through generic bootstrap configuration. Development tooling supplies existing self-origin variables only when needed. Keep callback, cookie, and trusted-origin validation here; application source and schemas stay unaware of the proxy.

Use this slice for running the Effect application on Node.js: serving the API, process lifecycle, the web handler and shared runtime, Next.js as a host, outbound HTTP, uploads, caching, cron, and provider integration. Load the matching leaf for [Effect SQL](runtimes/effect-sql.md), [Effect AI](runtimes/effect-ai.md), [Effect Workflow](runtimes/effect-workflow.md), [Better Auth](runtimes/better-auth.md), or [Supabase](runtimes/supabase.md).

Runtime guidance chooses concrete layers; it never redefines core contracts. Resolve exact platform, HTTP, and host APIs from the installed versions; Effect's HTTP modules are marked unstable.

## Scaffolding

Load the server scaffolding slice first. Detect the Node.js version, TypeScript configuration (strict mode is required), module format, package manager, the installed `effect` and `@effect/*` versions (one release line), the host, authentication provider, persistence, and test infrastructure. Read the installed Effect version's bundled guide and type declarations before generating code.

In a workspace, also load `workspace`. Apply runtime behavior inside resolved app/capability/adapter packages and keep configuration with deployable apps.

Do not scaffold into a repository that cannot enable strict TypeScript. If the repository does not use Effect, stop and report (the core scaffolding rule). Once the user has approved adopting Effect, scaffold new modules beside the existing server code and bridge at the edge; never convert existing modules implicitly.

## Runtime Rule

```text
platform listener or host mount
  -> route layer: API routes + foreign-protocol routes + provider-managed routes + health checks
  -> transport gates
  -> handler -> controller -> service / use case -> repository / provider service
composition root: configuration -> infrastructure layers -> module layers -> entrypoint
```

- Platform and vendor packages are imported only by infrastructure layers and the composition root. No Node.js layer is imported by client code or browser-safe contracts.
- The composition root compiles with no open requirements.
- Configuration is materialized once, before the server accepts work.
- Every resource is acquired in a layer and released by its scope. That is the whole shutdown mechanism; do not register signal handlers or exit the process from application code.
- Application code runs no effect itself. Effects run at the entrypoint, in the one shared runtime used by host code, and in tests.
- Public failures come only from errors declared on the contract.

## Serving

- One route layer merges every route source. The API is one source; foreign-protocol routes (webhook, scheduler trigger, MCP, UI stream), provider-managed routes, and health checks are others, added to the router directly. Provider-managed routes are never modeled as endpoints or passed through a controller. Do not read a request body before handing the request to a provider handler that needs it.
- Standalone: launch the full layer graph from the platform's main runner. It handles termination signals by interrupting the program, which closes the layer scope: the server stops accepting connections, in-flight work finishes or is interrupted, and pools and exporters release in reverse order.
- A worker or job runner is the same shape: a layer of scoped background fibers launched the same way.
- Serverless and host frameworks take a web-standard request handler built once per process from the same route layer, in the same file and with the same layer memo map as the shared runtime. Dispose it where the platform offers a shutdown hook; where instances are frozen or killed without one, keep pools small and prefer a pooled connection endpoint.
- CORS origins and cookie settings come from validated configuration. Security headers the host does not already set are added once at the route layer.
- Effect also runs on other JavaScript runtimes through their platform packages: keep everything inward and swap the platform layers. A non-JavaScript runtime is outside this skill.

## Calling Application Code From Host Code

Code that is not an effect (a server-rendered component, a server action, a framework or provider hook, a legacy callback) is an in-process host call: it runs a controller method on one shared runtime per process. The Effect Platform mapping owns the shared runtime file (`src/lib/shared/infra/runtime.ts`: memo map, runtime, and the web handler built with the same memo map), so both use one database pool. The runtime's application layer is the controllers host code calls plus the session verifier, over the deployable's infrastructure layer defined in the composition root (`src/lib/server.ts`). Both are built lazily on first use. Host code provides the current actor explicitly. The promise run form rejects with the raw failure; an edge that must branch on a declared error handles it inside the effect or uses the exit-returning form.

A host does exactly two things with application code: it mounts the web handler on one route, and it calls controllers through the shared runtime. It never calls a use case, service, or repository, and owns no business rule, vendor construction, or transaction.

## Outbound HTTP

A vendor or internal HTTP dependency is a provider service. Callers see a port and domain errors, never HTTP client types.

- Decode every response with a schema; an undecodable vendor response fails at this boundary.
- Base URL, timeout, and retry live in the provider layer, configured once from normalized options. Retry only idempotent requests, or use an idempotency key the vendor honors.
- Translate the failures the domain reacts to; let the rest become defects.
- Outbound requests carry the active trace context.

## Next.js as a Host

Next.js renders the UI and owns the request lifecycle. The Effect application lives in the server library tree and does not import Next.js.

- One catch-all route mounts the API web handler. There are no per-endpoint route files, envelope helpers, or error handlers for application capabilities. Adding a capability touches no Next.js file. The API's paths include the mount prefix, set once so served paths, the generated client, and the OpenAPI document agree.
- Provider-managed mounts and existing non-Effect routes are more specific routes and take precedence; keep their protocol.
- Server-rendered components read through a controller on the shared runtime; they do not fetch their own API over HTTP. Pages and actions call it through `runServer` (`src/lib/shared/infra/run-server.ts`), which resolves the actor with the same session verifier as the authentication gate (`requireActor`, wrapped in React `cache` so one render verifies once, redirecting to sign-in when absent), provides the current actor, runs with `runPromiseExit`, and rejects with the client's `AppError` through `toAppError`. Pages branch on the rejected error's tag for not-found or redirect; everything else reaches the error boundary. A layout or proxy check does not replace it. The runtime and `runServer` files are server-only modules.
- Decoded contract values contain non-serializable classes. Map to plain props before crossing to client components.
- A server action is a public entrypoint: decode its arguments with the contract's payload schema, let `runServer` resolve the actor on every call, and return expected failures as a plain tagged result (`{ ok: false, _tag, message }`). Prefer the generated client and the mounted API for client-initiated mutations; use an action when a form post or cookie mutation requires it.
- Scheduled triggers are foreign-protocol routes in dedicated host files outside the public contract: authenticate the scheduler, provide an explicit machine actor, and make one controller call on the raw shared runtime (not `runServer`; there is no session) that runs one bounded, repeat-safe drain.
- The application requires the Node.js runtime target unless every activated layer is verified on another.
- In development, avoid leaking pools across hot reloads (keep the runtime on a global slot if the repository already does so for pooled clients).
- Host files read no environment and create or pass no request, trace, or span identifiers.

### Next.js Configuration

Follow the foundations configuration boundary. Application environment access exists only inside the configuration provider.

- Next.js imports server modules during the build. The runtime graph must be built lazily, never at import time, so a build without runtime secrets succeeds.
- Because the graph builds lazily, validate runtime configuration at server start through the version-appropriate startup hook, so missing configuration fails the instance rather than the first request.
- A page that prerenders with application data runs the runtime during build; its required values are then build inputs to classify, supply, and account for in cache identity. Otherwise mark the route dynamic.
- A separate environment-validation library is not needed on the server; if the client side uses one for browser build variables, keep it there.
- The framework configuration file runs outside the layer graph. Read the few values it needs there and keep them consistent with the configuration boundary.
- Publication and deployment credentials belong to a separate side-effect task that consumes the build output.

### Next.js Caching, Metadata, and Uploads

- Framework cache functions are host APIs called only from host code. Controllers, services, and use cases never import them.
- Declare which cache model the application uses and resolve its APIs from the installed version. A cached function reads through a controller; never cache an actor-dependent result under a tag shared across actors.
- The host code that triggers a mutation invalidates affected tags or paths after the controller call succeeds. A mutation arriving through the mounted API does not pass through host code; route it through an action or a small secured invalidation route rather than importing the cache API into a handler layer. Invalidation failure never fails the mutation.
- Metadata reads go through a controller with the same actor resolution as the page and must not reveal a resource the page would hide. Build canonical and sitemap origins from validated configuration.
- Multipart payloads are declared in the contract and sent by the generated client; size and part-count limits are transport configuration set once for the API. Hosts impose body limits ahead of the application; for files that can exceed them, a controller issues a signed upload URL instead of proxying bytes. A server action receiving form data decodes it with the payload schema (or a form schema composed from it) before calling the controller.
- Security headers for pages and the mounted API are set once in the framework configuration; the route layer adds only what the host does not, such as CORS.
- Do not add framework response caching to the API mount.

## Providers

- **Authentication.** Better Auth and Supabase Auth are independent choices. Each mounts its native routes beside the API. The core authentication gate maps a verified session to the current actor through the session verifier the provider supplies; Supabase keeps its own gate layer because it also provides the access token. Load the selected leaf.
- **Persistence.** Effect SQL over a direct connection is the default. A Supabase data-API repository is an alternative layer for the same port. Database hosting, authentication, and business-data access need not use the same provider.
- **Storage.** A provider service behind an application port, with application-built paths and a deliberately chosen client.
- **AI and workflows.** Provider and engine layers are chosen at the composition root; load the matching leaves.

A library integration is a layer for a port the application owns. It must preserve the shared contracts, the typed-error policy, the controller boundary, and the transaction boundary.

## Migrating From Another HTTP Framework

Guidance for Express, Hono, NestJS, tRPC, and a separate OpenAPI adapter no longer exists on this stack because the API definition does their job. An existing application migrates by mounting the web handler under a path prefix and moving routes into the API module by module; its remaining routes call controllers through the shared runtime in the meantime. Derive mounting code from the framework's current documentation.

## Runtime and Deployment Checks

1. Typecheck. A missing layer, undeclared error, or unimplemented endpoint fails here.
2. Run focused tests: service, use case, controller, the in-memory API test, and repository tests against a real database when persistence changed.
3. Run touched-file lint and format checks.
4. Run the production build and start the deployable with its real commands. Confirm it fails fast on missing configuration, that a build does not require runtime-only secrets, and that the new endpoint is served through the real mount. Under Next.js, keep server-secret placeholders out of browser test setup.

## Review Checklist

- One route layer merges the API, provider-managed routes, and health checks.
- Provider-managed routes are mounted, not modeled as endpoints.
- The entrypoint launches the layer graph with no custom signal handling.
- At most one shared runtime per process, sharing memoization with the web handler.
- Host code calls controllers and provides the actor, pages and actions through `runServer`; it imports no service, repository, SQL client, or vendor SDK and reads no environment.
- Each outbound dependency is a provider service with decoded responses, bounded retry, and a timeout.
- Runtime configuration is validated at start, not on first request, and builds do not require runtime secrets.
- Values crossing to client components are plain and serializable.

## Official Implementation References

- [Effect documentation](https://effect.website)
- [Next.js Route Handlers](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Next.js Instrumentation](https://nextjs.org/docs/app/guides/instrumentation)
- [Next.js Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)

Detect installed versions and resolve file conventions, runtime targets, caching behavior, and Effect platform APIs from matching documentation and type declarations.

## Derivation Sources

Derived from the runtime indexes, Node.js scaffolding, Effect platform, host-framework, and Next.js server guides, with the core configuration and controller boundaries. Exact paths and fingerprints are maintained outside the portable skill package.
