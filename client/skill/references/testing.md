# Testing Slice

Use this slice for client test layout, behavioral unit tests, test doubles, feature API/query adapter tests, telemetry tests, composition-root tests, and Vitest configuration.

## Contents

- [Mirror layout](#mirror-layout)
- [Behavioral style](#behavioral-style)
- [Test by boundary](#test-by-boundary)
- [Factories and telemetry](#factories-and-telemetry)
- [Vitest baseline](#vitest-baseline)
- [Review checklist](#review-checklist)

## Mirror Layout

Within each client app/package, keep every test under its `src/__tests__/` and mirror the source path exactly. The example below is the single-project mapping:

```text
src/
  features/profile/api.ts
  features/profile/hooks.ts
  common/logging/adapters/debug.ts
  lib/modules/profile/shared/contracts/profile.model.ts
  __tests__/
    features/profile/api.test.ts
    features/profile/hooks.test.ts
    common/logging/adapters/debug.test.ts
    lib/modules/profile/shared/contracts/profile.contract.test.ts
```

Never colocate `*.test.*` beside source files. The mapping is mechanical: `src/<path>/<file>.ts` -> `src/__tests__/<path>/<file>.test.ts`, including `sync.test.ts`, `machines/<machine>.guards.test.ts` / `.actions.test.ts`, and `common/runtime/browser.test.ts` when those sources exist. In a monorepo each package owns and verifies its own tests.

## Behavioral Style

Use Arrange, Act, Assert with one observable behavior and one act per test. Name tests as subject, condition, and outcome, with `describe` per module or function and `it` per behavior; use explicit value assertions rather than snapshots for logic. Prefer vertical red-green-refactor cycles rather than writing all tests and then all implementation.

Test public interfaces and returned behavior. Do not target private methods or assert internal call order unless ordering is itself the behavior.

Use doubles consistently:

- Fake: working in-memory interface implementation; preferred for feature boundaries.
- Stub: fixed success/failure response.
- Spy: records calls when arguments/count are the behavior.
- Mock: strict expectations only when sequence is meaningful.

Never mock pure domain/helpers, schemas, the generated client, or standard-library behavior.

## Test by Boundary

- Shared contract: decode and encode representative valid/invalid wire payloads; assert server-only fields are absent from serialized responses, branded id/date/literal/nullability edges, and that each public error decodes from its tagged wire form. Test the schema matrix once, beside the contract.
- `domain.ts` and `helpers.ts`: pure table-driven cases without mocks or framework runtime.
- `api.ts`: build the feature API over the real generated client and runner and replace only the platform fetch beneath it (through the HTTP client's fetch service), so the real contract encodes the request and decodes the response; respond with wire JSON exactly as the server sends it. One shared helper, `makeTestApi(respond, report?)` in `src/__tests__/support/test-api.ts`, is the only stub-fetch runtime wiring; it returns the runner and the reported errors. Assert the request (method, URL, body) when argument mapping is the behavior, model mapping, `AppError` classification for a declared error, an undecodable body, a server defect, and a network failure, and that only non-declared failures are reported.
- `hooks.ts`: replace the feature API (through `api.runtime.ts`) with a fake of the `<Feature>Api` type that rejects with `AppError` instances for error paths, use a fresh server-state cache client, and assert keys, invalidation, status, optimistic rollback, and success analytics when owned (once after success, never after failure). Hook tests import no Effect module and assert no network calls.
- business component: mock feature hooks, not transport.
- presentation component: render with props/form fixtures only.
- realtime adapter: fake provider channel/client and test validation, status mapping, and idempotent teardown.
- realtime hook: fake the feature realtime API, verify subscription lifecycle and cache reconciliation.

Do not repeat a shared contract's full validation matrix in API tests; they exercise the contract end to end with representative cases only. Server-side in-memory API test utilities belong to the server; client tests stub the network.

## Factories and Telemetry

Call production factories with test adapters:

```ts
const logger = createAppLogger({ sinks: [logSinkSpy], context: fixedContext });
const analytics = createProductAnalytics({
  adapters: [analyticsSpy],
  consent: allowAllConsent,
  logger,
});
const { runApi } = makeTestApi(respond, (error) =>
  logger.error(toApiFailureRecord(error), "API request failed"),
);
const userApi = makeUserApi(runApi);
```

Verify stable browser instances, isolated request-scoped context, provider construction behind factories, and consumers receiving specific ports. Ensure telemetry adapters cannot reject or change the business result.

## Vitest Baseline

Vitest is the unit runner. Expose `test:unit` (single run) and `test:unit:watch` scripts; resolve their exact commands from the installed Vitest and package-manager versions. Keep cross-suite setup in `src/test/vitest.setup.ts` (framework cleanup, harmless test-only defaults, shared polyfills; no business logic) and framework shims under `src/test/shims/`. New and modified modules have tests before merge.

Use the installed runner's supported configuration module format and path-alias integration. Configure shared setup, mock restoration/isolation, and discovery restricted to the mirrored `src/__tests__/` tree.

For Next.js/React, select compatible framework testing integration, component utilities, and browser simulation from the installed versions and their current primary docs. Keep Node as the safe default and opt component/hook tests into a browser-like environment or separate projects. If runner compatibility requires a server-only marker shim, retain an independent build/import-boundary check so the shim cannot conceal a leaked server import.

Provide harmless fake env values only to tests whose import graph validates them. Never load production secrets or real infrastructure.

## Review Checklist

- Test path mirrors source path mechanically.
- Each test has one behavior and one act.
- API tests stub the network beneath the real generated client through the one `makeTestApi` helper, not the client itself.
- Hook tests replace feature APIs rather than fetch or Effect internals.
- Pure functions and shared contracts are not mocked.
- No unit test calls live network, database, Sentry, debug, or analytics vendors.
- Cache, analytics, error, and lifecycle assertions remain at their owning boundary.
- One smoke test proves config, aliases, setup, and discovery before expanding a suite.

## Official Implementation References

- [Vitest guide](https://vitest.dev/guide/)
- [Vitest CLI](https://vitest.dev/guide/cli)
- [Testing Library documentation](https://testing-library.com/docs/)

Vitest is the documented unit runner because it supports the repository's TypeScript/Vite-oriented test boundary, while Testing Library exercises observable component behavior. Preserve those outcomes if another runner is selected; derive scripts, configuration format, environments, and plugins from the installed versions.

## Derivation Sources

Derived from the source repository's client testing, Vitest, folder-structure, composition-root, React conventions/composition/server-state/realtime, and Next.js Vitest/realtime documents. These paths are provenance only in an installed skill.
