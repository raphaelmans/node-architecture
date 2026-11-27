# Capability Authorization Convention

Load for actor, resource ownership, membership, and operation-access rules. Read [security](../security.md); add [tenancy](../foundations/tenancy.md) for tenant boundaries and [RBAC](rbac.md) only when roles grant permissions.

## Apply

- A transport gate is the admission step of any entrypoint: it verifies the credential and provides the current actor. For contract endpoints it is contract middleware. Core owns the `Authentication` key and one generic gate layer, which verifies through the `SessionVerifier.verify(headers)` port; the selected provider supplies only that verifier layer and the security entry, and host code (`requireActor`) uses the same port. A gate may reject on coarse facts it already holds; it never loads domain resources or checks permissions against them. Provider sessions stop at the gate.
- The controller decides whether this actor may run this operation, or delegates to the service or use case that owns the rule, then calls one application operation. The one permitted controller pre-step is resolve the target, `access.require`, then the one operation. Services own reusable resource rules; use cases own workflow rules. Extract a focused access-policy service with real and test layers only when reuse justifies it, not a universal policy engine for one ownership check.
- The current actor is a typed requirement, so protected code cannot run for a caller that provided none. That is a compile-time property for identity only; authorization still needs tests.
- Resolve actual resource ownership, organization, scope, and relevant state. Require all applicable permissions and invariants. Deny unknown, absent, revoked, and out-of-scope grants.
- Fail with declared public errors: forbidden, or the resource's not-found error where existence is sensitive, applied consistently including lists and counts. An identity or policy-store outage is a defect and a server error, never a denial and never anonymous access. Fail closed.
- Every entrypoint kind except a provider-managed endpoint (contract endpoint, foreign-protocol route, in-process host call), and every agent tool or workflow activity doing business work, reaches the same rules by calling the controller; callers without a session construct the actor explicitly. Server rendering authorizes data before serialization. None replays a browser session or uses a full-access system identity. A server caller or hidden route is not proof of authorization.
- Protect race-sensitive preconditions through commit using guarded writes, transaction checks/locking, or an atomic database operation. Specify ordering semantics for concurrent revocation and mutation.
- Repositories, RLS, constraints, and database functions enforce the application-owned policy at the data boundary; they do not invent a second policy. Directly exposed database APIs must enforce the full public contract or be restricted to the intended trusted caller.
- Expose only safe scoped access results for client UX. Recheck operations server-side; do not accept a client's earlier result, role list, or `authorized` flag as evidence.

If Better Auth is adopted, delegate the organization lifecycle it owns through supported APIs while retaining application resource rules. Keep one authoritative membership writer and avoid vendor types in application contracts.

## Verify

Cover anonymous/allowed/denied/outage cases, unknown permission, wrong tenant/scope, revoked membership, direct controller invocation without the usual gate, and direct database/API bypass attempts. Test race-sensitive transitions against real persistence.

## Official Sources

- [Next.js authentication](https://nextjs.org/docs/app/guides/authentication)
- [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)

Derive framework/provider enforcement mechanics from matching documentation; the application owns the policy and observable behavior.
