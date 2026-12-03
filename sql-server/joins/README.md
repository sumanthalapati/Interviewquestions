# JOINs

> **Training checkpoint:** Predict which employees survive a LEFT JOIN filter in ON versus WHERE, then verify counts for employees with no matching projects. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 2. JOINs

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins
> 📚 Medium: https://medium.com/learning-sql/sql-joins-visual-guide-inner-left-right-full-cross-self-1a2b3c4d5e6f

---

### Q11. What is the difference between INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN?

**Answer:** INNER JOIN returns only rows that have a matching row in both tables. LEFT JOIN returns all rows from the left table and matching rows from the right table; unmatched right-side columns come back as NULL. RIGHT JOIN is the mirror image. FULL OUTER JOIN returns all rows from both tables, with NULLs on whichever side has no match. In practice, RIGHT JOIN is rarely used because the same result can be achieved by swapping the table order and using LEFT JOIN.

**JOIN Types — What Rows Each Returns:**

```mermaid
flowchart TD
    subgraph INNER["INNER JOIN"]
        I_L["Left rows\nwith match"] --- I_M(("Matched\nRows Only"))
        I_M --- I_R["Right rows\nwith match"]
    end

    subgraph LEFT["LEFT JOIN"]
        L_ALL["ALL Left rows\n(unmatched → NULLs on right)"] --> L_M(("+ Matched\nRight Rows"))
    end

    subgraph FULL["FULL OUTER JOIN"]
        F_L["All Left\n(NULLs for unmatched right)"] --- F_M(("All Matched\nRows"))
        F_M --- F_R["All Right\n(NULLs for unmatched left)"]
    end

    subgraph CROSS["CROSS JOIN"]
        C["Every Left Row\n× Every Right Row\n= M × N rows"]
    end

    style INNER fill:#1b5e20,color:#fff
    style LEFT fill:#0d47a1,color:#fff
    style FULL fill:#4a148c,color:#fff
    style CROSS fill:#b71c1c,color:#fff
```

❌ **Violates:**
```sql
-- Wrong: INNER JOIN silently drops customers who have no orders
SELECT c.CustomerName, o.OrderID, o.TotalAmount
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID;
-- Customers with zero orders disappear from results
```

✅ **Satisfies:**
```sql
-- LEFT JOIN preserves ALL customers; OrderID is NULL for those with no orders
SELECT c.CustomerName,
       o.OrderID,
       COALESCE(o.TotalAmount, 0) AS TotalAmount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- FULL OUTER JOIN: see all customers AND all orders even with broken FK
SELECT c.CustomerName, o.OrderID
FROM Customers c
FULL OUTER JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE c.CustomerID IS NULL OR o.OrderID IS NULL;  -- orphaned rows on either side
```

---

### Q12. What is a CROSS JOIN and when is it actually useful?

**Answer:** A CROSS JOIN produces the Cartesian product of two tables — every row in the left table paired with every row in the right table. With M left rows and N right rows you get M×N result rows. Although they look dangerous, CROSS JOINs are deliberately used to generate all combinations, such as pairing every product with every date for gap analysis in reporting. A WHERE clause can then filter out combinations that already have data, revealing gaps.

❌ **Violates:**
```sql
-- Wrong: accidental CROSS JOIN due to missing ON clause (old-style comma join)
SELECT c.CustomerName, p.ProductName
FROM Customers c, Products p   -- missing WHERE join condition = full Cartesian product
WHERE c.Region = 'North';      -- only filters customers, still crosses with all products
```

✅ **Satisfies:**
```sql
-- Intentional CROSS JOIN: generate all date x product combinations for gap analysis
WITH Dates AS (
    SELECT CAST('2024-01-01' AS DATE) AS SaleDate
    UNION ALL
    SELECT DATEADD(DAY, 1, SaleDate) FROM Dates WHERE SaleDate < '2024-01-31'
)
SELECT d.SaleDate, p.ProductID, COALESCE(s.Revenue, 0) AS Revenue
FROM Dates d
CROSS JOIN Products p
LEFT JOIN DailySales s ON s.SaleDate = d.SaleDate AND s.ProductID = p.ProductID
OPTION (MAXRECURSION 31);
```

