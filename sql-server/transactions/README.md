# Transactions & Concurrency

> **Training checkpoint:** Explain what a second session sees and test rollback or contention in two sessions. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 6. Transactions & Concurrency

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide
> 📚 Medium: https://medium.com/learning-sql/sql-server-transactions-isolation-levels-deadlocks-explained-6a7b8c9d0e1f

---

Read [ACID properties and the bank transfer example](acid/README.md), then continue with [transaction management and savepoints](transaction-management.md).

### Q52. How does @@TRANCOUNT work, and what is SAVE TRANSACTION used for?

**Answer:** @@TRANCOUNT tracks the nesting depth of transactions: BEGIN TRANSACTION increments it, COMMIT TRANSACTION decrements it, ROLLBACK always resets it to 0 (rolling back all nested levels). This means nested BEGIN/COMMIT pairs do not create true nested transactions — only the outermost COMMIT finalises the work. SAVE TRANSACTION creates a named savepoint allowing a partial rollback to that point without rolling back the entire transaction, useful for undo logic within a complex procedure while preserving outer work.

❌ **Violates:**
```sql
-- Wrong: assumes inner COMMIT finalises the nested transaction
BEGIN TRANSACTION;                   -- @@TRANCOUNT = 1
    BEGIN TRANSACTION inner;         -- @@TRANCOUNT = 2
        UPDATE Orders SET Status='Shipped' WHERE OrderID=1;
    COMMIT TRANSACTION inner;        -- @@TRANCOUNT decrements to 1; NOT yet committed to disk
-- If outer ROLLBACK happens here, the inner "commit" is undone!
ROLLBACK;  -- rolls back everything including the "committed" inner work
```

✅ **Satisfies:**
```sql
-- SAVE TRANSACTION for partial rollback
BEGIN TRANSACTION;
    UPDATE Orders SET Status='Processing' WHERE OrderID=1;

    SAVE TRANSACTION AfterFirstUpdate;   -- savepoint

    UPDATE Orders SET Status='Shipped' WHERE OrderID=1;  -- tentative second update

    IF (SELECT COUNT(*) FROM Inventory WHERE ProductID=5) = 0
    BEGIN
        ROLLBACK TRANSACTION AfterFirstUpdate;   -- undo only second update; keep first
    END;

COMMIT TRANSACTION;   -- commits the first update (second was rolled back to savepoint)
```

---

### Q53. What are the five isolation levels in SQL Server and which concurrency problem does each prevent?

**Answer:** READ UNCOMMITTED allows dirty reads — no shared locks are taken. READ COMMITTED (the default) prevents dirty reads but allows non-repeatable reads and phantom reads. REPEATABLE READ prevents dirty and non-repeatable reads but allows phantom rows. SERIALIZABLE prevents all three — dirty reads, non-repeatable reads, and phantoms — by holding range locks. SNAPSHOT (requires enabling) provides optimistic isolation using row versioning, preventing dirty/non-repeatable/phantom reads without blocking readers, at the cost of tempdb versioning overhead.

**Isolation Levels — Trade-offs at a Glance:**

```mermaid
flowchart LR
    RU["READ UNCOMMITTED\n❌ Dirty Read\n❌ Non-Repeatable\n❌ Phantom\n✅ Highest Concurrency"]
    RC["READ COMMITTED\n(SQL Server default)\n✅ Dirty Read prevented\n❌ Non-Repeatable\n❌ Phantom"]
    RR["REPEATABLE READ\n✅ Dirty Read prevented\n✅ Non-Repeatable prevented\n❌ Phantom"]
    SER["SERIALIZABLE\n✅ Dirty Read prevented\n✅ Non-Repeatable prevented\n✅ Phantom prevented\n❌ Lowest Concurrency"]
    SNAP["SNAPSHOT\n✅ All 3 prevented\n✅ No blocking readers\n⚠️ tempdb overhead\n(Optimistic)"]

    RU -->|"+ Prevents\nDirty Reads"| RC
    RC -->|"+ Prevents\nNon-Repeatable"| RR
    RR -->|"+ Prevents\nPhantom Reads"| SER
    RC -->|"Optimistic\nalternative"| SNAP

    style RU fill:#b71c1c,color:#fff
    style RC fill:#e65100,color:#fff
    style RR fill:#f57f17,color:#000
    style SER fill:#1b5e20,color:#fff
    style SNAP fill:#0d47a1,color:#fff
```

