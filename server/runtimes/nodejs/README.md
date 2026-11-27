# Node.js Runtime Documentation

Node.js mapping of the Effect-native [core](../../core/README.md). For local startup and origins, use [Node.js Local Development](../../../development/runtimes/nodejs/README.md).

```text
HTTP request
  -> NodeHttpServer (or a host framework's web handler)
  -> HttpApi routes: decode, transport gates
  -> handler -> controller -> use case OR service -> repository port

repository ports and provider services
  ↑ provided by Node.js infrastructure layers (SqlClient, HttpClient, vendor SDKs)
```

No Node.js layer may be imported by client code or by browser-safe shared contracts.

## Scaffolding

- [Node.js Scaffolding](./scaffolding.md) implements the core scaffolding contract for a Node.js repository.

## Libraries

- [Libraries Index](./libraries/README.md)
- [Effect Platform](./libraries/effect-platform/README.md): serving, process lifecycle, web handler, managed runtime, outbound HTTP
- [Effect SQL](./libraries/effect-sql/README.md): PostgreSQL client, migrations, repositories
- [Effect AI](./libraries/effect-ai/README.md): model gateway providers, toolkits, MCP
- [Effect Workflow](./libraries/effect-workflow/README.md): durable workflows and the cluster engine
- [Better Auth](./libraries/better-auth/README.md)
- [Supabase](./libraries/supabase/README.md)

## Hosts

- [Host Index](./frameworks/README.md)
- [Next.js](./frameworks/nextjs/README.md)

A standalone API needs no host framework: [Effect Platform](./libraries/effect-platform/README.md) serves it directly.

## Runtime Checklist

- Platform and vendor packages are imported only by infrastructure layers and the composition root.
- The composition root compiles with no open requirements.
- Configuration is materialized once, before the server listens.
- Every resource is acquired in a layer and released by its scope.
- Application code contains no `Effect.run*` call; effects run at the entrypoint, in the shared `ManagedRuntime`, or in tests.
- Public failures come only from errors declared on the contract.
