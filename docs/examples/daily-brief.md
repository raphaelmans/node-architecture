# Daily Brief: a worked AI feature

Status: proposed application of the architecture playbook, captured 2026-11-14 and restated on 2026-11-28 for the Effect branch. This is a product example, not a new universal contract or a migration of Ample. Service and method names in the call trees are illustrative application APIs. The inspected source uses Mastra and the AI SDK; the proposal below uses `HttpApi`, controllers, `effect/workflow`, and `effect/ai`.

Read with [AI boundaries](../../server/core/ai-boundaries.md), [controllers](../../server/core/controllers.md), [transactions](../../server/core/transaction.md), and [async jobs and outbox](../../server/core/async-jobs-outbox.md). The [interactive method call tree](../../assets/daily-brief-call-stack.html) still shows the pre-Effect call tree from the main branch; the structure is the same, the mechanisms differ.

## Product feature

**Daily Brief gives a professional relevant news and prepared interview opportunities, grounded in their company and target audience.** They can review the brief in their feed and follow an invitation into an interview. Optional email delivery distributes the prepared content; recording interviews and producing clips are downstream features, outside this example.

The client feature is `daily-brief`; the server operations span brief preparation, news ingestion, interview preparation, and delivery. A product feature is not one giant server controller.

Inputs are the authorized recipient, company, target audience, brief date, news lookback, and delivery preference. Current code has a personal variant covering customer, industry, and competitor news, and a target-customer variant covering customer news only. The proposed implementation preserves these variants as explicit application policy.

Outputs are a dated brief with sources, prepared interviews and questions, invitation records, and a visible preparation outcome. Delivery has its own outcome so a failed email does not invalidate a prepared brief.

### Product vocabulary for this example

| Term | Meaning |
| --- | --- |
| Daily brief | A recipient's dated collection of relevant news and interview opportunities |
| Target audience | The customer segment the recipient wants to reach; represented by Ample's customer profile |
| News candidate | A discovered item awaiting validation and a duplicate decision |
| News story | An accepted source-backed news record, reusable by multiple briefs |
| Interview opportunity | A proposed interview for a recipient and target audience, grounded in a news story |
| Brief run | One tracked attempt to prepare the brief, with progress and a result |

These are example-local product terms, not additions to the architecture glossary. In particular, an Ample customer profile is an audience description, not the authenticated recipient or an organization membership.

## What the source actually does

Read-only evidence: local `Work/ample`, clean checkout at `ef4d0338fd6555b7885e9ebfec51adb6e00d8454`. Source root on the inspected machine: `/Users/raphaelm/Documents/Work/ample`. Paths and line numbers below are relative to that checkout. No application, workflow, model call, or email was executed.

| Evidence | Observed behavior |
| --- | --- |
| `src/app/api/daily-brief/trigger/route.ts:40` | HTTP trigger checks internal credentials or a session, accepts a profile id, then starts the personal workflow in background work. The shown route does not establish that the submitted profile belongs to the session user. |
| `src/mastra/workflows/daily-brief.ts:432` | Personal workflow: create daily run → fetch company → summarize context → discover news → generate topics → generate interviews/segments → compose email → persist. |
| `src/mastra/workflows/daily-brief.ts:307` | Target-customer workflow accepts an existing daily run and chosen customer profile, and restricts discovery/persisted news metadata to customer news. |
| `src/mastra/tools/daily-brief/index.ts:171` | News tool obtains services through `servicesBuilder()`. Personal discovery runs three searches concurrently, with a seven-day lookback and limit of three per category. |
| `src/mastra/tools/daily-brief/index.ts:303` | Topic generation uses customer news and audience context. The next tools generate interview segments and consolidated email content. |
| `src/mastra/tools/daily-brief/index.ts:437` | Persistence tool coordinates many services: checks an interview source slug derived from title, customer profile, and recipient; upserts a story; creates interview, match, segment, and invitation records; builds optional email; updates run metadata. |
| `src/lib/extern/services/news-story-service.ts:129` | `upsertByTitle()` writes the story first, then starts background embedding generation. Embedding errors are logged and swallowed. |
| `src/lib/extern/db/supabase/news-story-repo.ts:236` | Story identity conflicts are handled by title using a database upsert. This is not semantic duplicate detection. |
| `src/mastra/workflows/daily-brief.ts:423` and `:545` | Both inspected target-customer and personal variants explicitly set `disableEmail: true`. |
| `src/features/daily-brief-feed/components/daily-brief-feed-content.tsx:23` | Feed reads paginated daily invitation runs, expands the newest result, and handles loading/empty states. Its initial generating indicator is time-based. |

