# Question 3 — What is shared_buffers in PostgreSQL?

## Interview-ready answer

`shared_buffers` defines the shared-memory pool for cached table and index pages. PostgreSQL backends use the same pool, not a separate copy for each connection. On a miss, the buffer manager loads the page through the storage subsystem; ordinary buffered I/O may satisfy the request from the OS page cache without physical storage access. Writes modify cached pages, mark them dirty and generate WAL; the WAL-before-data rule protects durability. PostgreSQL uses clock-sweep replacement, pins and content locks. For a dedicated server, 25% of RAM is a reasonable initial allocation, not a universal optimum. Benchmark against latency, throughput, memory pressure, eviction, I/O and checkpoint behavior. The examples below use PostgreSQL 18 documentation and have not been executed on a live database.

## Memory architecture

```mermaid
flowchart TD
    A[Client connections] --> B[Backend processes]
    B --> C[Private memory: sort/hash and temp tables]
    B --> D[Shared buffer pool: heap and index pages]
    B --> E[WAL buffers]
    D --> F[OS page cache]
    F --> G[Data files]
    E --> H[WAL files]
    H -. WAL-before-data durability rule .-> G
```

| Parameter | Scope | Purpose |
|---|---|---|
| shared_buffers | Cluster-wide | Database page cache |
| wal_buffers | Cluster-wide | WAL staging |
| work_mem | Per operation | Sort and hash budget; hash operations can use a multiplier |
| maintenance_work_mem | Per maintenance operation | VACUUM, index creation, etc. |
| temp_buffers | Per session, on demand | Temporary table pages |
| effective_cache_size | Planner estimate | Does not allocate memory |

PostgreSQL normally uses 8 KiB pages. A 4 GiB pool holds 524,288 page slots, plus separate metadata overhead.

```sql
SHOW shared_buffers;
SHOW block_size;
SELECT pg_size_bytes(current_setting('shared_buffers'))
       / current_setting('block_size')::bigint AS number_of_buffers;
```

## Read path and buffer internals

```mermaid
flowchart TD
    A[Query needs a heap/index page] --> B{Page in shared buffers?}
    B -->|Yes| C[Pin and access buffer]
    B -->|No| D[Find replacement buffer]
    D --> E[Read page through OS]
    E --> F{OS cache hit?}
    F -->|No| G[Read persistent storage]
    F -->|Yes| H[Populate shared buffer]
    G --> H
    H --> C
    C --> I[Inspect tuples with MVCC visibility]
```

The buffer mapping hash table maps a relation file locator, fork and block number to a buffer ID. Buffer descriptors maintain the tag, reference count, usage count, dirty state and synchronization metadata. Buffer blocks contain actual page data. Pins prevent recycling while a page is being used; content locks protect physical page contents; row locks coordinate logical transaction conflicts. Multiple processes may pin a buffer simultaneously.

### Clock-sweep replacement

A rotating pointer examines candidate buffers. Pinned buffers are skipped. An unpinned buffer with a nonzero usage count has its count reduced and receives another chance. An unpinned buffer with zero usage count is eligible for recycling; dirty victims must be safely written before reuse. Ordinary accesses increase usage counts up to a small bounded maximum (5 in PostgreSQL 18). This is not strict LRU and the count is not a lifetime access total. Bulk access strategies use a small ring of shared buffers to limit pollution by large sequential scans, bulk writes or vacuum. The exact strategy depends on operation and version.

Example: A(3, unpinned), B(0, pinned), C(1, unpinned), D(0, unpinned). A decreases to 2; B is skipped; C decreases to 0; D is chosen. If D is dirty, ensure its WAL is durable and write it before reuse.

## Write path and crash recovery

An UPDATE changes a shared-buffer page and marks it dirty; MVCC creates tuple versions and WAL records describe changes. With ordinary synchronous commit, WAL through the commit record is durable before acknowledgment, but the data page need not be flushed at commit. Dirty pages can be written by the checkpointer, background writer or backend. A dirty page can be written even before the transaction commits, provided the WAL-before-data rule is honored. MVCC and transaction status prevent uncommitted tuples from becoming visible. Crash recovery replays WAL as needed.

## Sizing and configuration

| Available RAM | Starting shared_buffers (25%) |
|---:|---:|
| 8 GiB | 2 GiB |
| 16 GiB | 4 GiB |
| 32 GiB | 8 GiB |
| 64 GiB | 16 GiB |
| 128 GiB | 32 GiB |

The 25% guideline is for dedicated servers with sufficient RAM. Above 40% often provides little benefit because PostgreSQL also uses OS caching; exceptions must be measured. A larger buffer pool may require checkpoint/WAL tuning. Container deployments should use the actual memory limit rather than node capacity and reserve headroom for other allocations and filesystem cache.

Example on a dedicated 32 GiB host (illustrative, not a production prescription):

```ini
shared_buffers = 8GB
effective_cache_size = 24GB
work_mem = 16MB
maintenance_work_mem = 512MB
```

