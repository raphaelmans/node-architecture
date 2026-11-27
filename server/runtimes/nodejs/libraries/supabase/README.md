# Supabase Integration

> Supabase services as thin Effect adapters: clients are infrastructure services, sessions become `CurrentActor` in the `Authentication` gate, and data-API repositories are alternative layers for module-owned ports.

Supabase is optional and each of its services is an independent choice. Hosting PostgreSQL on Supabase does not require its data API: [Effect SQL](../effect-sql/README.md) over the connection string is the default business-data path. Resolve installation, SDK calls, key names, and migration details from current version-applicable [Supabase docs](https://supabase.com/docs).

## Documents

| Document | Description |
| --- | --- |
| [Integration](./integration.md) | Client services, credentials, storage provider, composition |
| [Authentication](./auth.md) | Session-to-actor mapping, auth flows, callback routes, local provisioning |
| [Data Access](./data-access.md) | Data-API repositories, atomic database functions, row-level policy |

## Service Mapping

| Supabase service | Effect form | Owner of the rule |
| --- | --- | --- |
| Auth | Provider-managed flows plus the `Authentication` gate layer | [auth.md](./auth.md) |
| Storage | Provider service implementing an application `ObjectStorage` port | [integration.md](./integration.md#storage) |
| Database through the data API | Repository layer for a module-owned port | [data-access.md](./data-access.md) |
| Database through SQL | [Effect SQL](../effect-sql/README.md) | Core transaction contract |
| Realtime | Client-side transport; server authorizes what may be subscribed to | Client realtime docs |

## Principles

1. **Clients are services.** One `SupabaseClients` service is built from configuration at the composition root. No module constructs a client.
2. **The user-scoped client is the ordinary path.** The privileged secret-key client is a separately named service, used only by narrowly authorized server operations, and never a fallback when a user operation fails.
3. **Identity is verified, then minimal.** The gate verifies the session with the Auth server and provides a plain `Actor`. Supabase types stop at the adapter.
4. **Ports stay application-owned.** Services depend on repository and storage ports. Supabase is one layer for them.
5. **No fake transactions.** Separate data-API calls never share a transaction. Atomic multi-write operations are one database function ([ADR 0007](../../../../../docs/adr/0007-use-atomic-repository-operations-where-transactions-cannot-be-shared.md)).

## Configuration

Declare these in the deployable's `Config` schema ([Configuration](../../../../core/configuration.md)) as a configuration mode. Names below are the conventional external names.

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxx     # user-scoped clients
SUPABASE_SECRET_KEY=sb_secret_xxx               # privileged client only; Config.Redacted
DATABASE_URL=postgresql://...                   # only when Effect SQL or a migration tool connects directly
```

Browser-exposed values are owned by the client configuration docs. Older projects may still use anon and service-role key names; map them to the same two fields.
