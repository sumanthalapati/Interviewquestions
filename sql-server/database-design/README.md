# Database Design & Normalization

> **Training checkpoint:** Model an entity with constraints and explain which invariants belong in the database. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Practice this topic](practice.md)

## 9. Database Design & Normalization

> 📚 Reference: https://learn.microsoft.com/en-us/sql/relational-databases/tables/table-design-guidelines
> 📚 Medium: https://medium.com/learning-sql/database-normalization-1nf-2nf-3nf-with-sql-examples-9c0d1e2f3a4b

---

### Q81. What are 1NF, 2NF, and 3NF, and can you show violation examples and fixes?

**Answer:** First Normal Form (1NF) requires atomic values — no repeating groups or multi-valued columns. Second Normal Form (2NF) requires 1NF plus every non-key column must depend on the entire composite primary key, not just part of it. Third Normal Form (3NF) requires 2NF plus no transitive dependencies — non-key columns must not depend on other non-key columns. Violations introduce update anomalies: changing data in one place does not update all copies.

❌ **Violates:**
```sql
-- 1NF violation: multiple phone numbers in one column
CREATE TABLE Contacts (ContactID INT, Name VARCHAR(100), Phones VARCHAR(200));
-- Phones = '555-1234, 555-5678' -- not atomic; cannot query individual phones

-- 2NF violation: OrderDate depends only on OrderID, not on (OrderID, ProductID)
CREATE TABLE OrderItems (OrderID INT, ProductID INT, OrderDate DATE, Quantity INT,
    PRIMARY KEY (OrderID, ProductID));
-- OrderDate is a partial dependency on OrderID alone
```

✅ **Satisfies:**
```sql
-- 1NF fix: separate table for phone numbers
CREATE TABLE ContactPhones (ContactID INT, PhoneType VARCHAR(20), Phone VARCHAR(20),
    PRIMARY KEY (ContactID, PhoneType));

-- 2NF fix: move OrderDate to Orders table where it belongs
CREATE TABLE Orders     (OrderID INT PRIMARY KEY, OrderDate DATE, CustomerID INT);
CREATE TABLE OrderItems (OrderID INT, ProductID INT, Quantity INT,
    PRIMARY KEY (OrderID, ProductID));

-- 3NF fix: remove transitive dependency (ZipCode -> City, State)
-- Before (violation): CREATE TABLE Employees(EmpID INT, ZipCode CHAR(5), City VARCHAR(50), State CHAR(2))
CREATE TABLE ZipCodes  (ZipCode CHAR(5) PRIMARY KEY, City VARCHAR(50), State CHAR(2));
CREATE TABLE Employees (EmpID INT PRIMARY KEY, ZipCode CHAR(5) REFERENCES ZipCodes(ZipCode));
```

---

### How do you identify and eliminate data redundancy through normalization?

**Answer:**
Data redundancy — storing the same fact in multiple rows or columns — causes three types of anomalies:
- **Update anomaly**: change data in one row but forget others → inconsistency
- **Insert anomaly**: can't add a fact without unrelated required data
- **Delete anomaly**: deleting a row accidentally loses an unrelated fact

The fix is normalization: decompose the table until each fact is stored exactly once. Follow these steps:

```sql
-- ❌ BEFORE — unnormalized Orders table (all facts crammed together)
-- OrderID | CustomerName | CustomerEmail    | ProductName | Category    | Qty | Price
-- 1       | Alice        | alice@email.com  | Laptop      | Electronics | 1   | 1200
-- 1       | Alice        | alice@email.com  | Mouse       | Electronics | 2   | 25
-- 2       | Bob          | bob@email.com    | Desk        | Furniture   | 1   | 350

-- Problems:
--   Update anomaly: Alice changes email → must update EVERY row for Alice
--   Insert anomaly: can't add a Product without an Order
--   Delete anomaly: delete order 2 → lose Bob's contact info entirely
```

**Step 1 — 1NF: Atomic values, no repeating groups**
```sql
-- Each cell holds a single value; each row is uniquely identifiable (PK exists)
-- The table above already satisfies 1NF (no multi-valued cells)
```