❌ **Violates:**
```sql
-- READ UNCOMMITTED in financial reporting: reads uncommitted data (dirty reads)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT SUM(Balance) FROM Accounts;   -- may sum in-progress, uncommitted transfers
-- Result is meaningless if a concurrent transfer rolled back after this read
```

✅ **Satisfies:**
```sql
-- For reporting that needs consistent reads without blocking writers, use SNAPSHOT
ALTER DATABASE MyDB SET ALLOW_SNAPSHOT_ISOLATION ON;
GO

SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRANSACTION;
    -- Reads the committed version of data at the start of the transaction
    SELECT SUM(Balance) AS TotalBalance FROM Accounts;  -- consistent snapshot; no dirty reads
COMMIT;
```

---

### Q54. What types of locks does SQL Server use and what is lock escalation?

**Answer:** Shared (S) locks are taken for reads; multiple transactions can hold S locks on the same resource simultaneously. Exclusive (X) locks are taken for writes; they block all other S and X locks. Update (U) locks are an intermediate state — a transaction that intends to update first takes a U lock (compatible with S, not with another U), then promotes to X. Lock escalation occurs when SQL Server holds too many fine-grained (row or page) locks and promotes them to a single table-level lock, reducing memory overhead but increasing blocking. Escalation threshold is approximately 5,000 locks.

❌ **Violates:**
```sql
-- Holding an exclusive lock for a long time by mixing slow logic with writes
BEGIN TRANSACTION;
    UPDATE Orders SET Status='Processing' WHERE OrderID=1;   -- X lock held
    EXEC usp_SendExternalAPINotification;                    -- slow external call
    COMMIT;   -- X lock held for entire API call duration; blocks all readers and writers
```

✅ **Satisfies:**
```sql
-- Do the write, capture the ID, commit immediately, then do slow work outside transaction
DECLARE @OrderID INT;

BEGIN TRANSACTION;
    UPDATE Orders SET Status='Processing' WHERE OrderID=1;
    SET @OrderID = 1;
COMMIT;   -- X lock released immediately

-- Slow work done after transaction closes; no blocking
EXEC usp_SendExternalAPINotification @OrderID;
```

---

### Q55. Describe a classic deadlock scenario and four strategies to prevent deadlocks.

**Answer:** A classic deadlock: Session A holds a lock on Table1 and waits for Table2; Session B holds a lock on Table2 and waits for Table1 — a circular wait. SQL Server's lock monitor detects this, chooses the session with the lower "deadlock priority" (or least expensive rollback) as the victim, and kills it with error 1205. Prevention strategies: (1) access objects in the same order across all sessions, (2) keep transactions short, (3) use SNAPSHOT isolation to eliminate reader-writer conflicts, (4) add appropriate indexes to reduce lock scope and duration.

**Deadlock Cycle — Two Transactions Waiting on Each Other:**

```mermaid
flowchart LR
    SA["Session A\n(Transaction 1)"] -->|"HOLDS lock on"| T1[("Accounts\nRow ID=1")]
    SA -->|"WAITING for"| T2[("Accounts\nRow ID=2")]

    SB["Session B\n(Transaction 2)"] -->|"HOLDS lock on"| T2
    SB -->|"WAITING for"| T1

    MONITOR["SQL Server\nLock Monitor\n(detects cycle)"] -->|"chooses victim\n(error 1205)"| SA

    style SA fill:#e53935,color:#fff
    style SB fill:#1565c0,color:#fff
    style T1 fill:#4e342e,color:#fff
    style T2 fill:#4e342e,color:#fff
    style MONITOR fill:#6a1b9a,color:#fff
```

