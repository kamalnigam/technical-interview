# PostgreSQL interview preparation for a principal architect

100 questions in the original sequence. Answers use PostgreSQL 18 as their reference version. Examples describe design choices you can discuss and adapt to your own experience.

## 1. What is MVCC in PostgreSQL?

MVCC lets a reader see a consistent snapshot while other transactions change the same table. An update creates a new row version. Snapshot and transaction visibility rules determine which version a query sees. At the default Read Committed level, each statement gets a fresh snapshot. Ordinary reads can proceed alongside writes, while two writers updating the same row can still wait on each other. A long-running report can hold an old snapshot, delaying vacuum cleanup even when it blocks no writes. I would check the oldest snapshot before increasing vacuum capacity.

## 2. Explain WAL in PostgreSQL.

PostgreSQL must flush the WAL records describing a change before it writes the corresponding dirty data page to durable storage. With normal durable commit settings, it can acknowledge a commit once its commit record is durable, then write the data pages later. After a crash, it replays WAL from the checkpoint’s redo position. I distinguish local durability, standby acknowledgment, and archived WAL continuity because each protects against a different failure.

## 3. What is shared_buffers?

Shared buffers are the cluster-wide pool where PostgreSQL caches database pages and modifies them in memory. Dirty pages eventually reach storage through the checkpointer, background writer, or backends. A PostgreSQL buffer miss may still hit the operating system cache. I interpret buffer statistics alongside storage latency and working-set size before attributing a slow query to disk.

## 4. What are tablespaces?

A tablespace maps database objects such as tables and indexes to a filesystem location. I would use one to isolate storage capacity or put a latency-sensitive index on genuinely separate storage. Two directories on the same saturated volume share its bottleneck. Tablespaces remain part of the same cluster and must be included in recovery and standby provisioning.

## 5. Explain TOAST.

TOAST compresses or moves eligible variable-length values out of line when a row becomes too wide. The common threshold of roughly 2 KB applies to the tuple on a standard build. An individual 2 KB value does not automatically move out of line. A query selecting only narrow columns can avoid fetching a large payload. I would check whether an ORM eagerly selects a JSON document before changing its storage strategy.

## 6. VACUUM vs VACUUM FULL?