**Step 2 — 2NF: Remove partial dependencies (non-key col depends on PART of composite PK)**
```sql
-- PK is (OrderID, ProductName) — a composite key
-- CustomerName depends ONLY on OrderID (not on ProductName) → partial dependency

-- ✅ Split: extract customer info to its own table
CREATE TABLE Customers (
    CustomerID   INT          PRIMARY KEY IDENTITY,
    Name         VARCHAR(100) NOT NULL,
    Email        VARCHAR(200) NOT NULL UNIQUE
);

CREATE TABLE Orders (
    OrderID    INT PRIMARY KEY IDENTITY,
    CustomerID INT NOT NULL REFERENCES Customers(CustomerID)
);

CREATE TABLE OrderItems (
    OrderID   INT NOT NULL REFERENCES Orders(OrderID),
    ProductID INT NOT NULL REFERENCES Products(ProductID),
    Qty       INT NOT NULL,
    PRIMARY KEY (OrderID, ProductID)
);
```

**Step 3 — 3NF: Remove transitive dependencies (non-key → non-key)**
```sql
-- Category depends on ProductName, not on OrderID — transitive dependency
-- ProductName → Category (non-key → non-key)

-- ✅ Split: extract product and category into own tables
CREATE TABLE Categories (
    CategoryID   INT          PRIMARY KEY IDENTITY,
    CategoryName VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Products (
    ProductID  INT            PRIMARY KEY IDENTITY,
    Name       VARCHAR(200)   NOT NULL,
    Price      DECIMAL(10,2)  NOT NULL,
    CategoryID INT            NOT NULL REFERENCES Categories(CategoryID)
);
-- Now each fact lives exactly once — no redundancy
```

**Result:** Normalized schema eliminates all three anomalies:
- Change Alice's email → update one row in `Customers`
- Insert a Product independently of Orders
- Delete an Order without losing Customer or Product data

**When to denormalize:** OLAP/reporting workloads prefer wider denormalized tables to avoid expensive joins. Use indexed views or separate reporting tables rather than denormalizing your OLTP schema.

---

### Q82. What is the difference between surrogate keys and natural keys, and when do you use IDENTITY, SEQUENCE, or NEWSEQUENTIALID()?

**Answer:** A natural key is a real-world attribute (e.g., Email, SSN) used as the primary key; it has business meaning but can change, be duplicated across systems, or be too wide for foreign key joins. A surrogate key is a system-generated meaningless integer (INT IDENTITY or BIGINT) that never changes and is compact for joins. SEQUENCE is a database object that generates values independently of a table — useful for cross-table sequences or when you need the next value before inserting. NEWSEQUENTIALID() generates GUIDs in sequential order, reducing index fragmentation compared to NEWID() (which is random).

❌ **Violates:**
```sql
-- Natural key with email as PK: email can change; VARCHAR(255) PK is wide for FK joins
CREATE TABLE Users (
    Email   VARCHAR(255) PRIMARY KEY,  -- changes if user changes email; expensive FK
    Name    VARCHAR(100)
);
```

✅ **Satisfies:**
```sql
-- Surrogate INT IDENTITY primary key; Email as unique constraint
CREATE TABLE Users (
    UserID   INT           NOT NULL IDENTITY(1,1) PRIMARY KEY,  -- surrogate
    Email    VARCHAR(255)  NOT NULL UNIQUE,                      -- natural key as unique constraint
    Name     VARCHAR(100)  NOT NULL
);

-- SEQUENCE: cross-table order number
CREATE SEQUENCE dbo.OrderNumberSeq START WITH 1000 INCREMENT BY 1;
INSERT INTO Orders(OrderNumber) VALUES(NEXT VALUE FOR dbo.OrderNumberSeq);

-- NEWSEQUENTIALID for GUID PK (sequential, reduces fragmentation)
CREATE TABLE Documents (
    DocID    UNIQUEIDENTIFIER NOT NULL DEFAULT NEWSEQUENTIALID() PRIMARY KEY,
    Title    NVARCHAR(200)    NOT NULL
);
```

---

### Q83. How should foreign keys be defined, what are CASCADE options, and why index the FK column on the child table?

**Answer:** A foreign key (FK) constraint enforces referential integrity — child rows cannot reference non-existent parent rows. CASCADE DELETE/UPDATE propagates changes automatically; RESTRICT/NO ACTION (the default) prevents the parent change if children exist; SET NULL sets the FK column to NULL when the parent is deleted. SQL Server does not automatically create an index on FK columns in child tables, but without that index, every DELETE or UPDATE on the parent row must scan the entire child table to check for dependent rows, causing massive blocking.

