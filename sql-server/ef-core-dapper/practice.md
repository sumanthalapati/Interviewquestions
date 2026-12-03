# EF Core, Dapper, and Production Data-Access Scenarios — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 12. EF Core, Dapper, and Production Data-Access Scenarios

### Concept map

- ORM convenience does not remove SQL/query-plan/transaction semantics.
- EF tracking is for unit-of-work changes; no-tracking suits read-only projections.
- Projection, eager/split loading, explicit loading, and N+1 choices affect round trips/cartesian expansion.
- `DbContext` is short-lived and not thread-safe; cancellation/timeouts flow to the provider.
- Optimistic concurrency tokens turn lost updates into explicit conflicts.
- Dapper maps SQL efficiently but still needs parameterization, ownership, transactions, and stable contracts.
- Execution-strategy retries require idempotent units and awareness of uncertain commits.

### Wrong/before EF/Dapper code

```csharp
var orders = await db.Orders.ToListAsync();
foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name); // lazy-load/N+1 or missing data
}

var sql = $"SELECT * FROM Orders WHERE CustomerId = {customerInput}";
var rows = await connection.QueryAsync<Order>(sql);
```

### Corrected/after code

```csharp
var orders = await db.Orders
    .Where(o => o.CustomerId == customerId && o.CreatedAt >= since)
    .OrderByDescending(o => o.CreatedAt)
    .ThenByDescending(o => o.Id)
    .Select(o => new OrderSummary(
        o.Id, o.CreatedAt, o.Total, o.Customer.DisplayName))
    .Take(101)
    .ToListAsync(cancellationToken);

const string sql = """
SELECT TOP (@Take)
       o.OrderID AS Id, o.CreatedAt, o.Total, c.DisplayName
FROM Orders AS o
JOIN Customers AS c ON c.CustomerID = o.CustomerID
WHERE o.CustomerID = @CustomerID
  AND o.CreatedAt >= @Since
ORDER BY o.CreatedAt DESC, o.OrderID DESC;
""";
var rows = await connection.QueryAsync<OrderSummary>(
    new CommandDefinition(sql,
        new { CustomerID = customerId, Since = since, Take = 101 },
        commandTimeout: 5, cancellationToken: cancellationToken));
```

### Practice questions

1. When should EF Core use tracking, no-tracking, projection, or compiled queries?
2. Compare a single huge include query with split queries and projections.
3. How does a `rowversion` concurrency token change update behavior?
4. What is dangerous about retrying `SaveChanges` after a timeout/connection loss?
5. When should a team choose EF Core, Dapper, raw ADO.NET, or a stored procedure?

### Detailed answer key

1. Tracking is for a bounded unit of work that modifies entities; no-tracking is for read-only entity materialization; projection is for API/query shapes and minimal columns; compiled queries are for measured hot stable shapes where compilation overhead matters. A scalar/DTO projection containing no entity is already untracked, so adding `AsNoTracking` to the sample would be redundant. Measure rather than apply any option globally.
2. Includes are convenient but sibling collections can multiply rows/data. Split queries reduce cartesian duplication but add round trips and can observe different committed states unless a suitable transaction supplies the required consistency. Projection often best expresses the needed shape. Choose by cardinality, latency, consistency requirement, and maintainability.
3. EF includes the original token in the `UPDATE` predicate; if another writer changed the row, zero rows update and a concurrency exception surfaces. The application must reload/merge/reject/retry deliberately—not swallow it.
4. The commit may have succeeded even if acknowledgement was lost. Blind retry can duplicate effects unless client-generated keys, invariants, idempotency, or reconciliation make it safe. When using an EF execution strategy with an explicit transaction, create and commit the entire transaction inside the strategy callback so the complete unit can be retried; keep external effects outside or coordinate them through an outbox.
5. EF for rich unit-of-work/productivity and LINQ; Dapper for explicit SQL/light mapping/hot queries; ADO.NET for maximum low-level control/streaming/bulk/provider needs; procedures for controlled database-side operations/security/plan/transaction contracts. A system can use several with clear ownership.

### Production and failure checks

- Log SQL shape/timing/rows with sensitive parameters redacted; inspect generated SQL and actual plans.
- Set command/request deadlines and propagate cancellation.
- Load-test round trips, materialized rows/bytes, pool waits, and database waits—not only API latency.
- Test optimistic conflicts, deadlock retries, uncertain commit, and transaction rollback.
- Keep migrations separate from runtime identity and design expand/migrate/contract rollouts.

### Build task

Implement the same order-history and optimistic-update workflow in EF Core and Dapper. Compare SQL, plans, allocations, round trips, concurrency behavior, cancellation, and maintainability. Produce a decision—not a benchmark-only winner.

---
