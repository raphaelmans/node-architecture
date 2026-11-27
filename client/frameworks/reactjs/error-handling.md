# Error Handling (React): Normalized Error + Facade

Standardize client error handling so UI code does **not** depend on Effect, HTTP, or provider error types.

Core contract lives in `client/core/error-handling.md`.

## Purpose

- consistent UX (messages, retry, toasts)
- transport swap-ability
- simpler tests (fixtures are `AppError` instances)

## What React Code Receives

Normalization already happened below React. The runner converts every failed call into an `AppError` and rejects the Promise with it; TanStack Query hands that value to hooks and components. The flow is drawn in [Where Normalization Happens](../../core/error-handling.md#where-normalization-happens).

Register the error type once so no hook needs a generic argument:

```ts
// src/common/errors/react-query.d.ts
import type { AppError } from "@/common/errors/app-error";

declare module "@tanstack/react-query" {
  interface Register {
    defaultError: AppError;
  }
}
```

React code never calls `toAppError`, never inspects a `Cause`, and never checks `instanceof` on an Effect or HTTP error. The one allowed `instanceof` is narrowing `error.cause` to a declared contract error class to read a typed field.

## Facade (Recommended)

Provide a small API for the rest of the app:

- `message(appErr) -> string`
- `retryable(appErr) -> boolean` (`kind === "network"`)
- `applyToForm(appErr, setError, tagToField)` (react-hook-form)
- `fromUnknown(err) -> AppError` for errors thrown by local callbacks that did not come through a feature API; it returns an existing `AppError` unchanged and wraps anything else as `kind: "unexpected"`
- optional `reportUnhandled(error)` delegated to the framework error boundary

## Usage Guidelines

### React Query hooks

- Hooks receive `AppError` rejections from feature APIs and pass them through unchanged.
- Non-API adapters (provider auth SDKs, realtime, storage) construct `AppError` at their own boundary before exposing an error to hooks.
- Presentation components never check provider-specific error types.

```tsx
const query = useQueryUser(id);

if (query.error?._tag === "UserNotFound") return <UserNotFoundState />;
if (query.error) return <ErrorState message={query.error.message} onRetry={query.refetch} />;
```

### Forms (react-hook-form)

- Field validation comes from the form schema before submit.
- On submit error, map a field-bound declared error by `_tag` with `setError(field, ...)`.
- Otherwise show `error.message` in the root error or a toast. Non-declared kinds already carry safe generic text.

```ts
const tagToField = { EmailAlreadyRegistered: "email" } as const;

onError: (error) => applyToForm(error, form.setError, tagToField);
```

### Global handling (optional)

- Let the framework error boundary report unhandled render/runtime exceptions through `AppLogger`/Sentry.
- Do not blanket-report QueryClient failures; the API runner already owns the operational record.
- A global handler may react to `Unauthorized` by starting the session-expired flow. Avoid other UI-specific behavior globally; forms need local mapping.

## Toasts (Generic, Not Provider-Tied)

Do not bind feature code to a toast library. Use a small toast contract.

Runtime placement (Next.js convention):

```text
src/common/toast/
  types.ts
  provider.ts
  adapters/
    <toast-lib>.ts
```

Minimal contract example:

```ts
export type ToastVariant = "success" | "error" | "info" | "warning";

export type ToastOptions = {
  title?: string;
  description?: string;
  durationMs?: number;
  variant?: ToastVariant;
};

export interface ToastFacade {
  show(opts: ToastOptions): void;
}
```

## `useCatchErrorToast` (Recommended Helper)

This wraps an async operation and:

- on success: shows a toast using the provided toast options
- on failure: obtains the `AppError` (via `fromUnknown`), shows an error toast with its message, and returns its `_tag` and `message` as a plain result

### Result type

```ts
export type AsyncResult<T> =
  | { ok: true; data: T }
  | { ok: false; _tag: string; message: string };
```

### Signature

```ts
export function useCatchErrorToast(): <T>(
  fn: () => Promise<T>,
  successToast?: ToastOptions,
) => Promise<AsyncResult<T>>;
```

### Example

```ts
const catchErrorToast = useCatchErrorToast();

const onSubmit = async (data: ProfileFormShape) => {
  await catchErrorToast(
    async () => {
      await updateMut.mutateAsync(toUpdateProfilePayload(data));
      await onSubmitInvalidateQueries();
    },
    { description: "Profile updated successfully!", durationMs: 2500 },
  );
};
```

The failure branch is the same plain `{ ok: false, _tag, message }` shape a server action returns for a declared failure. Read the returned result only when the caller reacts to a specific `_tag`; the error toast has already been shown.

Notes:

- `useCatchErrorToast` uses the toast facade (`ToastFacade.show`) under the hood, so it stays toast-library-agnostic.
- Success toast fires only after the wrapped async callback resolves (for example after mutation + awaited invalidation).

## Do / Don't

Do:

- Branch on `_tag` for product reactions and on `kind` for classes of failure
- Display only `AppError.message`
- Use facade helpers for consistent UX
- Keep error handling separate from boundary-owned operational reporting

Don't:

- Import `effect` or inspect Effect error types in hooks or components
- Call `toAppError` above the API runner
- Put async error objects into Context to share them
- Import Sentry directly or report the same handled error at multiple layers
