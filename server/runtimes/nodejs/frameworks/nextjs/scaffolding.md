# Next.js Server Scaffolding

This host specialization extends [Node.js scaffolding](../../scaffolding.md) for a Next.js deployable.

## Preflight

Detect the installed Next.js and Node.js versions, App or Pages Router, existing API route placement, config module format, runtime target, authentication integration, and tests. Retrieve version-applicable official Next.js documentation for every config, request-lifecycle, runtime, caching, or deployment decision.

The Effect application requires the Node.js runtime target. Do not mount it on an edge runtime unless every activated layer (database driver, provider SDKs) is verified to run there.

## Host Mapping

Create once per deployable, following [Route Handlers](./route-handlers.md):

```text
src/lib/shared/infra/runtime.ts        shared memo map, ManagedRuntime, web handler
src/lib/shared/infra/run-server.ts     requireActor and runServer for pages and actions
src/app/api/[[...path]]/route.ts       exports the web handler for each HTTP method
```

Adding a capability then touches no Next.js file: the endpoint is added to the `HttpApi` and its module layer is provided at the composition root.

Server Components and server actions call a controller through `runServer`; cron routes call one through the shared runtime with an explicit machine actor. They do not query repositories, orchestrate services, or enforce ownership, tenant, or domain policy.

Preserve an existing provider-managed auth mount and existing non-Effect routes. Give them precedence by path; do not route them through the catch-all.

Follow [Environment Configuration](./environment-variables.md), [Next Config Security](./next-config-security.md), and version-applicable caching guidance when those capabilities are activated.

## Verification

Test the capability with the in-memory `HttpApi` test from [core testing](../../../../core/testing-service-layer.md), not through Next.js. Then run typecheck and the real Next.js production build, start it, and call the new endpoint through the mounted route. Verify that the build does not require runtime-only secrets.
