# Transactions, Isolation, Locking, Deadlocks, and Row Versioning — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 6. Transactions, Isolation, Locking, Deadlocks, and Row Versioning

### Concept map

- A transaction protects an invariant across a bounded set of operations.
- Isolation levels control which concurrent phenomena are possible; they do not fix missing predicates or invariants.
- Locks coordinate conflicting access; lock duration/scope and access order drive blocking/deadlocks.
- Deadlocks are cycles; SQL Server chooses a victim. Applications should use a bounded retry only when the whole operation is safe to repeat, otherwise surface or compensate for the failure.
- Read committed snapshot supplies a committed version per statement; snapshot isolation supplies a transaction-level snapshot and can raise update conflicts. Both consume version-store resources, while writers still coordinate with locks.
- `XACT_ABORT`, `TRY/CATCH`, `XACT_STATE`, and short transactions make failure cleanup explicit.

### Wrong/before transaction

```sql
BEGIN TRANSACTION;

SELECT @Balance = Balance
FROM Accounts
WHERE AccountID = @From;

IF @Balance >= @Amount
BEGIN
    UPDATE Accounts SET Balance = Balance - @Amount WHERE AccountID = @From;
    WAITFOR DELAY '00:00:10'; -- remote API call while locks/transaction remain open
    UPDATE Accounts SET Balance = Balance + @Amount WHERE AccountID = @To;
END

COMMIT;
```

It has unclear error rollback, long lock duration, external work inside the transaction, and concurrent invariant risks.

### Corrected/after pattern

```sql
SET XACT_ABORT ON;

IF @Amount <= 0 THROW 50000, 'Transfer amount must be positive', 1;
IF @From = @To THROW 50000, 'Source and destination must differ', 1;

BEGIN TRY
    BEGIN TRANSACTION;

    -- Separate point lookups enforce acquisition order. An ORDER BY on one
    -- multi-row SELECT would sort output, but would not prove lock order.
    DECLARE @LockedBalance decimal(19,4);

    IF @From < @To
    BEGIN
        SELECT @LockedBalance = Balance
        FROM Accounts WITH (UPDLOCK, HOLDLOCK)
        WHERE AccountID = @From;
        IF @@ROWCOUNT <> 1 THROW 50002, 'Source account missing', 1;

        SELECT @LockedBalance = Balance
        FROM Accounts WITH (UPDLOCK, HOLDLOCK)
        WHERE AccountID = @To;
        IF @@ROWCOUNT <> 1 THROW 50002, 'Destination account missing', 1;
    END
    ELSE
    BEGIN
        SELECT @LockedBalance = Balance
        FROM Accounts WITH (UPDLOCK, HOLDLOCK)
        WHERE AccountID = @To;
        IF @@ROWCOUNT <> 1 THROW 50002, 'Destination account missing', 1;

        SELECT @LockedBalance = Balance
        FROM Accounts WITH (UPDLOCK, HOLDLOCK)
        WHERE AccountID = @From;
        IF @@ROWCOUNT <> 1 THROW 50002, 'Source account missing', 1;
    END

    UPDATE Accounts
    SET Balance = Balance - @Amount
    WHERE AccountID = @From
      AND Balance >= @Amount;

    IF @@ROWCOUNT <> 1 THROW 50001, 'Insufficient funds or account missing', 1;

    UPDATE Accounts SET Balance = Balance + @Amount WHERE AccountID = @To;
    IF @@ROWCOUNT <> 1 THROW 50002, 'Destination account missing', 1;

    INSERT Outbox(EventType, Payload) VALUES ('TransferCommitted', @Payload);
    COMMIT;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0 ROLLBACK;
    THROW;
END CATCH;
```

External communication happens after commit through the outbox.

### Practice questions

1. Explain dirty, non-repeatable, phantom, lost-update/write-skew risks and which are relevant to an invariant.
2. Why can snapshot isolation reduce read blocking yet still produce update conflicts or write skew?
3. What makes a deadlock different from ordinary blocking?
4. Why should transactions avoid user input and network calls?
5. When is `NOLOCK` an invalid “performance fix”?

### Detailed answer key

1. Dirty reads observe uncommitted work; non-repeatable reads see a row change; phantoms see matching rows appear/disappear; lost updates overwrite concurrent decisions; write skew lets transactions update different rows while jointly breaking an invariant. Isolation choice follows the specific read/write predicate and invariant.
2. Ordinary reads use committed row versions rather than shared row/page data locks, although schema and other locks still exist; writers continue to coordinate with locks. Two snapshots can each observe an invariant as true and update disjoint rows so the combined result is false unless constraints, explicit locking, or serializable execution protect the predicate.
3. Blocking is a wait chain that can progress when a holder finishes. A deadlock is a cycle where no participant can progress, so the engine aborts one. Capture the graph, establish consistent access order, shorten work, index predicates, and implement bounded retry.
4. They make lock duration unbounded and hold scarce log/version/connection resources. Gather/validate beforehand; persist the atomic decision quickly; perform external effects asynchronously or with an explicit protocol.
5. It allows dirty, missing, duplicated, and internally inconsistent reads and can still block on schema locks. Use it only when those semantics are explicitly acceptable—not for money, inventory, or “make blocking disappear.” Fix queries/indexes/transaction scope or select appropriate row-versioning semantics.

### Production and failure checks

- Name the invariant and prove the transaction/constraint protects it under concurrent tests.
- Capture blocking/deadlock graphs, not screenshots of “slow query.”
- Keep transactions short and ensure every error path rolls back/disposes.
- Monitor transaction log, version store, long transactions, lock waits/escalation, and deadlock rate.
- Retry only entire idempotent units with jitter/bounds; do not retry an unknown partial external effect blindly.

### Build task

Run two concurrent transfer/booking sessions that deadlock or oversell under a naive design. Capture evidence, implement ordered locking or optimistic concurrency plus retry, and prove the invariant under a parallel test harness.

---
