# Server Layer Testing

> Test each layer by providing its real layer with test layers for the boundary below it. Test the transport in memory through the generated client. Test persistence against a real database.

The layout is relative to the selected server app or package. In a monorepo, contract, capability, and adapter packages test their own public boundaries; deployable apps test composition and transport.

## Folder Structure

Tests live in `src/__tests__/` and mirror the source tree. Do not colocate tests with source.

```text
src/__tests__/lib/
  api.test.ts                                  # OpenAPI snapshot when the artifact is committed
  modules/<module>/
    http/<module>.handlers.test.ts             # full HTTP pipeline, in memory
    controllers/<module>.controller.test.ts
    use-cases/<action>.use-case.test.ts
    services/<module>.service.test.ts
    repositories/<module>.repository.test.ts   # real database
    shared/contracts/<module>.contract.test.ts
    shared/domain.test.ts
  shared/infra/config.test.ts
```

## What Effect Changes

- A service's type is its port. A test provides another layer for the same key.
- A test's dependency graph is a `Layer` expression, and a missing dependency is a compile error.
- `it.effect` runs each test with a `TestClock` and `TestConsole`. Time does not pass unless the test advances it.

## MUST Rules

- New or changed behavior starts with one failing test at the owning layer, then the minimum change to pass, then refactoring (red, green, refactor). Do not write all tests first and all code later.
- A bug fix starts with a failing regression test or fixture.
- Tests assert behavior through the service's public methods, not private helpers.
- Unit-level tests are deterministic and offline. External boundaries are test layers.
- Atomicity, constraints, RLS, and query semantics are proven only against the real database engine.
- Avoid call-count and call-order assertions unless ordering is the behavior under test.

## Required Test Matrix

| Layer | Required tests | Provide |
| --- | --- | --- |
| Contract | Representative valid and invalid payloads decode as expected; server-only fields are absent from `json` variants; encoding round-trips | Nothing; table-driven `Schema.decodeUnknownEffect` |
| Transport handler | Bad input yields a 400 problem; declared errors yield their tag and status; a defect yields an empty 500; gates reject and admit correctly | Real handlers and gate layers, in-memory services below, `HttpApiTest.groups` client |
| Controller | Capability authorization per actor; command mapping; exactly the contract's errors | Controller layer, test layers for its service/use case, explicit `CurrentActor` |
| Use case | Orchestration outcome; what is inside versus after the transaction; outbox intent written | Use-case layer, service test layers, pass-through `SqlClient` |
| Service | Domain rules and branching; absence and conflict behavior | Service layer, in-memory repository layers |
| Repository | Query filters and scoping; `Option` on absence; constraint translation; rollback and savepoints | Real database of the production engine |
| Configuration | Valid, missing, malformed, defaulted, and mode cases | `ConfigProvider.fromUnknown` |
| Analytics and logging | Typed event recorded; a failing destination does not fail the operation | Recording layers |

## Test Doubles Policy

- **Fake**: a working in-memory layer (`UserRepository.layerMemory`). The default.
- **Stub**: `Layer.succeed(Service, Service.of({...}))` with fixed results.
- **Partial mock**: `Layer.mock(Service)({ method })`. Unimplemented methods die if called, which doubles as a "not called" assertion.
- **Recorder**: a layer that appends to a test-visible array or `Ref`.

Prefer fakes, then stubs, then recorders. Keep a reusable fake beside the port as a static `layerMemory` so every test and the transport tests share one implementation.

## Service Test

```typescript
import { assert, layer } from "@effect/vitest"
import { Effect, Layer } from "effect"

const TestLayer = UserService.layer.pipe(Layer.provide(UserRepository.layerMemory))

layer(TestLayer)("UserService", (it) => {
  it.effect("rejects a duplicate email", () =>
    Effect.gen(function*() {
      const users = yield* UserService
      const input = { email: "a@acme.dev", name: "Ada", passwordHash: "hash" }
      yield* users.register(input)
      const error = yield* users.register(input).pipe(Effect.flip)
      assert.strictEqual(error._tag, "EmailAlreadyRegistered")
    }))
})
```

`layer(...)` builds the layer once for the block and shares it across tests. When tests must not share state, provide the layer per test with `Effect.provide(TestLayer)` inside `it.effect`. Use `Effect.flip` to assert on the error channel and `Effect.exit` to assert on a defect.

## Controller Test

```typescript
const TestLayer = UserController.layer.pipe(
  Layer.provide(Layer.mock(RegisterUser)({})),
  Layer.provide(Layer.mock(UserService)({}))
)

it.effect("forbids people from provisioning users", () =>
  Effect.gen(function*() {
    const controller = yield* UserController
    const error = yield* controller.create(input).pipe(
      Effect.provideService(CurrentActor, new Actor({ userId, kind: "user" })),
      Effect.flip
    )
    assert.strictEqual(error._tag, "Forbidden")
  }).pipe(Effect.provide(TestLayer)))
```

