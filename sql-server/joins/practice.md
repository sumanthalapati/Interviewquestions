# SQL Semantics: NULL, Joins, Sets, and Aggregates — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 2. SQL Semantics: NULL, Joins, Sets, and Aggregates

### Concept map

- SQL uses three-valued logic: comparisons with `NULL` are unknown, not true/false.
- `WHERE` retains only true predicates; `UNKNOWN` is removed.
- An outer join can accidentally become an inner join when a right-side predicate is placed in `WHERE`.
- `EXISTS`/`NOT EXISTS` express semi/anti joins and avoid `NOT IN` null traps.
- `UNION` removes duplicates; `UNION ALL` preserves them and usually does less work.
- `COUNT(*)`, `COUNT(column)`, and `COUNT(DISTINCT column)` answer different questions.

### Wrong/before query

```sql
-- Intended: all customers, plus their paid orders if any.
SELECT c.CustomerID, o.OrderID
FROM Customers AS c
LEFT JOIN Orders AS o ON o.CustomerID = c.CustomerID
WHERE o.Status = 'Paid';
```

Rows without an order have `o.Status = NULL`; the `WHERE` predicate is unknown, so they disappear.

### Corrected/after query

```sql
SELECT c.CustomerID, o.OrderID
FROM Customers AS c
LEFT JOIN Orders AS o
  ON o.CustomerID = c.CustomerID
 AND o.Status = 'Paid';

-- Customers with no orders: NULL-safe anti semi join.
SELECT c.CustomerID
FROM Customers AS c
WHERE NOT EXISTS
(
    SELECT 1
    FROM Orders AS o
    WHERE o.CustomerID = c.CustomerID
);
```

### Practice questions

1. What does `WHERE Col <> 5` do with `NULL`, and how would you include nulls deliberately?
2. Why can `NOT IN (SELECT NullableColumn ...)` unexpectedly return no rows?
3. When does replacing `UNION` with `UNION ALL` change correctness?
4. Explain the difference between `COUNT(*)`, `COUNT(ManagerID)`, and `COUNT(DISTINCT ManagerID)`.
5. Why can joining two one-to-many children before aggregating overcount both sides?
6. Predict the rows for an HR employee, an Engineering employee, and an employee without a department when `d.DepartmentName = 'HR'` appears in `ON` versus `WHERE`.
7. Using the same employees with two, one, and zero project assignments, predict the result of `COUNT(*)`, `COUNT(e.EmployeeId)`, and `COUNT(p.EmployeeId)` after a `LEFT JOIN` to projects.

### Detailed answer key

