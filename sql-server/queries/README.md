# SELECT, Filtering & Aggregates

> **Training checkpoint:** Predict the rows and totals for a query with NULLs, then verify both a subtotal and a paginated result. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 1. SELECT, Filtering & Aggregates

> 📚 Reference: https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql
> 📚 Medium: https://medium.com/learning-sql/sql-aggregates-group-by-having-explained-8c3e1e6e7c2a

---

### Q1. What is the difference between WHERE and HAVING, and when must you use each?

**Answer:** WHERE filters rows before any grouping or aggregation takes place, so it cannot reference aggregate functions. HAVING filters the result of a GROUP BY after aggregates have been computed, meaning it can reference expressions like SUM() or COUNT(). Using HAVING without GROUP BY is valid but unusual — it treats the entire result set as one group. For best performance, push as many conditions as possible into WHERE so fewer rows enter the aggregation step.

**SQL Query Logical Execution Order:**

```mermaid
flowchart TD
    A["① FROM / JOIN\nIdentify source tables & build row set"] --> B["② WHERE\nFilter individual rows (no aggregates)"]
    B --> C["③ GROUP BY\nCollapse rows into groups"]
    C --> D["④ HAVING\nFilter groups (aggregates allowed)"]
    D --> E["⑤ SELECT\nEvaluate expressions & column aliases"]
    E --> F["⑥ DISTINCT\nRemove duplicate rows"]
    F --> G["⑦ ORDER BY\nSort the result set"]
    G --> H["⑧ OFFSET / FETCH (TOP)\nLimit rows returned"]

    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#52b788,color:#fff
    style D fill:#74c69d,color:#000
    style E fill:#95d5b2,color:#000
    style F fill:#b7e4c7,color:#000
    style G fill:#d8f3dc,color:#000
    style H fill:#f0fff4,color:#000
```

❌ **Violates:**
```sql
-- Wrong: WHERE cannot reference an aggregate function
SELECT DepartmentID, SUM(Salary) AS TotalSalary
FROM Employees
WHERE SUM(Salary) > 100000   -- ERROR: aggregate not allowed in WHERE
GROUP BY DepartmentID;
```

✅ **Satisfies:**
```sql
-- Correct: filter on raw column in WHERE, filter on aggregate in HAVING
SELECT DepartmentID, SUM(Salary) AS TotalSalary
FROM Employees
WHERE IsActive = 1                   -- eliminates inactive rows BEFORE grouping
GROUP BY DepartmentID
HAVING SUM(Salary) > 100000;        -- filters groups AFTER aggregation
```

---

### Q2. How does SQL Server handle NULL values, and what functions exist to deal with them?

**Answer:** NULL represents an unknown value and is not equal to anything — not even another NULL. Any arithmetic or string operation involving NULL returns NULL, and comparisons with NULL using = or <> always evaluate to UNKNOWN. Use IS NULL / IS NOT NULL to test for nullability. ISNULL(expr, replacement) substitutes a single replacement; COALESCE(a, b, c, ...) returns the first non-NULL argument and is ANSI-standard. NULLIF(a, b) returns NULL when a equals b, useful for avoiding divide-by-zero.

❌ **Violates:**
```sql
-- Wrong: = NULL never matches; rows with NULL ManagerID are missed
SELECT EmployeeID, Name
FROM Employees
WHERE ManagerID = NULL;   -- always returns 0 rows
```

✅ **Satisfies:**
```sql
-- Correct: use IS NULL for NULL comparison
SELECT EmployeeID, Name
FROM Employees
WHERE ManagerID IS NULL;   -- correctly finds top-level employees

-- COALESCE for display default
SELECT Name, COALESCE(Phone, Email, 'No contact') AS ContactInfo
FROM Employees;

-- NULLIF to prevent divide-by-zero
SELECT TotalRevenue / NULLIF(TotalUnits, 0) AS AvgPrice
FROM Sales;
```

---

### Q3. How does the CASE expression work, and what are the two forms?

