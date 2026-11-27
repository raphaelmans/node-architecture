# Better Auth Integration Convention

Load only when Better Auth is present or selected. Read [runtimes](../runtimes.md) and [security](../security.md). Add [tenancy](../foundations/tenancy.md), [authorization](../security/authorization.md), and [RBAC](../security/rbac.md) for organization/resource access. Its database adapter is selected independently of business persistence; [Effect SQL](effect-sql.md) remains the business query layer and [Supabase](supabase.md) is unnecessary unless also used.

## Native Integration Boundary

- Better Auth owns authentication, credentials, sessions, and its native endpoints. Mount its documented handler on its configured path as a route beside the API: in the route layer for a standalone server, or as its own route file under a host framework. Preserve its status codes, bodies, redirects, cookies, and headers. It is never an API endpoint, never passes through a controller, and never uses the application's error format.
- This provider-managed endpoint boundary does not exempt application-owned features from `handler -> controller -> service/use case -> ports`. A custom business action remains an application capability even when it uses Better Auth.
- Do not consume the request body before the handler, require a session for sign-in, or disable origin/CSRF protections to make setup work. Trusted origins and callback destinations come from validated configuration, never from the request host.
- The application's rate-limit gate does not cover the auth path; apply limits through the provider's supported configuration.
- Password hashing, session tokens, cookie flags, and rotation are the provider's job. Do not hand-roll sessions, cookie helpers, or password utilities beside it.
- Under Next.js, distinguish native handler mounting, authenticated server-component reads, and cookie-mutating server actions. Verify browser cookie propagation for in-process auth calls from current docs.

## Session to Actor

- The auth instance is a service built once from configuration; it holds no per-request state and is safe as a root layer. Better Auth supplies only the `SessionVerifier` layer (`verify(headers)` returning an optional actor) and the gate's security entry, a cookie API key. The `Authentication` key and the one generic gate layer that calls the verifier are core-owned and not redefined; host server code uses the same port.
- The gate's key, security scheme, and unauthorized error are contract; its layer is server infrastructure. Verification is always the provider's server API over the full request headers. Cookie presence, a submitted user id, or a client session object is not verification.
- Absent or expired means unauthenticated. A provider or database failure is a defect and a server error; never read it as anonymous.
- The actor is minimal: stable application identity and kind. Do not copy the provider session, roles, or active organization into it, and never cache an actor or cookie-bound result outside the request.
- With cookie authentication the browser sends credentials automatically, so the gate is not required on the client side (no credential-injecting client middleware). A bearer or API-key scheme for machine clients is a second security entry on the same gate.
- Choose an explicit session freshness and revocation policy, including any provider cookie cache. Session validity is not authorization; current membership and resource permission are checked per operation.

## Organization Policy and Lifecycle

- When the Organization plugin is selected, it owns memberships, invitations, and organization roles. Business repositories must not mutate those records. A focused access service normalizes provider roles and permission results into application values; use server-backed decisions for dynamic roles.
- Branch and resource assignments remain application-owned extensions, not assumed team roles.
- Required delegation, scope, and owner rules must hold at every reachable lifecycle path, including direct native API calls, through supported configuration or hooks. A stricter application wrapper does not secure a weaker native endpoint. If the provider cannot enforce a required invariant, change the exposure or workflow design before shipping.
- A hook is non-Effect host code: it calls a controller through the shared runtime with an explicit actor. Verify its timing, failure, and transaction guarantees; a precheck is not concurrency protection and an after-hook is not an atomic outbox.

## Persistence and Migration

- Select a database adapter supported by the installed version; do not assume one exists for Effect SQL. The auth adapter and Effect SQL may share one database with separate pools.
- One migration history owns each schema object. Generate the auth schema from the selected configuration and plugins and apply it through the pipeline that owns those tables. Application migrations may reference auth tables by foreign key but do not alter them.
- A provider operation is an external effect even on the same database: its adapter uses its own connections and never joins the application's transaction. For work spanning a provider mutation and application writes, design an explicit idempotent workflow with recovery or compensation, or deliver the follow-up through an outbox. Do not claim atomicity you have not proven.
- Existing-user adoption is explicit work: identity references, session replacement, credentials, providers and plugins, memberships, and rollback.

## Client Boundary

The Better Auth client is an auth-specific transport behind focused feature APIs. It keeps its native protocol and is not routed through the generated API client. Keep SDK methods and errors out of presentation components and choose one session-state owner. React/Next.js access-control leaves own UX and private-cache invalidation on sign-in, sign-out, organization, or grant changes; client role checks are display hints only.

## Verify and Sources

Test the real mounted handler: sign-in and sign-out, cookie propagation, redirects, rejected origins, and coexistence with the API mount. Test the verifier and gate through the in-memory API: missing, expired, and revoked sessions are unauthorized; a provider outage is a server error; simultaneous users never see each other's actor. Test native organization endpoints for direct-call policy bypass, role edits, ownership changes, invitation replay, and relevant concurrency. Verify schema generation on a disposable database and recovery of workflows crossing provider and application writes. Mocked SDK calls do not establish these guarantees.

- [Installation](https://better-auth.com/docs/installation)
- [Database adapters](https://better-auth.com/docs/concepts/database)
- [Organization](https://better-auth.com/docs/plugins/organization)
- [Sessions](https://better-auth.com/docs/concepts/session-management)
- [Hooks](https://better-auth.com/docs/concepts/hooks)
- [Next.js](https://better-auth.com/docs/integrations/next)

Inspect installed versions and resolve exact package commands, imports, configuration, schema/migration syntax, handlers, cookie names, and hook guarantees from matching official docs, and Effect middleware and security-scheme APIs from the installed Effect version. Loading this leaf does not authorize installation or migration beyond the user's requested scope.