1. `NULL <> 5` is unknown, so the row is filtered. Use `Col <> 5 OR Col IS NULL` only if null semantically belongs. Do not use `COALESCE` to a magic value that may collide or harm SARGability without justification.
2. If the subquery contains `NULL`, `x NOT IN (...)` requires proving `x` differs from every element, including the unknown comparison. The result is unknown. Prefer correlated `NOT EXISTS` or guarantee/filter non-null values.
3. If duplicates represent distinct source facts or are acceptable, `UNION ALL` is correct and avoids deduplication. If the business result is a mathematical set requiring duplicates removed, it changes semantics. Do not use `UNION` to hide an incorrect join.
4. `COUNT(*)` counts rows; `COUNT(ManagerID)` counts non-null manager IDs; `COUNT(DISTINCT ManagerID)` counts unique non-null manager IDs. Aggregates such as `AVG` also ignore nulls unless explicitly transformed.
5. A customer with 3 orders and 4 tickets becomes 12 joined rows. Aggregate each child to customer grain first, use correlated aggregates, or otherwise control the grain before combining results.
6. In `ON`, all three employees remain and only the HR employee has a non-null department name. In `WHERE`, the Engineering comparison is false and the unmatched department comparison is unknown, leaving only the HR employee. Compare your prediction against the worked queries in [SQL Server JOINs](README.md#2-joins).
7. Both `COUNT(*)` and `COUNT(e.EmployeeId)` return `2, 1, 1`. The unmatched employee still has one joined row and a populated left-side ID. `COUNT(p.EmployeeId)` returns `2, 1, 0` because the right-side ID is null on that row. In the worked example, add another employee with the same name and verify that grouping by ID still yields separate results.

### Production and failure checks

- Seed nulls and duplicate keys in query tests; idealized data hides semantic errors.
- State output grain before writing joins and assert row counts/uniqueness.
- Inspect actual plans for unnecessary sorts/hash aggregates caused by accidental `DISTINCT`/`UNION`.
- Avoid `SELECT *`; schema additions can change bandwidth, mappings, and duplicate column behavior.
- Use decimal types and explicit divide-by-zero/null policies for financial aggregates.

### Build task

Create Customers, Orders, Payments, and SupportTickets with missing/duplicate relationships. Write and test: customers with no orders, latest successful payment, revenue per customer without multiplication, and a complete customer list with paid-order count including zero.

---

### Interview drill: Detect missing duplicate rows after an import

**Question:** An order import and its staging table contain the same distinct `(OrderId, Sku)` pairs. How can the import still be incomplete?

**Answer:** `EXCEPT` compares distinct rows. It can tell you that a pair exists on only one side, but cannot tell you how often that pair occurs. Here, one input row represents one item occurrence, so the count per pair matters.

**Before this concept:** The migration check runs `EXCEPT` in both directions and assumes two empty outputs mean the import is identical. Run the setup and the comparison queries in one batch.

```sql
DECLARE @Source TABLE (OrderId int NOT NULL, Sku varchar(10) NOT NULL);
DECLARE @Imported TABLE (OrderId int NOT NULL, Sku varchar(10) NOT NULL);
INSERT INTO @Source VALUES (1, 'PEN'), (1, 'PEN'), (1, 'BOOK');
INSERT INTO @Imported VALUES (1, 'PEN'), (1, 'BOOK');
```

❌ **Wrong/before example:** Both statements return zero rows.

```sql
SELECT OrderId, Sku FROM @Source
EXCEPT
SELECT OrderId, Sku FROM @Imported;

SELECT OrderId, Sku FROM @Imported
EXCEPT
SELECT OrderId, Sku FROM @Source;
```

✅ **After/correct example:** Compare the count for every pair across both inputs.

```sql
WITH Combined AS (
    SELECT OrderId, Sku, 1 AS IsSource FROM @Source
    UNION ALL
    SELECT OrderId, Sku, 0 AS IsSource FROM @Imported
)
SELECT OrderId, Sku,
       COUNT_BIG(CASE WHEN IsSource = 1 THEN 1 END) AS SourceCount,
       COUNT_BIG(CASE WHEN IsSource = 0 THEN 1 END) AS ImportedCount
FROM Combined
GROUP BY OrderId, Sku
HAVING COUNT_BIG(CASE WHEN IsSource = 1 THEN 1 END)
    <> COUNT_BIG(CASE WHEN IsSource = 0 THEN 1 END);
```

**How it works now:** `UNION ALL` keeps both `PEN` rows from the source. Each conditional count ignores rows from the other side because its `CASE` returns `NULL` for those rows. The result is `(1, 'PEN', 2, 1)`. The `BOOK` group is omitted because both counts are one. A pair missing from an entire side still produces a group and a zero for that side.

**Production checks:** Compare the same committed import batch or consistent snapshots. Include all columns that define the required match. If the import must preserve each order-line identity, reconcile on the line ID and compare the payload too. Simple `EXCEPT` is still useful when only membership matters. See [SQL Server set operators](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-except-and-intersect-transact-sql).

**Try it:** Add a `PENCIL` row to the imported data. Predict both mismatches and confirm that the new row is reported as `(1, 'PENCIL', 0, 1)`. Then fix both differences and verify that the corrected check returns zero rows.

---