**Answer:** CASE is an inline conditional expression that returns a single value and can appear in SELECT, ORDER BY, WHERE, or even GROUP BY clauses. The simple form compares one input expression against a list of WHEN values. The searched form evaluates independent Boolean conditions in each WHEN clause and is more flexible. CASE returns the first matching branch and short-circuits; if no WHEN matches and there is no ELSE, it returns NULL.

❌ **Violates:**
```sql
-- Wrong: tries to use IF (a statement, not an expression) inside SELECT
SELECT Name,
       IF(Salary > 80000, 'Senior', 'Junior') AS Level  -- syntax error in T-SQL
FROM Employees;
```

✅ **Satisfies:**
```sql
-- Simple CASE (equality check)
SELECT Name,
       CASE Department
           WHEN 'IT'      THEN 'Technology'
           WHEN 'Finance' THEN 'Finance'
           ELSE 'Other'
       END AS DivisionName
FROM Employees;

-- Searched CASE (range/condition check)
SELECT Name, Salary,
       CASE
           WHEN Salary >= 100000 THEN 'Band A'
           WHEN Salary >= 60000  THEN 'Band B'
           ELSE                       'Band C'
       END AS SalaryBand
FROM Employees
ORDER BY CASE WHEN Salary IS NULL THEN 1 ELSE 0 END, Salary DESC;
```

---

### Q4. What is the difference between COUNT(*), COUNT(column), and COUNT(DISTINCT column)?

**Answer:** COUNT(*) counts every row in the group including those with NULLs; it is the fastest variant. COUNT(column) counts only rows where that column is not NULL, which can give a lower number when the column contains NULLs. COUNT(DISTINCT column) counts only unique non-NULL values. SUM and AVG also silently ignore NULLs, so AVG(Salary) divides the sum by only the non-NULL rows — this can produce surprising results if you expect NULLs to count as zero.

❌ **Violates:**
```sql
-- Wrong assumption: developer thinks COUNT(ManagerID) equals total employees
SELECT COUNT(ManagerID) AS NumEmployees  -- misses rows where ManagerID IS NULL
FROM Employees;
```

✅ **Satisfies:**
```sql
-- Total rows regardless of NULLs
SELECT COUNT(*)                        AS TotalEmployees,
       COUNT(ManagerID)                AS HaveManager,      -- excludes NULLs
       COUNT(DISTINCT DepartmentID)    AS UniqueDepts,
       AVG(Salary)                     AS AvgSalary,        -- ignores NULL salaries
       AVG(COALESCE(Salary, 0))        AS AvgSalaryWithZero -- treats NULL as 0
FROM Employees;
```

---

### Q5. Explain GROUP BY ROLLUP, CUBE, and GROUPING SETS with an example.

**Answer:** ROLLUP produces subtotals along a hierarchy: it generates a row for each prefix of the column list plus a grand total, making it ideal for year/quarter/month reporting. CUBE generates subtotals for every possible combination of the listed columns — 2^n combinations. GROUPING SETS lets you specify exactly which grouping combinations you want, avoiding unnecessary computation. The GROUPING(col) function returns 1 when a column is NULL because it is a super-aggregate row, helping distinguish real NULLs from rollup placeholders.

**Are these part of SQL Server?** Yes. `ROLLUP`, `CUBE`, `GROUPING SETS`, `GROUPING()`, and `GROUPING_ID()` are native T-SQL features in SQL Server. They are also available in Azure SQL Database and Azure SQL Managed Instance. For modern SQL Server code, prefer the ISO-style syntax shown below instead of the older `GROUP BY ... WITH ROLLUP` or `GROUP BY ... WITH CUBE` syntax.

| T-SQL feature | What SQL Server returns | Best use |
|---|---|---|
| `ROLLUP(a, b)` | `(a,b)`, `(a)`, and `()` | Hierarchical subtotals followed by a grand total |
| `CUBE(a, b)` | `(a,b)`, `(a)`, `(b)`, and `()` | Every subtotal combination |
| `GROUPING SETS (...)` | Only the combinations explicitly listed | Reports that need selected totals without the full cube |
| `GROUPING(column)` | `1` when that column was aggregated away; otherwise `0` | Distinguish a subtotal placeholder from a real `NULL` value |
| `GROUPING_ID(a, b)` | Integer bitmap describing the grouping level | Label, filter, or order detail/subtotal/grand-total rows |

