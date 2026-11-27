# Architecture Guidance

This repository defines portable architecture contracts and stack-specific guidance for applying them.

## Language

### Business structure

**Module**:
A cohesive business area that owns a related set of operations and contracts.
_Avoid_: Package, layer, feature

**Feature**:
A client-side unit of user-facing behavior that owns its UI, state coordination, and API access. It may consume the contracts of several modules and has no server-side counterpart of the same name.
_Avoid_: Module, operation, vertical slice

**Operation**:
A specific business action within a module.
_Avoid_: Capability as a scaffold target, feature

**Capability**:
The server-side application behavior that fulfils one operation behind a transport-neutral controller, independent of the transport that exposes it.
_Avoid_: Endpoint, vertical slice, scaffold target

**Vertical slice**:
The complete implementation of one operation across every boundary activated by its behavior; it may span several applications or packages but is not itself a package.
_Avoid_: Capability package, slice package

**Architecture role**:
A responsibility defined by the architecture contracts, such as contract, domain, capability, adapter, or composition, whose ownership and dependency direction hold wherever it is physically placed.
_Avoid_: Package, folder

### Scaffolding

**Scaffolding contract**:
The framework- and runtime-agnostic guarantees that every scaffolding implementation must preserve, including safety, boundary ownership, idempotency, and verification.
_Avoid_: React scaffolding, Node.js scaffolding

**Scaffolding implementation**:
A realization of the scaffolding contract adapted to the target repository's framework or runtime. It may use a documented specialization or derive one from repository evidence and current authoritative resources.
_Avoid_: Supported-stack allowlist, core scaffolding policy

**Monorepo foundation**:
The repository-wide architectural baseline that establishes workspace and package boundaries without assuming any deployable application or business behavior.
_Avoid_: Starter application, application foundation

**Application foundation**:
The non-business architectural baseline owned by one deployable application and adapted to that application's client, server, or worker responsibilities.
_Avoid_: Monorepo foundation, vertical slice

### Topology and packages

**Repository topology**:
The physical organization through which the same architecture roles and dependency rules are realized. Scaffolding derives it from repository evidence rather than treating one topology as universally preferred.
_Avoid_: Architecture variant, stack

**Single-project topology**:
A canonical repository topology in which application roles are colocated within one project boundary.
_Avoid_: Legacy layout, non-monorepo fallback

**Monorepo topology**:
A canonical repository topology in which deployable applications and reusable internal packages have distinct workspace boundaries.
_Avoid_: Preferred layout, Turborepo architecture

**Workspace package**:
An independently addressable ownership and reuse boundary within a monorepo topology. It may contain several architecture layers while preserving their inward dependency direction.
_Avoid_: Architecture layer, one package per layer

**Package placement default**:
The monorepo convention that activated capability and adapter roles of a new module use workspace packages. Explicit user scope or cohesive existing module ownership may keep them app-local until an explicit migration.
_Avoid_: Package only after a second consumer, automatic partial migration

**Tooling dependency**:
A development-only edge from an application or package to shared configuration; it does not participate in or weaken the runtime onion dependency graph.
_Avoid_: Runtime dependency, architecture-layer dependency

### Access

**Organization**:
The tenant boundary that owns members and resources and isolates access between them. A user may belong to several organizations.
_Avoid_: Team as tenant, universal workspace, account

**Product workspace**:
The user-facing presentation of an organization as the place where its members collaborate. A product may label it a business, organization, or workspace without changing its access-isolation meaning.
_Avoid_: Workspace package, separate tenant model

**Membership**:
A user's current relationship to one organization, distinct from the user's identity and from an invitation to join.
_Avoid_: Invitation, account

**Actor**:
The verified identity, a person or an explicitly authorized machine, on whose behalf an operation runs, expressed without provider session types.
_Avoid_: Session, user object, client-supplied identity

**Organization role**:
A named bundle of permissions within one organization.
_Avoid_: Global rank, numeric role level

**Permission catalog**:
The application-owned set of resource and action permissions from which every role's grants are drawn.
_Avoid_: Role threshold, provider permission list

**Access scope**:
The organization, or a narrower domain resource within it such as a branch, against which a grant is evaluated.
_Avoid_: Team, active organization

**Scoped assignment**:
An application-owned grant of a role to a member within one access scope narrower than the organization.
_Avoid_: Team role, highest role

**Active organization**:
The organization a user has currently selected for navigation. It is selection state and never proof of access.
_Avoid_: Access grant, current tenant

**Access result**:
The safe, scoped summary of what the current actor may do, exposed to a client for presentation only.
_Avoid_: Authorization decision, session object

**Transport gate**:
A cross-cutting access check tied to an entrypoint, such as authentication, request-context enrichment, or rate limiting.
_Avoid_: Capability authorization

