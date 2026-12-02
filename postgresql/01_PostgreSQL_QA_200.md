# PostgreSQL Expert Q&A — 200 Additional Questions

> **Scope:** These 200 questions cover topics **not** included in `01_PostgreSQL_QA.md` (the original 100).

---

## Data Types — Advanced

### 1. What are PostgreSQL array types?
**Answer:** Native one-dimensional or multi-dimensional arrays. Declare with `integer[]` or `text[][]`. Operators: `@>` (contains), `<@` (contained), `&&` (overlap), `||` (concat). Functions: `array_agg()`, `unnest()`, `array_length()`. Index with GIN.

### 2. What is the hstore data type?
**Answer:** Key-value store in a single column. Extension `CREATE EXTENSION hstore`. Operators: `->` (get value), `?` (key exists), `||` (merge). Indexable with GIN/GiST. Lighter alternative to JSONB for flat key-value data.

### 3. What are range types?
**Answer:** Represent value ranges: `int4range`, `numrange`, `tsrange`, `daterange`. Operators: `@>` (contains element), `&&` (overlap), `-|-` (adjacent). Constraints: `EXCLUDE USING gist (range WITH &&)` prevents overlaps. Custom ranges possible.

### 4. What is the enum type?
**Answer:** User-defined type with ordered set of values. `CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy')`. Stored as 4-byte OID internally. `ALTER TYPE ... ADD VALUE` to extend. Ordering matches declaration. Can't remove values directly.

### 5. What are composite types?
**Answer:** Structured types grouping multiple fields. `CREATE TYPE address AS (street text, city text, zip text)`. Every table automatically defines a composite type. Used in function returns, columns, arrays.

### 6. What is the domain type?
**Answer:** Named type with constraints built on base type. `CREATE DOMAIN email AS text CHECK (VALUE ~ '^.+@.+$')`. Reusable validation across tables. `ALTER DOMAIN` to add/modify constraints.

### 7. What is the UUID type?
**Answer:** 128-bit universally unique identifier. `uuid-ossp` or `pgcrypto` extension for generation. `gen_random_uuid()` (built-in PG 13+). Good for distributed IDs. Indexable with B-tree. 36-character text representation.

### 8. What is the CIDR/INET type?
**Answer:** Network address types. `inet`: host address with optional subnet. `cidr`: network address. Operators: `<<` (contained), `>>=` (contains or equals). Functions: `host()`, `masklen()`, `network()`. Indexable with GiST.

### 9. What is the macaddr type?
**Answer:** Stores MAC addresses (6 or 8 bytes). `macaddr` (6-byte) and `macaddr8` (8-byte EUI-64). Supports sorting, comparison. Input formats: `08:00:2b:01:02:03`, `08-00-2b-01-02-03`.

### 10. What is the interval type?
**Answer:** Represents time duration. `INTERVAL '1 year 2 months 3 days 4 hours'`. Arithmetic with timestamps. `justify_interval()` normalizes. Fields: years, months, days, hours, minutes, seconds. ISO 8601 format supported.

### 11. What is the bytea type?
**Answer:** Binary string storage. Two escape formats: hex (default) and escape. Functions: `encode()`, `decode()`, `octet_length()`. Used for small binary data. For large binary, prefer Large Objects.

### 12. What is the bit/varbit type?
**Answer:** Fixed or variable-length bit strings. `bit(8)`, `bit varying(64)`. Bitwise operators: `&`, `|`, `#` (XOR), `~` (NOT), `<<`, `>>`. Used for flags, bitmasks, permissions.

### 13. What is the money type?
**Answer:** Currency amount with locale-aware formatting. Fixed precision. Limited: locale-dependent output, no currency code. Better alternative: `numeric(12,2)` with application-level formatting.

### 14. What is the xml type?
**Answer:** Stores well-formed XML. Functions: `xpath()`, `xmlparse()`, `xmlserialize()`, `xmlelement()`. Validates on input. XPath queries. Less common now vs JSONB. Use when XML interchange required.

### 15. What is the pg_lsn type?
**Answer:** Log Sequence Number — position in WAL stream. 64-bit, displayed as `16/3002D50`. Used in replication monitoring, WAL management. Compare with `<`, `>`, `-` (difference in bytes).

---

## PL/pgSQL & Stored Procedures

### 16. What is PL/pgSQL?
**Answer:** PostgreSQL's procedural language. Block structure: `DECLARE`, `BEGIN`, `EXCEPTION`, `END`. Variables, loops, conditionals, cursors. Used in functions and procedures. Compiled and cached per session.

### 17. Function vs Procedure in PostgreSQL?
**Answer:** Functions: return values, usable in SQL, run in single transaction. Procedures (PG 11+): `CREATE PROCEDURE`, called with `CALL`, can manage transactions (`COMMIT`/`ROLLBACK` inside). Use procedures for multi-transaction logic.

### 18. What are trigger functions?
**Answer:** PL/pgSQL functions returning `trigger` type. Access `NEW`, `OLD`, `TG_OP`, `TG_TABLE_NAME`. `RETURN NEW` to proceed, `RETURN NULL` to cancel. Used for audit, validation, derived data.

### 19. What is SECURITY DEFINER vs SECURITY INVOKER?
**Answer:** `SECURITY DEFINER`: function runs with owner's privileges (like setuid). `SECURITY INVOKER` (default): runs with caller's privileges. Definer enables controlled privilege escalation. Set `search_path` in definer functions.

### 20. What are variadic functions?
**Answer:** Accept variable number of arguments. `CREATE FUNCTION f(VARIADIC arr integer[])`. Called as `f(1,2,3)` or `f(VARIADIC ARRAY[1,2,3])`. Arguments collected into array parameter.

### 21. What is the RETURNS TABLE syntax?
**Answer:** Functions returning result sets. `RETURNS TABLE(id int, name text)` with `RETURN QUERY SELECT ...`. Alternative to `RETURNS SETOF`. Defines inline row type.

### 22. What are anonymous code blocks?
**Answer:** `DO $$ BEGIN ... END $$;` — execute PL/pgSQL without creating function. One-time execution. No return value. Useful for migrations, ad-hoc procedural logic.

