# Relational Modeling, Normalization, Constraints, and Ownership — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

[Read the topic guide](README.md)

## 1. Relational Modeling, Normalization, Constraints, and Ownership

### Concept map

- A table models one kind of fact at one declared grain.
- A primary/candidate key identifies one fact; a foreign key preserves references.
- `NOT NULL`, `CHECK`, `UNIQUE`, and foreign keys protect invariants for every writer, not only one API.
- Normalization removes update anomalies; deliberate denormalization duplicates data only with an owner and repair path.
- Natural keys express domain identity; surrogate keys simplify references but do not replace domain uniqueness.
- Temporal/audit/history requirements should be designed, not inferred from `UpdatedAt`.

### Wrong/before design

```sql
CREATE TABLE Orders
(
    OrderID        int IDENTITY PRIMARY KEY,
    CustomerName   nvarchar(200),
    CustomerEmail  nvarchar(320),
    ProductIDsCsv  varchar(max),
    QuantitiesCsv  varchar(max),
    Total          decimal(18,2),
    Status         varchar(30)
);
```

One row mixes order, customer, and repeated line facts. CSV fields cannot enforce product references or quantity constraints. Customer changes require inconsistent mass updates, and `Total`/`Status` accept impossible values.

### Corrected/after design

```sql
CREATE TABLE Customers
(
    CustomerID bigint IDENTITY CONSTRAINT PK_Customers PRIMARY KEY,
    Email nvarchar(320) NOT NULL,
    DisplayName nvarchar(200) NOT NULL,
    CONSTRAINT UQ_Customers_Email UNIQUE (Email)
);

CREATE TABLE Products
(
    ProductID bigint IDENTITY CONSTRAINT PK_Products PRIMARY KEY,
    SKU nvarchar(64) NOT NULL,
    DisplayName nvarchar(200) NOT NULL,
    IsActive bit NOT NULL CONSTRAINT DF_Products_IsActive DEFAULT (1),
    CONSTRAINT UQ_Products_SKU UNIQUE (SKU)
);

CREATE TABLE Orders
(
    OrderID bigint IDENTITY CONSTRAINT PK_Orders PRIMARY KEY,
    CustomerID bigint NOT NULL,
    Status varchar(20) NOT NULL,
    Total decimal(18,2) NOT NULL,
    CreatedAt datetime2(3) NOT NULL CONSTRAINT DF_Orders_CreatedAt DEFAULT sysutcdatetime(),
    RowVersion rowversion NOT NULL,
    CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    CONSTRAINT CK_Orders_Status CHECK (Status IN ('Pending','Paid','Cancelled','Shipped')),
    CONSTRAINT CK_Orders_Total CHECK (Total >= 0)
);

CREATE TABLE OrderLines
(
    OrderID bigint NOT NULL,
    LineNumber smallint NOT NULL,
    ProductID bigint NOT NULL,
    Quantity int NOT NULL,
    UnitPrice decimal(18,2) NOT NULL,
    CONSTRAINT PK_OrderLines PRIMARY KEY (OrderID, LineNumber),
    CONSTRAINT FK_OrderLines_Orders FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    CONSTRAINT FK_OrderLines_Products FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    CONSTRAINT CK_OrderLines_Quantity CHECK (Quantity > 0),
    CONSTRAINT CK_OrderLines_UnitPrice CHECK (UnitPrice >= 0)
);
```

`UnitPrice` is an intentional historical snapshot owned by the order line; it need not follow a later catalogue price. `Orders.Total` is also a financial snapshot used by later examples. The transaction that finalizes pricing must own how line amounts, discounts, tax, shipping, and rounding produce it, and reconciliation should detect drift rather than assuming it always equals a simple line sum.

### Practice questions

1. Why is a surrogate `CustomerID` insufficient to prevent two accounts with the same email when email is the business identity?
2. An address appears in `Customers`, `Orders`, and `Shipments`. Is that always bad denormalization?
3. When should deletion be restricted, cascaded, soft-deleted, or anonymized?
4. Why is an application-only enum validation weaker than a `CHECK` constraint?
5. What is the grain of an inventory-balance table, and which key follows from it?

### Detailed answer key

1. Surrogates guarantee only row identity. Add a domain uniqueness constraint on a normalized email value if the domain guarantees uniqueness; otherwise model identity separately. Decide collation/case, normalization, reassignment, and deleted-account reuse explicitly.
2. Not always. Customer address is current profile data; order billing/shipping address may be an immutable commercial snapshot; shipment address is the operational destination. Duplication is valid when semantics and ownership differ. Reusing one mutable address row could rewrite history.
3. Restrict when dependents make deletion invalid; cascade only when dependents have no independent lifecycle; soft-delete when operational recovery/query semantics justify it; anonymize or purge according to retention/privacy obligations. Every choice needs indexes, query filters, restore behavior, and tests.
4. Other applications, scripts, imports, and future code can bypass the API. A database constraint is the final shared invariant. Application validation still improves messages and avoids needless round trips.
5. First declare whether one row means `(Warehouse, Product)`, `(Warehouse, Bin, Product)`, or `(Warehouse, Product, Lot)`. The candidate key contains exactly those dimensions. A vague `InventoryID` does not prevent duplicate balances at the intended grain.

### Production and failure checks

- Load representative duplicates and invalid boundaries to prove constraints fail.
- Document every duplicated field's source, refresh rule, and reconciliation path.
- Index foreign keys used for joins/deletes to avoid large scans and blocking.
- Plan zero-downtime constraint introduction: find/repair invalid rows before trusting it.
- Treat migrations as deployments with forward/backward compatibility and rollback strategy.

### Build task

Model a subscription product with customers, plans, plan versions, subscriptions, invoices, payments, and refunds. Write the grain and invariant for every table before DDL. Add five deliberately invalid inserts and prove the database rejects them.

---
