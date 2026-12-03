# SQL Server Migrations

> **Training checkpoint:** Rehearse a schema change with old and new application versions and show how you stop or recover from a failed rollout. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

### Q: How do you handle database migrations in a production environment?

**Answer:**

Migrations in production require discipline: they must be versioned, reviewed like code, tested against realistic data volumes, and executed through a controlled deployment pipeline — not by running `dotnet ef database update` directly against production.

**Key principles:**

| Principle | Practice |
|-----------|---------|
| Versioned | Each migration is a numbered, immutable file in source control |
| Reviewed | Migration SQL reviewed in PR alongside code changes |
| Tested | Applied to a staging database with production-scale data before prod |
| Pipeline-executed | CI/CD applies migrations, not manual developer commands |
| Reversible | Always have a tested rollback (down migration or backfill plan) |

**Zero-downtime migrations — expand-and-contract pattern:**

For large tables under live traffic, never add a non-nullable column in one step. Use three phases:

```mermaid
flowchart LR
    A["Phase 1: EXPAND\nAdd column as nullable\n(no default, no table lock)"] -->
    B["Phase 2: BACKFILL\nBatch-update existing rows\nin off-peak windows"] -->
    C["Phase 3: CONTRACT\nSet NOT NULL + default\napplication no longer writes NULL"]
```

❌ **Bad — single-step non-nullable column on large table:**
```sql
-- Acquires a schema modification lock on a 50-million-row table
-- Online traffic blocked for the duration of the ALTER
ALTER TABLE Orders ADD ProcessedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE();
-- Can lock the table for minutes on large tables
```

✅ **Good — expand-and-contract, zero downtime:**
```sql
-- Phase 1: Add nullable (instant schema change, no row updates)
ALTER TABLE Orders ADD ProcessedAt DATETIME2 NULL;

-- Phase 2: Backfill in batches during off-peak (no lock escalation)
DECLARE @BatchSize INT = 10000;
WHILE 1 = 1
BEGIN
    UPDATE TOP (@BatchSize) Orders
    SET ProcessedAt = CreatedAt
    WHERE ProcessedAt IS NULL;

    IF @@ROWCOUNT < @BatchSize BREAK;
    WAITFOR DELAY '00:00:01'; -- small pause to reduce I/O pressure
END;

-- Phase 3: Apply constraint after backfill completes
ALTER TABLE Orders ALTER COLUMN ProcessedAt DATETIME2 NOT NULL;
ALTER TABLE Orders ADD DEFAULT GETUTCDATE() FOR ProcessedAt;
```

> **Why this matters:** Migration mistakes under live traffic can lock tables, cause outages, or leave data inconsistent. Every production incident involving a migration usually traces back to skipping the expand-and-contract pattern.

**💡 Production Example:**
Adding a non-nullable column to a table with 50 million rows used expand-and-contract: first added as nullable, backfilled in batches of 10,000 rows during off-peak hours, then set the default and made it non-nullable only after all rows were populated. Zero downtime, no lock escalation, and the entire operation ran over two deployment cycles rather than one.

---

### Q: Walk me through a safe rollback plan when a migration causes unexpected load.

**Answer:**

Having a rollback plan before applying a migration is non-negotiable. The plan must be tested before the deployment window — not improvised during an incident.

**Rollback decision tree:**

```mermaid
flowchart TD
    A[Migration applied to production] --> B{Unexpected\nload or errors?}
    B -->|No| C[Monitor for 15 min\nClose incident]
    B -->|Yes| D{Is a forward-fix\nfaster and safer?}
    D -->|Yes| E[Apply forward-fix migration\nAnnounce ETA to stakeholders]
    D -->|No| F{Is down migration\npre-tested and ready?}
    F -->|Yes| G[Apply down migration\nVerify data integrity]
    F -->|No| H[Scale up or throttle traffic\nPrep rollback now under pressure]
    G --> I[Confirm load normalised]
    H --> G
```

**Preparation checklist before any production migration:**

| Step | Action |
|------|--------|
| Pre-test down script | Apply down migration on staging copy of prod data |
| Backup | Take a verified backup or snapshot before applying |
| Traffic control | Identify how to reduce traffic (feature flags, rate limits) |
| Monitoring alerts | Set query duration and error rate alerts for the migration window |
| Time limit | Define a rollback trigger: "if error rate > X% after Y minutes, rollback" |

❌ **Bad — no rollback plan, improvised under pressure:**
```sql
-- Migration applied to prod causes lock contention
-- No down migration was written or tested
-- Team improvises a manual rollback under incident pressure
-- High risk of data loss or leaving DB in inconsistent state
```

✅ **Good — pre-tested down migration and controlled rollback:**
```sql
-- Up migration: add index to large table
CREATE INDEX IX_Orders_CustomerId_Status
ON Orders (CustomerId, Status)
INCLUDE (TotalAmount, CreatedAt);

-- Down migration: pre-written and tested on staging BEFORE prod deployment
DROP INDEX IF EXISTS IX_Orders_CustomerId_Status ON Orders;
```

> **Why this matters:** A failed migration rollback during an incident can escalate a bad situation into a full outage. Teams that skip pre-testing the down migration often discover it fails on production data for reasons not present in staging.

**💡 Production Example:**
A migration adding an index to a 100-million-row Orders table caused lock contention that spiked response times 10x during the deployment window. The on-call engineer ran the pre-tested down migration (`DROP INDEX`), which completed in milliseconds and immediately restored normal latency. The migration was re-applied the following week using `CREATE INDEX ... WITH (ONLINE = ON)` during a maintenance window, which allowed reads and writes to continue while the index was built.

---
