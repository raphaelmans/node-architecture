# Unit Testing Standard (Client)

> Framework/library-agnostic. Applies to all client-side code regardless of test runner.
> For server-side layers see `server/core/testing-service-layer.md`.

The layout below is relative to the selected client app/package. In a monorepo, each activated package owns and verifies its tests; do not centralize package tests under another deployable application.

## Folder Structure: `__tests__` Mirror Layout

All test files live in a `__tests__/` directory that **mirrors the source tree exactly**.
Never colocate test files next to source files.

```text
src/
  __tests__/
    features/
      <feature>/
        api.test.ts          # feature API over a stubbed fetch beneath the real ApiClient
        hooks.test.ts        # query adapter, replaces the feature API
        helpers.test.ts      # pure function tests (no mocks)
        sync.test.ts         # cache sync composition (if sync.ts exists)
        machines/            # XState guard/action tests (if machines/ exists)
          <machine>.guards.test.ts
          <machine>.actions.test.ts
    common/
      errors/
        app-error.test.ts
      query-keys/
        query-keys.test.ts
      logging/
        logger.test.ts
        adapters/
          debug.test.ts
          sentry.test.ts
      analytics/
        analytics.test.ts
      runtime/
        browser.test.ts
    lib/
      modules/
        <module>/
          shared/
            contracts/
              <module>.contract.test.ts # shared wire schema acceptance/rejection
            domain.test.ts   # pure shared domain rules
            transform.test.ts
```

**Why mirroring:** navigating between source and test is mechanical — replace
`src/` with `src/__tests__/` and append `.test.ts`. No guessing, no scrolling.

## Test Anatomy: AAA Pattern

Every test follows **Arrange → Act → Assert**, one behavioral assertion per test.

```typescript
it("rejects with a network AppError when the request cannot be sent", async () => {
  // Arrange
  const { runApi } = makeTestApi(() => {
    throw new TypeError("fetch failed");
  });
  const api = makeUserApi(runApi);

  // Act + Assert: rejection is the observable behavior.
  await expect(api.getById("u1")).rejects.toMatchObject({ kind: "network" });
});
```

Rules:
- One `Act` section per test. Multiple acts = split into separate tests.
- Name tests as `"<subject> <condition> <expected outcome>"`.
- Prefer `describe` blocks per class or module, `it` blocks per behavior.

## TDD Behavioral Testing with Stubbed Boundaries

Follow red-green-refactor with vertical slices:

- RED: write one failing behavior test.
- GREEN: write the minimum implementation to pass.
- REFACTOR: improve internals only after GREEN while preserving behavior assertions.

Rules:
- Tests SHOULD describe what the system does through public interfaces and service functions, not internal implementation.
- Tests in this phase SHOULD be deterministic and offline by stubbing external boundaries (for example Supabase) with test doubles.
- Tests MUST NOT call live server/database infrastructure in the development loop.
- Tests MUST NOT target private methods.
- Avoid internal call-count/order assertions unless interaction order is itself the behavior under test.
- Do not horizontal-slice work (all tests first, all implementation later); keep one behavior per red-green cycle.

## Pure Function Tests (domain.ts / helpers.ts)

No mocks. No network. No framework runtime. Use **table-driven cases**.

```typescript
describe("calcLedgerBreakdown", () => {
  const cases = [
    {
      label: "distributes evenly across equal records",
      input: [{ amount: 50 }, { amount: 50 }],
      expected: [{ pct: 50 }, { pct: 50 }],
    },
    {
      label: "returns empty array for no records",
      input: [],
      expected: [],
    },
    {
      label: "rounds to two decimal places",
      input: [{ amount: 1 }, { amount: 2 }],
      expected: [{ pct: 33.33 }, { pct: 66.67 }],
    },
  ];

  for (const { label, input, expected } of cases) {
    it(label, () => {
      expect(calcLedgerBreakdown(input)).toEqual(expected);
    });
  }
});
```

Rules:
- Cover edge conditions: empty input, zero values, boundary values, type coercions.
- Order cases by readable behavior groups; do not couple the test table to private branching order.
- Name `label` as the scenario, not the assertion.

## Shared Contract Tests (`shared/contracts/`)

Test canonical `Schema` wire contracts once in the mirrored shared-contract test path, by decoding and encoding representative values.

Rules:

- Assert representative valid request and response payloads.
- Assert sensitive/internal fields are not part of serialized responses.
- Cover wire-specific boundaries such as branded ids, pagination, literals, nullable values, and datetime encoding.
- Assert each public error decodes from its `{ _tag, message, ... }` wire form.
- Do not duplicate the same schema acceptance tests in client and server suites; both runtimes import the same schema.
- Client `api.ts` tests and server handler tests still exercise the contract end to end, because both run the real schemas.

## Feature API Tests (`api.ts`)

Build the feature API over the real `ApiClient` layer and replace only `fetch`. The real contract then encodes the request and decodes the response, so a wire change fails this test instead of a hand-maintained fake.

```typescript
// src/__tests__/support/test-api.ts
import { Layer, ManagedRuntime } from "effect";
import { FetchHttpClient } from "effect/http";

export const json = (status: number, body: unknown) =>
  new Response(JSON.stringify(body), {
    status,
    headers: { "content-type": "application/json" },
  });

// The one test wiring for the API runtime. Other docs link here.
export const makeTestApi = (
  respond: (request: Request) => Response | Promise<Response>,
  report: (error: AppError) => void = () => {},
) => {
  const reported: AppError[] = [];
  const fetchStub: typeof fetch = async (input, init) => respond(new Request(input, init));
  const runtime = ManagedRuntime.make(
    ApiClient.layerNoDeps({ baseUrl: "http://api.test", getToken: () => undefined }).pipe(
      Layer.provide(FetchHttpClient.layer),
      Layer.provide(Layer.succeed(FetchHttpClient.Fetch, fetchStub)),
    ),
  );
  const runApi = makeRunApi(runtime, (error) => {
    reported.push(error);
    report(error);
  });
  return { runApi, reported };
};
```

A feature test builds its API over that runner:

```typescript
// src/__tests__/features/user/api.test.ts
const makeApi = (respond: (request: Request) => Response | Promise<Response>) => {
  const { runApi, reported } = makeTestApi(respond);
  return { api: makeUserApi(runApi), reported };
};

describe("userApi.getById", () => {
  it("decodes the wire payload and maps it to the feature model", async () => {
    const { api } = makeApi(() => json(200, wireUser));

    await expect(api.getById("u1")).resolves.toEqual(expectedUserView);
  });

  it("rejects with the declared error and does not report it", async () => {
    const { api, reported } = makeApi(() =>
      json(404, { _tag: "UserNotFound", message: "User not found.", userId: "u1" }),
    );

    await expect(api.getById("u1")).rejects.toMatchObject({
      kind: "declared",
      _tag: "UserNotFound",
      message: "User not found.",
    });
    expect(reported).toHaveLength(0);
  });

  it("treats an undecodable success body as a contract violation", async () => {
    const { api, reported } = makeApi(() => json(200, { id: 1 }));

    await expect(api.getById("u1")).rejects.toMatchObject({ kind: "contract" });
    expect(reported).toHaveLength(1);
  });

  it("hides a server defect", async () => {
    const { api } = makeApi(() => new Response(null, { status: 500 }));

    await expect(api.getById("u1")).rejects.toMatchObject({ kind: "unexpected", status: 500 });
  });
});
```

Rules:
- Stub `fetch` (through `FetchHttpClient.Fetch`), not the generated client and not the feature API's internals.
- Respond with wire JSON, exactly as the server would send it.
- Do not repeat the schema's full acceptance/rejection matrix here; contract tests own that.
- Cover, for at least one operation per feature API: success mapping, one declared error, a contract violation, and a server defect.
- Assert the request (`method`, URL, body) in the stub when argument mapping is the behavior under test.
- Assert the report callback only for the single-owner rule: non-declared failures report once, declared errors never.
- `HttpApiTest` is a server-side tool for testing handlers; client tests do not use it.

## Hook / Query Adapter Tests (hooks.ts)

Replace the feature API (the `<Feature>Api` type), not transport providers, `fetch`, or the Effect runtime. Hooks reach the API through `api.runtime.ts`, so the test mocks that module. Hook tests import no `effect` module.

```typescript
import { getFeatureApi } from "@/features/feature/api.runtime";

vi.mock("@/features/feature/api.runtime", () => ({ getFeatureApi: vi.fn() }));

describe("useQueryFeatureItem", () => {
  it("exposes data from api.fetchItem", async () => {
    // Arrange
    vi.mocked(getFeatureApi).mockReturnValue(fakeFeatureApi({ fetchItem: async () => mockItem }));

    // Act
    const { result } = renderHook(() => useQueryFeatureItem("id-1"));
    await waitForQuery(result);

    // Assert
    expect(result.current.data).toEqual(mockItem);
  });
});
```