---

### Q13. How do you write a SELF JOIN and what problems does it solve?

**Answer:** A SELF JOIN joins a table to itself using two different aliases, treating each alias as a logically distinct table. The most common use is an employee-manager hierarchy where both the employee and their manager live in the same Employees table. Another common use is finding pairs of rows with a related condition (e.g., products in the same category with different prices). Without aliases the query would be ambiguous.

❌ **Violates:**
```sql
-- Wrong: cannot reference same table twice without aliases
SELECT EmployeeID, Name, ManagerID, Name  -- ambiguous: which Name?
FROM Employees e
JOIN Employees ON ManagerID = EmployeeID;  -- missing alias makes ON clause ambiguous
```

✅ **Satisfies:**
```sql
-- Employee + their manager's name using SELF JOIN
SELECT e.Name        AS Employee,
       m.Name        AS Manager,
       e.Department
FROM   Employees e
LEFT JOIN Employees m ON e.ManagerID = m.EmployeeID;
-- LEFT JOIN keeps employees who have no manager (CEO / top of hierarchy)

-- Finding same-category products at different price points
SELECT a.ProductName AS CheaperProduct,
       b.ProductName AS PricierProduct,
       a.CategoryID,
       b.Price - a.Price AS PriceDiff
FROM Products a
JOIN Products b ON a.CategoryID = b.CategoryID
               AND a.Price < b.Price;
```

---

### Q14. What is an anti-join and which approach is safest — LEFT JOIN + IS NULL, NOT EXISTS, or NOT IN?

**Answer:** An anti-join finds rows in one set that have no match in another. All three approaches can produce anti-join results, but they differ in NULL safety and performance. NOT IN fails silently when the subquery returns any NULL — the entire result set becomes empty because SQL cannot confirm "this value is not in a set that contains UNKNOWN". NOT EXISTS is NULL-safe and often the most efficient because the engine can stop as soon as a match is found. LEFT JOIN + IS NULL is equivalent to NOT EXISTS and can be more readable for simple cases.

❌ **Violates:**
```sql
-- NOT IN silently returns 0 rows if ANY CustomerID in Orders is NULL
SELECT c.CustomerName
FROM Customers c
WHERE c.CustomerID NOT IN (SELECT CustomerID FROM Orders);
-- If one order has NULL CustomerID, every customer is excluded!
```

✅ **Satisfies:**
```sql
-- Option 1: NOT EXISTS (NULL-safe, usually fastest)
SELECT c.CustomerName
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);

-- Option 2: LEFT JOIN + IS NULL (NULL-safe, readable)
SELECT c.CustomerName
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;
```

---

### Q15. Why do JOINs produce duplicate rows and how do you detect and fix them?

**Answer:** Duplicate rows appear when the join key is not unique on the "many" side of a one-to-many relationship. For example, joining a customer to their orders means each customer row is repeated for every order, which is correct. The bug appears when you join a customer to a lookup table that accidentally contains duplicate keys, multiplying rows unexpectedly. Detecting duplicates before joining with a COUNT/GROUP BY check prevents data explosion. A CTE with ROW_NUMBER() can deduplicate the lookup before the JOIN.

❌ **Violates:**
```sql
-- Wrong: DimCustomer has duplicate CustomerID rows (bad ETL), causing row multiplication
SELECT o.OrderID, c.CustomerName, SUM(o.Amount) AS Total
FROM Orders o
JOIN DimCustomer c ON o.CustomerID = c.CustomerID  -- if c has 3 rows per customer, each order triples
GROUP BY o.OrderID, c.CustomerName;
-- SUM doubles/triples because of JOIN fan-out
```

✅ **Satisfies:**
```sql
-- Deduplicate the dimension table first using ROW_NUMBER()
WITH UniqueCustomers AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY LoadDate DESC) AS rn
    FROM DimCustomer
)
SELECT o.OrderID, c.CustomerName, o.Amount
FROM Orders o
JOIN UniqueCustomers c ON o.CustomerID = c.CustomerID AND c.rn = 1;
```

