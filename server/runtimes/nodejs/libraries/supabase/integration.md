# Supabase Integration: Clients, Storage, Composition

> How Supabase clients enter the layer graph, how storage is exposed as a provider service, and what the composition root provides.

Read the [overview](./README.md) first. Vendor calls below are illustrative; take exact SDK APIs from the installed version's documentation.

## Client Service

```typescript
// shared/infra/supabase/clients.ts
export class SupabaseClients extends Context.Service<SupabaseClients, {
  /** No user identity. Used to verify tokens and for public reads. */
  readonly anonymous: SupabaseClient
  /** Acts as the end user; row-level policy applies. */
  forUser(accessToken: Redacted.Redacted): SupabaseClient
}>()("app/infra/SupabaseClients") {
  static readonly layer = (options: { readonly url: string; readonly publishableKey: string }) =>
    Layer.sync(SupabaseClients, () => /* construct from options per current SDK docs */)
}

// A different service on purpose: it bypasses row-level policy.
export class SupabasePrivileged extends Context.Service<SupabasePrivileged, SupabaseClient>()(
  "app/infra/SupabasePrivileged"
) {
  static readonly layer = (options: { readonly url: string; readonly secretKey: Redacted.Redacted }) =>
    Layer.sync(SupabasePrivileged, () => /* construct from options per current SDK docs */)
}
```

- The layer constructors take normalized options. The composition root passes them from `ServerRuntimeConfig`.
- `forUser` returns a client bound to one access token. It is created per call and never stored on a root service.
- `SupabasePrivileged` is provided only to the layers that need it (an admin provisioning service, a worker). A layer that does not list it as a requirement cannot reach it, which makes privileged use reviewable at the composition root.
- Wrap every SDK call at the adapter: `Effect.promise` for calls that report failure in their result, then branch on the result's `error`. Translate the failures the domain reacts to and die on the rest. Supabase response wrappers and generated types never leave the adapter.

## Request Credentials

A user-scoped call needs the request's verified access token. The `Authentication` gate provides it as a second request-time service beside `CurrentActor`:

```typescript
// shared/kernel/actor.ts
export class CurrentAccessToken extends Context.Service<CurrentAccessToken, Redacted.Redacted>()(
  "app/kernel/CurrentAccessToken"
) {}
```

A method that makes a user-scoped Supabase call requires `CurrentAccessToken`, and that requirement is visible in its type up to the controller. This is deliberate: the compiler shows which operations act with the end user's database identity. Operations that use Effect SQL or the privileged client do not require it. See [auth.md](./auth.md#gate).

## Storage

Storage is a provider service behind an application port. Services and use cases never see Supabase.

```typescript
// shared/infra/storage/object-storage.ts   (server-side port; not part of the browser-safe kernel)
export class ObjectStorage extends Context.Service<ObjectStorage, {
  upload(input: { readonly path: string; readonly file: FileRef; readonly contentType: string }): Effect.Effect<void, StorageUnavailable>
  signedUrl(path: string, ttl: Duration.Input): Effect.Effect<string, StorageUnavailable>
  remove(path: string): Effect.Effect<void, StorageUnavailable>
}>()("app/storage/ObjectStorage") {}
```

`SupabaseObjectStorage.layer({ bucket })` implements it with the storage API of the client it requires. Choose which client deliberately:

| Operation | Client |
| --- | --- |
| User uploads to their own prefix, enforced by bucket policy | User-scoped |
| Server-side processing, background jobs, signed URL issuance after an application authorization check | Privileged, in a narrowly named layer |

Rules:

- Object paths are built by the application from validated identifiers (`profile-images/<profileId>`). Never use a client-supplied file name as a path.
- Bucket policies implement the application's access policy; keep them as reviewed migrations beside the code that depends on them.
- Prefer signed, short-lived URLs over public buckets unless the content is genuinely public.
- For large files, issue a signed upload URL and let the client upload directly ([FormData transport](../../frameworks/nextjs/formdata-transport.md#host-limits)).

### Storage Plus Database

Writing an object and a database row is multi-system work. A use case owns it as a compensating workflow, not a transaction:

```typescript
const execute = Effect.fn("UpdateProfileImage.execute")(function*(command: UpdateProfileImageCommand) {
  const profile = yield* profiles.getByUserId(command.userId)
  const path = `profile-images/${profile.id}`
  yield* storage.upload({ path, file: command.file, contentType: command.contentType })
  yield* profiles.setImagePath(profile.id, path).pipe(
    Effect.onError(() =>
      storage.remove(path).pipe(
        Effect.catch((error) => Effect.logError("profile image compensation failed", error)),
        Effect.annotateLogs({ [APP_ATTRIBUTES.profileId]: profile.id })
      ))
  )
  return path
})
```

- Upload outside any database transaction.
- `profileId` is one more key in the `APP_ATTRIBUTES` constant ([Observability](../../../../core/observability.md#application-attribute-namespace)).
- If compensation can fail and orphans matter, add a reconciliation job that removes unreferenced objects.
- Store the object path, not a URL. Derive URLs when responding.

## Composition

```typescript
const SupabaseLive = Layer.unwrap(Effect.gen(function*() {
  const { supabase } = yield* ServerRuntimeConfig
  return Layer.mergeAll(
    SupabaseClients.layer({ url: supabase.url, publishableKey: supabase.publishableKey }),
    SupabasePrivileged.layer({ url: supabase.url, secretKey: supabase.secretKey })
  )
}))
```

- Provide `SupabasePrivileged` only beneath the specific layers that require it rather than to the whole graph when you want the restriction enforced by types.
- Data-API requests are external effects for transaction purposes ([Transactions](../../../../core/transaction.md), [coexistence](./data-access.md#coexistence)).

## Checklist

- [ ] One `SupabaseClients` service; no ad hoc client construction
- [ ] Privileged client is a separate service required only by named layers
- [ ] User-scoped calls take the token from `CurrentAccessToken`
- [ ] SDK results are unwrapped and translated at the adapter
- [ ] Storage is used through the `ObjectStorage` port with application-built paths
- [ ] Storage plus database writes are a compensating use case with reconciliation where needed
- [ ] Bucket policies and grants are reviewed migrations

## Sources

- [Supabase JavaScript client](https://supabase.com/docs/reference/javascript/introduction)
- [Supabase Storage](https://supabase.com/docs/guides/storage)
- [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys)