The repo also contains an older `daily-brief-ingestion.ts`; this example follows the `daily-brief.ts` workflow reached by the inspected trigger. It does not claim that every scheduler or production deployment uses that entrypoint.

## Proposed replication under the playbook

Use a workflow because the feature has several external calls, persisted progress, and independently retryable stages. A model does not need to decide the sequence, so an agent is not required. An optional agent tool may request the same public start operation as the UI.

The mechanisms on this branch:

| Concern | Mechanism |
| --- | --- |
| Start, read, and decision endpoints | `HttpApi` group `dailyBrief`, handlers call `BriefController` |
| Operation boundary for every caller | `BriefController` and `NewsController` (`Context.Service`), requiring `CurrentActor` |
| Sequence, retries, per-item isolation, suspension | `effect/workflow`: one `Workflow`, one workflow activity (`Activity`) per business step |
| Durable execution | `ClusterWorkflowEngine` with SQL storage in the worker deployable |
| Model calls | `LanguageModel` / `EmbeddingModel` service keys inside module services; provider layers at the composition root |
| External search and email | Provider services (`NewsSearch`, `Email`) |
| Start and email handoff | Outbox rows written in the business transaction |

The worker's composition root provides the workflow layer, the controllers and everything inward of them, the engine, and the provider layers. A workflow activity resolves nothing itself: the workflow layer (`DailyBriefLive`) yields the controllers once and each activity calls one method. The workflow body only sequences, branches, and suspends. It never selects services or writes business tables.

### Workflow definition

```typescript
// modules/brief/workflows/daily-brief.workflow.ts (server-only)
export const DailyBrief = Workflow.make("DailyBrief", {
  payload: {
    runId: BriefRunId,
    initiatorId: UserId,
    scope: BriefScope            // verified recipient, company, audience selection, variant, brief date
  },
  success: BriefOutcome,         // completed | noNewOpportunities | accessRevoked
  error: BriefFailed,
  idempotencyKey: ({ runId }) => runId
})
```

