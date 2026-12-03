# Advanced T-SQL Patterns

> **Training checkpoint:** Choose one advanced query pattern and verify its result on duplicate or missing inputs. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 10. Advanced T-SQL Patterns

> 📚 Reference: https://learn.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql
> 📚 Medium: https://medium.com/learning-sql/advanced-tsql-merge-output-json-temporal-tables-pivot-patterns-0a1b2c3d4e5f

---

### Q91. How does the MERGE statement work, and what is the HOLDLOCK race condition fix?

**Answer:** MERGE performs INSERT, UPDATE, and DELETE in a single statement based on whether source rows match target rows. The WHEN MATCHED clause handles updates; WHEN NOT MATCHED BY TARGET handles inserts; WHEN NOT MATCHED BY SOURCE handles deletes. Without HOLDLOCK, MERGE is susceptible to race conditions: between the match evaluation and the DML execution, another session can insert a row, causing a unique constraint violation. Adding WITH (HOLDLOCK) to the target table reference serializes concurrent MERGE calls and prevents the race.

❌ **Violates:**
```sql
-- MERGE without HOLDLOCK: race condition under concurrent load
MERGE Customers AS target
USING (SELECT @ID, @Name) AS src(CustomerID, Name)
ON target.CustomerID = src.CustomerID
WHEN MATCHED     THEN UPDATE SET target.Name = src.Name
WHEN NOT MATCHED THEN INSERT(CustomerID, Name) VALUES(src.CustomerID, src.Name);
-- Two concurrent sessions can both evaluate NOT MATCHED = TRUE and both try to INSERT
```

✅ **Satisfies:**
```sql
-- HOLDLOCK serializes concurrent MERGE on the same key
MERGE Customers WITH (HOLDLOCK) AS target
USING (VALUES (@ID, @Name)) AS src(CustomerID, Name)
ON target.CustomerID = src.CustomerID
WHEN MATCHED THEN
    UPDATE SET target.Name = src.Name, target.UpdatedAt = GETUTCDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT(CustomerID, Name, CreatedAt)
    VALUES(src.CustomerID, src.Name, GETUTCDATE())
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
-- HOLDLOCK holds a range lock; second concurrent call waits rather than racing
```

---

### Q92. What is the OUTPUT clause and how do you use it to capture inserted IDs and audit updates?

**Answer:** The OUTPUT clause returns data from affected rows as part of the DML statement, using the inserted and deleted virtual tables (same as triggers). For INSERT, OUTPUT inserted.* returns the new rows including IDENTITY-generated values. For UPDATE, OUTPUT deleted.col AS OldValue, inserted.col AS NewValue captures the before and after. For DELETE, OUTPUT deleted.* captures removed rows. The INTO clause can redirect OUTPUT rows to a table or table variable instead of the result set.

❌ **Violates:**
```sql
-- Wrong: running a separate SELECT after INSERT to get new IDs -- race condition risk
INSERT INTO Orders(CustomerID, Amount) VALUES(1, 100);
SELECT @@IDENTITY AS NewID;   -- @@IDENTITY can be affected by triggers; unreliable
```

✅ **Satisfies:**
```sql
-- OUTPUT captures all inserted IDs atomically (no second round-trip)
DECLARE @NewIDs TABLE (OrderID INT, CustomerID INT, Amount DECIMAL(10,2));

INSERT INTO Orders(CustomerID, Amount)
OUTPUT inserted.OrderID, inserted.CustomerID, inserted.Amount INTO @NewIDs
VALUES(1, 100.00), (2, 200.00), (3, 300.00);

SELECT * FROM @NewIDs;   -- returns all three new OrderIDs

-- Audit log from UPDATE using OUTPUT
UPDATE Products
SET Price = Price * 1.10
OUTPUT deleted.ProductID,
       deleted.Price     AS OldPrice,
       inserted.Price    AS NewPrice,
       GETUTCDATE()      AS ChangedAt
INTO PriceAudit(ProductID, OldPrice, NewPrice, ChangedAt)
WHERE CategoryID = 5;
```