❌ **Violates:**
```sql
-- Session A                              -- Session B
BEGIN TRAN;                              BEGIN TRAN;
UPDATE Accounts SET Bal=100 WHERE ID=1;  UPDATE Accounts SET Bal=200 WHERE ID=2;
-- ... pause ...                         -- ... pause ...
UPDATE Accounts SET Bal=150 WHERE ID=2;  UPDATE Accounts SET Bal=250 WHERE ID=1;
-- Session A waits for ID=2              -- Session B waits for ID=1 → DEADLOCK
```

✅ **Satisfies:**
```sql
-- Fix 1: consistent lock ordering — always update ID=1 before ID=2
BEGIN TRANSACTION;
    UPDATE Accounts SET Balance=100 WHERE AccountID=1;  -- always smaller ID first
    UPDATE Accounts SET Balance=150 WHERE AccountID=2;
COMMIT;

-- Fix 2: short transactions — release locks as fast as possible
-- Fix 3: SNAPSHOT isolation — readers don't block writers
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;

-- Fix 4: deadlock retry pattern in application
-- ON ERROR 1205: wait 50ms and retry up to 3 times
```

---

### Q56. What exact risks does the NOLOCK hint introduce, and when do teams use it?

**Answer:** NOLOCK (equivalent to READ UNCOMMITTED) causes SQL Server to read pages without acquiring shared locks. The risks are: (1) dirty reads — reading uncommitted data that may roll back, (2) non-repeatable reads — the same row can return different values within a statement, (3) phantom reads — rows can appear or disappear mid-scan, and critically (4) reading a page twice or skipping it entirely due to page splits during the scan. Teams use it on reporting queries against high-write OLTP tables to avoid blocking, accepting the risk of slightly stale or inconsistent data. SNAPSHOT isolation is a safer alternative.

❌ **Violates:**
```sql
-- NOLOCK on a financial balance query: can return double-counted or phantom transfers
SELECT SUM(Amount) AS TotalPending
FROM PendingTransfers WITH (NOLOCK);   -- may include uncommitted rows that roll back
-- Result may not match any consistent state of the database
```

✅ **Satisfies:**
```sql
-- Option 1: SNAPSHOT isolation — consistent reads without dirty data or blocking
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
SELECT SUM(Amount) AS TotalPending FROM PendingTransfers;

-- Option 2: If NOLOCK is accepted policy for non-critical reporting, document it explicitly
SELECT COUNT(*) AS ApproxOrderCount
FROM Orders WITH (NOLOCK)   -- acknowledged: approximate count; stale data acceptable
WHERE OrderDate >= '2024-01-01';
-- Comment must explain WHY NOLOCK is acceptable here
```

---

### Q57. What is SNAPSHOT isolation and how does row versioning work?

**Answer:** SNAPSHOT isolation uses a version store in tempdb to provide each transaction with a consistent view of the database as it existed at the start of the transaction. When a row is modified, the old version is written to tempdb. Readers retrieve the appropriate version without taking shared locks, so readers never block writers and writers never block readers. This is optimistic concurrency: conflicts are detected at commit time (RCSI — Read Committed Snapshot Isolation uses statement-level snapshots). The trade-off is increased tempdb usage and version cleanup overhead.

❌ **Violates:**
```sql
-- Using NOLOCK as poor substitute for SNAPSHOT; accepting data corruption risk
SELECT * FROM SalesReport WITH (NOLOCK);   -- may skip or double-count pages
```

✅ **Satisfies:**
```sql
-- Enable SNAPSHOT isolation at the database level
ALTER DATABASE SalesDB SET READ_COMMITTED_SNAPSHOT ON;    -- RCSI: statement-level snapshots
ALTER DATABASE SalesDB SET ALLOW_SNAPSHOT_ISOLATION ON;   -- transaction-level snapshots

-- Use in a transaction (no blocking of writers)
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRANSACTION;
    -- Sees data as of transaction start; writers are not blocked
    SELECT CustomerID, SUM(Amount) AS Revenue
    FROM Orders
    WHERE OrderDate >= '2024-01-01'
    GROUP BY CustomerID;
COMMIT;
```

---

### Q58. How do you delete millions of rows without causing excessive blocking?

