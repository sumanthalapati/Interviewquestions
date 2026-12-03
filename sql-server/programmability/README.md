# Stored Procedures, Functions & Dynamic SQL

> **Training checkpoint:** Implement a parameterized procedure and verify both successful and failed calls. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 4. Stored Procedures, Functions & Dynamic SQL

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine
> 📚 Medium: https://medium.com/learning-sql/stored-procedures-vs-functions-dynamic-sql-t-sql-guide-4a5b6c7d8e9f

---

### Q31. How do you create a stored procedure with input parameters, output parameters, and a RETURN value?

**Answer:** Input parameters pass values into the procedure. Output parameters (marked with OUTPUT) pass values back to the caller; the caller must also declare the variable as OUTPUT in the EXEC call. RETURN sends an integer status code (0 = success by convention); it is not for returning result sets or multiple values. For complex return data use OUTPUT parameters, a result set, or a temp table. Always provide default values for optional parameters so callers do not need to pass every argument.

**Stored Procedure vs Inline Query — Execution Flow:**

```mermaid
flowchart TD
    subgraph SP["Stored Procedure Execution"]
        SP1["First Call:\nParse → Bind → Optimize → Compile\n→ Cache Plan"] --> SP2["Execute cached plan"]
        SP2 --> SP3["Subsequent Calls:\nPlan reused from cache\n(parse/compile skipped)"]
    end

    subgraph IQ["Inline / Ad-hoc Query"]
        IQ1["Every Call:\nParse → Bind → Optimize → Compile"] --> IQ2["Execute"]
        IQ2 --> IQ3["May reuse parameterized plan\nbut risks parameter sniffing\nor plan cache bloat"]
    end

    CALLER["Application / Client"] -->|"EXEC usp_..."| SP1
    CALLER -->|"SELECT ... WHERE ..."| IQ1

    SP3 -->|"Returns result"| CALLER
    IQ2 -->|"Returns result"| CALLER

    style SP fill:#1a237e,color:#fff
    style IQ fill:#311b92,color:#fff
    style CALLER fill:#37474f,color:#fff
```

❌ **Violates:**
```sql
-- Wrong: using RETURN to pass a non-integer "result" — RETURN only takes integers
CREATE PROCEDURE GetCustomerName @ID INT AS
    RETURN (SELECT Name FROM Customers WHERE CustomerID = @ID);  -- syntax error
```

✅ **Satisfies:**
```sql
CREATE PROCEDURE usp_GetCustomerOrder
    @CustomerID  INT,
    @MinAmount   DECIMAL(10,2) = 0,        -- optional input with default
    @OrderCount  INT OUTPUT                -- output parameter
AS
BEGIN
    SET NOCOUNT ON;

    SELECT OrderID, Amount, OrderDate
    FROM   Orders
    WHERE  CustomerID = @CustomerID
      AND  Amount >= @MinAmount;

    SELECT @OrderCount = @@ROWCOUNT;       -- populate output param

    RETURN 0;                              -- 0 = success
END;
GO

-- Calling the procedure
DECLARE @Count INT;
EXEC usp_GetCustomerOrder
    @CustomerID = 42,
    @MinAmount  = 100.00,
    @OrderCount = @Count OUTPUT;
SELECT @Count AS RowsReturned;
```

---

### Q32. What is the difference between scalar UDFs, inline TVFs, and multi-statement TVFs?

**Answer:** A scalar UDF returns a single value, but in SQL Server versions before 2019, scalar UDFs prevent parallel query plans and are evaluated row-by-row, making them devastating for performance in WHERE clauses or large SELECT lists. An inline table-valued function (ITVF) returns a table and is essentially a parameterized view — the optimizer expands it inline and can produce parallel plans. A multi-statement TVF (MSTVF) builds a table variable step-by-step; it blocks parallelism and the optimizer has no statistics for the output, often causing bad plans. Prefer ITVFs over MSTVFs whenever possible.

❌ **Violates:**
```sql
-- Scalar UDF in WHERE: executes once per row, forces serial plan, catastrophic performance
CREATE FUNCTION dbo.fn_GetRegion(@CustomerID INT)
RETURNS VARCHAR(50) AS
BEGIN
    RETURN (SELECT Region FROM Customers WHERE CustomerID = @CustomerID);
END;

SELECT * FROM Orders WHERE dbo.fn_GetRegion(CustomerID) = 'North';  -- row-by-row execution
```

