# API Contracts: Schema-First

> One `HttpApi` definition, built from Effect `Schema`, is the contract. The server implementation, the typed client, and the OpenAPI document are all derived from it.

## Source of Truth

Application-owned request and response contracts are Effect `Schema` values composed into an `HttpApi` definition. Nothing about the wire is declared anywhere else.

- Define each record, payload, and public error once in an isomorphic shared module.
- Derive TypeScript types from the schema (`typeof User.Type`, `typeof User.json.Type`).
- The server implements the definition; the client is generated from it; OpenAPI is rendered from it.
- Never hand-maintain a second copy of a contract, a separate client type, or a separate OpenAPI schema.

[Provider-managed endpoints](./controllers.md#provider-managed-endpoints) keep the vendor's protocol and client. Do not model them in the `HttpApi`.

## Anatomy

```text
shared/kernel/                      ids, Actor, cross-module errors, pagination
modules/<module>/shared/contracts/
  <module>.model.ts                 records (Model.Class) and plain payload schemas
  <module>.errors.ts                public errors (Schema.TaggedError + httpApiStatus)
  <module>.api.ts                   HttpApiGroup: endpoints for the module
src/lib/api.ts                      root HttpApi: all groups + API-wide middleware
```

```typescript
// modules/user/shared/contracts/user.model.ts
import { Schema } from "effect"
import { Model } from "effect/schema"
import { UserId } from "@/shared/kernel/ids"

export class User extends Model.Class<User>("User")({
  id: Model.UuidV7Insert(UserId),
  email: Schema.String,
  name: Schema.NonEmptyString,
  passwordHash: Schema.String.pipe(Model.FieldOnly(["select", "insert"])),
  createdAt: Model.DateTimeInsert,
  updatedAt: Model.DateTimeUpdate
}) {}

export const CreateUserPayload = Schema.Struct({
  email: Schema.String,
  name: Schema.NonEmptyString,
  password: Schema.Redacted(Schema.String)
})
```

```typescript
// modules/user/shared/contracts/user.api.ts
import { HttpApiEndpoint, HttpApiGroup, HttpApiSchema } from "effect/http-api"
import { Forbidden } from "@/shared/kernel/errors"
import { UserId } from "@/shared/kernel/ids"
import { Page, Paginated } from "@/shared/kernel/pagination"
import { Authentication, RateLimit } from "@/shared/kernel/gates"
import { EmailAlreadyRegistered, UserNotFound } from "./user.errors"
import { CreateUserPayload, User } from "./user.model"

export class UsersApi extends HttpApiGroup.make("users")
  .add(
    HttpApiEndpoint.get("list", "/", {
      query: Page,
      success: Paginated(User.json)
    }),
    HttpApiEndpoint.get("getById", "/:id", {
      params: { id: UserId },
      success: User.json,
      error: UserNotFound
    }),
    HttpApiEndpoint.post("create", "/", {
      payload: CreateUserPayload,
      success: User.json.pipe(HttpApiSchema.status(201)),
      error: [EmailAlreadyRegistered, Forbidden]
    })
  )
  .middleware(RateLimit)
  .middleware(Authentication)
  .prefix("/users")
{}
```

```typescript
// src/lib/api.ts
import { HttpApi, HttpApiMiddleware, OpenApi } from "effect/http-api"
import { UsersApi } from "@/modules/user/shared/contracts"

export class Api extends HttpApi.make("app-api")
  .add(UsersApi)
  .middleware(HttpApiMiddleware.ProblemDetails)
  .annotateMerge(OpenApi.annotations({ title: "App API", version: "1.0.0" }))
{}
```

## What a Schema Carries

A schema has a decoded `Type` (what application code uses) and an `Encoded` form (what is on the wire). The contract owns the conversion, so no layer writes it by hand.

| Concern | Schema feature |
| --- | --- |
| Identifiers that cannot be mixed up | `Schema.String.pipe(Schema.brand("UserId"))` |
| Timestamps | `Model.DateTimeInsert` / `Schema.DateTimeUtc`: `DateTime` in code, ISO string on the wire |
| Secrets in payloads | `Schema.Redacted(Schema.String)`: never printed in logs |
| Server-only record fields | `Model.FieldOnly([...])` keeps them out of `json` variants |
| Create/update payloads | `Model.jsonCreate` / `jsonUpdate` omit generated ids and timestamps |
| Constraints | `Schema.check(...)` with built-in filters; they also appear in OpenAPI |
| Query/path strings to numbers | A decoding schema such as `Schema.FiniteFromString`; path params are coerced from strings automatically |

Model the wire deliberately. Use a record's `json` variant when the response is the record. Use a plain `Schema.Struct` for projections, aggregates, and payloads that are not a record.

## Isomorphic Rules

Files under `shared/contracts/` and `shared/kernel/` are imported by the browser. They may import:

- `effect` core modules, `effect/schema`, and the *definition* modules of `effect/http-api` (`HttpApi`, `HttpApiGroup`, `HttpApiEndpoint`, `HttpApiSchema`, `HttpApiMiddleware`, `HttpApiSecurity`, `HttpApiError`, `OpenApi`);
- other contracts and kernel modules.

They must not import:

- `effect/sql`, `@effect/sql-*`, `@effect/platform-node`, `effect/http` server modules, or `HttpApiBuilder`;
- services, repositories, controllers, layers, configuration, or secrets;
- React, a host framework, or browser globals.

Middleware is split for this reason: the **service key** (`Authentication`, with its security scheme and error) is contract; its **layer** is server code.

## Types Around a Contract

| Type | Location | Purpose |
| --- | --- | --- |
| Wire contract | `shared/contracts/` | Serialized data and public errors |
| Client feature model | `src/features/<feature>/types.ts` | Client-shaped model, only when it differs from the decoded contract type |
| Client form schema | `src/features/<feature>/schemas.ts` | UI-only fields composed from the contract's payload schema |

Records, their variants, and server-only commands are in [Conventions](./conventions.md#records-contracts-commands). Sharing is decided by the runtime boundary, not by how many modules use a type. A contract used by one feature and one module is still cross-runtime. In a monorepo, contracts cross package boundaries through a contract package; see [Monorepo Package Boundaries](../../monorepo/core/package-boundaries.md).

## Boundary Flow

```text
client form schema
  -> contract payload schema
  -> generated client encodes and sends
  -> server decodes with the same schema          (400 problem on failure)
  -> handler -> controller -> use case / service
  -> server encodes success or declared error with the same schema
  -> generated client decodes into typed success or typed error
```

Both sides decode because they guard different trust boundaries. Neither side writes parsing code.

## Other Transports

The `HttpApi` definition is the default and only required transport. If a second transport is added (for example `effect/rpc` for a streaming or worker-to-worker interface), it reuses the same schemas and calls the same controller. There is no parity test suite to maintain, because there is no second hand-written contract. Do not introduce tRPC or another schema system beside it.

## Evolving a Contract

- Adding an optional field or a new endpoint is compatible.
- Renaming or removing a field, changing an error tag, or tightening a constraint is breaking for deployed clients. Version the path prefix or add a new endpoint; keep the old one until clients migrate.
- A public HTTP API consumed by third parties commits the generated OpenAPI document and diffs it in review. See [OpenAPI Generation](./openapi-generation.md).

## Related

- [Error Handling](./error-handling.md)
- [API Response](./api-response.md)
- [Endpoint Naming](./endpoint-naming.md)
- [Client Schema Validation](../../client/core/validation-schema.md)
- [Client API Architecture](../../client/core/client-api-architecture.md)
