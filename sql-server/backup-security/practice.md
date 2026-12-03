# Backup, Recovery, Integrity, and Security — Practice

> **Training checkpoint:** Answer the questions closed-book, run or trace the before and after examples, and save the result of the build task. [Training path](../../training/TRAINING-ARCHITECTURE.md).

[SQL Server index](../guide-index.md) · [SQL workbook index](../workbook-index.md)

## 10. Backup, Recovery, Integrity, and Security

### Concept map

- Recovery model and backup chain determine point-in-time options; full/differential/log backups have different roles.
- RPO is acceptable data loss; RTO is acceptable recovery time.
- A successful backup job is not a successful restore.
- `DBCC CHECKDB`, checksums, storage health, and restore verification address corruption/integrity.
- Least privilege, parameterization, encryption, key rotation, auditing, masking, and row-level controls are layered protections.
- High availability, disaster recovery, backup, and archival solve different failure modes.

### Wrong/before runbook

```text
- Nightly full backup exists.
- Availability Group has three replicas.
- Therefore RPO=0 and no restore drill is necessary.
```

### Corrected/after recovery contract

```text
Business target:
  RPO: <= 5 minutes for paid orders
  RTO: <= 60 minutes for regional database loss

Evidence:
  - full + differential + 5-minute log backups in independent account/region
  - encrypted, immutable retention with monitored chain
  - quarterly clean-environment point-in-time restore
  - application reconciliation and integrity checks
  - measured DNS/connection/secret/application recovery time
```

### Practice questions

1. Why can a full backup plus missing log backup prevent desired point-in-time recovery?
2. Distinguish failover from restore and when each is needed.
3. Why does parameterization improve security but not authorize data access?
4. What should a database credential used by an API be allowed to do?
5. How do you prove a restore is usable, not merely complete?
6. What different problems do TLS, Transparent Data Encryption, and client-side column encryption solve?

### Detailed answer key

1. A point-in-time restore under the full recovery model needs a suitable full backup, optionally a differential, and every required log backup through the target time. A missing log interrupts that restore sequence; taking another full backup does not itself reset or repair the transaction-log chain. Under bulk-logged recovery, a log backup containing minimally logged work may have to be restored to its end rather than to an arbitrary time inside it. Monitor continuity and rehearse the exact sequence.
2. Failover switches to a redundant current-ish copy for infrastructure failure. Restore reconstructs a prior/independent state after deletion, corruption, ransomware, or broader loss. Replicated corruption may require restore.
3. It separates code from values and prevents value-based injection while often helping plan reuse. Dynamic identifiers and sort fragments still require a strict allow-list and safe quoting. The authenticated principal may still request another tenant's row; application/database authorization and row predicates remain required.
4. Minimum operations on required procedures/tables/schemas, no owner/sysadmin/DDL unless justified, separated migration identity, short-lived/rotated secrets or managed identity, network restrictions, and auditing.
5. Run integrity checks, application smoke/consistency/reconciliation queries, verify users/permissions/keys/jobs/dependencies, measure time, and record achieved recovery point—not just “RESTORE completed.”
6. TLS protects data in transit between endpoints. Transparent Data Encryption encrypts database, log, and backup pages at rest, but SQL Server and sufficiently privileged identities still see plaintext. Client-side approaches such as Always Encrypted can hide selected plaintext from the database engine, with query, driver, enclave, and key-management trade-offs. None replaces authorization, auditing, secret/key backup, and tested rotation/recovery.

### Production and failure checks

- Alert on backup age/chain/copy/immutability and restore-test failure.
- Keep recovery credentials/keys/runbooks available when primary identity systems are impaired.
- Test accidental deletion, corruption, region loss, key loss, and compromised admin—not only server crash.
- Audit privileged/data access with retention and alert ownership; protect audit logs independently.
- Inventory sensitive columns, minimize collection, encrypt appropriately, and test deletion/retention workflows.

### Build task

Write and execute a disposable recovery drill: full backup, data changes, log backups, accidental deletion, tail-log if possible, point-in-time restore to another database, integrity/application validation, and an evidence report with achieved RPO/RTO.

---