✅ **Satisfies:**
```sql
-- Inline TVF: treated like a view, fully optimizable, supports parallelism
CREATE OR ALTER FUNCTION dbo.fn_CustomerOrders(@CustomerID INT)
RETURNS TABLE AS
RETURN (
    SELECT o.OrderID, o.Amount, c.Region
    FROM   Orders o
    JOIN   Customers c ON o.CustomerID = c.CustomerID
    WHERE  o.CustomerID = @CustomerID
);
GO

-- Usage: optimizer sees through the TVF
SELECT * FROM dbo.fn_CustomerOrders(42) WHERE Amount > 100;
```

---

### Q33. How does TRY/CATCH work in T-SQL, and what is the difference between RAISERROR and THROW?

**Answer:** TRY/CATCH wraps code in a TRY block; if any error of severity 11 or above occurs, control jumps to the CATCH block. Inside CATCH, ERROR_MESSAGE(), ERROR_NUMBER(), ERROR_SEVERITY(), and ERROR_STATE() retrieve details. RAISERROR formats a message and can specify severity/state, but it does not re-throw the original error's metadata cleanly. THROW (SQL Server 2012+) re-throws the current error with its original number, severity, and state — it is the preferred choice. THROW with no arguments must be inside a CATCH block; with arguments it acts like a custom error.

❌ **Violates:**
```sql
-- Wrong: swallowing the error silently — no logging, no re-throw
BEGIN TRY
    INSERT INTO Orders(CustomerID, Amount) VALUES(NULL, 100);
END TRY
BEGIN CATCH
    -- do nothing: error is swallowed, caller thinks INSERT succeeded
END CATCH;
```

✅ **Satisfies:**
```sql
BEGIN TRY
    BEGIN TRANSACTION;
        UPDATE Inventory SET Quantity -= 1 WHERE ProductID = 5;
        INSERT INTO Orders(CustomerID, Amount) VALUES(42, 99.99);
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;

    -- Log the error
    INSERT INTO ErrorLog(ErrorMessage, ErrorNumber, OccurredAt)
    VALUES(ERROR_MESSAGE(), ERROR_NUMBER(), GETUTCDATE());

    -- Re-throw with original error info (SQL Server 2012+)
    THROW;
END CATCH;
```

---

### Q34. What is the difference between sp_executesql and EXEC() for dynamic SQL, and how does sp_executesql prevent SQL injection?

**Answer:** EXEC(string) concatenates the SQL string and executes it — any user-supplied value embedded in the string can contain malicious SQL, enabling injection. sp_executesql accepts a parameterized query string plus a parameter definition list and values, just like a prepared statement; user values are bound as parameters and never interpreted as SQL syntax. sp_executesql also enables plan caching because the query text is constant — only the parameter values change, so repeated calls can reuse a cached plan.

❌ **Violates:**
```sql
-- SQL injection via EXEC string concatenation
DECLARE @Name NVARCHAR(100) = N"'; DROP TABLE Orders; --";
DECLARE @SQL  NVARCHAR(500) = N'SELECT * FROM Customers WHERE Name = ''' + @Name + '''';
EXEC(@SQL);   -- Executes: SELECT * FROM Customers WHERE Name = ''; DROP TABLE Orders; --'
```

✅ **Satisfies:**
```sql
-- sp_executesql with parameterized query: injection impossible
DECLARE @Name NVARCHAR(100) = N"'; DROP TABLE Orders; --";
DECLARE @SQL  NVARCHAR(500) = N'SELECT * FROM Customers WHERE Name = @p_Name';

EXEC sp_executesql
    @SQL,
    N'@p_Name NVARCHAR(100)',   -- parameter type declaration
    @p_Name = @Name;             -- value bound as parameter, never interpreted as SQL
```

---

### Q35. How do you build a dynamic WHERE clause and dynamic ORDER BY safely?

**Answer:** Dynamic WHERE clauses must never concatenate user-supplied column names or values directly. Column names and ORDER BY directions cannot be parameterized (they are structural SQL, not data values), so they must be validated against a whitelist using IF/CASE logic before inclusion in the dynamic string. Values in WHERE conditions should always go through sp_executesql parameters. QUOTENAME() wraps identifiers in square brackets and escapes embedded brackets, making it safe for dynamic column or table names from trusted internal sources.

❌ **Violates:**
```sql
-- Dynamic ORDER BY via direct concatenation: vulnerable to injection
DECLARE @SortCol NVARCHAR(100) = N'1; DROP TABLE Orders; --';
DECLARE @SQL NVARCHAR(500) = N'SELECT * FROM Orders ORDER BY ' + @SortCol;
EXEC(@SQL);   -- injects arbitrary SQL into ORDER BY
```

