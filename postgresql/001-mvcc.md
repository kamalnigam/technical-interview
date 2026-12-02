# Question 1 — What is MVCC in PostgreSQL?

## Interview-ready answer

Multi-Version Concurrency Control maintains multiple physical versions of logical rows. Each statement or transaction uses a snapshot to determine which versions are visible. PostgreSQL tracks creating and deleting/updating transactions using tuple metadata (`xmin`, `xmax`) and transaction status. Ordinary readers do not block writers, and ordinary writers do not block readers, but conflicting writes and explicit locks still require coordination. The trade-off is version retention, vacuum work, bloat and write amplification. As an architect, I would manage isolation, transaction duration, autovacuum, index design and monitoring to balance correctness and throughput.

## Internal implementation

Heap tuples contain `xmin` (creating XID), `xmax` (deleting/updating/locking transaction information), `ctid` (physical tuple location when exposed as a system column), `cmin` and `cmax` (command IDs). A tuple header can link to a newer version; `xmax` can also represent a MultiXact, and a nonzero value does not alone mean a tuple is invisible.

Illustrative committed updates by transactions 100, 200 and 300, assuming no cleanup:

| Version | Account | Balance | xmin | xmax |
|---|---:|---:|---:|---:|
| V1 | 1 | 10000 | 100 | 200 |
| V2 | 1 | 8000 | 200 | 300 |
| V3 | 1 | 6000 | 300 | 0 |

```mermaid
flowchart LR
  A[Old tuple: 10000] --> B[New tuple: 8000] --> C[Latest tuple: 6000]
  A --> D[Older snapshot]
  C --> E[New snapshot]
  A -. when no longer needed .-> F[Pruning / VACUUM]
  B -. when no longer needed .-> F
```

A snapshot is not a copy of the database. Its visibility information includes transaction boundaries (`xmin`, `xmax`) and in-progress transaction IDs. Visibility also depends on commit status and the current transaction's own changes.

```sql
SELECT pg_current_snapshot();
```

## Hands-on example: two sessions

Setup:

```sql
CREATE TABLE accounts (id INT PRIMARY KEY, balance NUMERIC(12,2));
INSERT INTO accounts VALUES (1, 10000);
```

Session 1:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1; -- 10000
```

Session 2:

```sql
BEGIN;
UPDATE accounts SET balance = 8000 WHERE id = 1;
COMMIT;
```

Session 1:

```sql
SELECT balance FROM accounts WHERE id = 1; -- 10000
COMMIT;
SELECT balance FROM accounts WHERE id = 1; -- 8000
```

Under READ COMMITTED the second SELECT in Session 1 would instead see 8000, because each statement takes a new snapshot. A rolled-back update leaves the new tuple invisible; the old version remains valid.

## Isolation levels

| Level | Snapshot | Dirty reads | Non-repeatable reads | Serialization anomalies |
|---|---|---|---|---|
| READ UNCOMMITTED | Statement | No | Possible | Possible |
| READ COMMITTED (default) | Statement | No | Possible | Possible |
| REPEATABLE READ | Transaction | No | No | Possible |
| SERIALIZABLE | Transaction + SSI | No | No | No for successfully committed transactions |

PostgreSQL treats READ UNCOMMITTED as READ COMMITTED. REPEATABLE READ prevents phantoms, but write skew remains possible. SERIALIZABLE detects dangerous dependencies and can abort transactions; retry the entire transaction on SQLSTATE 40001.

## Trade-offs and comparison

| PostgreSQL | MySQL InnoDB |
|---|---|
| Old versions in heap | Old version information in undo records |
| VACUUM / pruning | Purge |
| Default READ COMMITTED | Default REPEATABLE READ |
| Old snapshots retain tuple versions | Old snapshots retain undo history |

Advantages: nonblocking ordinary reads, consistent snapshots, high concurrency. Costs: storage overhead, index and heap bloat, cleanup overhead, transaction ID wraparound management. Regular VACUUM generally makes space reusable within the relation rather than returning it to the OS. HOT updates can avoid new ordinary index entries when applicable (indexed values unchanged and enough room on the page).

## Production troubleshooting scenario

A financial application suffers storage growth and increasing query latency after months of frequent updates. First investigate whether old tuple versions are accumulating faster than they can be reclaimed. Check long transactions, retained snapshots, autovacuum, index overhead and actual I/O/query plans before scaling hardware.

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_autovacuum, autovacuum_count
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;

SELECT pid, usename, state, now() - xact_start AS transaction_age,
       backend_xmin, query
FROM pg_stat_activity WHERE xact_start IS NOT NULL
ORDER BY transaction_age DESC;

SHOW autovacuum;
SHOW autovacuum_max_workers;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_vacuum_scale_factor;

SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 2) AS hot_pct
FROM pg_stat_user_tables ORDER BY n_tup_upd DESC;
```

Dead-tuple counts are estimates; confirm actual bloat and workload characteristics before remediation.

## Architecture decisions

- Keep database transactions short; avoid idle-in-transaction sessions and slow external calls inside Spring `@Transactional` methods.
- Tune autovacuum at table level for high-churn relations; monitor age and dead tuples.
- Avoid redundant updates and unnecessary indexes; consider lower table fillfactor where HOT benefits justify reduced page density.
- Use appropriate statement/idle transaction timeouts. Evaluate read replicas or CDC for heavy reporting, accounting for lag and feedback-related retention.
- For distributed workflows, consider Saga and Transactional Outbox with idempotent consumers rather than holding a local transaction across remote payment/inventory calls.
- For cross-row business invariants, choose appropriate constraints, explicit locking or SERIALIZABLE with retry; MVCC alone does not prevent every race.

## Follow-up questions

| Question | Answer |
|---|---|
| Does MVCC eliminate locks? | No; conflicting writers and DDL can block. |
| Is a snapshot a full data copy? | No; it describes transaction visibility. |
| Does UPDATE overwrite a heap tuple? | Normally it creates a new version. |
| Does DELETE immediately free space? | No; obsolete tuples must become reclaimable. |
| Why do long transactions cause bloat? | Old snapshots can prevent cleanup. |
| Does MVCC guarantee serializability? | No, use SERIALIZABLE for that guarantee. |
| Is MVCC optimistic locking? | No; application optimistic locking detects conflicting writes, e.g. using a version column. |

**Architect takeaway:** MVCC shapes storage, concurrency, operational maintenance and transaction design, not just isolation.

References: [MVCC introduction](https://www.postgresql.org/docs/current/mvcc-intro.html), [transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html), [routine vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html). Examples are illustrative and have not been executed against a live instance.