**Answer:** A single DELETE of millions of rows creates a massive transaction that holds locks on all affected rows/pages for the entire duration, blocking concurrent reads and writes, and potentially triggering lock escalation to a table lock. The pattern is to delete in small batches inside a loop, committing after each batch to release locks and allow other transactions to proceed. Adding a WAITFOR DELAY between batches reduces I/O pressure. Always include a WHERE filter to target only the rows you want and stop when done.

❌ **Violates:**
```sql
-- Wrong: single DELETE of 10 million rows holds locks for minutes
DELETE FROM AuditLog WHERE CreatedAt < '2022-01-01';
-- Escalates to table lock; blocks all access to AuditLog for the entire delete duration
```

✅ **Satisfies:**
```sql
-- Batch delete: small transactions, locks released between batches
DECLARE @BatchSize INT = 5000;
DECLARE @Deleted   INT = 1;

WHILE @Deleted > 0
BEGIN
    DELETE TOP (@BatchSize)
    FROM AuditLog
    WHERE CreatedAt < '2022-01-01';

    SET @Deleted = @@ROWCOUNT;

    IF @Deleted > 0
        WAITFOR DELAY '00:00:00.100';   -- 100ms pause; reduces I/O pressure
END;
```

---

### Q59. Why should every stored procedure with a transaction use SET XACT_ABORT ON?

**Answer:** By default, a T-SQL error inside a transaction does not automatically roll back the transaction — execution continues to the next statement, potentially leaving the transaction in a partially committed but inconsistent state. SET XACT_ABORT ON changes this: any runtime error (severity 11+) automatically rolls back the current transaction and aborts the batch. This is especially important when the error occurs in a code path that does not have a TRY/CATCH — for example, a CHECK constraint violation buried in a loop. Best practice is to put SET XACT_ABORT ON at the top of every stored procedure that manages transactions.

❌ **Violates:**
```sql
-- Without XACT_ABORT, constraint violation mid-transaction leaves it open
SET XACT_ABORT OFF;   -- default
BEGIN TRANSACTION;
    INSERT INTO Orders(CustomerID, Amount) VALUES(1, 100);    -- OK
    INSERT INTO Orders(CustomerID, Amount) VALUES(NULL, 200); -- FK violation; error raised
    -- Execution continues; transaction is still open (@@TRANCOUNT = 1)
    COMMIT;   -- commits the first insert AND leaves DB in unknown state
```

✅ **Satisfies:**
```sql
SET XACT_ABORT ON;   -- any error auto-rolls back transaction
BEGIN TRANSACTION;
    INSERT INTO Orders(CustomerID, Amount) VALUES(1, 100);
    INSERT INTO Orders(CustomerID, Amount) VALUES(NULL, 200);  -- error: auto-rollback
    COMMIT;   -- never reached; transaction already rolled back
-- @@TRANCOUNT = 0; DB is consistent
```

---

### Q60. How do you capture a deadlock graph using Extended Events?

**Answer:** The system health Extended Events session captures deadlock graphs automatically in XML format and is enabled by default in SQL Server 2012+. The xml_deadlock_report event contains the full deadlock graph including the queries involved, the resources locked, and the victim. You can also create a custom session targeting the deadlock_graph event to persist deadlock data to a file for offline analysis. The deadlock graph XML can be visualized in SSMS by saving the .xdl file and opening it.

❌ **Violates:**
```sql
-- Wrong: using SQL Profiler (deprecated) to capture deadlocks — high overhead, deprecated
-- EXEC sp_trace_create ...  -- Profiler-based tracing is deprecated; use XEvents instead
```

✅ **Satisfies:**
```sql
-- Read deadlock graphs from the default system_health session
SELECT
    xdr.value('@timestamp', 'datetime2')  AS DeadlockTime,
    xdr.query('.')                         AS DeadlockGraph
FROM (
    SELECT CAST(target_data AS XML) AS target_data
    FROM sys.dm_xe_session_targets t
    JOIN sys.dm_xe_sessions s ON s.address = t.event_session_address
    WHERE s.name = 'system_health'
      AND t.target_name = 'ring_buffer'
) AS data
CROSS APPLY target_data.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS xd(xdr)
ORDER BY DeadlockTime DESC;
```

---
