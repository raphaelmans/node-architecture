# Backend Architecture Conventions

> Layer responsibilities, dependency wiring, and kernel rules for an Effect-native server.

On this branch Effect is the application runtime, not one adapter among several ([ADR 0010](../../docs/adr/0010-adopt-effect-as-the-application-runtime.md)). Every inward layer is an Effect service; contracts are `Schema`; composition is `Layer`. Examples target Effect 4.x. Resolve exact signatures from the installed version's bundled `node_modules/effect/AGENTS.md` and type declarations before writing code: several modules used here (`effect/http-api`, `effect/sql`, `effect/persistence`, `effect/workflow`, `effect/ai`) are marked unstable and may change in a minor release.

## Canonical Layer Chain

```text
transport handler -> controller
                        ├─> service -> repository / provider service
                        └─> use case -> service(s) -> repository / provider service(s)
```

| Layer | Effect form | Owns |
| --- | --- | --- |
| Transport handler | `HttpApiBuilder.group` (or an RPC, agent tool, workflow, cron adapter) | Wire decoding/encoding from the contract, transport gates, calling one controller method |
| Controller | `Context.Service` per module, one method per operation | Capability authorization against `CurrentActor`, contract-to-command mapping, choosing one service or use case |
| Use case | `Context.Service` with one `execute` | Coordinating more than one service or provider service, the transaction around that, outbox intent |
| Service | `Context.Service` per module | Single-domain rules and self-contained reads/writes, including the transaction around its own multi-statement write |
| Repository | `Context.Service` port plus a SQL (or other) layer | Data access, mapping rows to application records, translating known constraint failures |

A controller selects a use case only when the operation coordinates more than one service or provider service. Everything else goes to one service. See [Controllers](./controllers.md).

## What Effect Removes

These hand-built pieces from the non-Effect architecture do not exist here. Do not recreate them.

| Previously | Now |
| --- | --- |
| `make*` factories and a container | `Layer`; the deployable's composition root merges module layers |
| `I*` interfaces beside every class | The service's type parameter is the port; layers are implementations |
| `AppError` class hierarchy, `kind` mapping, error formatter | `Schema.TaggedError` in the typed error channel; defects for the unexpected |
| `TransactionManager`, `TransactionOptions`, `tx` parameters | `sql.withTransaction`; participation is fiber-local |
| `AppLogger` port and vendor adapter | `Effect.log*` with a `Logger` layer |
| Request-context `AsyncLocalStorage` | Fiber context: spans, log annotations, `CurrentActor` |
| Zod contracts plus hand-written route parsing | `Schema` contracts inside an `HttpApi` definition |
| Zod-to-OpenAPI build step | Derived from the `HttpApi` definition |
| tRPC router plus generated client | `HttpApiClient` derived from the same definition |

## Service Shape

Define a service by extending `Context.Service`. The second type parameter is the port. Attach implementations as static layers.

```typescript
// modules/user/services/user.service.ts
import { Context, Effect, Layer, Option } from "effect"
import { APP_ATTRIBUTES } from "@/shared/infra/observability"
import type { UserId } from "@/shared/kernel/ids"
import { EmailAlreadyRegistered, User, UserNotFound } from "../shared/contracts"
import { UserRepository } from "../repositories/user.repository"

export interface NewUser {
  readonly email: string
  readonly name: string
  readonly passwordHash: string
}

export class UserService extends Context.Service<UserService, {
  getById(id: UserId): Effect.Effect<User, UserNotFound>
  register(input: NewUser): Effect.Effect<User, EmailAlreadyRegistered>
}>()("app/user/UserService") {
  static readonly layer = Layer.effect(
    UserService,
    Effect.gen(function*() {
      const users = yield* UserRepository

      const getById = Effect.fn("UserService.getById")(function*(id: UserId) {
        const user = yield* users.findById(id)
        if (Option.isNone(user)) {
          return yield* new UserNotFound({ message: "User not found.", userId: id })
        }
        return user.value
      })

      const register = Effect.fn("UserService.register")(function*(input: NewUser) {
        const row = yield* User.insert.makeEffect({
          ...input,
          email: input.email.toLowerCase()
        }).pipe(Effect.orDie)
        const user = yield* users.insert(row)
        yield* Effect.logInfo("user registered").pipe(
          Effect.annotateLogs({ [APP_ATTRIBUTES.targetUserId]: user.id })
        )
        return user
      })

      return UserService.of({ getById, register })
    })
  )
}
```

Rules for every service:

- Resolve dependencies once, in the layer's `Effect.gen`, not inside each method. Method signatures then require nothing, or only request context such as `CurrentActor`.
- Write methods with `Effect.fn("Service.method")`. The name becomes the span name.
- The error channel lists only expected failures the caller can act on. Convert everything else to a defect with `Effect.orDie` at the point it stops being meaningful.
- Name the service key `app/<module>/<Service>`. Keys must be unique in the process.
- A layer that needs wiring only tests care about is exposed twice: `layerNoDeps` (requirements open) and `layer` (requirements provided).