---

### Q93. How do you work with JSON in T-SQL using FOR JSON, OPENJSON, JSON_VALUE, and JSON_QUERY?

**Answer:** FOR JSON PATH serializes query results to JSON; FOR JSON AUTO infers the structure from the query shape. JSON_VALUE(json, path) extracts a scalar value from a JSON string (returns NVARCHAR). JSON_QUERY(json, path) extracts a JSON object or array (returns the raw JSON fragment). OPENJSON() parses a JSON array or object into rows and columns — it is the JSON equivalent of a table-valued function for shredding JSON. SQL Server requires a JSON column to be stored as NVARCHAR; there is no native JSON data type.

❌ **Violates:**
```sql
-- Wrong: using string manipulation to parse JSON
DECLARE @json NVARCHAR(500) = N'{"Name":"Alice","Age":30}';
-- Trying to extract value with SUBSTRING/CHARINDEX is fragile and breaks on formatting changes
SELECT SUBSTRING(@json, CHARINDEX('"Name":"', @json) + 8, 5) AS Name;
```

✅ **Satisfies:**
```sql
-- JSON_VALUE: extract scalar
DECLARE @json NVARCHAR(500) = N'{"Name":"Alice","Age":30,"Address":{"City":"NY"}}';
SELECT JSON_VALUE(@json, '$.Name')          AS Name,        -- 'Alice'
       JSON_VALUE(@json, '$.Address.City')  AS City,        -- 'NY'
       JSON_QUERY(@json, '$.Address')       AS AddressObj;  -- {"City":"NY"} (raw JSON)

-- OPENJSON: shred JSON array into rows
DECLARE @orders NVARCHAR(MAX) = N'[{"ID":1,"Amt":100},{"ID":2,"Amt":200}]';
SELECT ID, Amt
FROM OPENJSON(@orders)
WITH (ID INT '$.ID', Amt DECIMAL(10,2) '$.Amt');

-- FOR JSON PATH: serialize rows to JSON
SELECT TOP 3 CustomerID, Name
FROM Customers
FOR JSON PATH, ROOT('Customers');
```

---

### Q94. What is STRING_AGG vs FOR XML PATH for string aggregation, and how does STRING_SPLIT work?

**Answer:** FOR XML PATH('') is the pre-SQL Server 2017 hack for string aggregation: wrapping a subquery in XML and stripping the tags. It is verbose and error-prone with special XML characters. STRING_AGG(col, delimiter) WITHIN GROUP (ORDER BY ...) is the modern, clean replacement available in SQL Server 2017+. STRING_SPLIT(string, delimiter) is the inverse — it splits a delimited string into rows. STRING_SPLIT does not guarantee order in versions before SQL Server 2022 (which adds the ordinal column).

❌ **Violates:**
```sql
-- FOR XML PATH hack: complex, XML-encodes special characters, hard to read
SELECT STUFF((
    SELECT ',' + Name FROM Employees
    WHERE DeptID = 1
    FOR XML PATH('')
), 1, 1, '') AS Names;   -- STUFF removes leading comma; XML PATH generates string
```

✅ **Satisfies:**
```sql
-- STRING_AGG: clean, modern, handles NULL gracefully, supports ORDER BY
SELECT DepartmentID,
       STRING_AGG(Name, ', ') WITHIN GROUP (ORDER BY Name) AS MemberList
FROM Employees
GROUP BY DepartmentID;

-- STRING_SPLIT: split comma-delimited parameter into rows
DECLARE @IDs NVARCHAR(500) = N'1,5,9,14,22';
SELECT value AS ID
FROM STRING_SPLIT(@IDs, ',')
WHERE TRY_CAST(value AS INT) IS NOT NULL;   -- filter non-numeric values defensively

-- Using STRING_SPLIT for IN-list from parameter
SELECT * FROM Products
WHERE ProductID IN (SELECT CAST(value AS INT) FROM STRING_SPLIT(@IDs, ','));
```