No HTTP types appear. Because `RegisterUser` is an empty mock, the test also proves the use case was not reached.

## Transport Test

`HttpApiTest.groups` builds the generated client wired directly to the handlers, using the same decoding, routing, middleware, and encoding as a real server.

```typescript
import { HttpClientRequest, HttpServer } from "effect/http"
import { HttpApiMiddleware, HttpApiTest } from "effect/http-api"

const HandlersTest = UsersHandlers.pipe(
  Layer.provide(UserController.layer),
  Layer.provide(RegisterUser.layer),
  Layer.provide(UserService.layer),
  Layer.provide([UserRepository.layerMemory, PasswordHasherTest, OrganizationServiceTest, SqlPassThrough]),
  Layer.provideMerge(Layer.mergeAll(AuthenticationLive, RateLimitLive)),
  Layer.provide([SessionVerifierTest, RateLimiterMemory]),
  Layer.provideMerge(HttpApiMiddleware.layerProblemDetails())
)

const asMachine = HttpApiMiddleware.layerClient(
  Authentication,
  ({ next, request }) => next(HttpClientRequest.bearerToken(request, "machine"))
)
const makeClient = HttpApiTest.groups(Api, ["users"])

layer(Layer.mergeAll(HandlersTest, HttpServer.layerServices))("users API", (it) => {
  it.effect("creates then fetches a user without leaking the password hash", () =>
    Effect.gen(function*() {
      const client = yield* makeClient
      const created = yield* client.users.create({ payload })
      const fetched = yield* client.users.getById({ params: { id: created.id } })
      assert.deepStrictEqual(fetched, created)
      assert.isFalse("passwordHash" in fetched)
    }).pipe(Effect.provide(asMachine)))
})
```

- Middleware layers are provided with `Layer.provideMerge` because the HTTP pipeline resolves them when routes are built.
- Cover the unauthenticated and wrong-credential cases by providing a different client-side middleware layer.
- Assert the raw wire format (status, `_tag`, empty 500 body) for at least one declared error and one defect per API, by calling the web handler with a `Request`. The typed client proves the contract; the raw call proves nothing internal leaks.
- Keep domain assertions out of transport tests.

## Use-Case Test

Provide service test layers and a `SqlClient` whose `withTransaction` runs the effect unchanged. Assert the outcome and the recorded outbox intent. Whether the writes are actually atomic is a repository-level, real-database test.

## Repository Test

- Run against the production database engine with migrations applied. Isolate each test with a schema, database, or rolled-back transaction per test.
- Assert scoping filters, `Option` on absence, translated constraint errors, and that an unknown `SqlError` is a defect.
- For atomicity: fail after the first write inside `sql.withTransaction` and assert no rows remain; fail inside a nested transaction and assert only the savepoint rolled back.
- For a Supabase atomic function or RLS policy, call the real API. A faked SDK proves nothing about grants, rollback, replay, or concurrency.
- When two implementations of one port ship, run the same behavioral suite against both.

## Time

```typescript
import { TestClock } from "effect/testing"

it.effect("expires the invitation after seven days", () =>
  Effect.gen(function*() {
    const invitation = yield* invitations.create(input)
    yield* TestClock.adjust("7 days")
    const error = yield* invitations.accept(invitation.id).pipe(Effect.flip)
    assert.strictEqual(error._tag, "InvitationExpired")
  }))
```

Application code reads time through `DateTime.now` or `Clock`, never `Date.now()`, so the test clock controls it. Use `it.live` only for tests that need real time or real I/O.

## Fixtures and Contract Tests

For unstable external boundaries (webhook and provider payloads, storage and auth adapters), keep fixtures: `golden`, `minimal`, and `invalid-*`. Decode them with the boundary's schema. Each bug fix adds or adjusts the fixture that would have caught it.

A wire contract is tested once, at its owner. Client and server tests do not maintain competing copies of its validation cases.

## Logging and Analytics

- A logging failure must not change business behavior. Do not assert on message strings; assert on annotations when a log is itself the requirement, using a recording logger.
- Provide a recording `ProductAnalytics` layer and assert the typed event.
- A failing analytics destination must not fail a committed operation or block other destinations.
- Outbox tests verify the domain write and the delivery intent commit or roll back together.

## Anti-Patterns

- Testing service rules only through transport tests
- Mocking a service with `vi.fn()` objects instead of providing a layer
- Calling `Effect.runPromise` inside a test instead of `it.effect`
- Faking the database to "prove" a transaction or constraint
- Sleeping in real time instead of advancing `TestClock`
- Asserting log message text
- Bulk test writing followed by bulk implementation

## Related Docs

- [Conventions](./conventions.md)
- [Controllers](./controllers.md)
- [Transaction](./transaction.md)
- [Error Handling](./error-handling.md)
- [Webhook Testing](./webhook/testing/README.md)
- [Client Testing](../../client/core/testing.md)