## Request-Time Versus Build-Time Requirements

Effect tracks two kinds of requirement and they are satisfied differently.

- **Build-time**: services a layer yields while it is constructed. `Layer.provide` satisfies them.
- **Request-time**: services a method yields when it runs. Inside an `HttpApi` handler these must come from middleware, not from `Layer.provide`.

Only values that genuinely differ per request are request-time: `CurrentActor`, and nothing else by default. An adapter that must act with the caller's own credential (for example a user-scoped Supabase client) adds one more, provided by the same gate. If a handler's type shows `Request<"Requires", SomeService>`, a method resolved a service at call time; move that `yield*` into the layer.

## Repositories

The repository port lives in the module and speaks application records, not rows.

```typescript
// modules/user/repositories/user.repository.ts
import { Context, Effect, Layer, Option, Schema } from "effect"
import { SqlClient, SqlModel, SqlSchema } from "effect/sql"
import { EmailAlreadyRegistered, User } from "../shared/contracts"
import type { UserId } from "@/shared/kernel/ids"

export class UserRepository extends Context.Service<UserRepository, {
  findById(id: UserId): Effect.Effect<Option.Option<User>>
  findByEmail(email: string): Effect.Effect<Option.Option<User>>
  insert(row: typeof User.insert.Type): Effect.Effect<User, EmailAlreadyRegistered>
}>()("app/user/UserRepository") {
  static readonly layer = Layer.effect(
    UserRepository,
    Effect.gen(function*() {
      const sql = yield* SqlClient.SqlClient
      const repo = yield* SqlModel.makeRepository(User, {
        tableName: "users",
        spanPrefix: "UserRepository",
        idColumn: "id"
      })
      const byEmail = SqlSchema.findOneOption({
        Request: Schema.String,
        Result: User,
        execute: (email) => sql`SELECT * FROM users WHERE email = ${email}`
      })

      return UserRepository.of({
        findById: (id) =>
          repo.findById(id).pipe(
            Effect.asSome,
            Effect.catchTag("NoSuchElementError", () => Effect.succeedNone),
            Effect.orDie
          ),
        findByEmail: (email) => byEmail(email).pipe(Effect.orDie, Effect.withSpan("UserRepository.findByEmail")),
        insert: (row) =>
          repo.insert(row).pipe(
            Effect.catchReason("SqlError", "UniqueViolation", () =>
              Effect.fail(new EmailAlreadyRegistered({ message: "This email is already registered." }))),
            Effect.orDie
          )
      })
    })
  )
}
```