**Capability authorization**:
An application invariant deciding whether an actor may perform a specific operation on a particular domain resource, including ownership and tenant rules.
_Avoid_: Transport authorization

### Entrypoints and layers

**Host**:
The framework or process that owns a deployable's entrypoints and lifecycle and mounts the application. Inward code does not depend on it.
_Avoid_: Application layer, runtime

**Transport handler**:
The outermost adapter of an entrypoint: it admits the caller, decodes input, provides the actor, and makes one controller call.
_Avoid_: Controller, route with business logic

**Use case**:
An application service with one operation that coordinates more than one service or provider service and owns the transaction around them.
_Avoid_: Workflow activity, service method, controller

**Contract endpoint**:
An entrypoint declared in the contract definition, with its transport gates declared beside it.
_Avoid_: Route, provider-managed endpoint

**Foreign-protocol route**:
An application-owned entrypoint that speaks another party's protocol, such as a webhook, scheduler trigger, MCP server, or UI-library stream, and performs its own credential check before calling a controller.
_Avoid_: Provider-managed endpoint, framework-owned transport

**In-process host call**:
A call from host code in the same process, such as server rendering, a server action, or a provider hook, that verifies the session and calls a controller without a network hop.
_Avoid_: Trusted internal call, controller bypass

**Provider-managed endpoint**:
An entrypoint whose protocol is owned by an adopted provider and is mounted natively rather than routed through an application controller.
_Avoid_: Business route, controller bypass

### AI and workflows

**Model gateway**:
The shared boundary in a deployable for model requests made by business modules, independent of the provider that fulfils them. It is Effect's `LanguageModel` service, provided by a layer the application selects, not a class the application writes. Modules own what they ask; the gateway owns how it is sent. An agent's own reasoning cycle is distinct from these application requests.
_Avoid_: AI service, LLM client, per-module provider client

**Agent tool**:
A framework adapter that exposes one capability to a model or MCP client. It is one more caller of that capability, not a second implementation of it.
_Avoid_: Tool as use case, agent-only operation

**Workflow activity**:
A unit of a workflow engine's sequence, retried as one, whose business work enters one application operation through its controller. An activity may instead perform only execution control or data mapping.
_Avoid_: Workflow step, use case, job handler with business logic

**Persisted scope**:
The organization or other access scope carried in a workflow's stored input, from which each activity rebuilds its dependencies.
_Avoid_: Ambient scope, active organization, request context

**Execution identity**:
The actor a workflow activity acts as: a system principal acting for the run's recorded initiator, rebuilt from persisted scope and re-authorized by each business operation.
_Avoid_: Replayed session, engine identity, system user with full access

**Application run record**:
The application-owned record of a workflow run's progress, decisions, and results, required whenever a run must be found again. Its identity is the run identity that callers and the engine share.
_Avoid_: Engine snapshot, workflow run as source of truth

**Review suspension**:
A point at which a workflow run stops until a person's decision is supplied through a protected operation.
_Avoid_: Approval flag, paused job

### Persistence

**Application record**:
An application-owned representation of domain state exchanged across service and repository boundaries, independent of the selected persistence provider and public wire representation.
_Avoid_: ORM row as application contract, wire DTO

**Repository implementation**:
A persistence adapter that fulfills an application-owned repository contract using the selected data-access mechanism. Alternative implementations preserve the contract's observable behavior and required atomicity.
_Avoid_: Mandatory ORM layer, provider client as application interface

### Contracts and failures

**Contract definition**:
The single isomorphic declaration of an application-owned interface's operations, payloads, and public errors, from which the server's decoding, the client, and the published API description are derived.
_Avoid_: Hand-written client types, separate API description, per-transport schema

**Expected failure**:
An outcome a caller can act on, declared as part of an operation's result and handled or propagated deliberately.
_Avoid_: Exception, error code table, unknown error

**Public error**:
An expected failure declared on a contract definition. Only its declared fields reach a client.
_Avoid_: Sanitized exception, error envelope

**Defect**:
A failure no caller is expected to handle. It is recorded for operators and reaches a client only as an undetailed server fault.
_Avoid_: Public error, internal error with a message

### Configuration

**Environment boundary**:
The deployable-application boundary that reads and validates external configuration, then normalizes it into application configuration. Reusable components declare focused configuration needs but do not own or read a deployable's environment.
_Avoid_: Shared environment package, global environment service

**External environment contract**:
The deployable-owned inventory of external variables required to build, start, or operate it, classified by visibility, consumer, and lifecycle. It is a setup and validation contract, not an application dependency-injection surface.
_Avoid_: Undifferentiated server environment, application configuration

**Executable environment schema**:
The authoritative machine-executable declaration of a lifecycle-specific subset of an external environment contract. It validates only declared variables, permits unrelated ambient variables, and may be composed with other schemas while the environment example remains a checked projection.
_Avoid_: Environment example as source of truth, globally importable environment object