Ordinary VACUUM makes obsolete tuple space reusable and generally allows normal reads and writes. It can sometimes truncate empty trailing pages. VACUUM FULL rewrites the table, rebuilds its indexes, requires extra disk space, and takes ACCESS EXCLUSIVE. After a large purge I would ask whether future inserts will reuse the space. If so, ordinary vacuum can meet the capacity objective without a rewrite outage. [Vacuum behavior](https://www.postgresql.org/docs/18/routine-vacuuming.html)

## 7. What is transaction ID wraparound?

Normal transaction IDs use a 32-bit circular space. Their ordering is meaningful over roughly half that space. Freezing old committed tuples lets PostgreSQL treat them as older than every normal transaction. I monitor the oldest database and relation freeze ages, their rate of increase, and vacuum progress. If an anti-wraparound vacuum falls behind, I investigate blockers and throughput urgently because PostgreSQL can eventually restrict writes to protect visibility correctness.

## 8. What is table bloat?

Bloat is storage materially beyond what a table needs for its live workload. Dead tuples, fragmented free space, and intentionally reserved update space have different implications. I start with bytes per live row over time, then validate suspicious relations with a targeted inspection such as pgstattuple. After fixing the cleanup bottleneck, I weigh the I/O savings of compaction against rewrite space, lock exposure, and likely regrowth.

## 9. How does autovacuum work?

The launcher schedules workers that vacuum and analyze eligible tables. Eligibility depends on change counters, thresholds, table size, and freeze age. A large, frequently updated table can accumulate millions of obsolete versions before a percentage-based threshold fires. I tune its per-table thresholds and verify that vacuum actually finishes faster than the workload creates cleanup work. Earlier starts alone cannot fix insufficient throughput.

## 10. What is EXPLAIN ANALYZE?

EXPLAIN shows the planner’s estimates. EXPLAIN (ANALYZE, BUFFERS) executes the statement and adds observed rows, loops, timings, and buffer activity. I find the earliest substantial estimate error and check how later loops amplify it. An inner scan returning 20 rows over 50,000 loops processes roughly a million rows. For writes I use a controlled copy when side effects matter, since execution really changes data and rollback cannot undo every external effect.

## 11. Types of joins in PostgreSQL?

INNER, LEFT, RIGHT, FULL and CROSS describe SQL semantics. Nested loop, hash and merge describe physical execution. A nested loop suits a small outer result with cheap indexed lookups. A hash join suits equality matches when the build side fits its memory budget. Merge can exploit ordered inputs. When a nested loop performs badly, I first check whether the planner underestimated the outer rows before considering a different join strategy.

## 12. What is a sequential scan?

A sequential scan walks the table’s heap pages and filters visible tuples. It can be fastest for a small table or a query reading much of a large table because an index would add lookups and scattered heap access. For a selective endpoint I compare estimated and actual selectivity, buffers read, and whether the predicate matches an indexable expression.

## 13. What are CTEs?

A WITH clause gives a name to a query result and supports recursion. PostgreSQL 12 and later can fold a single-use, nonrecursive, side-effect-free SELECT CTE into the parent query so filters reach the base table. A multiply referenced CTE is ordinarily materialized. MATERIALIZED can avoid duplicate expensive work, while NOT MATERIALIZED can let each reference push down a selective filter. I compare the resulting plans.

## 14. What is LATERAL?

LATERAL lets a FROM item reference columns from earlier items. For the latest order per selected customer, I would use LEFT JOIN LATERAL (SELECT ... FROM orders WHERE customer_id = c.id ORDER BY created_at DESC, id DESC LIMIT 1) o ON true. The left join retains customers without orders. A matching index on (customer_id, created_at DESC, id DESC) makes each lookup cheap. For all customers, I would also benchmark a single ordered pass.

## 15. What is parallel query execution?

A parallel plan splits eligible work among workers and combines results through Gather or Gather Merge. The leader can participate. Parallel scans and partial aggregation can shorten a large analytical query, but startup, coordination, worker availability, and memory per worker change the economics. I compare workers planned and launched, elapsed time, and throughput under concurrent load before raising worker limits.

## 16. What is pg_stat_statements?

pg_stat_statements aggregates execution metrics by normalized statement identity. It needs shared preload configuration and the extension installed to query its views. I take interval deltas of calls and total_exec_time to distinguish a cheap query executed excessively from a genuinely slow call. Its aggregates blend parameter values and do not yield a p99. I use traces or sampled logs to understand the tail.

## 17. What is a bitmap index scan?

A bitmap index scan collects matching tuple locations. A bitmap heap scan visits the corresponding heap pages in physical order. PostgreSQL can combine index results with BitmapAnd or BitmapOr. Under memory pressure, parts of the bitmap can identify whole pages, requiring row rechecks. I inspect exact and lossy blocks and rows removed by recheck before changing an index. Bitmap execution also loses index ordering.

## 18. B-tree vs GIN index?

B-tree supports ordered comparisons, ranges, equality, and ordered retrieval for appropriate data types. GIN is an inverted index mapping components such as lexemes, array elements, or JSON keys to matching rows. For a tenant’s newest orders I would use B-tree. For finding documents containing a tag I would consider GIN. On an ingest-heavy system I measure the additional write and maintenance cost.

## 19. What is a partial index?

A partial index indexes only rows satisfying its predicate. For a work queue, an index on (available_at, id) WHERE status = 'ready' keeps completed jobs out of the dispatch path. PostgreSQL must establish at planning time that the query implies the index predicate. A generic prepared plan for status = $1 may miss it. I verify the plan through the same driver and preparation mode used in production.

## 20. What is a covering index?

A covering index contains all columns a particular query needs. For example, a B-tree on (tenant_id, order_id) INCLUDE (total) can locate an order and supply its total. An index-only scan also needs visibility information. It may still fetch heap pages whose all-visible bits are clear. I check Heap Fetches under realistic update rates before paying for wider index entries.

## 21. When to use composite index?

I design a composite B-tree around predicates and required ordering. For WHERE tenant_id = $1 ORDER BY created_at DESC LIMIT 20, (tenant_id, created_at DESC) locates the tenant and allows an early stop. A blanket rule to put the most selective column first misses that requirement. Leading equalities followed by a range are a good starting point. PostgreSQL 18 can also use skip scans for suitable distributions. [Multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)

## 22. What is index bloat?

Index bloat is excess allocated index space after churn, page splits, or cleanup that leaves sparsely occupied pages. I compare index size with key width, row count, fillfactor, and growth history. If bloat is causing measurable read or cache pressure, REINDEX CONCURRENTLY can rebuild while ordinary writes continue. I budget for two index copies, extra I/O, and waits during the build.

## 23. What is a GiST index?

GiST is an extensible tree framework whose operator class defines the searchable relationships. Examples include geometric overlap, range overlap, and nearest-neighbor ordering where supported. Some searches require rechecks. For room reservations, a GiST-backed exclusion constraint can prevent overlapping time ranges for the same room, using a compatible equality operator class for the room identifier. The database can enforce the rule even under concurrent inserts.

## 24. What is a BRIN index?

BRIN summarizes ranges of physical heap pages. With time-ordered event ingestion, min/max timestamp summaries can eliminate large stretches of historical data using a small index. Candidate pages still need rechecking. Out-of-order backfills weaken the correlation. I compare pages read for representative time windows and tune pages_per_range to balance summary precision against index size.

## 25. What is fill factor?

Heap fillfactor controls how much of a page ordinary inserts aim to fill. Lowering it leaves room for new row versions and can increase HOT updates. B-tree fillfactor separately controls packing during construction and right-edge growth. Standard defaults are 100 for heaps and 90 for B-trees. I judge a lower heap setting by HOT update rate and increased scan footprint. Existing packed pages need turnover or a rewrite to realize the full benefit.

## 26. How to identify unused indexes?

I use pg_stat_user_indexes.idx_scan over a representative business cycle and check when counters were reset. I include replicas that serve reads, month-end jobs, and failure-recovery workflows. Before removal I inspect uniqueness, constraint dependencies, and referencing-side foreign-key lookups. An index with few scans can still protect an essential invariant or keep a rare parent deletion from scanning a large child table.

## 27. What is streaming replication?

Streaming physical replication sends WAL from an upstream server to a standby that replays it against a compatible physical copy of the cluster. I inspect sent, written, flushed, and replayed WAL positions separately. A growing receive gap suggests a different issue from a standby that receives promptly but replays slowly. The former directs me toward transport, the latter toward replay capacity or recovery conflicts.

## 28. What is logical replication?

Logical replication publishes selected table changes and applies them on subscribers. It supports selective distribution and compatible cross-major-version migrations. Updates and deletes need a suitable replica identity. Schema changes and sequence state require explicit coordination. At cutover I stop source writes, verify apply catch-up, reconcile data and sequence positions, and ensure that only the designated system accepts writes.

## 29. Synchronous vs asynchronous replication?

Asynchronous commits can return before a standby receives the change. With a configured synchronous standby and synchronous_commit = on, commit waits for durable standby flush. remote_apply also waits for replay, which matters for reads on that standby. I define which failures the design must survive and which replicas are eligible for promotion. A remote acknowledgment adds latency, and loss of the required acknowledgers can stall commits. [Synchronous replication](https://www.postgresql.org/docs/18/warm-standby.html#SYNCHRONOUS-REPLICATION)

## 30. What are replication slots?

Slots preserve WAL a consumer still needs. Logical slots can also retain catalog history. A stalled consumer can therefore exhaust primary storage. I alert on retained WAL bytes and remaining disk runway, tracking restart_lsn and consumer activity. A retention cap bounds exposure but can invalidate a lagging slot, so consumer reseeding must fit the recovery plan.

## 31. What is hot standby?

Hot standby allows read-only queries while a physical standby applies WAL. This provides read capacity with a freshness and availability contract. A just-committed order may be absent, and recovery may cancel a report that conflicts with replay. hot_standby_feedback can reduce cleanup conflicts while increasing dead-row retention on the primary. I route read-after-write requests according to their consistency requirement.

## 32. How to promote standby?

Promotion ends recovery and makes the standby writable. I first establish that the old writer is fenced and select an eligible standby using its WAL position and the recovery policy. I promote with pg_promote() or pg_ctl promote, move client routing, and validate writes and downstream replication. I rejoin the former primary using pg_rewind when prerequisites hold or by rebuilding it. Fencing prevents two writable histories.

## 33. What is cascading replication?

A cascading standby streams WAL from another standby. This can carry one stream across a WAN and fan out locally. Each extra hop adds a dependency and can increase lag. I document how downstream nodes reconnect when their upstream fails. A primary’s synchronous acknowledgment from its immediate standby does not itself certify replay or durability on every downstream node.

## 34. What is pg_basebackup?

pg_basebackup takes a physical cluster backup from a running server. It can include the WAL needed to make the backup consistent and prepare a standby to follow its upstream. For disaster recovery, I retain subsequent archived WAL and restore into an isolated environment. Manifest verification helps detect backup damage. A timed startup and application check demonstrate whether the recovery objective is achievable.

## 35. What is wal_level?

wal_level determines how much information is recorded. minimal supports crash recovery with reduced logging for some operations, replica supports physical replication and archiving, and logical adds information for logical decoding. I enable logical when a consumer needs change data capture and measure WAL generation, archive bandwidth, and slot retention. Changing this setting requires a server restart.

## 36. What is delayed replication?

A delayed standby uses recovery_min_apply_delay to defer replay of commits. It can receive WAL promptly while preserving an earlier visible database state. If an accidental deletion is detected within the delay, operators can pause recovery and extract affected data. Detection time and intervention time consume the window. Independently retained base backups and archived WAL provide a longer recovery horizon.

## 37. What is RBAC in PostgreSQL?

PostgreSQL uses roles for login identities, group membership, and ownership. I separate a non-login owner, a controlled migration identity, and application roles with the minimum schema and object privileges. I configure default privileges for the role that actually creates future objects. Otherwise the first deployment can pass while later tables become inaccessible or acquire inconsistent grants.

## 38. What is row-level security?

RLS attaches policies to tables. USING controls which existing rows are visible or eligible for a command, and WITH CHECK validates new row values. With RLS enabled and no applicable policy, access defaults to deny. Superusers and BYPASSRLS roles bypass it, and owners normally do unless forced. For pooled multi-tenant traffic, I test cross-tenant reads and writes as the actual runtime role and verify the tenant identity comes from a trustworthy source.

## 39. What is pg_hba.conf?

pg_hba.conf selects an authentication rule by connection type, database, user, and address. The first matching rule governs the attempt, even if authentication fails. I order narrow rules deliberately, inspect pg_hba_file_rules for parse errors, reload where required, and test a fresh connection. Passing authentication still leaves database CONNECT and object privileges to enforce authorization.

## 40. What is SCRAM-SHA-256?

SCRAM-SHA-256 is a challenge-response password mechanism that uses a salted verifier. I migrate by checking driver compatibility, selecting SCRAM for new password verifiers, rotating existing passwords, and then enforcing SCRAM in the authentication rules. Changing password_encryption alone leaves existing verifiers intact. TLS with server identity verification also protects traffic and authenticates the endpoint.

## 41. What is SSL/TLS in PostgreSQL?

TLS protects data in transit. On the server I configure its certificate and key and use hostssl rules with appropriately restricted alternatives. On libpq clients, sslmode=verify-full validates the trust chain and hostname. I test certificate rotation and the failover endpoint because an otherwise healthy promoted node can become unreachable when its certificate does not cover the application hostname.

## 42. What is pgcrypto?

pgcrypto supplies database-side functions for hashing and encryption. A plain digest can check content equality, an HMAC authenticates content using a secret, and encryption permits recovery using a key. I first establish who must be unable to read plaintext. If the threat model includes database administrators or the server itself, application-side encryption with externally controlled keys better fits that boundary.

## 43. What is a security barrier view?

A security_barrier view constrains predicate reordering so a caller’s non-leakproof expressions cannot be evaluated against rows hidden by the view’s security filters. This is useful when the view is an access boundary and callers have no direct access to the underlying table. It can limit predicate pushdown. I verify both the underlying grants and the plan for authorized queries.

## 44. What is SUPERUSER role?

A superuser bypasses ordinary PostgreSQL permission checks, including row security, and can perform cluster-wide administrative operations. I keep application and migration accounts narrowly scoped, use delegated roles for routine monitoring, and reserve attributable, time-limited privileged access for exceptional operations. On managed PostgreSQL I verify the provider’s actual administrative capabilities before designing a runbook that assumes true superuser access.

## 45. What is pg_audit?

pgAudit provides structured session and object audit records through PostgreSQL logging. Its extension name and configuration prefix are pgaudit, for example pgaudit.log. I select audit classes based on the investigation requirement, preload the module, and configure the extension as documented for the deployment. Logging every read on a busy system can flood storage and expose sensitive values. I test attribution, retention, access control, and retrieval. [pgAudit documentation](https://github.com/pgaudit/pgaudit)

## 46. What is work_mem?

work_mem is a base budget per eligible executor operation such as a sort. Hash operations can use a multiple set by hash_mem_multiplier. One plan can contain several such nodes, and parallel workers and concurrent sessions multiply exposure. For a spilling report, I inspect temporary I/O and test SET LOCAL work_mem in its transaction, then validate peak memory under realistic concurrency.

## 47. What is maintenance_work_mem?

maintenance_work_mem is used by operations such as CREATE INDEX and VACUUM. Concurrent maintenance commands can each consume a budget. Autovacuum workers can use autovacuum_work_mem or inherit the maintenance setting. For a bulk migration I size maintenance jobs and worker concurrency together, leaving headroom for production traffic. Parallel utility commands have command-specific allocation behavior.

## 48. What is effective_cache_size?

effective_cache_size tells the planner how much cache a query can plausibly benefit from across PostgreSQL and the operating system. It allocates no memory. A larger estimate can make repeated indexed page access look cheaper. I estimate the cache available under competing workloads and validate plan choices with representative warm and cold runs.

## 49. What is shared_buffers optimal size?

I treat 25% of memory as a starting experiment on a dedicated host. I use the actual container or instance memory limit, reserve space for the OS cache, active queries and maintenance, then compare candidate sizes under the same workload. I measure p95 and p99 latency, physical reads, checkpoint writes, and memory pressure. A high cache hit rate can coexist with an expensive query repeatedly touching millions of cached pages.

## 50. What is connection pooling?

Pooling reuses a bounded set of database connections. It amortizes setup cost and limits concurrent database work. With 40 Java service instances and a pool maximum of 20 each, the deployment can request 800 connections before batch jobs arrive. I budget across the fleet, set finite acquisition timeouts, and monitor pool wait time alongside database saturation when sizing the pool.

## 51. What is PgBouncer?

PgBouncer multiplexes clients onto PostgreSQL backends. Session mode reserves a backend for a client session. Transaction mode releases it at transaction end. Statement mode also disallows multi-statement transactions. For a Java service I check LISTEN, persistent temporary tables, session settings, and the JDBC driver’s prepared-statement behavior. Protocol-level prepared statement support in transaction pooling depends on PgBouncer configuration. [Pooling feature matrix](https://www.pgbouncer.org/features.html)

## 52. How to identify slow queries?

I start with the user symptom and time window. Traces separate pool wait, server execution, and result transfer. pg_stat_statements interval deltas identify aggregate cost, while sampled slow logs reveal tail cases. I inspect wait events first if sessions are stalled, then reproduce the plan with representative bind values. I validate the fix at the endpoint’s target percentile as well as in the database.

## 53. What is max_connections?

max_connections bounds simultaneous PostgreSQL connections and affects process and shared-resource sizing. I derive a backend budget from measured throughput, memory headroom, maintenance needs, and reserved administrative access. During a connection storm I look for pool leaks, long transactions, and retries. Raising the ceiling when the database is already saturated can lengthen the queue inside PostgreSQL.

## 54. What is checkpoint tuning?

Checkpoints establish a recovery starting point by ensuring required dirty buffers reach storage. checkpoint_timeout and WAL volume influence frequency, while checkpoint_completion_target spreads writes. Frequent checkpoints can generate extra full-page images and write pressure. I inspect requested versus timed checkpoints, write and sync times, and storage latency. A larger max_wal_size can smooth writes, but is a soft target and may increase recovery work.

## 55. What is random_page_cost?

random_page_cost is a relative planner cost for nonsequential page access. Lowering it can favor index paths. SSDs, cache residency, and network storage all affect effective cost, so I test representative queries and compare actual rows and buffers before changing it. A bad cardinality estimate or a poorly ordered composite index calls for a different fix than a storage-cost mismatch.

## 56. What is table partitioning?

Declarative partitioning routes rows to child tables using a partition key. Monthly event partitions can make retention cheap because an old partition can be detached or dropped as a unit. Queries benefit when they prune partitions. I choose granularity from retention, typical filter windows, and planning overhead, and check early whether required unique constraints can include the partition key.

## 57. Types of partitioning?

Range partitioning fits ordered intervals such as months. List partitioning fits named groups such as regions. Hash partitioning distributes keys across a chosen set of remainders. For time-based retention I favor range boundaries. For equality access by tenant I evaluate hash distribution and tenant skew, since one dominant tenant still maps to one hash partition. All three are local table organization within PostgreSQL.

## 58. What is partition pruning?

Partition pruning compares predicates against partition bounds and removes impossible partitions at planning or execution time. A half-open timestamp filter aligned with monthly boundaries gives the optimizer a direct comparison. Wrapping the timestamp in an incompatible expression may prevent pruning. I inspect subplans removed, actual loops, and planning time using the application’s parameterized query.

## 59. What is JSON vs JSONB?

json stores validated input text, preserving formatting, key order, and duplicate keys. jsonb stores a decomposed representation, supports indexing and containment, and keeps the last value for duplicate keys. I choose jsonb for queried attributes and typed columns for identifiers, constraints, and frequently joined values. For signed payloads I preserve the exact original bytes separately because reserialization can invalidate a signature.

## 60. How to index JSONB?

I choose the index from the actual operators. Default GIN jsonb_ops supports containment and key existence. jsonb_path_ops supports containment and selected JSONPath searches with different size and selectivity trade-offs, and lacks the key-existence operators. For WHERE payload->>'customer_id' = $1, a B-tree expression index on that extracted text can be smaller and more targeted than indexing the whole document.

## 61. JSONB operators?

The -> operator extracts JSON and ->> extracts text. @> tests containment, <@ tests the reverse, and ?, ?|, and ?& test top-level existence for one, any, or all supplied strings. For example, payload @> '{"status":"paid"}' matches a typed JSON shape. When comparing an extracted amount, I establish its numeric type explicitly because text ordering puts '100' before '20'.

## 62. What is jsonb_path_query?

jsonb_path_query returns a set of JSON values selected by a SQL/JSON path. For example, jsonb_path_query(payload, '$.items[*] ? (@.qty > 5).sku') emits a SKU for every qualifying item. One input row can produce several output rows. If the requirement is simply to filter orders containing a qualifying item, an existence test such as @? expresses that intent directly.

## 63. What are foreign data wrappers?

A foreign data wrapper presents external data as PostgreSQL foreign tables. postgres_fdw can push eligible filters, joins, and aggregates to a remote PostgreSQL server. I inspect the remote SQL in EXPLAIN VERBOSE and measure transferred rows and round trips. For a latency-critical endpoint, I weigh live federation and its remote failure dependency against a local replicated projection with explicit freshness.

## 64. What are materialized views?

A materialized view persists a query result. Reads are cheap between refreshes and reflect the last successful refresh. Core REFRESH recomputes the result. CONCURRENTLY allows ordinary reads during refresh and requires a populated view with a qualifying unique index on plain columns covering all rows. I set a freshness target, monitor refresh duration and failures, and prevent overlapping refresh schedules from building a queue.

## 65. What is full-text search?

PostgreSQL full-text search maps documents and queries to normalized lexemes using a language configuration. It supports matching, ranking, and highlighting. A GIN index on a maintained tsvector is a common design. I evaluate relevance on representative user searches, especially names, abbreviations, and multilingual text. Ranking, typo tolerance, and substring matching are distinct product requirements.

## 66. What is tsvector?

A tsvector holds distinct lexemes and can carry positions and weights. to_tsvector applies the selected parser and dictionaries. For article search I would weight titles more highly than bodies, handle nullable inputs with coalesce, and maintain the vector as content changes. I use an explicit language configuration so indexing and query normalization remain consistent.

## 67. What is tsquery?

A tsquery represents a Boolean or phrase expression over lexemes. The @@ operator matches it against a tsvector. I use plainto_tsquery for simple input, websearch_to_tsquery for forgiving search-box syntax, and to_tsquery for controlled advanced expressions. A shared language configuration matters because a differently stemmed query can miss an otherwise relevant document.

## 68. What are window functions?

Window functions compute across related rows while preserving each input row. PARTITION BY defines the group, ORDER BY defines sequence, and the frame determines which rows participate in a framed aggregate. For a running balance I specify a deterministic ordering and ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW. The default ordered frame includes peers, which can make tied transactions appear to increase the balance together.

## 69. What is ROW_NUMBER()?

ROW_NUMBER assigns consecutive numbers within each window partition. To choose the latest version of every order, I compute ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY changed_at DESC, version_id DESC) and filter for 1 in an outer query. The unique tie-breaker matters because two events can share a timestamp and an unstable winner undermines reproducibility.

## 70. What is RANK() vs DENSE_RANK()?

Both assign equal ranks to peers. For scores 100, 90, 90, 80, RANK yields 1, 2, 2, 4 and DENSE_RANK yields 1, 2, 2, 3. I ask whether “top three” means three distinct score levels, three competition places, or exactly three people. Those lead to DENSE_RANK, RANK, and ROW_NUMBER with a deterministic tie-breaker respectively.

## 71. What is LAG() and LEAD()?

LAG and LEAD return a value from an earlier or later row in the ordered partition. For device readings, value - LAG(value) OVER (PARTITION BY device_id ORDER BY observed_at, reading_id) measures the change since the previous recorded reading. A missing hour changes the interval. For a rate, I also compute elapsed time and account for resets and zero-duration intervals.

## 72. What are advisory locks?

Advisory locks coordinate cooperating clients using application-defined keys. For one settlement run per account I can take pg_try_advisory_xact_lock on an agreed key and let transaction completion release it. Session-scoped locks survive transaction boundaries and require care with pools. Every competing path must honor the same key convention. For a durable uniqueness rule I also use a database constraint.

## 73. What is LISTEN/NOTIFY?

LISTEN registers a session for a channel, and committed NOTIFY messages wake connected listeners. A disconnected listener has no replay cursor. For order processing, I write a durable outbox row in the business transaction and use NOTIFY to wake a worker that drains the table. A periodic scan handles missed wake-ups, and idempotent processing handles retries.

## 74. What is COPY command?

COPY streams batches between a table or query and a file or client connection. COPY FROM STDIN lets an application stream data without granting server-file access. For a large import I load a staging table, validate counts and rejected records, then merge using stable business keys. I size batches around transaction duration, WAL generation, standby lag, and restartability.

## 75. What is VACUUM ANALYZE?

VACUUM (ANALYZE) combines dead-version cleanup and visibility maintenance with collection of planner statistics. After a large delete it can both restore reusable space and correct estimates for the new distribution. After a bulk insert into a fresh table, an immediate ANALYZE alone may solve a bad-plan problem. I choose based on whether the immediate issue is cleanup, estimation, or both.

## 76. What is ANALYZE?

ANALYZE samples data to derive row-count and distribution estimates, including common values, histograms, and null fractions. When a plan badly underestimates a combination such as country and postal code, I check skew and correlation. A larger statistics target may improve a single column’s sample. Extended statistics followed by ANALYZE can describe dependencies or common combinations across columns.

## 77. What is autovacuum_naptime?

autovacuum_naptime influences how frequently the launcher schedules work for each database. It does not guarantee that a particular table gets vacuumed every minute. Table eligibility, worker availability, cost throttling, and existing work also matter. If one busy table falls behind, I examine its thresholds, last completion, and worker progress before shortening a cluster-wide scheduling interval.

## 78. What is lock monitoring?

I start with sessions waiting on locks and pg_blocking_pids(pid), then follow the chain to the root blocker. pg_stat_activity gives transaction age, application identity, state, and wait event. pg_locks adds lock modes and objects. An idle-in-transaction session can retain locks after its last statement finishes. Canceling a statement may leave the transaction open, so I establish the transaction owner and rollback impact before terminating a session.

## 79. Types of locks?

PostgreSQL has table, row, and advisory locks among others. A plain SELECT takes ACCESS SHARE on a table, which conflicts with ACCESS EXCLUSIVE. UPDATE takes ROW EXCLUSIVE on the table and locks affected rows. Despite its name, that table mode permits concurrent writers on other rows. A queued ACCESS EXCLUSIVE migration can also make later readers queue, so I use bounded lock waits for production DDL.

## 80. What is deadlock?

A deadlock is a cycle in the wait graph, for example two transfers locking accounts in opposite order. PostgreSQL checks after deadlock_timeout when a lock wait persists and aborts a victim transaction with SQLSTATE 40P01. I prevent recurring cycles with a consistent acquisition order and short transactions. The application retries the whole aborted transaction with bounded backoff and safe handling of external effects.

## 81. What is connection limit?

A role or database connection limit contains how many normal sessions it can consume. Examples are ALTER ROLE api CONNECTION LIMIT 40 and ALTER DATABASE appdb CONNECTION LIMIT 120. These are admission limits, so excess connections can fail. I coordinate them with pool sizing, migration identities, and reserved operational access. They do not by themselves limit active query CPU or memory.

## 82. What is transaction isolation levels?

PostgreSQL treats Read Uncommitted as Read Committed. Read Committed takes a new statement snapshot, so repeated reads can differ. Repeatable Read gives a stable transaction snapshot and prevents phantoms in PostgreSQL, but write skew is possible. Serializable additionally rules out committed outcomes inconsistent with a serial ordering. I choose from the business invariant, identify any explicit locking or constraints needed, and design retries where appropriate.

## 83. What is SERIALIZABLE isolation?

Serializable uses Serializable Snapshot Isolation to track dependencies and abort transactions when allowing them to commit could violate serial ordering. Consider two doctors who each see the other on call and independently remove themselves. Snapshot isolation can let both commit. Serializable can abort one with 40001. I rerun its whole transaction against a fresh snapshot and defer irreversible external effects until commit is known.

## 84. What is pg_stat_activity?

pg_stat_activity gives a live view of backends, including application name, state, transaction start, query start, and wait information. An active session can be waiting on a lock or I/O. For an idle session the query field describes its last statement. During an incident I separate pool backlog from database waits and use transaction age to find sessions that may retain locks or old snapshots.

## 85. What is pg_stat_user_tables?

pg_stat_user_tables exposes per-table scan and modification counts, estimated live and dead tuples, and vacuum and analyze history. I examine interval changes on the affected relation. Many sequential scans on a small lookup table can be healthy, while one scan of a huge fact table may dominate I/O. I relate statistics to table size and the specific workload before proposing an index.

## 86. What is CLUSTER command?

CLUSTER rewrites a table in an index’s order, improving heap locality for queries that retrieve ranges of nearby keys. Future writes gradually erode that order. The operation takes ACCESS EXCLUSIVE and needs workspace for the rewrite. I consider it for a mostly stable table with costly range scans and verify reduced heap reads after refreshing statistics.

## 87. What is REINDEX?

REINDEX reconstructs an index from its table. It can recover wasted space and address an index-local integrity problem. Conventional rebuilding blocks writes on the parent table. REINDEX CONCURRENTLY allows ordinary writes through most of the operation, with extra scans, disk use, and coordination waits. If corruption is suspected, I also investigate storage or collation changes and validate the rebuilt index.

## 88. What is pg_dump?

pg_dump exports a consistent logical snapshot of one database. A custom-format dump supports selective restoration with pg_restore. Directory format supports parallel dumping. I use logical dumps for portability, selective recovery, and some migrations. For a recovery commitment I time restore, index creation, and validation at production scale and account separately for roles, tablespaces, and changes made after the snapshot.

## 89. What is pg_dumpall?

pg_dumpall produces SQL for databases and cluster-wide objects such as roles and tablespaces. The databases are dumped separately, so an application spanning databases does not get one simultaneous snapshot. I often pair pg_dumpall --globals-only with per-database archive-format dumps to retain flexible restore options. I protect the globals dump because it can contain role password verifiers.

## 90. What is PITR?

PITR restores a physical base backup and replays an uninterrupted WAL sequence to a target time, transaction, LSN, or restore point. For an accidental deletion, I restore to a separate cluster just before the bad commit, verify business records, then reconcile affected rows while preserving later valid writes. I measure recovery time through application readiness and test that the archive really spans the requested target.

## 91. What is archive_mode?

archive_mode enables archiving of completed WAL segments through archive_command or archive_library. Success must mean a segment is safely retained. An archive failure can accumulate WAL locally, and missing archived segments can break a recovery chain. I monitor archive age, failure counts, disk runway, and periodic restores. I apply retention to compatible base backups and all WAL required to recover from them.

## 92. What is pg_stat_bgwriter?

On PostgreSQL 18, pg_stat_bgwriter reports background-writer activity such as buffers_clean and maxwritten_clean. Checkpoint counts and write and sync timing are in pg_stat_checkpointer. Older dashboards may expect the pre-17 layout. I compare interval deltas with pg_stat_io and storage latency to distinguish background cleaning pressure from checkpoint bursts or backends doing writes themselves. [Statistics views](https://www.postgresql.org/docs/18/monitoring-stats.html)

## 93. What is temp_buffers?

temp_buffers is a per-session limit for buffers used by temporary tables. It can be changed for a session only before that session first uses temporary tables, and buffers are allocated as needed. A sort spilling to a temporary file is controlled by work_mem. I identify which kind of temporary I/O is growing before changing either setting.

## 94. What is log_min_duration_statement?

log_min_duration_statement logs completed statements whose duration crosses a configured threshold. Zero logs all durations and minus one disables this threshold. It can identify individual slow executions and their time window. A statement still blocked will not yet appear as a completed slow statement, so I also check live waits. I control log volume, bind-value exposure, and access to the logs.

## 95. What is auto_explain?

auto_explain logs plans of statements meeting a duration threshold and can sample executions. It can be loaded in a diagnostic session or preloaded for broader coverage. With log_analyze enabled, timing instrumentation can add overhead even for statements that never reach the logging threshold. I start with targeted sampling and disable per-node timing when row counts and buffer evidence suffice. [auto_explain settings](https://www.postgresql.org/docs/18/auto-explain.html)

## 96. What is pg_stat_reset()?

pg_stat_reset() resets cumulative statistics for the current database. Shared components and some extensions have separate reset functions. Resetting also clears counters that influence automatic maintenance and breaks continuity for monitoring. I usually capture snapshots and subtract them across a known interval. When a reset is deliberate, I record its timestamp and reassess whether affected tables need ANALYZE.

## 97. What is VACUUM VERBOSE?

VACUUM (VERBOSE) emits a detailed account of vacuum work, including pages scanned and tuples removed or still awaiting cleanup. For an already running ordinary vacuum I inspect pg_stat_progress_vacuum. If repeated runs find many versions that cannot yet be removed, I check snapshot horizons, long transactions, and replication feedback before allocating more workers.

## 98. What is heap-only tuple (HOT)?

A HOT update can keep the new tuple version on the same heap page and reuse existing index entries through a version chain. It requires enough page space and no changes to columns referenced by ordinary non-summarizing indexes. Included and expression-index columns matter too. I compare HOT updates with total updates on a high-churn table before lowering fillfactor or adding an index to a frequently updated field.

## 99. What is visibility map?

The visibility map tracks all-visible and all-frozen bits for each heap page. An all-visible page lets an index-only scan trust tuple visibility without fetching the heap. An all-frozen page can be skipped during freeze work. Writes clear relevant bits and vacuum can restore them. A covering index can therefore behave very differently on a frequently updated partition and an immutable historical one.

## 100. What is pg_upgrade?

pg_upgrade moves a cluster between major versions by creating new system catalogs and reusing compatible user data files through copy, link, or supported clone modes. I rehearse with matching extension binaries and pg_upgrade --check, then time shutdown, upgrade, post-upgrade tasks, and application validation. In link mode, starting the new cluster makes the old linked cluster unsafe to restart. I arrange an independent rollback copy and a decision point before accepting new writes. [pg_upgrade procedure](https://www.postgresql.org/docs/18/pgupgrade.html)
