# Indexes & Query Performance

> **Training checkpoint:** Compare an actual execution plan before and after changing a predicate or index. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 3. Indexes & Query Performance

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes
> 📚 Medium: https://medium.com/learning-sql/sql-server-indexes-clustered-nonclustered-covering-explained-9f1a2b3c4d5e

---

### Q21. What is the difference between a clustered and a non-clustered index?

**Answer:** A clustered index determines the physical storage order of the table's rows — the leaf level of the index IS the data pages. Because of this, a table can have only one clustered index. The primary key is clustered by default. A non-clustered index is a separate structure that stores the indexed key columns plus a row locator (the clustered key or RID for heaps). A heap is a table with no clustered index; non-clustered indexes on a heap use a physical Row ID (RID) which becomes invalid after row movement.

**Clustered vs Non-Clustered Index B-Tree Structure:**

```mermaid
flowchart TD
    subgraph CI["CLUSTERED INDEX — Data IS the leaf"]
        CR["Root Page\n(index key ranges)"] --> CB1["Branch Page"] & CB2["Branch Page"]
        CB1 --> CL1["Leaf Page\n= Actual Data Rows\n(OrderID 1-100)"]
        CB1 --> CL2["Leaf Page\n= Actual Data Rows\n(OrderID 101-200)"]
        CB2 --> CL3["Leaf Page\n= Actual Data Rows\n(OrderID 201-300)"]
    end

    subgraph NCI["NON-CLUSTERED INDEX — Separate structure"]
        NR["Root Page\n(index key ranges)"] --> NB1["Branch Page"]
        NB1 --> NL1["Leaf Page\n= Key + Row Locator\n(CustomerID → CK/RID)"]
        NL1 -->|"Key Lookup"| CL1
    end

    style CI fill:#1a1a2e,color:#eee
    style NCI fill:#16213e,color:#eee
```

❌ **Violates:**
```sql
-- Wrong: creating a second clustered index on the same table
CREATE CLUSTERED INDEX IX_Orders_OrderDate ON Orders(OrderDate);
-- If a clustered index already exists (e.g., on OrderID), this fails with an error
```

✅ **Satisfies:**
```sql
-- Correct: one clustered on the primary key, non-clustered on the search column
CREATE TABLE Orders (
    OrderID    INT          NOT NULL PRIMARY KEY CLUSTERED,  -- clustered index
    CustomerID INT          NOT NULL,
    OrderDate  DATE         NOT NULL,
    Amount     DECIMAL(10,2) NOT NULL
);

-- Non-clustered index for CustomerID lookups
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID ON Orders(CustomerID);

-- Non-clustered index for date-range queries
CREATE NONCLUSTERED INDEX IX_Orders_OrderDate  ON Orders(OrderDate);
```

---

### Q22. What is the leftmost prefix rule for composite indexes?

**Answer:** A composite (multi-column) index is useful only when queries filter or sort on a leading prefix of the indexed columns. An index on (LastName, FirstName, BirthDate) supports queries that filter on LastName alone, or on LastName + FirstName, or on all three. It cannot support a seek on FirstName alone or BirthDate alone because the B-tree is sorted by LastName first. Covering indexes add INCLUDE columns to store non-key data in the index leaf, avoiding a key lookup while not widening the sort key.

❌ **Violates:**
```sql
-- Index on (LastName, FirstName) but query only filters on FirstName
CREATE INDEX IX_Name ON Employees(LastName, FirstName);

-- This query CANNOT use the index for a seek:
SELECT * FROM Employees WHERE FirstName = 'Alice';  -- skips the leading column; causes a scan
```

✅ **Satisfies:**
```sql
-- Query uses leading column: index seek possible
SELECT * FROM Employees WHERE LastName = 'Smith';               -- seek on first col
SELECT * FROM Employees WHERE LastName = 'Smith' AND FirstName = 'Alice';  -- seek on both

-- Covering index: includes Amount to avoid key lookup
CREATE NONCLUSTERED INDEX IX_Orders_CustDate
    ON Orders(CustomerID, OrderDate)
    INCLUDE (Amount, Status);   -- extra columns in leaf, not in sort key
-- Query below is fully covered (no key lookup)
SELECT OrderDate, Amount, Status
FROM Orders
WHERE CustomerID = 42
  AND OrderDate >= '2024-01-01';
```

