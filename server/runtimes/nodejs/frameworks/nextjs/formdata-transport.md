# FormData Transport (Next.js)

> Multipart payloads are declared in the contract like any other payload. There is no separate upload transport to configure.

## Contract

```typescript
import { Schema } from "effect"
import { Multipart } from "effect/http"
import { HttpApiEndpoint, HttpApiSchema } from "effect/http-api"

HttpApiEndpoint.post("uploadAvatar", "/avatar", {
  payload: Schema.Struct({
    file: Multipart.SingleFileSchema
  }).pipe(HttpApiSchema.asMultipart()),
  success: Schema.Struct({ url: Schema.String })
})
```

The server parses the multipart body and persists file parts to temporary files that are removed when the request ends. The handler receives a decoded payload whose file fields describe those files. The generated client sends `FormData` for this endpoint.

No transport-specific link, batching rule, or form-data parsing helper is needed.

## Validation Boundary

- The contract validates the wire shape: required parts, text fields, and file presence.
- Size and part-count limits are transport configuration. Set them once for the API and tighten per endpoint where needed; resolve the current limit options from the installed `effect/http` `Multipart` module.
- The controller or service validates business rules: allowed content types for this operation, ownership of the target entity, quotas. Check the actual content, not only the client-declared MIME type, when the file is security-relevant.
- A storage provider service performs the upload ([Supabase storage](../../libraries/supabase/integration.md#storage) is one implementation). The controller passes it a path or stream, not a framework object.

## Host Limits

Next.js and the hosting platform impose their own request body limits ahead of the application, and serverless platforms often cap bodies at a few megabytes. Check the installed version's and platform's limits. For files that can exceed them, do not proxy bytes through the API: have a controller issue a short-lived signed upload URL from the storage provider, let the client upload directly, and confirm the object in a second call.

## Server Actions

A server action that receives `FormData` extracts the fields, decodes them with the same payload schema or a form-specific schema composed from it, then calls the controller through the shared runtime ([Route Handlers](./route-handlers.md#server-actions)).

## Do / Don't

Do:

- Keep upload limits and allowed content types centralized.
- Return declared errors (`FileTooLarge`, `UnsupportedFileType`) so clients can react.
- Store the object first and record it second, with compensation if the record write fails.

Don't:

- Parse multipart bodies in services.
- Trust the file name or declared content type for storage paths or security decisions.
- Hold a database transaction open while uploading.
