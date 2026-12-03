# Performance Diagnosis and Production Operations — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 11. Performance Diagnosis and Production Operations

### Concept map

- Diagnose from user symptom and time window through waits/resources, workload, plans, and data distribution.
- Query duration = queue/blocking + CPU + I/O + memory/spill + network/client effects; “slow SQL” has multiple causes.
- Query Store preserves plan/runtime history and supports regression investigation.
- DMVs are current/cumulative views and reset; capture context and baselines.
- Wait statistics guide investigation but are not fixes by themselves.
- Parameter sensitivity, memory grants, tempdb, log, storage, and connection pools interact.

### Wrong/before incident response

```text
1. Sort top queries by average duration.
2. Add every missing-index recommendation.
3. Clear the plan cache.
4. Restart SQL Server if still slow.
```

This destroys evidence, ignores blocking/resource saturation and tail behavior, and can increase write cost with redundant indexes.

### Corrected/after investigation flow

```text
symptom/SLO + exact time
 -> request/query correlation and affected cohort
 -> waits/blocking/deadlocks/resource saturation
 -> top workload delta (CPU, reads, writes, duration, executions)
 -> captured actual plan in a safe reproduction, or Query Store compiled-plan/runtime history
 -> estimate-vs-actual rows where actual execution data is available
 -> parameter/data/statistics/index/transaction cause
 -> reversible hypothesis and controlled test
 -> canary/monitor/rollback
```

### Practice questions

1. A query's duration rose but CPU and reads did not. What do you inspect next?
2. What do sort/hash spills reveal, and why is “add memory” incomplete?
3. How can a connection-pool increase make database latency worse?
4. Why might forcing the old plan be useful yet temporary?
5. What evidence distinguishes parameter sensitivity from general plan regression?

### Detailed answer key

1. Blocking/lock waits, queue/resource semaphore, network/client consumption, log flush, I/O latency, and execution count/concurrency. Break duration into wait/CPU and correlate the same interval.
2. Granted memory was insufficient for actual work, often due to underestimates/skew or concurrency pressure. Fix cardinality/query/index/data issues or grant behavior; blindly increasing memory can reduce concurrency or mask the cause.
3. It multiplies concurrent queries/locks/memory/CPU, causing queueing and context switching. A pool is a backpressure boundary; size globally against database capacity and query latency.
4. It can restore service quickly while investigation continues. Data/distribution/schema may evolve, and the old plan may be wrong for other parameters. Preserve evidence and implement a durable fix/monitoring.
5. Compare plans/metrics across parameter values and distributions. If rare/common parameters need opposing strategies and reuse causes swings, sensitivity is likely. A universally worse candidate after code/index/stats change indicates broader regression.

### Production and failure checks

- Establish baseline SLO/load/plan statistics before incidents.
- Preserve Query Store, blocking/deadlock graphs, plans, parameters safely, and deployment timeline.
- Measure p50/p95/p99 and concurrency, not averages alone.
- Make one reversible change at a time; predict the metric that should move.
- Review index/statistics maintenance based on measured fragmentation/change/workload, not ritual schedules.

### Build task

Create a reproducible incident: skewed parameter, stale stats, blocking transaction, and tempdb spill. Diagnose without restarting/clearing cache, produce an evidence timeline, apply one fix per cause, and prove both improvement and absence of a new regression.

---