---

### Q23. What is an INCLUDE clause and how does it eliminate a key lookup?

**Answer:** When a non-clustered index seek finds the matching key, SQL Server then needs to retrieve additional columns not in the index — this is a key lookup (or RID lookup for heaps), which adds a random I/O per row. The INCLUDE clause stores extra columns in the leaf pages of the index without making them part of the sort key, making the index "covering" for a particular query. Key lookups become expensive when the query returns many rows, so covering indexes targeted at specific high-frequency queries can give dramatic performance gains.

❌ **Violates:**
```sql
-- Index only on CustomerID; query needs OrderDate and Amount too
CREATE INDEX IX_Orders_CustomerID ON Orders(CustomerID);

-- Execution plan shows KEY LOOKUP per row for OrderDate and Amount
SELECT CustomerID, OrderDate, Amount
FROM Orders
WHERE CustomerID = 100;
```

✅ **Satisfies:**
```sql
-- Covering index: all columns needed by the query are in the index
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID_Covering
    ON Orders(CustomerID)
    INCLUDE (OrderDate, Amount);   -- stored in leaf only; no key lookup needed

-- The query is now fully satisfied from the index alone
SELECT CustomerID, OrderDate, Amount
FROM Orders
WHERE CustomerID = 100;
```

---

### Q24. When does the query optimizer choose an index scan instead of an index seek?

**Answer:** An index seek navigates the B-tree to a specific range of rows; it is efficient for selective predicates. An index scan reads every page of the index; it is appropriate when a large percentage of rows must be read. The optimizer chooses a scan when: (1) no usable index exists for the predicate, (2) the predicate is non-sargable (e.g., wrapping a column in a function), (3) the estimated selectivity is low (most rows returned anyway), (4) table statistics are stale, or (5) an implicit data type conversion prevents index use.

❌ **Violates:**
```sql
-- Non-sargable: YEAR() function on indexed column prevents seek
SELECT OrderID FROM Orders
WHERE YEAR(OrderDate) = 2024;   -- wraps column in function; optimizer must scan all rows
```

✅ **Satisfies:**
```sql
-- Sargable rewrite: range condition lets the optimizer perform an index seek
SELECT OrderID FROM Orders
WHERE OrderDate >= '2024-01-01'
  AND OrderDate <  '2025-01-01';   -- range seek on OrderDate index

-- Update statistics to help optimizer choose seek
UPDATE STATISTICS Orders IX_Orders_OrderDate WITH FULLSCAN;
```

---

### Q25. What are the 6 most common non-sargable patterns and how do you rewrite them?

**Answer:** A predicate is sargable (Search ARGument ABLE) if SQL Server can use an index seek to evaluate it. Non-sargable patterns force full scans: (1) applying a function to the indexed column, (2) leading wildcard LIKE '%text', (3) implicit or explicit type conversion on the column, (4) negation with <>, (5) OR between unindexed columns, (6) arithmetic on the column side. The fix is always to move transformations to the constant/parameter side so the column appears bare on one side of the operator.

❌ **Violates:**
```sql
-- 6 non-sargable anti-patterns:
WHERE UPPER(LastName) = 'SMITH'          -- 1: function on column
WHERE LastName LIKE '%son'               -- 2: leading wildcard
WHERE CAST(OrderDate AS VARCHAR) = '2024-01-15'  -- 3: type conversion on column
WHERE Salary <> 50000                    -- 4: negation (may scan depending on stats)
WHERE City = 'NY' OR PostalCode = '10001'-- 5: OR on different unindexed columns
WHERE Salary * 1.1 > 55000              -- 6: arithmetic on column side
```

✅ **Satisfies:**
```sql
-- Sargable rewrites:
WHERE LastName = 'SMITH'                    -- 1: use CI_AS collation or fix data
WHERE LastName LIKE 'Smi%'                  -- 2: trailing wildcard is sargable
WHERE OrderDate = '2024-01-15'              -- 3: compare directly (ensure type match)
WHERE Salary > 50000 OR Salary < 50000      -- 4: explicit range if needed
WHERE City = 'NY'
UNION ALL
SELECT * ... WHERE PostalCode = '10001'     -- 5: UNION ALL for OR on different cols
WHERE Salary > 55000 / 1.1                  -- 6: move math to the constant side
```

