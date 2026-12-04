# PostgreSQL Expert Q&A (100 Questions)

## 1. What is MVCC in PostgreSQL?
**Answer:** MVCC (Multi-Version Concurrency Control) lets concurrent readers choose the row version visible to their snapshot. An update creates a new row version. The snapshot records transaction visibility information and PostgreSQL uses it to decide which version to return. Ordinary readers can read a committed version while a writer is changing that row. Competing updates to the same row wait on a row lock. Updates to independent rows can proceed concurrently.

### Example — two readers and two withdrawals

Suppose account 1 starts with a committed balance of ₹100. Run this statement in a Read Committed transaction and pause before committing:

~~~sql
BEGIN ISOLATION LEVEL READ COMMITTED;
UPDATE accounts
SET balance = balance - 80
WHERE id = 1 AND balance >= 80
RETURNING balance;
-- Returns 20 to this transaction.
~~~

A report that runs its first SELECT at Repeatable Read before the writer commits sees 100. An API SELECT starting at Read Committed after the writer commits sees 20. The report’s next SELECT still sees 100 because it reuses its original snapshot. At Read Committed, each SELECT takes a fresh statement snapshot.

If a second writer runs the same UPDATE at Read Committed before the first writer commits, its snapshot initially finds the 100 version. It waits for the lock. After the first commit, PostgreSQL rechecks the WHERE clause against the updated row. With a balance of 20, the second UPDATE returns zero rows. If the first writer rolls back, the second can proceed against 100. With a pre-existing Repeatable Read snapshot, the conflicting update can instead fail with SQLSTATE 40001.

For a service, the conditional UPDATE makes the withdrawal decision atomic. Write the ledger entry in the same transaction as a successful debit. For a reporting workflow, use a transaction-wide snapshot when several queries must agree. Long-lived snapshots can also keep old row versions from being removed by vacuum.

[PostgreSQL transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html) · [Row-level locks](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS)

## 2. Explain WAL in PostgreSQL.
**Answer:** Write-Ahead Logging (WAL) lets PostgreSQL recover after a crash. PostgreSQL flushes the WAL describing a changed table or index page before writing that page to durable storage. With durable commit settings, it can acknowledge the commit after its commit record is durable, even if the changed pages are still in memory. Multiple concurrent commits can share a WAL flush.

Suppose a transfer debits one account and credits another. After a successful local durable commit, the primary loses power. If its storage survives, PostgreSQL starts from the checkpoint’s redo position and replays the necessary WAL. Both sides of the transfer become visible after recovery even if only one changed page had reached disk before the crash.

### Architect-level follow-up — Will an acknowledged payment survive failover?

A local WAL flush protects a committed payment across a primary restart when its storage survives. If that storage is lost, an asynchronous standby may be missing the payment. For a requirement to survive the loss of one availability zone without losing acknowledged payments, require durable WAL flush on a synchronous standby in another zone and promote only a standby that contains the required commits. Account for added commit latency and decide how to handle a loss of the required standby. For point-in-time recovery, maintain and test a base backup plus an uninterrupted WAL archive.

Keep fsync enabled for durability. synchronous_commit controls what a commit waits for, and wal_level controls how much information WAL contains. A client can also lose its connection after the database commits but before receiving success. For payments, enforce a unique idempotency key in the same transaction as the ledger entries so a retry can recover the original result.

