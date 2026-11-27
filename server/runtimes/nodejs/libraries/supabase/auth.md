# Supabase Authentication

> Supabase Auth owns credentials, sessions, and email flows. The application verifies each request's session in the `Authentication` gate and works with a plain `Actor` from there on.

Read the [overview](./README.md) and [integration](./integration.md) first. This guide keeps the durable rules. Take SDK calls, cookie handling, dashboard settings, and email-template variables from the installed versions' official documentation; they change between releases.

## Ownership

| Concern | Owner |
| --- | --- |
| Passwords, magic links, OAuth, token issue and refresh, email delivery | Supabase Auth |
| Session cookie refresh on navigation | Host framework integration documented by Supabase |
| Verified session to `CurrentActor` | `Authentication` gate layer |
| Application roles, memberships, permissions | Application tables and services ([RBAC](../../../../core/rbac.md), [Tenancy](../../../../core/tenancy.md)) |
| Local user provisioning after verification | An application use case |

Do not build session tokens, cookie helpers, or password hashing beside Supabase Auth.

## Gate

The identity part follows the core gate ([Authorization](../../../../core/authorization.md#mapping-onto-effect)): verify the credential, fail with `Unauthorized`, provide `CurrentActor`. The Supabase gate differs only by also providing `CurrentAccessToken`, so it keeps its own layer.

```typescript
// shared/infra/gates/authentication.ts
export const AuthenticationLive = Layer.effect(Authentication, Effect.gen(function*() {
  const supabase = yield* SupabaseClients
  return Authentication.of({
    bearer: Effect.fn(function*(httpEffect, { credential }) {
      // Verify with the Auth server. Illustrative call: resolve from current SDK docs.
      const { data, error } = yield* Effect.promise(() =>
        supabase.anonymous.auth.getUser(Redacted.value(credential)))
      if (error !== null && (error.status ?? 500) >= 500) {
        return yield* Effect.die(error)
      }
      if (data.user === null) {
        return yield* new Unauthorized({ message: "Sign in to continue." })
      }
      const actor = new Actor({ userId: UserId.make(data.user.id), kind: "user" })
      return yield* httpEffect.pipe(
        Effect.provideService(CurrentActor, actor),
        Effect.provideService(CurrentAccessToken, credential)
      )
    })
  })
}))
```

The gate key in `shared/kernel/gates.ts` declares `provides: CurrentActor | CurrentAccessToken`, the security scheme, and `Unauthorized`.

- Verify the token with the Auth server or by validating its signature against the project's published keys. Reading a session object from cookies without verification is not authentication.
- Roles and memberships are read per operation from application data, not copied from token claims that may be stale.
- **Bearer or cookie.** With a browser on the same site, the session lives in cookies managed by Supabase's server-side integration; declare a cookie security scheme and resolve the session from request cookies in the gate. With a separate API origin or native clients, the client sends the access token as a bearer credential. Pick one per API and state it in the contract.
- Provide `CurrentAccessToken` only when some operation makes user-scoped Supabase calls ([integration](./integration.md#request-credentials)).

## Authorization Fails Closed

Supabase Auth says who the user is. The application decides what they may do.

- Application roles live in application tables keyed by the Auth user id. A user with a valid session and no local role or membership is authorized for nothing.
- Role and membership checks happen in the controller or the service it calls, per operation ([Authorization](../../../../core/authorization.md)).
- If row-level policy is also used, it implements the same application policy. It is a second line of defense, not a competing model.

## Auth Flows

Sign-in, sign-up, magic-link, recovery, and OAuth endpoints are provider-managed behavior. Prefer the provider's client and documented server routes for them. Do not model them as `HttpApiEndpoint`s.

When the application must add its own behavior to a flow (for example an invite-only sign-up), that operation is an ordinary endpoint and controller that calls a small `AuthProvider` service wrapping the needed Supabase Auth call. The provider service translates the failures the product reacts to into declared errors and dies on the rest.

Durable rules for those flows:

- **Use the PKCE-style flow for server-rendered apps.** Email links carry a token hash that a server route verifies and exchanges for a session; OAuth returns a code that a server route exchanges. Do not use the implicit flow that returns tokens in the URL fragment.
- **Confirm and callback routes are host routes**, mounted beside the API, because they set cookies and redirect. They call the provider, run any application follow-up through a controller, then redirect.
- **Validate the post-auth redirect target.** Accept only a relative path or an allow-listed origin from validated configuration. Never redirect to an arbitrary `redirect` parameter.
- **Build email redirect URLs from the configured application origin**, never from the request host. The provider's allow-list of redirect URLs must include each environment's confirm and callback paths.
- **Do not reveal account existence.** Public sign-up, magic-link, and recovery requests return the same accepted response whether or not the email is registered. Sign-in failures use one generic message.
- **Rate-limit auth entrypoints** at the provider and, for application-owned auth endpoints, with the `RateLimit` gate on a strict tier.
- **Keep email templates in version control** and apply them through the provider's CLI or configuration pipeline.

## Local Provisioning

The Auth user and the application's local records (profile, role, personal workspace) live in different systems and cannot be created atomically.

- Provision local records in a use case that runs after verification, keyed by the Auth user id, and make it idempotent: running it twice yields the same state.
- The confirm or callback route triggers it by calling a controller method through the shared runtime with an explicit actor built from the verified user ([Calling Services From Host Code](../effect-platform/README.md#calling-services-from-host-code)). The host route never calls the use case directly. Provision again lazily on first authenticated request if records are missing. A reconciliation job repairs users whose provisioning failed.
- Until provisioning completes, authorization fails closed.
- Trusted creation of a user on someone's behalf (an admin invite) uses the privileged client inside a named provider service. If the local write fails after the Auth user is created, compensate by removing the Auth user, and record a repair task if the compensation also fails.

## Session Refresh

Access tokens are short-lived. Refresh is the provider integration's job, performed in host middleware or by the client SDK as Supabase documents for the selected framework. The API gate only verifies the token it is given and returns `Unauthorized` when it has expired; the client refreshes and retries. A route-protection check in host middleware is a navigation convenience and does not replace the gate or per-operation authorization.

## Verification

- Through the in-memory `HttpApi` test: no token, expired token, and malformed token give `401` with the `Unauthorized` tag; an Auth outage gives `500`; a valid session with no local role is refused by a protected operation.
- Against a real project or local Supabase stack: sign-up confirmation, magic link, recovery, OAuth callback, redirect allow-listing, and sign-out.
- Provisioning: replay, partial failure, and reconciliation.
- Two simultaneous users never observe each other's actor or token.

## Checklist

- [ ] Session verified in the `Authentication` gate on every request
- [ ] Auth outage dies; only genuine absence or expiry is `Unauthorized`
- [ ] Actor is minimal; roles come from application data per operation
- [ ] PKCE-style confirm and callback routes are host routes with validated redirect targets
- [ ] Redirect URLs are built from the configured origin and allow-listed at the provider
- [ ] Public auth requests do not reveal account existence
- [ ] Local provisioning is idempotent, with reconciliation, and authorization fails closed until it completes
- [ ] Privileged user creation is a named provider service with compensation

## Sources

- [Supabase Auth](https://supabase.com/docs/guides/auth)
- [Server-side auth](https://supabase.com/docs/guides/auth/server-side)
- [PKCE flow](https://supabase.com/docs/guides/auth/sessions/pkce-flow)
- [Redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls)
- [Email templates](https://supabase.com/docs/guides/auth/auth-email-templates)
