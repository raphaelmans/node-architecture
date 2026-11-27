# Webhook Testing Checklist

> Sign-off list for a webhook integration. Details: [Webhook Testing](./README.md) and [Vendor Simulator](./testing-vendor-simulator.md).

## Payloads

- [ ] An event `Schema` exists for each supported `type`, joined in one union
- [ ] Golden and minimal fixtures exist and decode for each supported type
- [ ] Invalid fixtures exist for likely breakages (missing id, wrong nested type) and fail to decode
- [ ] A fixture with extra vendor fields still decodes

## Verification

- [ ] Missing signature returns `401`
- [ ] Invalid signature returns `401`
- [ ] A stale timestamp is rejected where the provider signs one
- [ ] Verification runs before any decoding (an unsigned non-JSON body returns `401`, not `400`)
- [ ] The verifier's own test uses the real algorithm with a test secret

## Routing and Mapping

- [ ] Each supported type reaches its use case with the expected command
- [ ] An unsupported type returns `200` with `processed: false`
- [ ] An invalid payload for a supported type returns `400`
- [ ] The route provides an explicit machine actor; the controller requires it
- [ ] Tenancy is resolved from application data, not from the payload

## Idempotency and Ordering

- [ ] A repeated delivery changes state once and returns `processed: false`
- [ ] Concurrent duplicates are resolved by a database unique constraint, tested against a real database
- [ ] Required side effects are enqueued once, in the same transaction
- [ ] Out-of-order events produce the correct final state

## Responses and Observability

- [ ] Success body is `{ received, eventId, processed }` with status `200`
- [ ] A defect returns `500` with an empty body so the vendor retries
- [ ] Non-retryable domain outcomes return `200`, not `5xx`
- [ ] Logs and spans carry provider, event id, and event type
- [ ] No raw body, signature, or secret appears in logs

## Vendor Simulator

- [ ] Runs at least one happy-path and one failure-path scenario
- [ ] Delivers sequential and concurrent duplicates
- [ ] Emits only payloads that pass the application's schemas, signed for real
- [ ] Supports a run tag for correlation
- [ ] Is not part of the production composition root