[WAL overview](https://www.postgresql.org/docs/18/wal-intro.html) · [WAL settings](https://www.postgresql.org/docs/18/runtime-config-wal.html)

## 3. What is shared_buffers?
**Answer:** shared_buffers is the amount of RAM PostgreSQL reserves for its shared cache of table and index pages. A page is typically 8 KiB. Sessions in the same instance can reuse pages brought into the cache by other sessions.

For a primary-key lookup, PostgreSQL checks the cache for each index or table page it needs. On a miss, it requests the page from the operating system, which may serve it from its own file cache or read it from storage. Two sessions can read the same cached page and see different row versions because their snapshots determine visibility.

~~~sql
SHOW shared_buffers;

EXPLAIN (ANALYZE, BUFFERS)
SELECT balance
FROM accounts
WHERE id = 1;
~~~

Run the lookup twice against an existing test table. In the plan, shared hit counts accesses satisfied from PostgreSQL’s cache. shared read counts blocks brought into it and can include reads served by the OS file cache. A small table might already be warm in both runs.

On a dedicated server with 32 GiB available, test around 8 GiB as a starting point. Leave room for the OS cache, concurrent query operations, and maintenance. A change requires a restart. Compare representative workloads using tail latency, memory pressure, and storage I/O. A query can have a perfect hit rate and still be slow if it needs to process many cached pages.

[Resource settings](https://www.postgresql.org/docs/18/runtime-config-resource.html#GUC-SHARED-BUFFERS) · [EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)

## 4. What are tablespaces?
**Answer:** A tablespace is a named filesystem location where PostgreSQL can store the files for database objects, such as tables and indexes. The path is on the **database server**. Applications query the same table and use the same schema regardless of where PostgreSQL stores the files.

### Example — Put payment data and its lookup index on different volumes

Suppose payment rows need a large-capacity volume, and measurements show that reads of the customer lookup index would benefit from a faster volume. On a self-managed server, first provision the two volumes and create an empty directory on each, owned by the PostgreSQL operating-system account. Run each `CREATE TABLESPACE` as a database superuser outside a transaction block.

```sql
CREATE TABLESPACE payments_data LOCATION '/mnt/capacity/pg_payments';
CREATE TABLESPACE payments_fast LOCATION '/mnt/nvme/pg_payments';

CREATE TABLE payments (
    payment_id bigint PRIMARY KEY,
    customer_id bigint NOT NULL,
    paid_at timestamptz NOT NULL,
    amount_cents bigint NOT NULL
) TABLESPACE payments_data;

CREATE INDEX payments_customer_recent_idx
    ON payments (customer_id, paid_at DESC)
    TABLESPACE payments_fast;

SELECT payment_id, paid_at, amount_cents
FROM payments
WHERE customer_id = 42
ORDER BY paid_at DESC
LIMIT 20;
```

PostgreSQL can use the index on the fast volume to find the customer's newest payments. It still fetches the selected rows from the table on the capacity volume because this index doesn't contain all the columns the query returns.

### Architect-level follow-up — When is the separation worth it?

“I’d measure where the query spends its time. If it spends most of it fetching table pages, moving only the index may do little. Two directories on the same underlying volume share that volume’s I/O capacity. If separate storage improves latency or gives us needed capacity, I’d make sure our physical backup and restore procedures cover both locations, and that standbys have the required storage. Both tablespaces are part of the same PostgreSQL cluster. Losing either volume can compromise the cluster.”

[PostgreSQL tablespaces](https://www.postgresql.org/docs/18/manage-ag-tablespaces.html) · [CREATE TABLESPACE](https://www.postgresql.org/docs/18/sql-createtablespace.html)

## 5. Explain TOAST.
**Answer:** TOAST stands for The Oversized-Attribute Storage Technique. PostgreSQL stores rows on fixed-size pages, usually 8 KiB, and one physical row cannot span several pages. When a row gets too wide, PostgreSQL can compress eligible variable-length values such as text, jsonb, and bytea, move them to an internal TOAST table, or do both. When a value moves out of line, the main row holds a small reference and the TOAST table holds the value in chunks. The application still sees one column and queries it normally.

The typical threshold of about 2 KiB applies to the **row**. A particular value can remain in the main row if compression makes it fit. The column’s storage strategy also influences the result. EXTENDED allows compression and out-of-line storage. EXTERNAL allows out-of-line storage without compression. MAIN favors inline storage and allows out-of-line storage as a last resort. PLAIN keeps the value inline without TOAST compression.

### Example — a payment webhook inbox

~~~sql
CREATE TABLE webhook_events (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status text NOT NULL,
    payload jsonb NOT NULL
);

-- The status endpoint only needs metadata.
SELECT id, status FROM webhook_events WHERE id = 1;

-- A replay worker needs the full stored JSON document.
SELECT payload FROM webhook_events WHERE id = 1;
~~~

If the payload is stored out of line, the status query can read the main row without fetching the payload chunks. Returning the full payload requires PostgreSQL to fetch the chunks and decompress them if compressed. For a Java endpoint that only needs metadata, I’d inspect the ORM-generated SQL and use an explicit projection. I’d compare buffer activity and endpoint latency before changing compression or moving the payload to a separate table.

[PostgreSQL TOAST storage](https://www.postgresql.org/docs/18/storage-toast.html)

## 6. VACUUM vs VACUUM FULL?
**Answer:** Ordinary VACUUM makes space from obsolete row versions reusable by the same table. VACUUM FULL rewrites the table into a compact file, rebuilds its indexes, and releases the old files so the filesystem can reclaim the space.

| | VACUUM | VACUUM FULL |
|---|---|---|
| Space | Reuses free space inside the existing table. It can sometimes give empty pages at the end back to the filesystem. | Packs live rows into new files and releases the old files when the rewrite completes. |
| Concurrent access | Normal reads and writes generally continue. Truncating empty pages at the end can briefly require an exclusive lock. | Takes ACCESS EXCLUSIVE on the table, blocking ordinary reads and writes while held. |
| Operating cost | Routine maintenance, usually handled by autovacuum. | Requires extra disk space for the rewrite and index rebuild while the old files still exist. |

### Example — A large retention purge

After deleting older records from a busy events table, the file can remain close to its original size. If the table will refill, ordinary vacuum makes the space available for new rows. If the live data will stay much smaller and the operating system needs that capacity for other uses, consider a rewrite during a maintenance window.

~~~sql
SELECT pg_size_pretty(pg_table_size('events')) AS table_size,
       pg_size_pretty(pg_total_relation_size('events')) AS total_with_indexes;

VACUUM (VERBOSE) events;

-- Run this separately, only when a rewrite is planned.
VACUUM (FULL, VERBOSE) events;
~~~

Measure again after each operation. Run the VACUUM commands outside an explicit transaction block. An older snapshot that can still see deleted versions can prevent ordinary vacuum from reclaiming them yet.

### Architect-level follow-up — Would you run VACUUM FULL on a nearly full primary?

“I’d first confirm the amount of reclaimable space, check whether old snapshots are holding up cleanup, and estimate space for the rewritten table and indexes. I’d account for WAL generation and replica lag and verify we can tolerate blocking access to the table. If disk is already tight, I’d add capacity first in most cases. For a recurring time-based purge, I’d consider date partitioning so we can drop complete expired partitions instead of deleting rows and then rewriting the table.”

[PostgreSQL VACUUM command](https://www.postgresql.org/docs/18/sql-vacuum.html) · [Recovering disk space](https://www.postgresql.org/docs/18/routine-vacuuming.html#VACUUM-FOR-SPACE-RECOVERY)

## 7. What is transaction ID wraparound?
**Answer:** PostgreSQL uses 32-bit transaction IDs (XIDs) when evaluating MVCC visibility. The ID counter cycles after roughly 4.3 billion IDs, but PostgreSQL compares normal IDs on a circle: only about 2.1 billion IDs on either side of the current position can be classified as older or newer. An ancient row version with an ordinary, unfrozen creator XID could eventually appear to have been created in the future.

Think of a clock with only 12 hour marks and no date. When the clock reads 1, a nearby 11 is usually interpreted as two hours ago. If the event marked 11 is old enough, the clock face alone cannot tell you how many times the hand has gone around. PostgreSQL avoids this ambiguity by having VACUUM mark sufficiently old, committed versions as **frozen**. PostgreSQL then treats the creating transaction as older than every normal XID. The row stays available and can still be updated or deleted.

### Find where freeze work is falling behind

~~~sql
-- Cluster-wide view of database freeze ages.
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;

-- Run in the affected database to find relations with the oldest horizons.
SELECT oid::regclass AS relation, age(relfrozenxid) AS xid_age
FROM pg_class
WHERE relkind IN ('r', 'm', 't')
ORDER BY xid_age DESC
LIMIT 10;
~~~

Freeze ages are measured in transaction IDs, so a traffic surge can consume the remaining headroom faster. Even a quiet archive table can need freezing because the XID counter advances across the cluster. Anti-wraparound autovacuum can run even when ordinary autovacuum is disabled.

### Architect-level follow-up — What would you do if the age keeps climbing?

“I’d identify the oldest relations and check whether vacuum is running, waiting on a lock, or unable to advance the freeze horizon because an old transaction is still open. I’d use pg_stat_progress_vacuum and pg_stat_activity, and check prepared transactions and replication horizons when relevant. After addressing the cause, I’d make sure a targeted ordinary VACUUM completes and confirm the age drops. A table rewrite is unnecessary for freezing. If maintenance cannot catch up, PostgreSQL can eventually refuse commands that need new XIDs to preserve visibility correctness.”

[PostgreSQL wraparound and freezing](https://www.postgresql.org/docs/18/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)

## 8. What is table bloat?
**Answer:** Table bloat is sustained excess space in a table relative to the data it needs to hold. Under MVCC, an UPDATE creates a new row version. Old versions occupy space until they can be removed. After VACUUM, that space is usually reusable inside the table, and the file often stays the same size. If the workload keeps reusing the space, that can be healthy. If live data stays roughly flat and the table keeps growing or scans keep reading more pages, investigate.

### Example — A webhook inbox with frequent status updates

A webhook inbox holds roughly two million live events. Each event moves from pending to processing to complete. If the table grows from 10 GiB to 30 GiB while live row counts and payload sizes stay roughly steady, check whether vacuum is falling behind and whether the growth is in the main table, TOAST storage, or indexes. Sparse heap pages make a scan read more blocks for the same amount of useful data.

~~~sql
SELECT pg_size_pretty(pg_relation_size(relid)) AS main_heap_size,
       pg_size_pretty(pg_table_size(relid)) AS table_with_toast,
       pg_size_pretty(pg_indexes_size(relid)) AS index_size,
       n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE relid = 'public.webhook_events'::regclass;
~~~

The tuple counts are estimates. Trend them alongside sizes, and compare scan buffer usage. If the heap looks suspicious, use pgstattuple_approx on the specific table when the extension is available. It distinguishes dead tuple space from free space, can still scan part or all of the heap, and measures the relation you pass it.

### Architect-level follow-up — Would you compact a 30 GiB table right away?

“I’d establish why it grew and whether users are paying for it in I/O, latency, or storage. If dead versions keep accumulating, I’d check vacuum progress and whether an old snapshot holds back removal. Fixing the cause lets ordinary VACUUM make space reusable. If the table stays oversized after that, I’d compare the cost of keeping the extra pages with the lock window, disk headroom, and WAL cost of a rewrite. A successful rewrite is temporary if the same growth pattern will recur.”

[PostgreSQL routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html) · [pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html)

## 9. How does autovacuum work?
**Answer:** Background process that automatically VACUUMs tables. Triggers based on threshold + scale_factor * reltuples. Configurable per-table.

## 10. What is EXPLAIN ANALYZE?
**Answer:** Shows query execution plan with actual runtime statistics. Includes cost estimates, rows, loops, buffers. Use (ANALYZE, BUFFERS) for detailed I/O stats.

## 11. Types of joins in PostgreSQL?
**Answer:** Nested Loop (small tables), Hash Join (equality joins, large tables), Merge Join (sorted inputs). Planner chooses based on cost estimates.

## 12. What is a sequential scan?
**Answer:** Full table scan reading all pages. Used when: no index, index not selective, small tables. Alternative: index scan.

## 13. What are CTEs?
**Answer:** Common Table Expressions (WITH clause). Pre-PostgreSQL 12: optimization fence. PostgreSQL 12+: can be inlined. Use MATERIALIZED hint to control.

## 14. What is LATERAL?
**Answer:** Allows subqueries to reference columns from preceding FROM items. Useful for correlated subqueries, top-N per group queries.

## 15. What is parallel query execution?
**Answer:** Distributes query work across multiple CPUs. Controlled by max_parallel_workers_per_gather. Limited by: parallel-safety, cost threshold, table size.

## 16. What is pg_stat_statements?
**Answer:** Extension tracking query statistics: total time, calls, rows. Essential for performance tuning. Enable in shared_preload_libraries.

## 17. What is a bitmap index scan?
**Answer:** Builds in-memory bitmap of matching rows, then fetches in physical order. Efficient for multiple index conditions (AND/OR).

## 18. B-tree vs GIN index?
**Answer:** B-tree: standard, single values, ranges. GIN: multi-value types (arrays, JSONB, full-text), larger but flexible.

## 19. What is a partial index?
**Answer:** Index with WHERE clause, only indexing subset of rows. Smaller, faster. Example: WHERE status = 'active'.

## 20. What is a covering index?
**Answer:** Index includes all queried columns (index-only scan). Created with INCLUDE clause. Avoids table access, very fast.

## 21. When to use composite index?
**Answer:** Multiple column lookups, leftmost column principle. Order matters: most selective first. Example: (country, city, street).

## 22. What is index bloat?
**Answer:** Wasted space in B-tree indexes from updates/deletes. Fix with REINDEX or REINDEX CONCURRENTLY (no blocking).

## 23. What is a GiST index?
**Answer:** Generalized Search Tree for geometric, full-text, range types. Lossy index, may require rechecking. Used for PostGIS.

## 24. What is a BRIN index?
**Answer:** Block Range INdex stores min/max per block range. Tiny, efficient for sequential data (timestamps, IDs). Much smaller than B-tree.

## 25. What is fill factor?
**Answer:** Percentage of page filled during index creation. Default 90. Lower values (70) reduce fragmentation for high-UPDATE tables.

## 26. How to identify unused indexes?
**Answer:** Query pg_stat_user_indexes for idx_scan = 0. Consider removal after monitoring period. Index maintenance has overhead.

## 27. What is streaming replication?
**Answer:** WAL-based physical replication. Standby applies WAL records continuously. Supports hot standby (read queries). Configured with primary_conninfo.

## 28. What is logical replication?
**Answer:** Table-level replication using publication/subscription. Allows selective replication, cross-version, different schemas. Uses WAL logical decoding.

## 29. Synchronous vs asynchronous replication?
**Answer:** Sync: wait for standby confirmation (no data loss). Async: don't wait (faster, potential data loss). Configure with synchronous_standby_names.

## 30. What are replication slots?
**Answer:** Prevent WAL deletion before standby consumption. Physical or logical. Risk: disk fill if standby disconnected. Monitor with pg_replication_slots.

## 31. What is hot standby?
**Answer:** Standby server accepting read-only queries while applying WAL. Enables read scaling. Configure hot_standby = on.

## 32. How to promote standby?
**Answer:** pg_ctl promote or pg_promote(). Becomes read-write primary. Original primary must be re-synchronized or rebuilt.

## 33. What is cascading replication?
**Answer:** Standby replicates from another standby (not primary). Reduces primary load. Configure primary_conninfo to standby.

## 34. What is pg_basebackup?
**Answer:** Utility for base backup of cluster. Used for replication setup, PITR. Supports streaming, compression, progress reporting.

## 35. What is wal_level?
**Answer:** Controls WAL information: minimal (crash recovery), replica (replication), logical (logical decoding). Required for replication.

## 36. What is delayed replication?
**Answer:** Standby applies WAL with delay (recovery_min_apply_delay). Protects against accidents, allows point-in-time recovery window.

## 37. What is RBAC in PostgreSQL?
**Answer:** Role-Based Access Control. ROLES can be users or groups. GRANT/REVOKE permissions on objects. Supports inheritance.

## 38. What is row-level security?
**Answer:** RLS policies filter rows per user. CREATE POLICY defines rules. Enable with ALTER TABLE...ENABLE ROW LEVEL SECURITY.

## 39. What is pg_hba.conf?
**Answer:** Host-Based Authentication config. Methods: trust, md5, scram-sha-256, peer, cert. Controls connection authentication.

## 40. What is SCRAM-SHA-256?
**Answer:** Modern password authentication, replaces md5. More secure (salted hashing). Configure in pg_hba.conf and password_encryption.

## 41. What is SSL/TLS in PostgreSQL?
**Answer:** Encrypts client-server connections. Requires certificates. Configure ssl = on, ssl_cert_file, ssl_key_file. Client verifies with sslmode.

## 42. What is pgcrypto?
**Answer:** Extension for cryptography: encryption (pgp_sym_encrypt), hashing (digest), random data. Column-level encryption.

## 43. What is a security barrier view?
**Answer:** Prevents query optimization from exposing hidden rows. Used with RLS. CREATE VIEW...WITH (security_barrier).

## 44. What is SUPERUSER role?
**Answer:** Bypasses all permission checks. Dangerous. Grant minimally. Can read all data, modify catalogs, terminate sessions.

## 45. What is pg_audit?
**Answer:** Provides detailed audit logging. Tracks DDL, DML, SELECT. Configure pg_audit.log. Requires shared_preload_libraries.

## 46. What is work_mem?
**Answer:** Memory per sort/hash operation. Low value = disk sorts (slow). Set per-session for large queries. Default often too low.

## 47. What is maintenance_work_mem?
**Answer:** Memory for VACUUM, CREATE INDEX, ALTER TABLE. Larger than work_mem okay. Doesn't multiply by connections.

## 48. What is effective_cache_size?
**Answer:** Hint to planner about available OS cache. Doesn't allocate memory. Typically 50-75% of RAM. Affects index vs sequential scan choice.

## 49. What is shared_buffers optimal size?
**Answer:** Typically 25% of RAM. Higher on dedicated servers. Too high reduces OS cache benefit. Monitor cache hit ratio.

## 50. What is connection pooling?
**Answer:** Reuses connections to reduce overhead. PgBouncer (connection-level), PgPool-II (statement-level). Essential for high-connection workloads.

## 51. What is PgBouncer?
**Answer:** Lightweight connection pooler. Pool modes: session, transaction, statement. Reduces connection overhead, improves scalability.

## 52. How to identify slow queries?
**Answer:** pg_stat_statements (aggregated), log_min_duration_statement (logs), EXPLAIN ANALYZE (specific). Auto_explain for automatic logging.

## 53. What is max_connections?
**Answer:** Maximum client connections. Each connection uses memory. High values need tuning. Consider connection pooling instead.

## 54. What is checkpoint tuning?
**Answer:** checkpoint_timeout, max_wal_size control frequency. Frequent = less recovery time, more I/O. Monitor checkpoint logs.

## 55. What is random_page_cost?
**Answer:** Planner cost estimate for random I/O. Default 4 (HDD). SSD: 1.1-1.5. Affects index vs sequential scan choice.

## 56. What is table partitioning?
**Answer:** Split large table into smaller pieces. Range, list, hash partitioning. Improves query performance, maintenance, data lifecycle.

## 57. Types of partitioning?
**Answer:** Range (dates, IDs), List (categories), Hash (distribution). Declarative partitioning (PostgreSQL 10+) vs inheritance (legacy).

## 58. What is partition pruning?
**Answer:** Planner excludes irrelevant partitions. Automatic in declarative partitioning. Requires WHERE clause matching partition key.

## 59. What is JSON vs JSONB?
**Answer:** JSON: text storage, preserves formatting. JSONB: binary, faster queries, indexable, supports GIN. Prefer JSONB.

## 60. How to index JSONB?
**Answer:** GIN index for containment (@>, ?). Expression index for specific keys. jsonb_path_ops faster but limited.

## 61. JSONB operators?
**Answer:** @> (contains), <@ (contained by), ? (key exists), ?& (all keys), ?| (any key), -> (get object), ->> (get text).

## 62. What is jsonb_path_query?
**Answer:** SQL/JSON path language for complex navigation. More powerful than -> operators. Example: $.items[*].price.

## 63. What are foreign data wrappers?
**Answer:** Query external data (other PostgreSQL, MySQL, files, APIs). postgres_fdw common. CREATE FOREIGN TABLE, SERVER.

## 64. What are materialized views?
**Answer:** Stored query results. Fast reads, stale data. REFRESH MATERIALIZED VIEW updates. CONCURRENTLY avoids locking.

## 65. What is full-text search?
**Answer:** tsvector stores text, tsquery searches. GIN/GiST indexes. Supports ranking, highlighting, multiple languages.

## 66. What is tsvector?
**Answer:** Text Search Vector - normalized, stemmed tokens. Created from text columns. Indexed with GIN for fast search.

## 67. What is tsquery?
**Answer:** Text Search Query - search patterns with &, |, !. Matched against tsvector. Use to_tsquery or plainto_tsquery.

## 68. What are window functions?
**Answer:** Perform calculations across row sets. ROW_NUMBER, RANK, LAG, LEAD, SUM OVER. Powerful for analytics without GROUP BY.

## 69. What is ROW_NUMBER()?
**Answer:** Assigns unique sequential number to rows in partition. Example: ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC).

## 70. What is RANK() vs DENSE_RANK()?
**Answer:** RANK: gaps after ties (1,2,2,4). DENSE_RANK: no gaps (1,2,2,3). Both assign same rank to equal values.

## 71. What is LAG() and LEAD()?
**Answer:** Access previous/next row values. LAG looks backward, LEAD forward. Useful for time-series, calculating deltas.

## 72. What are advisory locks?
**Answer:** Application-level locks. Session or transaction scope. pg_advisory_lock(), pg_try_advisory_lock(). Useful for distributed coordination.

## 73. What is LISTEN/NOTIFY?
**Answer:** Asynchronous messaging between sessions. NOTIFY sends, LISTEN receives. Lightweight pub/sub. No guaranteed delivery.

## 74. What is COPY command?
**Answer:** Bulk data import/export. Faster than INSERT. CSV, binary formats. COPY FROM stdin, COPY TO stdout.

## 75. What is VACUUM ANALYZE?
**Answer:** Combines VACUUM (reclaim space) and ANALYZE (update statistics). Updates pg_statistics for query planner.

## 76. What is ANALYZE?
**Answer:** Collects statistics for query planner. Updates pg_statistics. Runs automatically with autovacuum. Manual: ANALYZE table_name.

## 77. What is autovacuum_naptime?
**Answer:** Time between autovacuum runs. Default 1min. Lower = more responsive, higher CPU. Tune based on update frequency.

## 78. What is lock monitoring?
**Answer:** pg_locks shows current locks. pg_stat_activity shows blocking queries. pg_blocking_pids() identifies blockers.

## 79. Types of locks?
**Answer:** ACCESS SHARE (SELECT), ROW EXCLUSIVE (UPDATE), EXCLUSIVE (lock table), ACCESS EXCLUSIVE (DROP, ALTER). Increasing restrictiveness.

## 80. What is deadlock?
**Answer:** Circular lock dependency. PostgreSQL detects and aborts one transaction. deadlock_timeout configures detection delay. Log with log_lock_waits.

## 81. What is connection limit?
**Answer:** Per-user/database limits. ALTER ROLE/DATABASE SET CONNECTION LIMIT. Prevents resource exhaustion.

## 82. What is transaction isolation levels?
**Answer:** READ UNCOMMITTED (=READ COMMITTED), READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE. Higher = more isolation, less concurrency.

## 83. What is SERIALIZABLE isolation?
**Answer:** Highest isolation. Prevents all anomalies. Uses SSI (Serializable Snapshot Isolation). Can have serialization failures.

## 84. What is pg_stat_activity?
**Answer:** Shows current activity: queries, states, wait events. Essential for monitoring. Filter by state, query duration.

## 85. What is pg_stat_user_tables?
**Answer:** Table statistics: sequential scans, index scans, tuples inserted/updated/deleted, dead tuples. For optimization.

## 86. What is CLUSTER command?
**Answer:** Physically reorders table by index. One-time operation. Requires exclusive lock. Improves sequential read performance.

## 87. What is REINDEX?
**Answer:** Rebuilds index from scratch. Removes bloat, fixes corruption. REINDEX CONCURRENTLY avoids locks (PostgreSQL 12+).

## 88. What is pg_dump?
**Answer:** Logical backup tool. Creates SQL or custom format. Consistent snapshot. pg_restore for custom format.

## 89. What is pg_dumpall?
**Answer:** Dumps entire cluster including globals (roles, tablespaces). SQL format only. Use for complete backups.

## 90. What is PITR?
**Answer:** Point-In-Time Recovery. Restore base backup + replay WAL to specific time. Requires WAL archiving.

## 91. What is archive_mode?
**Answer:** Enables WAL archiving for PITR. archive_command copies WAL files. Required for continuous backup.

## 92. What is pg_stat_bgwriter?
**Answer:** Background writer statistics. Checkpoints, buffers written. Diagnose I/O issues, tune checkpoint settings.

## 93. What is temp_buffers?
**Answer:** Memory for temporary tables per session. Default 8MB. Increase for large temp table operations.

## 94. What is log_min_duration_statement?
**Answer:** Logs queries exceeding duration (milliseconds). Essential for slow query detection. 0 = log all queries.

## 95. What is auto_explain?
**Answer:** Extension auto-logging EXPLAIN plans for slow queries. Requires shared_preload_libraries. Configure auto_explain.log_min_duration.

## 96. What is pg_stat_reset()?
**Answer:** Resets cumulative statistics. Use after configuration changes or for clean baseline. Database or table-level.

## 97. What is VACUUM VERBOSE?
**Answer:** Shows detailed VACUUM progress: pages removed, tuples deleted, index scans. Useful for troubleshooting.

## 98. What is heap-only tuple (HOT)?
**Answer:** Optimization for UPDATE when indexed columns unchanged. Stores new version in same page. Reduces index bloat.

## 99. What is visibility map?
**Answer:** Tracks pages with all visible tuples (no dead tuples). Optimizes VACUUM, enables index-only scans.

## 100. What is pg_upgrade?
**Answer:** Major version upgrade with minimal downtime. Uses hard links. pg_upgrade --link faster. Test first with --check.

---
**Total: 100 PostgreSQL Q&As**