Rules:
- Use a fake object satisfying the `<Feature>Api` type; reject with an `AppError` instance to exercise error paths.
- Verify cache invalidation and query key usage if they are behavioral decisions.
- Do not assert network calls — that belongs in `api.test.ts`.
- Use a `ProductAnalytics` spy when the mutation/workflow owns a typed event; assert completion events occur once after success and never after failure.

## Logging and Product Analytics Tests

Application tests use ports, never live providers:

- logger spy/no-op for `AppLogger`;
- analytics spy/fake for `ProductAnalytics`;
- no `debug`, Sentry, or analytics vendor network calls.

Adapter tests separately cover enrichment, redaction, filtering/sampling, consent, identity/reset, and non-fatal sink failures. A test should fail if a delivery adapter can reject the business workflow.

## Factory and Composition-Root Tests

Call the same named factories used by production:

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
const api = makeFeatureApi(runApi);
```

`makeTestApi` is the wiring from [Feature API Tests](#feature-api-tests-apits); `toApiFailureRecord` is defined in [Operational Logging](./logging.md#api-failure-record).

Verify:

- browser composition creates stable application-scoped instances;
- request composition does not leak request/user context between invocations;
- consumers receive specific ports rather than the full runtime container; and
- provider construction remains behind factories.

## Test Doubles Policy

Use these definitions consistently:

| Double | Definition | When to use |
| --- | --- | --- |
| **Stub** | Returns fixed responses | Simple success/failure paths |
| **Spy** | Records calls for assertion | Verifying a dependency was called with correct args |
| **Mock** | Strict call expectations | When call order or call count is the behavior |
| **Fake** | Working in-memory implementation | Port-level doubles (e.g., the `<Feature>Api` type) |

**Default preference:**

1. Fakes/stubs for happy path and data-path tests.
2. Spies when interaction (call count, args) is the subject.
3. Mocks only for strict sequence/ordering verification.

Never mock:
- Pure functions in `domain.ts` / `helpers.ts`
- schemas
- Standard library utilities

## Test File Naming

| Source file | Test file |
| --- | --- |
| `api.ts` | `api.test.ts` |
| `hooks.ts` | `hooks.test.ts` |
| `domain.ts` | `domain.test.ts` |
| `helpers.ts` | `helpers.test.ts` |
| `shared/domain.ts` | `__tests__/.../shared/domain.test.ts` |

Test description convention:

```text
describe("<ClassName or moduleName>")
  describe("<methodName or functionName>")
    it("<condition> → <expected outcome>")
```

## Anti-Patterns

- **Mocking internals**: assert behavior via the public API, not private calls.
- **Over-specifying**: asserting exact argument shapes on stubs that don't affect output.
- **Testing multiple behaviors in one `it`**: split when you see multiple `act` sections.
- **Mixing layer concerns**: service logic assertions inside server framework-adapter/controller tests or client hook tests.
- **Duplicating invariant tests**: shared domain rules tested once in `shared/`; client and server do not repeat them.
- **Fragile snapshot tests for logic**: use explicit value assertions for behavioral tests.
- **Horizontal slicing**: writing all tests up front and then implementing in bulk; prefer one behavior per red-green loop.
- **Live telemetry in unit tests**: loading `debug`, Sentry, or analytics vendors instead of spies/fakes.
- **Testing through a service locator**: obtaining every dependency from a runtime container instead of constructing the subject with specific ports.

## Related Docs

- `client/core/testing-vitest.md` — Vitest runner configuration, scripts, setup file
- `client/core/domain-logic.md` — pure function placement and testing strategy
- `client/core/client-api-architecture.md` — testability contract per layer
- `client/core/composition-root.md` — factory/lifetime test boundaries
- `client/core/logging.md` — operational logging adapter tests
- `client/core/product-analytics.md` — analytics event and delivery tests
- `client/core/folder-structure.md` — `__tests__` layout
- `server/core/testing-service-layer.md` — server-side layer testing standard
- `https://github.com/mattpocock/skills/tree/main/tdd` — optional reference workflow for red-green-refactor execution
