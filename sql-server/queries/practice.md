# TOP, OFFSET-FETCH, and Keyset Pagination — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 4. TOP, OFFSET-FETCH, and Keyset Pagination

### Concept map

- `TOP` limits rows; `ORDER BY` makes “which rows” deterministic.
- `WITH TIES` intentionally returns all rows sharing the boundary sort value.
- `OFFSET ... FETCH` supports numbered pages but processes/discards earlier rows and can drift under writes.
- Keyset pagination seeks after the last unique ordered key and scales better for next-page traversal.
- Pagination ordering must be total and stable; append a unique tie-breaker.
- DML `TOP` does not define affected order; select an ordered batch in a CTE/subquery.

### Wrong/before query

```sql
SELECT ProductID, Name, Price
FROM Products
ORDER BY Price DESC
OFFSET (@Page - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
```

Equal prices have no deterministic order, deep pages grow expensive, and inserts/deletes can shift positions between requests.

### Corrected/after query

```sql
-- Cursor contains the final row's Price and ProductID.
SELECT TOP (@PageSize)
       ProductID, Name, Price
FROM Products
WHERE Price < @LastPrice
   OR (Price = @LastPrice AND ProductID > @LastProductID)
ORDER BY Price DESC, ProductID ASC;

-- Ordered maintenance batch.
WITH Batch AS
(
    SELECT TOP (@BatchSize) *
    FROM AuditEvents
    WHERE IsArchived = 1
    ORDER BY CreatedAt, AuditEventID
)
DELETE FROM Batch;
```

### Practice questions

1. When is `OFFSET-FETCH` preferable to keyset pagination?
2. Why must a keyset predicate mirror mixed ASC/DESC ordering?
3. What does `TOP (10) WITH TIES ... ORDER BY Score DESC` guarantee and not guarantee?
4. How can `@PageSize + 1` avoid a separate full count?
5. Why can an opaque cursor still need signing or validation?

### Detailed answer key

1. Small/stable administrative data and direct “jump to page N” requirements fit offsets. Keyset fits next/previous navigation, infinite scroll, large/changing tables, and bounded seek work.
2. The “after” relation is lexicographic in the declared directions. For `Price DESC, ID ASC`, later means lower price or equal price with higher ID. A mismatched comparator skips/duplicates rows.
3. It includes every row tied on the specified order expression with the tenth row, so result count may exceed ten. Ordering among equal-score rows remains unspecified unless another key is added—but adding a unique key removes ties for `WITH TIES` purposes.
4. Fetch one extra row; return only `PageSize` and set `hasMore` if the extra exists. This does not provide total pages but avoids an often costly/unstable count.
5. Clients can alter sort/filter/tenant values or forge state. Encode the complete query position/filter identity, validate bounds/version, and sign/encrypt when integrity/confidentiality is required.

### Production and failure checks

- Cap page size and validate page/cursor inputs.
- Index filter plus order keys and include projected columns only when the write/storage trade-off is justified.
- Bind filters and sort-version metadata to a validated, integrity-protected cursor so it cannot be reused for a different query.
- Test equal sort values, inserted/deleted rows between requests, and reverse navigation.
- Remember that keyset pagination avoids offset shifting; it does not freeze a snapshot. Define behavior when rows are inserted, deleted, or have their sort key changed between requests.
- Define null ordering explicitly and encode it in the predicate/cursor; ordinary `<`, `>`, and `=` comparisons do not seek past `NULL` values.
- Measure logical reads and p99 latency at shallow/deep offsets and keyset positions.

### Build task

Implement an orders endpoint sorted by `CreatedAt DESC, OrderID DESC` using offset and signed keyset cursors. Insert and delete rows between page calls, compare duplicates/misses, inspect plans/logical reads at page 1 and page 10,000, and document which API semantics you choose.

---