---

### Q26. How do you read an execution plan and what do the key warning signs mean?

**Answer:** Execution plans show the estimated and actual cost of each operator as a percentage. Thick arrows indicate large row estimates flowing between operators — unexpectedly thick arrows point to missing indexes or bad cardinality estimates. A Key Lookup means a non-clustered index seek was followed by a clustered index lookup to fetch missing columns — fix it with INCLUDE. An implicit conversion warning (yellow exclamation mark) means column and parameter data types do not match, causing every row to be cast before comparison and blocking index seeks. A Sort operator with a spill warning means the sort ran out of memory grant.

❌ **Violates:**
```sql
-- Implicit conversion: parameter is VARCHAR but column is INT — causes scan
DECLARE @ID VARCHAR(10) = '42';
SELECT * FROM Orders WHERE CustomerID = @ID;
-- Execution plan shows IMPLICIT CONVERSION warning; index on CustomerID unused
```

✅ **Satisfies:**
```sql
-- Match data types: parameter matches column type exactly
DECLARE @ID INT = 42;
SELECT * FROM Orders WHERE CustomerID = @ID;  -- index seek; no conversion warning

-- Check execution plan XML for warnings programmatically
SELECT TOP 10 qs.total_elapsed_time / qs.execution_count AS avg_ms,
              qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
ORDER BY avg_ms DESC;
```

---

### Q27. What is parameter sniffing, and what are four ways to fix it?

**Answer:** Parameter sniffing occurs when SQL Server compiles a stored procedure's execution plan using the parameter values supplied on the first execution, then reuses that plan for all subsequent calls even when very different parameter values would benefit from a different plan. A plan optimal for "return 5 rows" may be catastrophic for "return 500,000 rows" because it chose nested loops instead of a hash join. Fix options: (1) OPTION(RECOMPILE) — recompile each execution, (2) OPTION(OPTIMIZE FOR UNKNOWN) — use average statistics, (3) local variable technique — copy parameters to local variables before use, (4) Query Store forced plan — pin the good plan.

❌ **Violates:**
```sql
-- Stored procedure with parameter sniffing problem
CREATE PROCEDURE GetOrders @CustomerID INT AS
    SELECT * FROM Orders WHERE CustomerID = @CustomerID;
-- First call with CustomerID=1 (1 order) creates a nested-loops plan;
-- subsequent call with CustomerID=999 (50,000 orders) reuses the same bad plan
```

✅ **Satisfies:**
```sql
-- Fix 1: RECOMPILE hint (best for highly variable data)
CREATE PROCEDURE GetOrders @CustomerID INT AS
    SELECT * FROM Orders WHERE CustomerID = @CustomerID
    OPTION (RECOMPILE);   -- fresh plan every time; adds ~1ms compile overhead

-- Fix 2: OPTIMIZE FOR UNKNOWN (use average stats, not sniffed value)
CREATE PROCEDURE GetOrdersUnknown @CustomerID INT AS
    SELECT * FROM Orders WHERE CustomerID = @CustomerID
    OPTION (OPTIMIZE FOR (@CustomerID UNKNOWN));

-- Fix 3: Local variable trick (breaks sniffing; uses average statistics)
CREATE PROCEDURE GetOrdersLocal @CustomerID INT AS
    DECLARE @LocalID INT = @CustomerID;
    SELECT * FROM Orders WHERE CustomerID = @LocalID;
```

---

### Q28. What is a filtered index and when should you use one?

**Answer:** A filtered index is a non-clustered index with a WHERE clause that indexes only a subset of rows. This is ideal for columns with highly skewed data distributions — for example, an IsDeleted flag where 99% of rows are 0 and only 1% are 1. Indexing only the IsDeleted = 0 rows (active records) creates a small, efficient index. Filtered indexes can also allow unique constraints on nullable columns (e.g., unique email among non-NULL values).