The empty grouping set `()` means “aggregate all input rows” and therefore produces the grand total. These equivalences make the behavior easier to remember:

```sql
-- These are conceptual equivalents in SQL Server.
ROLLUP(Region, Product)
-- = GROUPING SETS ((Region, Product), (Region), ())

CUBE(Region, Product)
-- = GROUPING SETS ((Region, Product), (Region), (Product), ())
```

❌ **Violates:**
```sql
-- Wrong: UNION ALL approach duplicates table scans unnecessarily
SELECT Region, Product, SUM(Sales) FROM SalesData GROUP BY Region, Product
UNION ALL
SELECT Region, NULL,    SUM(Sales) FROM SalesData GROUP BY Region
UNION ALL
SELECT NULL,   NULL,    SUM(Sales) FROM SalesData;  -- 3 separate scans
```

✅ **Satisfies:**
```sql
-- ROLLUP: hierarchy subtotals (Region > Product) + grand total
SELECT Region,
       Product,
       SUM(Sales)       AS TotalSales,
       GROUPING(Region) AS IsRegionRollup,
       GROUPING(Product) AS IsProductRollup
FROM SalesData
GROUP BY ROLLUP(Region, Product);

-- GROUPING SETS: only the combinations you need
SELECT Region, Product, SUM(Sales) AS TotalSales
FROM SalesData
GROUP BY GROUPING SETS ((Region, Product), (Region), ());
```

**Complete SQL Server `CUBE` example with safe labels:**

```sql
SELECT
    CASE
        WHEN GROUPING(Region) = 1 THEN 'ALL REGIONS'
        ELSE COALESCE(Region, '(Unknown region)')
    END AS RegionLabel,
    CASE
        WHEN GROUPING(Product) = 1 THEN 'ALL PRODUCTS'
        ELSE COALESCE(Product, '(Unknown product)')
    END AS ProductLabel,
    SUM(Sales) AS TotalSales,
    GROUPING(Region) AS RegionWasAggregated,
    GROUPING(Product) AS ProductWasAggregated,
    GROUPING_ID(Region, Product) AS GroupingLevel
FROM SalesData
GROUP BY CUBE(Region, Product)
ORDER BY GROUPING_ID(Region, Product), Region, Product;
```

For `GROUPING_ID(Region, Product)`, the common values are:

| `GroupingLevel` | Meaning |
|---:|---|
| `0` | Detail group: both `Region` and `Product` participate |
| `1` | Region subtotal: `Product` was aggregated away |
| `2` | Product subtotal: `Region` was aggregated away |
| `3` | Grand total: both columns were aggregated away |

Do not label every `NULL` with only `COALESCE(Region, 'ALL')`. A real row can contain a `NULL` region, and that is different from the `NULL` placeholder SQL Server creates for a subtotal. Check `GROUPING(Region)` first, as the example does.

**Choosing the correct operator:**

- Use `ROLLUP(Year, Quarter, Month)` when the columns form a hierarchy. Column order matters: reversing the columns changes which subtotals SQL Server creates.
- Use `CUBE(Region, Product)` when the report genuinely needs totals by region, totals by product, region-product detail, and a grand total.
- Prefer `GROUPING SETS` when only a few combinations are useful. A cube grows quickly because `n` columns can produce `2^n` grouping combinations before considering the rows within each group.
- Inspect the actual execution plan and memory grant for large reports. These queries may sort or hash a large input and can spill to `tempdb` when estimates or available memory are poor.
- Add a date or tenant filter before grouping when the report does not need all historical data. Pre-aggregated summary tables can be better for frequently requested, expensive dashboards.

**Official SQL Server references:** [GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql), [GROUPING](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-transact-sql), and [GROUPING_ID](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-id-transact-sql).

---

### Q6. How do TOP and OFFSET-FETCH differ for pagination?

