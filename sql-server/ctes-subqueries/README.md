# CTEs & Subqueries

> **Training checkpoint:** Compare a CTE and a temporary table for one query and record the plan or readability trade-off. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 8. CTEs & Subqueries

> 📚 Reference: https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql
> 📚 Medium: https://medium.com/learning-sql/cte-vs-subquery-vs-temp-table-sql-server-complete-guide-8b9c0d1e2f3a

---

### Q71. What is a CTE, how do you define multiple CTEs, and what is the re-evaluation caveat?

**Answer:** A Common Table Expression (CTE) is a named temporary result set defined with the WITH keyword, scoped to the immediately following SELECT, INSERT, UPDATE, or DELETE statement. Multiple CTEs are chained with commas after the first WITH. A CTE is not materialized by default — it is re-evaluated every time it is referenced, unlike a temp table. If a CTE is referenced twice in the same query, it may execute twice; for expensive CTEs referenced multiple times, a temp table is more efficient.

❌ **Violates:**
```sql
-- CTE referenced twice: may be evaluated twice (expensive if complex)
WITH ExpensiveCTE AS (
    SELECT CustomerID, SUM(Amount) AS Total
    FROM Orders GROUP BY CustomerID
)
SELECT a.CustomerID FROM ExpensiveCTE a
JOIN ExpensiveCTE b ON a.CustomerID = b.CustomerID AND a.Total > b.Total * 0.9;
-- ExpensiveCTE may scan Orders twice
```

✅ **Satisfies:**
```sql
-- Multiple chained CTEs: each references the previous
WITH
ActiveCustomers AS (
    SELECT CustomerID, Name FROM Customers WHERE IsActive = 1
),
CustomerRevenue AS (
    SELECT c.CustomerID, c.Name, SUM(o.Amount) AS TotalRevenue
    FROM ActiveCustomers c
    JOIN Orders o ON c.CustomerID = o.CustomerID
    GROUP BY c.CustomerID, c.Name
),
RankedCustomers AS (
    SELECT *, DENSE_RANK() OVER (ORDER BY TotalRevenue DESC) AS RevenueRank
    FROM CustomerRevenue
)
SELECT * FROM RankedCustomers WHERE RevenueRank <= 10;
```

---

### Q72. How do recursive CTEs work, and how do you generate an org hierarchy or date sequence?

**Answer:** A recursive CTE has two parts separated by UNION ALL: an anchor member (the base case, executed once) and a recursive member (references the CTE itself, executed repeatedly until no more rows are produced). SQL Server prevents infinite loops with MAXRECURSION (default 100; set to 0 for unlimited). The recursion depth is tracked with a counter column. For hierarchy traversal, the anchor is the root rows; the recursive member joins to find children. For date sequences, the anchor is the start date and the recursive member adds one interval per iteration.

❌ **Violates:**
```sql
-- Wrong: tries to use a regular CTE for hierarchy (non-recursive; only gets one level)
WITH DirectReports AS (
    SELECT EmployeeID, Name, ManagerID FROM Employees WHERE ManagerID IS NULL
)
SELECT * FROM DirectReports;   -- only root employees; no recursion to find their reports
```

✅ **Satisfies:**
```sql
-- Recursive CTE: full org hierarchy with level and path
WITH OrgHierarchy AS (
    -- Anchor: top-level employees (no manager)
    SELECT EmployeeID, Name, ManagerID,
           0                            AS Level,
           CAST(Name AS NVARCHAR(4000)) AS Path
    FROM Employees WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive: find each employee's direct reports
    SELECT e.EmployeeID, e.Name, e.ManagerID,
           h.Level + 1,
           CAST(h.Path + ' > ' + e.Name AS NVARCHAR(4000))
    FROM Employees e
    JOIN OrgHierarchy h ON e.ManagerID = h.EmployeeID
)
SELECT Level, Path, Name FROM OrgHierarchy ORDER BY Path
OPTION (MAXRECURSION 50);

-- Date sequence from 2024-01-01 to 2024-01-31
WITH Dates AS (
    SELECT CAST('2024-01-01' AS DATE) AS d
    UNION ALL
    SELECT DATEADD(DAY, 1, d) FROM Dates WHERE d < '2024-01-31'
)
SELECT d FROM Dates OPTION (MAXRECURSION 31);
```

---

### Q73. When should you use a CTE vs a temp table vs a table variable?