`effective_cache_size` estimates available PostgreSQL and OS cache; it does not reserve 24 GiB. `work_mem` multiplies across concurrent operations and parallel workers; hashes can multiply further. For 100 simultaneously active queries with three sorts at 16 MiB each, the illustrative sort budget is 4.69 GiB, before parallel workers, hash memory and other overhead. A connection pool controls concurrency but does not remove the need to budget memory.

```sql
SELECT name, setting, unit, context, pending_restart
FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'effective_cache_size');
-- Requires server restart to take effect:
ALTER SYSTEM SET shared_buffers = '8GB';
```

Use a controlled restart or HA maintenance procedure; managed/cloud instances may require provider parameter groups. Never blindly restart a primary.

## Monitoring and practical lab

```sql
-- Database-level shared buffer hit ratio (cumulative)
SELECT datname, blks_hit, blks_read,
       round(100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2) AS hit_pct
FROM pg_stat_database WHERE datname = current_database();

-- Table and index I/O counters
SELECT relname, heap_blks_read, heap_blks_hit,
       idx_blks_read, idx_blks_hit
FROM pg_statio_user_tables ORDER BY heap_blks_read DESC;

-- PostgreSQL 16+ (columns vary across versions)
SELECT backend_type, object, context, reads, hits, evictions
FROM pg_stat_io WHERE object = 'relation' AND context = 'normal';

-- Inspect cache occupancy (requires extension and permissions)
CREATE EXTENSION IF NOT EXISTS pg_buffercache;
SELECT usagecount, isdirty, count(*) AS buffers
FROM pg_buffercache GROUP BY usagecount, isdirty
ORDER BY usagecount, isdirty;
```

Run the same selective query twice, observing buffers:

```sql
CREATE TABLE buffer_demo (id integer PRIMARY KEY, payload text);
INSERT INTO buffer_demo SELECT n, repeat('x', 100)
FROM generate_series(1, 100000) AS n;
ANALYZE buffer_demo;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM buffer_demo WHERE id = 50000;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM buffer_demo WHERE id = 50000;
```

Illustrative first run `shared hit=1 read=3`; second run `shared hit=4`. The first run is not guaranteed cold because the insert and index construction already accessed pages. `read` is a shared-buffer miss, not proof of physical I/O. `dirtied` means previously clean buffers modified; `written` means buffers written by the executing operation. Counts are accesses, not necessarily distinct pages. Combine interval deltas with I/O timing, device latency, CPU, p95/p99 latency, throughput and memory pressure. `track_io_timing` has possible overhead. A 99% hit rate is not automatically healthy or a universal target; large sequential scans naturally lower it.

## Production scenario: 64 GiB server, 500 GiB database, slow checkout

1. Establish query and transaction latency SLOs; use pg_stat_statements and execution plans to identify expensive queries.
2. Assess normal-context buffer evictions, read timing, working-set size and OS storage metrics; distinguish database cache misses from storage misses.
3. Check locks, CPU, sort spills, pool concurrency, swap/OOM and checkpoint spikes before attributing problems to shared buffers.
4. Benchmark representative workloads at 16, 20 and 24 GiB, keeping other factors controlled. Compare latency percentiles, throughput, I/O and memory headroom, not hit ratio alone.
5. Fix poor query/index design first where appropriate, isolate reporting workload if justified and choose the smallest pool meeting SLOs with safe headroom. Roll out with restart/rollback and monitor.

## Follow-up questions

| Question | Answer |
|---|---|
| Does each connection allocate shared_buffers? | No. Backends share one pool. |
| Does a cache miss mean disk I/O? | Not necessarily; OS cache may satisfy it. |
| Does it cache query results? | No, physical pages. |
| Does COMMIT flush all dirty pages? | No; normal commit requires durable WAL. |
| Is it LRU? | Clock-sweep, not strict LRU. |
| What is a pinned buffer? | A buffer currently protected against recycling. |
| Can a dirty buffer be evicted? | Yes, after required safe writeback. |
| Can shared_buffers change online? | No, server restart required. |
| Is effective_cache_size allocated memory? | No, a planner estimate. |
| Does a larger pool always improve performance? | No; OS caching, memory pressure and write behavior matter. |
| Does restarting clear all caches? | Shared buffers are reinitialized; OS page cache can remain warm. |
| How to prewarm? | Optional pg_prewarm extension; measure benefit and startup I/O. |

## References

- [PostgreSQL 18 — Resource Consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [PostgreSQL 18 — Monitoring Statistics](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 — pg_buffercache](https://www.postgresql.org/docs/18/pgbuffercache.html)
- [PostgreSQL 18 — EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html)
- [PostgreSQL buffer replacement source](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/buffer/freelist.c)

**Architect takeaway:** shared_buffers is one part of the entire database memory and I/O architecture. Optimize for workload SLOs and operational stability, not a single cache hit percentage.
