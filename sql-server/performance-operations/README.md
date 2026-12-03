# Performance Diagnosis and Production Operations

> **Training checkpoint:** Collect an execution plan and wait evidence before selecting a corrective action. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

### Q: Walk me through index strategy for a rapidly growing table.

**Answer:**

Index strategy for a growing table must balance read performance against write overhead. Every index speeds up reads but slows inserts and updates on that table.

**Process:**

```mermaid
flowchart TD
    A[Profile top 5 queries\nby execution count x duration] --> B[Identify missing indexes\nvia sys.dm_db_missing_index_details]
    B --> C[Design composite indexes\nbased on WHERE + ORDER BY columns]
    C --> D[Add INCLUDE columns\nto eliminate key lookups]
    D --> E[Measure write overhead\non insert/update benchmarks]
    E --> F{Write overhead\nacceptable?}
    F -->|Yes| G[Deploy index]
    F -->|No| H[Consider filtered index\nor partitioning]
    G --> I[Monitor fragmentation monthly]
```

**Composite index column order rule:**
`(Equality columns first) + (Range/ORDER BY columns last) + INCLUDE (non-key columns)`

❌ **Bad — no indexes beyond primary key on growing table:**
```sql
CREATE TABLE AuditLog (
    Id        BIGINT IDENTITY PRIMARY KEY,
    UserId    INT NOT NULL,
    Action    NVARCHAR(100),
    CreatedAt DATETIME2 NOT NULL
);

-- Support query: find all actions for a user in the last 30 days
SELECT Action, CreatedAt FROM AuditLog
WHERE UserId = @UserId AND CreatedAt >= DATEADD(DAY, -30, GETDATE())
ORDER BY CreatedAt DESC;
-- TABLE SCAN → 30+ seconds at 150 million rows
```

✅ **Good — composite covering index for the top query pattern:**
```sql
-- Equality on UserId, range on CreatedAt, INCLUDE avoids key lookup
CREATE INDEX IX_AuditLog_UserId_CreatedAt
ON AuditLog (UserId, CreatedAt DESC)
INCLUDE (Action)
WITH (ONLINE = ON);  -- non-blocking on SQL Server Enterprise
-- Index seek → under 100ms at 150 million rows

-- Monthly partitioning for archival without locking live data
CREATE PARTITION FUNCTION pf_AuditLogMonth (DATETIME2)
AS RANGE RIGHT FOR VALUES ('2025-01-01', '2025-02-01', '2025-03-01');
```

**Monitor index health:**
```sql
-- Missing indexes suggested by the optimizer
SELECT TOP 10
    mid.statement AS TableName,
    migs.avg_user_impact AS EstimatedImpact,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns
FROM sys.dm_db_missing_index_details mid
JOIN sys.dm_db_missing_index_groups mig ON mig.index_handle = mid.index_handle
JOIN sys.dm_db_missing_index_group_stats migs ON migs.group_handle = mig.index_group_handle
ORDER BY migs.avg_user_impact DESC;
```

> **Why this matters:** Under-indexed tables are one of the most common causes of production database slowdowns, and over-indexed tables slow down writes and increase storage. Interviewers want to see a deliberate, measurement-driven approach rather than "add an index on every column."

**💡 Production Example:**
An audit log table growing by 5 million rows per day had no indexes beyond the primary key. Support queries filtering by `UserId + Timestamp` took 30+ seconds. A composite index on `(UserId, CreatedAt DESC)` with `INCLUDE (Action, Details)` brought those queries under 100ms. Adding monthly range partitioning allowed old partitions to be archived without locking the live table.

---

### Q: A query is fast in staging but slow in production. How do you investigate?

**Answer:**

Staging and production differ in ways that directly affect query plan choices: data volume, data distribution (skew), index fragmentation, statistics freshness, and server configuration. A plan optimal for staging may be catastrophic for production.

**Investigation checklist:**

| Dimension | What to check |
|-----------|--------------|
| Data volume | Row counts in all involved tables |
| Data skew | Distribution of the parameter values in production |
| Execution plan | Actual plan in production — look for scans vs seeks |
| Parameter sniffing | Is a bad plan cached from an atypical first execution? |
| Statistics | When were statistics last updated? Accurate for production distribution? |
| Index fragmentation | High fragmentation causes optimizer to choose scans over seeks |
| Server config | MAXDOP, memory, cost threshold — may differ between envs |

```mermaid
flowchart TD
    A[Query slow in prod only] --> B[Get ACTUAL execution plan\nfrom production session]
    B --> C{Table scan\nor bad nested loop?}
    C -->|Scan| D[Check index fragmentation\nand statistics age]
    C -->|Bad nested loop| E[Check parameter sniffing\nClear plan cache for SP]
    D --> F{Statistics stale?}
    F -->|Yes| G[UPDATE STATISTICS TableName WITH FULLSCAN]
    F -->|No| H[Check data skew\nIs the parameter value an outlier?]
    E --> I{Plan cached with\nbad parameter values?}
    I -->|Yes| J[Add OPTION RECOMPILE\nor OPTIMIZE FOR UNKNOWN]
    I -->|No| K[Review join order\nand cardinality estimates]
```

❌ **Bad — ignoring parameter sniffing and data distribution differences:**
```sql
-- Procedure compiled with CustomerId=1 (10 orders) on first call
-- Cached plan: index seek
-- Called with CustomerId=9999 (500,000 orders)
-- Same cached seek plan → 12 seconds in production
CREATE PROCEDURE GetCustomerOrders @CustomerId INT AS
    SELECT * FROM Orders WHERE CustomerId = @CustomerId;
```

✅ **Good — addressing parameter sniffing:**
```sql
-- OPTIMIZE FOR UNKNOWN: uses average statistics, not the sniffed value
CREATE PROCEDURE GetCustomerOrders @CustomerId INT AS
    SELECT * FROM Orders WHERE CustomerId = @CustomerId
    OPTION (OPTIMIZE FOR (@CustomerId UNKNOWN));

-- Update statistics after significant data growth
UPDATE STATISTICS Orders WITH FULLSCAN;
```

**Retrieve the cached plan from production:**
```sql
SELECT TOP 1
    qs.execution_count,
    qs.total_elapsed_time / qs.execution_count AS avg_elapsed_ms,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
WHERE st.text LIKE '%GetCustomerOrders%'
ORDER BY qs.total_elapsed_time DESC;
```

> **Why this matters:** Staging environments rarely reproduce production data distributions or query plan choices. A developer who only tests on staging will be blind to parameter sniffing, cardinality estimation errors, and fragmentation — the three most common causes of production query regressions.

**💡 Production Example:**
A search query ran in 50ms on staging (10,000 rows, uniform distribution) but took 12 seconds in production (50 million rows, 80% of rows sharing the same `Status` value). The execution plan showed a table scan caused by parameter sniffing — the optimizer had cached a plan based on an atypical parameter value. Adding `OPTION (OPTIMIZE FOR UNKNOWN)` and running `UPDATE STATISTICS` with a full scan fixed it. Response time dropped to 80ms in production.



---
