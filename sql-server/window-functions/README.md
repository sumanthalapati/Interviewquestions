# Window Functions

> **Training checkpoint:** Predict ranking with ties and verify a running total with an explicit window frame. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 7. Window Functions

> 📚 Reference: https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql
> 📚 Medium: https://medium.com/learning-sql/sql-server-window-functions-complete-guide-row-number-rank-lag-lead-7a8b9c0d1e2f

---

### Q61. What is the OVER() clause and how do window functions differ from GROUP BY?

**Answer:** The OVER() clause defines a "window" of rows over which a function is computed relative to the current row. Unlike GROUP BY, window functions do not collapse rows — every input row remains in the output with its own computed window value. The OVER() clause can specify PARTITION BY (logical groups), ORDER BY (sort order within partitions), and a frame clause (ROWS/RANGE). Window functions belong to three categories: ranking (ROW_NUMBER, RANK, DENSE_RANK, NTILE), offset (LAG, LEAD, FIRST_VALUE, LAST_VALUE), and aggregate (SUM, AVG, COUNT, MIN, MAX used with OVER).

❌ **Violates:**
```sql
-- GROUP BY collapses to one row per department; individual employee names are lost
SELECT DepartmentID, AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY DepartmentID;
-- Cannot also show individual employee Name and Salary in the same query
```

✅ **Satisfies:**
```sql
-- Window function: each employee row preserved + department average in same result
SELECT Name,
       DepartmentID,
       Salary,
       AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvgSalary,
       Salary - AVG(Salary) OVER (PARTITION BY DepartmentID) AS DiffFromAvg
FROM Employees;
```

---

### Q62. How do you use ROW_NUMBER() for pagination and deduplication?

**Answer:** ROW_NUMBER() assigns a sequential integer to each row within a partition, starting at 1. For pagination it generates a row number ordered by a sort key; a wrapping query then filters WHERE rn BETWEEN start AND end. For deduplication it partitions by the logical key columns; selecting WHERE rn = 1 keeps only the first occurrence per group. The ORDER BY inside OVER() is mandatory for ROW_NUMBER() and determines which row gets rn=1.

❌ **Violates:**
```sql
-- Deduplication using GROUP BY: cannot choose which duplicate to keep based on a column
SELECT CustomerID, Email
FROM Customers
GROUP BY CustomerID, Email;
-- If there are 3 rows for CustomerID=1 with different LoadDates, cannot pick the latest
```

✅ **Satisfies:**
```sql
-- Deduplication: keep the most recently loaded row per CustomerID
WITH Deduped AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY LoadDate DESC) AS rn
    FROM Customers
)
SELECT CustomerID, Email, Name FROM Deduped WHERE rn = 1;

-- Pagination: page 3, 10 rows per page
WITH Paged AS (
    SELECT *, ROW_NUMBER() OVER (ORDER BY OrderDate DESC) AS rn
    FROM Orders
)
SELECT * FROM Paged WHERE rn BETWEEN 21 AND 30;
```

---

### Q63. What is the difference between RANK, DENSE_RANK, ROW_NUMBER, and NTILE when ties exist?

**Answer:** When rows have equal ORDER BY values: ROW_NUMBER() assigns unique sequential numbers (ties broken arbitrarily). RANK() gives tied rows the same rank and skips the next numbers (1, 1, 3 — gap). DENSE_RANK() gives tied rows the same rank but does not skip (1, 1, 2 — no gap). NTILE(n) divides rows into n roughly equal buckets; ties within a bucket are not distinguished. Choose based on business requirement: DENSE_RANK for "top 3 distinct salaries", ROW_NUMBER for strict unique ordering.

❌ **Violates:**
```sql
-- Using RANK() when business wants "top 3 salary levels" but query returns > 3 rows
SELECT Name, Salary, RANK() OVER (ORDER BY Salary DESC) AS rnk
FROM Employees
WHERE RANK() OVER (ORDER BY Salary DESC) <= 3;  -- ERROR: window functions can't be in WHERE
```

✅ **Satisfies:**
```sql
-- All four functions compared for the same data
SELECT Name, Salary,
       ROW_NUMBER()  OVER (ORDER BY Salary DESC) AS RowNum,   -- unique: 1,2,3,4,5
       RANK()        OVER (ORDER BY Salary DESC) AS Rnk,      -- gaps:   1,1,3,4,4
       DENSE_RANK()  OVER (ORDER BY Salary DESC) AS DenseRnk, -- no gap: 1,1,2,3,3
       NTILE(3)      OVER (ORDER BY Salary DESC) AS Bucket     -- buckets: 1,1,2,2,3
FROM Employees;

-- Top 3 distinct salary levels (use DENSE_RANK)
SELECT Name, Salary
FROM (SELECT *, DENSE_RANK() OVER (ORDER BY Salary DESC) AS dr FROM Employees) x
WHERE dr <= 3;
```

---

### Q64. How do LAG() and LEAD() work for month-over-month change calculation?