❌ **Violates:**
```sql
-- FK defined but no index on child table column
CREATE TABLE Orders (
    OrderID    INT PRIMARY KEY,
    CustomerID INT REFERENCES Customers(CustomerID)   -- FK exists
    -- No index on CustomerID: DELETE FROM Customers causes full scan of Orders
);
```

✅ **Satisfies:**
```sql
CREATE TABLE Orders (
    OrderID    INT NOT NULL PRIMARY KEY IDENTITY,
    CustomerID INT NOT NULL,
    OrderDate  DATE NOT NULL,
    Amount     DECIMAL(10,2) NOT NULL,

    CONSTRAINT FK_Orders_Customers
        FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE NO ACTION    -- prevent orphan cascade; handle in application
        ON UPDATE CASCADE      -- if CustomerID changes, propagate to Orders
);

-- Critical: index on FK column to avoid full scan on parent DELETE/UPDATE
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID ON Orders(CustomerID);
```

---

### Q84. When do you normalize vs denormalize, and how does it differ for OLTP vs OLAP?

**Answer:** Normalization (3NF+) minimizes data redundancy and update anomalies — ideal for OLTP systems with many small reads and writes. Denormalization deliberately introduces redundancy (pre-joined columns, pre-aggregated values) to reduce JOIN complexity and improve read performance — ideal for OLAP/reporting systems that perform large analytical scans. A star schema is a common denormalized OLAP structure with a central fact table surrounded by dimension tables. In modern systems, a normalized OLTP database feeds data into a denormalized data warehouse or columnstore via ETL.

**Database Normalization Steps (1NF → BCNF):**

```mermaid
flowchart TD
    RAW["Unnormalized Table\n(repeating groups, multi-valued cells)"]
    RAW --> NF1["1NF — First Normal Form\n• Atomic values only\n• No repeating column groups\n• Each row uniquely identifiable"]
    NF1 --> NF2["2NF — Second Normal Form\n• Must be in 1NF\n• No partial dependencies\n  (non-key col depends on FULL PK)"]
    NF2 --> NF3["3NF — Third Normal Form\n• Must be in 2NF\n• No transitive dependencies\n  (non-key col depends only on PK)"]
    NF3 --> BCNF["BCNF — Boyce-Codd Normal Form\n• Must be in 3NF\n• Every determinant is a candidate key\n  (stricter than 3NF)"]

    NF1 -->|"Fixes"| FIX1["✅ Eliminates multi-valued cells"]
    NF2 -->|"Fixes"| FIX2["✅ Removes partial key deps"]
    NF3 -->|"Fixes"| FIX3["✅ Removes transitive deps"]
    BCNF -->|"Fixes"| FIX4["✅ Handles overlapping candidates"]

    style RAW fill:#b71c1c,color:#fff
    style NF1 fill:#e65100,color:#fff
    style NF2 fill:#f57f17,color:#000
    style NF3 fill:#558b2f,color:#fff
    style BCNF fill:#1565c0,color:#fff
```

❌ **Violates:**
```sql
-- Denormalized OLTP table: CustomerName stored in every order row
CREATE TABLE Orders (
    OrderID      INT PRIMARY KEY,
    CustomerID   INT,
    CustomerName VARCHAR(100),  -- duplicated; if customer renames, all orders are stale
    Amount       DECIMAL(10,2)
);
```

✅ **Satisfies:**
```sql
-- OLTP: normalized (name stored once in Customers, FK from Orders)
CREATE TABLE Customers (CustomerID INT PRIMARY KEY, Name VARCHAR(100));
CREATE TABLE Orders (OrderID INT PRIMARY KEY, CustomerID INT REFERENCES Customers, Amount DECIMAL(10,2));

-- OLAP/Reporting: denormalized star schema fact table (snapshot of name at order time)
CREATE TABLE FactOrders (
    OrderKey      INT PRIMARY KEY,
    CustomerKey   INT,
    CustomerName  VARCHAR(100),  -- snapshot at time of order; intentional denormalization
    OrderDate     DATE,
    Amount        DECIMAL(10,2)
);
```

---

### Q85. How do you model a many-to-many relationship and add attributes to the junction table?

