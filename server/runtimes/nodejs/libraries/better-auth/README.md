# Better Auth Integration Convention

Use when Better Auth is installed or explicitly selected. Apply the [controller boundary](../../../../core/controllers.md) and [authorization](../../../../core/authorization.md) first. Add [tenancy](../../../../core/tenancy.md) and [RBAC](../../../../core/rbac.md) only when the Organization plugin is needed. Better Auth does not require Supabase; select its database adapter independently of business persistence.

## Ownership

| Concern | Owner |
| --- | --- |
| Authentication, credentials, sessions, native auth endpoints | Better Auth |
| Organization, member, and invitation lifecycle when selected | Better Auth Organization plugin through its supported APIs |
| Verified session to `CurrentActor` | The `Authentication` gate layer |
| Business operations and resource or branch authorization | Controllers, services, and use cases |
| Business records and queries | Application repositories |
| Configuration, handler mounting, cookies | The deployable's composition root and route layer |

Reuse the provider's behavior instead of building a competing auth engine. Keep SDK objects, inferred provider schemas, and provider session types out of contracts and inward services. Do not wrap every provider endpoint; add a focused application service only where application behavior consumes that capability.

Password hashing, session tokens, cookie flags, and session rotation are the provider's job. Do not hand-roll JWT sessions, cookie helpers, or password utilities beside it.

## Native Routes