- Absence is `Option`, not `null` and not an error. The service or controller decides whether absence is a failure.
- Translate a known constraint failure into the domain error it means. Let every other `SqlError` and `SchemaError` die; they are defects, never client-visible.
- A repository never opens a transaction to compose with another repository. It joins whatever transaction is active. See [Transaction](./transaction.md).
- A non-SQL implementation (for example a Supabase data API) provides another layer for the same port. Its calls do not join `sql.withTransaction` ([Transaction](./transaction.md#how-it-works)).
- Each port also ships a `layerMemory` for tests, kept beside the port so it changes with it. See [Server Layer Testing](./testing-service-layer.md).

## Use Cases

```typescript
// modules/user/use-cases/register-user.use-case.ts
export interface RegisterUserCommand {
  readonly email: string
  readonly name: string
  readonly password: Redacted.Redacted
}

export class RegisterUser extends Context.Service<RegisterUser, {
  execute(command: RegisterUserCommand): Effect.Effect<User, EmailAlreadyRegistered>
}>()("app/user/RegisterUser") {
  static readonly layer = Layer.effect(
    RegisterUser,
    Effect.gen(function*() {
      const sql = yield* SqlClient.SqlClient
      const hasher = yield* PasswordHasher
      const users = yield* UserService
      const organizations = yield* OrganizationService

      const persist = Effect.fn("RegisterUser.persist")(
        function*(input: NewUser) {
          const user = yield* users.register(input)
          yield* organizations.createPersonal(user.id)
          return user
        },
        sql.withTransaction,
        Effect.catchTag("SqlError", Effect.die)
      )

      const execute = Effect.fn("RegisterUser.execute")(function*(command: RegisterUserCommand) {
        const passwordHash = yield* hasher.hash(command.password) // before the transaction opens
        return yield* persist({ email: command.email, name: command.name, passwordHash })
      })

      return RegisterUser.of({ execute })
    })
  )
}
```

A use case exists only when it coordinates more than one service or provider service. It never calls a repository directly. Transforms passed to `Effect.fn` after the generator wrap the whole body, so the transactional section is its own function: external calls and CPU-heavy work such as password hashing run before or after it, never inside ([Transaction](./transaction.md)).

## Composition

Each module exports one layer that provides its handlers with everything inward of them. The deployable's composition root merges module layers and supplies infrastructure once.

```typescript
// modules/user/user.layer.ts
export const UserModuleLive = UsersHandlers.pipe(
  Layer.provide(UserController.layer),
  Layer.provide(RegisterUser.layer),
  Layer.provide(UserService.layer),
  Layer.provide([UserRepository.layer, PasswordHasher.layer, OrganizationService.layer])
)
```

- Layers are memoized by reference: one `SqlClient` layer value provided at the root is one connection pool. Do not call a layer constructor twice for the same resource.
- Only the composition root reads configuration and chooses infrastructure layers. See [Configuration](./configuration.md).
- Session- or request-scoped values are never layers at the root. They are provided per request by middleware.
- A missing dependency is a compile error at the composition root, on the line that launches or builds the runtime.

## Kernel

The kernel is the small, stable, browser-safe set of definitions every module may import.

```text
shared/kernel/
├─ ids.ts          # Branded identifier schemas
├─ actor.ts        # Actor schema and the CurrentActor service key
├─ errors.ts       # Cross-module public errors: Unauthorized, Forbidden, RateLimited
├─ gates.ts        # Transport-gate middleware keys: Authentication, RateLimit
└─ pagination.ts   # Page request and Paginated response schemas
```

Kernel code follows the [Isomorphic Rules](./api-contracts-schema-first.md#isomorphic-rules) and contains no layers: `gates.ts` declares middleware keys, and their implementations are server infrastructure.

```typescript
// shared/kernel/actor.ts
export class Actor extends Schema.Class<Actor>("Actor")({
  userId: UserId,
  kind: Schema.Literals(["user", "machine"])
}) {}

export class CurrentActor extends Context.Service<CurrentActor, Actor>()("app/kernel/CurrentActor") {}
```

`CurrentActor` is a typed requirement, not ambient state: a method that needs the actor declares it in its requirement type, and the compiler refuses to run it until a transport gate or workflow activity provides one.

## Records, Contracts, Commands

| Type | Defined with | Lives in | Purpose |
| --- | --- | --- | --- |
| Application record | `Model.Class` | Module `shared/contracts/` | Provider-independent domain state; source of the variants below |
| Wire representation | `Model.json`, `jsonCreate`, `jsonUpdate` variants, or a plain `Schema` | Derived from the record | What crosses the network |
| Persistence representation | `Model` select/insert/update variants | Derived from the record | What the repository reads and writes |
| Server-only command | TypeScript interface or `Schema` | Beside its service/use case | Internal input whose shape differs from the wire payload |

One `Model.Class` declaration produces the persistence and wire variants, so a field such as `passwordHash` is excluded from the wire by declaration (`Model.FieldOnly(["select", "insert"])`), not by a mapper someone must remember to write. Use a separate plain `Schema` for a response that is a projection or aggregate rather than a record.

`Model.Class` is browser-safe and may sit in shared contracts. If a record must not be importable by the client at all, keep the record server-side and define an explicit wire `Schema` in contracts.

## Module Folder

```text
src/lib/modules/<module>/
├─ shared/contracts/         # Browser-safe: records, public errors, HttpApiGroup
│  ├─ <module>.model.ts
│  ├─ <module>.errors.ts
│  ├─ <module>.api.ts
│  └─ index.ts
├─ shared/domain.ts          # Optional pure domain functions
├─ controllers/<module>.controller.ts
├─ use-cases/<action>.use-case.ts     # Optional
├─ services/<module>.service.ts
├─ repositories/<module>.repository.ts
├─ http/<module>.handlers.ts          # HttpApiBuilder.group
├─ providers/                         # Optional vendor-backed services
└─ <module>.layer.ts                  # Module composition
```

Split a controller, service, or repository file when it stops being one cohesive responsibility, not on a schedule.

## Dependency Rules

- Dependencies point inward: handler → controller → use case → service → repository port.
- Contracts and the kernel import nothing from server layers.
- Only a module's `*.layer.ts` and the composition root import concrete infrastructure layers.
- A module reaches another module through that module's service, never its repository.
- No layer below the transport handler imports `effect/http` server modules or `effect/http-api` builders.
- Do not use `Effect.runPromise` or `Effect.runSync` inside application code. Effects run at the edge: the server layer, a `ManagedRuntime` in a host framework, or a test.

## Module Checklist

- [ ] Record defined once with `Model.Class`; server-only fields restricted with `Model.FieldOnly`
- [ ] Public errors are `Schema.TaggedError` with `httpApiStatus`, declared on each endpoint that can return them
- [ ] `HttpApiGroup` added to the root `HttpApi`
- [ ] Repository port returns `Option` for absence and translates known constraint failures
- [ ] Service methods use `Effect.fn`, resolve dependencies in the layer, expose only expected errors
- [ ] Use case added only when it coordinates more than one service or provider service
- [ ] A multi-statement write is wrapped once in `sql.withTransaction`, by the service or use case that owns the invariant
- [ ] Controller method per operation; requires at most `CurrentActor`
- [ ] Handlers call the controller and nothing else
- [ ] Module layer provides the whole inward graph; composition root compiles with no open requirements
- [ ] Tests per [Server Layer Testing](./testing-service-layer.md)
