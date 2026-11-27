# Vendor Simulator

> An internal sandbox that behaves like the vendor: it accepts a trigger and sends real HTTP webhook callbacks to our endpoint, so full flows can be tested without the vendor.

Use "vendor simulator" for this component. It is not a stub: it runs as its own process or route group and exercises the real route, verifier, controller, use case, and database.

## What It Does

| Capability | Requirement |
| --- | --- |
| Accept a trigger | Start a named scenario for a test run: "pay invoice", "fail payment", "update subscription" |
| Emit callbacks | `POST /webhooks/<provider>` on the application under test, signed with the test secret the application is configured with |
| Model delivery behavior | Success, failure, delay, duplicate delivery of the same event id, concurrent duplicates, out-of-order events |
| Preserve correlation | Carry a run tag (in the vendor's metadata field or the event id) so the trigger and its callbacks can be found together |
| Report | List the events a run emitted and the status code each callback received |

## Contract Safety

- Build outgoing payloads from the same fixtures the schema tests use, or encode them through the application's event `Schema`. The simulator must never emit a payload the real schemas reject, except in scenarios that are explicitly about invalid payloads.
- Sign with the real algorithm. A simulator that skips signing hides verifier bugs.
- When the vendor changes a payload, update fixtures first; the simulator follows.

## Shape

The simulator is a small Effect HTTP application, deployed separately from production code or mounted only in test and preview environments.

```text
POST /simulator/runs            { scenario, runTag, targetUrl } -> { runId }
GET  /simulator/runs/:id        -> { status, events: [{ eventId, type, deliveredAt, responseStatus }] }
```

Scenarios are data: an ordered list of `{ fixture, overrides, delay, repeat, concurrent }`. Delays use `Effect.sleep` so tests can drive them with `TestClock` when the simulator runs in-process.

It must be impossible to reach in production: do not include its layer in the production composition root.

## Using It

1. Start the application with test configuration (test webhook secret, real database).
2. Start a run with a unique tag.
3. Wait for the run to finish, then assert on application state through the public API or the database: the expected rows exist once, the outbox holds one job per effect, and the callback statuses match the response contract.

Assert on outcomes, not on internal calls. Correlate failures by run tag and trace id.

## Minimum Scenarios

- Happy path for the most important event.
- The same event delivered twice sequentially: state changes once, second response has `processed: false`.
- The same event delivered concurrently: one row, no error.
- An unsupported event type: `200`, `processed: false`.
- A tampered signature: `401`, no state change.
- Two events for one entity delivered out of order: final state is correct.