**Answer:** TOP N returns the first N rows and is simple but not suitable for true pagination because there is no built-in "skip" mechanism — you would need a subquery workaround. OFFSET-FETCH (introduced in SQL Server 2012) provides proper page-based pagination by skipping a calculated number of rows and then fetching the next page. OFFSET-FETCH requires an ORDER BY clause; TOP does not, though using TOP without ORDER BY gives non-deterministic results. For server-side paging in applications, OFFSET-FETCH is the correct choice.

**Are these part of SQL Server?** Yes. `TOP` is T-SQL row-limiting syntax. `OFFSET ... FETCH` is supported by SQL Server 2012 and later and is written as part of `ORDER BY`. `FETCH FIRST` and `FETCH NEXT` are synonyms, as are `ROW` and `ROWS`.

| Requirement | Prefer | Reason |
|---|---|---|
| First 10 ordered rows | `TOP (10)` | Direct and readable |
| Include every row tied at the boundary | `TOP (10) WITH TIES` | May intentionally return more than 10 rows |
| Jump to a numbered page | `OFFSET ... FETCH` | Expresses skip/take paging directly |
| Infinite scroll or very deep pages | Keyset/seek pagination with `TOP` | Seeks from the last key instead of discarding all earlier rows |
| Ordered batch update/delete | `TOP` inside an ordered CTE or subquery | Direct `UPDATE TOP`/`DELETE TOP` does not define which rows are affected |

The existing rule “use `OFFSET-FETCH` for server-side paging” needs one production qualification: it is a good fit for small or moderate numbered pages, but it is not automatically the best choice for a large, changing table. A deep offset still has to process and discard earlier rows, and concurrent inserts or deletes can shift row positions between requests. Keyset pagination is usually safer for next-page APIs and infinite scrolling.

❌ **Violates:**
```sql
-- Wrong: TOP without ORDER BY gives non-deterministic rows; no page 2 possible
SELECT TOP 10 *
FROM Products;   -- which 10? undefined; page 2 is impossible without subquery hack
```

✅ **Satisfies:**
```sql
-- Page-based pagination: page 3 with 10 rows per page
DECLARE @PageNumber INT = 3;
DECLARE @PageSize   INT = 10;

SELECT ProductID, Name, Price
FROM Products
ORDER BY ProductID                          -- deterministic ordering required
OFFSET (@PageNumber - 1) * @PageSize ROWS  -- skip previous pages
FETCH NEXT @PageSize ROWS ONLY;            -- take current page
```

**SQL Server `TOP` examples:**

```sql
-- Always pair TOP with ORDER BY when "top" has business meaning.
SELECT TOP (10)
       ProductID, Name, Price
FROM Products
ORDER BY Price DESC, ProductID ASC;  -- ProductID makes ties deterministic

-- Return all products tied with the tenth-highest price.
-- This can return more than ten rows by design.
SELECT TOP (10) WITH TIES
       ProductID, Name, Price
FROM Products
ORDER BY Price DESC;

-- TOP also supports a percentage. Fractions are rounded up.
SELECT TOP (5) PERCENT
       ProductID, Name, Price
FROM Products
ORDER BY Price DESC, ProductID ASC;
```

Use parentheses—`TOP (10)`—in new code. SQL Server accepts `TOP 10` in a `SELECT` statement for backward compatibility, but the parenthesized form is clearer and also works naturally with a variable such as `TOP (@PageSize)`.

**Stable `OFFSET-FETCH` pagination:**

```sql
DECLARE @PageNumber INT = 3;
DECLARE @PageSize   INT = 10;

-- Validate in the application or procedure:
-- @PageNumber >= 1 and @PageSize BETWEEN 1 AND a safe maximum.
SELECT ProductID, Name, Price
FROM Products
ORDER BY Price DESC, ProductID ASC  -- unique final tie-breaker is essential
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
```

`ORDER BY Price DESC` alone is not stable when many products share a price. Adding the unique `ProductID` tie-breaker gives SQL Server a total order, so a row does not move arbitrarily between equal-price positions. Even with a unique order, changes committed between separate page requests can still cause page drift. Snapshot or serializable isolation can provide a consistent multi-query view, but keeping a long transaction open across web requests is normally a poor design; keyset pagination is usually the practical API solution.

