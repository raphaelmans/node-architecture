# Server Runtime Documentation

Runtime documentation maps the Effect-native contracts in [`server/core/`](../core/README.md) onto a concrete platform.

## Dependency Direction

```text
contracts + kernel (browser-safe Schema and HttpApi definitions)
        ↑ implemented by
application services (controllers, use cases, services, repository ports)
        ↑ provided by
infrastructure layers (SQL client, HTTP server, provider services)
        ↑ merged by
the deployable's composition root
```

- Core defines roles in terms of `effect`. Platform packages (`@effect/platform-node`, `@effect/sql-pg`, vendor SDKs) appear only in infrastructure layers and the composition root.
- Runtime guides choose concrete layers. They do not redefine core contracts.
- A library integration is a layer for a port the application owns.
- A host framework owns its entrypoints and lifecycle. Application-owned capabilities enter through the mounted `HttpApi` or a controller call. Native authentication and plugin handlers follow the [provider-managed endpoint boundary](../core/controllers.md#provider-managed-endpoints).

Known runtime specialization (not an allowlist):

- [Node.js](./nodejs/README.md)

Effect also runs on Bun and other JavaScript runtimes through their platform packages. For one of those, keep everything in core and swap the platform layers, deriving specifics from repository evidence and current official resources. A non-JavaScript runtime is outside this branch.
