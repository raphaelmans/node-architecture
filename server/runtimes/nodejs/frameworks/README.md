# Node.js Host Framework Documentation

A host framework is something other than Effect that owns the HTTP entrypoint or the process lifecycle. Effect serves the API by itself, so a host is needed only when the same deployable also renders a UI or the platform requires that framework's entrypoints.

| Host | Status | Guide | Scaffolding |
| --- | --- | --- | --- |
| None (standalone API) | Default | [Effect Platform](../libraries/effect-platform/README.md) | [Node.js Scaffolding](../scaffolding.md) |
| Next.js App Router | Documented specialization | [Next.js](./nextjs/README.md) | [Guide](./nextjs/scaffolding.md) |

A host does exactly two things with application code:

1. mounts the `HttpApi` web handler on one route; and
2. calls controllers through the shared `ManagedRuntime` from its own server-side code.

It never calls a use case, service, or repository directly, and it owns no business rule, vendor construction, or transaction.

Other frameworks (Express, Hono, NestJS) have no guide: the `HttpApi` replaces hand-written routes. An existing application on one of them migrates by mounting the web handler under a path prefix and moving routes into the `HttpApi` module by module; its remaining routes call controllers through the `ManagedRuntime` in the meantime. Derive the mounting code from the framework's current documentation.
