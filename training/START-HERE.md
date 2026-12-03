# Start Here — From Reading to Engineering Mastery

> **Training checkpoint · Navigate:** Choose a role-based path and write down the first deliverable you can verify before following the weekly sequence. [Training path](TRAINING-ARCHITECTURE.md).

This repository is a full-stack software engineering curriculum, not a list to memorize. Use it to build a mental model, write working code, explain trade-offs, and diagnose failures.

Use the [Training Architecture](TRAINING-ARCHITECTURE.md) to see how the stages fit together, follow the software architect track, and check whether your capstone is ready to defend.

## Choose Your Path

| Your goal | Start with | Continue with | Prove mastery with |
|---|---|---|---|
| New to software interviews | [Entry-Level Questions](../foundations/entry-level-questions.md) | [C#/.NET Core Guide](../dotnet/csharp.md), [SQL Server](../sql-server/guide-index.md), [DSA](../foundations/dsa.md) | Use the [Workbook Index](WORKBOOK-INDEX.md), then build a small CRUD API |
| Full-stack .NET + Angular | [C#/.NET Core Guide](../dotnet/csharp.md) | [ASP.NET Core Fundamentals](../dotnet/aspnet-core-fundamentals.md), [Angular](../frontend/angular.md), [TypeScript](../frontend/typescript.md) | Complete the [.NET](../dotnet/dotnet-backend-workbook.md) and [frontend](../frontend/frontend-engineering-workbook.md) capstones |
| Backend engineer | [ASP.NET Core Fundamentals](../dotnet/aspnet-core-fundamentals.md) | [API Design](../system-design/api-design.md), [Backend Patterns](../dotnet/backend-design-patterns.md), [SQL Server](../sql-server/guide-index.md) | Complete the [.NET](../dotnet/dotnet-backend-workbook.md) and [SQL](../sql-server/workbook-index.md) workbooks |
| System-design interviews | [System Design Interview Guide](../interviews/system-design-interview-guide.md) | [Fundamentals](../system-design/system-design-fundamentals-extended.md), [HLD](../system-design/hld.md), [Extended Designs](../system-design/system-design-extended.md) | Complete one [Systems Workbook](../system-design/systems-engineering-workbook.md) module and a 45-minute mock |
| Distributed systems | [Technology Fundamentals](../system-design/technologies-fundamentals.md) | [Distributed Patterns](../system-design/distributed-systems-patterns.md), [Advanced Topics](../system-design/advanced-topics.md), [Whitepapers](../system-design/whitepapers-architecture-deep-dive.md) | Explain and test a failure/recovery path |
| Production readiness | [Production Scenarios](../production/production-scenarios.md) | [Security](../production/security.md), [Cloud & DevOps](../production/cloud-devops.md), [PR Review](../production/pr-review.md) | Complete the production modules in the [Systems Workbook](../system-design/systems-engineering-workbook.md) |
| AI engineering | [AI in .NET](../ai/ai-dotnet.md) | [AI Engineering Design](../ai/ai-engineering-design.md), [AI System Design](../ai/ai-system-design.md) | Build an evaluated, observable RAG or tool workflow |
| Inference engineering | [AI Engineering Design](../ai/ai-engineering-design.md#aie-m3-transformer-shapes-attention-and-kv-state) | [Inference Engineering](../ai/inference-engineering.md), [AI System Design](../ai/ai-system-design.md) | Benchmark and operate a model server under an SLO |
| AI research and ML mathematics | [AI Mathematics & Research Workbook](../ai/ai-math-research-workbook.md) | [AI System Design](../ai/ai-system-design.md), [Inference Engineering](../ai/inference-engineering.md) | Derive, implement, reproduce, ablate, and publish one result |
| Company-focused preparation | [Company Interview Guides](../interviews/company-specific-interview-guides.md) | [Company System Designs](../system-design/companies-system-design.md), [Behavioral Mastery](../interviews/behavioral-interview-mastery.md) | Complete one technical and one STAR mock |

The [Guide Index](GUIDE-INDEX.md) describes every file and helps you find a specific topic. Use the [Engineering Practice Workbook Index](WORKBOOK-INDEX.md) when you want topic-wise questions, detailed answer keys, wrong/correct code, failure checks, and build tasks for every major domain.

When you are ready to move from reading to implementation, use [Hands-On Engineering Labs](HANDS-ON-LABS.md). Each lab begins with a weak design, defines an invariant and fault model, and ends with observable acceptance criteria.

## Topic-by-Topic Learning Paths

These sequences use the same navigation idea as roadmap.sh: each step opens a lesson or practice task. Open a step when you can explain the previous one without notes. Use the checkpoint to decide whether to move on or revisit a topic.

| Path | Follow in order | Checkpoint |
|---|---|---|
| SQL Server | [Model tables and constraints](../sql-server/database-design/practice.md#1-relational-modeling-normalization-constraints-and-ownership) → [Trace joins and counts](../sql-server/joins/README.md#2-joins) → [Reconcile imported rows](../sql-server/joins/practice.md#interview-drill-detect-missing-duplicate-rows-after-an-import) → [Read plans and tune indexes](../sql-server/indexes/practice.md#5-indexes-sargability-plans-and-statistics) → [Test concurrent writes](../sql-server/transactions/practice.md#6-transactions-isolation-locking-deadlocks-and-row-versioning) | Prove that a report includes employees with zero projects and catches a missing duplicate in staging. |
| ASP.NET Core | [Learn C# types and boundaries](../dotnet/dotnet-backend-workbook.md#module-1-c-types-nullability-records-exceptions-and-language-semantics) → [Trace middleware and DI](../dotnet/dotnet-backend-workbook.md#module-5-aspnet-core-pipeline-configuration-and-dependency-injection) → [Validate configuration at startup](../dotnet/dotnet-backend-workbook.md#interview-drill-catch-invalid-configuration-before-serving-requests) → [Design API contracts](../dotnet/aspnet-core-api-design.md) → [Test EF Core data access](../dotnet/dotnet-backend-workbook.md#module-7-entity-framework-core-and-data-access) | Boot the same API with valid and invalid config and show which instance can serve the first request. |
| Angular frontend | [Practice HTML and accessibility](../frontend/frontend-engineering-workbook.md#1-html-semantics-and-accessibility) → [Model API data in TypeScript](../frontend/frontend-engineering-workbook.md#5-typescript-modeling-generics-narrowing-and-api-boundaries) → [Learn Angular composition and DI](../frontend/frontend-engineering-workbook.md#6-angular-architecture-templates-di-lifecycle-and-signals) → [Build URL-driven filters](../frontend/frontend-engineering-workbook.md#interview-drill-make-angular-filters-survive-reload-and-back) → [Test RxJS cancellation](../frontend/frontend-engineering-workbook.md#8-rxjs-streams-flattening-cancellation-errors-and-sharing) | Share a search URL, reload, and use Back while the server responds slowly. Verify that the list always matches the active filter. |
| System design | [Estimate scale](../system-design/systems-engineering-workbook.md#4-system-design-method-requirements-and-capacity) → [Define the API contract](../system-design/systems-engineering-workbook.md#5-api-contracts-protocols-compatibility-and-pagination) → [Revalidate a catalog with ETags](../system-design/systems-engineering-workbook.md#interview-drill-revalidate-an-http-response-with-etags) → [Choose caching and storage](../system-design/systems-engineering-workbook.md#6-caching-cdns-load-balancing-and-traffic-management) → [Handle timeouts and backpressure](../system-design/systems-engineering-workbook.md#9-timeouts-retries-backpressure-and-resilience) | Trace a catalog read when the data is unchanged, when it changes, and when the backend is slow. |

Topic references: [SQL](https://roadmap.sh/sql), [ASP.NET Core](https://roadmap.sh/aspnet-core), [Angular](https://roadmap.sh/angular), and [System Design](https://roadmap.sh/system-design). The code, questions, and checkpoints above use this repository's examples.

## The Mastery Loop

Use this loop for every question or pattern. Reading alone creates familiarity; the final steps create usable skill.

1. **Predict** — answer the question before reading.
2. **Understand the problem** — name the failure, coupling, or constraint the concept addresses.
3. **Trace the “before” code** — identify exactly where it fails and under what input or load.
4. **Rebuild the “after” solution** — type it without copying, then run or mentally trace it.
5. **Explain the mechanism** — describe how data, control, errors, and state move through the solution.
6. **Challenge it** — ask what happens during retries, concurrency, partial failure, malicious input, and deployment.
7. **Compare trade-offs** — state when the concept is useful, unnecessary, or dangerous.
8. **Recall later** — revisit after 1 day, 1 week, and 1 month.

Use the [lab mastery rubric](HANDS-ON-LABS.md#mastery-rubric) to distinguish recognizing a term from being able to implement, recover, and operate it.

### A 75-Minute Study Session

| Time | Activity | Output |
|---:|---|---|
| 10 min | Recall yesterday’s topics without notes | Gaps to revisit |
| 20 min | Study one new topic | A one-paragraph mental model |
| 20 min | Recreate the before/after example | Working or traceable code |
| 15 min | Add one failure case and one test | Evidence the design works |
| 10 min | Explain it aloud and record trade-offs | Interview-ready explanation |

## Recommended 12-Week Sequence

Adjust the pace, but preserve the dependency order.

| Week | Focus | Core guides | Deliverable |
|---:|---|---|---|
| 1 | Language and OOP foundations | [C#/.NET Core](../dotnet/csharp.md), [OOP Patterns](../foundations/oop-design-patterns.md) | Model a small domain with tests |
| 2 | SQL and persistence | [SQL Server](../sql-server/guide-index.md), [Entity Framework](../dotnet/entity-framework.md) | Transactional repository with concurrency handling |
| 3 | HTTP and APIs | [ASP.NET Core Fundamentals](../dotnet/aspnet-core-fundamentals.md), [API Design](../system-design/api-design.md) | Validated, paginated REST API |
| 4 | Backend architecture | [Backend Patterns](../dotnet/backend-design-patterns.md), [Dependency Injection](../dotnet/dependency-injection.md) | Refactor a coupled use case |
| 5 | JavaScript and TypeScript | [JavaScript](../frontend/javascript.md), [TypeScript](../frontend/typescript.md) | Typed client with error mapping |
| 6 | Angular and reactive state | [Angular](../frontend/angular.md), [RxJS](../frontend/rxjs.md), [NgRx](../frontend/ngrx.md) | Feature with loading/error/empty states |
| 7 | Testing and review | [Unit Testing](../dotnet/unit-testing.md), [PR Review](../production/pr-review.md) | Test pyramid and written code review |
| 8 | System-design foundations | [Fundamentals](../system-design/system-design-fundamentals-extended.md), [Interview Framework](../interviews/system-design-interview-guide.md) | Capacity estimate and architecture sketch |
| 9 | Distributed systems | [Distributed Patterns](../system-design/distributed-systems-patterns.md), [Advanced Topics](../system-design/advanced-topics.md) | Failure-mode table for one workflow |
| 10 | Security and production | [Security](../production/security.md), [Production Scenarios](../production/production-scenarios.md) | Threat model, dashboards, and alerts |
| 11 | Cloud and delivery | [Cloud & DevOps](../production/cloud-devops.md), [Pipelines and Deployment Practice](../production/pipelines-deployment/README.md), [Azure DevOps](../production/azure-devops.md) | Verified release package and rehearsed rollout and rollback plan |
| 12 | Mock interviews | [Company Guides](../interviews/company-specific-interview-guides.md), [Behavioral Mastery](../interviews/behavioral-interview-mastery.md) | Two timed mocks and a gap report |

## Three Capstones

### 1. Production Checkout

Build a checkout API and Angular page. Include validation, authorization, idempotency, transaction boundaries, an outbox, retries with jitter, observability, and tests. Use:

- [Angular frontend patterns](../frontend/angular.md#frontend-design-patterns)
- [Backend design patterns](../dotnet/backend-design-patterns.md)
- [Dependency injection](../dotnet/dependency-injection.md)
- [Distributed systems patterns](../system-design/distributed-systems-patterns.md)
- [Security](../production/security.md)

### 2. Real-Time Collaboration

Design a collaborative document or whiteboard. Cover connection management, ordering, reconnects, conflict resolution, snapshots, permissions, presence, and regional failure. Use:

- [Real-Time Collaborative Systems](../system-design/real-time-collaborative-systems.md)
- [Social and Messaging Infrastructure](../system-design/social-messaging-infrastructure.md)
- [System Design Extended](../system-design/system-design-extended.md)
- [Mobile System Design](../system-design/mobile-system-design-extended.md)

### 3. Evaluated AI Assistant

Build a grounded assistant with retrieval, citations, tool authorization, prompt-injection defenses, evaluation datasets, cost limits, and tracing. Use:

- [AI in .NET](../ai/ai-dotnet.md)
- [AI Engineering Design](../ai/ai-engineering-design.md)
- [Inference Engineering](../ai/inference-engineering.md)
- [AI Mathematics & Research Workbook](../ai/ai-math-research-workbook.md)
- [AI System Design](../ai/ai-system-design.md)
- [Security Production Scenarios](../production/security-production-scenarios.md)

## What “I Know This” Means

You have command of a topic when you can do all of the following without reading the answer:

- define it in plain language;
- name the concrete problem it solves;
- show the failing “before” design and predict its failure;
- implement or sketch the “after” design;
- explain how control, data, errors, and state move;
- name at least two trade-offs and one misuse;
- discuss testing, security, observability, and operations;
- adapt it to a new example rather than repeating the guide’s example.

If one item is missing, that is your next study task—not a reason to reread the whole chapter.

## Mock-Interview Method

For system design, use a 45-minute clock:

1. 0–5 minutes: clarify users, features, scale, and success criteria.
2. 5–10 minutes: estimate traffic, storage, and bandwidth with explicit assumptions.
3. 10–20 minutes: define APIs, data model, and the high-level flow.
4. 20–35 minutes: deepen the riskiest path—consistency, ordering, fan-out, or failure recovery.
5. 35–42 minutes: cover security, observability, deployment, and cost.
6. 42–45 minutes: summarize trade-offs and the next bottleneck.

For coding or framework questions, use the repository’s standard answer sequence: **question → answer → problem → before → failure → after → mechanism → trade-offs → production checks → exercise**.

## Keep a Gap Log

After each session, record only four things:

```text
Topic:
What I could not explain:
The smallest experiment that will resolve it:
Review dates: tomorrow / next week / next month
```

This turns a very large repository into a personal queue of small, testable learning tasks.