### 23. What is cursor handling in PL/pgSQL?
**Answer:** `DECLARE cur CURSOR FOR SELECT ...`. `OPEN`, `FETCH`, `CLOSE`. `FOR rec IN cur LOOP`. Scrollable cursors. `MOVE` to skip rows. Useful for processing large result sets row by row.

### 24. What is exception handling in PL/pgSQL?
**Answer:** `EXCEPTION WHEN unique_violation THEN ...`. Named conditions: `division_by_zero`, `no_data_found`, `too_many_rows`. `SQLSTATE` codes. Creates subtransaction (savepoint) — performance overhead per block.

### 25. What are polymorphic functions?
**Answer:** Use `anyelement`, `anyarray`, `anycompatible` pseudo-types. Function adapts to input type. `CREATE FUNCTION first_elem(anyarray) RETURNS anyelement`. Enables generic, type-safe functions.

### 26. What is PL/Python?
**Answer:** Write PostgreSQL functions in Python. `CREATE EXTENSION plpython3u` (untrusted). Access to Python libraries (pandas, numpy). `plpy.execute()` for SQL. Useful for data science operations inside the database.

### 27. What is PL/Perl?
**Answer:** Perl procedural language. Trusted (`plperl`) and untrusted (`plperlu`). Strong regex capabilities. `spi_exec_query()` for SQL. `$_TD` for trigger data.

### 28. What is PL/v8?
**Answer:** JavaScript (V8 engine) inside PostgreSQL. Write functions in JS. JSON manipulation, complex logic. Community extension, not bundled. Good for teams with JS expertise.

---

## Triggers & Event Triggers

### 29. What are row-level vs statement-level triggers?
**Answer:** `FOR EACH ROW`: fires once per affected row, access NEW/OLD. `FOR EACH STATEMENT`: fires once per statement, no row access. Row triggers for validation/audit, statement triggers for batch post-processing.

### 30. What is BEFORE vs AFTER trigger?
**Answer:** `BEFORE`: can modify NEW or cancel operation (RETURN NULL). `AFTER`: row already committed, used for audit/side-effects. `BEFORE` triggers can modify data; `AFTER` triggers see final state.

### 31. What is INSTEAD OF trigger?
**Answer:** Defined on views to make them updatable. Intercepts INSERT/UPDATE/DELETE on view. Must handle underlying table operations. Provides full control over view modifications.

### 32. What are transition tables in triggers?
**Answer:** PG 10+ `REFERENCING OLD TABLE AS o NEW TABLE AS n`. Access all affected rows as tables. Statement-level triggers only. Efficient for batch processing: audit entire changeset in one trigger call.

### 33. What is trigger ordering?
**Answer:** Multiple triggers on same event fire alphabetically by name. `BEFORE` triggers first, then operation, then `AFTER`. Each trigger can modify NEW (BEFORE) and see previous trigger's changes.

### 34. What are event triggers?
**Answer:** Fire on DDL events: `ddl_command_start`, `ddl_command_end`, `table_rewrite`, `sql_drop`. `CREATE EVENT TRIGGER`. Used for DDL auditing, preventing schema changes, custom logging.

### 35. What is the pg_event_trigger_ddl_commands() function?
**Answer:** Returns details of DDL commands in `ddl_command_end` event triggers. Columns: `objtype`, `schema_name`, `object_identity`, `command_tag`. Enables fine-grained DDL auditing.

### 36. How to disable triggers temporarily?
**Answer:** `ALTER TABLE t DISABLE TRIGGER trigger_name` or `ALL`. Re-enable with `ENABLE`. Session-level: `SET session_replication_role = replica` disables non-replica triggers. Useful for bulk loads.

---

## Rules System

### 37. What is the PostgreSQL rule system?
**Answer:** Query rewrite mechanism. `CREATE RULE` transforms queries before execution. `ON SELECT/INSERT/UPDATE/DELETE`. `DO INSTEAD` replaces, `DO ALSO` adds. Powers updatable views internally. Generally prefer triggers for DML.

### 38. Rules vs Triggers?
**Answer:** Rules rewrite queries at parse time; triggers fire at execution. Rules can't access per-row data easily. Rules better for query redirection. Triggers preferred for row-level logic, have better exception handling.

---

## Extensions Ecosystem

### 39. What is the PostgreSQL extension system?
**Answer:** Packaging mechanism for add-on features. `CREATE EXTENSION name`. Manages SQL objects, versioning, dependencies. `pg_available_extensions` lists installable. `ALTER EXTENSION UPDATE` for upgrades.

### 40. What is PostGIS?
**Answer:** Geospatial extension. Geometry/geography types, spatial indexes (GiST/SP-GiST), functions (ST_Distance, ST_Contains, ST_Buffer). Raster support. Routing (pgRouting). Industry standard for geospatial databases.

### 41. What is pg_trgm?
**Answer:** Trigram-based similarity matching. `similarity()`, `%` operator. GIN/GiST indexes for LIKE/ILIKE and similarity. Excellent for fuzzy search, typo-tolerant queries. `show_trgm()` shows trigrams.

### 42. What is pgvector?
**Answer:** Vector similarity search extension. `vector` type for embeddings. Operators: `<->` (L2), `<=>` (cosine), `<#>` (inner product). IVFFlat and HNSW indexes. Essential for AI/ML applications, semantic search.

### 43. What is TimescaleDB?
**Answer:** Time-series extension. Hypertables auto-partition by time. Continuous aggregates (materialized views refreshed incrementally). Compression. Data retention policies. Seamless SQL interface. Open-source and licensed editions.

### 44. What is Citus?
**Answer:** Distributed PostgreSQL extension (now Microsoft). Shards tables across nodes. Distributed queries, joins, transactions. Reference tables replicated everywhere. Scales writes horizontally. Open-source.

### 45. What is pg_partman?
**Answer:** Partition management extension. Automates creation/maintenance of time or serial partitions. Retention policies, sub-partitioning. `run_maintenance()` for automation. Simpler than manual DDL.

### 46. What is pg_cron?
**Answer:** Job scheduler extension. Cron-style scheduling inside PostgreSQL. `SELECT cron.schedule('nightly-vacuum', '0 3 * * *', 'VACUUM')`. Runs in database context. Alternative to OS cron for DB tasks.