---

### Q16. How do non-equi joins work, and when do you use BETWEEN in a JOIN?

**Answer:** A non-equi join uses inequality operators (>, <, BETWEEN, !=) in the ON clause instead of equality. They are less common but invaluable for range-based lookups such as mapping a salary to a pay band, applying a tax rate based on income, or detecting overlapping date ranges. Non-equi joins can produce large result sets if not constrained and typically cannot leverage hash or merge join strategies — nested loops are common, so indexing the range boundaries matters.

❌ **Violates:**
```sql
-- Wrong: scalar subquery per row for salary band lookup — O(n) subquery per row
SELECT e.Name, e.Salary,
       (SELECT BandName FROM SalaryBands WHERE e.Salary BETWEEN MinSalary AND MaxSalary) AS Band
FROM Employees e;  -- correlated subquery; slow for large tables
```

✅ **Satisfies:**
```sql
-- Non-equi join for salary band: single pass
SELECT e.Name, e.Salary, sb.BandName
FROM Employees e
JOIN SalaryBands sb ON e.Salary BETWEEN sb.MinSalary AND sb.MaxSalary;

-- Detect overlapping vacation date ranges (non-equi self-join)
SELECT a.EmployeeID AS Emp1, b.EmployeeID AS Emp2,
       a.StartDate, a.EndDate
FROM Vacations a
JOIN Vacations b ON a.EmployeeID <> b.EmployeeID
               AND a.StartDate <= b.EndDate
               AND a.EndDate   >= b.StartDate;
```

---

### Q17. What is CROSS APPLY vs OUTER APPLY, and how do you get the top 3 orders per customer?

**Answer:** APPLY is a SQL Server-specific operator that invokes a table-valued function (or an inline subquery) once per row of the left table, passing the current row's values as parameters. CROSS APPLY is like an INNER JOIN to the result — it omits left-side rows that produce no rows from the right side. OUTER APPLY is like a LEFT JOIN — it keeps left-side rows even when the applied expression returns nothing, filling right-side columns with NULL. This is the cleanest way to solve "top N per group" problems without complex window-function workarounds.

❌ **Violates:**
```sql
-- Wrong: ROW_NUMBER in a subquery works but APPLY reads more naturally; 
-- however the common mistake is no ORDER BY inside the subquery
SELECT CustomerID, OrderID, Amount
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY CustomerID) AS rn FROM Orders) x
WHERE rn <= 3;  -- missing ORDER BY in OVER() — ties broken arbitrarily
```

✅ **Satisfies:**
```sql
-- CROSS APPLY: top 3 orders per customer, deterministic ordering
SELECT c.CustomerName, o.OrderID, o.Amount, o.OrderDate
FROM Customers c
CROSS APPLY (
    SELECT TOP 3 OrderID, Amount, OrderDate
    FROM Orders
    WHERE CustomerID = c.CustomerID
    ORDER BY Amount DESC               -- deterministic: highest value orders
) o;

-- OUTER APPLY: keeps customers with zero orders (NULLs for order columns)
SELECT c.CustomerName, o.OrderID, o.Amount
FROM Customers c
OUTER APPLY (
    SELECT TOP 1 OrderID, Amount
    FROM Orders WHERE CustomerID = c.CustomerID
    ORDER BY OrderDate DESC
) o;
```

---

### Q18. How do you join three or more tables correctly?

**Answer:** Multi-table JOINs are processed left-to-right (with the optimizer free to reorder for performance). Each JOIN adds another result set to the running output. The key discipline is to declare the correct join type for each pair: INNER to require matching rows, LEFT to preserve the driving table's rows. A common error is mixing LEFT and INNER JOINs where the INNER JOIN later in the chain nullifies the LEFT JOIN effect on earlier tables.

❌ **Violates:**
```sql
-- Wrong: LEFT JOIN on Orders is negated by the subsequent INNER JOIN on OrderDetails
-- customers with no orders are dropped by the INNER JOIN
SELECT c.CustomerName, o.OrderID, od.ProductID
FROM Customers c
LEFT JOIN Orders o       ON c.CustomerID = o.CustomerID
INNER JOIN OrderDetails od ON o.OrderID   = od.OrderID;  -- eliminates NULL orders from LEFT JOIN
```