**Task environment policy**:
The build-orchestration boundary that determines which ambient variables reach a task and which influence its cache identity. It is independent of the executable environment schema that validates application-owned variables.
_Avoid_: Application configuration, environment validation

**Configuration materialization**:
Validating and normalizing external configuration once at the earliest lifecycle point where it is available, before the deployable accepts traffic or work that depends on it.
_Avoid_: Lazy environment lookup, universal build-time validation

**Application configuration**:
Validated, normalized, framework-neutral values that a deployable application's composition boundary supplies explicitly to the dependencies that require them. External variable names and environment-reading mechanisms do not cross this boundary.
_Avoid_: Raw environment, environment service, framework-prefixed configuration

**Configuration namespace**:
A focused, typed portion of application configuration exposed to a framework-owned outer component according to its declared needs. Generic configuration lookup and external variable names remain at the environment boundary.
_Avoid_: Global configuration lookup, complete application configuration

**Configuration surface**:
The typed application configuration visible within one execution realm. A deployable may expose separate surfaces from one environment boundary while its framework specialization chooses a unified or physically split validation implementation.
_Avoid_: Combined cross-realm configuration, mandatory file split

**Browser build configuration (`BrowserBuildConfig`)**:
Public browser configuration materialized from a build process and embedded in its output. It owns only build-materialized fields; the browser never receives the originating environment variables.
_Avoid_: Browser environment, browser runtime configuration

**Private build configuration (`PrivateBuildConfig`)**:
Private configuration materialized while producing a non-browser artifact and excluded from public artifacts. It owns only output-affecting fields; credentials that only authorize publication or deployment belong to separate task execution policy.
_Avoid_: Server runtime configuration, browser build configuration

**Server runtime configuration (`ServerRuntimeConfig`)**:
Validated, normalized configuration materialized from host-supplied values for one server or worker execution. It may contain secrets and never crosses into browser-reachable code.
_Avoid_: Server environment, browser runtime configuration

**Browser runtime configuration (`BrowserRuntimeConfig`)**:
Public configuration data loaded and validated by the browser independently of build-time environment substitution when the work that depends on it begins. It owns only runtime-loaded fields and never contains secrets.
_Avoid_: Environment variable, browser build configuration

**Configuration mode**:
A validated configuration state for an optional capability in which activation explicitly requires every value needed to compose that capability.
_Avoid_: Missing means disabled, unrelated optional variables

### Conventions and specializations

**Architecture convention**:
A durable ownership, dependency, safety, or verification rule governed by this repository and intended to remain valid across tool versions.
_Avoid_: Tool configuration, copied vendor guidance

**Thin specialization**:
A stack-specific mapping from architecture conventions to a detected tool or framework whose version-sensitive behavior is resolved from matching authoritative sources at execution time.
_Avoid_: Embedded vendor manual, frozen configuration cookbook

**Local development contract**:
The tool-agnostic guarantees for starting and reaching deployable applications during local work, including stable origins, topology awareness, explicit machine prerequisites, and a direct-run escape hatch. It crosses client and server boundaries without owning their application architecture or production delivery.
_Avoid_: DevOps contract, Portless contract, deployment contract

**Local development specialization**:
A thin, version-resolved mapping from the local development contract to a detected framework, runtime, or development tool.
_Avoid_: Local development contract, embedded Portless manual

### Skills and references

**Skill slice**:
A top-level progressive-loading unit that routes a broad architecture concern through one curated skill reference.
_Avoid_: Vertical slice, convention leaf

**Convention leaf**:
A conditionally loaded, opinionated reference nested beneath one or more skill slices for a narrower architecture convention.
_Avoid_: Nested slice, top-level slice

**Architecture reference index**:
A navigation document that groups applicable engineering guidance by concern and identifies the authoritative references and prerequisites needed for a task. It owns discoverability, not the conventions themselves.
_Avoid_: Architecture rulebook, implementation inventory, copied skill manual

### Client UI

**UI foundation**:
The owned shadcn component tier that defines the application's shared visual vocabulary and component variants, including components that are internally composed.
_Avoid_: Single-element primitive, unmodified vendor copy

**Shared UI composition**:
A feature-independent arrangement or interaction assembled from the UI foundation and exposed through a reusable contract.
_Avoid_: Custom UI layer, feature component

**Feature UI**:
Components owned by a feature because their presentation or coordination carries that feature's vocabulary and behavior, whether or not they perform data operations.
_Avoid_: Shared UI merely because reused, business components only

**Business component**:
A feature UI component that coordinates one workflow, including data, forms, and loading and error states, through feature hooks.
_Avoid_: Container, smart component

**Presentation component**:
A render-only component that receives data and callbacks through its inputs and owns no data access.
_Avoid_: Dumb component, primitive
