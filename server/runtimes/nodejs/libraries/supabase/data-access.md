# Supabase Data-Access Convention

Use when a repository calls Supabase's data API or database functions, or when Supabase Auth, Storage, or Realtime creates a relevant security boundary. It is independent of [Effect SQL](../effect-sql/README.md): an application may use either or both. Hosting PostgreSQL on Supabase does not require the data API.

## When to Choose It

Effect SQL over a direct connection is the default for server repositories: it gives real transactions and schema-decoded queries. Choose a data-API repository when the deployment cannot hold database connections, when the database must enforce row-level policy with the end user's identity, or when the operation already exists as a reviewed database function.

## Repository Boundary

A Supabase repository is another layer for the same module-owned port. It calls the SDK, decodes the result into application records with `Schema`, and translates known provider failures. SDK builders, response wrappers, and generated database types stay inside the layer.

```typescript
// modules/organization/repositories/invitation.repository.ts
export class InvitationRepository extends Context.Service<InvitationRepository, {
  accept(invitationId: InvitationId): Effect.Effect<AcceptedInvitation, InvitationNotAcceptable, CurrentAccessToken>
}>()("app/organization/InvitationRepository") {
  static readonly layerSupabase = Layer.effect(InvitationRepository, Effect.gen(function*() {
    const supabase = yield* SupabaseClients
    const decodeAccepted = Schema.decodeUnknownEffect(AcceptedInvitation)

    const accept = Effect.fn("InvitationRepository.accept")(function*(invitationId: InvitationId) {
      const token = yield* CurrentAccessToken
      const { data, error } = yield* Effect.promise(() =>
        supabase.forUser(token).rpc("accept_invitation", { invitation_id: invitationId }))
      if (error?.code === "P0001") {
        return yield* new InvitationNotAcceptable({ message: "This invitation can no longer be accepted." })
      }
      if (error !== null) {
        return yield* Effect.die(error)
      }
      return yield* decodeAccepted(data).pipe(Effect.orDie)
    })

    return InvitationRepository.of({ accept })
  }))
}
```

- User-scoped calls take the token from `CurrentAccessToken`, so the requirement shows in the port's type ([integration](./integration.md#request-credentials)). If a port must stay identical across a SQL and a data-API implementation, make the method require it in both; the SQL layer simply does not read it.
- The privileged client is a separate service and never a fallback when a user-scoped call fails.
- Map the function's declared failure codes to domain errors by exact code. Every other error dies.
- Decode results; do not cast generated types into application records.
- Using Supabase in a server repository does not authorize browser CRUD. If direct browser access is selected, grants and row-level policy must enforce the complete public contract, and server-only operations must be unreachable through weaker data-API paths.

## Atomic Database Functions

For a multi-write operation that must be atomic, define one purpose-specific repository method and implement it as one database-function call containing every change and precondition ([ADR 0007](../../../../../docs/adr/0007-use-atomic-repository-operations-where-transactions-cannot-be-shared.md)). Do not expose a generic SQL RPC. Each data-API request is its own database transaction and never joins `sql.withTransaction` ([Transactions](../../../../core/transaction.md)).

- The service or use case owns the operation's policy and result contract. The function enforces it at the atomic boundary, including authorization-critical checks that can race: recipient identity, eligible membership, scope relationship, invitation state and expiry, owner preservation, and allowed grants. An earlier application check or a caller-supplied `authorized: true` is insufficient.
- A user-callable function takes identity from the database's verified request context, never from an actor id in its arguments. A server-only privileged function may receive a server-verified actor through a restricted boundary and still enforces its preconditions.
- Prefer invoker execution. If elevated execution is required, justify it, set a safe explicit search path, qualify objects, restrict execute grants, and test the privilege boundary. A function does not automatically inherit table row-level protections.
- Function definitions, grants, and policies are reviewed migrations kept beside the repository that calls them.
- Fail by raising, so the transaction rolls back. Never catch a failure inside the function and return success after partial writes.
- Design for ambiguous network outcomes: make the operation idempotent or give it an idempotency key.
- Write required audit and outbox rows inside the same function. Email, storage, and other external effects are outside it.

## Coexistence

Data-API and Effect SQL repositories can coexist with explicit ownership per operation and per schema object. Work that spans both is one purpose-specific database function or an outbox handoff ([Transactions](../../../../core/transaction.md)).

If adopting Better Auth later, select its database adapter independently and reassess how verified identity reaches row-level policy, Storage, and Realtime. Better Auth sessions are not Supabase access tokens. Avoid two writable membership authorities.

## Verification

Test through the real user-scoped and privileged access paths, against a local Supabase stack or a disposable project: cross-organization ids, direct RPC bypass attempts, forged actor arguments, revocation, unauthorized grants, rollback after a mid-function failure, replay, and concurrent acceptance or last-owner changes. Verify result decoding and error translation. Service and use-case tests provide an in-memory layer for the port.

## Checklist

- [ ] Supabase repository is a layer for an application-owned port and returns decoded application records
- [ ] User-scoped by default; privileged client only in named layers
- [ ] Each atomic multi-write operation is one database function with its preconditions inside
- [ ] Identity comes from verified context, not arguments
- [ ] Functions, grants, and policies are reviewed migrations
- [ ] Declared failure codes map to domain errors; everything else dies
- [ ] No operation mixes data-API calls and `sql.withTransaction` expecting atomicity

## Sources

- [Supabase database functions](https://supabase.com/docs/guides/database/functions)
- [PostgREST transaction semantics](https://docs.postgrest.org/en/stable/references/transactions.html)
- [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys)

Resolve exact SDK calls, credential taxonomy, SQL security syntax, grants, schema exposure, and migrations from matching official documentation.
