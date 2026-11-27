# Forms (react-hook-form + StandardForm)

> React-specific conventions for implementing forms using `react-hook-form` and StandardForm components.

Schema validation and form-schema composition live in `client/core/validation-schema.md`. This doc covers what is specific to React Hook Form.
Server-state ownership patterns live in `client/frameworks/reactjs/server-state-patterns-react.md`.

## Overview

Form handling uses:

- **Effect `Schema`** for validation (no Zod)
- **react-hook-form** for form state management
- **@hookform/resolvers** Standard Schema resolver, fed by `Schema.toStandardSchemaV1`
- **StandardForm** components for consistent UI

```
Form schema (Effect Schema)          features/<feature>/schemas.ts
        |
        v
resolver (built once in schemas.ts)  useForm in the feature component
        |
        v
StandardFormProvider                 form context + layout
        |
        v
StandardForm* components             Input, Select, Textarea, Field, ...
```

## Form State Subscriptions

React Hook Form uses a Proxy-based subscription model for `formState`. Read every state value needed by the render unconditionally so React Hook Form can subscribe to it. Destructuring is the preferred style because it makes those subscriptions visible:

- ✅ `const { isSubmitting } = form.formState`
- ✅ `disabled={form.formState.isSubmitting}` when it is read unconditionally during render
- ❌ `condition && form.formState.isValid` when `isValid` is not read on every render

**Convention:** Destructure form helpers for readable dependencies and stable effect dependency lists.

- ✅ `const { setValue, reset } = form`
- ❌ `form.setValue(...)`

Helper methods such as `setValue` and `reset` are not Proxy subscriptions; destructuring them is a readability convention, not a correctness requirement.

## Schema Architecture

### Three Layers

```
Contract payload schema (shared)
       |
       v  Schema.Struct({ ...Payload.fields, <UI overrides and UI-only fields> })
Form schema (UI-specific)
       |
       v  typeof FormSchema.Encoded  -> field values (what inputs hold)
          typeof FormSchema.Type     -> submit value (after decoding)
```

A form's field values are the schema's `Encoded` side and the submit handler receives its `Type` side. They are the same type unless a field transforms (for example `""` to `undefined`, or a numeric string to a number). Pass both to `useForm<Values, unknown, Shape>` so inputs and the submit handler are typed separately.

