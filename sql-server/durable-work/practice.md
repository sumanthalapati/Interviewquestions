# Concurrency, Idempotency, Durable Work, and Outbox Processing — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 7. Concurrency, Idempotency, Durable Work, and Outbox Processing

### Concept map

- Optimistic concurrency detects changed versions; pessimistic locking prevents conflicting progress.
- Idempotency binds a caller key to request identity and a durable result, not merely “check then insert.”
- Unique constraints close races that application prechecks cannot.
- A durable SQL queue needs claim/lease, attempts, visibility, recovery, idempotent effects, and poison handling.
- The transactional outbox atomically records business state and an event to publish later.
- At-least-once delivery means consumers must deduplicate effects or make them naturally idempotent.

### Wrong/before claim

```sql
SELECT TOP (1) @JobID = JobID
FROM Jobs
WHERE Status = 'Pending'
ORDER BY CreatedAt;

UPDATE Jobs SET Status = 'Processing' WHERE JobID = @JobID;
```

Two workers can select the same job before either update commits.

### Corrected/after atomic lease claim

```sql
DECLARE @Now datetime2(3) = sysutcdatetime();
DECLARE @LeaseToken uniqueidentifier = NEWID();

;WITH Candidate AS
(
    SELECT TOP (1) *
    FROM Jobs WITH (UPDLOCK, READPAST, READCOMMITTEDLOCK)
    WHERE (Status = 'Pending' AND AvailableAt <= @Now)
       OR (Status = 'Processing' AND LeaseExpiresAt < @Now)
    ORDER BY AvailableAt, JobID
)
UPDATE Candidate
SET Status = 'Processing',
    LeaseOwner = @WorkerID,
    LeaseToken = @LeaseToken,
    LeaseExpiresAt = DATEADD(second, @LeaseSeconds, @Now),
    Attempts = Attempts + 1
OUTPUT inserted.JobID, inserted.LeaseOwner, inserted.LeaseToken,
       inserted.LeaseExpiresAt, inserted.Attempts;
```

`READCOMMITTEDLOCK` makes the lock-based claim explicit when read-committed snapshot is enabled; confirm the database isolation configuration because SQL Server restricts some `READPAST` combinations. It is intentionally not combined with `ROWLOCK`: SQL Server permits only one hint from the granularity group, and `READCOMMITTEDLOCK` and `ROWLOCK` are both members. `READPAST` skips row/key locks rather than page locks, so the claim can still block. Completion and renewal must fence stale owners, for example with `WHERE JobID = @JobID AND LeaseOwner = @WorkerID AND LeaseToken = @LeaseToken AND Status = 'Processing'`.

The statement makes claiming atomic, not execution exactly once. Lease expiry deliberately permits another worker to run the job after a crash, so business effects still need an idempotency key or an atomic processed-message record. Index and test the claim predicates, and measure starvation because repeatedly skipped or low-priority rows can wait indefinitely under sustained load.

### Practice questions

1. Why is “SELECT then INSERT if absent” insufficient idempotency?
2. What should happen when an idempotency key is reused with a different request body?
3. How does an outbox remove the database-plus-broker dual-write gap, and what does it not solve?
4. Why must expired processing leases be reclaimable?
5. How does a consumer prevent an email/payment effect from repeating after a crash before acknowledgement?

### Detailed answer key

1. Concurrent requests can both observe absence. Use a unique key and atomic transaction/upsert semantics; store a request fingerprint, state, and result. Handle uncertain in-progress ownership/timeouts explicitly.
2. Reject it as a conflict because the key identifies one logical operation. Returning the first result for a different payload hides a caller bug or attack.
3. Business state and the outbox row commit in the same local database transaction; a relay publishes later with retry. A crash after publish but before recording success causes another publish, so this closes the lost-event dual-write gap but does not provide exactly-once broker delivery, ordering across arbitrary aggregates, schema compatibility, or idempotent consumer effects.
4. A worker can die after claiming. Without lease expiry/recovery the job is stuck forever. Recovery must prevent an old worker completing after a new owner, typically via owner/token/version checks.
5. For a local database effect, insert a unique processed-message key and apply the state change in the same transaction. For an external payment or email, send a stable effect/idempotency key to a provider that deduplicates, or query/reconcile the provider before retrying; a local “sent” flag alone cannot atomically close the network gap. Acknowledge only after a durable outcome, and accept that an external receiver without deduplication cannot be made exactly-once by the consumer alone.

### Production and failure checks

- Unique constraints back every deduplication assumption.
- Hash/canonicalize request identity carefully and store durable response/status.
- Monitor oldest pending age, expired leases, attempts, poison/DLQ age, and outbox lag.
- Test crash before/after claim, effect, commit, publish, and acknowledgement.
- Fence stale lease owners and make retry/backoff/cancellation/dead-letter ownership explicit.

### Build task

Implement `POST /orders` idempotency, an order/outbox transaction, a lease-based SQL relay, and an idempotent consumer. Inject a crash at every boundary and prove ten retries yield one order and one logical downstream effect.

---