**Answer:** A many-to-many relationship (e.g., Students and Courses) is resolved with a junction table that holds foreign keys to both parent tables. The junction table's primary key can be the composite of both FK columns, or a surrogate key with unique constraint on the composite. When the relationship itself has attributes (e.g., EnrollmentDate, Grade), those extra columns live on the junction table. The junction table becomes an entity in its own right when it has such attributes.

❌ **Violates:**
```sql
-- Anti-pattern: storing related IDs as comma-separated values in one column
CREATE TABLE Students (StudentID INT PRIMARY KEY, CourseIDs VARCHAR(500));
-- CourseIDs = '1,3,7' -- violates 1NF; cannot JOIN or enforce FK
```

✅ **Satisfies:**
```sql
-- Correct many-to-many with junction table that has its own attributes
CREATE TABLE Students (
    StudentID INT NOT NULL PRIMARY KEY IDENTITY,
    Name      NVARCHAR(100) NOT NULL
);

CREATE TABLE Courses (
    CourseID  INT NOT NULL PRIMARY KEY IDENTITY,
    Title     NVARCHAR(200) NOT NULL
);

-- Junction table: relationship + attributes
CREATE TABLE Enrollments (
    StudentID      INT  NOT NULL REFERENCES Students(StudentID),
    CourseID       INT  NOT NULL REFERENCES Courses(CourseID),
    EnrolledDate   DATE NOT NULL DEFAULT GETUTCDATE(),
    Grade          CHAR(2) NULL,
    CONSTRAINT PK_Enrollments PRIMARY KEY (StudentID, CourseID)
);
CREATE INDEX IX_Enrollments_CourseID ON Enrollments(CourseID);
```

---

### Q86. How do you implement soft delete with a filtered index and a view?

**Answer:** Soft delete marks records as logically deleted (IsDeleted = 1) rather than physically removing them, preserving audit history. A filtered index on IsDeleted = 0 makes queries against active records fast without indexing the "deleted" rows. A view that filters WHERE IsDeleted = 0 provides a clean interface for application queries, hiding deleted rows automatically. The combination of filtered index + view means active-record queries are efficient and developers do not need to add WHERE IsDeleted = 0 to every query.

❌ **Violates:**
```sql
-- Hard delete: unrecoverable; breaks FK references; no audit trail
DELETE FROM Customers WHERE CustomerID = 42;
-- Referencing tables may have orphaned rows; history is lost
```

✅ **Satisfies:**
```sql
-- Soft delete: flag the row
ALTER TABLE Customers ADD IsDeleted BIT NOT NULL DEFAULT 0,
                          DeletedAt DATETIME2 NULL,
                          DeletedBy NVARCHAR(100) NULL;

-- Filtered index: only indexes active records (small, fast)
CREATE NONCLUSTERED INDEX IX_Customers_Active
    ON Customers(CustomerID)
    INCLUDE (Name, Email)
    WHERE IsDeleted = 0;

-- View: hides deleted rows for all normal queries
CREATE OR ALTER VIEW vw_ActiveCustomers AS
    SELECT CustomerID, Name, Email, CreatedAt
    FROM Customers
    WHERE IsDeleted = 0;
GO

-- Soft delete procedure
CREATE PROCEDURE usp_DeleteCustomer @CustomerID INT AS
BEGIN
    UPDATE Customers
    SET IsDeleted = 1, DeletedAt = GETUTCDATE(), DeletedBy = SUSER_NAME()
    WHERE CustomerID = @CustomerID;
END;
```

---

### Q87. How do you add audit columns and ensure they are always populated correctly?

**Answer:** Audit columns (CreatedAt, CreatedBy, UpdatedAt, UpdatedBy) track when and by whom rows were created and modified. Always use GETUTCDATE() rather than GETDATE() for timestamps — UTC avoids daylight saving time ambiguity. Set DEFAULT constraints on CreatedAt and CreatedBy so they are populated automatically on INSERT without requiring application code. UpdatedAt should be maintained by an AFTER UPDATE trigger or application logic. CreatedAt should be non-updatable (enforced by trigger or convention).

❌ **Violates:**
```sql
-- Wrong: relying on application code to set audit columns; easily missed
INSERT INTO Products(Name, Price) VALUES('Widget', 9.99);
-- Application may forget to set CreatedAt; column is NULL; audit trail broken
```