This is the workflow of the [core example](../../server/core/ai-boundaries.md#workflows) with the same `runId` and `initiatorId` fields. It carries a `scope` in place of `organizationId` because a brief is scoped to a recipient and audience, and it reports revoked access as a `BriefOutcome` instead of failing with `Forbidden`.

The application run id is the idempotency key, so the engine's execution id is a function of it. A duplicate start attaches to the existing execution rather than creating another run. The request key that produces the run includes the authorized recipient, date, variant, and selected audience; an intentional regeneration is a separately identified revision. Date boundaries are explicit product policy, not the worker's local timezone.

Scope records the verified recipient, company, audience selection, and the initiator who requested the brief. Do not infer an organization from a company id; map to organization scope only where the consuming product establishes that tenancy.

Activities have no session. `executionIdentity(payload)` builds the [execution identity](../../server/core/ai-boundaries.md#workflows), a machine actor acting for the recorded initiator, and the workflow provides it as `CurrentActor` to every controller call. Every business operation reloads the run, checks its allowed transition, and asks `BriefAccessService` whether that initiator may still prepare this brief. Access revoked mid-run ends the run as `accessRevoked`; it does not finish on permission that held only at start. A scheduled brief names the scheduling capability as initiator and is authorized by its scope.

### 1. Start and return a run id

```text
POST /daily-briefs  (HttpApi handler)  OR  RequestDailyBrief tool (toolkit handler)
  CurrentActor from the Authentication gate / the invoking run
  BriefController.start(input)                              requires CurrentActor
    StartDailyBrief.execute(command)                        [use case]
      BriefAccessService.requireCanPrepare(actor, recipient, company, audience)
      sql.withTransaction
        BriefRunService.createOrGet(requestKey, validatedScope)
        Outbox.enqueue(startBrief, runId)                   idempotency key: start:<runId>
      return { runId, status }                              202 Accepted

AFTER COMMIT - worker deployable, separate fiber and process
OutboxDispatcher.handle(startBrief)
  DailyBrief.execute({ runId, initiatorId, scope }, { discard: true })
```

The HTTP endpoint and the tool share `BriefController.start` and the same contract schemas, so they authorize identically and return the same run contract.

### 2. Resolve context

```text
Activity "prepareContext"
  BriefController.prepareContext({ runId })                 provided CurrentActor = executionIdentity(payload)
    PrepareBriefContext.execute(runId)                      [use case]
      BriefAccessService.requireStillAllowed(actor, scope)
      BriefContextService.loadAuthorizedInputs(scope)
      CompanySummaryService.summarize(company)
        LanguageModel.generateObject({ prompt, schema: CompanySummary })
          provider layer -> model provider
      BriefDraftService.saveContext(runId, context)
  returns { contextId }
```

Module services own prompts and output schemas. The `LanguageModel` service owns the provider call, decoding, and usage. A response that does not decode is the structured-output reason of `AiError`; the service turns it into an explicit application result and does not pass it downstream as a valid draft.

### 3. Discover, then resolve each candidate

Discovery runs once. Each candidate then runs as its own activity with bounded concurrency, so one failed embedding retries one candidate instead of repeating the search and every earlier model call.

```text
Activity "discoverNews"
  NewsController.discoverForBrief({ runId })                provided executionIdentity
    DiscoverBriefNews.execute(runId)                        [use case]
      BriefAccessService.requireStillAllowed(actor, scope)
      BriefContextService.load(runId, scope)
      NewsDiscoveryService.search(context, variant)
        NewsSearch.search(query)                            [provider service -> external search]
      BriefDraftService.saveCandidates(runId, items)        raw items + source evidence
  returns { candidateIds }

Effect.forEach(candidateIds, { concurrency: 4 })            workflow body, no business logic

Activity "resolveCandidate/<candidateId>"                   Activity.retry: bounded, transient failures only
  NewsController.resolveCandidate({ runId, candidateId })   provided executionIdentity
    ResolveNewsCandidate.execute(candidateId)               [use case]
      NewsNormalizationService.normalize(item)
        map known fields; preserve source evidence
        LanguageModel.generateObject(...)                   only if extraction needs AI
        decode NewsCandidate                                application record, not a DB row
      NewsIdentityService.findExact(sourceKey, scope)
        NewsRepository.findBySourceKey(sourceKey, scope)
      if exact existing -> reuse storyId; skip embedding
      else
        NewsEmbeddingService.embed(candidate)
          EmbeddingModel.embed(canonicalText)
        NewsIdentityService.findSimilar(candidate, vector, scope)
          NewsRepository.findSimilar(vector, modelVersion, scope)
          DuplicatePolicy.decide(candidate, matches)
        branch on decision
          same event -> link as another source of the existing story; reuse storyId
          new -> NewsCatalogService.accept(candidate, vector, scope)
            NewsRepository.insertOrGetBySourceKey(...)      atomic statement
      BriefDraftService.recordDisposition(runId, candidateId, decision, evidence)
  returns { disposition, storyId }
```

Each per-item activity name includes the candidate id, so the engine records each one separately. When retries are exhausted, the workflow body catches that activity's failure and runs a short `markCandidateFailed/<candidateId>` activity whose controller call records the candidate as `failed`; the run continues with the others.

Search providers may encapsulate provider-owned grounded search. Application-owned normalization, summaries, interview writing, and embeddings use the model gateway services. The decoded result is still an application candidate; the repository alone maps it into a row.

The exact source-key lookup runs before embedding. An exact duplicate costs one indexed read and no model call. The lookup also checks candidates already resolved in this run.

No accepted new story is inserted until its embedding succeeds. Raw candidates saved by discovery are recovery data, not accepted catalog stories. Store the embedding model, version, and dimensions with the vector and compare only compatible representations.

### 4. Generate interview opportunities

```text
Activity "prepareInterviews"
  BriefController.prepareInterviews({ runId })              provided executionIdentity
    PrepareBriefInterviews.execute(runId)                   [use case]
      BriefDraftService.getAcceptedStories(runId, scope)
      InterviewOpportunityService.excludeAlreadyOffered(recipient, audience, storyIds)
      InterviewTopicService.generate(context, eligibleCustomerStories)
        LanguageModel.generateObject({ schema: InterviewTopics })
      InterviewDraftService.generate(topics)
        LanguageModel.generateObject({ schema: InterviewDraft })
      BriefDraftService.saveInterviews(runId, validatedDrafts)
```

Preserve the current audience and customer-news grounding for interview topics. Industry and competitor news can still appear in the brief. Moving duplicate checks ahead of interview generation avoids paying to generate opportunities that will be discarded. Final persistence must recheck uniqueness because another run can race this one.

### 5. Compose, commit, deliver, and read

```text
Activity "composeBrief"
  BriefController.compose({ runId })                        provided executionIdentity
    ComposeDailyBrief.execute(runId)
      BriefCopyService.compose(acceptedNews, interviewDrafts)
        LanguageModel.generateObject({ schema: BriefCopy })
      BriefDraftService.saveCopy(runId, validatedCopy)

Activity "publishBrief"
  BriefController.publish({ runId })                        provided executionIdentity
    PublishDailyBrief.execute(runId)                        [use case]
      BriefAccessService.requireStillAllowed(actor, scope)
      sql.withTransaction
        InterviewOpportunityService.createOnce(recipient, audience, storyId)
        InterviewService.persistDraftsAndInvitations(...)
        DailyBriefService.publish(runId, newsLinks, interviewLinks, copy)
        BriefRunService.markCompleted(runId, result)
        Outbox.enqueue(briefEmail, runId)                   only if delivery enabled

AFTER COMMIT - outbox dispatcher
DeliverBriefEmail.execute(deliveryId)
  BriefDeliveryService.loadAndClaim(deliveryId)
  Email.send(content, stableDeliveryKey)                    [provider service]
  BriefDeliveryService.recordOutcome(deliveryId)

Client feature -> query adapter -> featureApi -> generated HttpApiClient
  GET /daily-briefs/:runId
  BriefController.get({ runId })                            CurrentActor from the Authentication gate
    DailyBriefQueryService.getAuthorizedBrief(runId, actor)
      DailyBriefRepository -> application records
```

Search, model calls, and email sending occur outside database transactions. The outbox makes delivery recoverable; provider idempotency support and reconciliation determine whether duplicate external sends can be prevented. Do not claim exactly-once email merely because an outbox exists. With delivery disabled, publish the feed without enqueueing email, matching the inspected workflow's preference.

The UI reads application progress and results from the run record. It does not poll the workflow engine or infer completion from elapsed time. A failed retryable activity records its failure and attempt on the run; retry policy and guarded transitions determine when the run becomes terminally failed. A replayed activity returns its recorded result, and each operation is still safe to repeat through its own guarded writes.

## Where Schema Fits

Effect `Schema` is the executable data contract at every boundary of this feature. It already underpins [public API contracts](../../server/core/api-contracts-schema-first.md); the [AI schema ownership rules](../../server/core/ai-boundaries.md#schema-ownership) extend the same discipline to model calls and workflow payloads. It is used at boundaries, not inserted as another layer between controllers and services.

The inspected Ample source defines Zod schemas in `src/mastra/schemas/daily-brief.ts`, including `BriefNewsItemSchema`, interview and topic schemas, and step schemas. Some are composed from database-derived schemas, and application model services import schemas from the Mastra folder. The proposed ownership reverses that dependency: application modules define their schemas independently; the workflow and provider layers consume them.

| Proposed schema | Owner and placement | Where it decodes |
| --- | --- | --- |
| `StartDailyBriefPayload`, `BriefRunStatus`, `DailyBriefView` (wire) and public errors | Brief module's shared contracts, in the `dailyBrief` `HttpApiGroup` | `HttpApi` on the server; the generated client on the browser; the tool definition reuses them |
| `DailyBrief` workflow payload, `BriefOutcome`, activity results | Brief module, server-only, beside the workflow | The engine on start, replay, and resume; application logic separately checks access and run state |
| `NewsCandidate` | News module, server-only | Normalization decodes mapped search data; when AI extraction is needed, `generateObject` decodes model output against the same schema |
| `InterviewTopics`, `InterviewDraft`, `BriefCopy`, `CompanySummary` | The owning module, server-only, beside the service that prompts | `generateObject`; a mismatch is a rejected-output result |
| Embedding vector | The gateway's response type | The provider layer; the news service checks model and dimension compatibility |
| Record variants for persistence | Each record's `Model.Class` | The repository; database constraints still enforce identity and integrity |

These names illustrate ownership; they are not implemented schemas. In one project, public brief contracts live under `src/lib/modules/brief/shared/contracts/`; generation and workflow schemas stay beside the owning module's services and workflow. In a monorepo, activate a shared contract package only when the wire contract crosses package boundaries.

A candidate can have a valid title and URL yet describe invented news. A scope id can be well formed yet belong to another user. A vector can have the correct dimensions yet use an incompatible model. `Schema` guards the value's structure; application rules and trusted evidence decide whether it may proceed. Do not re-decode identical trusted values at every internal call, and do not make a schema check perform the database duplicate check.

## Three different duplicate decisions

| Decision | Recommended identity and outcome |
| --- | --- |
| Is this the same source story? | Use a deterministic provider/source identifier or canonical source URL within the authorized catalog scope. Reuse the story. Titles alone are insufficient. |
| Could these sources describe the same event? | Embedding similarity retrieves candidates for `DuplicatePolicy`. A high score alone does not prove identity. Every candidate ends in a terminal disposition; nothing waits in a review queue. |
| Has this recipient already been offered this story for this audience? | Enforce a unique recipient + audience + canonical story relationship. A shared story can legitimately produce opportunities for different recipients. |

Exact-key uniqueness handles concurrent retries of the same source. It does not guarantee semantic uniqueness across different URLs. If strict semantic uniqueness becomes a requirement, add a serialized reconciliation/cluster decision; the initial vector lookup alone cannot provide it. Check candidates within the current batch as well as existing stored stories.

`DuplicatePolicy` ships in two stages, selected by configuration:

1. **Observe (launch default).** Only exact source keys count as duplicates. Similarity still runs and its nearest match and score are recorded on the disposition, but the candidate is accepted as new. This collects the labelled evidence needed to choose a threshold without dropping news on an untested number.
2. **Enforce.** Once a threshold is calibrated against those recorded pairs, a candidate above it that also agrees on deterministic evidence, such as publication window and named company, is linked as another source of the existing story and withheld from the brief as the same event. Below the threshold it is new.

Neither stage holds candidates for a person. A review queue with no review operation only drops news silently. If human review becomes a product requirement, add it as its own protected operation with an expiry.

An all-duplicate run completes with an explicit empty/no-new-opportunities result, not an assumed first invitation.

## Architectural changes versus the inspected source

- Move business orchestration out of `persistAndEmailTool` into application use cases and services behind controllers; wire them with layers at the composition root.
- Authorize the requested recipient/company/audience in the application boundary. An authenticated session alone is not permission to generate another recipient's brief.
- Validate candidates and await embeddings before accepting new stories, as requested. Check the exact source key first, resolve each candidate as its own retryable activity, and use similarity as recorded evidence until a threshold is calibrated.
- Run every activity as an execution identity acting for the recorded initiator and re-authorize on each business operation.
- Use the `LanguageModel` and `EmbeddingModel` services as the one model gateway; keep module-specific prompts and schemas with the services that understand them.
- Use explicit run state, scope, durable dispatch, repeat-safe stage outputs, and atomic final publication.
- Separate optional email delivery from publishing the brief. Preserve `disableEmail` behavior rather than enabling delivery during a structural change.
- Handle zero new interviews explicitly. The inspected persistence tool indexes `createdInterviews[0]` even when every opportunity was skipped.

## Acceptance scenarios for a future implementation

1. Personal and target-customer variants retain their news categories and audience selection; delivery remains off when requested.
2. HTTP and agent entrypoints authorize identically and return the same run contract. Forged recipient/company/audience identifiers are denied.
3. A malformed generated candidate or failed embedding produces no new accepted story.
4. Same source, changed title: reuse the story without an embedding call. Similar title, distinct event: do not link solely on similarity. In observe mode a similar candidate is accepted and its nearest match recorded.
5. Two simultaneous attempts at the same source/opportunity produce one canonical record/link; duplicate workflow delivery does not create a second run.
6. A new recipient can receive an opportunity for an existing story; a repeated recipient/audience/story cannot create a second invitation.
7. A restart after embeddings or after publication reuses application stage results and does not republish completed work.
8. Zero results and all duplicates have explicit outcomes and do not assume an invitation exists. Every candidate has a terminal disposition.
9. Email failure remains visible and retryable without rolling back the published brief.
10. One candidate's embedding failure retries that candidate only; the search and other candidates are not repeated.
11. Access revoked after start stops the run at its next business activity with an `accessRevoked` outcome and no publication.

These are acceptance criteria, not executed tests. This capture adds documentation and a visualization only.
