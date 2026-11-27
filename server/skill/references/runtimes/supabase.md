# Supabase Integration Convention

Load for Supabase data-API repositories, database functions, or relevant Auth/Storage/Realtime boundaries. Read [runtimes](../runtimes.md), [data-flow](../data-flow.md) for persistence, and [security](../security.md) for identity, credentials, or exposed data. Each Supabase service is an independent choice. Hosting the database on Supabase does not require its data API: [Effect SQL](effect-sql.md) over the connection string is the default business-data path.

## Apply

- Clients are infrastructure services built once from configuration at the composition root; no module constructs a client. A user-bound client is created per call and never stored on a root service.
- The user-scoped client is the ordinary path. The privileged client is a separately named service provided only beneath the layers that require it, so privileged use is reviewable in composition and enforced by types. It is never a fallback for a failed user operation.
- Wrap every SDK call at the adapter, branch on the result's reported failure, translate the failures the domain reacts to by exact code, and let the rest become defects. SDK builders, response wrappers, and generated types never leave the adapter; decode results into application records rather than casting.
- A user-scoped call needs the request's verified access token. The authentication gate provides it as a second request-time requirement beside the current actor, and that requirement is deliberately visible in the port's type up to the controller. Provide it only when some operation makes user-scoped calls; operations using Effect SQL or the privileged client do not require it. If a port must stay identical across a SQL and a data-API implementation, require it in both.
- Choose a data-API repository over Effect SQL when the deployment cannot hold database connections, when the database must enforce row-level policy with the end user's identity, or when the operation already exists as a reviewed database function. It is another layer for the same module-owned port.
- Server repository use does not imply browser CRUD. If direct data access is selected, grants, row-level policy, and functions enforce the complete public contract; restrict weaker paths to server-only operations.
- Represent atomic multi-write work as one purpose-specific repository method implemented by one database function containing every change and precondition. Do not expose a generic SQL RPC or pretend several SDK requests share a transaction. The SQL client's transaction has no effect on data-API calls.
- The function enforces the application-owned atomic contract, including preconditions that can race: recipient identity, eligible membership, scope relationship, invitation state and expiry, owner preservation, and allowed grants. An earlier application check or a caller-supplied authorized flag is insufficient.
- A user-callable function derives identity from the database's verified request context, never from an actor id in its arguments. A server-only privileged function may receive a server-verified actor through a restricted boundary and still enforces its preconditions.
- Prefer invoker execution. Justify elevated execution, set a safe explicit search path, qualify objects, restrict execute grants, and test the privilege boundary. Functions, grants, and policies are reviewed migrations beside the repository that calls them.
- Fail by raising so the whole operation rolls back. Design for ambiguous network outcomes with idempotency. Write required audit and outbox rows inside the same function; storage, email, and other external effects are outside it.
- Data-API and Effect SQL repositories coexist with explicit ownership per operation and schema object. Coordinate work spanning both with one purpose-specific database function or an outbox hand-off; data-API requests are external effects for transaction purposes.

## Auth

- Supabase Auth owns credentials, sessions, token refresh, and email flows. Do not build tokens, cookie helpers, or password hashing beside it, and do not model its flows as API endpoints.
- The authentication gate verifies each request's token with the Auth server or against the project's published keys and provides a minimal actor; it follows the core identity rules but keeps its own gate layer because it also provides the access token. Reading a session from cookies without verification is not authentication. Missing, expired, or invalid is unauthorized; an Auth outage is a defect and a server error.
- Pick cookie or bearer credentials per API and state it in the contract.
- Application roles and memberships live in application tables keyed by the Auth user id and are checked per operation. A valid session with no local role is authorized for nothing. Do not rely on stale token claims.
- Use the PKCE-style flow for server-rendered apps, never the implicit flow that returns tokens in the URL fragment. Confirm and callback routes are host routes mounted beside the API. Validate the post-auth target, build email redirect URLs from the configured origin, keep the provider's redirect allow-list complete per environment, and never reveal account existence.
- Rate-limit auth entrypoints at the provider and, for application-owned auth endpoints, with the rate-limit gate on a strict tier. Keep email templates in version control and apply them through the provider's configuration pipeline.
- When the application adds its own behavior to a flow, that operation is an ordinary endpoint and controller calling a small auth-provider service.
- The Auth user and local records live in different systems. Provision local records in an idempotent use case after verification, triggered from the confirm or callback route through a controller on the shared runtime with an explicit actor, and lazily on first authenticated request, with a reconciliation job. Authorization fails closed until provisioning completes. Privileged user creation is a named provider service with compensation.
- Refresh is the provider integration's job. The gate only verifies the token it is given; host middleware route protection is a navigation convenience.

## Storage

Storage is a provider service behind an application object-storage port. Choose the user-scoped or privileged client deliberately per operation. Build object paths from validated identifiers, never a client file name; store the path, not a URL; prefer signed short-lived URLs; keep bucket policies as reviewed migrations. For files beyond host body limits, a controller issues a signed upload URL and the client uploads directly. Writing an object and a database row is a compensating workflow owned by a use case, never a transaction: upload outside any transaction and add reconciliation when orphans matter.

If Better Auth is adopted, select its database adapter independently and reassess how verified identity reaches row-level policy, Storage, and Realtime. Better Auth sessions are not Supabase access tokens. Do not create competing writable membership authorities.

## Verify and Sources

Exercise actual user-scoped and privileged paths against a local stack or disposable project: direct RPC bypass, forged actor arguments, cross-organization ids, rollback after a mid-function failure, replay, revocation, grant escalation, and concurrency. Confirm result decoding and safe error translation. Through the in-memory API, cover missing, expired, and malformed tokens, an Auth outage, a valid session with no local role, and two simultaneous users never observing each other's actor or token. Cover provisioning replay, partial failure, and reconciliation. Service and use-case tests provide an in-memory layer for the port.

- [Database functions](https://supabase.com/docs/guides/database/functions)
- [PostgREST transactions](https://docs.postgrest.org/en/stable/references/transactions.html)
- [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [API keys](https://supabase.com/docs/guides/getting-started/api-keys)
- [Server-side auth](https://supabase.com/docs/guides/auth/server-side)
- [Storage](https://supabase.com/docs/guides/storage)

Resolve exact SDK, key, SQL-security, schema-exposure, auth-flow, and migration details from matching official documentation. Do not duplicate the vendor manual.
