# Security Slice

Use this slice for authentication gates, sessions, authorization, cookies, trusted origins and redirects, Supabase keys and RLS, secret handling, rate-limit identity, error safety, and Next.js security configuration.

## Authentication and Authorization

Load [capability authorization](security/authorization.md) for operation/resource rules and [RBAC](security/rbac.md) when roles grant permissions. Add [tenancy](foundations/tenancy.md) for organization membership/scope. For provider mechanics load [Better Auth](runtimes/better-auth.md) or [Supabase](runtimes/supabase.md) only when selected.

Authentication establishes an actor. Authorization decides whether that actor may perform the requested operation.

- A transport gate is contract middleware declared on a group or endpoint. Its key, security scheme, and error are contract; its layer is server infrastructure. The authentication gate verifies the credential and provides the current actor to the request. Core owns its key and one generic layer; a provider supplies only the session-verifier layer and the security entry that documents the credential. Supabase is the exception: its gate verifies a bearer token itself and keeps its own layer because it also provides the caller's access token.
- A gate may reject on coarse facts it already holds. It never loads domain resources or checks permissions against them.
- The controller decides whether this actor may run this operation, or delegates to the service or use case that owns the rule. Services own reusable resource policy; use cases own policy spanning their workflow.
- Repositories never own authorization policy; scoped queries, constraints, row-level policy, and database functions enforce the application-owned rule at the data boundary, including directly exposed APIs and race-sensitive transitions.
- Because the actor is a typed requirement, protected code cannot run for a caller that provided none. That covers identity only; authorization still needs tests.

## Session Boundary

- A narrow core-owned session-verifier port (`SessionVerifier.verify(headers)` over standard web `Headers`, returning an optional actor) uses the provider's server-side verification. The generic gate layer and host server code (`requireActor`) share it.
- Absent or expired means unauthenticated. A provider or database outage is a defect and a server error; never read it as anonymous access.
- The actor is minimal: a stable application identity and kind. Do not copy provider sessions, roles, or active organization into it, and never cache an actor or cookie-bound result outside the request. Roles and memberships are read per operation from current data.
- Provider session objects stop at the gate; nothing inward imports provider types.
- Password hashing, session tokens, cookie flags, rotation, and refresh are the provider's job. Do not hand-roll them beside a selected provider.
- Choose an explicit session freshness and revocation policy. Session validity is not authorization; an active organization is selection state, never a grant.
- Callers without a session construct an explicit actor. None replays a browser session or uses a full-access system identity.

## Supabase Keys and RLS

- The user-scoped client is the ordinary path. The privileged secret-key client is a separately named service required only by narrowly authorized layers, so its use is reviewable at the composition root, and it is never a fallback for a failed user operation.
- Never expose a secret/service-role key to the client; it bypasses row-level policy.
- Treat legacy credential names in an existing project as migration compatibility; retrieve Supabase's current key taxonomy before implementation.
- Row-level policy implements the same application policy as a second line of defense. Enable and test it for browser/user-scoped access; a publishable key protects nothing without policy.
- A direct SQL connection carries no end-user identity. If the database enforces row-level policy, inspect the role the pool connects as and test that path.

Declare secrets only in the server runtime configuration schema as redacted values. Layers receive the one value they need from the composition root; application code never reads the environment.

## Redirects and Request Trust

Build OAuth, PKCE-style, and other security-sensitive redirects from a validated application origin. Accept only a relative path or an origin allow-listed in validated configuration as a post-auth target; never redirect to an arbitrary redirect parameter. Confirm and callback routes are host routes mounted beside the API because they set cookies and redirect. Public sign-up, magic-link, and recovery requests must not reveal account existence; sign-in failures use one generic message.

Do not derive trusted hosts or client addresses from forwarded headers unless a configured trusted-proxy boundary validated them. CORS origins come from validated configuration; never reflect an arbitrary origin with credentials. Never treat a client-supplied trace or correlation value as identity or as a rate-limit key.

## Error and Secret Safety

- Only declared public errors reach a client, with exactly their declared fields. Defects produce an empty server error and a logged cause. Reviewing public error fields is the audit surface.
- To hide existence from an unauthorized actor, fail with the resource's not-found error.
- Translate provider failures at the adapter by exact code and let the rest die; public messages are literals or built from validated values, never from a stringified cause.
- Secrets are redacted from the moment they are decoded and unwrapped only at the call that needs them. Never log tokens, authorization or cookie headers, session ids, request bodies, or invitation tokens.
- Sensitive endpoints select a stricter rate-limit tier; provider-managed auth paths use the provider's own limits because the application gate does not cover them. Fail closed on a limiter-store outage for auth and sensitive tiers.
- Security- and compliance-relevant actions go to a durable audit trail, not to logs or analytics; membership and grant changes record actor, target, scope, and changed grants.

## Uploads

Multipart payloads are declared in the contract. Size and part-count limits are transport configuration set once; the controller or service validates business rules such as allowed content types, ownership, and quotas, checking actual content rather than the declared type when it is security-relevant, and returns declared errors for oversize or unsupported files. Build storage paths from validated identifiers, never a client file name. For files beyond host limits, issue a short-lived signed upload URL after an application authorization check. Never hold a transaction open while uploading.

## Next.js and HTTP Baseline

- Set security headers once: in the host's configuration when a host renders pages (the route layer then adds only what the host does not, such as CORS), otherwise in the route layer. Do not set the same header in both.
- Baseline headers on every path: `nosniff`, referrer, permissions, and cross-origin opener and resource policies; add HSTS and a centralized, strict CSP in production, expanding only required origins and revisiting `unsafe-inline`/`unsafe-eval`.
- Use redirects for canonical path migrations and rewrites for compatibility aliasing, documenting each rule's intent; explicitly constrain remote image origins. Policy may differ by environment, but defaults stay safe and production never disables critical headers. The framework configuration file runs outside the layer graph; read its few values there consistently with the configuration boundary.
- A layout, proxy, or middleware route check is a navigation convenience. Protect data where it is read.

## Review Checklist

- Gates authenticate and admit; controllers and services authorize.
- Unauthenticated and provider-outage outcomes remain distinguishable.
- The actor is minimal, provider-independent, and never cached across requests.
- Cookie, origin, redirect, and proxy trust policies are explicit and configuration-driven.
- User-scoped and privileged Supabase clients are separate services; privileged use is visible in composition.
- Row-level policy and privileged bypass paths are tested through real access paths.
- Secrets are redacted values and cannot reach logs or public errors.
- Security headers and upload limits match the deployed host.

## Official Implementation References

- [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Better Auth session management](https://better-auth.com/docs/concepts/session-management)

Supabase and Better Auth are independent documented authentication integrations. Their selected-version docs own credential labels, session, origin, plugin, and handler mechanics; Effect's installed version owns middleware and security-scheme APIs.

## Derivation Sources

Derived from core errors and rate limits, Better Auth, Supabase auth/integration, and Next.js security/FormData guidance. Exact paths and fingerprints are maintained outside the portable skill package.