✅ **Satisfies:**
```sql
-- All JOINs must be LEFT if you want to preserve customers with no orders
SELECT c.CustomerName,
       o.OrderID,
       od.ProductID,
       p.ProductName
FROM Customers c
LEFT JOIN Orders o          ON c.CustomerID  = o.CustomerID
LEFT JOIN OrderDetails od   ON o.OrderID     = od.OrderID
LEFT JOIN Products p        ON od.ProductID  = p.ProductID
ORDER BY c.CustomerName, o.OrderDate;
```

---

### Q19. When would you use a JOIN instead of a correlated subquery, and vice versa?

**Answer:** A JOIN works set-based — all matching rows are combined in one pass, making it ideal when you need columns from both tables. A correlated subquery executes once per outer row, which is O(n) and can be significantly slower on large tables; however it can express "for each row, compute something" logic more intuitively. EXISTS-style correlated subqueries are acceptable when you only need a Boolean test (and the optimizer often rewrites them as semi-joins anyway). When you need aggregated values per outer row (e.g., total orders per customer in a SELECT list), a correlated subquery works but a derived table or window function is usually more efficient.

❌ **Violates:**
```sql
-- Correlated subquery for every row is O(n) — slow on millions of rows
SELECT c.CustomerName,
       (SELECT COUNT(*) FROM Orders o WHERE o.CustomerID = c.CustomerID) AS OrderCount
FROM Customers c;   -- subquery re-executes for each customer row
```

✅ **Satisfies:**
```sql
-- Single-pass JOIN with GROUP BY: one scan of Orders, then join
SELECT c.CustomerName, COALESCE(o.OrderCount, 0) AS OrderCount
FROM Customers c
LEFT JOIN (
    SELECT CustomerID, COUNT(*) AS OrderCount
    FROM Orders
    GROUP BY CustomerID
) o ON c.CustomerID = o.CustomerID;
```

---

### Q20. Write classic interview JOIN queries: customers with no orders, employees with their manager, and unsold products.

**Answer:** These three patterns are among the most commonly asked JOIN interview queries. Customers with no orders uses an anti-join (LEFT JOIN + IS NULL or NOT EXISTS). Employees with their manager uses a SELF JOIN with LEFT JOIN to preserve top-level employees. Unsold products uses a LEFT JOIN between Products and a sales table, filtering for NULL matches. Mastering these three covers the majority of real-world JOIN interview questions.

❌ **Violates:**
```sql
-- Wrong approach for all three: using NOT IN (NULL danger) or INNER JOIN (loses non-matching rows)
SELECT ProductName FROM Products
WHERE ProductID NOT IN (SELECT ProductID FROM Sales);  -- breaks if Sales.ProductID has NULLs
```

✅ **Satisfies:**
```sql
-- 1. Customers with no orders
SELECT c.CustomerName
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;

-- 2. Employee + their manager (SELF JOIN)
SELECT e.Name AS Employee, COALESCE(m.Name, 'No Manager') AS Manager
FROM Employees e
LEFT JOIN Employees m ON e.ManagerID = m.EmployeeID;

-- 3. Products never sold
SELECT p.ProductName
FROM Products p
LEFT JOIN OrderDetails od ON p.ProductID = od.ProductID
WHERE od.ProductID IS NULL;
```

---

### Q20a. What changes when a right-table filter moves from ON to WHERE in a LEFT JOIN?

**Answer:** `ON` decides which right-side rows qualify as matches. If none qualify, a `LEFT JOIN` still emits the employee with `NULL` for the department columns. `WHERE` filters the resulting rows. The comparison `NULL = 'HR'` evaluates to `UNKNOWN`, and `WHERE` keeps only `TRUE`.

**What problem does it solve?** Suppose a report must list every employee and show the department name only for HR employees. Use these rows for both questions. Run the setup and the queries you want to compare in the same SSMS batch.