**Keyset/seek equivalent for the next page:**

```sql
DECLARE @PageSize      INT = 10;
DECLARE @LastPrice     DECIMAL(18, 2) = 199.99;
DECLARE @LastProductID INT = 842;

SELECT TOP (@PageSize)
       ProductID, Name, Price
FROM Products
WHERE Price < @LastPrice
   OR (Price = @LastPrice AND ProductID > @LastProductID)
ORDER BY Price DESC, ProductID ASC;

-- A supporting index can make this a seek-oriented access pattern:
-- CREATE INDEX IX_Products_Price_ProductID
-- ON Products (Price DESC, ProductID ASC) INCLUDE (Name);
```

The client sends the last row's `(Price, ProductID)` values as its cursor. This cannot jump directly to page 500, but its work does not grow linearly with the page number in the way a deep offset often does.

**Deterministic batch modification:**

```sql
-- Wrong: SQL Server may choose any 100 qualifying rows.
DELETE TOP (100)
FROM AuditEvents
WHERE IsArchived = 1;

-- Better: choose the oldest 100 rows in an ordered CTE, then delete those rows.
WITH Batch AS
(
    SELECT TOP (100) *
    FROM AuditEvents
    WHERE IsArchived = 1
    ORDER BY CreatedAt, AuditEventID
)
DELETE FROM Batch;
```

**Important SQL Server rules and pitfalls:**

- `OFFSET` must be zero or greater; `FETCH` must be one or greater.
- `OFFSET-FETCH` requires `ORDER BY`. `TOP` is syntactically allowed without it, but the chosen rows are then undefined.
- SQL Server does not allow `TOP` and `OFFSET-FETCH` in the same query scope. A nested query is a separate scope, but combine them only when the intent is clear.
- `WITH TIES` requires `ORDER BY` and may return more rows than the requested `TOP` count.
- `TOP` also works with `INSERT`, `UPDATE`, `MERGE`, and `DELETE`, but direct DML does not guarantee which qualifying rows are affected. Select the ordered batch in a CTE/subquery first.
- Cap page size to protect memory, network bandwidth, and API latency. Return whether another page exists by requesting `@PageSize + 1` rows when appropriate, rather than always running an expensive full `COUNT(*)`.
- Examine the actual execution plan and logical reads. A matching composite index should follow the filter and ordering columns and include the projected columns when that trade-off is justified.

**Official SQL Server references:** [TOP](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql) and [ORDER BY with OFFSET/FETCH](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql).

---

### Q7. What are the key string functions in T-SQL and when do you use them?

**Answer:** LEN returns character length excluding trailing spaces; DATALENGTH returns byte length which differs for Unicode. SUBSTRING(str, start, length) extracts a portion (1-based index). CHARINDEX(find, source) returns the position of the first occurrence, returning 0 if not found. STRING_AGG aggregates multiple rows into a delimited string (SQL Server 2017+). CONCAT handles NULLs gracefully by treating them as empty strings, unlike the + operator which propagates NULLs.

❌ **Violates:**
```sql
-- Wrong: + concatenation turns NULL into NULL for the whole expression
SELECT FirstName + ' ' + MiddleName + ' ' + LastName AS FullName
FROM Employees;   -- rows where MiddleName IS NULL return NULL for the entire name
```

✅ **Satisfies:**
```sql
-- CONCAT treats NULLs as empty string
SELECT CONCAT(FirstName, ' ', MiddleName, ' ', LastName) AS FullName,
       LEN(LastName)                                      AS LastNameLen,
       SUBSTRING(Email, 1, CHARINDEX('@', Email) - 1)    AS EmailUser
FROM Employees;

-- STRING_AGG: comma-separated list of employee names per department
SELECT DepartmentID,
       STRING_AGG(Name, ', ') WITHIN GROUP (ORDER BY Name) AS MemberList
FROM Employees
GROUP BY DepartmentID;
```

