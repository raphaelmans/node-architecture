# React Slice

Use this slice for React component boundaries, composition, browser configuration, server-state hooks, forms, error/toast facades, Zustand integration, realtime lifecycle, and shadcn/Radix UI structure.

## Contents

- [Convention leaves](#convention-leaves)
- [Scaffolding](#scaffolding)
- [Component layers](#component-layers)
- [Hooks and composition](#hooks-and-composition)
- [Configuration](#configuration)
- [Forms](#forms)
- [Error and toast handling](#error-and-toast-handling)
- [UI and state](#ui-and-state)
- [Review checklist](#review-checklist)

## Convention Leaves

Read [React Access Control](react/access-control.md) for permission gates, role-sensitive UX, membership management, or organization/branch switching. It owns scoped access-state composition and fail-closed UX, not authoritative server policy. In Next.js, add its access-control leaf for server-rendering/request boundaries.

Read [Shadcn Component Convention](react/shadcn.md) before creating, updating or reviewing UI components, shared compositions, themes, variants or feature styling. Shadcn adoption is mandatory for this UI convention; the leaf owns its three tiers, customization policy and update discipline. Load it conditionally, not for every React task.

## Scaffolding

Load the generic scaffolding contract first. Detect the installed React version, renderer, build tool/metaframework, language and module mode, source layout, JSX transform, providers, state/query layer, and test environment. Retrieve current official documentation for version-sensitive lifecycle, peer, configuration, and build decisions. React and Next.js are documented specializations, not requirements for other client frameworks.

Adaptive placement preserves compatible repository conventions. React canonical mode maps the generic contract to `common`, `features`, shared contracts, a composition root, and mirrored tests. Resolve concrete packages only after capability activation, installed-graph inspection, exact-version selection, and approval.

## Component Layers

Apply: coordinate high, fetch low, render dumb.

- Providers coordinate the server-state cache client, theme, toast, and specific infrastructure ports. They do not fetch bootstrap server data, construct vendors, or expose a runtime service locator.
- Business components call feature hooks, own forms, compose loading/error states, and coordinate route-local UX.
- Presentation components render from props or form context and do not fetch, mutate, navigate, or import telemetry vendors.

"Fetch low" means close to the consuming feature section through `features/<feature>/hooks.ts`; it does not mean inline transport/query calls in TSX.

Split a screen into a coordinator and cohesive leaf business sections rather than one god component. Use explicit slots/children to keep presentation flexible without boolean-prop explosions.

## Hooks and Composition

Server-state hook naming:

- query: `useQuery<Feature><Noun><Qualifier?>`;
- mutation: `useMut<Feature><Verb><Object?>`;
- multi-unit composition or cache sync: `useMod<Descriptive>`.

Each `useQuery*` owns one key/fetcher; each `useMut*` owns one mutation. Compose independent units with `useMod*` rather than expanding one hook across domains.

Prefer hook-owned invalidation for reusable behavior. For route-specific `submit -> sync -> navigate`, let the business component call a named `useMod*Sync` operation while query keys and direct cache-client operations remain in `hooks.ts` or `sync.ts`.

Do not add a workflow hook merely to emit telemetry. Introduce it when the UX has meaningful coordinated steps.

Prefer `select` for UI shaping (calling pure `domain.ts`/`helpers.ts` functions) and `enabled` for dependent queries. Component-specific `useEffect` for DOM wiring, focus, or local UI behavior may stay in its component. Hooks reach feature APIs through `api.runtime.ts`; `QueryClientProvider` is the only data provider.

## Configuration

React consumes configuration but does not define how environment values are loaded. Detect the installed build tool/metaframework and retrieve its current primary documentation.

Use an app-owned executable schema for public `BrowserBuildConfig`, map external names into normalized values at composition, and provide focused ports/options rather than a generic configuration context. Activate `BrowserRuntimeConfig` only when public values must be delivered independently of the build. Load and validate it when its dependent shell or capability begins; failure remains scoped to that work.

The schema is authoritative. `.env.example` is a checked projection of build-environment fields, while browser runtime resources use their own schema/example. Unknown host variables are permitted and excluded from normalized configuration.

## Forms

Use Effect `Schema`, react-hook-form, one shared `schemaResolver` wrapper over the resolver package's Standard Schema bridge, and shared StandardForm primitives when present.

- Define form schemas in `features/<feature>/schemas.ts` by composing the contract's payload schema fields; the form may be stricter than the contract, never looser. The contracts slice owns the composition rules.
- Build the resolver once at module scope beside the schema and export it (`export const profileFormResolver = schemaResolver(ProfileFormSchema)`); memoize one inside a component only when the schema depends on props or state.
- Field values are the schema's encoded side; the submit handler receives the decoded type, so type the form as `useForm<Values, unknown, Shape>`. Build the contract payload explicitly from named fields before calling the mutation. Default to `onSubmit` validation.
- Keep UI-only fields out of business payloads.
- Subscribe to every form state needed by rendering during render, using the installed form library's supported mechanism.
- Await mutation completion in submit handlers through the installed query/mutation integration.
- Disable submit during submission; gate clean forms only where avoiding a no-op edit is intentional.
- Never reset on failure. Edit/update forms never reset to empty defaults on success: await invalidation of the active query, then let a focused sync hook reset from the refreshed query data. Choose one hydration strategy per form (that reset hook, or the form library's reactive values option).
- When a form needs async record data and async options, mount a keyed child form only once both are ready, with resolved defaults, instead of an effect-driven reset.
- A two-step create-plus-upload can partially succeed; make that explicit in UX, or expose one server-owned workflow endpoint when it must be atomic.
- Reusable completion analytics belong to the mutation hook; form validation failures are not operational errors, and forms never re-report transport failures the runner already logged.
- Field messages come from the form schema. Map a declared error's `_tag` to its field or the form root when a business rule is tied to a field; show other safe messages through the toast/error facade.
- Mutation and query errors are already `AppError` because it is registered once as the server-state library's default error type (a module augmentation in `src/common/errors/`). For errors thrown by local callbacks that did not come through a feature API, use the facade's `fromUnknown`, which returns an existing `AppError` unchanged and wraps anything else as `unexpected`.

Presentation field components use form context; the business form owns form construction, submit orchestration, mutation, and navigation.

## Error and Toast Handling

React consumes normalized `AppError` through an error facade (`message`, `retryable` for `kind === "network"`, `applyToForm(error, setError, tagToField)`, `fromUnknown`) and branches on `_tag` or `kind`. React code never calls `toAppError`, inspects a failure cause, or checks `instanceof` on an Effect or HTTP error; the one allowed `instanceof` narrows `error.cause` to a declared contract error class to read a typed field. Non-API adapters construct `AppError` at their own boundary, and provider-specific checks remain there. Never put async error objects into context to share them.

Keep toast vendors behind a small `ToastFacade`. Helpers such as `useCatchErrorToast` may wrap an async operation and return a plain `{ ok: true, data }` or `{ ok: false, _tag, message }` result (the shape a server action returns for a declared failure), but success notification occurs only after the entire callback resolves.

The framework error boundary owns unhandled render/runtime exceptions. Do not blanket-report handled server-state cache errors already owned by the API runner. A global handler may start the session-expired flow on `Unauthorized`; other UI reactions stay local.

## UI and State

Apply the [Shadcn Component Convention](react/shadcn.md) for UI work. Its tiers are foundation components, shared compositions and feature components. Existing StandardForm components remain a specialized composition namespace. Keep the parent component/business boundaries above intact.

Use Zustand only for client coordination state. Keep stores feature-local, select narrow values, persist an explicit allowlist, and account for SSR hydration. Use refs for subscription bookkeeping that does not affect rendering.

For realtime, subscribe in an effect, return teardown, use a stable feature realtime API, keep reducers pure, and reconcile cache state after safe patches.

## Review Checklist

- Routes/pages compose feature components; feature components do not parse route shape.
- Providers coordinate infrastructure but do not fetch server entities.
- Query and mutation definitions stay in feature hooks.
- Business components own workflow; presentation components render only.
- Forms compose contract payload schemas and send explicitly built payloads.
- Cache keys and direct cache-client calls stay outside TSX.
- Raw provider errors, SDKs, and runtime containers do not enter components.
- React providers expose focused configured ports; they do not expose complete environment/configuration surfaces.
- State uses TanStack Query, URL, form, store, machine, or local state according to ownership.
- Tests mock hooks for business components and use fixtures for presentation components.

## Official Implementation References

- [React documentation](https://react.dev/)
- [T3 Env Core](https://env.t3.gg/docs/core)
- [React Hook Form documentation](https://react-hook-form.com/docs)
- [Effect documentation](https://effect.website/docs)
- [React Hook Form resolvers](https://github.com/react-hook-form/resolvers#readme)
- [TanStack Query React documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
- [shadcn/ui documentation](https://ui.shadcn.com/docs)
- [Radix Primitives documentation](https://www.radix-ui.com/primitives/docs/overview/introduction)
- [Class Variance Authority documentation](https://cva.style/docs)

React Hook Form is the documented form-state specialization, Effect `Schema` owns executable validation (resolve its exact APIs from the installed version's bundled `AGENTS.md` and type declarations), and TanStack Query owns asynchronous server state. Shadcn/ui is the required UI foundation under the component convention. Follow its configured primitive base and existing variant mechanism; resolve exact components, hooks, state properties, and mutation methods from installed-version documentation.

## Derivation Sources

Derived from all source repository documents under the React framework directory: scaffolding, overview, conventions, composition, environment configuration, error handling, forms, server-state patterns, Zustand, UI patterns, and realtime lifecycle. These paths are provenance only in an installed skill.
