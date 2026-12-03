# Stored Procedures, Functions, Triggers, and Temporary Structures — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 8. Stored Procedures, Functions, Triggers, and Temporary Structures

### Concept map

- Stored procedures encapsulate database operations, permissions, transaction boundaries, and result contracts.
- Scalar/multi-statement functions can hide per-row work/cardinality limitations; inline TVFs compose more naturally.
- Triggers execute per statement, not per row, and receive multi-row `inserted`/`deleted` sets.
- Temp tables have statistics/indexes and session scope; table variables differ by version/use; CTEs are statement expressions.
- Dynamic SQL must parameterize values and safely quote unavoidable identifiers.
- `SET NOCOUNT ON`, explicit columns/types, and stable result/error contracts matter to clients.

### Wrong/before trigger and dynamic SQL

```sql
CREATE TRIGGER trg_OrderAudit ON Orders AFTER UPDATE AS
BEGIN
    DECLARE @ID bigint = (SELECT OrderID FROM inserted); -- fails for multi-row update
    INSERT OrderAudit(OrderID, ChangedAt) VALUES (@ID, GETDATE());
END;

EXEC('SELECT * FROM Orders WHERE CustomerID = ' + @CustomerInput);
```

### Corrected/after set-based and parameterized form

```sql
CREATE OR ALTER TRIGGER trg_OrderAudit ON Orders AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    INSERT OrderAudit(OrderID, OldStatus, NewStatus, ChangedAt)
    SELECT i.OrderID, d.Status, i.Status, sysutcdatetime()
    FROM inserted AS i
    JOIN deleted  AS d ON d.OrderID = i.OrderID
    WHERE i.Status <> d.Status;
END;

DECLARE @sql nvarchar(max) =
    N'SELECT OrderID, Status FROM Orders WHERE CustomerID = @CustomerID;';
EXEC sys.sp_executesql @sql, N'@CustomerID bigint', @CustomerID=@CustomerID;
```

### Practice questions

1. When is an inline TVF preferable to a stored procedure or scalar function?
2. Why should trigger code assume zero/many rows, and how can triggers cause hidden recursion/contention?
3. Choose CTE, temp table, or table variable for a large intermediate reused three times.
4. Which parts of dynamic SQL can be parameters, and how are dynamic identifiers handled?
5. Why should a procedure not rely on implicit transaction ownership or undocumented result shapes?

### Detailed answer key

1. An inline TVF returns a relational expression that callers can join/filter and the optimizer can often integrate. Procedures are better for commands/multiple results/controlled transactions. Scalar functions suit small deterministic computations only after testing execution behavior.
2. One statement can affect thousands of rows or none. Scalar assumptions fail. Triggers extend the original transaction, can lock more data, recurse/cascade, and surprise application ownership; keep them set-based, bounded, observable, and justified.
3. Usually a temp table: materialize once, index it, gain statistics, and reuse. Verify because newer SQL Server versions improve table-variable estimates and a CTE may be cheapest for small/simple expressions.
4. Values can and should be parameters. Object/column names cannot be ordinary parameters; select them from a strict allow-list and wrap with `QUOTENAME`. Never concatenate untrusted fragments/operators/directions.
5. Nested callers may own a transaction; procedures need explicit contract/error behavior and should not unexpectedly commit someone else's work. Client mapping depends on columns/types/order; version changes safely.

### Production and failure checks

- Test procedures/triggers with zero, one, and thousands of affected rows.
- Measure tempdb allocation, spills, recompiles, and concurrency under realistic load.
- Grant execute/select on controlled interfaces instead of broad table ownership where appropriate.
- Capture procedure parameters safely for diagnosis without leaking secrets/PII.
- Document transaction, timeout, result, error, and retry contracts.

### Build task

Implement a search procedure with allow-listed dynamic sort, filters, keyset pagination, and a stable result contract. Compare CTE/temp-table plans for a reused intermediate, then bulk-update 1,000 rows and prove the audit trigger records all changes efficiently.

---