**Answer:** LAG(col, offset, default) returns the value from a row that is offset rows before the current row within the partition. LEAD(col, offset, default) returns the value from offset rows after. The default value (third argument) is returned when the offset falls outside the partition boundary (e.g., LAG on the first row). These functions are ideal for sequential comparisons like month-over-month revenue change, without requiring a self-join to the same table.

❌ **Violates:**
```sql
-- Self-join for month-over-month: complex, slow, and fragile (requires consecutive months)
SELECT a.Month, a.Revenue, a.Revenue - b.Revenue AS MoMChange
FROM MonthlySales a
JOIN MonthlySales b ON a.Month = DATEADD(MONTH, 1, b.Month);
-- Breaks if any month is missing from the data
```

✅ **Satisfies:**
```sql
-- LAG for month-over-month change: clean and handles missing months gracefully
SELECT
    SaleMonth,
    Revenue,
    LAG(Revenue, 1, 0) OVER (ORDER BY SaleMonth)                         AS PrevMonthRevenue,
    Revenue - LAG(Revenue, 1, 0) OVER (ORDER BY SaleMonth)               AS MoMChange,
    ROUND(
        100.0 * (Revenue - LAG(Revenue, 1) OVER (ORDER BY SaleMonth))
              / NULLIF(LAG(Revenue, 1) OVER (ORDER BY SaleMonth), 0),
        2
    )                                                                      AS MoMPct
FROM MonthlySales
ORDER BY SaleMonth;
```

---

### Q65. What is the LAST_VALUE frame bug and how do you fix it?

**Answer:** LAST_VALUE() by default uses the frame RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, meaning it only looks back to the current row — so it always returns the current row's value, not the partition's last value. To get the true last value in the partition you must explicitly specify ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING. FIRST_VALUE() does not have this issue because its default frame already starts from the beginning. This is a silent bug — no error is raised; the result is just wrong.

❌ **Violates:**
```sql
-- LAST_VALUE returns current row value due to default frame, not the partition's last
SELECT Name, Salary,
       LAST_VALUE(Salary) OVER (
           PARTITION BY DepartmentID ORDER BY Salary
       ) AS MaxSalary   -- WRONG: returns current row's Salary, not the last/highest
FROM Employees;
```

✅ **Satisfies:**
```sql
-- Fix: explicitly extend the frame to UNBOUNDED FOLLOWING
SELECT Name, Salary,
       FIRST_VALUE(Salary) OVER (
           PARTITION BY DepartmentID ORDER BY Salary ASC
       )                                                      AS MinSalary,
       LAST_VALUE(Salary) OVER (
           PARTITION BY DepartmentID ORDER BY Salary ASC
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING  -- explicit full frame
       )                                                      AS MaxSalary
FROM Employees;
```

---

### Q66. How do you compute a running total and a 7-day moving average with window functions?

**Answer:** A running total uses SUM() with OVER(ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW). The explicit ROWS frame ensures physical row counting; RANGE (the default when only ORDER BY is specified) uses logical value ranges, which can produce unexpected results when there are duplicate dates. A 7-day moving average uses ROWS BETWEEN 6 PRECEDING AND CURRENT ROW, averaging the current row and the 6 rows before it within the ordered partition.

❌ **Violates:**
```sql
-- RANGE default: all rows with the same date get the same running total (sum of the entire day)
SELECT SaleDate, Amount,
       SUM(Amount) OVER (ORDER BY SaleDate) AS RunningTotal
-- RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW is the implicit default
-- On days with multiple rows, all rows get the full-day cumulative sum, not a per-row running total
FROM DailySales;
```

✅ **Satisfies:**
```sql
-- Explicit ROWS frame: true running total row by row
SELECT SaleDate, Amount,
       SUM(Amount)  OVER (ORDER BY SaleDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
                                                                   AS RunningTotal,
       AVG(Amount)  OVER (ORDER BY SaleDate ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
                                                                   AS Avg7Day,
       COUNT(*)     OVER (ORDER BY SaleDate ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
                                                                   AS DaysInWindow
FROM DailySales
ORDER BY SaleDate;
```

---

### Q67. How does a partitioned running total reset per customer?

**Answer:** Adding PARTITION BY to the window function resets the calculation for each partition boundary. A running total PARTITION BY CustomerID resets the cumulative sum when the CustomerID changes, giving each customer their own independent running total. Without PARTITION BY the running total spans all rows globally. This is the fundamental difference between a global aggregate window and a per-group aggregate window.

❌ **Violates:**
```sql
-- Global running total: accumulates across all customers instead of resetting per customer
SELECT CustomerID, OrderDate, Amount,
       SUM(Amount) OVER (ORDER BY CustomerID, OrderDate
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Orders;
-- CustomerID=2's running total starts where CustomerID=1 left off
```

✅ **Satisfies:**
```sql
-- PARTITION BY resets running total per customer
SELECT CustomerID, OrderDate, Amount,
       SUM(Amount) OVER (
           PARTITION BY CustomerID                            -- reset per customer
           ORDER BY OrderDate
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  -- row-by-row accumulation
       ) AS CustomerRunningTotal
FROM Orders
ORDER BY CustomerID, OrderDate;
```

