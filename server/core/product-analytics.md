# Product Analytics

> Record user and business behavior through one typed service, without coupling application code to analytics vendors.

## Boundary

Product analytics is not server logging.

| Server logs | Product analytics |
| --- | --- |
| Diagnose failures and runtime behavior | Understand user and business behavior |
| `Effect.log*` | `ProductAnalytics` service |
| Trace context, error causes | User id, organization id, typed event properties |
| Operational retention and access | Product, consent, and privacy retention |

`user_signed_up` and `checkout_completed` are product events. `Request completed` and `Database connection failed` are operational logs. Security- or compliance-relevant actions are a third concern: they go to a durable audit trail, not to logs or analytics.

## Typed Events

Events are a closed, schema-defined union. An unknown event name or a wrong property is a compile error at the producer.

```typescript
// shared/infra/analytics/product-events.ts
import { Schema } from "effect"

export const ProductEvent = Schema.Union([
  Schema.TaggedStruct("user_created", {
    userId: Schema.String,
    signupMethod: Schema.Literals(["email", "oauth"])
  }),
  Schema.TaggedStruct("checkout_completed", {
    userId: Schema.String,
    orderId: Schema.String,
    amount: Schema.Finite,
    currency: Schema.String
  })
])
export type ProductEvent = typeof ProductEvent.Type
```

- Event names are `snake_case`, past tense. Do not reuse a name with new semantics; add a new event or version it deliberately.
- Because the union is a schema, an event can be encoded into an outbox row and decoded by the dispatcher without a second definition.
- If a module owns many events, define them beside the module and compose the union here.

## Service

```typescript
// shared/infra/analytics/product-analytics.ts
import { Context, Effect, Layer, Schema } from "effect"

export class AnalyticsDeliveryFailed extends Schema.TaggedError<AnalyticsDeliveryFailed>()(
  "AnalyticsDeliveryFailed",
  { destination: Schema.String, cause: Schema.Defect() }
) {}

export interface AnalyticsDestination {
  readonly name: string
  send(event: ProductEvent): Effect.Effect<void, AnalyticsDeliveryFailed>
}

export class ProductAnalytics extends Context.Service<ProductAnalytics, {
  track(event: ProductEvent): Effect.Effect<void>
}>()("app/analytics/ProductAnalytics") {
  static readonly layerComposite = (destinations: ReadonlyArray<AnalyticsDestination>) =>
    Layer.succeed(ProductAnalytics, ProductAnalytics.of({
      track: Effect.fn("ProductAnalytics.track")(function*(event: ProductEvent) {
        yield* Effect.forEach(
          destinations,
          (destination) =>
            destination.send(event).pipe(
              Effect.catch((error) =>
                Effect.logWarning("Product analytics delivery failed", error).pipe(
                  Effect.annotateLogs({
                    "otel.event.name": "product_analytics.delivery_failed",
                    [APP_ATTRIBUTES.productEventName]: event._tag,
                    [APP_ATTRIBUTES.analyticsDestination]: destination.name
                  })
                ))
            ),
          { concurrency: "unbounded", discard: true }
        )
      })
    }))

  static readonly layerNoop = Layer.succeed(ProductAnalytics, ProductAnalytics.of({ track: () => Effect.void }))
}
```

- `track` cannot fail. A destination failure is logged once and never reaches the caller.
- Each destination is an adapter: it maps `ProductEvent` to the vendor payload and wraps the vendor SDK or HTTP call. Vendor types stay inside it. Apply timeout and retry policy inside the destination.
- Destinations run independently; one failing does not block the others.
- The composition root builds the destination list from configuration modes ([Configuration](./configuration.md#configuration-modes)). With no destination enabled, provide `layerNoop`.

## Where to Track

The use case or service that owns the business outcome tracks the event, after the outcome is certain. Controllers, handlers, and repositories do not track.

```typescript
const execute = Effect.fn("CompleteCheckout.execute")(function*(command: CompleteCheckoutCommand) {
  const order = yield* settle(command) // the transactional section; committed when it returns
  yield* analytics.track({
    _tag: "checkout_completed",
    userId: order.userId,
    orderId: order.id,
    amount: order.amount,
    currency: order.currency
  })
  return order
})
```

## Delivery Semantics

| Need | Mechanism |
| --- | --- |
| Best effort (default) | Call `track` after the transaction returns, as above. Loss on a crash or vendor outage is accepted. |
| Must not delay the response | Provide `layerBuffered` (below): `track` only offers to a bounded buffer owned by the layer. A full buffer drops the event and a crash loses what is buffered. |
| Must not be lost | Write the encoded event to the outbox inside the transaction; a dispatcher calls the destinations with retries ([Async Jobs + Outbox](./async-jobs-outbox.md)). |

```typescript
static readonly layerBuffered = (deliver: (event: ProductEvent) => Effect.Effect<void>) =>
  Layer.effect(ProductAnalytics, Effect.gen(function*() {
    const buffer = yield* Queue.dropping<ProductEvent>(1_000)
    yield* Queue.take(buffer).pipe(Effect.flatMap(deliver), Effect.forever, Effect.forkScoped)
    return ProductAnalytics.of({ track: (event) => Effect.asVoid(Queue.offer(buffer, event)) })
  }))
```

`deliver` is the composite fan-out. The consumer fiber is scoped to the layer and stops with the runtime. `sql.afterCommit` does not serve this need: `withTransaction` waits for its callbacks ([Event Patterns](./event-patterns.md#side-effect-procedures)).

Never call `track` inside a transaction body: it is an external call, and the event would describe a write that may still roll back.

For reliable delivery, give each event a stable id and pass it to destinations that support deduplication.

## Privacy and Data Rules

- Collect only fields needed for an explicit product question.
- Never send passwords, tokens, authorization headers, full request bodies, or provider secrets.
- Treat identifiers and properties according to the applicable consent and retention policy; honor opt-out before calling a destination.
- Vendor credentials are `Redacted` configuration read at the composition root.
- Do not route log records to analytics vendors or analytics events to the log backend.

## Testing

- Provide a recording layer and assert the typed event:

```typescript
export class TrackedEvents extends Context.Service<TrackedEvents, Array<ProductEvent>>()("test/TrackedEvents") {}

export const ProductAnalyticsTest = Layer.effect(ProductAnalytics, Effect.gen(function*() {
  const events = yield* TrackedEvents
  return ProductAnalytics.of({ track: (event) => Effect.sync(() => { events.push(event) }) })
})).pipe(Layer.provideMerge(Layer.sync(TrackedEvents, () => [])))
```

- Composite tests verify every destination receives the event and that one failing destination neither fails `track` nor stops the others.
- Outbox tests verify domain state and event intent commit or roll back together.
- Destination tests verify vendor payload mapping from fixtures, without live vendors.

## Checklist

- [ ] Events are a schema-defined tagged union; no free-form names or property bags
- [ ] Application code depends on `ProductAnalytics` only; vendor SDKs live in destinations
- [ ] `track` cannot fail and is never called inside a transaction
- [ ] Multiple destinations go through the composite layer
- [ ] Must-not-lose events use the outbox
- [ ] Consent, personal data, retention, and deletion requirements are defined
- [ ] Tests use the recording layer, not live vendors

## References

- [Observability](./observability.md)
- [Logging](./logging.md)
- [Event Patterns](./event-patterns.md)
- [Async Jobs + Outbox](./async-jobs-outbox.md)
