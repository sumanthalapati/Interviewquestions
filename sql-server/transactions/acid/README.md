# ACID Properties

> **Training checkpoint:** Run a successful transaction and a failed transaction in a scratch database, and compare the stored results. [Training path](../../../training/TRAINING-ARCHITECTURE.md).

[Transactions](../README.md) · [Transactions practice](../practice.md) · [SQL Server index](../../guide-index.md)

### Q51. What are the ACID properties and how does T-SQL enforce each one?

**Answer:** Atomicity means the transfer commits as a unit or rolls back as a unit. Consistency means the operation preserves rules such as nonnegative balances and unchanged total funds. Constraints enforce some rules, and the transfer logic enforces the rest. Isolation determines what concurrent transactions can observe or change. Durability means that under fully durable commits, SQL Server flushes the relevant log records at commit. Recovery can replay them even when the changed data pages have yet to be written. See [SQL Server transaction durability](https://learn.microsoft.com/en-us/sql/relational-databases/logs/control-transaction-durability).

**Transaction Lifecycle & ACID Flow:**

```mermaid
flowchart TD
    START(["BEGIN TRANSACTION"]) --> OPS["Execute SQL Statements\n(INSERT / UPDATE / DELETE)"]
    OPS --> CHECK{"Error?"}
    CHECK -->|"No"| COMMIT["COMMIT TRANSACTION\nDurability: flush log for fully durable commits"]
    CHECK -->|"Yes"| ROLLBACK["ROLLBACK TRANSACTION\n↩ Atomicity: all changes undone"]
    COMMIT --> DONE(["Transaction Complete"])
    ROLLBACK --> DONE

    subgraph ACID["ACID Guarantees"]
        A["Atomicity\nAll-or-nothing"]
        C["Consistency\nConstraints enforced"]
        I["Isolation\nVisibility depends on isolation level"]
        D["Durability\nLog flush before return"]
    end

    COMMIT -.->|"persists committed work"| D
    ROLLBACK -.->|"enforces"| A

    style START fill:#2196f3,color:#fff
    style COMMIT fill:#4caf50,color:#fff
    style ROLLBACK fill:#f44336,color:#fff
    style DONE fill:#9c27b0,color:#fff
```

❌ **Violates:**
```sql
-- Missing transaction: if the second UPDATE fails, account balances are inconsistent (money lost)
UPDATE Accounts SET Balance -= 500 WHERE AccountID = 1;   -- debit
UPDATE Accounts SET Balance += 500 WHERE AccountID = 2;   -- credit (might fail)
-- If credit fails, $500 has vanished from account 1 with no corresponding credit
```

✅ **Satisfies:**
```sql
-- Atomic bank transfer: either both updates commit, or neither does
SET XACT_ABORT ON;
BEGIN TRY
    BEGIN TRANSACTION;
    UPDATE Accounts SET Balance -= 500 WHERE AccountID = 1 AND Balance >= 500;
    IF @@ROWCOUNT <> 1 THROW 50001, 'Missing source account or insufficient funds.', 1;
    UPDATE Accounts SET Balance += 500 WHERE AccountID = 2;
    IF @@ROWCOUNT <> 1 THROW 50002, 'Missing destination account.', 1;
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

**Try it:** Use a scratch `Accounts` table with `AccountID` as its primary key. Start with account 1 at `1000` and no account 2. In autocommit mode, the before example debits account 1 and silently affects zero rows for the credit. Reset the balance and try the after example. It throws and leaves account 1 at `1000`. Add account 2 with a balance of `100` and retry. The two balances should be `500` and `600`. See [SET XACT_ABORT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-xact-abort-transact-sql).