✅ **Satisfies:**
```sql
-- Audit columns with defaults
CREATE TABLE Products (
    ProductID  INT           NOT NULL PRIMARY KEY IDENTITY,
    Name       NVARCHAR(200) NOT NULL,
    Price      DECIMAL(10,2) NOT NULL,
    CreatedAt  DATETIME2     NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy  NVARCHAR(100) NOT NULL DEFAULT SUSER_NAME(),
    UpdatedAt  DATETIME2     NOT NULL DEFAULT GETUTCDATE(),
    UpdatedBy  NVARCHAR(100) NOT NULL DEFAULT SUSER_NAME()
);

-- Trigger to auto-update UpdatedAt on every UPDATE
CREATE OR ALTER TRIGGER trg_Products_UpdateAudit ON Products AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    UPDATE p SET UpdatedAt = GETUTCDATE(), UpdatedBy = SUSER_NAME()
    FROM Products p JOIN inserted i ON p.ProductID = i.ProductID;
END;
```

---

### Q88. What happens when you delete a parent row without an index on the FK column in the child table?

**Answer:** When you DELETE a parent row, SQL Server must verify no child rows reference it (if ON DELETE NO ACTION). Without an index on the FK column in the child table, this verification requires a full table scan of the child table, holding a shared lock on the entire table for the duration. On large child tables this can take seconds and block all concurrent reads and writes. In systems with CASCADE DELETE, the lack of index means the engine cannot efficiently find the child rows to delete them either — a full scan is performed for each parent deletion.

❌ **Violates:**
```sql
-- Missing index on FK column in child table
CREATE TABLE OrderItems (
    ItemID     INT PRIMARY KEY,
    OrderID    INT REFERENCES Orders(OrderID),  -- FK but no index on OrderID
    ProductID  INT,
    Quantity   INT
);
-- DELETE FROM Orders WHERE OrderID=1 causes full scan of OrderItems to check/cascade
```

✅ **Satisfies:**
```sql
CREATE TABLE OrderItems (
    ItemID     INT NOT NULL PRIMARY KEY IDENTITY,
    OrderID    INT NOT NULL REFERENCES Orders(OrderID) ON DELETE CASCADE,
    ProductID  INT NOT NULL REFERENCES Products(ProductID),
    Quantity   INT NOT NULL CHECK(Quantity > 0)
);

-- Index on FK column: CASCADE DELETE now uses index seek, not full scan
CREATE NONCLUSTERED INDEX IX_OrderItems_OrderID   ON OrderItems(OrderID);
CREATE NONCLUSTERED INDEX IX_OrderItems_ProductID ON OrderItems(ProductID);
```

---

### Q89. What is table partitioning and how do partition switching work for bulk loads?

**Answer:** Table partitioning horizontally divides a large table across multiple filegroups based on a partition function and scheme. A partition function defines the range boundaries; a partition scheme maps ranges to filegroups. Partition switching instantaneously moves an entire partition by updating metadata only — no data is copied. This enables fast bulk loading: load new data into a staging table on the same filegroup, build all indexes, then switch it into the target partition in milliseconds. Partition elimination allows queries with partition key predicates to scan only relevant partitions.

❌ **Violates:**
```sql
-- Without partitioning: loading a year of data requires a long INSERT that locks the table
INSERT INTO SalesHistory SELECT * FROM SalesStaging;   -- blocks all queries for minutes
```

✅ **Satisfies:**
```sql
-- Create partition function (monthly boundaries for 2024)
CREATE PARTITION FUNCTION pf_Monthly(DATE)
AS RANGE RIGHT FOR VALUES ('2024-02-01','2024-03-01','2024-04-01','2024-05-01');

-- Create partition scheme
CREATE PARTITION SCHEME ps_Monthly
AS PARTITION pf_Monthly ALL TO ([PRIMARY]);

-- Partitioned table
CREATE TABLE SalesHistory (
    SaleID   INT  NOT NULL,
    SaleDate DATE NOT NULL,
    Amount   DECIMAL(10,2),
    CONSTRAINT PK_SalesHistory PRIMARY KEY (SaleID, SaleDate)
) ON ps_Monthly(SaleDate);

-- Instant partition switch (metadata-only operation)
-- Prerequisite: SalesStaging has same structure and indexes, on same filegroup
ALTER TABLE SalesStaging SWITCH TO SalesHistory PARTITION 3;
```

---

