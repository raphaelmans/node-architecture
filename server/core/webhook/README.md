# Webhook Architecture

> Inbound webhooks from external providers: verify first, decode with `Schema`, enter application code through a controller, and make every delivery safe to repeat.

## Principles

- One `webhooks` module, one sub-folder per provider.
- Verify the signature against the **raw body** before decoding anything.
- Decode vendor payloads with `Schema`; model only the fields the application uses.
- Idempotency is an atomic database guard keyed on the provider's stable identifier.
- The provider controller maps an event to a command and calls one use case.
- The response tells the vendor whether to retry; nothing else.

Testing: [Webhook Testing](./testing/README.md).

## Transport Choice

A webhook is a [foreign-protocol route](../controllers.md#entrypoint-kinds): a provider's protocol, not an application-owned contract. The vendor defines the payload, headers, and retry behavior, and most signature schemes sign the exact request bytes.

| Situation | Transport |
| --- | --- |
| Signature covers the raw body (Stripe, GitHub, Svix-style) | A raw `HttpRouter` route mounted beside the `HttpApi` routes. Default |
| Authentication is a shared-secret header or bearer token and the body needs no byte-exact verification | An `HttpApiEndpoint` in a `webhooks` group with a verification middleware |

Do not add vendor webhooks to the generated first-party client or let the `HttpApi` decoder parse the body before verification. A raw route does not appear in the OpenAPI document; that is correct for an endpoint only the vendor calls.

## Folder Structure

```text
src/lib/modules/webhooks/
├─ stripe/
│  ├─ stripe.events.ts        # Schema per supported event + union
│  ├─ stripe.verifier.ts      # StripeVerifier service: signature check
│  ├─ stripe.controller.ts    # Event -> command -> one use case
│  └─ stripe.route.ts         # HttpRouter route
├─ <provider>/...
└─ webhooks.layer.ts          # Merges provider routes and their dependencies
```

Use cases and idempotent writes live in the domain module that owns the data (`modules/billing`), not in `webhooks`.

## Request Flow

```text
POST /webhooks/<provider>
  read raw body
  verify signature (provider verifier service)          -> 401 on failure
  decode base event { id, type }                        -> 400 on failure
  unsupported type                                      -> 200 processed:false
  decode the event's schema                             -> 400 on failure
  provider controller -> one use case (atomic, idempotent)
  200 { received, eventId, processed }
  defect                                                -> 500, vendor retries
```

## Route

```typescript
// modules/webhooks/stripe/stripe.route.ts
import { Effect, Option, Schema } from "effect"
import { HttpRouter, HttpServerRequest, HttpServerResponse } from "effect/http"
import { APP_ATTRIBUTES } from "@/shared/infra/observability"
import { CurrentActor } from "@/shared/kernel/actor"
import { BaseEvent, StripeEvent, supportedTypes } from "./stripe.events"
import { StripeVerifier } from "./stripe.verifier"
import { StripeWebhookController } from "./stripe.controller"

const parseBody = Schema.decodeUnknownEffect(Schema.fromJsonString(Schema.Unknown))
const decodeBase = Schema.decodeUnknownEffect(BaseEvent)
const decodeEvent = Schema.decodeUnknownEffect(StripeEvent)

export const StripeWebhookRoute = HttpRouter.use(Effect.fn(function*(router) {
  const verifier = yield* StripeVerifier
  const controller = yield* StripeWebhookController

  const receive = Effect.fn("StripeWebhook.receive")(function*(request: HttpServerRequest.HttpServerRequest) {
    const rawBody = yield* request.text
    if (!(yield* verifier.verify({ rawBody, signature: request.headers["stripe-signature"] }))) {
      yield* Effect.logWarning("webhook verification failed")
      return HttpServerResponse.empty({ status: 401 })
    }
    const body = yield* parseBody(rawBody).pipe(Effect.orElseSucceed(() => undefined)) // parsed once
    const base = yield* decodeBase(body).pipe(Effect.option)
    if (Option.isNone(base)) {
      return HttpServerResponse.empty({ status: 400 })
    }
    const { id: eventId, type } = base.value
    yield* Effect.annotateCurrentSpan({
      [APP_ATTRIBUTES.webhookEventId]: eventId,
      [APP_ATTRIBUTES.webhookEventType]: type
    })
    if (!supportedTypes.has(type)) {
      return yield* HttpServerResponse.json({ received: true, eventId, processed: false })
    }
    const event = yield* decodeEvent(body).pipe(Effect.option)
    if (Option.isNone(event)) {
      yield* Effect.logWarning("webhook payload invalid")
      return HttpServerResponse.empty({ status: 400 })
    }
    const { processed } = yield* controller.handle(event.value).pipe(
      Effect.provideService(CurrentActor, webhookActor("stripe"))
    )
    return yield* HttpServerResponse.json({ received: true, eventId, processed })
  }, Effect.orDie, Effect.annotateLogs({ [APP_ATTRIBUTES.webhookProvider]: "stripe" }))

  yield* router.add("POST", "/webhooks/stripe", receive)
}))
```

The verifier and controller are resolved once, when the layer is built. The body is parsed once, after verification, and both schemas decode the parsed value. The route decides status codes and, as the caller, provides the actor.

## Event Schemas

```typescript
// modules/webhooks/stripe/stripe.events.ts
export const BaseEvent = Schema.Struct({ id: Schema.String, type: Schema.String })

export const InvoicePaid = Schema.Struct({
  id: Schema.String,
  type: Schema.Literal("invoice.paid"),
  data: Schema.Struct({
    object: Schema.Struct({ id: Schema.String, customer: Schema.String, amount_paid: Schema.Int })
  })
})

export const StripeEvent = Schema.Union([InvoicePaid, SubscriptionUpdated])
export type StripeEvent = typeof StripeEvent.Type
export const supportedTypes = new Set<string>(["invoice.paid", "customer.subscription.updated"])
```

- Declare only the fields the application reads. Undeclared vendor fields are dropped on decode, so additive vendor changes do not break the endpoint.
- The union's `type` literal is the routing table. Adding an event is one schema, one union member, one `supportedTypes` entry, and one controller branch; the compiler flags a missing branch.
- These schemas are server-only. They are not wire contracts of the application and never go in `shared/contracts/`.

## Verifier

A provider verifier is a service with one method that returns whether the raw body matches the signature. Its layer receives the webhook secret as `Redacted` from the composition root ([Configuration](../configuration.md)).

- Use the provider's SDK or documented algorithm; compare in constant time; enforce the provider's timestamp tolerance to reject replays.
- Verification failure never reveals why. Log it at warning level without the body or signature.
- The route never skips verification by environment. Tests provide a test verifier layer instead.

## Controller

```typescript
// modules/webhooks/stripe/stripe.controller.ts
export class StripeWebhookController extends Context.Service<StripeWebhookController, {
  handle(event: StripeEvent): Effect.Effect<{ readonly processed: boolean }, never, CurrentActor>
}>()("app/webhooks/stripe/StripeWebhookController") {
  static readonly layer = Layer.effect(
    StripeWebhookController,
    Effect.gen(function*() {
      const recordInvoicePayment = yield* RecordInvoicePayment
      const syncSubscription = yield* SyncSubscription

      const handle = Effect.fn("StripeWebhookController.handle")(function*(event: StripeEvent) {
        switch (event.type) {
          case "invoice.paid":
            return yield* recordInvoicePayment.execute({
              providerInvoiceId: event.data.object.id,
              providerCustomerId: event.data.object.customer,
              amountPaid: event.data.object.amount_paid
            })
          case "customer.subscription.updated":
            return yield* syncSubscription.execute({
              providerSubscriptionId: event.data.object.id,
              status: event.data.object.status
            })
        }
      })

      return StripeWebhookController.of({ handle })
    })
  )
}
```

- The controller maps provider vocabulary to an application command. Nothing inward of it sees a vendor payload type.
- It always calls a use case, because webhook work is a write with an idempotency decision.
- The actor is an explicit machine actor for that provider, provided by the route ([Controllers](../controllers.md#other-callers)). A webhook has no user session.
- Tenancy comes from data the application already holds (the customer or account the provider id maps to), never from a tenant id in the payload.
- A domain failure the vendor cannot fix by retrying (unknown customer, obsolete event) is a normal result with `processed: false`, logged once. Only failures that a retry can fix should surface as `500`.

## Idempotency

Vendors retry and deliver concurrently. Enforce idempotency with one atomic database write keyed on the provider's stable identifier.

```typescript
const execute = Effect.fn("RecordInvoicePayment.execute")(
  function*(command: RecordInvoicePaymentCommand) {
    const payment = yield* payments.createFromInvoiceIfAbsent(command) // INSERT ... ON CONFLICT DO NOTHING RETURNING
    if (Option.isNone(payment)) {
      return { processed: false }
    }
    yield* outbox.enqueue(Receipt.for(payment.value))
    return { processed: true }
  },
  sql.withTransaction,
  Effect.catchTag("SqlError", Effect.die)
)
```

- The repository relies on a unique constraint such as `UNIQUE (provider_invoice_id)`. Never implement idempotency as a read followed by an insert; two deliveries can both pass the read.
- Prefer a natural key on the domain table. Add a `webhook_event (provider, event_id)` table with a unique constraint only when no domain row carries the key, or when a raw audit trail is required.
- Required side effects are outbox rows in the same transaction ([Async Jobs + Outbox](../async-jobs-outbox.md)).
- Events can arrive out of order. Guard state transitions with the provider's version or timestamp rather than assuming delivery order.

## Response Contract

| Outcome | Status | Body | Vendor behavior |
| --- | --- | --- | --- |
| Processed | 200 | `{ "received": true, "eventId", "processed": true }` | Stops |
| Duplicate, unsupported type, or non-retryable domain outcome | 200 | `{ ..., "processed": false }` | Stops |
| Signature missing or invalid | 401 | Empty | Depends on vendor |
| Body or supported event undecodable | 400 | Empty | Usually retries; alerts on drift |
| Defect (database down, bug) | 500 | Empty | Retries |

Respond within the vendor's timeout. If processing is slow, do the idempotent insert and enqueue the rest. There is no success envelope and no application error body: the vendor reads only the status.

## Observability

The HTTP server already creates a request span and logs the response status. Add:

- log annotation `APP_ATTRIBUTES.webhookProvider`, and span attributes `APP_ATTRIBUTES.webhookEventId` and `APP_ATTRIBUTES.webhookEventType`;
- one warning for verification failure and one for an invalid payload;
- one info line in the use case when a delivery is skipped as a duplicate, with the reason.

Never log the raw body, the signature header, or the secret. The constants are registered in [Observability](../observability.md#application-attribute-namespace).

## Mounting

Provide provider routes beside the API routes in the composition root:

```typescript
const RoutesLive = Layer.mergeAll(ApiLive, WebhooksLive)
```

Apply flood protection with the shared rate limiter keyed on the provider, at this route, not inside the use case ([Rate Limiting](../rate-limiting.md)).

## Adding a Provider

1. Create `modules/webhooks/<provider>/`.
2. Define event schemas, the union, and `supportedTypes`.
3. Implement the verifier service; add its secret to `ServerRuntimeConfig` as an explicit configuration mode.
4. Implement the controller: event to command, one use case per event type.
5. Implement idempotent use cases in the owning domain module, with unique constraints.
6. Add the route and merge it into `webhooks.layer.ts`.
7. Add fixtures and tests per [Webhook Testing](./testing/README.md).

## Deferred

Decide these per project when needed: storing raw events for audit, replay tooling for dead events, and outbound webhooks (which are outbox deliveries, not part of this module).

## Checklist

- [ ] Raw body is read once, verified before any decoding, and parsed once
- [ ] Verifier secret is `Redacted`, injected from configuration, never bypassed by environment
- [ ] Schemas declare only used fields; the event union routes by `type`
- [ ] Unsupported event types return `200` with `processed: false`
- [ ] Controller maps vendor events to commands and calls one use case per event
- [ ] Route provides an explicit machine actor; tenancy is resolved from application data
- [ ] Idempotency is one atomic write on a unique provider key
- [ ] Required side effects are outbox rows in the same transaction
- [ ] Out-of-order delivery is handled by guarded transitions
- [ ] Status codes follow the response contract; no secrets or bodies in logs
