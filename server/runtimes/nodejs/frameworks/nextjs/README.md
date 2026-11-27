# Next.js Server Documentation

For local startup and worktree origins, use [Next.js with Portless](../../../../../development/frameworks/nextjs/README.md). Development tooling supplies the application-origin variable; callbacks, cookies, and trusted-origin validation remain server-owned.

> Next.js is a host. It renders the UI and owns the request lifecycle. The Effect application lives in `src/lib/` and does not import Next.js.

```text
app/api/[[...path]]/route.ts   -> HttpApi web handler -> handler -> controller
Server Component / action      -> ManagedRuntime      -> controller
app/api/cron/<job>/route.ts    -> ManagedRuntime      -> controller (machine actor)
```

Every path into application code ends at a controller. Next.js files never call a use case, service, repository, or vendor SDK, and never open a transaction.

Core contracts that apply unchanged: [schema-first contracts](../../../../core/api-contracts-schema-first.md), [responses](../../../../core/api-response.md), [error handling](../../../../core/error-handling.md), [controllers](../../../../core/controllers.md), [configuration](../../../../core/configuration.md), [transactions](../../../../core/transaction.md), [observability](../../../../core/observability.md), and [testing](../../../../core/testing-service-layer.md).

## Documents

| Document | Description |
| --- | --- |
| [Scaffolding](./scaffolding.md) | Next.js host mapping of the server scaffolding contract |
| [Route Handlers](./route-handlers.md) | The catch-all API mount, the shared runtime, Server Components, and server actions |
| [FormData Transport](./formdata-transport.md) | Multipart payloads declared in the contract |
| [Caching + Revalidation](./caching-revalidation.md) | Cache model choice, tags, on-demand invalidation |
| [Environment Configuration](./environment-variables.md) | Build and runtime surfaces with `Config` |
| [Metadata + SEO](./metadata-seo.md) | `generateMetadata`, `robots.ts`, `sitemap.ts` |
| [Next Config Security](./next-config-security.md) | Security headers, CSP/HSTS, redirects and rewrites |
| [Cron Routes](./cron-routes.md) | Authenticated scheduled entrypoints |

## Official Next.js References

- [Route Handlers](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [`after`](https://nextjs.org/docs/app/api-reference/functions/after)

Detect the installed Next.js version and resolve file conventions, runtime targets, and caching behavior from its matching documentation.
