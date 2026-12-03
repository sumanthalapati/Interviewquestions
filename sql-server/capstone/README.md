# SQL Production Capstone

> **Training checkpoint:** Run a complete workflow with SQL Server and collect evidence of correct behavior under failure. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## Cumulative SQL Production Capstone

Build a small order-processing database and application that demonstrates every workbook domain:

1. Normalized schema with database constraints and versioned migrations.
2. Reporting query using windows and safely labeled grouping sets.
3. Offset and signed keyset endpoints with supporting indexes.
4. Idempotent order creation, optimistic update, outbox, and lease-based relay.
5. Concurrent oversell/deadlock tests and measured retry behavior.
6. Query Store/plan/statistics investigation under skew and load.
7. Partition/replica/shard evolution plan with explicit thresholds.
8. Least-privilege identities, audit, backup chain, point-in-time restore drill, and achieved RPO/RTO.
9. EF Core plus one justified Dapper/procedure path.
10. Engineering report containing invariants, plans, failure timeline, metrics, trade-offs, and remaining risks.

**Completion standard:** You can predict semantics, write the query, read the plan, reproduce concurrency failure, repair it, and prove recovery. Memorizing syntax without observable correctness under load and failure is not mastery.
