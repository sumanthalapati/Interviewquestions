# CTEs, Window Functions, ROLLUP, CUBE, and GROUPING — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 3. CTEs, Window Functions, ROLLUP, CUBE, and GROUPING

### Concept map

- A CTE names a query expression for one statement; it is not automatically materialized.
- Recursive CTEs need an anchor, progress, termination, and cycle/depth strategy.
- Window functions retain detail rows while computing across partitions.
- `ROW_NUMBER`, `RANK`, and `DENSE_RANK` differ at ties.
- Window frames matter: default `RANGE` can include peers unexpectedly.
- `ROLLUP` produces hierarchical prefixes, `CUBE` all combinations, and `GROUPING SETS` selected combinations.
- `GROUPING()` distinguishes real nulls from subtotal placeholders; `GROUPING_ID()` labels levels.

### Wrong/before query

```sql
-- Wrong for a physical 3-row moving average: default frame semantics are implicit.
SELECT SaleDate, Amount,
       AVG(Amount) OVER (ORDER BY SaleDate) AS MovingAverage
FROM Sales;
```

This is a running average, and duplicate dates may be peers under the default `RANGE` frame.

### Corrected/after query

```sql
SELECT SaleID, SaleDate, Amount,
       AVG(Amount) OVER
       (
           ORDER BY SaleDate, SaleID
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS MovingAverage3Rows
FROM Sales;

SELECT
    CASE WHEN GROUPING(Region) = 1 THEN 'ALL REGIONS'
         ELSE COALESCE(Region, '(Unknown region)') END AS RegionLabel,
    CASE WHEN GROUPING(Product) = 1 THEN 'ALL PRODUCTS'
         ELSE COALESCE(Product, '(Unknown product)') END AS ProductLabel,
    SUM(Amount) AS TotalAmount,
    GROUPING_ID(Region, Product) AS GroupingLevel
FROM Sales
GROUP BY CUBE(Region, Product);
```

### Practice questions

1. Choose `ROW_NUMBER`, `RANK`, or `DENSE_RANK` for “top three distinct salary levels” and explain ties.
2. Why is a CTE referenced twice not guaranteed to compute once?
3. What rows does `ROLLUP(Year, Quarter, Month)` produce, and why does column order matter?
4. Why is `COALESCE(Region,'ALL')` insufficient to label cube totals?
5. How do you protect a recursive hierarchy query from cycles?
6. For `GROUPING_ID(Region, Product)`, what do values 0, 1, 2, and 3 mean?

### Detailed answer key

1. `DENSE_RANK` gives tied salaries the same rank without gaps, so filtering `<=3` returns three salary levels (possibly more than three employees). `ROW_NUMBER` returns at most three rows per partition and arbitrarily splits ties unless deterministic tie-breakers exist. `RANK` preserves competition-ranking gaps, so filtering `<=3` can return fewer than three distinct salary levels.
2. A CTE is syntax for a relational expression; the optimizer can inline/re-evaluate/spool it. If reuse cost/plan stability matters, test a temp table with suitable statistics/indexes rather than assuming materialization.
3. `(Year,Quarter,Month)`, `(Year,Quarter)`, `(Year)`, and `()` grand total. Reordering changes the prefix hierarchy and therefore subtotal semantics.
4. A source row can have a genuine null region. Only `GROUPING(Region)=1` says the column was aggregated away. Collapsing both meanings corrupts reporting.
5. Enforce acyclic data if possible; carry a visited path/key set for diagnostic queries, make each recursion progress, cap depth with a justified `MAXRECURSION`, and investigate rather than merely hiding a cycle.
6. SQL Server assigns the lowest-order bit to the last argument. Therefore 0 means a detail row; 1 means `Product` was aggregated away, so it is a region subtotal; 2 means `Region` was aggregated away, so it is a product subtotal; and 3 means both were aggregated away, so it is the grand total. The numbers change if argument order changes, so expose a named level rather than leaking an unexplained integer to consumers.

### Production and failure checks

- Always make window ordering deterministic with a unique tie-breaker when row order matters.
- Specify `ROWS`/`RANGE` frames explicitly for cumulative/moving calculations.
- Watch sorts, spills, memory grants, and indexes aligned with partition/order columns.
- Use `GROUPING SETS` instead of an exponential cube when only selected totals are needed.
- Validate recursive queries on deep, orphaned, and cyclic data.

### Build task

Using an employee hierarchy and regional sales data, produce: reporting paths with depth, top-two earners per department including ties, month-over-month change, a three-month moving total, and selected region/product/grand totals safely labeled with `GROUPING`.

---
