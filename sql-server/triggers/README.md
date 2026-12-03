# Triggers

> **Training checkpoint:** Apply one statement to multiple rows and verify that the trigger handles the entire set. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 5. Triggers

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/triggers/dml-triggers
> 📚 Medium: https://medium.com/learning-sql/sql-server-triggers-complete-guide-after-instead-of-ddl-5a6b7c8d9e0f

---

### Q41. What are the different types of triggers in SQL Server?

**Answer:** DML triggers fire on INSERT, UPDATE, or DELETE against a table or view: AFTER triggers fire after the statement completes (most common), INSTEAD OF triggers replace the triggering statement (useful for views). DDL triggers fire on CREATE, ALTER, or DROP statements at the database or server level — useful for auditing schema changes. LOGON triggers fire when a user session is established and can block or log connections. All trigger types run in the same transaction as the triggering statement unless explicitly managed.

❌ **Violates:**
```sql
-- Wrong: creating a trigger without specifying AFTER or INSTEAD OF
CREATE TRIGGER trg_Orders ON Orders    -- missing trigger type
FOR INSERT AS                          -- FOR is old syntax; prefer AFTER
    PRINT 'Row inserted';
```

✅ **Satisfies:**
```sql
-- AFTER DML trigger (preferred modern syntax)
CREATE OR ALTER TRIGGER trg_Orders_AfterInsert
ON Orders AFTER INSERT AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO AuditLog(TableName, Action, OccurredAt)
    VALUES('Orders', 'INSERT', GETUTCDATE());
END;

-- DDL trigger: prevent table drops in production
CREATE OR ALTER TRIGGER trg_PreventTableDrop
ON DATABASE FOR DROP_TABLE AS
BEGIN
    ROLLBACK;
    RAISERROR('Table drops are not allowed in this database.', 16, 1);
END;
```

---

### Q42. What are the inserted and deleted magic tables inside a trigger?

**Answer:** Inside a DML trigger, SQL Server provides two virtual tables: inserted contains the new row values (available in INSERT and UPDATE triggers), and deleted contains the old row values (available in DELETE and UPDATE triggers). For an UPDATE, both tables are available — deleted holds the before-image and inserted holds the after-image. These tables have the same schema as the triggering table and can be joined to the base table or to each other. They exist only for the duration of the trigger execution.

❌ **Violates:**
```sql
-- Wrong: accessing the base table to get "new values" — reads committed data, not trigger values
CREATE TRIGGER trg_AfterUpdate ON Employees AFTER UPDATE AS
BEGIN
    -- This reads the current row from the table, not the trigger's inserted virtual table
    SELECT * FROM Employees WHERE EmployeeID = (SELECT EmployeeID FROM Employees);  -- wrong
END;
```

✅ **Satisfies:**
```sql
-- Correct: use inserted and deleted virtual tables
CREATE OR ALTER TRIGGER trg_Employees_AfterUpdate
ON Employees AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO EmployeeAudit(EmployeeID, OldSalary, NewSalary, ChangedAt)
    SELECT
        d.EmployeeID,
        d.Salary AS OldSalary,
        i.Salary AS NewSalary,
        GETUTCDATE()
    FROM deleted d
    JOIN inserted i ON d.EmployeeID = i.EmployeeID
    WHERE d.Salary <> i.Salary;   -- only log actual salary changes
END;
```

---

### Q43. How do you write an AFTER INSERT audit trigger?

**Answer:** An AFTER INSERT trigger fires once per INSERT statement (not once per row) after the rows have been committed to the table within the transaction. The inserted virtual table may contain multiple rows if the INSERT was a bulk or set-based operation. Always write triggers to handle multi-row operations using INSERT...SELECT from inserted rather than scalar variable assignment. The trigger runs in the same transaction — if it fails or rolls back, the original INSERT rolls back too.