---

### Q68. What is the difference between ROWS and RANGE frame specifications?

**Answer:** ROWS counts physical rows relative to the current row — it is precise and predictable. RANGE defines a logical frame based on value proximity to the current row's ORDER BY value — when two rows have equal values, both fall in the same logical range. RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW (the implicit default when ORDER BY is specified) includes all rows tied with the current row up to the current row's value. This can make running totals "jump" on tied values. ROWS is almost always what you intend for running aggregates.

❌ **Violates:**
```sql
-- RANGE: two rows with same SaleDate both get the same "running total" = sum of both
SELECT SaleDate, Amount,
       SUM(Amount) OVER (ORDER BY SaleDate)  -- implicit RANGE; tied dates get same sum
       AS RunningTotal
FROM Sales;
-- Date 2024-01-15 appears twice: both rows get 300 instead of 100 then 300
```

✅ **Satisfies:**
```sql
-- ROWS: each physical row gets its own incrementally accumulated total
SELECT SaleDate, Amount,
       SUM(Amount) OVER (
           ORDER BY SaleDate
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW   -- physical row frame
       ) AS RunningTotal,
       SUM(Amount) OVER (
           ORDER BY SaleDate
           RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  -- logical value frame
       ) AS RunningTotalRange   -- shown for comparison; different on tied dates
FROM Sales
ORDER BY SaleDate;
```

---

### Q69. How do you calculate each row as a percentage of the partition total?

**Answer:** Percentage of total is calculated by dividing the row's value by the partition SUM() using a window function with no ORDER BY clause (which gives the full partition total, not a running total). This avoids a self-join or a correlated subquery. Omitting ORDER BY from the OVER() clause means the aggregate is computed over the entire partition, which is what you want for a "what fraction of the whole" calculation.

❌ **Violates:**
```sql
-- Self-join approach: verbose, two table scans, harder to maintain
SELECT s.Region, s.Revenue,
       100.0 * s.Revenue / t.TotalRevenue AS PctOfTotal
FROM Sales s
JOIN (SELECT Region, SUM(Revenue) AS TotalRevenue FROM Sales GROUP BY Region) t
     ON s.Region = t.Region;
```

✅ **Satisfies:**
```sql
-- Window function: single scan, no self-join
SELECT Region, SaleMonth, Revenue,
       SUM(Revenue) OVER (PARTITION BY Region) AS RegionTotal,
       ROUND(
           100.0 * Revenue / SUM(Revenue) OVER (PARTITION BY Region),
           2
       ) AS PctOfRegionTotal,
       ROUND(
           100.0 * Revenue / SUM(Revenue) OVER (),   -- OVER() with no partition = grand total
           2
       ) AS PctOfGrandTotal
FROM MonthlySales;
```

---

### Q70. Write classic window function queries: top-2 per department, gaps-and-islands, and YoY change.

**Answer:** These three patterns are the most frequently tested window function interview questions. Top-2 per group uses DENSE_RANK() PARTITION BY group ORDER BY value, filtering WHERE dr <= 2. Gaps-and-islands groups consecutive rows using the difference between ROW_NUMBER() and the value (or date) — rows in the same island have the same difference. Year-over-year change uses LAG() with a partition by category and order by year. All three require wrapping the window function in a CTE or subquery because window functions cannot appear in WHERE.

❌ **Violates:**
```sql
-- Cannot filter on window function directly in WHERE
SELECT Name, Salary, DENSE_RANK() OVER (PARTITION BY Dept ORDER BY Salary DESC) AS dr
FROM Employees WHERE dr <= 2;   -- ERROR: dr not available in WHERE clause
```

✅ **Satisfies:**
```sql
-- 1. Top 2 earners per department
SELECT Name, DepartmentID, Salary
FROM (
    SELECT *, DENSE_RANK() OVER (PARTITION BY DepartmentID ORDER BY Salary DESC) AS dr
    FROM Employees
) x WHERE dr <= 2;

-- 2. Gaps and islands: group consecutive dates
SELECT MIN(SaleDate) AS IslandStart, MAX(SaleDate) AS IslandEnd, COUNT(*) AS Days
FROM (
    SELECT SaleDate,
           DATEADD(DAY, -ROW_NUMBER() OVER (ORDER BY SaleDate), SaleDate) AS Grp
    FROM DailySales
) x GROUP BY Grp ORDER BY IslandStart;

-- 3. Year-over-year revenue change
SELECT Year, Revenue,
       LAG(Revenue) OVER (ORDER BY Year)                              AS PrevYear,
       Revenue - LAG(Revenue) OVER (ORDER BY Year)                    AS YoYChange,
       ROUND(100.0 * (Revenue - LAG(Revenue) OVER (ORDER BY Year))
             / NULLIF(LAG(Revenue) OVER (ORDER BY Year), 0), 2)       AS YoYPct
FROM AnnualRevenue;
```

---