```sql
DECLARE @Employees TABLE (
    EmployeeId int PRIMARY KEY,
    EmployeeName varchar(50) NOT NULL,
    DepartmentId int NULL
);
DECLARE @Departments TABLE (
    DepartmentId int PRIMARY KEY,
    DepartmentName varchar(50) NOT NULL
);
DECLARE @EmployeeProjects TABLE (
    EmployeeId int NOT NULL,
    ProjectId int NOT NULL,
    PRIMARY KEY (EmployeeId, ProjectId)
);

INSERT INTO @Departments VALUES (10, 'HR'), (20, 'Engineering');
INSERT INTO @Employees VALUES (1, 'Asha', 10), (2, 'Ben', 20), (3, 'Chitra', NULL);
INSERT INTO @EmployeeProjects VALUES (1, 101), (1, 102), (2, 103);
```

❌ **Before: filters employees out of the roster.**

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM @Employees AS e
LEFT JOIN @Departments AS d
    ON e.DepartmentId = d.DepartmentId
WHERE d.DepartmentName = 'HR'
ORDER BY e.EmployeeId;
```

✅ **After: filters department matches and keeps every employee.**

```sql
SELECT e.EmployeeName, d.DepartmentName
FROM @Employees AS e
LEFT JOIN @Departments AS d
    ON e.DepartmentId = d.DepartmentId
    AND d.DepartmentName = 'HR'
ORDER BY e.EmployeeId;
```

| Employee | Filter in `WHERE` | Filter in `ON` |
| --- | --- | --- |
| Asha | `HR` | `HR` |
| Ben | Row absent | `NULL` |
| Chitra | Row absent | `NULL` |

**How it works now:** Ben has a department, but it fails the HR test in `ON`, so he receives a null-extended row. Chitra has no department match and also receives a null-extended row. With the filter in `WHERE`, Ben's `Engineering` value makes the predicate false and Chitra's `NULL` makes it unknown. Both are removed.

**Interview follow-up:** If the requirement is to return only HR employees, an `INNER JOIN` with the HR predicate expresses that directly. Adding `OR d.DepartmentId IS NULL` to the original `WHERE` keeps Chitra but still drops Ben because his Engineering row matched the join.

---

### Q20b. Why can COUNT(*) return one project for an employee who has none?

**Answer:** `COUNT(*)` counts every row in the joined group. An employee with no matching assignment still has one joined row with `NULL` in the project columns. `COUNT(p.EmployeeId)` counts only non-null values from the child table, so that row contributes zero.

**What problem does it solve?** Show one row per employee with their actual project count, including zero. Use the same setup from Q20a.

❌ **Before: counts the preserved employee row as a project.**

```sql
SELECT e.EmployeeName, COUNT(*) AS ProjectCount
FROM @Employees AS e
LEFT JOIN @EmployeeProjects AS p
    ON e.EmployeeId = p.EmployeeId
GROUP BY e.EmployeeId, e.EmployeeName
ORDER BY e.EmployeeId;
```

✅ **After: counts matched assignment rows.**

```sql
SELECT e.EmployeeName, COUNT(p.EmployeeId) AS ProjectCount
FROM @Employees AS e
LEFT JOIN @EmployeeProjects AS p
    ON e.EmployeeId = p.EmployeeId
GROUP BY e.EmployeeId, e.EmployeeName
ORDER BY e.EmployeeId;
```

| Employee | `COUNT(*)` | `COUNT(p.EmployeeId)` |
| --- | ---: | ---: |
| Asha | 2 | 2 |
| Ben | 1 | 1 |
| Chitra | 1 | 0 |

**How it works now:** `p.EmployeeId` has a value on every actual assignment row and is `NULL` on Chitra's preserved row. `COUNT(e.EmployeeId)` would still return one for Chitra because her ID comes from the preserved side. Grouping by employee ID as well as name keeps two employees with the same name in separate groups.

**Interview follow-up:** A nullable child column such as `CompletedAt` counts only assignments with that value present. A later one-to-many join can also multiply project rows. If Asha's two projects each have three task rows, the joined count becomes six. Aggregate at employee/project grain first, or count distinct project IDs when that matches the business definition.

---