❌ **Violates:**
```sql
-- Wrong: assumes only one row is inserted; breaks on bulk INSERT
CREATE TRIGGER trg_Orders_Audit ON Orders AFTER INSERT AS
BEGIN
    DECLARE @ID INT = (SELECT OrderID FROM inserted);  -- fails if multiple rows inserted
    INSERT INTO AuditLog(EntityID, Action) VALUES(@ID, 'INSERT');
END;
```

✅ **Satisfies:**
```sql
-- Set-based: handles single and bulk inserts correctly
CREATE OR ALTER TRIGGER trg_Orders_AfterInsert_Audit
ON Orders AFTER INSERT AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO AuditLog(EntityID, TableName, Action, OccurredAt, InsertedBy)
    SELECT
        i.OrderID,
        'Orders',
        'INSERT',
        GETUTCDATE(),
        SUSER_NAME()
    FROM inserted i;   -- handles any number of inserted rows
END;
```

---

### Q44. How do you detect whether a specific column was changed inside an UPDATE trigger?

**Answer:** The UPDATE(column_name) function inside a trigger returns TRUE if the column was included in the UPDATE statement's SET clause — even if the value did not actually change. COLUMNS_UPDATED() returns a bitmask of all updated columns. For detecting actual value changes, compare deleted (old value) to inserted (new value) directly. Combining UPDATE() as a fast early exit with a value comparison avoids unnecessary audit writes when a column is SET to the same value it already had.

❌ **Violates:**
```sql
-- Wrong: logs audit row even when Salary was not part of the UPDATE
CREATE TRIGGER trg_SalaryChange ON Employees AFTER UPDATE AS
BEGIN
    INSERT INTO SalaryAudit(EmployeeID, OldSalary, NewSalary, ChangedAt)
    SELECT d.EmployeeID, d.Salary, i.Salary, GETUTCDATE()
    FROM deleted d JOIN inserted i ON d.EmployeeID = i.EmployeeID;
    -- Fires for any UPDATE on Employees, even if Salary unchanged
END;
```

✅ **Satisfies:**
```sql
CREATE OR ALTER TRIGGER trg_SalaryChange
ON Employees AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    IF UPDATE(Salary)   -- fast check: was Salary column in the SET clause?
    BEGIN
        INSERT INTO SalaryAudit(EmployeeID, OldSalary, NewSalary, ChangedAt)
        SELECT d.EmployeeID, d.Salary, i.Salary, GETUTCDATE()
        FROM deleted d
        JOIN inserted i ON d.EmployeeID = i.EmployeeID
        WHERE d.Salary <> i.Salary;   -- confirm the value actually changed
    END;
END;
```

---

### Q45. How do you use an AFTER DELETE trigger to archive rows to a history table?

**Answer:** An AFTER DELETE trigger fires after rows are removed from the base table but within the same transaction. The deleted virtual table holds all removed rows. This is the pattern for automatic archival: every deleted row is copied to a history table along with the deletion timestamp and the user who performed the deletion. The history table typically has additional metadata columns (DeletedAt, DeletedBy) not present in the source table.

❌ **Violates:**
```sql
-- Wrong: tries to SELECT from the base table after DELETE — rows are already gone
CREATE TRIGGER trg_Orders_Archive ON Orders AFTER DELETE AS
BEGIN
    INSERT INTO OrdersArchive
    SELECT * FROM Orders WHERE OrderID IN (SELECT OrderID FROM deleted);
    -- Orders no longer exist; this inserts 0 rows
END;
```

✅ **Satisfies:**
```sql
CREATE OR ALTER TRIGGER trg_Orders_AfterDelete_Archive
ON Orders AFTER DELETE AS
BEGIN
    SET NOCOUNT ON;
    -- deleted table has the removed rows; base table no longer has them
    INSERT INTO OrdersArchive(OrderID, CustomerID, Amount, OrderDate, DeletedAt, DeletedBy)
    SELECT
        d.OrderID,
        d.CustomerID,
        d.Amount,
        d.OrderDate,
        GETUTCDATE(),
        SUSER_NAME()
    FROM deleted d;
END;
```

---

### Q46. What is an INSTEAD OF trigger and how does it make a non-updatable view updatable?

