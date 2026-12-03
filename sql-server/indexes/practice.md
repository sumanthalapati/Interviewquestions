# Indexes, SARGability, Plans, and Statistics — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 5. Indexes, SARGability, Plans, and Statistics

### Concept map

- A clustered index keeps its leaf level logically ordered by key; it does not guarantee contiguous files or query result order without `ORDER BY`. Nonclustered indexes contain keys plus row locators and included columns.
- Composite key order follows equality, then useful range/order patterns—not a universal selectivity slogan.
- SARGable predicates let the optimizer seek meaningful key ranges.
- Included columns cover output without changing navigation order.
- Statistics estimate cardinality; poor estimates distort join, memory, and access choices.
- A plan is a costed strategy for one compilation context, not proof of universal performance.

### Wrong/before query and index

```sql
CREATE INDEX IX_Orders_CustomerID ON Orders(CustomerID);

SELECT OrderID, CreatedAt, Total
FROM Orders
WHERE YEAR(CreatedAt) = @Year
  AND CustomerID = @CustomerID
ORDER BY CreatedAt DESC;
```

Without a matching indexed computed column, the function on `CreatedAt` normally prevents a direct seek on the underlying date range; the shown index also does not align fully with filter/order/output.

### Corrected/after query and candidate index

```sql
DECLARE @Start datetime2(0) = DATETIMEFROMPARTS(@Year,1,1,0,0,0,0);
DECLARE @End   datetime2(0) = DATEADD(year, 1, @Start);

SELECT OrderID, CreatedAt, Total
FROM Orders
WHERE CustomerID = @CustomerID
  AND CreatedAt >= @Start
  AND CreatedAt <  @End
ORDER BY CreatedAt DESC;

CREATE INDEX IX_Orders_Customer_Created
ON Orders(CustomerID, CreatedAt DESC)
INCLUDE (Total); -- OrderID is already the clustered key/row locator in this schema.
```

The candidate must still be tested against write rate, existing overlap, row width, and actual plans.

### Practice questions

1. Why is “put the most selective column first” incomplete index advice?
2. Distinguish seek predicate, residual predicate, key lookup, scan, and covering index.
3. How can stale/skewed statistics create a bad join or memory grant?
4. What is parameter sniffing, and why is `OPTION(RECOMPILE)` not a universal fix?
5. Why can adding every selected column as `INCLUDE` be harmful?

### Detailed answer key

1. Index order must support equality prefixes, ranges, joins, and required ordering across important queries. A highly selective range first can prevent later keys being seekable; an equality tenant key first can isolate data/order effectively. Measure workload, not one query.
2. A seek predicate navigates index ranges; residual filtering tests rows after navigation. A lookup fetches missing columns from the base/clustered structure per qualifying row. A scan reads a broad index/table range and may be correct for large result sets. Covering avoids lookups for a query.
3. The optimizer may expect 10 rows but receive 10 million, choosing nested loops/lookups and a tiny memory grant that spills. Or it may overestimate and reserve excess memory/reduce concurrency. Skew and correlated columns challenge single-column histograms.
4. Compilation uses parameter values to estimate/select a reusable plan; a plan good for rare values may fail for common values. Recompile adapts each execution but costs CPU and plan-cache benefits. Alternatives include query redesign, appropriate indexes/stats, `OPTIMIZE FOR`, plan variants, or separate paths based on measured distributions.
5. Wider indexes consume storage/memory/cache, increase every write/log/maintenance cost, lengthen build/recovery, and can duplicate existing indexes. Cover only valuable stable paths.

### Production and failure checks

- Capture actual rows versus estimates at key operators.
- Use `SET STATISTICS IO, TIME ON` in safe test contexts and Query Store/DMVs in production.
- Check sorts/hash spills, lookup counts, implicit conversions, residual predicates, and memory grants.
- Review duplicate/overlapping/unused indexes before adding another.
- Reproduce with representative parameter distributions and production-like data volume.

### Build task

Generate an Orders table with skewed customers and dates. Create three competing indexes, compare plans/reads/latency for rare/common customers, force stale statistics, repair them, and write an index decision record including write amplification and rollback.

---
