# Training Architecture and Software Architect Track

Start with the [12-week sequence](START-HERE.md#recommended-12-week-sequence) if you want a calendar. Use this guide to see which skills depend on each other, where to start, and what to demonstrate before marking a stage complete. The staged approach is inspired by the [Software Architect Roadmap](https://roadmap.sh/software-architect). The milestones use this repository's workbooks, labs, and projects.

## How the Training Fits Together

```text
Programming and data foundations
  → Build a working vertical slice
    → Design boundaries and compare alternatives
      → Handle failure, deploy, and recover
        → Complete and defend a capstone
```

A vertical slice is one small feature built all the way through, from the client or API to persistence and tests. For example, create an order from Angular, validate it in ASP.NET Core, and persist it in SQL Server. Keep adding capabilities to that same feature as you learn. This gives you a concrete place to apply each new concept and observe what improves.

| Stage | Learn and practice | Evidence that you can move on |
|---|---|---|
| 1. Foundations | [C# workbook](../dotnet/dotnet-backend-workbook.md), [SQL workbook](../sql-server/workbook-index.md), [DSA](../foundations/dsa.md), and [frontend workbook](../frontend/frontend-engineering-workbook.md) | Model an order with explicit invariants. Write a query that includes orders with zero items, explain its result, and write a test that catches an invalid state. |
| 2. Build a feature | [API design](../system-design/api-design.md), [DI lab](HANDS-ON-LABS.md#lab-1--dependency-injection-and-service-boundaries), [SQL and EF lab](HANDS-ON-LABS.md#lab-3--sql-ef-core-concurrency-and-pagination), and [Angular state lab](HANDS-ON-LABS.md#lab-5--angular-rxjs-and-ui-state) | Submit a valid order through the API and verify it survives a restart. Demonstrate an invalid request, a failed save, and a UI that can recover. |
| 3. Design the architecture | [Low-level design](../system-design/lld.md), [High-level design](../system-design/hld.md), and [Systems workbook](../system-design/systems-engineering-workbook.md) | Draw users, deployable components, data ownership, and the success/failure flow. Write an architecture decision record comparing two workable options. |
| 4. Operate under failure | [Idempotency and outbox lab](HANDS-ON-LABS.md#lab-2--idempotency-transactions-and-the-outbox-pattern), [Worker recovery lab](HANDS-ON-LABS.md#lab-4--durable-queues-backpressure-and-worker-recovery), [production scenarios](../production/production-scenarios.md), [security](../production/security.md), and [delivery](../production/azure-devops.md) | Demonstrate a retry, a worker crash, and a failed deployment. Show the persisted outcome, the signal that exposes the problem, and the recovery steps. |
| 5. Capstone and defense | [Choose a capstone](START-HERE.md#three-capstones) and use the [mock-interview method](START-HERE.md#mock-interview-method) | Present your code or design artifacts, test evidence, trade-offs, and the changes you would make if requirements shifted. |

Use the workbook for questions you can answer closed-book, the lab for implementation or failure practice, and the capstone to combine several decisions. Save evidence as you go so the final review is a review of work you have already done.

## Choose a Track After the Foundations

| Track | Main progression | Completion demonstration |
|---|---|---|
| Full-stack and backend | ASP.NET Core and DI → SQL and EF Core → Angular and state → testing → release and recovery | Production Checkout with a usable UI, a persisted order, replay-safe requests, and an observed failure and recovery. A backend-focused learner can use an API test client instead of the UI. |
| Software architect | Requirements and quality goals → constraints and data ownership → boundaries and contracts → alternatives → evolution and operations | Production Checkout or Real-Time Collaboration with a decision record, two sequence traces, capacity assumptions, a recovery plan, and a timed design defense. |
| AI and inference | [AI Engineering](../ai/ai-engineering-design.md) → [AI System Design](../ai/ai-system-design.md) → [Inference Engineering](../ai/inference-engineering.md) and [AI Mathematics & Research](../ai/ai-math-research-workbook.md) as needed | Evaluated AI Assistant with repeatable quality checks, cost and latency measurements, and a documented fallback. For inference depth, add a serving benchmark with comparable traffic and configuration across runs. |

Use the [Workbook Index](WORKBOOK-INDEX.md) for the complete set of topic paths. Company-specific and behavioral prep can run alongside any track. They can draw on the decisions and failures you recorded during training.

## Worked Architecture Decision: How Should Checkout Deliver Receipts?

**Question:** A checkout API records an order in SQL Server and sends an email receipt. What should happen if the email provider is slow or unavailable?

**Answer:** Treat a committed order and a delivered receipt as separate outcomes. Save the order and the obligation to send its receipt in one database transaction. Send the receipt asynchronously and make its pending or failed state observable.

**What problem does it solve?** A customer can receive an error even though their order committed. At the same time, the system can lose the receipt if the process stops after committing the order but before sending it.

❌ **Before: send the receipt within the request.**

```text
POST /orders → commit order → call email provider → return 201 Created
                       └─ provider timeout → request fails after the order already exists
```

✅ **After: store the receipt intent with the order.**

```text
POST /orders → commit [order + receipt outbox row] → return 201 Created
worker → claim pending receipt → call email provider → record delivery outcome
```

### ADR-001: Persist receipt intent and deliver it asynchronously

**Status:** Proposed for the training project. **Deciders:** Learner and design reviewer.

**Context:** A single team owns checkout and one SQL Server database. The receipt may arrive after the order confirmation. During a provider outage, committed orders must remain available and pending receipts must be recoverable. Assume 25 successful orders per second at peak and one receipt per order. A 10-minute outage at that rate can accumulate `25 × 600 = 15,000` pending receipts before accounting for any partial provider capacity.

| Option | What it buys | What it costs |
|---|---|---|
| Send inside the API request | Few moving pieces in the happy path | Provider latency and failures affect checkout. A timeout can leave order and receipt state ambiguous to the caller. |
| Save the order, then publish directly to a broker | Lets workers scale independently | A crash between the SQL commit and broker publish can lose the receipt intent. Publishing first can send a receipt for an order that never committed. |
| Save order and outbox row together, then process asynchronously | The order and receipt intent either commit together or roll back together | Requires a relay, retry policy, monitoring, and an explicit approach to duplicate delivery. |

**Decision:** Use the transactional outbox with a bounded worker. Keep SQL Server as the first durable boundary for this project. Revisit the delivery topology if several independent consumers need the same order event or if measured catch-up time exceeds the agreed delivery goal.

**How it works now:** The request returns once the database commits. A worker claims the pending row and attempts delivery. If it crashes before recording a successful send, another attempt may run even if the provider accepted the first call. Use a stable provider idempotency key where supported. If the provider has no deduplication guarantee, document the residual duplicate risk and how ambiguous outcomes are reconciled. Handle repeated checkout requests with their own idempotency key. Work through the implementation in the [Outbox lab](HANDS-ON-LABS.md#lab-2--idempotency-transactions-and-the-outbox-pattern).

**Production checks:** Track pending receipt count, age of the oldest undelivered receipt, and delivery failures. Limit retries and provide a path to inspect and replay terminal failures. At a measured recovery throughput of 75 receipts per second with 25 new receipts per second, the net drain rate is 50 per second. Clearing 15,000 pending receipts would take about 300 seconds under those assumed rates. Validate that the provider quota and your worker can sustain the recovery rate.

**Try it:** Simulate a provider timeout after it accepts a receipt. Explain what the API caller sees, which database rows exist, and which identifier the worker reuses on retry. Then double peak arrivals and recalculate recovery time. At 50 new receipts per second, a 10-minute outage creates 30,000 pending receipts. With the same 75-per-second recovery throughput, the net drain is 25 per second and catch-up takes roughly 20 minutes.

## Capstone Completion Checklist

- [ ] **Scope:** Name the users, critical use case, constraints, non-goals, and measurable quality targets.
- [ ] **Design:** Show the component boundaries, owner of each important data item, API or event contracts, and normal and failed request flows.
- [ ] **Decision:** Record at least one decision with two viable alternatives, consequences, and a condition that would change it.
- [ ] **Verification:** Save evidence for a happy path, invalid input or denied access, and a retry or failure. For a design-only capstone, use sequence traces and a small simulation or experiment for the riskiest assumption.
- [ ] **Operations:** Identify what to monitor, how to roll out and recover, and which limits matter under load.
- [ ] **Defense:** Explain the design without notes and adapt it to one new constraint, such as doubled traffic, stricter cost, or a dependency outage.

For each stage, keep one record: `Stage | Evidence link | Scenario tested | Result | Gap to revisit`. If a check fails, record the next experiment and return to the relevant workbook or lab. Move forward once the evidence supports the checkpoint.
