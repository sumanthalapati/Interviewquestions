# SQL Server & Data Engineering Practice Workbook

> **Training checkpoint · Build:** Predict query results, run them with missing and repeated rows, and save the results that distinguish the before and after queries. [Training path](../training/TRAINING-ARCHITECTURE.md#how-the-training-fits-together).

Use this workbook after reading [SQL Server](guide-index.md), [Entity Framework Core](../dotnet/entity-framework.md), and the database sections of [System Design Fundamentals](../system-design/system-design-fundamentals-extended.md). It is organized by topic, not difficulty labels. Work closed-book first, run the examples in a disposable database, inspect actual execution plans, and write down why an answer remains correct under concurrency and failure.

For every module:

1. Predict the result or failure before executing anything.
2. Explain the invariant the database must protect.
3. Repair the wrong/before example.
4. Verify the answer with data, plans, waits, or recovery evidence.
5. Record the trade-off rather than declaring one technique universally best.

## Workbook Index

1. <a id="1-relational-modeling-normalization-constraints-and-ownership"></a> [Relational modeling, normalization, constraints, and ownership](database-design/practice.md)
2. <a id="2-sql-semantics-null-joins-sets-and-aggregates"></a> [SQL semantics: NULL, joins, sets, and aggregates](joins/practice.md)
3. <a id="3-ctes-window-functions-rollup-cube-and-grouping"></a> [CTEs, window functions, ROLLUP, CUBE, and GROUPING](window-functions/practice.md)
4. <a id="4-top-offset-fetch-and-keyset-pagination"></a> [TOP, OFFSET-FETCH, and keyset pagination](queries/practice.md)
5. <a id="5-indexes-sargability-plans-and-statistics"></a> [Indexes, SARGability, plans, and statistics](indexes/practice.md)
6. <a id="6-transactions-isolation-locking-deadlocks-and-row-versioning"></a> [Transactions, isolation, locking, deadlocks, and row versioning](transactions/practice.md)
7. <a id="7-concurrency-idempotency-durable-work-and-outbox-processing"></a> [Concurrency, idempotency, durable work, and outbox processing](durable-work/practice.md)
8. <a id="8-stored-procedures-functions-triggers-and-temporary-structures"></a> [Stored procedures, functions, triggers, and temporary structures](programmability/practice.md)
9. <a id="9-partitioning-replication-and-sharding"></a> [Partitioning, replication, and sharding](scaling/practice.md)
10. <a id="10-backup-recovery-integrity-and-security"></a> [Backup, recovery, integrity, and security](backup-security/practice.md)
11. <a id="11-performance-diagnosis-and-production-operations"></a> [Performance diagnosis and production operations](performance-operations/practice.md)
12. <a id="12-ef-core-dapper-and-production-data-access-scenarios"></a> [EF Core, Dapper, and production data-access scenarios](ef-core-dapper/practice.md)


Extra study: [ACID](transactions/acid/README.md) · [Migrations](migrations/README.md) · [Sharding](scaling/sharding/README.md)

---

[Complete the cumulative SQL production capstone](capstone/README.md).
