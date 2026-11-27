# Webhook Testing

> How to keep an inbound webhook integration correct while the vendor's delivery timing, retries, duplicates, and payload shape are outside our control.

This extends [Server Layer Testing](../../testing-service-layer.md). Tests run with `@effect/vitest`; nothing here needs the vendor's sandbox.

| Document | Covers |
| --- | --- |
| This page | Layers, fixtures, test doubles, vendor changes |
| [Vendor Simulator](./testing-vendor-simulator.md) | Internal sandbox for full-flow scenarios |
| [Testing Checklist](./testing-checklist.md) | Sign-off list |

## What Must Be Proven

- Unverifiable requests are rejected before any decoding.
- Each supported fixture decodes; malformed ones are rejected.
- Each event type reaches the right use case with the right command.
- Duplicate and concurrent deliveries change state once.
- Status codes follow the [response contract](../README.md#response-contract).

## Layers

| Layer | Asserts | Replace with test layers |
| --- | --- | --- |
| Schema | Golden and minimal fixtures decode; invalid fixtures fail; undeclared fields are ignored | Nothing |
| Controller | Event to command mapping; one use case call per event; requires the machine actor the route provides | Use cases (`Layer.mock` or a recording layer) |
| Use case | Duplicate returns `processed: false`; outbox enqueued once; non-retryable outcomes are results, not failures | Repositories and outbox (in-memory) |
| Repository | Unique constraint; two concurrent attempts produce one row | Nothing: real database of the production engine |
| Route | 401 before decoding; 400 on bad body; 200 `processed:false` for unsupported type; 500 on defect | Verifier and controller |
| End to end | Trigger to callback to final state, including duplicates and delays | [Vendor Simulator](./testing-vendor-simulator.md) |

Routing has no separate layer. The event union is the routing table, so the schema and controller tests cover it and the compiler enforces exhaustiveness.

## Route Test

Run the real route in memory. No port is opened.

```typescript
import { assert, it } from "@effect/vitest"
import { Effect, Layer } from "effect"
import { HttpRouter, HttpServer } from "effect/http"

const TestRoute = StripeWebhookRoute.pipe(
  Layer.provide(Layer.succeed(StripeVerifier, StripeVerifier.of({
    verify: ({ signature }) => Effect.succeed(signature === "good")
  }))),
  Layer.provide(Layer.succeed(StripeWebhookController, StripeWebhookController.of({
    handle: () => Effect.succeed({ processed: true })
  }))),
  Layer.provide(HttpServer.layerServices)
)

it.effect("rejects an unsigned request before decoding", () =>
  Effect.gen(function*() {
    const { handler, dispose } = HttpRouter.toWebHandler(TestRoute)
    yield* Effect.addFinalizer(() => Effect.promise(() => dispose()))
    const response = yield* Effect.promise(() =>
      handler(new Request("http://test/webhooks/stripe", { method: "POST", body: "not even json" }))
    )
    assert.strictEqual(response.status, 401)
  }))
```

The same harness posts fixtures to assert `200` bodies, `400` for an invalid supported event, and `500` when the controller layer dies.

## Fixtures

```text
tests/fixtures/webhooks/<provider>/<event.type>/
  golden.json                 # representative real payload
  minimal.json                # smallest payload that must decode
  invalid-<reason>.json       # intentional failures
```

- Every supported event type has a golden fixture. Every bug fix adds the fixture that would have caught it.
- Capture fixtures from real deliveries and remove personal data and secrets before committing.
- Keep ids and timestamps only when mapping depends on them. Keep formatting stable so diffs are readable.
- Schema tests decode fixtures with the same `Schema` the route uses. Do not write a second schema for tests.

## Test Doubles

A test double is a layer for the same service key. Choose the weakest one that proves the behavior.

| Double | In Effect | Use for |
| --- | --- | --- |
| Stub | `Layer.succeed(Service, Service.of({...}))` returning fixed values | Verifier, controller in route tests |
| Recording fake | A layer that stores calls in a `Ref` exposed through a test service | Asserting the command a controller sent |
| In-memory fake | A working implementation over a `Map` or `Ref` | Repositories and outbox in use-case tests |
| Partial mock | `Layer.mock(Service)({ ... })`; calling an unimplemented method raises an unimplemented error | A controller test that should touch one use case |
| Simulator | A separate process that emits real HTTP callbacks | End-to-end scenarios |

Rules:

- Never double the schema, the event union, or the idempotency constraint. Those are what the tests exist to exercise.
- Do not stub the signature algorithm in the verifier's own test; sign a fixture with a test secret and verify it for real, including a stale timestamp.
- Idempotency under concurrency is proven only against a real database.
- Control time with `TestClock`, not sleeps.

## Vendor Changes

1. Add a fixture of the new payload.
2. Decide: support both shapes, or migrate.
3. Update the schema and the mapping test.
4. Run the full fixture suite. Old fixtures that must keep working stay in it.

Because schemas declare only used fields, additive vendor changes need no action. A change to a used field fails the fixture suite, not production.

## Non-Goals

These tests do not validate the vendor's uptime or retry guarantees, and do not replace a staging environment with real vendor callbacks before launch.
