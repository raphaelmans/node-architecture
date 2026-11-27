# Testing Slice

Use this slice for server test placement, behavioral tests by layer, test layers and doubles, in-memory transport tests, real database/provider boundaries, webhook fixtures and simulators, and transaction tests.

In a monorepo, each contract, capability, and adapter package owns tests for its public boundary. Deployable apps test composition and transport rather than duplicating package validation matrices.

## Mirror the Source Tree

Keep tests under a mirrored test tree relative to the selected app or package; do not colocate them with source. Test public methods, not private helpers. New or changed behavior starts with one failing test at the owning layer; a bug fix starts with a failing regression test or fixture.

## What Effect Changes

- A service's type is its port, so a test provides another layer for the same key. There are no interface-plus-class pairs to mock and no harness factory; a test's dependency graph is a layer expression and a missing dependency is a compile error.
- Tests run as effects through the Effect test integration for the test runner, with a controllable clock. Time does not pass unless the test advances it. Do not run effects manually inside a test.
- There is one contract and one transport definition, so there are no parity suites.

Resolve the test integration, test-layer helpers, in-memory API client, and clock APIs from the installed versions.

## Test by Layer

| Layer | Assert | Provide |
| --- | --- | --- |
| Contract | representative valid/invalid payloads; server-only fields absent from wire variants; round-trip encoding | nothing; table-driven decoding |
| Transport handler | undecodable input is rejected with the bad-request problem; declared errors yield their tag and status; a defect yields an empty server error; gates admit and reject | real handlers and gate layers, in-memory services below, the generated client wired in memory |
| Controller | capability authorization per actor; command mapping; exactly the contract's errors | controller layer, test layers for its service/use case, an explicit actor |
| Use case | orchestration outcome; what is inside versus after the transaction; outbox intent | use-case layer, service test layers, a pass-through SQL client |
| Service | domain rules, absence and conflict behavior | service layer, in-memory repository layers |
| Repository | scoping filters; optional result on absence; constraint translation; rollback and savepoints | a real database of the production engine |
| Configuration | valid, missing, malformed, defaulted, and mode cases | a test configuration provider |
| Analytics and logging | typed event recorded; a failing destination does not fail the operation | recording layers |

A wire contract is tested once, at its owner. Keep domain assertions out of transport tests. For at least one declared error and one defect per API, also assert the raw wire format by calling the web handler directly: the typed client proves the contract, the raw call proves nothing internal leaks.

## Test Doubles

Prefer, in order:

- Fake: a working in-memory layer kept beside the port and shared by all tests.
- Stub: a layer returning fixed results.
- Partial mock: a layer implementing only the methods a test expects; calling another one fails, which doubles as a not-called assertion.
- Recorder: a layer that stores calls or events for inspection.
- Simulator: a separate process emitting real provider-like callbacks, for end-to-end scenarios.

Avoid call-count and call-order assertions unless ordering is the behavior. Never double pure functions, schemas, or the constraint under test, and never replace a layer with ad hoc mock objects. Unit-level tests never reach live databases, queues, providers, analytics, or logging vendors.

Share one built layer across a block when state may be shared; provide it per test when tests must not share state. Assert on the error channel by flipping it and on defects through the exit. In transport tests, gate layers are merged into the handler graph because routes resolve them when built; cover unauthenticated and wrong-credential cases with a different client-side credential layer. When the OpenAPI artifact is committed, a snapshot test guards it.

## Transactions and Concurrency

- Service and use-case tests assert behavior, not atomicity; give a use case a SQL client whose transaction simply runs the effect.
- Atomicity, constraints, row-level policy, and query semantics are proven only against the real database engine with production migrations applied, isolated per test. Fail after the first write and assert nothing remains; fail in a nested transaction and assert only its savepoint rolled back.
- For a Supabase atomic function or row-level policy, call the real API through the real user and privileged paths; a faked SDK proves nothing about grants, rollback, replay, or concurrency.
- When two implementations of one port ship, run the same behavioral suite against both.
- Application code reads time through Effect's clock or date-time service, never the platform clock, so the test clock controls it. Use the live variant only for tests that need real time or I/O.

For Better Auth or Supabase Auth, real native handler/protocol tests complement gate tests through the in-memory API: missing, expired, and revoked sessions are unauthorized; a provider outage is a server error; simultaneous users never see each other's actor. Native auth responses do not follow the application's error format. Load the selected leaf for its matrix.

## Webhook Matrix

- Schema: golden and minimal fixtures decode with the route's own schema; invalid fixtures fail; undeclared vendor fields are ignored.
- Verifier: sign a fixture with a test secret and verify with the real algorithm, including a stale timestamp.
- Route, run in memory: unsigned requests are rejected before any decoding; a bad supported payload is a bad request; an unsupported type is acknowledged unprocessed; a defect is a server error.
- Controller: event-to-command mapping, one use case per event, the explicit machine actor the route provides, tenancy from application data.
- Use case: a duplicate returns unprocessed; outbox enqueued once; non-retryable outcomes are results, not failures.
- Repository: two concurrent attempts produce one row, against a real database. A sequential fake cannot establish that.
- Out-of-order events produce the correct final state.

Store fixtures by provider and event type, captured from real deliveries with personal data and secrets removed. Every bug fix adds the fixture that would have caught it; when a vendor changes a payload, update fixtures first. A vendor simulator builds payloads from the same fixtures, signs them for real, models duplicates, delays, concurrency, and reordering, carries a run tag, is asserted through outcomes, and is never part of the production composition root. Minimum scenarios: happy path, sequential and concurrent duplicates, an unsupported type, a tampered signature, and out-of-order events for one entity. When a vendor changes a payload, decide whether to support both shapes or migrate, and keep old fixtures that must still decode.

## Jobs and Telemetry

- Outbox: the job is enqueued with the expected key and not enqueued when the operation fails; against a real database, the domain write and the job commit or roll back together; two concurrent claims are disjoint; the dispatcher covers success, retry with backoff, a timed-out delivery, exhaustion, non-retryable failure, a wake before the poll interval, and duplicates, driven by the test clock.
- Logging: assert level and annotations through a recording logger only when a log is itself the requirement; never message text.
- Analytics: assert the typed event through a recording layer; a failing destination neither fails tracking nor stops other destinations.

## Review Checklist

- Each layer is tested through its real layer with test layers for the boundary below.
- The transport is tested in memory through the generated client, plus a raw wire assertion for a declared error and a defect.
- Repositories and atomic operations use a real database of the production engine.
- Doubles are layers, not ad hoc mock objects.
- Time is advanced through the test clock, never slept.
- Webhook verification, idempotency under concurrency, and ordering are proven.
- No unit test reaches live infrastructure.

## Official Implementation References

- [Effect documentation](https://effect.website)
- [Vitest guide](https://vitest.dev/guide/)

Vitest with Effect's test integration is the reference runner. Retrieve exact test APIs from installed-version documentation and type declarations.

## Derivation Sources

Derived from the server layer-testing standard, transaction testing, the webhook testing suite, and Better Auth verification guidance. Exact paths and fingerprints are maintained outside the portable skill package.