How to compose the form schema from the contract payload (overrides, messages, cross-field filters, the payload builder) is owned by [Schema Validation](../../core/validation-schema.md#composition-example).

### Resolver

Wrap the bridge once so features do not repeat it:

```typescript
// src/common/forms/schema-resolver.ts
import { standardSchemaResolver } from "@hookform/resolvers/standard-schema";
import { Schema } from "effect";
import type { FieldValues, Resolver } from "react-hook-form";

export const schemaResolver = <S extends Schema.Codec<any, any>>(
  schema: S,
): Resolver<S["Encoded"] & FieldValues, unknown, S["Type"]> =>
  standardSchemaResolver(Schema.toStandardSchemaV1(schema)) as Resolver<
    S["Encoded"] & FieldValues,
    unknown,
    S["Type"]
  >;
```

Build the resolver once, at module scope, beside the schema, and export it. `schemaResolver(...)` inside a component creates a new resolver on every render. Use `useMemo(() => schemaResolver(schema), [schema])` only when the schema itself depends on props or state.

### Form Schema Definition

```typescript
// src/features/profile/schemas.ts
import { Schema } from "effect";
import { UpdateProfilePayload } from "@/lib/modules/profile/shared/contracts";
import { schemaResolver } from "@/common/forms/schema-resolver";
import { emptyToUndefined } from "@/common/forms/schemas";
import { ImageAssetSchema } from "./image-upload.schema";

const Phone = Schema.String.check(
  Schema.isPattern(/^\+?[0-9 ]{7,}$/, { message: "Enter a valid phone number." }),
);

// Compose the contract payload with UI messages and UI-only fields.
export const ProfileFormSchema = Schema.Struct({
  ...UpdateProfilePayload.fields,
  displayName: Schema.String.check(
    Schema.isMinLength(1, { message: "Display name is required." }),
  ),
  phoneNumber: emptyToUndefined(Phone),
  imageAsset: ImageAssetSchema,
});

export type ProfileFormValues = typeof ProfileFormSchema.Encoded; // field values
export type ProfileFormShape = typeof ProfileFormSchema.Type; // submit value

export const profileFormResolver = schemaResolver(ProfileFormSchema);

// UI-only fields never cross the feature API boundary.
export const toUpdateProfilePayload = (
  form: ProfileFormShape,
): typeof UpdateProfilePayload.Type =>
  Schema.decodeUnknownSync(UpdateProfilePayload)({
    displayName: form.displayName,
    phoneNumber: form.phoneNumber,
  });
```

### UI-Only Schema

```typescript
// src/features/profile/image-upload.schema.ts
import { Schema } from "effect";

export const ImageAssetSchema = Schema.Struct({
  file: Schema.optional(Schema.instanceOf(File)),
  url: Schema.String,
});

export type ImageAsset = typeof ImageAssetSchema.Type;
```

### Cleared Inputs ("" -> undefined)

Controlled inputs emit an empty string when a user clears a field. If the contract treats the field as optional, normalize `""` to `undefined` in the form schema.

```typescript
// src/common/forms/schemas.ts
import { Schema, SchemaTransformation } from "effect";

export const emptyToUndefined = <S extends Schema.Codec<any, string>>(schema: S) =>
  Schema.String.pipe(
    Schema.decodeTo(
      Schema.UndefinedOr(schema),
      SchemaTransformation.transform({
        decode: (value: string) => (value.trim() === "" ? undefined : value),
        encode: (value: string | undefined) => value ?? "",
      }),
    ),
  );
```

The input holds a string (`Encoded`); the submit value is `string | undefined` (`Type`). Use it only for fields where an empty string means "not provided".

### Server Errors on Fields

Field-level validation comes from the form schema, before the request. The server's 400 response carries no field detail. A business rule tied to a field arrives as a declared error; map its `_tag` in the submit handler or the mutation's `onError`:

```typescript
onError: (error) => {
  if (error._tag === "EmailAlreadyRegistered") {
    setError("email", { message: error.message });
    return;
  }
  setError("root", { message: error.message });
}
```

See [Client Error Handling](../../core/error-handling.md).

## StandardForm Components

### Component Hierarchy

```
src/components/form/
├── StandardFormProvider.tsx    # Form wrapper with layout context
├── StandardFormError.tsx       # Root error display
├── fields/
│   ├── StandardFormInput.tsx   # Text inputs
│   ├── StandardFormSelect.tsx  # Select dropdowns
│   ├── StandardFormTextarea.tsx
│   ├── StandardFormCheckbox.tsx
│   └── StandardFormField.tsx   # Composition wrapper
├── context.tsx                 # Layout context
├── types.ts                    # Shared types
└── index.ts                    # Barrel export
```

### StandardFormProvider

```typescript
<StandardFormProvider
  form={form}
  onSubmit={onSubmit}
  onError={onError}        // Optional validation error handler
  layout='vertical'        // 'vertical' | 'horizontal' | 'inline'
  className='space-y-4'
>
  {children}
</StandardFormProvider>
```

### StandardFormInput

```typescript
<StandardFormInput<FormType>
  name='email'              // Type-safe field name
  label='Email'
  placeholder='john@example.com'
  type='email'              // 'text' | 'email' | 'password' | 'number' | 'tel' | 'url'
  required
  disabled={isSubmitting}
  description='Your work email'
  size='default'            // 'sm' | 'default' | 'lg'
  layout='vertical'         // Override provider layout
/>
```

### StandardFormSelect

```typescript
<StandardFormSelect<FormType>
  name='role'
  label='Role'
  placeholder='Select role'
  options={[
    { label: 'Admin', value: 'admin' },
    { label: 'Member', value: 'member' },
  ]}
  emptyOptionLabel='None'   // Optional empty option
  required
/>
```

### StandardFormField (Composition)

For custom/complex fields:

```typescript
<StandardFormField<FormType>
  name='avatar'
  label='Profile Picture'
  description='Max 5MB'
>
  {({ field, disabled }) => (
    <FileUploader
      value={field.value}
      onChange={field.onChange}
      disabled={disabled}
      accept='image/*'
      maxSize={5 * 1024 * 1024}
    />
  )}
</StandardFormField>
```

### StandardFormError

```typescript
// Displays form.formState.errors.root
<StandardFormError className='mb-4' />

// Set root error
form.setError('root', { message: 'Failed to save. Please try again.' })
```

## Form Setup Pattern

### Basic Form

```typescript
// src/features/profile/components/profile-form.tsx
'use client'

import { useForm } from 'react-hook-form'
import {
  StandardFormProvider,
  StandardFormError,
  StandardFormInput,
} from '@/components/form'
import { profileFormResolver, type ProfileFormShape, type ProfileFormValues } from '../schemas'

export default function ProfileForm() {
  const form = useForm<ProfileFormValues, unknown, ProfileFormShape>({
    resolver: profileFormResolver,
    mode: 'onSubmit',
    defaultValues: {
      displayName: '',
      phoneNumber: '',
    },
  })

  const { isSubmitting } = form.formState

  const onSubmit = async (data: ProfileFormShape) => {
    // Handle submission
  }

  return (
    <StandardFormProvider form={form} onSubmit={onSubmit}>
      <StandardFormError />
      <StandardFormInput<ProfileFormShape>
        name='displayName'
        label='Display Name'
        required
      />
      <StandardFormInput<ProfileFormShape>
        name='phoneNumber'
        label='Phone'
        type='tel'
      />
      <Button type='submit' disabled={isSubmitting}>
        Save
      </Button>
    </StandardFormProvider>
  )
}
```

### Form with Server Data

```typescript
// src/features/profile/components/profile-form.tsx
type UseProfileFormSyncFromQueryDataArgs = {
  data: Profile | undefined;
  reset: UseFormReset<ProfileFormValues>;
};

function useProfileFormSyncFromQueryData({
  data,
  reset,
}: UseProfileFormSyncFromQueryDataArgs) {
  useEffect(() => {
    if (!data) return;

    reset({
      displayName: data.displayName,
      phoneNumber: data.phoneNumber ?? "",
    });
  }, [data, reset]);
}

export default function ProfileForm() {
  const profileQuery = useQueryProfileCurrent();

  const form = useForm<ProfileFormValues, unknown, ProfileFormShape>({
    resolver: profileFormResolver,
    mode: "onSubmit",
    defaultValues: {
      displayName: "",
      phoneNumber: "",
    },
  });

  const { isSubmitting } = form.formState;
  const { reset } = form;

  useProfileFormSyncFromQueryData({
    data: profileQuery.data,
    reset,
  });

  if (profileQuery.isLoading) {
    return <ProfileFormSkeleton />;
  }

  return (
    <StandardFormProvider form={form} onSubmit={onSubmit}>
      {/* ... */}
    </StandardFormProvider>
  );
}
```

Why this pattern:

- single responsibility: sync logic is isolated in one hook
- testability: `useProfileFormSyncFromQueryData` can be unit tested independently
- explicit sequencing: external data (`query.data`) is the source of truth for edit/update defaults
- `useForm` also supports `values`/`resetOptions`; this architecture standardizes explicit `reset(...)` on external data changes for clearer submit/refetch sequencing in edit/update forms

### Async Options + Select Defaults

If a select depends on async options (e.g. provinces/cities) and the record data is also async, do not mount the form until both inputs are ready. Mount a child form with resolved defaults so no render occurs between data readiness and an effect-driven `reset`.

```typescript
function EditScreen() {
  if (!record || !options) return <FormSkeleton />

  return (
    <HydratedForm
      key={record.id}
      defaultValues={resolveDefaults(record, options)}
    />
  )
}

function HydratedForm({ defaultValues }: { defaultValues: FormValues }) {
  const form = useForm<FormValues>({
    resolver: formResolver, // built once beside the schema
    defaultValues,
  })

  return (
    <StandardFormProvider form={form} onSubmit={onSubmit}>
      {/* ... */}
    </StandardFormProvider>
  )
}
```

If the same mounted form must react continuously to external values, use React Hook Form's reactive `values` option with deliberate `resetOptions`, or retain the dedicated `reset` synchronization hook. Choose one hydration strategy per form.

### Form with Mutation

Two orchestration patterns are valid:

- Hook-owned invalidation (preferred default)
- Component-coordinator sequencing through a named `useMod*Sync` operation (allowed for route-local orchestration)

#### Variant A: Hook-Owned Invalidation (Preferred)

```typescript
// src/features/profile/hooks.ts
export function useMutProfileUpdate() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: updateProfile,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: profileQueryKeys.current() });
    },
  });
}
```

```typescript
// src/features/profile/components/profile-form.tsx
const catchErrorToast = useCatchErrorToast();
const updateMut = useMutProfileUpdate();

const onSubmit = async (data: ProfileFormShape) => {
  await catchErrorToast(
    async () => {
      await updateMut.mutateAsync(toUpdateProfilePayload(data));
      router.push(appRoutes.dashboard);
    },
    { description: "Profile updated successfully!" },
  );
};
```

Note:

- If this edit/update form stays on the page, await invalidation of its active query and re-sync defaults when refreshed `query.data` arrives.

#### Variant B: Component-Coordinator Sequencing (Allowed)

```typescript
// src/features/profile/sync.ts
export function useModProfileSync() {
  const queryClient = useQueryClient();

  return {
    invalidateAfterUpdate: () =>
      queryClient.invalidateQueries({ queryKey: profileQueryKeys.current() }),
  };
}

// src/features/profile/components/profile-form.tsx
export default function ProfileForm() {
  const router = useRouter();
  const catchErrorToast = useCatchErrorToast();

  const profileQuery = useQueryProfileCurrent();
  const updateMut = useMutProfileUpdate();
  const profileSync = useModProfileSync();

  const form = useForm<ProfileFormValues, unknown, ProfileFormShape>({
    resolver: profileFormResolver,
    mode: "onSubmit",
  });
  const { reset } = form;

  useProfileFormSyncFromQueryData({
    data: profileQuery.data,
    reset,
  });

  const onSubmit = async (data: ProfileFormShape) => {
    await catchErrorToast(
      async () => {
        await updateMut.mutateAsync(toUpdateProfilePayload(data));
        await profileSync.invalidateAfterUpdate();
        // Optional route transition:
        // router.push(appRoutes.dashboard);
      },
      { description: "Profile updated successfully!" },
    );
  };

  return (
    <StandardFormProvider form={form} onSubmit={onSubmit}>
      {/* ... */}
    </StandardFormProvider>
  );
}
```

### Edit/Update Success Re-Sync (Recommended Standard)

For edit/update forms that read external data:

1. submit mutation
2. await the named cache-sync operation, which invalidates the active current/detail query
3. let the form-sync hook reset from refreshed `query.data`
4. success toast comes from `useCatchErrorToast` after the async submit pipeline resolves

Rule:

- Do not reset edit/update forms to `EMPTY_DEFAULTS` on success.
- Reset to refreshed external data so UI equals post-refresh server truth.
- Do not call `query.refetch()` after normal active-query invalidation; invalidation already refetches active matches.
- Use explicit `query.refetch()` only when invalidation was configured not to refetch, the target query is disabled/inactive but must refresh immediately, or the flow intentionally skips invalidation.

#### Variant C: Hybrid

Use shared default invalidation in the mutation hook, then expose route-local additions through a named cache-sync hook that the form component sequences.

```typescript
// hook (shared defaults)
export function useMutProfileUpdate() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: updateProfile,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: profileQueryKeys.current() });
    },
  });
}

// sync.ts (route-local cache operation)
export function useModDashboardSync() {
  const queryClient = useQueryClient();
  return {
    invalidateSummary: () =>
      queryClient.invalidateQueries({ queryKey: dashboardQueryKeys.summary() }),
  };
}

// component (route-local sequencing)
const dashboardSync = useModDashboardSync();

const onSubmit = async (data: ProfileFormShape) => {
  await updateMut.mutateAsync(toUpdateProfilePayload(data));
  await dashboardSync.invalidateSummary();
  router.push(appRoutes.dashboard);
};
```

#### Scenario Cookbook (Forms)

- Create form: usually Variant A.
- Edit form: Variant A or B depending on route-local orchestration complexity.
- Upload + follow-up mutation: Variant C is often the cleanest split.
- Multi-panel settings screen: coordinator can call multiple `useMut*` hooks and batch invalidation in one place.

### Form Telemetry Ownership

- Reusable completion analytics belong in the successful mutation hook.
- Route/form-specific flow analytics may emit after the complete submit/cache-sync sequence succeeds.
- Validation failures remain UI/form concerns and are not operational errors by default.
- Transport and contract failures are already logged by the API runner; forms must not report them again.
- Forms never import `debug`, Sentry, or analytics vendor SDKs.
- Telemetry delivery never blocks the submit pipeline, toast, reset, or navigation.

## Layout Patterns

### Vertical (Default)

```typescript
<StandardFormProvider form={form} onSubmit={onSubmit} layout='vertical'>
  <StandardFormInput name='name' label='Name' />
</StandardFormProvider>

// Renders:
// Label
// [  Input  ]
```

### Horizontal

```typescript
<StandardFormProvider form={form} onSubmit={onSubmit} layout='horizontal'>
  <StandardFormInput name='name' label='Name' />
</StandardFormProvider>

// Renders:
// Label     [  Input  ]
```

### Mixed Layout

```typescript
<StandardFormProvider form={form} onSubmit={onSubmit} layout='horizontal'>
  <StandardFormInput name='name' label='Name' />
  <StandardFormInput name='email' label='Email' />

  {/* Override to vertical for this field */}
  <StandardFormField name='bio' label='Bio' layout='vertical'>
    {({ field }) => <Textarea {...field} />}
  </StandardFormField>
</StandardFormProvider>
```

## Validation Modes

| Mode        | When Validates         | Use Case           |
| ----------- | ---------------------- | ------------------ |
| `onChange`  | Every keystroke        | Real-time feedback |
| `onBlur`    | On field blur          | Less aggressive    |
| `onSubmit`  | Only on submit         | Simple forms       |
| `onTouched` | On blur, then onChange | Balanced           |

```typescript
const form = useForm<FormType>({
  resolver: formResolver,
  mode: "onSubmit",
});
```

## Button State

```typescript
const {
  formState: { isSubmitting },
} = form

<Button
  type='submit'
  disabled={isSubmitting}
  isLoading={isSubmitting}
>
  Save
</Button>
```

### Edit/Update Form Exception (Optional)

For edit/update forms, it can be reasonable to prevent a no-op submit:

```typescript
const {
  formState: { isDirty, isSubmitting },
} = form

<Button type='submit' disabled={isSubmitting || !isDirty} isLoading={isSubmitting}>
  Save
</Button>
```

## File Upload

```typescript
// Schema
import { ImageAssetSchema } from './image-upload.schema'

export const formSchema = Schema.Struct({
  imageAsset: ImageAssetSchema,
})

// Form
<StandardFormField<FormType> name='imageAsset' label='Image'>
  {({ field }) => (
    <FileDropzone
      value={field.value}
      onChange={field.onChange}
      accept={{ 'image/*': ['.jpg', '.png'] }}
      maxSize={5 * 1024 * 1024}
    />
  )}
</StandardFormField>

// Submission
const onSubmit = async ({ imageAsset, ...data }: FormType) => {
  const result = await createMut.mutateAsync(data)

  if (imageAsset.file) {
    const formData = new FormData()
    formData.append('entityId', result.id)
    formData.append('image', imageAsset.file)
    await uploadMut.mutateAsync(formData)
  }
}
```

This two-step flow can partially succeed: the entity may be created even if the upload fails. Make that state explicit in the UX and retry model. If create-plus-upload must be atomic from the user's perspective, expose one server-owned workflow endpoint instead of coordinating two mutations only in the browser.

## Conventions Summary

| Convention         | Standard                                        |
| ------------------ | ----------------------------------------------- |
| Schema location    | `features/<feature>/schemas.ts`                 |
| Schema composition | `Schema.Struct({ ...Payload.fields, ...ui })` + explicit form-to-payload mapper |
| Type inference     | `typeof schema.Encoded` (field values), `typeof schema.Type` (submit value) |
| Resolver           | `schemaResolver(schema)`, built once at module scope beside the schema |
| Form wrapper       | `StandardFormProvider`                          |
| Field components   | `StandardFormInput`, `StandardFormSelect`, etc. |
| Complex fields     | `StandardFormField` with children               |
| Error display      | `StandardFormError` for root errors             |
| Layout             | Provider default + per-field override           |
| Validation mode    | `onSubmit` by default                           |

## Checklist

- [ ] Form schema defined in `schemas.ts`, composed from a shared input contract
- [ ] Form uses a resolver built once with `schemaResolver(schema)` beside the schema, not inside the component
- [ ] Form wrapped in `StandardFormProvider`
- [ ] `StandardFormError` included for API errors
- [ ] Button disabled only when `isSubmitting` (default)
- [ ] Edit/update forms may add `!isDirty` only for no-op prevention (optional exception)
- [ ] Edit/update submit flow awaits active-query invalidation; explicit refetch is used only for a documented exception
- [ ] Edit/update defaults are re-synced from refreshed `query.data` via a dedicated sync hook
- [ ] UI-only form fields are removed by an explicit form-to-wire mapper before calling the mutation
- [ ] Loading state shows skeleton
- [ ] Server data sync logic is isolated (for example `useProfileFormSyncFromQueryData`)
- [ ] Mutation invalidation strategy chosen (hook-owned, coordinator sequencing through `useMod*Sync`, or hybrid)
- [ ] Multi-key invalidation batched with `Promise.all(...)`; a single invalidation is awaited directly