### Q90. What is a columnstore index and when should you use it?

**Answer:** A columnstore index stores data column-by-column rather than row-by-row, enabling dramatic compression (5-10x) and batch-mode processing for analytical queries that scan many rows but touch few columns. SQL Server 2019+ supports updatable clustered columnstore indexes and batch mode on rowstore tables. Non-clustered columnstore indexes can be added to OLTP tables to accelerate analytical queries without replacing the clustered rowstore index. They are best for: large aggregation queries, star schema joins, time-series analytics, and data warehousing workloads.

❌ **Violates:**
```sql
-- Using a columnstore index for OLTP single-row lookups (wrong workload)
CREATE CLUSTERED COLUMNSTORE INDEX CCI_Orders ON Orders;
-- Point lookups (WHERE OrderID = 42) are slower on columnstore; OLTP needs rowstore
```

✅ **Satisfies:**
```sql
-- Non-clustered columnstore on OLTP table for mixed workload (SQL Server 2014+)
-- Keeps rowstore clustered index for OLTP; adds columnstore for analytical queries
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Orders_Analytics
    ON Orders (CustomerID, OrderDate, Amount, Region);
-- OLTP queries still use clustered rowstore; analytical scans use columnstore

-- Pure OLAP / data warehouse: clustered columnstore is best
CREATE TABLE FactSales (
    SaleID     INT,
    ProductKey INT,
    DateKey    INT,
    Quantity   INT,
    Revenue    DECIMAL(18,2)
);
CREATE CLUSTERED COLUMNSTORE INDEX CCI_FactSales ON FactSales;
-- Enables batch mode; compression; fast aggregation over billions of rows
```

---

### Q: How do you decide when to denormalize data for read performance, and how do you keep it correct?

**Answer:**

Denormalization is a deliberate trade-off: you accept write complexity and consistency risk in exchange for read performance. The decision should always follow measurement, not instinct.

**Decision framework:**

```mermaid
flowchart TD
    A[Identify read bottleneck via profiling] --> B{Is the bottleneck\na JOIN?}
    B -->|No| C[Optimize indexes first]
    B -->|Yes| D{Is the JOIN on\nhot read path?}
    D -->|No| E[Keep normalized]
    D -->|Yes| F{Can an index\nor covering query fix it?}
    F -->|Yes| G[Add covering index]
    F -->|No| H[Denormalize with\nconsistency strategy]
    H --> I{How often\ndoes source change?}
    I -->|Rarely| J[Sync via scheduled job\nor background event handler]
    I -->|Frequently| K[Sync in same transaction\nor via domain events]
```

❌ **Bad — denormalize without consistency strategy:**
```sql
-- CategoryName copied onto Products, but never updated when Category changes
CREATE TABLE Products (
    Id           INT PRIMARY KEY,
    Name         NVARCHAR(200),
    CategoryId   INT REFERENCES Categories(Id),
    CategoryName NVARCHAR(100)  -- stale after category rename
);
-- After UPDATE Categories SET Name = 'Electronics' WHERE Id = 5:
-- Products.CategoryName still shows the old name → silent data inconsistency
```

✅ **Good — denormalize with explicit sync strategy:**
```sql
CREATE TABLE Products (
    Id           INT PRIMARY KEY,
    Name         NVARCHAR(200),
    CategoryId   INT REFERENCES Categories(Id),
    CategoryName NVARCHAR(100)  -- denormalized for read performance
);

-- Keep in sync via an AFTER UPDATE trigger on Categories:
CREATE TRIGGER trg_Categories_SyncProducts
ON Categories
AFTER UPDATE
AS
BEGIN
    IF UPDATE(Name)
    BEGIN
        UPDATE p
        SET    p.CategoryName = i.Name
        FROM   Products p
        JOIN   inserted i ON i.Id = p.CategoryId;
    END
END;
```

> **Why this matters:** Premature denormalization creates hidden consistency bugs that are only discovered in production. Avoiding it entirely limits read performance for high-throughput read paths.

**💡 Production Example:**
A product listing API fetching category names required a JOIN across three tables for every request, and at peak load this added 40ms per request. `CategoryName` was denormalized onto the product read model and updated via a background event handler that fired whenever a category was renamed. The event handler updated all affected products asynchronously within seconds. Read latency dropped 60% and category renames — rare events — were handled transparently.

---
