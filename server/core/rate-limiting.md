# Rate Limiting

> A transport gate: declared on the contract as middleware, enforced before any controller runs, backed by a shared store.

## Boundary Rules

- Enforce limits in transport middleware, never in controllers, services, or repositories.
- The middleware key and its `RateLimited` error are part of the contract, so the 429 appears in OpenAPI and in the generated client's error type.
- Policies are named tiers, not inline numbers.
- Business quotas (plan limits, monthly usage) are domain rules owned by a service. They are not rate limiting.

## Tier Model

| Tier | For |
| --- | --- |
| `default` | Standard reads |
| `auth` | Sign-in, verification, password reset |
| `mutation` | Writes |
| `sensitive` | Abuse-prone operations: invitations, exports, outbound messages |

Quota values are deployment decisions kept in one table in server infrastructure.

## Identifier Strategy

Resolve the subject in this order:

1. The authenticated actor's id.
2. A trusted network identifier (a proxy-validated client address) for anonymous traffic.
3. A stable, abuse-resistant anonymous session identifier when the product has one.

Never key on a trace id or any per-request value. If no stable subject exists, use a documented coarse bucket or reject, according to the endpoint's risk. Trust forwarded-address headers only from the deployment's own proxy.

Order the gates so the limiter can see the actor where one exists. The middleware added last runs outermost, so `.middleware(RateLimit).middleware(Authentication)` on a group runs authentication first (verified on Effect 4.1). Unauthenticated endpoints fall back to the network identifier. With this order a request with bad credentials is rejected by authentication before the limiter counts it. Where credential guessing against authenticated endpoints is a concern, throttle failed authentication by network identifier inside the authentication gate or at the edge.

## Contract

```typescript
// shared/kernel/errors.ts
export class RateLimited extends Schema.TaggedError<RateLimited>()(
  "RateLimited",
  { message: Schema.String, retryAfterSeconds: Schema.Int },
  { httpApiStatus: 429 }
) {}

// shared/kernel/gates.ts
export class RateLimit extends HttpApiMiddleware.Service<RateLimit>()("app/http/RateLimit", {
  error: RateLimited
}) {}

export class RateLimitTier extends Context.Reference<"default" | "auth" | "mutation" | "sensitive">(
  "app/http/RateLimitTier",
  { defaultValue: () => "default" }
) {}
```

```json
{ "_tag": "RateLimited", "message": "Too many requests. Try again later.", "retryAfterSeconds": 42 }
```

An endpoint or group selects a non-default tier with `.annotate(RateLimitTier, "auth")`. An endpoint annotation wins over its group's. Clients back off using `retryAfterSeconds`.

## Enforcement

```typescript
// shared/infra/gates/rate-limit.ts
import { Context, Duration, Effect, Layer, Option } from "effect"
import { HttpServerRequest } from "effect/http"
import { RateLimiter } from "effect/persistence"

const Tiers = {
  default: { limit: 120, window: "1 minute" },
  auth: { limit: 10, window: "1 minute" },
  mutation: { limit: 30, window: "1 minute" },
  sensitive: { limit: 5, window: "10 minutes" }
} as const

export const RateLimitLive = Layer.effect(
  RateLimit,
  Effect.gen(function*() {
    const limiter = yield* RateLimiter.RateLimiter
    return Effect.fn(function*(httpEffect, { endpoint, group }) {
      const request = yield* HttpServerRequest.HttpServerRequest
      const actor = yield* Effect.serviceOption(CurrentActor)
      const tier = Context.getOrElse(
        endpoint.annotations,
        RateLimitTier,
        () => Context.get(group.annotations, RateLimitTier)
      )
      const subject = Option.match(actor, {
        onSome: (a) => `user:${a.userId}`,
        onNone: () => `ip:${Option.getOrElse(request.remoteAddress, () => "unknown")}`
      })
      const result = yield* limiter.consume({
        key: `${tier}:${group.identifier}.${endpoint.identifier}:${subject}`,
        ...Tiers[tier],
        onExceeded: "fail"
      }).pipe(
        Effect.catchReason(
          "RateLimiterError",
          "RateLimitExceeded",
          (reason) =>
            Effect.fail(new RateLimited({
              message: "Too many requests. Try again later.",
              retryAfterSeconds: Math.ceil(Duration.toSeconds(reason.retryAfter))
            })),
          Effect.die // store failure: fail closed
        )
      )
      yield* Effect.annotateCurrentSpan({
        [APP_ATTRIBUTES.rateLimitTier]: tier,
        [APP_ATTRIBUTES.rateLimitSubjectClass]: Option.isSome(actor) ? "user" : "ip",
        [APP_ATTRIBUTES.rateLimitRemaining]: result.remaining
      })
      return yield* httpEffect
    })
  })
)
```

- `RateLimiter` supports fixed-window and token-bucket algorithms. Pick per tier; token bucket suits bursty clients.
- Provide the limiter with a shared limiter store in production so limits hold across instances. `RateLimiter.layerStoreMemory` is for tests and single-instance development only.
- Scope the key to tier, operation, and subject. Use a coarser key (tier and subject only) when the limit is meant to be shared across operations.

## Failure Mode

Decide what a limiter-store outage does for each tier, and write the decision down beside the tier table:

- **Fail closed** (shown above): a store outage becomes a defect and the request fails with 500. Required for the `auth` and `sensitive` tiers.
- **Fail open**: catch the store-failure reason, log a warning, and continue. Acceptable for `default` reads when availability matters more than throttling.

## Telemetry

Record tier, subject class (`user` or `ip`, not the raw value), and remaining quota as span attributes. Log a rejection at warning level only when it is operationally interesting (for example on the `auth` tier); do not log every 429.

## Other Entrypoints

`HttpApi` middleware covers contract endpoints only. A foreign-protocol route or provider-managed endpoint applies its own limit beside its credential check ([Entrypoint Kinds](./controllers.md#entrypoint-kinds), [Webhooks](./webhook/README.md)).

## Checklist

- [ ] `RateLimit` middleware and `RateLimited` error declared in the kernel and applied on groups
- [ ] Tiers are named; quotas live in one table
- [ ] Sensitive endpoints annotate a stricter tier
- [ ] Subject is actor id, else a trusted network identifier; never a per-request value
- [ ] Production store is shared across instances
- [ ] Failure mode is chosen and documented
- [ ] Transport tests cover admit, reject with `retryAfterSeconds`, and the anonymous fallback
