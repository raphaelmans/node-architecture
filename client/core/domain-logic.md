# Domain Logic (Shared vs Client-Only)

This document describes where **domain-specific rules and transformations** should live, especially when the same logic is needed by both server and client.

## Two Kinds of “Domain Logic”

### 1) Shared Domain Logic (Reusable)

Use this for:

- deterministic calculations (pure functions)
- invariants (validations like “must sum to 100%”)
- canonical transforms that should behave the same everywhere

### 2) Client-Only Transformations (UI/View-Model)

Use this for:

- view-model shaping for a specific screen (grouping, sorting, labeling)
- UX-only reconciliation (placeholders, bucketing, presentation concerns)

## Implementation Rule

Domain files stay function-based:

- `domain.ts` and `helpers.ts` export pure functions
- keep IO out of domain files
- keep API access in `api.ts` (`make<Feature>Api(run)`)

API request/response contracts are related but separate: they live in `shared/contracts/`, not `domain.ts`.

## Precedence Rule

When deciding where logic goes:

1. Serialized API request/response contract: `src/lib/modules/<module>/shared/contracts/*`
2. Other module-owned shared code: `src/lib/modules/<module>/shared/*`
3. Otherwise keep it feature-local: `src/features/<feature>/(domain.ts|helpers.ts)`

## Module-Owned Shared Code (`<module>/shared/`)

In a Next.js-first repo, place reusable domain logic under:

```text
src/lib/modules/<module>/
  shared/
    contracts/
      <module>.model.ts   # records and payload schemas (Effect Schema)
      <module>.errors.ts  # public errors
      <module>.api.ts     # HttpApiGroup
    schemas.ts      # (optional) non-transport domain schemas
    types.ts        # (optional) plain types
    domain.ts       # pure rules + calculations
    transform.ts    # pure canonical transforms (non-UI)
    index.ts        # (optional) stable exports
```

Import from anywhere (client or server) via:

- `@/lib/modules/<module>/shared/...` (preferred)
- `@lib/modules/<module>/shared/...` (if your repo uses `@lib` as the alias)

### Allowed Dependencies

`<module>/shared/*` may import:

- `effect` core modules, `effect/schema`, the definition modules of `effect/http-api`, and other packages that are present and safe in both runtimes

`<module>/shared/*` must not import:

- server-only infra (`effect/sql`, platform packages, services, layers, logger, auth session attachment)
- client-only UI (React/Next components, shadcn/ui, browser-only APIs)
- environment/config access (`process.env`-driven config)

Contracts add a stricter rule: they model serialized wire data and must not import persistence or server modules. The schema owns the wire encoding (for example `DateTime` in code, ISO string on the wire); map to a plain feature model only where the client needs structurally serializable data.

**Goal:** if a file is under `<module>/shared/`, it should remain importable by both server and client without side effects.

## Feature-Local Logic (`features/<feature>/*`)

Keep client-only transforms inside the feature:

- `src/features/<feature>/domain.ts`: client-only “domain-ish” logic for that feature
- `src/features/<feature>/helpers.ts`: small pure helpers

Use this layer for view-model shaping and screen-specific decisions.

## Testing Strategy

For `domain.ts` / `helpers.ts`:

- unit test as pure functions (no mocks, no network, no framework runtime)
- prefer table-driven cases for edge conditions
- keep tests deterministic and fast

For shared module logic (`src/lib/modules/<module>/shared/*`):

- keep the same pure test style
- if extracted to a monorepo package later, move tests with the package
- consumer apps (client/server) should not duplicate the same invariant tests

Test files live in `src/__tests__/` mirroring the source tree:

- `src/features/<feature>/domain.ts` → `src/__tests__/features/<feature>/domain.test.ts`
- `src/lib/modules/<module>/shared/domain.ts` → `src/__tests__/lib/modules/<module>/shared/domain.test.ts`

Full testing standard (AAA pattern, table-driven, test doubles, naming): `client/core/testing.md`.

## Example: Ledger Breakdown

Scenario: the server returns ledger entities/records, and the client needs to compute a breakdown and render it.

Shared domain logic (reusable):

```typescript
// src/lib/modules/ledger/shared/domain.ts

export function calcLedgerBreakdown(/* records */) {
  // deterministic calculation
}

export function assertBreakdownSumsTo100(/* breakdown */) {
  // invariant validation (throw or return a typed result)
}
```

Client-only view-model shaping (UI-specific):

```typescript
// src/features/ledger/domain.ts

export function toLedgerBreakdownViewModel(/* breakdown */) {
  // grouping/sorting/labels specific to the screen
}
```

## Monorepo Mapping

In a monorepo topology:

- serialized wire contracts move to an activated contract package when they cross package boundaries;
- pure shared rules move to an optional domain package only when client/server runtimes or multiple packages genuinely consume them;
- app-local transforms remain inside the client feature;
- package names and exports derive from the target workspace rather than a hard-coded scope.

See [Monorepo Package Boundaries](../../monorepo/core/package-boundaries.md). Do not move an entire server capability into a browser-importable package merely to share one pure function.