### 47. What is pgBadger?
**Answer:** Log analyzer for PostgreSQL. Generates detailed HTML reports: slow queries, connections, locks, checkpoints, temp files. Parses CSV/syslog/stderr formats. Essential for performance audits.

### 48. What is pg_repack?
**Answer:** Online table reorganization without exclusive locks. Removes bloat from tables and indexes. Works by creating shadow table + triggers. Alternative to `VACUUM FULL` without downtime.

### 49. What is pglogical?
**Answer:** Logical replication extension (pre-PG10 and advanced features). Selective table/row/column replication. Conflict resolution. Cross-version support. Bidirectional replication. More features than built-in logical replication.

### 50. What is pg_stat_kcache?
**Answer:** Extension tracking OS-level I/O statistics (reads, writes, CPU time) per query. Pairs with `pg_stat_statements`. Shows physical I/O vs cache hits. Identifies truly I/O-bound queries.

### 51. What is pghero?
**Answer:** Performance dashboard for PostgreSQL. Shows slow queries, index usage, space usage, connections. Web UI. Often used as Rails gem or standalone. Quick health overview.

### 52. What is pgpool-II?
**Answer:** Middleware providing connection pooling, load balancing, replication, and query caching. More feature-rich than PgBouncer but heavier. Read/write splitting with replication awareness.

### 53. What is pg_hint_plan?
**Answer:** Extension for query plan hints. `/*+ SeqScan(t) */`, `/*+ IndexScan(t idx) */`, `/*+ HashJoin(a b) */`. Overrides planner decisions. Useful when planner chooses suboptimal plan. Not built-in.

### 54. What is pgAudit?
**Answer:** Detailed session/object audit logging. Logs SELECT, DML, DDL per object. Configurable per role. Uses standard PostgreSQL logging. More granular than `log_statement`. Compliance requirement tool.

### 55. What is pg_stat_monitor?
**Answer:** Enhanced version of `pg_stat_statements` by Percona. Bucket-based time histograms, query plan tracking, top query tracking. More detailed per-query analysis than pg_stat_statements.

---

## Logical Decoding & Change Data Capture

### 56. What is logical decoding?
**Answer:** Infrastructure for extracting row-level changes from WAL. Requires `wal_level = logical` and replication slot. Output plugins transform WAL to desired format. Foundation for CDC, logical replication.

### 57. What is an output plugin?
**Answer:** Transforms decoded WAL changes into specific format. Built-in: `pgoutput` (logical replication protocol). Others: `wal2json` (JSON), `test_decoding` (text). Custom plugins possible via C API.

### 58. What is wal2json?
**Answer:** Output plugin producing JSON from WAL changes. Each transaction becomes JSON with old/new values. Used for CDC pipelines. Compatible with Debezium, Kafka Connect.

### 59. What is Debezium with PostgreSQL?
**Answer:** CDC platform using logical decoding. Captures row changes → Kafka topics. Uses `pgoutput` or `decoderbufs` plugin. Near real-time streaming. Schema change tracking. Used for event sourcing, data synchronization.

### 60. What is a publication?
**Answer:** Defines which tables/operations to publish for logical replication. `CREATE PUBLICATION mypub FOR TABLE t1, t2`. `FOR ALL TABLES`. Filter: `WHERE (country = 'US')` (PG 15+). Column lists (PG 15+).

### 61. What is a subscription?
**Answer:** Connects to publication on another server. `CREATE SUBSCRIPTION mysub CONNECTION '...' PUBLICATION mypub`. Creates replication slot. Applies changes via logical replication worker.

### 62. What are publication column lists?
**Answer:** PG 15+: publish only specific columns. `CREATE PUBLICATION p FOR TABLE t (id, name, email)`. Reduces data transfer. Privacy: exclude sensitive columns from replication.

### 63. What are publication row filters?
**Answer:** PG 15+: filter rows in publications. `FOR TABLE t WHERE (status = 'active')`. Only matching rows replicated. Reduces network, storage on subscriber. Evaluated on publisher.

---

## Advanced Query Optimization

### 64. What is JIT compilation in PostgreSQL?
**Answer:** Just-In-Time compilation (PG 11+) using LLVM. Compiles expressions, tuple deforming, aggregations to native code. Benefits long-running analytical queries. `jit = on`, `jit_above_cost`. Overhead for short queries.

### 65. What are prepared statements?
**Answer:** Parse once, execute many: `PREPARE stmt AS SELECT ... WHERE id = $1`. `EXECUTE stmt(42)`. Avoids repeated parsing/planning. Connection-scoped. Drivers manage automatically (PQprepare).

### 66. What is generic vs custom plan?
**Answer:** Prepared statements use custom plan (parameter-specific) for first 5 executions, then choose generic (parameterless) if cost similar. `plan_cache_mode` controls: `auto`, `force_custom_plan`, `force_generic_plan`.