---

### Q8. What date functions does T-SQL provide, and what is the difference between GETDATE and SYSDATETIME?

**Answer:** GETDATE() returns the current date and time as datetime (3.33ms precision). SYSDATETIME() returns datetime2(7) with higher precision and is preferred for new code. DATEADD(part, n, date) adds an interval; DATEDIFF(part, start, end) returns the difference as an integer (it counts boundaries crossed, not exact elapsed time). TRY_CONVERT and TRY_CAST return NULL on conversion failure rather than throwing an error, making them safer for user-supplied data.

❌ **Violates:**
```sql
-- Wrong: CONVERT without TRY_ throws error on bad date strings
SELECT CONVERT(DATE, UserInput) AS OrderDate
FROM Orders;   -- crashes if UserInput = 'not-a-date'

-- Wrong: DATEDIFF misconception — counts month boundaries, not 30-day periods
SELECT DATEDIFF(MONTH, '2024-01-31', '2024-02-01') AS MonthDiff;
-- Returns 1, even though only 1 day apart
```

✅ **Satisfies:**
```sql
-- Safe date conversion
SELECT TRY_CONVERT(DATE, UserInput) AS OrderDate   -- NULL on bad input, no crash
FROM Orders;

-- Correct date arithmetic
SELECT OrderID,
       OrderDate,
       DATEADD(DAY, 30, OrderDate)                           AS DueDate,
       DATEDIFF(DAY, OrderDate, GETDATE())                   AS DaysOld,
       SYSDATETIME()                                         AS PreciseNow
FROM Orders
WHERE OrderDate >= DATEADD(YEAR, -1, CAST(GETDATE() AS DATE));
```

---

### Q9. What is the difference between EXISTS, IN, and correlated subqueries, and what is the NULL danger with NOT IN?

**Answer:** EXISTS returns TRUE as soon as it finds one matching row (short-circuit evaluation) and is generally the most efficient for large outer queries. IN materializes the subquery result set and checks membership; it works well when the subquery is small. NOT IN is dangerous: if the subquery returns even one NULL value, the entire NOT IN condition evaluates to UNKNOWN and zero rows are returned — a silent bug. NOT EXISTS does not have this problem and is the safe replacement.

❌ **Violates:**
```sql
-- NOT IN with NULL danger: if any customer has NULL email, returns 0 rows
SELECT Name
FROM Customers
WHERE CustomerID NOT IN (
    SELECT CustomerID FROM Orders WHERE Email IS NULL  -- if one NULL exists, all rows excluded
);
```

✅ **Satisfies:**
```sql
-- Safe: NOT EXISTS handles NULLs correctly
SELECT c.Name
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);

-- EXISTS short-circuits on first match
SELECT c.Name
FROM Customers c
WHERE EXISTS (
    SELECT 1 FROM Orders o
    WHERE o.CustomerID = c.CustomerID
      AND o.OrderDate >= '2024-01-01'
);
```

---

### Q10. What is the difference between DISTINCT and GROUP BY?

**Answer:** DISTINCT eliminates duplicate rows from a result set and operates on all selected columns together. GROUP BY collapses rows into groups and enables aggregate functions on each group; it can therefore produce richer results. When no aggregate function is used, GROUP BY and DISTINCT are semantically equivalent, but their query plans may differ. DISTINCT is clearer in intent when you simply want unique rows; GROUP BY should be used when aggregation is required.

❌ **Violates:**
```sql
-- Wrong: using GROUP BY without aggregation just to "seem professional"
-- creates confusion about intent
SELECT DepartmentID
FROM Employees
GROUP BY DepartmentID;   -- works, but intent is deduplication not aggregation
```

✅ **Satisfies:**
```sql
-- DISTINCT for simple deduplication
SELECT DISTINCT DepartmentID
FROM Employees;

-- GROUP BY for aggregation (correct use)
SELECT DepartmentID,
       COUNT(*)       AS HeadCount,
       AVG(Salary)    AS AvgSalary,
       MAX(HireDate)  AS LatestHire
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(*) >= 3;
```

---
