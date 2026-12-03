# Deployment: Canary, Compatibility, and Rollback

> **Training checkpoint:** Decide whether to advance or halt a release using release-specific metrics. Then verify recovery for both traffic and data. [Pipelines and deployment](README.md).

## Interview question: How should a team roll out a checkout API change safely?

**Answer:** Choose an exposure strategy, verify the new release on representative traffic, and decide in advance how to halt or recover. The pipeline's success tells you that its steps ran. Customer and system signals tell you whether the release is safe to expand.

**Before this concept:** Replace every replica at once, check one `/health/ready` response, and declare success. If the new code changes request behavior or invalidates old data assumptions, all users can be affected at once.

❌ **Wrong/before example:** The readiness signal is the entire release gate.

```text
Deploy revision B to 100% of instances
GET /health/ready → 200
Mark the release successful
```

**What problem does it solve?** The checkout endpoint can return HTTP 200 for health while failing real order submissions. In addition, code rollback is unsafe if a migration has already removed a column the previous release needs.

✅ **After/correct example:** For this exercise, route 5% of eligible requests to revision B while A remains the baseline. Use the same tested artifact identified by the [pipeline lesson](pipelines.md). Keep both revisions compatible with the shared schema.

```text
Before routing traffic:
  Apply the additive schema migration. Verify old and new code can read and write.
  Start B and verify readiness plus a test checkout with no real charge.

At 5%:
  Compare A and B for checkout errors, p95 latency, and completion rate.
  Hold when the observation window or sample size is too small.
  Halt on a threshold breach, or immediately on a duplicate charge or data loss.

If healthy:
  Repeat at 25%, then at 100%, with a fresh observation at each stage.

If unhealthy:
  Stop promotion, route traffic to A, and preserve evidence for diagnosis.
  Verify the traffic actually returned to A and checkout recovered.
  Reconcile in-flight operations and any writes B already committed.
```

**How it works now:** Assume the exercise requires at least 10 minutes and 200 candidate checkout requests before promoting. Halt when the candidate's failure rate exceeds the baseline by more than one percentage point after meeting the minimum sample. A has 19 failures in 3,800 requests (0.5%). B has 8 in 200 (4%). The gap is 3.5 percentage points, so halt when the window is met. Combining both revisions yields 27 failures in 4,000 requests, about 0.68%, which can hide the problem. In practice, set minimum sample and time from the service's traffic, variability, and acceptable exposure. Compare similar request mixes and use immediate stop signals for correctness failures.

### Choose a deployment strategy

| Strategy | What changes first | When to choose it |
|---|---|---|
| Rolling | A subset of instances is replaced at a time. | You want to limit temporary capacity overhead and mixed versions can coexist. |
| Blue-green | A separate environment starts and is verified before traffic switches. | You can afford the spare environment and want a fast traffic switch. Verify both versions are compatible with shared data. |
| Canary | A measurable traffic cohort uses the candidate first. | You can route and observe by revision, and have enough representative traffic to judge the candidate. |
| Feature flag | A new behavior activates for a chosen cohort after the code is deployed. | You need to switch off a feature independently of the binary. It cannot undo a startup failure or already-committed writes. |

**Production checks:** Keep an exact record of artifact, configuration revision, and migration version. For a live rename, add the replacement column first, keep writes compatible during the overlap, backfill and verify data, and move reads over before removing the old column in a later release. If the old app cannot read the current schema or data, restoring traffic to it can worsen the incident. Prefer a tested compatible forward fix or use the planned data recovery procedure. Restoring a whole database can discard valid writes made after the restore point. See [SQL Server migrations](../../sql-server/migrations/README.md) and the [Azure DevOps deployment strategies reference](../azure-devops.md#section-8--deployment-strategies).

### Workbook questions and answers

1. **The pipeline is green and every replica is ready. Is the rollout complete?** No. Verify the customer-facing path and watch signals scoped to the candidate revision. Readiness does not prove business correctness.
2. **B has one error after 20 requests. Should the pipeline promote it after 10 minutes?** Hold under the exercise rule because the candidate has not reached 200 requests. Halt immediately if the error is a correctness stop signal. Set a review deadline so the hold cannot silently turn into promotion.
3. **Which part of rollback is still unfinished after routing back to A?** Check A is healthy and serving traffic, drain or otherwise handle B's in-flight requests, and reconcile already-committed writes, jobs, and external effects. Traffic rollback cannot reverse those effects.

**Try it:** In a lab or simulation, give revision B a healthy readiness endpoint and inject errors only into a test checkout flow. Show that readiness passes but the release gate halts. Record the traffic split before and after rollback, checkout completion rates by revision, and how you verified there was no duplicate order or charge in the test data.