### 67. What is the query planner cost model?
**Answer:** Planner estimates cost using: `seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, `cpu_index_tuple_cost`, `cpu_operator_cost`. Costs are arbitrary units. Tuning these affects plan choices. Compare with EXPLAIN costs.

### 68. What is genetic query optimizer (GEQO)?
**Answer:** Used for joins with many tables (default >12). Genetic algorithm approximates best join order. Avoids exponential planning time. `geqo_threshold` controls activation. May find suboptimal plans.

### 69. What is a subplan?
**Answer:** Subquery evaluated during outer query execution. `SubPlan` in EXPLAIN means correlated subquery re-executed per row. Performance concern. Convert to JOIN or lateral join when possible.

### 70. What is enable_seqscan/enable_indexscan?
**Answer:** Planner switches to discourage (not disable) specific scan types. `SET enable_seqscan = off` raises seqscan cost. Useful for testing plan alternatives. Never use in production permanently.

### 71. What is a Materialize node in EXPLAIN?
**Answer:** Stores intermediate results in memory/disk for reuse. Appears with nested loops, CTEs, subplans. Caches result set to avoid re-execution. Memory estimate shown in plan output.

### 72. What is a Hash node in EXPLAIN?
**Answer:** Builds in-memory hash table for hash joins or hash aggregation. `Hash` + `Hash Join` in plan. Spills to disk if exceeds `work_mem`. `Batches` > 1 indicates disk spill.

### 73. What is query parallelism control?
**Answer:** `max_parallel_workers_per_gather` (per-query), `max_parallel_workers` (total), `max_parallel_maintenance_workers` (index builds). `min_parallel_table_scan_size`, `min_parallel_index_scan_size` control thresholds. `parallel_setup_cost`, `parallel_tuple_cost`.

### 74. What is partition-wise join?
**Answer:** PG 11+: join matching partitions directly instead of whole tables. `enable_partitionwise_join = on`. Significant performance for joining partitioned tables on partition key. Higher planning time.

### 75. What is partition-wise aggregate?
**Answer:** PG 11+: aggregate per partition then combine. `enable_partitionwise_aggregate = on`. Parallel-friendly. Reduces data shuffling. Enabled separately from partition-wise join.

### 76. What is the Incremental Sort optimization?
**Answer:** PG 13+: if data partially sorted (e.g., by first column), sort remaining columns incrementally. Uses less memory. Combines with index scan on leading column. Automatic when applicable.

### 77. What is the Memoize node?
**Answer:** PG 14+: caches results of parameterized nested loop inner side. Hash-based cache on join keys. Avoids re-execution for repeated parameter values. Shown as `Memoize` in EXPLAIN. `Cache Hits/Misses` stats.

### 78. What is plan caching with pg_prepared_statements?
**Answer:** View showing all prepared statements in current session: name, statement, parameter types, generic/custom plan choice. Monitor with: `SELECT * FROM pg_prepared_statements`.

---

## Advanced Partitioning

### 79. What is sub-partitioning?
**Answer:** Partitions of partitions. Range by year → List by region. Each leaf partition is a separate table. Deeper hierarchy = more partition pruning granularity. Use judiciously — complexity increases.

### 80. What is default partition?
**Answer:** `CREATE TABLE t_default PARTITION OF t DEFAULT`. Catches rows matching no defined partition. Required for INSERT safety. Must split default when adding new partitions. PG 11+.

### 81. What is partition detach/attach?
**Answer:** `ALTER TABLE t DETACH PARTITION p`. `ALTER TABLE t ATTACH PARTITION p FOR VALUES ...`. `DETACH CONCURRENTLY` (PG 14+) avoids blocking. Used for data archival, partition swapping.

### 82. What is partition pruning at execution time?
**Answer:** Runtime partition pruning (PG 11+) with parameterized queries. `enable_partition_pruning = on`. Pruning happens at execution, not just planning. Benefits prepared statements and parameterized queries.

### 83. How to handle partitioned table indexes?
**Answer:** PG 11+: indexes on partitioned table auto-created on all partitions. `CREATE INDEX ON parent_table (col)`. Unique indexes must include partition key. Index maintenance per partition.

### 84. What are partitioned table foreign keys?
**Answer:** PG 12+: foreign keys referencing partitioned tables. PG 11: FK on partitions individually. Full support for cascading actions. Both referencing and referenced tables can be partitioned.

---

## Connection Management & Internals

### 85. What is the postmaster process?
**Answer:** Main PostgreSQL server process. Listens for connections, forks backend processes. Manages shared memory, background workers. PID stored in `postmaster.pid`. Restarts backends on crash.

### 86. What is a backend process?
**Answer:** One process per client connection. Handles query parsing, planning, execution. Own memory context. Connected to shared buffers. Visible in `pg_stat_activity`. Terminable with `pg_terminate_backend()`.

### 87. What is the background writer?
**Answer:** `bgwriter` process writes dirty shared buffers to disk. Reduces checkpoint spike. `bgwriter_delay`, `bgwriter_lru_maxpages` control frequency. Smooths I/O load.

### 88. What is the checkpointer process?
**Answer:** Writes all dirty buffers at checkpoint. Triggered by `checkpoint_timeout` or `max_wal_size`. `checkpoint_completion_target` spreads writes. Checkpoints enable WAL recycling, recovery start point.

### 89. What is the WAL writer?
**Answer:** Background process flushing WAL from shared buffers to disk. `wal_writer_delay` controls frequency (default 200ms). Reduces fsync overhead by batching. Works with `synchronous_commit`.

### 90. What is the autovacuum launcher?
**Answer:** Daemon starting autovacuum worker processes. Checks tables against thresholds. `autovacuum_max_workers` limits concurrent workers. Launcher wakes every `autovacuum_naptime`.

### 91. What is the logical replication launcher?
**Answer:** Background process managing logical replication workers (apply workers and tablesync workers). One per subscription. Restarts workers on failure.

### 92. What is pg_cancel_backend() vs pg_terminate_backend()?
**Answer:** `pg_cancel_backend(pid)`: cancels current query (SIGINT). `pg_terminate_backend(pid)`: kills connection (SIGTERM). Cancel is gentler. Terminate closes connection entirely. Require `pg_signal_backend` role or superuser.

### 93. What is idle_in_transaction_session_timeout?
**Answer:** Auto-terminates sessions idle in transaction too long. Prevents lock holding, transaction ID wraparound. `SET idle_in_transaction_session_timeout = '5min'`. PG 9.6+. Essential for connection hygiene.

### 94. What is statement_timeout?
**Answer:** Auto-cancels statements exceeding duration. `SET statement_timeout = '30s'`. Per-session or per-role. Prevents runaway queries. Different from `lock_timeout` (waiting for locks only).

### 95. What is lock_timeout?
**Answer:** Maximum wait time for acquiring locks. `SET lock_timeout = '5s'`. Prevents DDL/DML from blocking indefinitely. Returns error on timeout. Combine with retry logic.

---

## System Catalogs & Information Schema

### 96. What is the system catalog?
**Answer:** Internal tables describing database objects. `pg_class` (tables/indexes), `pg_attribute` (columns), `pg_namespace` (schemas), `pg_proc` (functions), `pg_index` (indexes). Queried like regular tables. Foundation of `information_schema`.

### 97. What is pg_class?
**Answer:** Catalog of all relations: tables (`r`), indexes (`i`), sequences (`S`), views (`v`), materialized views (`m`), composite types (`c`), TOAST tables (`t`), foreign tables (`f`). Key columns: `relname`, `relkind`, `reltuples`, `relpages`.

### 98. What is pg_attribute?
**Answer:** Column metadata for all tables. `attname`, `atttypid`, `attnum`, `attnotnull`, `atthasdef`. Negative `attnum` for system columns (ctid, xmin, etc.). Join with `pg_class` for table context.

### 99. What is pg_namespace?
**Answer:** Schema catalog. `nspname` is schema name. Default `public`. System schemas: `pg_catalog`, `pg_toast`, `information_schema`. Each schema contains tables, functions, types, operators.

### 100. What is pg_proc?
**Answer:** Function/procedure catalog. `proname`, `proargtypes`, `prosrc` (source code for PL/pgSQL), `prolang`, `provolatile` (i/s/v for immutable/stable/volatile). Used by planner for optimization decisions.

### 101. What is pg_depend?
**Answer:** Object dependency tracking. Prevents dropping objects with dependents. Types: NORMAL, AUTO, INTERNAL. `DROP ... CASCADE` follows dependencies. `pg_shdepend` for shared objects (roles).

### 102. What is the information_schema?
**Answer:** SQL-standard schema of views. `tables`, `columns`, `table_constraints`, `routines`, `views`. Portable across databases. Slower than querying pg_catalog directly. Missing PostgreSQL-specific features.

### 103. What is pg_settings?
**Answer:** View of all configuration parameters. `name`, `setting`, `unit`, `source`, `context`. `context` determines when changeable: `postmaster` (restart), `sighup` (reload), `user` (SET). Better than `SHOW`.

### 104. What is pg_stat_user_indexes?
**Answer:** Index usage statistics. `idx_scan` (number of scans), `idx_tup_read`, `idx_tup_fetch`. Identify unused indexes (`idx_scan = 0`). Monitor after index creation to verify usage.

### 105. What is pg_stat_progress_vacuum?
**Answer:** Real-time vacuum progress. Shows phase, heap blocks scanned/vacuumed, index vacuum count, dead tuples. PG 9.6+. Similar progress views for `CREATE INDEX`, `CLUSTER`, `COPY`, `ANALYZE`.

---

## Advanced Monitoring

### 106. What are wait events?
**Answer:** PG 9.6+: `pg_stat_activity.wait_event_type` and `wait_event` show what process is waiting for. Types: `LWLock`, `Lock`, `BufferPin`, `IO`, `Activity`, `Client`. Critical for diagnosing performance bottlenecks.

### 107. What is pg_stat_wal?
**Answer:** PG 14+: WAL generation statistics. `wal_records`, `wal_bytes`, `wal_buffers_full`, `wal_write`, `wal_sync`. Monitor WAL write rates and buffer effectiveness.

### 108. What is pg_stat_io?
**Answer:** PG 16+: I/O statistics by backend type, object type, context. Tracks reads, writes, extends, fsyncs, hits. Granular I/O analysis replacing/complementing `pg_stat_bgwriter`.

### 109. What is pg_stat_database?
**Answer:** Database-wide statistics: transactions committed/rolled back, blocks read/hit, tuples returned/fetched/inserted/updated/deleted, temp files/bytes, deadlocks, block read time.

### 110. What is pg_stat_replication?
**Answer:** Replication status per standby: `sent_lsn`, `write_lsn`, `flush_lsn`, `replay_lsn`. Calculate lag: `sent_lsn - replay_lsn`. `state`: startup, catchup, streaming, backup. Essential for replication monitoring.

### 111. What is pg_stat_subscription?
**Answer:** Logical subscription status. Shows last received LSN, last committed LSN, worker PID. One row per subscription. Monitor for replication health.

### 112. What is pg_stat_slru?
**Answer:** PG 13+: Simple LRU (SLRU) cache statistics. Tracks clog, multixact, notify, subtrans, commit_ts buffers. Monitor for cache misses indicating potential performance issues.

### 113. What is pg_stat_archiver?
**Answer:** WAL archiving stats: last archived WAL, count, last failure. Monitor for archiving lag. Essential for PITR readiness. Alert on `failed_count` increases.

### 114. What is pg_buffercache?
**Answer:** Extension showing shared buffer contents. Each buffer: relation, fork, block number, dirty/valid flags, usage count, pin count. Diagnose buffer pool usage, identify hot tables.

---

## High Availability

### 115. What is Patroni?
**Answer:** HA framework for PostgreSQL using distributed consensus (etcd/ZooKeeper/Consul). Automatic failover, leader election. REST API for management. Production-standard HA solution. Handles fencing, timeline management.

### 116. What is pg_auto_failover?
**Answer:** Citus-developed HA extension. Monitor node observes primary/secondary. Automatic failover. Simpler than Patroni for small setups. `pg_autoctl` CLI. Supports synchronous replication.

### 117. What is repmgr?
**Answer:** Replication manager: setup, monitoring, failover. `repmgr standby clone/register/promote/follow`. Event notifications. Witness servers for split-brain prevention. Widely used, mature tool.

### 118. What is split-brain?
**Answer:** Both nodes believe they're primary. Causes data divergence. Prevention: fencing (STONITH), witness nodes, quorum. Patroni uses DCS lease. pg_auto_failover uses monitor consensus.

### 119. What is timeline in PostgreSQL?
**Answer:** Identifies WAL history branch after failover/recovery. Incremented on promotion. Prevents mixing WAL from different branches. `pg_control` stores current timeline. Standby follows primary's timeline.

### 120. What is pg_rewind?
**Answer:** Re-synchronizes diverged server (old primary) with new primary. Copies only changed blocks. Much faster than full rebuild. Requires `wal_log_hints = on` or checksums. PG 9.5+.

### 121. What is pg_isready?
**Answer:** CLI utility checking server connection readiness. Returns exit code: 0 (accepting), 1 (rejecting), 2 (no response), 3 (no attempt). Used in health checks, scripts, container readiness probes.

### 122. What is failover slot?
**Answer:** Logical replication slot preserved across failover. PG 17+: native support. Earlier: `pg_failover_slots` extension. Prevents replication breaks after primary switchover.

---

## Backup & Recovery — Advanced

### 123. What is continuous archiving?
**Answer:** WAL files archived continuously to storage. `archive_mode = on`, `archive_command = 'cp %p /archive/%f'`. Enables PITR. Combined with base backup for complete recovery. pgBackRest, barman for production.

### 124. What is pgBackRest?
**Answer:** Advanced backup solution. Parallel backup/restore, compression (zstd/lz4), encryption, retention policies, delta backup, backup from standby, S3/Azure/GCS storage, repo encryption. Production standard.

### 125. What is Barman?
**Answer:** Backup and Recovery Manager by EDB. SSH or streaming backup. Retention policies, catalog management, parallel restore, geo-redundancy, cloud storage. Hook scripts for automation.

### 126. What is incremental backup?
**Answer:** PG 17+: native incremental backup with `pg_basebackup --incremental`. Only changed blocks since last backup. Requires WAL summarizer. `pg_combinebackup` to reconstruct full backup.

### 127. What is pg_verifybackup?
**Answer:** PG 13+: verifies backup integrity. Checks backup manifest (checksums of all files). Validates backup completeness. Run after `pg_basebackup`. Ensures backup is restorable.

### 128. What is recovery_target in recovery?
**Answer:** Controls PITR stop point. `recovery_target_time`, `recovery_target_xid`, `recovery_target_lsn`, `recovery_target_name` (restore point). `recovery_target_action`: pause, promote, shutdown.

### 129. What is pg_start_backup() / pg_stop_backup()?
**Answer:** (Pre-PG 15) Marks backup start/end for file-system backups. PG 15+ renamed to `pg_backup_start()`/`pg_backup_stop()`. Ensures consistent backup with WAL. Non-exclusive mode recommended.

### 130. What is a restore point?
**Answer:** Named WAL position: `SELECT pg_create_restore_point('before_deploy')`. Recovery target: `recovery_target_name = 'before_deploy'`. Useful for marking deployment boundaries.

---

## Advanced Security

### 131. What is column-level privileges?
**Answer:** Grant on specific columns: `GRANT SELECT(name, email) ON users TO reader`. `GRANT UPDATE(status) ON orders TO clerk`. Fine-grained access. Combine with RLS for complete security.

### 132. What is schema-level security?
**Answer:** `REVOKE ALL ON SCHEMA public FROM PUBLIC` (remove default access). `GRANT USAGE ON SCHEMA app TO role`. Separate schemas per security domain. `search_path` controls visibility.

### 133. What is the principle of least privilege in PostgreSQL?
**Answer:** Application role: only DML on needed tables. Separate DDL role (migrations). No superuser for applications. Column-level grants. RLS for row filtering. Schema isolation.

### 134. What is password profiles?
**Answer:** PG 16+: `passwordcheck` module enforces complexity. `password_encryption = scram-sha-256`. Third-party: `credcheck` extension for password expiration, reuse prevention, complexity rules.

### 135. What is certificate-based authentication?
**Answer:** Client presents SSL certificate. `pg_hba.conf`: `hostssl db user IP cert`. `clientcert=verify-full`. Maps certificate CN to database role. Strongest authentication method.

### 136. What is LDAP authentication?
**Answer:** `pg_hba.conf`: `host db user IP ldap ldapserver=... ldapbasedn=...`. Simple bind or search+bind modes. Integrates with Active Directory. No authorization (only authentication).

### 137. What is GSSAPI/Kerberos authentication?
**Answer:** Single sign-on with Kerberos. `pg_hba.conf`: `host db user IP gss`. Maps Kerberos principals to roles with `pg_ident.conf`. Encrypted connection. Enterprise SSO integration.

### 138. What is pg_permissions?
**Answer:** Extension for auditing privileges. Shows effective permissions on objects. Compares actual vs intended permissions. Identifies privilege drift. Useful for security audits.

### 139. What are predefined roles?
**Answer:** PG built-in roles: `pg_read_all_data`, `pg_write_all_data` (PG 14+), `pg_monitor`, `pg_signal_backend`, `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program`. Grant instead of superuser.

### 140. What is pg_read_all_data?
**Answer:** PG 14+ predefined role. Grants SELECT on all tables/views/sequences in all schemas. Read-only access without per-table GRANTs. Useful for monitoring, reporting, backup roles.

---

## Performance Internals

### 141. What is the buffer ring?
**Answer:** Small buffer allocation for sequential scans, VACUUM, bulk writes. Prevents large scans from evicting useful cached data. Sequential scan ring: 256KB. Protects shared buffer cache.

### 142. What is the relation cache?
**Answer:** Per-backend cache of table/index metadata (pg_class, pg_attribute). Avoids repeated catalog lookups. Invalidated on DDL. `DISCARD ALL` clears. Memory proportional to tables accessed.

### 143. What is the catalog cache?
**Answer:** Per-backend cache for system catalog tuples. CatCache and SysCache implementations. Invalidation messages via shared memory. Lookup by OID or name. Performance critical for function calls.

### 144. What is the free space map (FSM)?
**Answer:** Tracks available space in each table page. VACUUM updates FSM. INSERT consults FSM for placement. Stored as fork file (`_fsm`). Enables reuse of space from deleted rows.

### 145. What is the ctid?
**Answer:** Physical tuple identifier: `(page_number, item_number)`. Changes after VACUUM or UPDATE. Not stable for application use. Used internally for HOT chains, TID scans.

### 146. What is a TID scan?
**Answer:** Direct access by physical tuple ID (ctid). Fastest possible single-row access. Shown as `Tid Scan` in EXPLAIN. Used internally. Rarely in application queries.

### 147. What is the system column xmin?
**Answer:** Transaction ID that created the tuple version. Used by MVCC visibility check. Combined with `xmax` (deleting/locking XID), `cmin/cmax` (command IDs within transaction). Hidden columns.

### 148. What is the oversized-page problem?
**Answer:** PostgreSQL uses fixed 8KB pages (configurable at compile time). Rows spanning multiple pages handled by TOAST. Large indexes may need larger `maintenance_work_mem`. Page size affects alignment waste.

### 149. What is huge pages?
**Answer:** OS feature reducing TLB misses for large `shared_buffers`. `huge_pages = on/try/off`. Linux: configure `vm.nr_hugepages`. 2MB or 1GB pages. Significant improvement for large memory configs.

### 150. What is full_page_writes?
**Answer:** Writes entire page to WAL on first modification after checkpoint. Prevents partial page writes (torn pages). Default on. Disabling saves WAL space but risks corruption on crash.

---

## Advanced Replication

### 151. What is logical replication conflict handling?
**Answer:** INSERT conflicts: unique violation → subscriber stops (requires manual resolution). UPDATE/DELETE on missing row: skipped with warning. PG 15+: `disable_on_error` option. No automatic conflict resolution yet.

### 152. What is bidirectional replication?
**Answer:** Both nodes publish and subscribe to each other. Risk: infinite loops (use `REPLICA IDENTITY` and origin tracking). pglogical supports BDR (Bidirectional Replication). EDB BDR for enterprise.

### 153. What is REPLICA IDENTITY?
**Answer:** Determines what OLD values logged for UPDATE/DELETE in logical replication. `DEFAULT` (PK), `FULL` (all columns), `USING INDEX`, `NOTHING`. Required for logical replication. Set per table.

### 154. What is the origin in logical replication?
**Answer:** `pg_replication_origin` tracks where changes came from. Prevents replication loops. Each subscription has origin. `pg_replication_origin_progress` shows replay position.

### 155. What is synchronous logical replication?
**Answer:** Combine synchronous replication with logical. `synchronous_standby_names` includes subscription name. Publisher waits for subscriber confirmation. Strong consistency guarantee.

### 156. What is initial data synchronization?
**Answer:** When subscription starts, existing data copied via `COPY`. `tablesync` worker per table. Then switches to streaming changes. `copy_data = false` to skip. Monitor in `pg_stat_subscription`.

### 157. What is pg_receivewal?
**Answer:** Streams WAL to local files in real-time. Alternative to `archive_command`. Continuous, lower latency. Can write compressed. Used for remote archiving, custom WAL processing.

### 158. What is pg_recvlogical?
**Answer:** Streams logical decoding changes to stdout/file. Uses output plugin. Useful for debugging logical replication, custom CDC. `--start`, `--slot-name`, `--plugin` options.

---

## Large Objects

### 159. What are large objects?
**Answer:** Storage for data >1GB. Stored in `pg_largeobject` catalog. `lo_create()`, `lo_open()`, `lo_read()`, `lo_write()`, `lo_unlink()`. Stream-based access. Alternative: TOAST (up to 1GB) or external storage.

### 160. What is the lo module?
**Answer:** Extension providing `lo` type with auto-deletion trigger. `CREATE EXTENSION lo`. Prevents orphaned large objects. `lo_manage()` trigger function cleans up on row delete/update.

---

## Advanced SQL Features

### 161. What is MERGE in PostgreSQL?
**Answer:** PG 15+: `MERGE INTO target USING source ON condition WHEN MATCHED THEN UPDATE WHEN NOT MATCHED THEN INSERT`. Upsert with full flexibility. Standard SQL merge/upsert. Replaces `INSERT...ON CONFLICT` for complex cases.

### 162. What is INSERT...ON CONFLICT (UPSERT)?
**Answer:** `INSERT INTO t VALUES(...) ON CONFLICT (key) DO UPDATE SET col = EXCLUDED.col`. Atomic upsert. `DO NOTHING` to skip conflicts. `EXCLUDED` references attempted insert values. PG 9.5+.

### 163. What is the RETURNING clause?
**Answer:** Returns affected rows from DML. `INSERT INTO t VALUES(...) RETURNING id`. Works with UPDATE, DELETE. Avoids separate SELECT. Can return expressions, computed columns.

### 164. What is GROUPING SETS?
**Answer:** Multiple GROUP BY in single query. `GROUP BY GROUPING SETS ((a, b), (a), ())`. Produces subtotals and grand total. Shorthand: `CUBE(a, b)` (all combinations), `ROLLUP(a, b)` (hierarchical).

### 165. What is the FILTER clause?
**Answer:** Conditional aggregation: `COUNT(*) FILTER (WHERE status = 'active')`. Cleaner than `CASE WHEN`. Works with any aggregate function. PG 9.4+. SQL standard.

### 166. What is DISTINCT ON?
**Answer:** PostgreSQL-specific: `SELECT DISTINCT ON (category) * FROM products ORDER BY category, price`. Returns first row per group. Combine with ORDER BY for deterministic results.

### 167. What is a TABLESAMPLE?
**Answer:** Random table sampling: `SELECT * FROM t TABLESAMPLE BERNOULLI(10)` (10% of rows). `SYSTEM` method (faster, block-level). PG 9.5+. Useful for approximate queries on large tables.

### 168. What are array aggregation functions?
**Answer:** `array_agg(col)`: builds array from rows. `array_agg(DISTINCT col ORDER BY col)`. `string_agg(col, ',')`: concatenation. Used with GROUP BY for one-to-many relationships.

### 169. What is generate_series()?
**Answer:** Set-returning function producing series. `generate_series(1, 10)`, `generate_series('2024-01-01'::date, '2024-12-31', '1 month')`. Used for time series, gap filling, test data.

### 170. What is a recursive CTE?
**Answer:** `WITH RECURSIVE tree AS (SELECT ... UNION ALL SELECT ... FROM tree JOIN ...)`. Base case + recursive step. Tree traversal, graph queries, hierarchical data. Cycle detection with `CYCLE` clause (PG 14+).

### 171. What are SQL/JSON path expressions?
**Answer:** PG 12+: `jsonb_path_query(data, '$.items[*] ? (@.price > 100)')`. JSON path language for querying. Predicates with `?`. Methods: `.type()`, `.size()`, `.double()`. More powerful than operator syntax.

### 172. What is the ANY/ALL array comparison?
**Answer:** `WHERE id = ANY(ARRAY[1,2,3])` — like IN. `WHERE score > ALL(ARRAY[80,90])` — greater than all. Works with arrays and subqueries. Useful with array parameters.

### 173. What is the EXCLUDE constraint?
**Answer:** `EXCLUDE USING gist (room WITH =, period WITH &&)` — prevents overlapping ranges per room. Requires GiST. Used for scheduling, resource allocation. More powerful than UNIQUE.

### 174. What is a foreign key action?
**Answer:** `ON DELETE CASCADE/SET NULL/SET DEFAULT/RESTRICT/NO ACTION`. `ON UPDATE` same options. `CASCADE` auto-propagates. `RESTRICT` immediate check, `NO ACTION` deferred check. Define in table constraint.

### 175. What is the GENERATED ALWAYS AS (expression) STORED?
**Answer:** PG 12+: computed columns persisted on write. `price * qty AS total GENERATED ALWAYS AS (price * qty) STORED`. Indexable. Cannot be set directly. Only STORED (no VIRTUAL yet).

---

## Testing & Development

### 176. What is pgTAP?
**Answer:** Unit testing framework for PostgreSQL. Write tests in SQL/PL/pgSQL. `SELECT plan(3); SELECT ok(1=1, 'test'); SELECT finish()`. TAP protocol output. CI/CD integration. Test functions, triggers, schemas.

### 177. What is pg_regress?
**Answer:** PostgreSQL's built-in testing framework. Compares expected output vs actual. Used for extension testing. Input SQL files, expected output files. Runs in isolated database.

### 178. What is pgtune?
**Answer:** Tool generating PostgreSQL configuration based on hardware. Input: RAM, CPU, disk type, workload type. Output: tuned `postgresql.conf`. Starting point for performance tuning. Web tool and CLI.

### 179. What is pgbench?
**Answer:** Built-in benchmarking tool. TPC-B-like workload. Custom scripts supported. `-i` initializes, `-T` duration, `-c` clients, `-j` threads. Measures TPS, latency. Useful for load testing.

### 180. How to create test data?
**Answer:** `generate_series()` for sequences. `random()`, `md5()` for random data. `pg_catalog` functions for types. `faker` via PL/Python. pgbench for standard workload data.

---

## Cloud & Modern Deployment

### 181. What is PostgreSQL on Kubernetes?
**Answer:** Operators: CloudNativePG, Crunchy PGO, Zalando Postgres Operator, StackGres. Handle HA, backups, scaling. StatefulSets for persistence. Challenges: storage performance, network latency.

### 182. What is CloudNativePG?
**Answer:** Kubernetes operator for PostgreSQL. Declarative cluster management. Automated failover, backup to S3, rolling updates. Manages PVC lifecycle. Native PG streaming replication.

### 183. What is Amazon Aurora PostgreSQL?
**Answer:** AWS managed PostgreSQL-compatible. Distributed storage (6 copies across 3 AZs). Fast failover (<30s). Read replicas share storage. Up to 128TB. Some PostgreSQL features differ.

### 184. What is AlloyDB?
**Answer:** Google Cloud's PostgreSQL-compatible database. Disaggregated storage/compute. Columnar engine for analytics. Up to 100x faster analytics, 4x faster transactions. Full PostgreSQL compatibility.

### 185. What is Azure Database for PostgreSQL?
**Answer:** Microsoft managed PostgreSQL. Flexible Server deployment. HA with zone-redundancy. Intelligent tuning. Hyperscale (Citus) option for horizontal scaling.

### 186. What is connection pooling in cloud?
**Answer:** PgBouncer sidecar or built-in proxy. AWS RDS Proxy. Azure PgBouncer integration. Reduce connection overhead in serverless/microservice architectures. Essential for Lambda/Cloud Functions.

---

## Miscellaneous Advanced Topics

### 187. What is data checksums?
**Answer:** Optional page-level checksums. Enable at `initdb --data-checksums` or `pg_checksums` (PG 12+). Detects I/O corruption. Small performance overhead. Check with `SHOW data_checksums`.

### 188. What is the WAL summarizer?
**Answer:** PG 17+: tracks which blocks changed between WAL positions. Enables incremental backup. Background process reads WAL, maintains summary. `pg_wal_summary_stats()` for monitoring.

### 189. What is subscription failover?
**Answer:** PG 17+: failover slots synchronized to standby. `failover = true` in subscription. On primary failure, subscriber reconnects to promoted standby without data loss.

### 190. What is pg_stat_statements.track_planning?
**Answer:** PG 13+: track planning time separately from execution. Shows planning overhead per query. Identifies queries with expensive planning. Default off due to overhead.

### 191. What is the ICU collation provider?
**Answer:** PG 10+: ICU library for collation instead of OS libc. Consistent behavior across platforms. `CREATE COLLATION` with ICU. PG 16+: database-level ICU as default provider.

### 192. What is logical replication for DDL?
**Answer:** Not natively supported (as of PG 17). Only DML replicated. DDL must be applied manually or via tools (pglogical with DDL replication, custom event triggers). Major gap being addressed.

### 193. What is pg_walinspect?
**Answer:** PG 15+ extension for WAL inspection. `pg_get_wal_records_info()` shows WAL record details. Replaces `pg_waldump` for in-database analysis. Debug replication, recovery.

### 194. What is pg_surgery?
**Answer:** Extension for emergency tuple-level repairs. `heap_force_kill()` removes dead tuples. `heap_force_freeze()` freezes tuples. Last resort for corruption. Dangerous if misused.

### 195. What is the SUBSCRIPTION disable_on_error option?
**Answer:** PG 15+: subscription pauses instead of crashing on apply error. `ALTER SUBSCRIPTION s SET (disable_on_error = true)`. Enables investigation without manual restart.

### 196. What is pg_stat_subscription_stats?
**Answer:** PG 15+: error statistics per subscription. Counts apply errors, sync errors. Helps diagnose logical replication problems. Reset with `pg_stat_reset_subscription_stats()`.

### 197. What are non-blocking index operations?
**Answer:** `CREATE INDEX CONCURRENTLY`: no write lock during build (two passes). `REINDEX CONCURRENTLY` (PG 12+). `DROP INDEX CONCURRENTLY`. Essential for zero-downtime maintenance. Slightly slower build.

### 198. What is the search_path?
**Answer:** Schema resolution order: `SET search_path TO myschema, public`. Affects unqualified table references. Security: set explicitly in functions. `SHOW search_path`. Default: `"$user", public`.

### 199. What is pg_stat_progress_create_index?
**Answer:** PG 12+: real-time index build progress. Shows phase (initializing, building, validating), blocks done/total, tuples done/total. Works for regular and CONCURRENTLY builds.

### 200. What is the pg_amcheck tool?
**Answer:** PG 14+: checks B-tree index and heap corruption. Detects missing heap tuples, invalid index entries, structural violations. Run as maintenance tool. Complement to data checksums.

---

**Total: 200 Additional PostgreSQL Q&As**