**Answer:** An INSTEAD OF trigger intercepts the DML statement and replaces it entirely — the original INSERT/UPDATE/DELETE is cancelled and the trigger body runs instead. This is the only way to make certain views updatable: views with JOINs, aggregates, or UNION cannot be directly updated, but an INSTEAD OF trigger can decompose the incoming row and route inserts/updates to the correct underlying tables. The trigger must handle the full logic the view would otherwise prevent.

❌ **Violates:**
```sql
-- View with JOIN cannot be directly inserted into without INSTEAD OF trigger
CREATE VIEW vw_CustomerOrders AS
    SELECT c.CustomerName, o.OrderID, o.Amount
    FROM Customers c JOIN Orders o ON c.CustomerID = o.CustomerID;

INSERT INTO vw_CustomerOrders(CustomerName, OrderID, Amount)  -- error: multi-table view
VALUES('Alice', 1001, 250.00);
```

✅ **Satisfies:**
```sql
CREATE OR ALTER TRIGGER trg_vwCustomerOrders_InsteadOfInsert
ON vw_CustomerOrders INSTEAD OF INSERT AS
BEGIN
    SET NOCOUNT ON;
    -- Route CustomerName to Customers table
    INSERT INTO Customers(CustomerName)
    SELECT DISTINCT CustomerName FROM inserted
    WHERE CustomerName NOT IN (SELECT CustomerName FROM Customers);

    -- Route order data to Orders table
    INSERT INTO Orders(CustomerID, Amount)
    SELECT c.CustomerID, i.Amount
    FROM inserted i
    JOIN Customers c ON i.CustomerName = c.CustomerName;
END;
```

---

### Q47. What is the multi-row trigger bug and how do you fix it?

**Answer:** The most common trigger bug is assigning a scalar variable from inserted using SELECT @var = col FROM inserted. When multiple rows are inserted in a single statement, this assignment picks an arbitrary single row — the trigger silently ignores the rest. This is especially dangerous in audit triggers or triggers that send notifications. The fix is always to write trigger logic as set-based INSERT...SELECT or UPDATE...JOIN against the inserted and deleted virtual tables, which naturally handles any number of rows.

❌ **Violates:**
```sql
-- Bug: only processes one row even when 1000 rows are inserted
CREATE TRIGGER trg_Orders_Insert ON Orders AFTER INSERT AS
BEGIN
    DECLARE @OrderID INT;
    SELECT @OrderID = OrderID FROM inserted;   -- silently takes 1 of N rows
    EXEC usp_SendOrderNotification @OrderID;   -- other N-1 orders never notified
END;
```

✅ **Satisfies:**
```sql
-- Set-based fix: iterate all inserted rows using a cursor (if SP call needed per row)
-- or batch-process them in a queue table
CREATE OR ALTER TRIGGER trg_Orders_Insert
ON Orders AFTER INSERT AS
BEGIN
    SET NOCOUNT ON;
    -- Queue all inserted order IDs for async notification processing
    INSERT INTO NotificationQueue(OrderID, QueuedAt)
    SELECT OrderID, GETUTCDATE()
    FROM inserted;   -- handles ALL inserted rows, not just one
END;
```

---

### Q48. What are the performance implications of triggers and how do you mitigate them?

**Answer:** Triggers execute synchronously within the original transaction, which means they extend the transaction's lock duration and increase blocking risk. A slow trigger on a high-volume table will become a bottleneck for every INSERT/UPDATE/DELETE. Avoid calling external systems, sending emails, or running complex queries inside triggers. The recommended pattern is to write minimal work inside the trigger (e.g., insert a row into a queue table) and let a separate background process (Service Broker, SQL Agent job, or application worker) handle the heavy work asynchronously.

❌ **Violates:**
```sql
-- Wrong: sending email inside a trigger extends the write transaction
CREATE TRIGGER trg_Orders_Insert ON Orders AFTER INSERT AS
BEGIN
    EXEC msdb.dbo.sp_send_dbmail
        @profile_name = 'DefaultProfile',
        @recipients   = 'manager@company.com',
        @subject      = 'New Order',
        @body         = 'A new order was placed.';
    -- Holds transaction open while email is sent; blocks concurrent writers
END;
```