✅ **Satisfies:**
```sql
-- Whitelist-validated dynamic ORDER BY
DECLARE @SortCol  NVARCHAR(50) = N'Amount';
DECLARE @SortDir  NVARCHAR(4)  = N'DESC';

-- Validate against known-safe columns
IF @SortCol NOT IN (N'OrderID', N'Amount', N'OrderDate')
    SET @SortCol = N'OrderID';
IF @SortDir NOT IN (N'ASC', N'DESC')
    SET @SortDir = N'ASC';

DECLARE @SQL NVARCHAR(1000) =
    N'SELECT OrderID, Amount, OrderDate FROM Orders ORDER BY '
    + QUOTENAME(@SortCol) + N' ' + @SortDir;   -- QUOTENAME for col; validated direction

EXEC sp_executesql @SQL;
```

---

### Q36. When and why would you use WITH RECOMPILE on a stored procedure?

**Answer:** WITH RECOMPILE on a CREATE PROCEDURE definition causes the procedure to recompile on every execution — useful when the procedure runs with wildly different parameters each time and parameter sniffing produces consistently bad plans. Alternatively, OPTION(RECOMPILE) on a specific statement recompiles only that statement, which is more granular and less wasteful. Avoid WITH RECOMPILE on procedures called thousands of times per second because compilation overhead adds up. Use it when the occasional compile cost is smaller than the cost of executing a bad plan.

❌ **Violates:**
```sql
-- Wrong: WITH RECOMPILE on a high-frequency simple lookup procedure wastes CPU
CREATE PROCEDURE usp_GetProductPrice @ProductID INT
WITH RECOMPILE AS          -- recompiles on every call; unnecessary for simple lookup
    SELECT Price FROM Products WHERE ProductID = @ProductID;
```

✅ **Satisfies:**
```sql
-- WITH RECOMPILE justified: parameter values vary enormously (date ranges from 1 day to 5 years)
CREATE PROCEDURE usp_SalesReport
    @StartDate DATE,
    @EndDate   DATE
WITH RECOMPILE AS           -- plan optimal for each date range; avoids sniffing issue
BEGIN
    SELECT Region, SUM(Amount) AS Revenue
    FROM   Sales
    WHERE  SaleDate BETWEEN @StartDate AND @EndDate
    GROUP BY Region;
END;

-- Granular: only recompile the slow query, not the whole procedure
CREATE PROCEDURE usp_ComplexReport @Region NVARCHAR(50) AS
BEGIN
    SELECT * FROM SummaryTable WHERE Region = @Region;   -- cached plan OK

    SELECT * FROM DetailTable WHERE Region = @Region     -- varies widely
    OPTION (RECOMPILE);                                  -- only this statement recompiles
END;
```

---

### Q37. What is EXECUTE AS and why would you use it for security context switching?

**Answer:** EXECUTE AS changes the security context under which a module executes. EXECUTE AS OWNER makes the procedure run as the schema owner, allowing the procedure to access objects the caller cannot directly reach — implementing the principle of least privilege. EXECUTE AS USER = 'name' impersonates a specific user. EXECUTE AS CALLER (the default) runs as the calling user. This pattern grants users access to a specific procedure (and only that procedure) without granting them direct SELECT/INSERT permissions on the underlying tables.

❌ **Violates:**
```sql
-- Wrong: granting direct table access to all application users
GRANT SELECT, INSERT, UPDATE, DELETE ON SalaryData TO AppUser;
-- Users can now run any ad-hoc query against sensitive salary data
```

✅ **Satisfies:**
```sql
-- Procedure with EXECUTE AS OWNER: caller only needs EXECUTE permission
CREATE PROCEDURE usp_GetOwnSalary @EmployeeID INT
WITH EXECUTE AS OWNER      -- runs as schema owner who has SELECT on SalaryData
AS
BEGIN
    -- Additional check: employee can only see their own salary
    IF @EmployeeID <> (SELECT EmployeeID FROM Employees WHERE LoginName = SUSER_NAME())
    BEGIN
        RAISERROR('Access denied.', 16, 1);
        RETURN;
    END;
    SELECT Salary FROM SalaryData WHERE EmployeeID = @EmployeeID;
END;
GO

-- Grant EXECUTE only; no direct table access needed
GRANT EXECUTE ON usp_GetOwnSalary TO AppUser;
```

---

### Q38. How do you implement an upsert pattern in T-SQL, and what is the race condition risk?

**Answer:** The classic upsert attempts an UPDATE first; if @@ROWCOUNT is 0 (no existing row), it performs an INSERT. This is susceptible to a race condition under concurrent load: two sessions can both see no existing row, both attempt the INSERT, and one fails with a duplicate key violation. The fix is to wrap the upsert in a transaction and use appropriate locking hints, or use the MERGE statement with HOLDLOCK. Always handle the duplicate key exception in the CATCH block for robustness.

