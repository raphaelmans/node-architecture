# Capability Authorization

Use this convention whenever an operation has actor, ownership, membership, or resource-access rules. Authentication and route visibility are not substitutes for authorization. Add [tenancy](./tenancy.md) for tenant boundaries and [RBAC](./rbac.md) only when roles grant permissions.

## Enforcement Boundary

Preserve `transport handler -> controller -> service/use case -> repository/provider port`.

- Transport gates verify identity and apply coarse admission checks. The controller decides whether this actor may run this operation, or delegates that decision to the service or use case that owns the rule, then calls one application operation.
- The service owns reusable resource policy; a use case owns policy spanning its workflow. A focused access-policy component may implement shared decisions through an application-owned port. Do not build a universal policy engine for a single ownership check.
- Resolve the target's actual organization, branch, ownership, and relevant state before deciding. Check all required permissions and invariants, not whichever check happens to succeed first.
- Deny missing, unknown, revoked, or out-of-scope grants. Distinguish a genuine denial from an unavailable identity/policy store; fail closed without disguising outages as successful anonymous access.
- Fail with declared public errors (`Forbidden`, or the resource's not-found error). Use a consistent not-found/forbidden policy where resource existence is sensitive, including list and count behavior.

Every [entrypoint kind](./controllers.md#entrypoint-kinds) reaches the same capability rules by calling the controller. Server rendering must authorize data before serialization. A server-side caller is not inherently privileged.

## Mapping onto Effect

| Glossary term | Effect form | Where |
| --- | --- | --- |
| Transport gate | The admission step of any entrypoint: it verifies the credential and provides `CurrentActor`. For contract endpoints its form is an `HttpApiMiddleware.Service` declared on a group or endpoint | Key in `shared/kernel/gates.ts`; layer in server infrastructure |
| Actor | `Actor` schema, available as the `CurrentActor` service | `shared/kernel/actor.ts` |
| Capability authorization | Code in the controller method, or in the service/use case it calls, that fails with a declared error | Module |
| Shared access decisions | An `AccessPolicy`-style `Context.Service` the module owns, with a real layer and test layers | Module, or a shared access module when several need it |

```typescript
// shared/kernel/gates.ts
export class Authentication extends HttpApiMiddleware.Service<Authentication, {
  provides: CurrentActor
  requires: never
}>()("app/http/Authentication", {
  security: { bearer: HttpApiSecurity.bearer },
  error: Unauthorized
}) {}

// shared/infra/auth/session-verifier.ts
export class SessionVerifier extends Context.Service<SessionVerifier, {
  verify(headers: Headers): Effect.Effect<Option.Option<Actor>>
}>()("app/auth/SessionVerifier") {}

// shared/infra/gates/authentication.ts (transport gate: identity only)
export const AuthenticationLive = Layer.effect(
  Authentication,
  Effect.gen(function*() {
    const sessions = yield* SessionVerifier
    return Authentication.of({
      bearer: Effect.fn(function*(httpEffect) {
        const request = yield* HttpServerRequest.HttpServerRequest
        const actor = yield* sessions.verify(new Headers(request.headers))
        if (Option.isNone(actor)) {
          return yield* new Unauthorized({ message: "Sign in to continue." })
        }
        return yield* httpEffect.pipe(
          Effect.provideService(CurrentActor, actor.value),
          Effect.annotateLogs({ [APP_ATTRIBUTES.actorId]: actor.value.userId })
        )
      })
    })
  })
)

// Capability authorization: resource, scope, and state
const archive = Effect.fn("ProjectController.archive")(function*(input: { readonly id: ProjectId }) {
  const actor = yield* CurrentActor
  const project = yield* projects.getById(input.id)              // resolves the real organization
  yield* access.require(actor, "project:archive", project.scope) // fails with Forbidden or ProjectNotFound
  return yield* projects.archive(project)
})
```

- Core owns the `Authentication` key, the `SessionVerifier` port, and this one `AuthenticationLive`. The port takes standard web `Headers`, the type identity providers and host frameworks already use. The security entry (bearer, or a cookie API key) is chosen per identity provider and only documents the credential. Verification always goes through `SessionVerifier`, whose layer the provider doc supplies; host code (`requireActor`) uses the same port.
- `CurrentActor` is a typed requirement. A controller method that needs an actor cannot be run by any caller that has not provided one; this is what makes "invoke it without its usual middleware and verify it remains protected" a compile-time property for identity. Authorization itself still needs tests.
- A gate never loads domain resources or checks permissions against them. It may reject on coarse facts it already holds, such as "no valid credential".
- A provider's session object stops at the gate. The gate maps it to `Actor`; nothing inward imports the provider's types.
- A distinct outage of the identity or policy store is a defect (500), not a `Forbidden` and not anonymous access.
- Callers without a session construct the actor explicitly ([Controllers](./controllers.md#other-callers)); they do not replay a browser session or use a full-access system identity.

## Persistence Enforcement

The application owns the rule, but more than one enforcement point may be necessary. Repository filters, database constraints, RLS, and database functions enforce the declared policy where data is accessed or changed. This is not permission for repository adapters to invent their own role hierarchy.

For an atomic access-sensitive change, protect the authorization-critical preconditions through commit: use guarded writes, transaction-scoped checks/locking, or a purpose-specific database operation. An earlier service check alone is insufficient when a concurrent change could violate the invariant. Define and test the intended ordering of concurrent revocation and mutation.

If a database API is reachable directly, it is a public entrypoint too. Its policies/functions must enforce every applicable guarantee without assuming the caller passed through the application server. Restrict grants/exposure when a function or table is server-only. Browser access is an explicit design choice, not implied by using Supabase in a server repository.

## Permission-Aware UI

Expose only the current user's safe, scoped access result needed for UX. A client can hide or disable controls using that result, but cannot authorize the subsequent mutation. Recheck on the server even when the client submits a role, permission list, or earlier access result.

Keep vendor session objects, role storage encodings, tokens, and policy engine types behind integration boundaries. If Better Auth is adopted, use its supported APIs for the organization behavior it owns; application resource/state rules still apply. Avoid a parallel writable membership authority.

## Verification

Cover anonymous, allowed, denied, unknown permission, revoked membership, wrong organization/scope, and policy-store outage. Invoke protected operations without their usual route middleware and verify they remain protected. Exercise RLS/function entrypoints directly where exposed, and use real database tests for race-sensitive grants and writes.

See [Next.js authentication guidance](https://nextjs.org/docs/app/guides/authentication) for framework-owned entrypoints and [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) for provider enforcement mechanics. These sources own current syntax; this document owns application boundaries.
