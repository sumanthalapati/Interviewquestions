# Partitioning, Replication, and Sharding — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 9. Partitioning, Replication, and Sharding

### Concept map

- Table partitioning divides one logical table/index inside a database; it does not create independent write scale by itself.
- Partition elimination needs predicates aligned with the partition key and compatible expressions/types.
- Replication creates copies for availability/read placement; asynchronous replicas can be stale.
- Sharding assigns ownership to independent databases using a routing key/map.
- A good shard key balances bytes/request rate, preserves common locality, is stable, and supports controlled rebalancing.
- Cross-shard queries/transactions, global uniqueness, schema rollout, backup, and resharding are first-class costs.

### Wrong/before scale plan

```text
Problem: Orders primary has slow queries.
Plan: shard by CountryCode immediately and send all reads to replicas.
```

This does not diagnose query/index/lock causes, one country can dominate, global reports fan out, and immediate read-after-write may return stale results.

### Corrected/after decision sequence

```sql
-- Partition-aligned retention query (illustrative monthly boundary).
SELECT OrderID, CreatedAt, Total
FROM Orders
WHERE CreatedAt >= @MonthStart
  AND CreatedAt <  @NextMonthStart;
```

```text
1. Measure bottleneck and headroom.
2. Repair queries/indexes/archive/connection and transaction issues.
3. Choose partitioning for manageability/elimination where applicable.
4. Add replicas only for compatible stale-read workloads and failover goals.
5. Shard when measured capacity, tenant-isolation, sovereignty, or availability requirements justify the added distributed-systems cost.
6. Use stable logical buckets -> physical shards for controlled movement.
```

### Practice questions

1. Why can a partitioned table still scan every partition?
2. What user behavior reveals asynchronous replication lag?
3. Compare range, hash, tenant, and directory-based sharding.
4. Why are logical buckets useful during resharding?
5. Why is replication not backup?

### Detailed answer key

1. Predicate lacks the partition key, wraps it incompatibly, uses implicit conversion, or requests most/all ranges. Partitioning primarily helps manageability and aligned access; verify elimination in the plan.
2. A user writes then reads from a lagging replica and sees old/missing state. Route read-your-writes to leader/session-consistent replica or use commit positions/tokens according to workflow.
3. Range preserves range locality but hot newest ranges/skew; hash balances better but scatters ranges; tenant preserves ownership but large tenants skew; directory offers flexible placement but needs a highly available cached map/control plane.
4. Hash into many stable logical buckets, then map buckets to physical shards. Moving selected buckets changes placement without changing the key formula or remapping almost every entity.
5. Deletion, corruption, or bad writes can replicate everywhere. Backups provide independent point-in-time recovery; only tested restore proves recoverability.

### Production and failure checks

- Track per-partition/shard bytes, QPS, p99, locks, connections, top keys, and growth—not fleet averages.
- Measure replica lag in time/bytes/commit position and declare read guarantees per workflow.
- Version/cache shard maps; test stale routing and movement cutover/rollback.
- Automate schema migrations, backup, restore, integrity, and failover across every shard.
- Keep analytics/fan-out off latency-critical transactional paths when possible.

### Build task

Design five-year order retention with monthly partitions, one asynchronous reporting replica, and future customer sharding. Show queries that do/do not eliminate partitions, define read-your-writes routing, and write a bucket-migration timeline with copy, catch-up, verify, cutover, and rollback.

---