---

### Q95. How do you write a PIVOT and a dynamic PIVOT query?

**Answer:** PIVOT rotates distinct values from a column into separate result columns. The static PIVOT requires you to hardcode the column values; a dynamic PIVOT builds the column list at runtime using sp_executesql. The key components are: an aggregate function (SUM, MAX) applied to the value column, FOR the column to pivot, IN the list of values to become column names. QUOTENAME() wraps column names safely in brackets for the dynamic version.

❌ **Violates:**
```sql
-- CASE-based manual pivot: verbose and does not scale when new products are added
SELECT Month,
       SUM(CASE WHEN Product='A' THEN Revenue ELSE 0 END) AS A,
       SUM(CASE WHEN Product='B' THEN Revenue ELSE 0 END) AS B
FROM Sales GROUP BY Month;
-- Must manually add a CASE for every new product
```

✅ **Satisfies:**
```sql
-- Static PIVOT
SELECT *
FROM (SELECT SaleMonth, Product, Revenue FROM MonthlySales) src
PIVOT (SUM(Revenue) FOR Product IN ([A],[B],[C])) pvt;

-- Dynamic PIVOT: column list built at runtime
DECLARE @Cols    NVARCHAR(MAX);
DECLARE @SQL     NVARCHAR(MAX);

SELECT @Cols = STRING_AGG(QUOTENAME(Product), ',')
               WITHIN GROUP (ORDER BY Product)
FROM (SELECT DISTINCT Product FROM MonthlySales) p;

SET @SQL = N'
SELECT *
FROM (SELECT SaleMonth, Product, Revenue FROM MonthlySales) src
PIVOT (SUM(Revenue) FOR Product IN (' + @Cols + N')) pvt
ORDER BY SaleMonth;';

EXEC sp_executesql @SQL;   -- parameterized execution; QUOTENAME prevents injection
```

---

### Q96. What are temporal tables, how do you enable SYSTEM_VERSIONING, and how do you query history?

**Answer:** Temporal tables (SQL Server 2016+) automatically maintain a full history of all row changes. When you add SYSTEM_VERSIONING = ON, SQL Server links the main table to a history table and automatically records the start and end validity period for each row version using system-maintained datetime2 columns. The FOR SYSTEM_TIME AS OF clause lets you query the state of the table at any point in the past. This eliminates the need for manual audit triggers for point-in-time data recovery.

❌ **Violates:**
```sql
-- Manual history tracking: complex trigger, easy to miss columns, hard to query historically
CREATE TRIGGER trg_Audit ON Employees AFTER UPDATE AS
    INSERT INTO EmployeesHistory SELECT *, GETUTCDATE() FROM deleted;
-- Requires maintenance when table schema changes; no standard query syntax
```

✅ **Satisfies:**
```sql
-- Enable temporal table (add period columns + system versioning)
ALTER TABLE Employees
    ADD ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START NOT NULL DEFAULT '2000-01-01',
        ValidTo   DATETIME2 GENERATED ALWAYS AS ROW END   NOT NULL DEFAULT '9999-12-31',
        PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo);

ALTER TABLE Employees SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.EmployeesHistory));

-- Query current state (normal query)
SELECT * FROM Employees WHERE EmployeeID = 42;

-- Query state at a specific point in the past
SELECT * FROM Employees FOR SYSTEM_TIME AS OF '2024-01-01T00:00:00'
WHERE EmployeeID = 42;

-- Query all versions of a row
SELECT * FROM Employees FOR SYSTEM_TIME ALL WHERE EmployeeID = 42 ORDER BY ValidFrom;
```

---

### Q97. How do you solve gaps-and-islands problems using the ROW_NUMBER minus value technique?

**Answer:** The gaps-and-islands problem involves grouping consecutive sequences (dates, integers) into "islands" separated by "gaps". The elegant solution exploits the fact that for consecutive integers or dates, the difference between the value and ROW_NUMBER() is constant within each island. Rows in the same island have the same (value - ROW_NUMBER()) which becomes the group key. A GROUP BY on this key yields island boundaries with MIN() and MAX().