❌ **Violates:**
```sql
-- Race condition: two concurrent calls can both pass the IF NOT EXISTS check
IF NOT EXISTS (SELECT 1 FROM Customers WHERE Email = @Email)
    INSERT INTO Customers(Email, Name) VALUES(@Email, @Name);
ELSE
    UPDATE Customers SET Name = @Name WHERE Email = @Email;
-- Window between check and insert allows duplicate inserts
```

✅ **Satisfies:**
```sql
-- Safe upsert: UPDATE first, INSERT only if no rows updated, with error handling
BEGIN TRY
    UPDATE Customers SET Name = @Name, UpdatedAt = GETUTCDATE()
    WHERE Email = @Email;

    IF @@ROWCOUNT = 0
    BEGIN
        INSERT INTO Customers(Email, Name, CreatedAt)
        VALUES(@Email, @Name, GETUTCDATE());
    END;
END TRY
BEGIN CATCH
    -- Handle duplicate key race condition gracefully
    IF ERROR_NUMBER() = 2627  -- unique constraint violation
    BEGIN
        UPDATE Customers SET Name = @Name, UpdatedAt = GETUTCDATE()
        WHERE Email = @Email;
    END
    ELSE THROW;
END CATCH;
```

---

### Q39. When should you replace a cursor with set-based logic?

**Answer:** Cursors process rows one at a time (RBAR — Row By Agonizing Row), which is orders of magnitude slower than set-based operations because each row fetch incurs overhead and prevents batch optimizations. Most cursor operations — running totals, conditional updates, string aggregation — can be rewritten with window functions, UPDATE with JOIN, or STRING_AGG. Cursors are genuinely needed for: executing a stored procedure for each row, DDL changes per table, or operations that inherently cannot be expressed as a set (e.g., sequential number generation with complex dependencies).

❌ **Violates:**
```sql
-- Cursor to update each employee's running headcount: extremely slow
DECLARE @EmpID INT, @Dept INT;
DECLARE cur CURSOR FOR SELECT EmployeeID, DepartmentID FROM Employees;
OPEN cur; FETCH NEXT FROM cur INTO @EmpID, @Dept;
WHILE @@FETCH_STATUS = 0
BEGIN
    UPDATE Employees SET HeadcountRank = (SELECT COUNT(*) FROM Employees e2
        WHERE e2.DepartmentID = @Dept AND e2.EmployeeID <= @EmpID)
    WHERE EmployeeID = @EmpID;
    FETCH NEXT FROM cur INTO @EmpID, @Dept;
END;
CLOSE cur; DEALLOCATE cur;
```

✅ **Satisfies:**
```sql
-- Set-based with window function: single pass, parallel-friendly
UPDATE e
SET HeadcountRank = rn
FROM (
    SELECT EmployeeID,
           ROW_NUMBER() OVER (PARTITION BY DepartmentID ORDER BY EmployeeID) AS rn
    FROM Employees
) ranked
JOIN Employees e ON e.EmployeeID = ranked.EmployeeID;
```

---

### Q40. What are common stored procedure patterns for pagination, soft delete, and output parameters?

**Answer:** Pagination uses OFFSET-FETCH with a deterministic ORDER BY and should return a total count in an OUTPUT parameter or second result set to avoid a second trip. Soft delete uses an IsDeleted flag; the procedure sets it to 1 rather than issuing DELETE, and a filtered index on IsDeleted = 0 keeps active-record queries fast. Output parameters are the cleanest way to return a single scalar (like a new ID after INSERT) without a full result set — always SET NOCOUNT ON to suppress the "(1 row affected)" message noise.

❌ **Violates:**
```sql
-- Hard delete with no soft-delete option; data is unrecoverable
CREATE PROCEDURE usp_DeleteCustomer @CustomerID INT AS
    DELETE FROM Customers WHERE CustomerID = @CustomerID;
-- No audit trail; dependent reports break; can't undo
```

✅ **Satisfies:**
```sql
-- Pagination SP with total count output
CREATE PROCEDURE usp_GetProducts
    @Page       INT = 1,
    @PageSize   INT = 20,
    @TotalRows  INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT @TotalRows = COUNT(*) FROM Products WHERE IsDeleted = 0;

    SELECT ProductID, Name, Price
    FROM   Products
    WHERE  IsDeleted = 0
    ORDER  BY ProductID
    OFFSET (@Page - 1) * @PageSize ROWS
    FETCH  NEXT @PageSize ROWS ONLY;
END;
GO

-- Soft delete SP
CREATE PROCEDURE usp_DeleteProduct @ProductID INT AS
BEGIN
    SET NOCOUNT ON;
    UPDATE Products
    SET IsDeleted = 1, DeletedAt = GETUTCDATE()
    WHERE ProductID = @ProductID;
END;
```

---