Mount Better Auth's documented handler on its configured path, as a route beside the `HttpApi`: in the route layer for a standalone server ([Effect Platform](../effect-platform/README.md#routes)) or as its own route file under a host framework ([Next.js](../../frameworks/nextjs/route-handlers.md#api-mount)). Preserve its status codes, bodies, redirects, cookies, and headers. It is never an `HttpApiEndpoint`, never passes through a controller, and never uses the application's error format. This is the narrow [provider-managed endpoint boundary](../../../../core/controllers.md#provider-managed-endpoints).

- Do not consume the request body before the handler.
- Do not make sign-in require an existing session.
- Do not disable origin or CSRF protection to fix an integration problem.
- Trusted origins and callback destinations come from validated configuration, never from the request host.
- Apply rate limiting to the auth path through the provider's own supported configuration, since the application's `RateLimit` gate does not cover it.

Under Next.js, distinguish native handler mounting, authenticated Server Component reads, and cookie-mutating server actions. An in-process auth call does not by itself deliver updated cookies to the browser; derive supported cookie propagation from current docs.

## Session to Actor

The auth instance is a service built once from configuration. Better Auth supplies a layer for the core `SessionVerifier` port; the port, the `Authentication` key, and the generic `AuthenticationLive` are defined in [Authorization](../../../../core/authorization.md#mapping-onto-effect).

```typescript
// shared/infra/auth/better-auth.ts
export const BetterAuthSessionVerifier = Layer.effect(SessionVerifier, Effect.gen(function*() {
  const auth = yield* BetterAuth
  return SessionVerifier.of({
    verify: Effect.fn("SessionVerifier.verify")(function*(headers: Headers) {
      // Provider or database failure is a defect, not "anonymous".
      const session = yield* Effect.promise(() => auth.api.getSession({ headers }))
      return Option.fromNullishOr(session).pipe(
        Option.map(({ user }) => new Actor({ userId: UserId.make(user.id), kind: "user" }))
      )
    })
  })
}))
```

The gate's security entry for Better Auth is a cookie API key: `session: HttpApiSecurity.apiKey({ in: "cookie", key: "<session cookie name>" })`. Take the cookie name and the session-verification call from the installed Better Auth version.

- Verification is always the provider's server API over the full request headers. Cookie presence, a submitted user id, or a client session object is not verification.
- With cookie authentication the browser sends credentials automatically, so the gate is not `requiredForClient`. A bearer or API-key scheme for machine clients is a second security entry on the same gate.
- The auth instance holds no per-request state and is safe as a root layer.
- Choose an explicit session freshness and revocation policy, including any provider cookie cache.

Session validity is not authorization. Current membership and resource permission are checked per operation by the controller or the service it calls. The active organization is selection state, never a grant.

## Organization Policy and Lifecycle

When selected, Better Auth owns organization memberships, invitations, and organization roles. Business repositories must not mutate those records. A focused access service normalizes provider roles and permission results into application values; use current server-backed decisions for dynamic roles.

Branch and resource assignments remain application-owned extensions, not assumed team roles. Apply the existing RBAC rules for scope, delegation ceilings, and owner preservation. Required restrictions must hold at every exposed lifecycle entrypoint, including direct native API calls, through supported provider configuration or hooks. A stricter application wrapper does not secure a weaker native endpoint. If the provider cannot enforce a required invariant, change the exposure or workflow design before shipping.

Hooks adapt provider events into focused application calls. A hook is non-Effect host code: it calls a controller through the shared `ManagedRuntime` with an explicit actor ([Effect Platform](../effect-platform/README.md#calling-services-from-host-code)). Check the hook's timing, failure, and transaction guarantees before using it for invariants or side effects. A hook name is not proof of atomicity, and a precheck does not protect against a concurrent change.

## Database and Migrations

Select a Better Auth database adapter supported by the installed version. It does not have to be the application's query layer. Verify current adapter options before choosing; do not assume an adapter exists for `effect/sql`.

- The auth adapter and [Effect SQL](../effect-sql/README.md) may share one PostgreSQL database with separate pools.
- One migration history owns each schema object. Generate the auth schema from the selected Better Auth configuration and plugins, and apply it through the pipeline that owns those tables. Application migrations may reference auth tables by foreign key but do not alter them.
- A Better Auth operation is an external effect, even on the same database ([Transactions](../../../../core/transaction.md)). Its adapter uses its own connections, so a generic after-hook is not an atomic outbox.

For existing-user adoption, plan identity references, session replacement, credentials, enabled providers and plugins, memberships, and rollback explicitly.

## Client Integration

The Better Auth client is an auth-specific transport behind focused feature APIs. It keeps its native protocol and is not routed through the generated `HttpApiClient`. Keep SDK methods and errors out of presentation components. Choose one session-state owner instead of duplicating it in competing caches.

Invalidate application access and data caches on sign-in, sign-out, organization changes, and membership or role updates. Client role checks are display hints only.

## Verification

- Test the real mounted handler: sign-in and sign-out, cookie propagation, redirects, rejected origins, and coexistence with the API mount.
- Test the verifier and gate through the in-memory `HttpApi` test: missing, expired, and revoked sessions give `401` with the `Unauthorized` tag; a provider outage gives `500`; two simultaneous users never see each other's actor.
- Test native organization endpoints for direct-call policy bypass, role edits, ownership changes, invitation replay, and relevant concurrency.
- Verify schema generation on a disposable database and the failure and recovery behavior of workflows that cross provider and application writes.

## Checklist

- [ ] Native handler mounted beside the `HttpApi`, unwrapped
- [ ] `SessionVerifier` layer provided; the core `Authentication` gate is not redefined
- [ ] Session verified through the provider's server API on every request
- [ ] Provider failure dies; only genuine absence is `Unauthorized`
- [ ] Authorization is enforced per operation, not by session validity
- [ ] One owner per schema object; no claimed cross-system atomicity
- [ ] Hooks call controllers through the shared runtime with an explicit actor

## Sources

- [Better Auth installation](https://better-auth.com/docs/installation)
- [Database adapters](https://better-auth.com/docs/concepts/database)
- [Organization plugin](https://better-auth.com/docs/plugins/organization)
- [Session management](https://better-auth.com/docs/concepts/session-management)
- [Hooks](https://better-auth.com/docs/concepts/hooks)
- [Next.js integration](https://better-auth.com/docs/integrations/next)

Detect the actual Better Auth, adapter, driver, host, and plugin versions. Retrieve matching official docs for installation, imports, configuration, schema generation, handler APIs, cookie names, and hook guarantees. This guide records the approach, not vendor setup instructions.