**Answer:** CTEs are syntax sugar — readable and scoped to one statement, but not persisted and may re-evaluate. Temp tables (#temp) are physical objects in tempdb with statistics, indexes, and visibility to nested stored procedures; they are best for large intermediate result sets or when the data is reused multiple times. Table variables (@table) are memory-hinted but can spill to disk; they have no statistics (the optimizer assumes 1 row), no parallelism support, and cannot be indexed in older SQL versions — avoid for large datasets. Rule of thumb: CTE for readability on small data, temp table for large intermediate results, table variable only for small lookup sets.

❌ **Violates:**
```sql
-- Table variable with 500,000 rows: optimizer estimates 1 row; catastrophically bad plan
DECLARE @BigResult TABLE (CustomerID INT, Revenue DECIMAL(18,2));
INSERT INTO @BigResult SELECT CustomerID, SUM(Amount) FROM Orders GROUP BY CustomerID;
-- Optimizer assumes @BigResult has 1 row; nested loop chosen over hash join; very slow
```

✅ **Satisfies:**
```sql
-- Temp table: has statistics, can be indexed, supports parallel plans
CREATE TABLE #CustomerRevenue (
    CustomerID INT PRIMARY KEY,
    Revenue    DECIMAL(18,2)
);
INSERT INTO #CustomerRevenue SELECT CustomerID, SUM(Amount) FROM Orders GROUP BY CustomerID;

-- Now the optimizer has accurate statistics for the join
SELECT c.Name, r.Revenue
FROM Customers c
JOIN #CustomerRevenue r ON c.CustomerID = r.CustomerID
ORDER BY r.Revenue DESC;

DROP TABLE #CustomerRevenue;
```

---

### Q74. What is the N+1 risk of scalar subqueries in SELECT?

**Answer:** A correlated scalar subquery in the SELECT list executes once per row of the outer query. If the outer query returns 10,000 rows, the subquery runs 10,000 times — this is the N+1 problem familiar from ORM frameworks. It is especially dangerous when the subquery hits a large table. The fix is to rewrite the scalar subquery as a JOIN to a pre-aggregated derived table or use a window function, reducing the table scans to one.

❌ **Violates:**
```sql
-- Correlated scalar subquery: executes once per Customer row (N+1)
SELECT c.CustomerID, c.Name,
       (SELECT SUM(Amount) FROM Orders o WHERE o.CustomerID = c.CustomerID) AS TotalSpent,
       (SELECT COUNT(*)    FROM Orders o WHERE o.CustomerID = c.CustomerID) AS OrderCount
FROM Customers c;
-- Two separate correlated subqueries; each scans Orders once per customer row
```

✅ **Satisfies:**
```sql
-- Single aggregation JOIN: Orders scanned once; O(1) not O(n)
SELECT c.CustomerID, c.Name,
       COALESCE(o.TotalSpent, 0)  AS TotalSpent,
       COALESCE(o.OrderCount, 0)  AS OrderCount
FROM Customers c
LEFT JOIN (
    SELECT CustomerID,
           SUM(Amount) AS TotalSpent,
           COUNT(*)    AS OrderCount
    FROM Orders
    GROUP BY CustomerID
) o ON c.CustomerID = o.CustomerID;
```

---

### Q75. What is the difference between a derived table and a CTE in terms of readability and reuse?

**Answer:** A derived table is an inline subquery in the FROM clause, aliased and referenced immediately. It cannot be referenced more than once in the same query. A CTE is defined once at the top with a name and can be referenced multiple times in the subsequent query, improving readability for multi-step logic. Deeply nested derived tables become unreadable; a chain of CTEs is far clearer. Neither is persisted — both disappear after the statement. For true reuse across statements, a view or temp table is needed.

❌ **Violates:**
```sql
-- Deeply nested derived tables: nearly unreadable
SELECT * FROM
  (SELECT CustomerID, SUM(Amt) AS Total FROM
    (SELECT CustomerID, Amount AS Amt FROM Orders WHERE Amount > 0) AS cleaned
   GROUP BY CustomerID) AS summed
WHERE Total > 1000;
```

✅ **Satisfies:**
```sql
-- Same logic as chained CTEs: clear and readable
WITH CleanedOrders AS (
    SELECT CustomerID, Amount AS Amt
    FROM Orders WHERE Amount > 0
),
CustomerTotals AS (
    SELECT CustomerID, SUM(Amt) AS Total
    FROM CleanedOrders
    GROUP BY CustomerID
)
SELECT CustomerID, Total
FROM CustomerTotals
WHERE Total > 1000;
```

---

### Q76. How do you rewrite a correlated subquery as a JOIN to improve performance?

**Answer:** A correlated subquery in a WHERE clause (e.g., WHERE col = (SELECT MAX(col) FROM t2 WHERE t2.id = t1.id)) is re-executed for every row of the outer table. Converting it to a JOIN with a derived table or CTE that pre-computes the aggregate is typically a single-pass operation and orders of magnitude faster on large tables. The optimizer sometimes transforms them automatically, but explicit rewrites are safer and always readable.

❌ **Violates:**
```sql
-- Correlated subquery: runs MAX() subquery once per Orders row
SELECT OrderID, Amount
FROM Orders o
WHERE Amount = (
    SELECT MAX(Amount)
    FROM Orders
    WHERE CustomerID = o.CustomerID   -- correlated: references outer row
);
-- If Orders has 1M rows, subquery runs 1M times
```

✅ **Satisfies:**
```sql
-- Rewrite as JOIN to pre-aggregated result: two passes instead of N+1
WITH MaxPerCustomer AS (
    SELECT CustomerID, MAX(Amount) AS MaxAmount
    FROM Orders GROUP BY CustomerID
)
SELECT o.OrderID, o.Amount
FROM Orders o
JOIN MaxPerCustomer m ON o.CustomerID = m.CustomerID
                     AND o.Amount = m.MaxAmount;

-- Alternative: window function (single pass)
SELECT OrderID, Amount
FROM (
    SELECT OrderID, Amount,
           MAX(Amount) OVER (PARTITION BY CustomerID) AS MaxAmt
    FROM Orders
) x WHERE Amount = MaxAmt;
```

---

### Q77. When do you use EXISTS vs IN vs JOIN, and what makes EXISTS NULL-safe?

**Answer:** EXISTS evaluates a Boolean and short-circuits on the first match — it never needs to materialize the inner result set. IN materializes the subquery results, then checks membership; it is efficient for small, fixed lists. JOIN returns all matching rows (can produce duplicates in one-to-many). NOT IN is NULL-unsafe; NOT EXISTS handles NULLs correctly because it does not perform equality comparisons. For semi-join tests (does a matching row exist?), EXISTS is the canonical choice; for data retrieval from both tables, JOIN is correct.

❌ **Violates:**
```sql
-- IN with large subquery: materializes entire subquery result, then checks each outer row
SELECT Name FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID FROM Orders WHERE Amount > 1000
);   -- can be slow if subquery returns millions of IDs
```

✅ **Satisfies:**
```sql
-- EXISTS: short-circuits; does not materialize inner result set
SELECT Name FROM Customers c
WHERE EXISTS (
    SELECT 1 FROM Orders o
    WHERE o.CustomerID = c.CustomerID AND o.Amount > 1000
);

-- JOIN when you need columns from both tables
SELECT c.Name, o.OrderID, o.Amount
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.Amount > 1000;
-- Note: JOIN can duplicate customers if they have multiple qualifying orders
```

---

### Q78. How does CROSS APPLY work with a TVF, and how do you get top N per group?

**Answer:** CROSS APPLY passes each row from the left table as a parameter to a table-valued function (or inline subquery) on the right side and returns rows for matches only (like INNER JOIN). This is the ideal pattern for parameterized "top N per group" without a window function workaround. The TVF or inline subquery can reference columns from the outer table, which a standard JOIN cannot do with TOP. OUTER APPLY returns all left rows even when the applied expression returns nothing.

❌ **Violates:**
```sql
-- Incorrect TOP N per group: TOP inside a JOIN subquery does not see outer columns
SELECT c.CustomerID, o.OrderID, o.Amount
FROM Customers c
JOIN (SELECT TOP 3 OrderID, Amount, CustomerID FROM Orders ORDER BY Amount DESC) o
     ON c.CustomerID = o.CustomerID;
-- The inner TOP 3 is global, not per customer!
```

✅ **Satisfies:**
```sql
-- CROSS APPLY: TOP 3 orders per customer (correctly scoped per outer row)
SELECT c.CustomerName, top3.OrderID, top3.Amount
FROM Customers c
CROSS APPLY (
    SELECT TOP 3 OrderID, Amount
    FROM Orders
    WHERE CustomerID = c.CustomerID   -- references outer table column
    ORDER BY Amount DESC
) top3;

-- Inline TVF version (reusable)
CREATE OR ALTER FUNCTION dbo.fn_TopOrders(@CustomerID INT, @N INT)
RETURNS TABLE AS RETURN (
    SELECT TOP (@N) OrderID, Amount FROM Orders
    WHERE CustomerID = @CustomerID ORDER BY Amount DESC
);
SELECT c.CustomerName, o.OrderID, o.Amount
FROM Customers c
CROSS APPLY dbo.fn_TopOrders(c.CustomerID, 3) o;
```

---

### Q79. Write a recursive CTE that returns a full path string and a level counter.

**Answer:** A recursive CTE for hierarchy traversal should include a Level column (incremented by 1 per recursion) and a Path column (concatenated from ancestors). The Level helps filter to a specific depth. The Path enables breadcrumb-style display and ORDER BY for hierarchical output. CAST the Path column to a wide NVARCHAR in the anchor to prevent truncation errors as the path grows.

❌ **Violates:**
```sql
-- Missing level counter and path; cannot determine depth or display hierarchy
WITH Hierarchy AS (
    SELECT EmployeeID, ManagerID FROM Employees WHERE ManagerID IS NULL
    UNION ALL
    SELECT e.EmployeeID, e.ManagerID FROM Employees e
    JOIN Hierarchy h ON e.ManagerID = h.EmployeeID
)
SELECT * FROM Hierarchy;   -- no Level; no Path; hard to use
```

✅ **Satisfies:**
```sql
WITH EmployeeHierarchy AS (
    -- Anchor: root nodes (no manager)
    SELECT EmployeeID,
           Name,
           ManagerID,
           0                             AS Level,
           CAST(Name AS NVARCHAR(4000))  AS FullPath
    FROM Employees
    WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive: children of already-found nodes
    SELECT e.EmployeeID,
           e.Name,
           e.ManagerID,
           h.Level + 1,
           CAST(h.FullPath + N' > ' + e.Name AS NVARCHAR(4000))
    FROM Employees e
    JOIN EmployeeHierarchy h ON e.ManagerID = h.EmployeeID
)
SELECT REPLICATE('  ', Level) + Name AS IndentedName,  -- visual indent
       Level,
       FullPath
FROM EmployeeHierarchy
ORDER BY FullPath
OPTION (MAXRECURSION 100);
```

---

### Q80. How do you build a chained CTE pipeline for Raw -> Cleaned -> Aggregated -> Ranked data?

**Answer:** Chained CTEs create a readable pipeline where each step transforms the data from the previous step, like stages in an ETL process. Each CTE name can be referenced by subsequent CTEs and by the final query. This pattern replaces deeply nested subqueries with named, self-documenting stages. The entire pipeline is compiled as a single query, allowing the optimizer to choose the most efficient overall plan.

❌ **Violates:**
```sql
-- Five levels of nested subqueries: unreadable, hard to debug
SELECT Region, Revenue, Rank FROM
  (SELECT *, RANK() OVER (ORDER BY Revenue DESC) AS Rank FROM
    (SELECT Region, SUM(CleanAmt) AS Revenue FROM
      (SELECT Region, CASE WHEN Amount < 0 THEN 0 ELSE Amount END AS CleanAmt FROM
        (SELECT Region, Amount FROM Sales WHERE Amount IS NOT NULL) r) c
      GROUP BY Region) a) ranked;
```

✅ **Satisfies:**
```sql
WITH
-- Stage 1: Raw — filter nulls
RawData AS (
    SELECT Region, Amount, SaleDate
    FROM Sales
    WHERE Amount IS NOT NULL
),
-- Stage 2: Clean — fix negative amounts
CleanedData AS (
    SELECT Region, SaleDate,
           CASE WHEN Amount < 0 THEN 0 ELSE Amount END AS CleanAmount
    FROM RawData
),
-- Stage 3: Aggregate — sum by region
AggregatedData AS (
    SELECT Region,
           SUM(CleanAmount)  AS TotalRevenue,
           COUNT(*)          AS TransactionCount
    FROM CleanedData
    GROUP BY Region
),
-- Stage 4: Rank — rank regions by revenue
RankedData AS (
    SELECT *,
           RANK() OVER (ORDER BY TotalRevenue DESC) AS RevenueRank
    FROM AggregatedData
)
SELECT Region, TotalRevenue, TransactionCount, RevenueRank
FROM RankedData
WHERE RevenueRank <= 5
ORDER BY RevenueRank;
```

---
