# Effect SQL

> PostgreSQL through `effect/sql` and `@effect/sql-pg`: one client layer, schema-decoded queries, file migrations, and repositories that implement module-owned ports.

Apply [core conventions](../../../../core/conventions.md#repositories) and [transactions](../../../../core/transaction.md) first. This guide owns the driver mapping only. `effect/sql` is marked unstable; resolve signatures from the installed version.

## Client Layer

One `SqlClient` layer value is one connection pool. Build it at the composition root from configuration and provide it once.

```typescript
// src/lib/shared/infra/sql.ts
import { PgClient } from "@effect/sql-pg"
import { Effect, Layer, String } from "effect"

export const SqlLive = Layer.unwrap(Effect.gen(function*() {
  const config = yield* ServerRuntimeConfig
  return PgClient.layer({
    url: config.databaseUrl,            // Redacted
    maxConnections: 10,
    idleTimeout: "30 seconds",
    transformQueryNames: String.camelToSnake,
    transformResultNames: String.snakeToCamel
  })
}))
```

- Repositories depend on `SqlClient.SqlClient` from `effect/sql`, not on `PgClient`. Reach for `PgClient` only for a PostgreSQL-specific feature such as `LISTEN`.
- The name transforms let records use `createdAt` while columns are `created_at`. Choose them once for the whole deployable. Table names written inside a `sql` template are not transformed; write them as they exist.
- Size the pool for the host. A serverless deployment uses a small pool and a pooled connection endpoint.
- The pool closes when the layer scope closes. No shutdown code is needed.

## Migrations

Migrations are files, each exporting an effect, named `<id>_<name>` and applied once in id order.

```typescript
// src/lib/shared/infra/migrations/0001_create_users.ts
import { Effect } from "effect"
import { SqlClient } from "effect/sql"

export default Effect.gen(function*() {
  const sql = yield* SqlClient.SqlClient
  yield* sql`
    CREATE TABLE users (
      id UUID PRIMARY KEY,
      email TEXT NOT NULL UNIQUE,
      name TEXT NOT NULL,
      password_hash TEXT NOT NULL,
      created_at TIMESTAMPTZ NOT NULL,
      updated_at TIMESTAMPTZ NOT NULL
    )
  `
})
```

```typescript
import { NodeServices } from "@effect/platform-node"
import { PgMigrator } from "@effect/sql-pg"
import { fileURLToPath } from "node:url"

export const MigratorLive = PgMigrator.layer({
  // src/lib/shared/infra/migrations/
  loader: PgMigrator.fromFileSystem(fileURLToPath(new URL("./migrations", import.meta.url))),
  table: "app_migrations"
}).pipe(Layer.provide(NodeServices.layer))
```

- Run migrations as a separate release step or job, not on every server start, when more than one instance can start at once. A single-instance service may provide `MigratorLive` beneath `SqlLive` so startup migrates first.
- A migration is forward-only and never edited after it ships. Fix forward with a new one.
- One migration history owns each schema object. If an auth provider or another tool generates part of the schema, decide which pipeline owns which tables and keep them separate ([Better Auth](../better-auth/README.md)).
- The record's `Model.Class` and the table must agree. Nothing derives the table from the model; a repository test against a real database is the guard.
- `Model.UuidV7Insert` (or `UuidV4Insert`, see [ID Generation](../../../../core/id-generation.md)) generates the id in the application on insert, so the column needs no default.

## Repositories

A repository is a module-owned port with a SQL layer. The full shape is in [core conventions](../../../../core/conventions.md#repositories). The driver-level tools:

| Need | Use |
| --- | --- |
| Insert, update, find by id, delete for one record | `SqlModel.makeRepository(Model, { tableName, idColumn, spanPrefix })` |
| A query returning many records | `SqlSchema.findAll({ Request, Result, execute })` |
| A query returning zero or one | `SqlSchema.findOneOption({ Request, Result, execute })` |
| A statement with no decoded result | The `sql` template directly |
| Batched lookups by key (N+1 avoidance) | `SqlResolver` |

```typescript
const page = SqlSchema.findAll({
  Request: Schema.Struct({ limit: Schema.Int, after: Schema.Option(Schema.String) }),
  Result: User,
  execute: ({ after, limit }) =>
    sql`SELECT * FROM users
        WHERE ${Option.match(after, { onNone: () => sql`TRUE`, onSome: (id) => sql`id > ${id}` })}
        ORDER BY id LIMIT ${limit}`
})
```

- Every interpolated value in a `sql` template is a bound parameter. Compose fragments with nested `sql` templates. Never build SQL by string concatenation, and never interpolate a client-supplied identifier; map a closed set of sort keys to columns in code.
- `Result` decodes rows into the application record. A row that does not fit is a `SchemaError`, which is a defect.
- Scope every read and guarded write to the owning organization or resource in the statement itself ([Tenancy](../../../../core/tenancy.md)).
- A SQL connection does not carry an end user's identity. If the database enforces row-level policy, inspect the role the pool connects as and test that path.

## Constraint Errors

Constraint translation is shown in [core conventions](../../../../core/conventions.md#repositories). The `SqlError` reason carries the violated `constraint` name. When a table has more than one unique constraint, match the exact name; do not map every uniqueness failure to the same business conflict.

## Transactions

`sql.withTransaction`, `sql.afterCommit`, and what joins a transaction are in [core](../../../../core/transaction.md). Driver notes:

- Set a non-default isolation level by providing `SqlClient.BeginTransaction` to the outermost transaction.
- An outbox or queue claim is one statement using `FOR UPDATE SKIP LOCKED`, so concurrent workers never hold the same row ([Async Jobs + Outbox](../../../../core/async-jobs-outbox.md#dispatcher)).

## Testing

What each layer's tests assert is in [Server Layer Testing](../../../../core/testing-service-layer.md#repository-test). PostgreSQL notes:

- Repository tests run against real PostgreSQL of the production major version: a disposable container or a per-run database, migrated by the same `MigratorLive`. Do not substitute SQLite or an in-memory emulator.
- Share one migrated database layer per test file with `layer(...)` from `@effect/vitest`, and isolate tests by truncating tables or by rolling back a wrapping transaction.

## Keeping Drizzle

Effect SQL is the default. A team may keep Drizzle when it has a large existing schema and migration history, relies on drizzle-kit's schema diffing, or uses a provider adapter that requires a Drizzle schema. In that case:

- Drizzle is one more repository layer for the same port. Services, use cases, and contracts do not change.
- Verify that the installed Drizzle version has an integration compatible with the installed Effect major before relying on it. Otherwise wrap its promises at the repository boundary with `Effect.tryPromise` and translate errors there.
- Drizzle statements do not go through `SqlClient`, so they never join `sql.withTransaction` ([Transactions](../../../../core/transaction.md)). One operation uses one query layer, never both.
- Keep one migration owner per schema object.

## Checklist

- [ ] One `SqlClient` layer built from `ServerRuntimeConfig`, provided once
- [ ] Repositories depend on `SqlClient.SqlClient` and return application records
- [ ] Values are bound parameters; identifiers come from closed sets
- [ ] Migrations are forward-only files with a single owner per schema object
- [ ] Known constraint reasons are translated; other SQL failures die
- [ ] Repository tests run against real PostgreSQL, migrated by the production migrator

## Sources

- `node_modules/effect/ai-docs/src/40_sql/` in the installed version
- `@effect/sql-pg` type declarations
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
