# Node.js Library Documentation

Library-level integrations for the Node.js runtime.

A library integration is a layer. It may depend on Node.js and a vendor SDK, but controllers, use cases, and services depend only on the port it provides. An integration must preserve the shared contracts, the typed-error policy, the controller boundary, and the transaction boundary defined in `server/core/`.

Application-owned capabilities use that flow. Provider-native authentication and plugin endpoints follow the core [provider-managed endpoint boundary](../../../core/controllers.md#provider-managed-endpoints) and keep their protocol.

| Guide | Role |
| --- | --- |
| [Effect Platform](./effect-platform/README.md) | HTTP server, process lifecycle, web handler, `ManagedRuntime`, outbound HTTP |
| [Effect SQL](./effect-sql/README.md) | PostgreSQL client, migrations, repository layers |
| [Effect AI](./effect-ai/README.md) | Model gateway providers, toolkits, MCP |
| [Effect Workflow](./effect-workflow/README.md) | Durable workflows and the cluster engine |
| [Better Auth](./better-auth/README.md) | Native auth routes, session-to-actor mapping, organization policy |
| [Supabase](./supabase/README.md) | Auth, storage, and data-API adapters |
| [Supabase Auth](./supabase/auth.md) | Session-to-actor mapping and auth flows |
| [Supabase Data Access](./supabase/data-access.md) | Data-API repositories and atomic database functions |
| [Supabase Integration](./supabase/integration.md) | Client services, storage provider, composition |

The first four are the default stack. Better Auth and Supabase are independent choices: load only what is selected. Database hosting, authentication, and business-data access need not use the same provider.

Effect provides RPC, OpenAPI, logging, SQL, model calls, and workflows directly ([what Effect removes](../../../core/conventions.md#what-effect-removes)). Drizzle may be kept as a repository layer under the conditions in [Effect SQL](./effect-sql/README.md#keeping-drizzle).