❌ **Violates:**
```sql
-- Full index on Status column: 98% of rows have Status='Completed'
-- Every query for Status='Pending' still scans the huge index
CREATE INDEX IX_Orders_Status ON Orders(Status);
```

✅ **Satisfies:**
```sql
-- Filtered index: only index the minority 'Pending' rows
CREATE NONCLUSTERED INDEX IX_Orders_PendingStatus
    ON Orders(OrderDate, CustomerID)
    WHERE Status = 'Pending';    -- tiny index; very fast for pending-order queries

-- Filtered unique index: allow multiple NULLs but enforce unique non-NULL emails
CREATE UNIQUE NONCLUSTERED INDEX UX_Employees_Email
    ON Employees(Email)
    WHERE Email IS NOT NULL;    -- multiple NULLs allowed; duplicates among real values blocked
```

---

### Q29. What is the difference between REORGANIZE and REBUILD for index fragmentation?

**Answer:** Index fragmentation increases over time as INSERT/UPDATE/DELETE operations leave pages partially full or out of logical order. REORGANIZE defragments online (table remains accessible), works page-by-page, and is gentle — suitable for 5-30% fragmentation. REBUILD recreates the index from scratch, produces a perfectly compact structure, and updates statistics — but it requires a lock (or uses online rebuild in Enterprise edition). The threshold guidance from Microsoft: reorganize at 5-30% fragmentation, rebuild above 30%.

❌ **Violates:**
```sql
-- Wrong: rebuilding every index nightly regardless of fragmentation wastes resources
-- and causes unnecessary blocking during business hours
EXEC sp_MSforeachtable 'ALTER INDEX ALL ON ? REBUILD';  -- brutal, locks tables
```

✅ **Satisfies:**
```sql
-- Check fragmentation first
SELECT OBJECT_NAME(i.object_id)    AS TableName,
       i.name                      AS IndexName,
       s.avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED') s
JOIN sys.indexes i ON i.object_id = s.object_id AND i.index_id = s.index_id
WHERE s.avg_fragmentation_in_percent > 5
ORDER BY s.avg_fragmentation_in_percent DESC;

-- REORGANIZE for 5-30%
ALTER INDEX IX_Orders_CustomerID ON Orders REORGANIZE;

-- REBUILD for > 30% (ONLINE = ON requires Enterprise edition)
ALTER INDEX IX_Orders_CustomerID ON Orders REBUILD WITH (ONLINE = ON);
```

---

### Q30. How do you find unused indexes using sys.dm_db_index_usage_stats?

**Answer:** Unused indexes waste write overhead — every INSERT, UPDATE, and DELETE must maintain every index on the table. sys.dm_db_index_usage_stats accumulates seek/scan/lookup/update counts since the last SQL Server restart. An index with zero seeks/scans but many user_updates is a pure write tax that should be evaluated for removal. Always check the last restart time before acting, and verify the index is not used at a time of year outside your observation window (e.g., year-end reporting).

❌ **Violates:**
```sql
-- Wrong: dropping indexes without checking usage stats — could remove a critical index
DROP INDEX IX_Orders_CustomerID ON Orders;   -- did you verify it's truly unused?
```

✅ **Satisfies:**
```sql
-- Find indexes with zero reads (potential candidates for removal)
SELECT OBJECT_NAME(i.object_id)            AS TableName,
       i.name                              AS IndexName,
       i.type_desc,
       COALESCE(u.user_seeks, 0)           AS Seeks,
       COALESCE(u.user_scans, 0)           AS Scans,
       COALESCE(u.user_lookups, 0)         AS Lookups,
       COALESCE(u.user_updates, 0)         AS Writes,
       (SELECT sqlserver_start_time FROM sys.dm_os_sys_info) AS StatsSince
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats u
       ON u.object_id = i.object_id
      AND u.index_id  = i.index_id
      AND u.database_id = DB_ID()
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
  AND i.index_id > 0                              -- exclude heaps
  AND COALESCE(u.user_seeks + u.user_scans + u.user_lookups, 0) = 0
ORDER BY COALESCE(u.user_updates, 0) DESC;        -- highest write cost first
```

---