❌ **Violates:**
```sql
-- Self-join approach: complex, requires two scans, hard to follow
SELECT a.LoginDate, MIN(b.LoginDate) AS IslandEnd
FROM UserLogins a
LEFT JOIN UserLogins b ON DATEDIFF(DAY, a.LoginDate, b.LoginDate) = 1
WHERE NOT EXISTS (SELECT 1 FROM UserLogins c
    WHERE DATEDIFF(DAY, c.LoginDate, a.LoginDate) = 1)
GROUP BY a.LoginDate;   -- verbose; two correlated subqueries
```

✅ **Satisfies:**
```sql
-- Gaps and islands for consecutive dates (login streaks)
WITH Numbered AS (
    SELECT LoginDate,
           ROW_NUMBER() OVER (ORDER BY LoginDate) AS rn,
           DATEADD(DAY, -ROW_NUMBER() OVER (ORDER BY LoginDate), LoginDate) AS Grp
    FROM UserLogins
),
Islands AS (
    SELECT MIN(LoginDate) AS StreakStart,
           MAX(LoginDate) AS StreakEnd,
           COUNT(*)       AS StreakLength
    FROM Numbered
    GROUP BY Grp
)
SELECT StreakStart, StreakEnd, StreakLength
FROM Islands
ORDER BY StreakStart;

-- Gaps and islands for consecutive integers
WITH Numbered AS (
    SELECT ProductID, ProductID - ROW_NUMBER() OVER (ORDER BY ProductID) AS Grp
    FROM Products
)
SELECT MIN(ProductID) AS RangeStart, MAX(ProductID) AS RangeEnd
FROM Numbered GROUP BY Grp ORDER BY RangeStart;
```

---

### Q98. Write classic interview queries: Nth highest salary, delete duplicates, employees earning more than their manager, and running total.

**Answer:** These four queries are among the most frequently asked in SQL interviews. Nth highest salary uses DENSE_RANK or a subquery with N-1 DISTINCT salaries. Delete duplicates keeps one row per logical key using ROW_NUMBER(). Employees earning more than their manager uses a self-join comparing the employee's salary to their manager's. Running total uses SUM() with an ordered window frame — all covered earlier in this guide but consolidated here for reference.

❌ **Violates:**
```sql
-- Wrong Nth highest: SELECT MAX(Salary) ... MAX does not account for N > 1
SELECT MAX(Salary) FROM Employees;   -- only first highest; not parameterized for N
```

✅ **Satisfies:**
```sql
-- 1. Nth highest salary (N=3)
SELECT DISTINCT Salary
FROM (SELECT Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS dr FROM Employees) x
WHERE dr = 3;

-- 2. Delete duplicate employees (keep lowest EmployeeID per Name+DeptID)
WITH Dups AS (
    SELECT EmployeeID,
           ROW_NUMBER() OVER (PARTITION BY Name, DepartmentID ORDER BY EmployeeID) AS rn
    FROM Employees
)
DELETE FROM Dups WHERE rn > 1;

-- 3. Employees earning more than their manager
SELECT e.Name AS Employee, e.Salary, m.Name AS Manager, m.Salary AS ManagerSalary
FROM Employees e
JOIN Employees m ON e.ManagerID = m.EmployeeID
WHERE e.Salary > m.Salary;

-- 4. Running total per customer
SELECT CustomerID, OrderDate, Amount,
       SUM(Amount) OVER (PARTITION BY CustomerID ORDER BY OrderDate
                         ROWS UNBOUNDED PRECEDING) AS RunningTotal
FROM Orders ORDER BY CustomerID, OrderDate;
```

---

### Q99. What are EXCEPT and INTERSECT and when are they more appropriate than a JOIN?

**Answer:** EXCEPT returns rows from the first query that do not appear in the second query — equivalent to a set difference. INTERSECT returns rows that appear in both queries — equivalent to a set intersection. Both operators automatically deduplicate results (like DISTINCT) and require matching column counts and compatible types. They compare entire rows, making them more concise than anti-joins or semi-joins when you want to compare entire row sets (e.g., finding schema differences, detecting missing rows between tables).

