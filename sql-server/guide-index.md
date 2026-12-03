# 🗄️ SQL Server Interview Questions — Complete Guide

> **Training checkpoint · Foundations:** Predict which rows survive a join and how they are counted. Verify the result with sample rows and explain any difference. [Training path](../training/TRAINING-ARCHITECTURE.md#how-the-training-fits-together).

Browse the SQL Server interview guide by topic. Use the [SQL practice workbook](workbook-index.md) to test what you can explain and implement.

---

## Topic folders

1. <a id="1-select-filtering--aggregates"></a> [SELECT, Filtering & Aggregates](queries/README.md)
2. <a id="2-joins"></a> [JOINs](joins/README.md)
3. <a id="3-indexes--query-performance"></a> [Indexes & Query Performance](indexes/README.md)
4. <a id="4-stored-procedures-functions--dynamic-sql"></a> [Stored Procedures, Functions & Dynamic SQL](programmability/README.md)
5. <a id="5-triggers"></a> [Triggers](triggers/README.md)
6. <a id="6-transactions--concurrency"></a> [Transactions & Concurrency](transactions/README.md)
7. <a id="7-window-functions"></a> [Window Functions](window-functions/README.md)
8. <a id="8-ctes--subqueries"></a> [CTEs & Subqueries](ctes-subqueries/README.md)
9. <a id="9-database-design--normalization"></a> [Database Design & Normalization](database-design/README.md)
10. <a id="10-advanced-t-sql-patterns"></a> [Advanced T-SQL Patterns](advanced-tsql/README.md)

## Dedicated topics and practice

- [ACID properties](transactions/acid/README.md) and [transaction management](transactions/transaction-management.md)
- [Schema and data migrations](migrations/README.md)
- [Database sharding](scaling/sharding/README.md) and [partitioning, replication, and sharding practice](scaling/practice.md)
- [Performance diagnosis](performance-operations/README.md) and [backup, recovery, and security practice](backup-security/practice.md)
- [Durable work and outbox practice](durable-work/practice.md) and [EF Core and Dapper practice](ef-core-dapper/practice.md)
- [Side-by-side comparisons](comparisons/README.md) and [database engineering case studies](database-engineering/README.md)

## Summary

This guide covered 100 T-SQL interview questions across 10 key areas:

| Section | Topics |
|---------|--------|
| 1. SELECT, Filtering & Aggregates | WHERE vs HAVING, NULL handling, CASE, GROUP BY extensions, pagination, string/date functions |
| 2. JOINs | All JOIN types, CROSS/SELF/anti-joins, APPLY, multi-table, classic patterns |
| 3. Indexes & Query Performance | Clustered vs non-clustered, covering, sargability, execution plans, parameter sniffing |
| 4. Stored Procedures & Functions | Parameters, UDFs vs TVFs, TRY/CATCH, dynamic SQL, sp_executesql, upsert |
| 5. Triggers | AFTER/INSTEAD OF/DDL, inserted/deleted tables, multi-row safety, performance |
| 6. Transactions & Concurrency | ACID, isolation levels, locks, deadlocks, NOLOCK, SNAPSHOT, batch deletes |
| 7. Window Functions | OVER(), ranking, LAG/LEAD, FIRST/LAST_VALUE, running totals, ROWS vs RANGE |
| 8. CTEs & Subqueries | CTE syntax, recursive CTEs, CTE vs temp table, EXISTS vs IN, APPLY |
| 9. Database Design | Normalization, keys, foreign keys, soft delete, audit columns, partitioning |
| 10. Advanced T-SQL | MERGE, OUTPUT, JSON, STRING_AGG, PIVOT, temporal tables, gaps-and-islands |

---

*Generated for SQL Server 2019+ / Azure SQL Database. Most examples are compatible with SQL Server 2016+.*

---
