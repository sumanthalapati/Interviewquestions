# Database Sharding

> **Training checkpoint:** Choose a shard key for a tenant workload and trace one request and one resharding cutover. [Training path](../../../training/TRAINING-ARCHITECTURE.md).

[Scaling practice](../practice.md) · [SQL Server index](../../guide-index.md)

### Q: How would you shard a database at Amazon/Meta scale?

**Sharding strategies:**

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Range** | Shard by value range (e.g., user_id 1–1M on shard 1) | Simple range scans | Hot spots on sequential inserts |
| **Hash** | `shard = hash(key) % N` | Even distribution | No range queries; resharding is hard |
| **Directory** | Lookup table maps key → shard | Flexible | Lookup table is a bottleneck/SPOF |

**Shard key selection criteria:**
- High cardinality (not a boolean or enum)
- Matches primary query patterns (avoid cross-shard queries)
- Even write distribution (avoid hot shards)

**Cross-shard queries and transactions:**
- Scatter-gather: fan out to all shards, aggregate results (expensive)
- Two-phase commit (2PC) for distributed transactions (avoid at scale — blocking)
- Prefer eventual consistency via saga pattern or event sourcing

**Resharding without downtime (consistent hashing + virtual nodes):**
- Assign each physical shard N virtual nodes on the hash ring
- Adding a shard: transfer only the virtual nodes it takes over
- Vitess (YouTube's MySQL sharding solution): transparent sharding middleware, online schema changes, query routing, connection pooling

```mermaid
flowchart LR
    subgraph Ring["Consistent Hash Ring (360°)"]
        direction TB
        VN1["VNode 0°\n→ Shard A"]
        VN2["VNode 60°\n→ Shard B"]
        VN3["VNode 120°\n→ Shard C"]
        VN4["VNode 180°\n→ Shard A"]
        VN5["VNode 240°\n→ Shard B"]
        VN6["VNode 300°\n→ Shard C"]
    end

    K1["Key: user_42\nhash → 45°"] -->|routes to| VN1
    K2["Key: user_99\nhash → 90°"] -->|routes to| VN2
    K3["Key: order_7\nhash → 200°"] -->|routes to| VN4

    VN1 --> SA[(Shard A\nPrimary + Replica)]
    VN2 --> SB[(Shard B\nPrimary + Replica)]
    VN3 --> SC[(Shard C\nPrimary + Replica)]
    VN4 --> SA
    VN5 --> SB
    VN6 --> SC

    style SA fill:#2196F3,color:#fff
    style SB fill:#4CAF50,color:#fff
    style SC fill:#FF9800,color:#fff
```

> **Why this matters:** Poor shard key selection causes hot shards — one shard receives 90% of traffic while others sit idle. Consistent hashing with virtual nodes solves the resharding problem: adding a new shard moves only `1/N` of the data rather than rehashing everything.

**💡 Production Example:**
An e-commerce platform sharded by `order_id % 8`. Black Friday caused a hot shard problem — sequential order IDs meant all new writes went to the same shard. Migrating to hash-based sharding on `customer_id` distributed load evenly across all 8 shards, and adding 4 virtual nodes per shard via Vitess allowed a future shard split with zero downtime.

---