❌ **Violates:**
```sql
-- LEFT JOIN anti-join for row comparison is verbose when comparing full rows
SELECT a.* FROM TableA a
LEFT JOIN TableB b ON a.Col1=b.Col1 AND a.Col2=b.Col2 AND a.Col3=b.Col3
WHERE b.Col1 IS NULL;   -- must enumerate all columns in ON; error-prone
```

✅ **Satisfies:**
```sql
-- EXCEPT: rows in Production not in Staging (compares all columns automatically)
SELECT ProductID, Name, Price FROM ProductionCatalog
EXCEPT
SELECT ProductID, Name, Price FROM StagingCatalog;  -- missing in staging

-- INTERSECT: rows that exist in both tables (common records)
SELECT CustomerID, Email FROM OldSystem
INTERSECT
SELECT CustomerID, Email FROM NewSystem;

-- Practical: find permissions that exist in RoleA but not RoleB
SELECT Permission FROM RolePermissions WHERE RoleID = 1
EXCEPT
SELECT Permission FROM RolePermissions WHERE RoleID = 2;
```

---

### Q100. How do you write safe dynamic SQL using QUOTENAME(), and how do you build a dynamic WHERE/ORDER BY safely?

**Answer:** QUOTENAME(name, '[') wraps an identifier in square brackets and escapes any embedded brackets, preventing SQL injection through identifier injection. For dynamic ORDER BY, validate the column name against a whitelist of allowed columns and validate the direction against ASC/DESC only. For dynamic WHERE values, always pass them as sp_executesql parameters — never concatenate. Combining these three techniques (QUOTENAME for identifiers, whitelist for structure, parameters for values) covers all dynamic SQL attack surfaces.

❌ **Violates:**
```sql
-- Dynamic SQL with all three injection vectors open
DECLARE @Table  NVARCHAR(100) = N'Users; DROP TABLE Users; --';
DECLARE @Filter NVARCHAR(100) = N"' OR '1'='1";
DECLARE @Sort   NVARCHAR(100) = N'1; DROP TABLE Users; --';
DECLARE @SQL NVARCHAR(MAX) = N'SELECT * FROM ' + @Table
    + N' WHERE Name=''' + @Filter + ''' ORDER BY ' + @Sort;
EXEC(@SQL);   -- all three attacks succeed
```

✅ **Satisfies:**
```sql
-- Fully hardened dynamic SQL
DECLARE @TableName  SYSNAME       = N'Orders';
DECLARE @FilterName NVARCHAR(200) = N'Alice';
DECLARE @SortCol    NVARCHAR(100) = N'Amount';
DECLARE @SortDir    NVARCHAR(4)   = N'DESC';

-- 1. Validate table name against whitelist (or use QUOTENAME for trusted internal sources)
IF @TableName NOT IN (N'Orders', N'Customers', N'Products')
    THROW 50001, 'Invalid table name.', 1;

-- 2. Validate sort column against whitelist
IF @SortCol NOT IN (N'OrderID', N'Amount', N'OrderDate')
    SET @SortCol = N'OrderID';

-- 3. Validate sort direction
IF @SortDir NOT IN (N'ASC', N'DESC')
    SET @SortDir = N'ASC';

-- Build query: QUOTENAME for identifiers, @p_Name as parameter for value
DECLARE @SQL NVARCHAR(MAX) =
    N'SELECT OrderID, CustomerID, Amount FROM ' + QUOTENAME(@TableName)
    + N' WHERE CustomerName = @p_Name'
    + N' ORDER BY ' + QUOTENAME(@SortCol) + N' ' + @SortDir + N';';

EXEC sp_executesql
    @SQL,
    N'@p_Name NVARCHAR(200)',
    @p_Name = @FilterName;   -- value bound as parameter; never interpreted as SQL
```

---