✅ **Satisfies:**
```sql
-- Lightweight trigger: insert to queue table only (fast); worker processes async
CREATE OR ALTER TRIGGER trg_Orders_Insert ON Orders AFTER INSERT AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO EmailQueue(OrderID, QueuedAt, Processed)
    SELECT OrderID, GETUTCDATE(), 0
    FROM inserted;
    -- Transaction completes immediately; email sent by background job
END;
```

---

### Q49. How do nested and recursive triggers work, and what is @@NESTLEVEL?

**Answer:** Nested triggers occur when a trigger fires a DML statement that fires another trigger. SQL Server allows up to 32 levels of nesting; @@NESTLEVEL returns the current nesting depth (1 for the directly fired trigger). Recursive triggers occur when a trigger's DML fires the same trigger again (direct recursion) or causes a chain that eventually re-fires it (indirect recursion). Recursive triggers are disabled by default and require the database setting RECURSIVE_TRIGGERS ON. Both can be hard to debug and should be avoided when possible.

❌ **Violates:**
```sql
-- Recursive trigger loop: UPDATE inside the trigger triggers itself forever
CREATE TRIGGER trg_Update ON Employees AFTER UPDATE AS
BEGIN
    UPDATE Employees SET LastModified = GETUTCDATE()  -- fires the same trigger again!
    WHERE EmployeeID IN (SELECT EmployeeID FROM inserted);
END;
```

✅ **Satisfies:**
```sql
-- Guard with @@NESTLEVEL to prevent recursion
CREATE OR ALTER TRIGGER trg_Employees_Update
ON Employees AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    IF @@NESTLEVEL > 1 RETURN;   -- prevent recursive execution

    -- Safe: NESTLEVEL check stops re-entry if this UPDATE fires the trigger again
    UPDATE Employees
    SET LastModified = GETUTCDATE()
    WHERE EmployeeID IN (SELECT EmployeeID FROM inserted);
END;
```

---

### Q50. When should you use triggers vs constraints vs application code?

**Answer:** Constraints (PRIMARY KEY, FOREIGN KEY, CHECK, UNIQUE) are the first choice for data integrity — they are enforced at the engine level, work for all data paths (direct SQL, imports, ORMs), and have no overhead. Triggers are appropriate for cross-table cascades the foreign key cannot handle, audit trails, and enforcing rules too complex for CHECK constraints. Application code should not be the primary integrity layer because it can be bypassed (direct database access, batch imports). The decision matrix: use constraints for structural integrity, triggers for cross-cutting concerns, application code for UX-level validation.

❌ **Violates:**
```sql
-- Wrong: enforcing email uniqueness in application code only
-- Direct INSERT to DB bypasses the check
-- App code: if (IsEmailUnique(email)) { InsertCustomer(email); }
-- Nothing prevents: INSERT INTO Customers(Email) VALUES('dup@test.com') run directly
```

✅ **Satisfies:**
```sql
-- Constraint for structural uniqueness (engine-level, cannot be bypassed)
ALTER TABLE Customers
    ADD CONSTRAINT UQ_Customers_Email UNIQUE (Email);

-- CHECK constraint for business rule
ALTER TABLE Orders
    ADD CONSTRAINT CK_Orders_Amount CHECK (Amount > 0);

-- Trigger only for cross-table audit (not replaceable by a constraint)
CREATE OR ALTER TRIGGER trg_Customers_Audit ON Customers AFTER INSERT, UPDATE, DELETE AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO CustomerAudit(Action, CustomerID, OccurredAt)
    SELECT 'CHANGE', COALESCE(i.CustomerID, d.CustomerID), GETUTCDATE()
    FROM inserted i FULL OUTER JOIN deleted d ON i.CustomerID = d.CustomerID;
END;
```

---
