# Microsoft SQL Server (MSSQL) — Complete Reference Guide

> Topics: Basics → Advanced | Interview Questions with Priority | Scenario-Based Questions
> Last Updated: 2026-07-07

---

## TABLE OF CONTENTS

1. [Topics: Basics to Advanced](#topics)
2. [Interview Questions by Priority](#interview-questions)
3. [Scenario-Based Questions](#scenario-based-questions)

---

## SECTION 1 — TOPICS: BASICS TO ADVANCED {#topics}

---

### TIER 1 — FOUNDATIONAL BASICS

#### 1.1 SQL Server Overview
- What is Microsoft SQL Server (MSSQL)
- SQL Server editions: Express, Developer, Standard, Enterprise, Azure SQL
- SQL Server Architecture: Engine, Buffer Pool, Log Manager, Query Processor
- SQL Server Management Studio (SSMS) and Azure Data Studio
- System databases: master, msdb, model, tempdb
- SQL Server services: SQL Server Engine, SQL Agent, SSIS, SSRS, SSAS

#### 1.2 Data Types
- **Exact Numerics**: INT, BIGINT, SMALLINT, TINYINT, DECIMAL(p,s), NUMERIC(p,s), MONEY, SMALLMONEY, BIT
- **Approximate Numerics**: FLOAT, REAL
- **Date & Time**: DATE, TIME, DATETIME, DATETIME2, SMALLDATETIME, DATETIMEOFFSET
- **Character Strings**: CHAR(n), VARCHAR(n), VARCHAR(MAX), TEXT (deprecated)
- **Unicode Strings**: NCHAR(n), NVARCHAR(n), NVARCHAR(MAX), NTEXT (deprecated)
- **Binary**: BINARY(n), VARBINARY(n), VARBINARY(MAX), IMAGE (deprecated)
- **Other**: UNIQUEIDENTIFIER, XML, GEOGRAPHY, GEOMETRY, ROWVERSION, SQL_VARIANT
- Implicit vs Explicit data type conversion (CAST vs CONVERT)

#### 1.3 DDL — Data Definition Language
- `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `TRUNCATE TABLE`
- `CREATE DATABASE`, `ALTER DATABASE`, `DROP DATABASE`
- `CREATE SCHEMA`, `ALTER SCHEMA`, `DROP SCHEMA`
- Column-level vs Table-level constraints
- `IF EXISTS` / `IF NOT EXISTS` checks (SQL Server 2016+)
- Difference: DROP vs TRUNCATE vs DELETE

#### 1.4 DML — Data Manipulation Language
- `SELECT` — basic syntax and column aliasing
- `INSERT INTO` — single row, multiple rows, INSERT...SELECT
- `UPDATE` — single table, multi-table (with JOIN)
- `DELETE` — single table, with WHERE condition
- `MERGE` — upsert pattern (INSERT + UPDATE + DELETE in one statement)
- OUTPUT clause with DML statements

#### 1.5 Constraints
- `PRIMARY KEY` — clustered by default, ensures uniqueness + NOT NULL
- `FOREIGN KEY` — referential integrity, ON DELETE / ON UPDATE actions (CASCADE, SET NULL, SET DEFAULT, NO ACTION, RESTRICT)
- `UNIQUE` — allows one NULL, creates non-clustered index by default
- `CHECK` — validates column values against an expression
- `DEFAULT` — assigns a default value when none is provided
- `NOT NULL` — column-level constraint
- Enabling / Disabling constraints: `WITH NOCHECK`, `NOCHECK CONSTRAINT`

#### 1.6 Filtering and Sorting
- `WHERE` clause operators: =, <>, !=, >, <, >=, <=
- `AND`, `OR`, `NOT` logical operators
- `BETWEEN ... AND` (inclusive on both ends)
- `IN (...)` and `NOT IN (...)`
- `LIKE` patterns: `%` (any string), `_` (any single character), `[abc]`, `[^abc]`
- `IS NULL`, `IS NOT NULL`
- `ORDER BY` — ASC (default) / DESC, multiple columns, ORDER BY with expressions
- `TOP (n)`, `TOP (n) PERCENT`, `TOP (n) WITH TIES`
- `DISTINCT` — removes duplicate rows

#### 1.7 Aggregate Functions
- `COUNT(*)`, `COUNT(column)`, `COUNT(DISTINCT column)`
- `SUM(column)`, `AVG(column)`, `MIN(column)`, `MAX(column)`
- `GROUP BY` — groups rows sharing the same values
- `HAVING` — filters groups (like WHERE but for aggregates)
- `ROLLUP`, `CUBE`, `GROUPING SETS` — multi-level aggregation
- `GROUPING()` function — identifies NULL produced by ROLLUP/CUBE
- Difference between `WHERE` and `HAVING`

#### 1.8 String Functions
- `LEN()`, `DATALENGTH()` — character count vs byte count
- `UPPER()`, `LOWER()`
- `LTRIM()`, `RTRIM()`, `TRIM()` (SQL Server 2017+)
- `LEFT(str, n)`, `RIGHT(str, n)`, `SUBSTRING(str, start, len)`
- `CHARINDEX(search, string, start)`, `PATINDEX('%pattern%', string)`
- `REPLACE(str, old, new)`, `STUFF(str, start, len, replacement)`
- `CONCAT(str1, str2, ...)`, `CONCAT_WS(separator, str1, str2, ...)`
- `STRING_AGG(column, separator)` — SQL Server 2017+
- `STRING_SPLIT(string, separator)` — SQL Server 2016+
- `FORMAT(value, format)` — culture-aware formatting
- `REVERSE(str)`, `REPLICATE(str, n)`, `SPACE(n)`
- `ASCII(char)`, `CHAR(int)`, `UNICODE(char)`, `NCHAR(int)`

#### 1.9 Date & Time Functions
- `GETDATE()`, `SYSDATETIME()`, `GETUTCDATE()`, `SYSDATETIMEOFFSET()`
- `DATEPART(part, date)`, `DATENAME(part, date)`
- `DATEADD(part, number, date)`, `DATEDIFF(part, start, end)`, `DATEDIFF_BIG()`
- `DAY(date)`, `MONTH(date)`, `YEAR(date)`
- `EOMONTH(date)` — last day of the month
- `ISDATE(expression)` — validates date string
- `FORMAT(date, 'format', 'culture')` — locale-aware date formatting
- Date parts: year, quarter, month, dayofyear, day, week, weekday, hour, minute, second, millisecond, microsecond, nanosecond

#### 1.10 NULL Handling
- NULL is unknown, not zero or empty string
- `ISNULL(check_expr, replacement)` — SQL Server specific
- `COALESCE(expr1, expr2, ..., exprN)` — ANSI standard, returns first non-NULL
- `NULLIF(expr1, expr2)` — returns NULL if both expressions are equal
- NULL in comparisons: any comparison with NULL returns UNKNOWN
- NULL in aggregates: aggregate functions ignore NULLs (except COUNT(*))
- Three-valued logic: TRUE, FALSE, UNKNOWN
- ANSI_NULLS setting

---

### TIER 2 — INTERMEDIATE

#### 2.1 Joins
- `INNER JOIN` — rows with matching values in both tables
- `LEFT OUTER JOIN` — all left rows + matched right rows (NULLs for unmatched)
- `RIGHT OUTER JOIN` — all right rows + matched left rows (NULLs for unmatched)
- `FULL OUTER JOIN` — all rows from both tables (NULLs for unmatched on either side)
- `CROSS JOIN` — Cartesian product (every row × every row)
- `SELF JOIN` — table joined to itself (employee hierarchy, bill of materials)
- Multi-table joins — chaining multiple JOINs
- Difference: JOIN vs subquery (performance considerations)
- Non-equi joins — joining on range conditions (BETWEEN, <, >)

#### 2.2 Subqueries
- Scalar subquery — returns single value
- Multi-row subquery — used with IN, ANY, ALL, EXISTS
- Correlated subquery — references outer query column, evaluated per row
- `EXISTS` vs `IN` — EXISTS stops at first match (more efficient for large sets)
- Subquery in FROM clause (derived table)
- Subquery in SELECT clause

#### 2.3 Common Table Expressions (CTEs)
- Syntax: `WITH cte_name AS (SELECT ...)`
- Multiple CTEs in one query
- Recursive CTEs — hierarchy traversal, number series generation
  - `ANCHOR MEMBER` + `RECURSIVE MEMBER` + `UNION ALL`
  - `MAXRECURSION` hint (default 100, 0 = unlimited)
- CTE vs Subquery vs Temp Table — use cases and performance
- CTEs are not materialized by default (expanded inline)

#### 2.4 Window Functions
- Syntax: `function() OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE ...)`
- **Ranking Functions**:
  - `ROW_NUMBER()` — unique sequential number, no ties
  - `RANK()` — same rank for ties, gaps after ties (1,1,3)
  - `DENSE_RANK()` — same rank for ties, no gaps (1,1,2)
  - `NTILE(n)` — divides result into n approximately equal buckets
- **Offset Functions**:
  - `LEAD(col, offset, default)` — value from row ahead in partition
  - `LAG(col, offset, default)` — value from row behind in partition
  - `FIRST_VALUE(col)` — first value in the window frame
  - `LAST_VALUE(col)` — last value in the window frame (frame clause important!)
- **Aggregate Window Functions**: SUM, AVG, COUNT, MIN, MAX OVER (...)
- Frame clauses: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, `RANGE BETWEEN`, `ROWS BETWEEN n PRECEDING AND n FOLLOWING`
- Window functions cannot be used in WHERE clause — use CTE or subquery

#### 2.5 PIVOT and UNPIVOT
- `PIVOT` — transforms rows into columns (aggregates)
- `UNPIVOT` — transforms columns into rows
- Dynamic PIVOT using dynamic SQL (for unknown column values)
- PIVOT vs CASE WHEN aggregation approach

#### 2.6 Views
- `CREATE VIEW`, `ALTER VIEW`, `DROP VIEW`
- Benefits: security (column/row masking), simplification, encapsulation
- `WITH SCHEMABINDING` — prevents dropping referenced tables, enables indexed views
- `WITH ENCRYPTION` — hides view definition
- `WITH CHECK OPTION` — ensures DML through view satisfies WHERE clause
- **Indexed Views (Materialized Views)**: `CREATE UNIQUE CLUSTERED INDEX` on view
  - Requires SCHEMABINDING, specific SET options
  - Query optimizer can use indexed view even without explicitly referencing it (Enterprise)
- Updatable vs Non-updatable views
- Limitations: no ORDER BY without TOP/OFFSET, no CTEs/derived tables with SCHEMABINDING

#### 2.7 Stored Procedures
- `CREATE PROCEDURE`, `ALTER PROCEDURE`, `DROP PROCEDURE`
- Input parameters, output parameters (`OUTPUT` keyword)
- Return values (integer only via `RETURN`)
- `EXEC` / `EXECUTE` syntax
- `sp_executesql` — parameterized dynamic SQL (preferred over EXEC for injection safety)
- Stored procedure compilation and plan caching
- `WITH RECOMPILE` — recompile on each execution
- `WITH ENCRYPTION` — hides procedure body
- Error handling inside procedures
- Nested stored procedures
- System stored procedures: `sp_help`, `sp_helptext`, `sp_who`, `sp_who2`, `sp_configure`

#### 2.8 User-Defined Functions (UDFs)
- **Scalar UDF**: returns single value; can be used in SELECT, WHERE, ORDER BY
- **Inline Table-Valued Function (iTVF)**: single SELECT statement, like parameterized view; can be used in FROM clause
- **Multi-Statement Table-Valued Function (mTVF)**: uses table variable, multiple statements
- Performance: iTVF >> mTVF ≈ scalar UDF (scalar UDFs pre-SQL 2019 are row-by-row)
- Deterministic vs Non-deterministic functions
- Scalar UDF inlining — SQL Server 2019+ auto-inlines eligible scalar UDFs
- Avoid scalar UDFs in WHERE/JOIN on large tables (pre-2019)
- `SCHEMABINDING` for functions

#### 2.9 Transactions
- `BEGIN TRANSACTION` / `BEGIN TRAN`
- `COMMIT TRANSACTION` / `COMMIT TRAN`
- `ROLLBACK TRANSACTION` / `ROLLBACK TRAN`
- `SAVE TRANSACTION savepoint_name` — partial rollback
- **ACID Properties**:
  - **Atomicity** — all or nothing
  - **Consistency** — data moves from one valid state to another
  - **Isolation** — concurrent transactions don't interfere
  - **Durability** — committed data survives failures
- Explicit vs Implicit vs Autocommit transactions
- `SET IMPLICIT_TRANSACTIONS ON`
- `@@TRANCOUNT` — nesting level of transactions
- Nested transactions — only outermost ROLLBACK rolls back everything
- Distributed transactions (`BEGIN DISTRIBUTED TRANSACTION`)

#### 2.10 Error Handling
- `TRY...CATCH` block structure
- Error functions inside CATCH: `ERROR_NUMBER()`, `ERROR_MESSAGE()`, `ERROR_SEVERITY()`, `ERROR_STATE()`, `ERROR_LINE()`, `ERROR_PROCEDURE()`
- `THROW` (SQL Server 2012+) — re-raises error with original details
- `RAISERROR` — legacy, generates error message
- Severity levels: 0-10 informational, 11-16 user errors, 17-19 resource/software, 20-25 fatal
- `XACT_ABORT` — auto-rollback on runtime error
- Error handling within transactions
- `XACT_STATE()` — checks transaction state inside CATCH

#### 2.11 Indexes
- **Clustered Index**:
  - Only one per table; defines physical order of data
  - Leaf pages ARE the data pages
  - Created automatically on PRIMARY KEY (by default)
  - B-tree structure
- **Non-Clustered Index**:
  - Up to 999 per table; separate structure from data
  - Leaf pages contain index key + row locator (clustered key or RID)
  - Can include non-key columns (`INCLUDE` clause)
- **Unique Index** — enforces uniqueness, can have NULLs (but only one NULL per column)
- **Composite Index** — multiple columns; column order matters (leading column = most selective)
- **Covering Index** — includes all columns needed by a query (eliminates key lookups)
- **Filtered Index** — partial index with WHERE clause; smaller, faster for specific queries
- **Full-Text Index** — for full-text search on character/binary data
- **Columnstore Index** (covered in advanced section)
- Index seeks vs Index scans vs Key lookups vs RID lookups
- `FILLFACTOR` — percentage of page space left empty for future inserts
- Index fragmentation: `sys.dm_db_index_physical_stats`
- `ALTER INDEX ... REBUILD` (offline by default) vs `ALTER INDEX ... REORGANIZE` (online, incremental)
- Missing index DMVs: `sys.dm_db_missing_index_details`

#### 2.12 Triggers
- **DML Triggers**: AFTER (FOR) and INSTEAD OF
  - `AFTER INSERT`, `AFTER UPDATE`, `AFTER DELETE`
  - `INSTEAD OF INSERT`, `INSTEAD OF UPDATE`, `INSTEAD OF DELETE`
  - Magic tables: `INSERTED` and `DELETED`
- **DDL Triggers**: `CREATE_TABLE`, `ALTER_TABLE`, `DROP_TABLE` etc.
- **Logon Triggers**: fires on LOGON event
- Trigger execution order: `sp_settriggerorder`
- Recursive triggers: `RECURSIVE_TRIGGERS` database option
- Triggers fire once per statement, not per row
- Checking what changed: `IF UPDATE(column)`, `COLUMNS_UPDATED()`
- Drawbacks: hidden logic, debugging difficulty, performance overhead

#### 2.13 Temporary Objects
- **Local Temp Tables** (`#tablename`): visible to current session and child procedures, dropped on session end
- **Global Temp Tables** (`##tablename`): visible to all sessions, dropped when no sessions reference them
- **Table Variables** (`DECLARE @t TABLE(...)`): scope is the batch/procedure, no transaction rollback issues, always in tempdb, no statistics by default (pre-2019)
- **Temp Table vs Table Variable**:
  - Temp tables have statistics; table variables don't (pre-2019)
  - Temp tables can be indexed; table variables have limited indexing
  - Temp tables participate in transactions; table variables don't roll back
  - Use table variables for small sets, temp tables for large sets
- **tempdb**: used for temp objects, sorts, hash joins, version store (snapshot isolation)
- **CTEs** are not materialized — not a "temporary" storage option

#### 2.14 Dynamic SQL
- `EXEC ('SQL string')` — simple but no parameterization
- `sp_executesql N'SQL', N'@param type', @param = value` — parameterized, safe, plan-reuse
- SQL injection risk with string concatenation
- Dynamic column names / table names — cannot be parameterized, must sanitize with `QUOTENAME()`
- Use cases: PIVOT columns, search filters, cross-database queries
- Debugging dynamic SQL: PRINT the SQL before executing

#### 2.15 Schema and Object Management
- Default schema: `dbo`
- Creating/altering schemas: `CREATE SCHEMA`, `ALTER SCHEMA ... TRANSFER`
- Two-part naming: `schema.object`
- Four-part naming: `server.database.schema.object`
- Synonyms: `CREATE SYNONYM alias FOR [server.database.schema.object]`
- `sys.objects`, `sys.tables`, `sys.columns`, `sys.indexes` — catalog views
- `INFORMATION_SCHEMA` views — ANSI standard, less complete than sys views
- `OBJECT_ID('schema.object')` — get object ID
- `OBJECT_NAME(id)` — get object name

---

### TIER 3 — ADVANCED

#### 3.1 Query Optimization and Execution Plans
- **Execution Plan**: graphical, text (`SET SHOWPLAN_TEXT ON`), XML (`SET SHOWPLAN_XML ON`)
- Estimated vs Actual execution plan
- Key operators: Table Scan, Index Scan, Index Seek, Key Lookup, Nested Loop, Hash Match, Merge Join, Sort, Spool
- Operator cost: percentage of total query batch cost
- **Statistics**: histograms that the Query Optimizer uses for cardinality estimation
  - `UPDATE STATISTICS`, `sp_updatestats`, `AUTO_UPDATE_STATISTICS`
  - `DBCC SHOW_STATISTICS('table', 'index')` — view stats histogram
- **Parameter Sniffing**: optimizer compiles plan based on first-run parameters; may be suboptimal for other values
  - Solutions: `OPTION (OPTIMIZE FOR (@p = value))`, `OPTION (RECOMPILE)`, `OPTION (OPTIMIZE FOR UNKNOWN)`, local variable workaround
- Query hints: `OPTION (HASH JOIN)`, `OPTION (MERGE JOIN)`, `OPTION (LOOP JOIN)`, `WITH (NOLOCK)`, `WITH (INDEX(index_name))`, `MAXDOP`, `FORCE ORDER`
- **Plan cache**: `sys.dm_exec_cached_plans`, `sys.dm_exec_query_plan`, `sys.dm_exec_sql_text`
- `DBCC FREEPROCCACHE` — clears plan cache (use carefully in production)
- **Cardinality Estimator**: Legacy (70/120), Modern (130+); `USE HINT ('FORCE_LEGACY_CARDINALITY_ESTIMATION')`
- SARGable predicates — predicates that can use an index seek (avoid functions on indexed columns in WHERE)

#### 3.2 Isolation Levels and Concurrency
- **Pessimistic Concurrency** (lock-based):
  - `READ UNCOMMITTED` — dirty reads allowed; `WITH (NOLOCK)` hint equivalent
  - `READ COMMITTED` — default; no dirty reads; shared locks held only during read
  - `REPEATABLE READ` — no dirty reads, no non-repeatable reads; shared locks held until transaction end
  - `SERIALIZABLE` — most restrictive; no phantom reads; range locks
- **Optimistic Concurrency** (row versioning):
  - `READ COMMITTED SNAPSHOT ISOLATION (RCSI)` — readers don't block writers; database-level setting
  - `SNAPSHOT ISOLATION` — transaction-level; reads consistent snapshot from transaction start
- Lock granularity: Row (RID/KEY), Page, Table (TAB), Extent, Database
- Lock modes: Shared (S), Exclusive (X), Update (U), Intent (IS, IX, SIX), Schema (Sch-S, Sch-M), Bulk Update (BU)
- `sys.dm_exec_requests`, `sys.dm_os_waiting_tasks` — monitor blocking
- `sp_who2` — identify blocking chains
- `KILL session_id` — terminate a session

#### 3.3 Locking, Blocking, and Deadlocks
- **Blocking**: Session A holds a lock that Session B is waiting for
- **Deadlock**: mutual blocking — Session A waits for B, B waits for A
  - SQL Server's lock monitor detects deadlocks every 5 seconds
  - Victim selection: lowest cost transaction rolled back
  - `SET DEADLOCK_PRIORITY LOW/NORMAL/HIGH` — influence victim selection
- Deadlock trace: `Trace flag 1222` (more detail) or `Trace flag 1204`
- System Health session captures deadlock XML automatically
- Deadlock prevention: consistent access order, short transactions, row-level locks, RCSI/Snapshot
- `LOCK_TIMEOUT` — set maximum wait time (`SET LOCK_TIMEOUT milliseconds`)

#### 3.4 Columnstore Indexes
- Column-based storage: data stored by column, not by row
- **Clustered Columnstore Index (CCI)**: entire table stored in columnstore format; ideal for data warehousing
- **Non-Clustered Columnstore Index (NCCI)**: columnstore index alongside rowstore; updateable (SQL 2014+)
- Batch mode execution — process 64–900 rows at once vs row-by-row
- Delta stores — row group for newly inserted rows (open delta store → closed → compressed)
- Segment elimination — skip entire segments if min/max don't match predicate
- Compression ratios: 5-10x typical
- Best for: large analytical queries, aggregations, table scans
- Not ideal for: OLTP point lookups, highly selective queries
- `sys.column_store_row_groups` — monitor row group health

#### 3.5 Partitioning
- **Table Partitioning**: divides table into multiple filegroups based on a partition function
- `CREATE PARTITION FUNCTION` — defines range of values and direction (LEFT/RIGHT)
- `CREATE PARTITION SCHEME` — maps partition function to filegroups
- `CREATE TABLE ... ON partition_scheme(column)`
- Partition switching: near-instantaneous movement of data between partitions
- Partition elimination: query optimizer skips irrelevant partitions
- Aligned indexes: index partitioned same way as table (required for switch)
- `$PARTITION.function_name(column)` — determine which partition a value maps to
- `sys.partitions` — view partition row counts
- Use cases: large historical tables, archival, maintenance windows

#### 3.6 In-Memory OLTP (Hekaton)
- Memory-optimized tables stored entirely in RAM with optional disk durability
- `CREATE TABLE ... WITH (MEMORY_OPTIMIZED = ON, DURABILITY = SCHEMA_AND_DATA | SCHEMA_ONLY)`
- Natively compiled stored procedures: `CREATE PROCEDURE ... WITH NATIVE_COMPILATION`
- Optimistic multi-version concurrency — no locks, no latches
- Supported isolation: SNAPSHOT, REPEATABLE READ, SERIALIZABLE
- Limitations: no FK references from disk-based tables, limited T-SQL support in native procs
- `sys.dm_db_xtp_object_stats` — monitor In-Memory OLTP objects
- Memory-optimized table types for TVPs
- Best for: high-contention OLTP workloads, session state, queue-like patterns

#### 3.7 Query Store
- Introduced: SQL Server 2016
- Stores query plans, runtime statistics, wait statistics per query
- Survives database restarts and failovers
- Modes: `OFF`, `READ_WRITE`, `READ_ONLY`
- **Force Plan**: pin a specific good plan to a query (`sp_query_store_force_plan`)
- **Automatic Plan Correction** (SQL 2017+): `ALTER DATABASE ... SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON)`
- Identify regressed queries: queries with plan change + performance degradation
- Key DMVs: `sys.query_store_query`, `sys.query_store_plan`, `sys.query_store_runtime_stats`
- Key settings: `MAX_STORAGE_SIZE_MB`, `QUERY_CAPTURE_MODE`, `STALE_QUERY_THRESHOLD_DAYS`

#### 3.8 Temporal Tables (System-Versioned)
- Introduced: SQL Server 2016
- Automatically tracks row history with period columns (`ValidFrom`, `ValidTo`)
- `CREATE TABLE ... WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = schema.histtable))`
- Temporal queries: `FOR SYSTEM_TIME AS OF`, `BETWEEN`, `FROM ... TO`, `CONTAINED IN`
- Row-level versioning; history table append-only
- Retention policy: `HISTORY_RETENTION_PERIOD`
- Use cases: audit trails, slowly changing dimensions, point-in-time queries

#### 3.9 High Availability and Disaster Recovery
- **Always On Availability Groups (AG)**:
  - Primary + up to 8 secondaries (SQL 2019)
  - Synchronous (zero data loss) vs Asynchronous (performance) commit mode
  - Automatic failover (synchronous only), Manual failover
  - Readable secondaries — offload reporting queries
  - Listener — virtual network name for transparent connection routing
  - `sys.dm_hadr_availability_group_states`, `sys.dm_hadr_database_replica_states`
- **Failover Cluster Instance (FCI)**:
  - Shared storage (SAN/SMB), single SQL Server instance
  - Protects against node failure, not data corruption
- **Log Shipping**:
  - Automated backup → copy → restore cycle
  - Warm standby; can be used for reporting (NORECOVERY or STANDBY mode)
  - Simple setup, SQL Agent job based
- **Database Mirroring** (deprecated in SQL 2016, removed in SQL 2022):
  - High Safety (synchronous) vs High Performance (asynchronous)
  - Automatic failover requires a Witness server
- **Replication** (covered separately)

#### 3.10 Replication
- **Snapshot Replication**: full data snapshot periodically; Publisher → Distributor → Subscriber
- **Transactional Replication**: continuous change propagation via transaction log; near real-time
- **Merge Replication**: bidirectional; conflict detection and resolution; suited for disconnected clients
- **Peer-to-Peer Replication**: multi-master transactional; SQL Server Enterprise only
- Roles: Publisher, Distributor, Subscriber
- Articles: objects (tables, views, procs) being replicated
- Publications: named collection of articles
- Subscriptions: Push (distributor pushes) vs Pull (subscriber requests)

#### 3.11 Backup and Restore
- Backup types: FULL, DIFFERENTIAL (since last FULL), TRANSACTION LOG (since last LOG backup)
- Recovery Models: `SIMPLE` (no log backups), `BULK_LOGGED` (minimal logging for bulk ops), `FULL` (full log chain)
- Point-in-time restore requires FULL recovery model + log backups
- Backup compression: `WITH COMPRESSION`
- Backup encryption: `WITH ENCRYPTION`
- `RESTORE DATABASE ... WITH NORECOVERY` (more restores pending) vs `WITH RECOVERY` (bring online)
- `RESTORE DATABASE ... WITH STANDBY` — read-only access between restores
- Page-level restore: restore specific corrupted pages
- `DBCC CHECKDB` — database integrity check
- `sys.dm_io_virtual_file_stats` — I/O performance per data/log file

#### 3.12 Security
- **Authentication**: Windows Authentication (recommended) vs SQL Server Authentication (Mixed Mode)
- **Authorization hierarchy**: Server Login → Database User → Role → Permission
- Server-level: Logins, Server Roles (sysadmin, securityadmin, serveradmin, etc.)
- Database-level: Users, Database Roles (db_owner, db_datareader, db_datawriter, etc.)
- Object-level permissions: `GRANT`, `DENY`, `REVOKE` on TABLE, VIEW, PROCEDURE, FUNCTION
- `EXECUTE AS USER/LOGIN/CALLER` — impersonation
- Row-Level Security (RLS) — `CREATE SECURITY POLICY` with inline TVF predicates
- Dynamic Data Masking (DDM) — `WITH (MASKING FUNCTION = ...)` on column definition; masks data for non-privileged users
- Always Encrypted — column-level encryption; keys never exposed to server (CEK, CMK)
- Transparent Data Encryption (TDE) — encrypts entire database files at rest
- `sys.database_permissions`, `sys.server_permissions` — audit permissions
- `fn_my_permissions()` — view current user permissions

#### 3.13 Performance Monitoring with DMVs
- **Key DMVs**:
  - `sys.dm_exec_requests` — currently executing requests
  - `sys.dm_exec_sessions` — active sessions
  - `sys.dm_exec_query_stats` — aggregated query statistics (CPU, I/O, elapsed time)
  - `sys.dm_os_wait_stats` — cumulative wait statistics since SQL Server start
  - `sys.dm_os_waiting_tasks` — currently waiting tasks
  - `sys.dm_db_index_usage_stats` — seeks/scans/lookups per index
  - `sys.dm_db_index_physical_stats` — fragmentation per index
  - `sys.dm_db_missing_index_details` — recommended missing indexes
  - `sys.dm_os_performance_counters` — SQL Server performance counters
  - `sys.dm_io_virtual_file_stats` — I/O per data/log file
  - `sys.dm_os_memory_clerks` — memory usage by component
- **Wait Statistics**: identify bottlenecks (PAGEIOLATCH, CXPACKET, LCK_M_X, WRITELOG, etc.)
- `sys.dm_exec_sql_text(sql_handle)` — get SQL text from handle
- `sys.dm_exec_query_plan(plan_handle)` — get execution plan from handle
- Extended Events (XE): modern replacement for SQL Trace/Profiler
  - `CREATE EVENT SESSION`, `START/STOP EVENT SESSION`
  - Events, Predicates, Actions, Targets (ring buffer, event file, histogram)

#### 3.14 SQL Server Agent
- Job scheduling: recurring, one-time, on startup, idle CPU
- Job steps: T-SQL, SSIS, PowerShell, CmdExec, etc.
- Alerts: based on SQL Server error, performance condition, WMI event
- Operators: notification recipients (email, pager, net send)
- Proxies: credential-based security context for job steps
- `msdb` database stores Agent objects
- `sp_start_job`, `sp_stop_job` — programmatic control
- Maintenance plans: Wizards for backup, integrity check, index maintenance, stats update

#### 3.15 Linked Servers and Distributed Queries
- `sp_addlinkedserver`, `sp_addlinkedsrvlogin`
- Four-part naming for queries: `[server].[database].[schema].[table]`
- `OPENQUERY(server, 'query')` — pass-through query, processed on remote server
- `OPENROWSET`, `OPENDATASOURCE` — ad-hoc connections without permanent linked server
- Performance considerations: data pulled to local server before filtering (unless OPENQUERY)
- Security: linked server login mapping

#### 3.16 XML and JSON Support
- **XML**:
  - `FOR XML RAW`, `FOR XML AUTO`, `FOR XML EXPLICIT`, `FOR XML PATH`
  - `FOR XML PATH('')` with STUFF — classic string aggregation (pre-2017)
  - XML data type methods: `.query()`, `.value()`, `.exist()`, `.nodes()`, `.modify()`
  - XML indexes: primary and secondary (PATH, VALUE, PROPERTY)
- **JSON** (SQL Server 2016+):
  - `FOR JSON AUTO`, `FOR JSON PATH`, `WITHOUT_ARRAY_WRAPPER`, `ROOT`
  - `OPENJSON(json_string)` — parse JSON into rows and columns
  - `JSON_VALUE(json, path)` — extract scalar value
  - `JSON_QUERY(json, path)` — extract object or array
  - `ISJSON(string)` — validate JSON string
  - `JSON_MODIFY(json, path, value)` — update JSON value

#### 3.17 Graph Database Features (SQL Server 2017+)
- Node tables: `CREATE TABLE Person AS NODE`
- Edge tables: `CREATE TABLE Likes AS EDGE`
- `MATCH` clause in SELECT for graph pattern matching
- Shortest path: `SHORTEST_PATH` function (SQL Server 2019)
- Use cases: social networks, fraud detection, recommendation engines

#### 3.18 Intelligent Query Processing (SQL Server 2019+)
- **Adaptive Joins**: switch between hash join and nested loop based on actual row count
- **Batch Mode on Rowstore**: batch mode execution without columnstore index
- **Table Variable Deferred Compilation**: accurate statistics for table variables at compile time
- **Scalar UDF Inlining**: eligible scalar UDFs inlined into calling query
- **Approximate Query Processing**: `APPROX_COUNT_DISTINCT()` — faster, ~2% error rate
- **Memory Grant Feedback**: adjusts memory grants based on actual usage (row mode and batch mode)
- **Parameter Sensitivity Plan Optimization** (SQL 2022): multiple plans per query for different parameter ranges

---

## SECTION 2 — INTERVIEW QUESTIONS BY PRIORITY {#interview-questions}

---

### PRIORITY: HIGH (Most Frequently Asked)

**Q1. What is the difference between DELETE, TRUNCATE, and DROP?**
> - `DELETE`: DML; removes rows one by one; logged (each row deletion in log); can have WHERE clause; fires triggers; rollbackable; does NOT reset IDENTITY
> - `TRUNCATE`: DDL; removes all rows; minimally logged (only page deallocations); no WHERE clause; no trigger fired; rollbackable (inside explicit transaction); resets IDENTITY; faster than DELETE
> - `DROP`: DDL; removes the entire table object (data + structure + indexes + triggers); rollbackable; cannot be undone without backup

**Q2. What is the difference between a Clustered and Non-Clustered Index?**
> - **Clustered**: one per table; leaf pages ARE the actual data pages; data sorted by clustered key; no extra lookup needed
> - **Non-Clustered**: up to 999 per table; leaf pages contain key + pointer (clustered key or RID); lookup required to get full row (unless covering index)
> - If table has no clustered index it is called a HEAP; row accessed via RID (file:page:slot)

**Q3. What are the ACID properties?**
> - **Atomicity**: all operations in transaction succeed or all are rolled back
> - **Consistency**: database transitions between valid states only
> - **Isolation**: concurrent transactions don't see each other's intermediate state
> - **Durability**: committed data persists even after system failure (transaction log + write-ahead logging)

**Q4. What is normalization? Explain 1NF, 2NF, 3NF, and BCNF.**
> - **1NF**: atomic column values, no repeating groups, unique rows (primary key exists)
> - **2NF**: 1NF + no partial dependency (non-key columns depend on the whole composite key)
> - **3NF**: 2NF + no transitive dependency (non-key column does not depend on another non-key column)
> - **BCNF**: stronger 3NF — every determinant is a candidate key
> - **Denormalization**: intentionally violating NF for query performance (fewer joins, at cost of redundancy)

**Q5. What is the difference between WHERE and HAVING?**
> - `WHERE` filters rows BEFORE aggregation (cannot reference aggregate functions)
> - `HAVING` filters groups AFTER aggregation (can reference aggregate functions)
> - Example: `SELECT dept, COUNT(*) FROM emp WHERE salary > 50000 GROUP BY dept HAVING COUNT(*) > 5`

**Q6. What is the difference between INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN?**
> - `INNER JOIN`: returns rows with matching values in BOTH tables
> - `LEFT JOIN`: all rows from left + matching from right (NULLs for no match on right)
> - `RIGHT JOIN`: all rows from right + matching from left (NULLs for no match on left)
> - `FULL OUTER JOIN`: all rows from both tables (NULLs for non-matching on either side)

**Q7. What is the difference between ROW_NUMBER(), RANK(), and DENSE_RANK()?**
> - `ROW_NUMBER()`: always unique; no ties; 1, 2, 3, 4
> - `RANK()`: ties get same rank; next rank skips positions; 1, 1, 3, 4
> - `DENSE_RANK()`: ties get same rank; no gaps; 1, 1, 2, 3

**Q8. What is a CTE and when would you use it over a subquery?**
> CTE (Common Table Expression) is a named temporary result set defined with `WITH`. Use CTEs when:
> - Query needs to reference the same subquery multiple times
> - Recursive queries (hierarchies, trees)
> - Improving readability over nested subqueries
> - Writing multiple CTEs in a single query
> CTE vs subquery: functionally equivalent in most cases; CTE is not materialized by default

**Q9. What is parameter sniffing and how do you resolve it?**
> SQL Server compiles a stored procedure plan based on the parameter values used in the FIRST execution. This plan may be suboptimal for other parameter values.
> Fixes:
> - `OPTION (RECOMPILE)` — recompile on every execution
> - `OPTION (OPTIMIZE FOR (@p = value))` — optimize for a specific value
> - `OPTION (OPTIMIZE FOR UNKNOWN)` — use average statistics
> - Local variable workaround — compiler can't sniff local variables
> - Query Store force plan
> - Multiple procedures for different parameter ranges

**Q10. What is the difference between a Primary Key and a Unique Key?**
> | Aspect | Primary Key | Unique Key |
> |---|---|---|
> | NULLs | Not allowed | One NULL per column allowed |
> | Count | One per table | Multiple per table |
> | Clustered Index | Created by default | Non-clustered by default |
> | Purpose | Row identity | Uniqueness constraint |

**Q11. What is a Stored Procedure and what are its advantages?**
> Precompiled T-SQL code block stored in the database.
> Advantages: plan caching (reuse), reduced network traffic, security (grant EXEC without table access), encapsulation of business logic, reduced SQL injection surface (with parameterization)

**Q12. What is a View and what are its types?**
> Virtual table based on a SELECT query. Types:
> - Standard view (no materialization)
> - Indexed view (materialized, requires SCHEMABINDING + clustered index)
> - Partitioned view (UNION ALL of tables across servers)
> Benefits: security, simplification, abstraction

**Q13. What is the difference between UNION and UNION ALL?**
> - `UNION`: combines result sets and removes duplicate rows (uses sort/hash to de-duplicate — more expensive)
> - `UNION ALL`: combines all rows including duplicates (faster, no de-dup step)
> Both require same number of columns and compatible data types

**Q14. What are isolation levels in SQL Server?**
> In order of increasing isolation:
> 1. READ UNCOMMITTED — dirty reads, no locks on reads
> 2. READ COMMITTED (default) — no dirty reads; shared locks released after read
> 3. REPEATABLE READ — no non-repeatable reads; shared locks held until transaction end
> 4. SERIALIZABLE — no phantom reads; range locks
> 5. SNAPSHOT — optimistic; readers see consistent snapshot; no read locks
> 6. READ COMMITTED SNAPSHOT (RCSI) — version-based READ COMMITTED; no read-write blocking

**Q15. How does a deadlock occur and how do you prevent it?**
> Deadlock: two sessions each hold a resource the other needs.
> Prevention strategies:
> - Access objects in the same order across all transactions
> - Keep transactions short
> - Use RCSI/Snapshot to eliminate read-write deadlocks
> - Index properly to reduce lock duration
> - Minimize lock scope (avoid table locks)
> - `SET DEADLOCK_PRIORITY` to control victim selection

**Q16. What is the difference between EXISTS and IN?**
> - `EXISTS` stops at the first matching row (short-circuits); better for large sets; correlated
> - `IN` evaluates the full subquery; materializes the inner result; can be better for small sets
> - `NOT EXISTS` is generally safer/faster than `NOT IN` when NULLs may be present (NOT IN returns empty if NULL exists in inner result)

**Q17. What is a Temp Table vs Table Variable vs CTE?**
> | Feature | Temp Table | Table Variable | CTE |
> |---|---|---|---|
> | Statistics | Yes | No (pre-2019) | N/A |
> | Indexes | Yes | Limited | N/A |
> | Scope | Session | Batch | Query |
> | Transactions | Participate | Don't rollback | N/A |
> | Size | Large OK | Small preferred | N/A |
> | tempdb | Yes | Yes | No |

**Q18. What is an Execution Plan and how do you read it?**
> Visual or XML representation of the steps SQL Server takes to execute a query. Key operators:
> - Index Seek (good — targeted), Index Scan (reads entire index), Table Scan (no index)
> - Key Lookup (non-covering index — potential issue at scale)
> - Nested Loop (small inner), Hash Match (medium-large), Merge Join (sorted inputs)
> Fat arrows = high row count; check estimated vs actual rows for cardinality issues

**Q19. Write a query to find the Nth highest salary.**
```sql
-- Using DENSE_RANK
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) ranked
WHERE rnk = N;

-- Using OFFSET-FETCH (N=2 example)
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
OFFSET N-1 ROWS FETCH NEXT 1 ROW ONLY;
```

**Q20. Write a query to find duplicate records.**
```sql
SELECT column1, column2, COUNT(*) AS cnt
FROM TableName
GROUP BY column1, column2
HAVING COUNT(*) > 1;
```

**Q21. What is the difference between CHAR and VARCHAR?**
> - `CHAR(n)`: fixed length; always n bytes; padded with spaces; faster for fixed-length data
> - `VARCHAR(n)`: variable length; stores only actual data + 2-byte overhead; saves space for variable-length data

**Q22. What is a correlated subquery?**
> A subquery that references columns from the outer query. Evaluated once per row of the outer query (row-by-row). Often replaceable with JOINs or window functions for better performance.
```sql
SELECT e.Name, e.Salary
FROM Employee e
WHERE e.Salary > (SELECT AVG(e2.Salary) FROM Employee e2 WHERE e2.DeptID = e.DeptID);
```

**Q23. Explain the ORDER OF EXECUTION of a SQL query.**
> FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → TOP/OFFSET

**Q24. What is indexing and when should you NOT add an index?**
> Indexes speed up reads but slow down writes (INSERT/UPDATE/DELETE must maintain index).
> Avoid indexes on: small tables, columns with very low cardinality (e.g., boolean), tables with heavy INSERT/UPDATE loads, columns rarely used in WHERE/JOIN

**Q25. What is the difference between a Function and a Stored Procedure?**
> | Aspect | Function | Stored Procedure |
> |---|---|---|
> | Return | Must return value | Optional (via OUTPUT or RETURN) |
> | Usage | SELECT, WHERE, JOIN | EXEC only |
> | Transaction | Cannot have (in UDF) | Can BEGIN/COMMIT/ROLLBACK |
> | Side effects | None (scalar/iTVF) | Can modify data |
> | DML | Only in mTVF | Full DML support |

---

### PRIORITY: MEDIUM (Frequently Asked, Somewhat Advanced)

**Q26. What is a trigger and what are the types?**
> Code that fires automatically in response to DML/DDL events.
> - **AFTER trigger**: runs after the statement succeeds; INSERTED and DELETED magic tables available
> - **INSTEAD OF trigger**: replaces the original statement; commonly on views; used for complex updatable view logic
> - **DDL trigger**: fires on CREATE/ALTER/DROP events
> - Triggers fire once per STATEMENT, not per row

**Q27. What is the difference between Scalar UDF, Inline TVF, and Multi-Statement TVF?**
> - **Scalar UDF**: returns single value; avoid in WHERE/JOIN on large tables (row-by-row pre-2019)
> - **Inline TVF**: single SELECT, no BEGIN/END; treated like a view; best performance
> - **Multi-Statement TVF**: uses table variable, multiple T-SQL statements; worse optimizer estimates

**Q28. What is PIVOT and how do you implement it?**
```sql
SELECT * FROM (
    SELECT Product, Quarter, Sales FROM SalesData
) src
PIVOT (SUM(Sales) FOR Quarter IN ([Q1],[Q2],[Q3],[Q4])) pvt;
```
> Dynamic PIVOT required when column values are unknown at compile time.

**Q29. What is COALESCE vs ISNULL?**
> - `ISNULL(a, b)`: SQL Server proprietary; 2 args only; return type = first arg's type
> - `COALESCE(a, b, c, ...)`: ANSI standard; multiple args; return type = highest precedence type
> - Key difference: COALESCE evaluates the check expression multiple times (sargability concern), ISNULL only once

**Q30. What is a covering index?**
> An index that contains all columns needed by a query (key columns + INCLUDE columns), eliminating the need for a Key Lookup. The INCLUDE clause adds non-key columns only in the leaf level of the index.

**Q31. How do you handle NULL in SQL Server?**
> - NULL ≠ NULL; use IS NULL / IS NOT NULL
> - ISNULL(), COALESCE() for substitution
> - NULLIF() to produce NULL conditionally
> - Aggregate functions ignore NULLs (except COUNT(*))
> - NULL in IN() / NOT IN() — be careful; NOT IN with NULL in list returns no rows
> - NULL in CASE WHEN — ELSE branch returns NULL if no WHEN matches and no ELSE

**Q32. What is DBCC CHECKDB?**
> Checks logical and physical integrity of a SQL Server database.
> - Checks allocation consistency, index integrity, row and page consistency
> - `DBCC CHECKDB('dbname', REPAIR_REBUILD)` — fix without data loss
> - `DBCC CHECKDB('dbname', REPAIR_ALLOW_DATA_LOSS)` — last resort; may lose data
> - Run during maintenance windows; can be resource-intensive on large databases

**Q33. What is Query Store and why is it useful?**
> SQL Server 2016+ feature that persists query plans and runtime statistics. Used to:
> - Identify plan regressions after upgrades
> - Force a specific good plan without code changes
> - Automatic plan correction (SQL 2017+)
> - Analyze top resource-consuming queries

**Q34. What are DMVs and name some important ones?**
> Dynamic Management Views — system views that expose SQL Server internal state.
> Key ones: `sys.dm_exec_requests`, `sys.dm_exec_sessions`, `sys.dm_exec_query_stats`, `sys.dm_os_wait_stats`, `sys.dm_db_index_usage_stats`, `sys.dm_db_missing_index_details`

**Q35. What is In-Memory OLTP and when should you use it?**
> Memory-optimized tables and natively compiled procedures for extreme OLTP performance. Use when:
> - High-contention hot tables (10K+ TPS)
> - Latch contention on disk-based tables
> - Queue patterns
> - Session state management
> Avoid for large tables that don't fit in RAM, complex queries better on disk

**Q36. What is the difference between ROWCOUNT and @@ROWCOUNT?**
> - `@@ROWCOUNT`: returns number of rows affected by the last statement; must be captured immediately
> - `SET ROWCOUNT n`: limits DML to n rows (deprecated for SELECT/DML, still works for legacy code)
> - `@@ROWCOUNT` is reset to 0 by statements that don't affect rows (e.g., IF, DECLARE)

**Q37. What is NOLOCK hint and when is it dangerous?**
> `WITH (NOLOCK)` = READ UNCOMMITTED isolation — reads dirty (uncommitted) data.
> Risks: dirty reads, phantom reads, non-repeatable reads, reading rolled-back data, reading rows twice or missing rows due to page splits. Use only for truly approximate/reporting queries where exact accuracy is not critical.

**Q38. What is table partitioning and what are its benefits?**
> Divides a large table into smaller physical segments based on column values (usually date).
> Benefits: partition elimination (only scan relevant partitions), partition switching (near-instant archival), maintenance (rebuild single partition), improved query performance on large tables

**Q39. What is the difference between SNAPSHOT isolation and READ COMMITTED SNAPSHOT?**
> - **SNAPSHOT**: transaction-level; uses snapshot from transaction start time; enabled per connection: `SET TRANSACTION ISOLATION LEVEL SNAPSHOT`
> - **RCSI (Read Committed Snapshot Isolation)**: database-level; each statement sees committed snapshot at statement start; transparent to application; enabled with: `ALTER DATABASE db SET READ_COMMITTED_SNAPSHOT ON`

**Q40. How does SQL Server handle implicit vs explicit conversions?**
> - **Implicit**: SQL Server converts automatically (based on data type precedence)
> - **Explicit**: `CAST(expr AS type)` or `CONVERT(type, expr, style)`
> - Implicit conversion on indexed column in WHERE may prevent index seek (SARGability issue)
> - `TRY_CAST`, `TRY_CONVERT`, `TRY_PARSE` — return NULL on failure instead of error

**Q41. What is MERGE statement?**
> Combines INSERT, UPDATE, DELETE in a single statement based on a join condition.
```sql
MERGE TargetTable AS t
USING SourceTable AS s ON t.ID = s.ID
WHEN MATCHED THEN UPDATE SET t.Col = s.Col
WHEN NOT MATCHED BY TARGET THEN INSERT (Col) VALUES (s.Col)
WHEN NOT MATCHED BY SOURCE THEN DELETE;
```
> Caution: MERGE has documented bugs in older versions; always use semi-colon after; audit for race conditions

**Q42. What is the difference between EXCEPT and INTERSECT?**
> Set operators that compare two result sets:
> - `EXCEPT`: returns rows in first set but NOT in second (like LEFT JOIN WHERE right IS NULL)
> - `INTERSECT`: returns rows present in BOTH sets
> Both remove duplicates (like UNION); use UNION ALL analogue for performance

**Q43. What is Transparent Data Encryption (TDE)?**
> Encrypts the physical database files (data files and log files) at rest. Encryption/decryption happens at page level, transparent to applications. Uses Database Encryption Key (DEK) protected by certificate or asymmetric key stored in master database.

**Q44. What is Row-Level Security (RLS)?**
> SQL Server 2016+ feature. Uses security predicates (inline TVFs) to filter rows based on the current user context. Types:
> - Filter predicates (SELECT, UPDATE, DELETE)
> - Block predicates (AFTER INSERT, AFTER UPDATE, BEFORE UPDATE, BEFORE DELETE)

**Q45. What is Dynamic Data Masking (DDM)?**
> Limits exposure of sensitive data by masking it for non-privileged users at the result set level. Masking functions: `default()`, `partial(prefix, padding, suffix)`, `email()`, `random(low, high)`. Does NOT encrypt data; users with SELECT permission can potentially bypass.

---

### PRIORITY: LOW (Less Common but Good to Know)

**Q46. What is CLR Integration in SQL Server?**
> Allows running .NET (C#/VB.NET) code inside SQL Server as CLR Stored Procedures, Functions, Triggers, Types, or Aggregates. Use for computation-heavy tasks not well-suited for T-SQL (string manipulation, math, complex logic). Disabled by default; enable with `sp_configure 'clr enabled', 1`.

**Q47. What is Full-Text Search in SQL Server?**
> Allows linguistic searches on character-based columns. Uses Full-Text Index on a Full-Text Catalog. Key predicates: `CONTAINS()`, `FREETEXT()`, `CONTAINSTABLE()`, `FREETEXTTABLE()`. Supports thesaurus, stopwords, stemming, proximity searches.

**Q48. What are Temporal Tables?**
> System-versioned tables that automatically track historical data with `ValidFrom`/`ValidTo` period columns. Query history with `FOR SYSTEM_TIME AS OF '2024-01-01'`. History table stores old versions. Use for audit, slowly changing dimensions, point-in-time analysis.

**Q49. What are Graph Tables in SQL Server?**
> Node tables (entities) and Edge tables (relationships) for graph data. Use `MATCH` clause for pattern matching. Useful for social networks, fraud detection, recommendation systems.

**Q50. What is Always Encrypted?**
> Feature that encrypts column values on the client side. The SQL Server engine never sees plaintext. Two key types: Column Master Key (CMK) stored in trusted key store, Column Encryption Key (CEK) stored in database. Supports equality comparisons with deterministic encryption; randomized encryption for sensitive data without queries.

**Q51. What is a Linked Server?**
> Allows SQL Server to execute commands against external data sources (another SQL Server, Oracle, Excel, etc.). Created with `sp_addlinkedserver`. Queried with four-part naming or `OPENQUERY`. Performance caution: data often pulled to local server.

**Q52. What are Extended Events?**
> Lightweight, high-performance event tracking system. Replacement for SQL Profiler and SQL Trace. Uses events, predicates, actions, and targets (ring buffer, file, histogram). Lower overhead than Profiler; suitable for production monitoring.

**Q53. What is FILESTREAM and FILETABLE?**
> - **FILESTREAM**: stores VARBINARY(MAX) data in the NTFS file system while maintaining transactional consistency. Accessed via T-SQL and Win32 file APIs.
> - **FILETABLE**: builds on FILESTREAM; presents a share-accessible folder with SQL table semantics.

**Q54. What is PolyBase?**
> Allows SQL Server to query external data sources (Hadoop, Azure Blob, S3, Oracle, Teradata) using T-SQL. Data virtualization — no need to import data. SQL Server 2022 supports S3-compatible object storage.

**Q55. What is the difference between OLTP and OLAP?**
> | Aspect | OLTP | OLAP |
> |---|---|---|
> | Purpose | Transactional operations | Analytical/reporting |
> | Data | Current, operational | Historical, aggregated |
> | Design | Normalized (3NF) | Denormalized (Star/Snowflake) |
> | Indexes | Row store | Columnstore preferred |
> | Query size | Small, targeted | Large, full scans |
> | Write pattern | High concurrent writes | Bulk loads |

---

## SECTION 3 — SCENARIO-BASED QUESTIONS {#scenario-based-questions}

---

### CATEGORY A — Query Writing Scenarios (Most Common on Coding Platforms)

**Scenario 1: Find employees earning more than their department's average salary.**
```sql
SELECT e.EmployeeID, e.Name, e.Salary, e.DepartmentID
FROM Employee e
WHERE e.Salary > (
    SELECT AVG(e2.Salary) FROM Employee e2 WHERE e2.DepartmentID = e.DepartmentID
);
-- Or with window function (more efficient)
SELECT EmployeeID, Name, Salary, DepartmentID
FROM (
    SELECT EmployeeID, Name, Salary, DepartmentID,
           AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvg
    FROM Employee
) t
WHERE Salary > DeptAvg;
```

**Scenario 2: Find the second highest salary without using TOP or LIMIT.**
```sql
SELECT MAX(Salary) AS SecondHighest
FROM Employee
WHERE Salary < (SELECT MAX(Salary) FROM Employee);
```

**Scenario 3: Get the running total of sales by date.**
```sql
SELECT OrderDate, Amount,
       SUM(Amount) OVER (ORDER BY OrderDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Orders;
```

**Scenario 4: Find customers who placed orders in every month of 2024.**
```sql
SELECT CustomerID
FROM Orders
WHERE YEAR(OrderDate) = 2024
GROUP BY CustomerID
HAVING COUNT(DISTINCT MONTH(OrderDate)) = 12;
```

**Scenario 5: Delete duplicate rows keeping only one (with lowest ID).**
```sql
DELETE FROM Employee
WHERE EmployeeID NOT IN (
    SELECT MIN(EmployeeID)
    FROM Employee
    GROUP BY FirstName, LastName, DepartmentID
);
-- Or with CTE (preferred)
WITH CTE AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY FirstName, LastName, DepartmentID ORDER BY EmployeeID) AS rn
    FROM Employee
)
DELETE FROM CTE WHERE rn > 1;
```

**Scenario 6: Pivot monthly sales data from rows to columns.**
```sql
SELECT ProductID,
    SUM(CASE WHEN Month = 'Jan' THEN Sales END) AS Jan,
    SUM(CASE WHEN Month = 'Feb' THEN Sales END) AS Feb,
    SUM(CASE WHEN Month = 'Mar' THEN Sales END) AS Mar
FROM MonthlySales
GROUP BY ProductID;
```

**Scenario 7: Get all employees and their manager names (self-join / recursive CTE).**
```sql
-- Self Join
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employee e
LEFT JOIN Employee m ON e.ManagerID = m.EmployeeID;

-- Recursive CTE for full hierarchy
WITH Hierarchy AS (
    SELECT EmployeeID, Name, ManagerID, 0 AS Level
    FROM Employee WHERE ManagerID IS NULL
    UNION ALL
    SELECT e.EmployeeID, e.Name, e.ManagerID, h.Level + 1
    FROM Employee e
    INNER JOIN Hierarchy h ON e.ManagerID = h.EmployeeID
)
SELECT * FROM Hierarchy ORDER BY Level;
```

**Scenario 8: Find products never ordered.**
```sql
-- NOT IN
SELECT ProductID, ProductName FROM Products
WHERE ProductID NOT IN (SELECT ProductID FROM OrderDetails);

-- NOT EXISTS (preferred when NULLs possible)
SELECT p.ProductID, p.ProductName FROM Products p
WHERE NOT EXISTS (SELECT 1 FROM OrderDetails od WHERE od.ProductID = p.ProductID);

-- LEFT JOIN
SELECT p.ProductID, p.ProductName FROM Products p
LEFT JOIN OrderDetails od ON p.ProductID = od.ProductID
WHERE od.ProductID IS NULL;
```

**Scenario 9: Calculate month-over-month growth percentage.**
```sql
SELECT Month, Revenue,
       LAG(Revenue) OVER (ORDER BY Month) AS PrevRevenue,
       ROUND(100.0 * (Revenue - LAG(Revenue) OVER (ORDER BY Month))
             / NULLIF(LAG(Revenue) OVER (ORDER BY Month), 0), 2) AS GrowthPct
FROM MonthlyRevenue;
```

**Scenario 10: Find consecutive days with sales (gaps and islands problem).**
```sql
WITH Numbered AS (
    SELECT SaleDate,
           ROW_NUMBER() OVER (ORDER BY SaleDate) AS rn
    FROM Sales
),
Islands AS (
    SELECT SaleDate, DATEADD(DAY, -rn, SaleDate) AS GroupKey
    FROM Numbered
)
SELECT MIN(SaleDate) AS StartDate, MAX(SaleDate) AS EndDate,
       DATEDIFF(DAY, MIN(SaleDate), MAX(SaleDate)) + 1 AS ConsecutiveDays
FROM Islands
GROUP BY GroupKey
HAVING COUNT(*) >= 2
ORDER BY StartDate;
```

**Scenario 11: Get top 3 selling products per category.**
```sql
SELECT Category, ProductName, TotalSales
FROM (
    SELECT Category, ProductName, TotalSales,
           DENSE_RANK() OVER (PARTITION BY Category ORDER BY TotalSales DESC) AS rnk
    FROM ProductSales
) ranked
WHERE rnk <= 3;
```

**Scenario 12: Transpose rows to columns without PIVOT keyword.**
```sql
SELECT EmployeeID,
    MAX(CASE WHEN AttributeName = 'Phone' THEN AttributeValue END) AS Phone,
    MAX(CASE WHEN AttributeName = 'Email' THEN AttributeValue END) AS Email,
    MAX(CASE WHEN AttributeName = 'Address' THEN AttributeValue END) AS Address
FROM EmployeeAttributes
GROUP BY EmployeeID;
```

---

### CATEGORY B — Performance and Optimization Scenarios

**Scenario 13: A query is running slowly. How do you troubleshoot it?**
> Step-by-step approach:
> 1. Capture the actual execution plan — look for high-cost operators
> 2. Check for Table Scan / Index Scan → add/fix indexes
> 3. Look for Key Lookups → create covering index (add INCLUDE columns)
> 4. Check estimated vs actual rows → statistics may be outdated → `UPDATE STATISTICS`
> 5. Check for implicit conversions in WHERE clause (SARGability issue)
> 6. Look for missing indexes in execution plan warnings
> 7. Check wait stats: `sys.dm_os_wait_stats`, `sys.dm_exec_requests`
> 8. Check if parameter sniffing is the issue → test with `OPTION (RECOMPILE)`
> 9. Review Query Store for plan regressions
> 10. Check blocking: `sys.dm_exec_sessions`, `sys.dm_os_waiting_tasks`

**Scenario 14: A stored procedure runs fast the first time but slowly on subsequent calls.**
> Classic parameter sniffing issue in reverse — OR the first call compiled with a bad plan that gets cached.
> Solutions: use `OPTION (RECOMPILE)`, local variable workaround, optimize for specific value, or force plan via Query Store

**Scenario 15: Fragmented indexes causing performance issues. What do you do?**
```sql
-- Check fragmentation
SELECT index_id, avg_fragmentation_in_percent, page_count
FROM sys.dm_db_index_physical_stats(DB_ID(), OBJECT_ID('TableName'), NULL, NULL, 'LIMITED');

-- < 5% fragmentation: no action
-- 5-30% fragmentation: REORGANIZE (online, incremental)
ALTER INDEX idx_name ON TableName REORGANIZE;

-- > 30% fragmentation: REBUILD
ALTER INDEX idx_name ON TableName REBUILD WITH (ONLINE = ON); -- Enterprise only for ONLINE
```

**Scenario 16: Users are reporting deadlocks. How do you identify and fix?**
> 1. Enable deadlock trace: `DBCC TRACEON(1222, -1)` or use Extended Events / System Health session
> 2. Analyze deadlock XML: identify victim, resources involved, queries involved
> 3. Fix: consistent access order, shorter transactions, add/improve indexes to reduce lock duration, consider RCSI
> 4. Monitor ongoing: `sys.dm_exec_requests` for blocking chains

**Scenario 17: tempdb is growing rapidly. What are the causes and solutions?**
> Causes: large sorts/hash operations spilling to tempdb, version store growth (RCSI/Snapshot), temp tables/table variables in loops, row versioning triggers, DBCC operations
> Solutions: add memory to reduce spills, check version store size, fix queries that create excessive temp objects, scale tempdb data files (one per CPU core, up to 8)

**Scenario 18: A table has no indexes (HEAP). When should you add a clustered index vs leave it as a heap?**
> Heap benefits: faster bulk inserts (no page splits), forwarding pointers allow in-place updates
> Add clustered index when: range queries exist, frequent joins on the table, large table with selective queries
> Keep as heap: staging/landing tables for ETL, insert-only tables with no lookups

**Scenario 19: How do you optimize a query with many JOINs?**
> - Ensure JOIN columns are indexed (both sides)
> - Filter early — push WHERE conditions close to the source tables
> - Avoid functions on JOIN columns (prevents index seek)
> - Check execution plan for join type — Nested Loop for small sets, Hash Match for large
> - Use CTEs to break up complexity for readability (not necessarily performance)
> - Consider indexed views for frequently run complex JOINs
> - Statistics must be up to date for optimizer to choose correct join order

**Scenario 20: How would you improve a reporting query that runs full table scans on a 500M row table?**
> - Evaluate columnstore index (CCI) — ideal for analytical aggregations
> - Partition the table by date; add partition elimination conditions to WHERE
> - Create summary/aggregate tables and materialize with indexed views or ETL
> - Use Query Store to compare plan options
> - Consider moving reporting to a readable AG secondary
> - Evaluate partitioned views across multiple servers

---

### CATEGORY C — Design and Architecture Scenarios

**Scenario 21: Design a database to store employee hierarchy (org chart).**
```sql
-- Adjacency list model
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    Name NVARCHAR(100),
    ManagerID INT NULL REFERENCES Employee(EmployeeID)
);
-- Query hierarchy with recursive CTE (see Scenario 7)

-- Alternative: HierarchyID data type (built-in)
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    Name NVARCHAR(100),
    OrgNode HIERARCHYID,
    OrgLevel AS OrgNode.GetLevel()
);
CREATE UNIQUE INDEX ux_orgnode ON Employee (OrgNode);
CREATE INDEX ix_orglevel ON Employee (OrgLevel, OrgNode);
```

**Scenario 22: Implement an audit trail for a table — track all changes (who, when, what).**
> Options:
> 1. **Temporal Tables** (SQL 2016+): automatic, low overhead, system-managed
> 2. **AFTER Trigger**: custom audit table, full control over columns captured
> 3. **Change Data Capture (CDC)**: asynchronous log-based; minimal overhead on source table
> 4. **Change Tracking**: lightweight; tracks what rows changed, not what values changed
> Choose based on: whether you need before/after values, latency requirements, overhead tolerance

**Scenario 23: How do you implement soft delete (marking records as deleted instead of physically deleting)?**
```sql
-- Add IsDeleted column
ALTER TABLE Customer ADD IsDeleted BIT NOT NULL DEFAULT 0, DeletedAt DATETIME2 NULL, DeletedBy INT NULL;

-- Create filtered index for active records
CREATE INDEX ix_customer_active ON Customer (CustomerID) WHERE IsDeleted = 0;

-- Create view for application use
CREATE VIEW ActiveCustomers AS
SELECT * FROM Customer WHERE IsDeleted = 0;

-- Soft delete procedure
UPDATE Customer SET IsDeleted = 1, DeletedAt = SYSDATETIME(), DeletedBy = @UserID
WHERE CustomerID = @CustomerID;
```

**Scenario 24: Design a schema for a multi-tenant SaaS application.**
> Options:
> 1. **Separate databases per tenant**: full isolation, easy backup/restore per tenant, complex management
> 2. **Shared database, separate schemas**: moderate isolation, shared maintenance
> 3. **Shared database, shared schema + TenantID column**: most efficient resource use, risk of data leakage
> For option 3: add TenantID to every table, use Row-Level Security to enforce isolation, filtered indexes on TenantID

**Scenario 25: A nightly ETL job is taking too long. How do you optimize it?**
> - Use `BULK INSERT` or `bcp` for large data loads
> - Drop and rebuild indexes after load (instead of maintaining during insert)
> - Disable triggers and constraints during load, re-enable after
> - Use minimal logging (BULK_LOGGED recovery model during ETL window)
> - Partition switching for near-zero downtime table swap
> - Parallelize loads by partition or range
> - Batch large DELETE/UPDATE operations (avoid huge transactions/log growth)
> - Stage data in temp tables, then single INSERT...SELECT to final table

---

### CATEGORY D — Troubleshooting and Operational Scenarios

**Scenario 26: Database is running out of disk space. What do you check?**
> 1. Check data file and log file sizes: `sys.database_files`
> 2. Log file growth — log not being backed up (full recovery model with no log backup)
> 3. Version store growth (RCSI/Snapshot) in tempdb: `sys.dm_db_file_space_usage`
> 4. Index fragmentation causing excessive page allocations
> 5. Runaway temp table usage in long-running queries
> Fix: add log backup job, enable log compression, shrink if last resort (`DBCC SHRINKFILE`)

**Scenario 27: Transaction log is full (Error 9002). What do you do?**
> - Immediate: take a transaction log backup (releases inactive log space)
> - If log backup not possible: `DBCC SQLPERF(LOGSPACE)` to check usage, look for long-running transactions: `DBCC OPENTRAN`
> - Increase log file size (auto-growth or manual)
> - Switch to SIMPLE recovery model temporarily (if acceptable) and run CHECKPOINT
> - Kill the blocking long-running transaction (data loss risk)

**Scenario 28: You find a production table is missing its clustered index (HEAP with many rows). What's your plan?**
> 1. Analyze: check current usage, query patterns (`sys.dm_db_index_usage_stats`)
> 2. Identify best clustered key: narrow, unique, ever-increasing (INT IDENTITY or DATETIME)
> 3. Create with minimal impact: `CREATE CLUSTERED INDEX ... WITH (ONLINE = ON)` (Enterprise) or during low-traffic window
> 4. Monitor: check fragmentation after load, validate query plans improved

**Scenario 29: You need to update 10 million rows in a production table. How do you do it safely?**
```sql
-- Batch update to avoid long-running transaction and log growth
DECLARE @BatchSize INT = 10000, @Rows INT = 1;
WHILE @Rows > 0
BEGIN
    UPDATE TOP (@BatchSize) LargeTable
    SET Status = 'Processed'
    WHERE Status = 'Pending';
    SET @Rows = @@ROWCOUNT;
    WAITFOR DELAY '00:00:01'; -- Brief pause to reduce blocking
END;
```

**Scenario 30: How do you recover from accidental DELETE of 100,000 rows?**
> Options (in order of preference):
> 1. **Transaction not committed**: `ROLLBACK TRANSACTION`
> 2. **Transaction committed, recent**: Restore to point-in-time from log backup chain (requires FULL recovery model and log backups)
> 3. **Temporal table in use**: query history table: `SELECT * FROM Table FOR SYSTEM_TIME AS OF 'before_delete_time'`
> 4. **No log backups (SIMPLE mode)**: restore last FULL or DIFFERENTIAL backup to another database, extract deleted rows, re-insert
> 5. **Third-party log readers**: ApexSQL Log, Redgate SQL Log Rescue — parse transaction log

**Scenario 31: CPU is spiking to 100% on the SQL Server. How do you diagnose?**
```sql
-- Find top CPU-consuming queries right now
SELECT TOP 10 qs.total_worker_time/qs.execution_count AS avg_cpu,
       qs.total_worker_time, qs.execution_count,
       SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
           ((CASE WHEN qs.statement_end_offset = -1 THEN LEN(CONVERT(NVARCHAR(MAX), st.text))*2
             ELSE qs.statement_end_offset END - qs.statement_start_offset)/2)+1) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY qs.total_worker_time DESC;

-- Check for parallel query waits
SELECT * FROM sys.dm_os_wait_stats WHERE wait_type = 'CXPACKET' ORDER BY waiting_tasks_count DESC;
```
> Common causes: missing indexes causing large scans, implicit conversions, recompilations, bad cardinality estimates, excessive parallelism (set MAXDOP appropriately)

**Scenario 32: How do you handle the situation where a table is locked and blocking many users?**
```sql
-- Find the head blocker
SELECT blocking_session_id, session_id, wait_type, wait_time, status
FROM sys.dm_exec_requests
WHERE blocking_session_id > 0;

-- Get the blocking query
SELECT st.text FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) st
WHERE r.session_id = <blocking_session_id>;

-- Kill if necessary (after confirming with application team)
KILL <blocking_session_id>;
```

**Scenario 33: How do you implement pagination in SQL Server?**
```sql
-- OFFSET-FETCH (SQL Server 2012+, recommended)
SELECT ProductID, ProductName, Price
FROM Products
ORDER BY ProductID
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;

-- Keyset pagination (better for deep pages — avoid OFFSET overhead)
SELECT TOP (@PageSize) ProductID, ProductName, Price
FROM Products
WHERE ProductID > @LastSeenID
ORDER BY ProductID;
```

**Scenario 34: How do you compare data between two tables to find differences?**
```sql
-- Find rows in TableA not in TableB
SELECT * FROM TableA EXCEPT SELECT * FROM TableB;

-- Find rows in TableB not in TableA
SELECT * FROM TableB EXCEPT SELECT * FROM TableA;

-- Find all differences with source
SELECT 'InA_NotInB' AS Source, * FROM TableA
EXCEPT
SELECT 'InA_NotInB', * FROM TableB
UNION ALL
SELECT 'InB_NotInA', * FROM TableB
EXCEPT
SELECT 'InB_NotInA', * FROM TableA;

-- tablediff utility (command line): compares tables including schema
```

**Scenario 35: How do you implement a queue in SQL Server?**
```sql
-- FIFO Queue using OUTPUT
CREATE TABLE MessageQueue (
    MessageID INT IDENTITY PRIMARY KEY,
    Payload NVARCHAR(MAX),
    EnqueuedAt DATETIME2 DEFAULT SYSDATETIME(),
    Status TINYINT DEFAULT 0 -- 0=Pending, 1=Processing, 2=Done
);

-- Dequeue (atomic; avoids race conditions)
WITH TopMessage AS (
    SELECT TOP 1 * FROM MessageQueue WITH (UPDLOCK, READPAST)
    WHERE Status = 0 ORDER BY MessageID
)
UPDATE TopMessage SET Status = 1
OUTPUT DELETED.MessageID, DELETED.Payload;

-- Or use Service Broker for production-grade queuing
```
> `WITH (UPDLOCK, READPAST)`: UPDLOCK prevents two readers from grabbing the same row; READPAST skips locked rows

**Scenario 36: How do you implement a slowly changing dimension (SCD Type 2)?**
```sql
-- SCD Type 2: keep full history with effective dates
CREATE TABLE DimCustomer (
    SurrogateKey INT IDENTITY PRIMARY KEY,
    CustomerID INT,
    CustomerName NVARCHAR(100),
    Address NVARCHAR(200),
    EffectiveDate DATE,
    ExpiryDate DATE,
    IsCurrent BIT
);

-- MERGE for SCD Type 2
MERGE DimCustomer AS target
USING (SELECT CustomerID, CustomerName, Address FROM Staging) AS source
    ON target.CustomerID = source.CustomerID AND target.IsCurrent = 1
WHEN MATCHED AND (target.CustomerName <> source.CustomerName OR target.Address <> source.Address) THEN
    UPDATE SET target.ExpiryDate = CAST(GETDATE() AS DATE), target.IsCurrent = 0
WHEN NOT MATCHED THEN
    INSERT (CustomerID, CustomerName, Address, EffectiveDate, ExpiryDate, IsCurrent)
    VALUES (source.CustomerID, source.CustomerName, source.Address, CAST(GETDATE() AS DATE), '9999-12-31', 1);

-- Insert new version for changed records
INSERT INTO DimCustomer (CustomerID, CustomerName, Address, EffectiveDate, ExpiryDate, IsCurrent)
SELECT s.CustomerID, s.CustomerName, s.Address, CAST(GETDATE() AS DATE), '9999-12-31', 1
FROM Staging s
INNER JOIN DimCustomer d ON s.CustomerID = d.CustomerID
WHERE d.IsCurrent = 0 AND d.ExpiryDate = CAST(GETDATE() AS DATE);
```

**Scenario 37: How do you safely rename a column in production with zero downtime?**
> Direct column rename (`sp_rename`) requires brief schema lock and breaks views/procs/code referencing old name.
> Zero-downtime approach:
> 1. Add new column alongside old column
> 2. Deploy app code to write to BOTH columns, read from OLD column
> 3. Backfill new column from old: `UPDATE ... SET new_col = old_col WHERE new_col IS NULL` (batched)
> 4. Deploy app code to read from NEW column
> 5. Deploy app code to stop writing to OLD column
> 6. Drop old column

**Scenario 38: You need to move a large amount of data from one table to another without locking. How?**
```sql
-- Batch insert with OUTPUT to track progress
DECLARE @BatchSize INT = 5000;
WHILE 1=1
BEGIN
    INSERT INTO TargetTable (Col1, Col2, Col3)
    SELECT TOP (@BatchSize) Col1, Col2, Col3
    FROM SourceTable
    WHERE NOT EXISTS (SELECT 1 FROM TargetTable t WHERE t.ID = SourceTable.ID);
    IF @@ROWCOUNT < @BatchSize BREAK;
    WAITFOR DELAY '00:00:00.1';
END;

-- For same-server moves: partition switching (near-instant, requires aligned partitions)
ALTER TABLE SourceTable SWITCH PARTITION 1 TO TargetTable PARTITION 1;
```

---

### CATEGORY E — Conceptual and Best Practice Scenarios

**Scenario 39: When would you choose a stored procedure over a view?**
> - Use **View** for: simple, read-only data abstraction, security masking, reusable SELECT logic, indexed/materialized results
> - Use **Stored Procedure** for: complex multi-step logic, transactions, conditional execution, INSERT/UPDATE/DELETE, input parameters affecting query shape, returning multiple result sets

**Scenario 40: A developer is using SELECT * everywhere. What are the risks?**
> - Retrieves unnecessary columns → extra I/O and network traffic
> - Breaks applications when columns are added/removed/reordered
> - Prevents covering index usage (index can't cover unknown column list)
> - Prevents indexed view usage (views with SELECT * can't be indexed)
> - Hides column dependencies — harder to maintain

**Scenario 41: How do you enforce referential integrity when foreign keys aren't possible?**
> - Use AFTER triggers to check parent existence before INSERT/UPDATE
> - Application-layer validation
> - Periodic data quality checks / reports
> - Consider whether denormalization is intentional (data warehouse, archive tables)

**Scenario 42: You need to store JSON data in SQL Server. What are your options?**
> 1. `NVARCHAR(MAX)` column with JSON functions (OPENJSON, JSON_VALUE, JSON_QUERY) — flexible, no structural enforcement
> 2. Parse JSON at insert time into normalized columns — better performance, enforced schema
> 3. XML data type — if XML format is preferred (stronger schema validation with XSD)
> 4. Azure SQL / SQL 2025: native JSON data type (check version availability)

**Scenario 43: How would you design an efficient logging table for high-volume writes?**
> - Use NVARCHAR(MAX) for flexible log messages
> - Minimal columns — avoid nullable columns, keep row width small
> - Delayed durability: `WITH (DELAYED_DURABILITY = FORCED)` on database/transaction — reduce log flush overhead (risk: up to 1 MB / 100ms of uncommitted log on crash)
> - Consider In-Memory OLTP (DURABILITY = SCHEMA_ONLY for non-critical logs)
> - Partition by date for archival
> - Avoid foreign keys on log table (blocks writes if parent table unavailable)
> - Use Service Broker for async logging

**Scenario 44: How do you handle schema changes (ALTER TABLE) in a large production table with zero downtime?**
> - Adding a nullable column: fast (metadata-only change in SQL 2012+)
> - Adding NOT NULL column with DEFAULT: SQL 2012+ is metadata-only if default value provided
> - Adding column without default (backfill required): add nullable, backfill in batches, then add NOT NULL constraint
> - Dropping column: only metadata change; space not reclaimed until rebuild
> - Renaming: use synonym or view transition strategy (see Scenario 37)
> - Online index rebuild: `ALTER INDEX ... REBUILD WITH (ONLINE = ON)` (Enterprise)

**Scenario 45: Your application is using ORM (e.g., Entity Framework). What SQL Server-specific issues should you watch for?**
> - N+1 query problem — ORM generates separate query per related entity → use eager loading / JOINs
> - SELECT * from ORM — all columns fetched regardless of what app uses
> - Missing indexes — ORM may not create optimal indexes
> - Implicit transactions per statement — may need batching
> - Parameterization — ORMs generally handle this but verify for raw SQL snippets
> - Connection pooling — ensure pool size appropriate
> - Long-running transactions — ORM may hold transaction open during user interaction

---

## APPENDIX — QUICK REFERENCE

### Key System Objects
```sql
-- Tables and columns
SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE = 'BASE TABLE';
SELECT * FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'MyTable';

-- Stored procedures
SELECT * FROM INFORMATION_SCHEMA.ROUTINES WHERE ROUTINE_TYPE = 'PROCEDURE';

-- View definition
SELECT OBJECT_DEFINITION(OBJECT_ID('schema.ViewName'));
-- or
EXEC sp_helptext 'schema.ViewName';

-- Index details
SELECT * FROM sys.indexes WHERE object_id = OBJECT_ID('schema.TableName');

-- Active sessions with query text
SELECT s.session_id, s.status, s.login_name, s.host_name, r.wait_type,
       r.wait_time/1000 AS wait_sec, st.text AS query_text
FROM sys.dm_exec_sessions s
LEFT JOIN sys.dm_exec_requests r ON s.session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) st
WHERE s.is_user_process = 1;
```

### Common Wait Types to Know
| Wait Type | Indicates |
|---|---|
| PAGEIOLATCH_SH / _EX | Physical I/O — disk bottleneck |
| LCK_M_X / LCK_M_S | Lock contention / blocking |
| CXPACKET | Parallelism — threads waiting for each other |
| WRITELOG | Log write latency — slow disk |
| SOS_SCHEDULER_YIELD | CPU pressure |
| ASYNC_NETWORK_IO | Client not consuming results fast enough |
| RESOURCE_SEMAPHORE | Memory grant wait — insufficient memory |
| LATCH_EX / LATCH_SH | Internal SQL Server structure contention |

### Interview Quick Tips
- Always mention ACID when discussing transactions
- Clustered index = physical data order; only one per table
- NOLOCK = READ UNCOMMITTED = dirty reads; avoid in financial/critical data
- EXISTS > IN for large result sets and when NULLs possible in NOT IN list
- SARGable = Search ARGument ABLE — index-friendly predicate (avoid functions on indexed columns)
- COALESCE is ANSI; ISNULL is SQL Server proprietary
- ROW_NUMBER has no ties; RANK has gaps; DENSE_RANK has no gaps
- Query Store survives restarts; plan cache does not
- TDE encrypts at rest; Always Encrypted encrypts in transit and at rest (client-side)
- Temporal tables track history automatically; CDC tracks changes from transaction log

---

---

## SECTION 4 — TAIWAN-BASED COMPANY INTERVIEW QUESTIONS

> Companies covered: TSMC, MediaTek, Foxconn (Hon Hai), ASUS, Acer, Quanta Computer, Compal,
> Pegatron, Wistron, Delta Electronics, Largan Precision, HTC, Catcher Technology, Synnex
>
> Industry focus: Semiconductor, Contract Manufacturing (EMS), Consumer Electronics, ERP/MES, Supply Chain

---

### 4.1 TSMC (Taiwan Semiconductor Manufacturing Company)

**Context**: TSMC interviews for Data Analyst, Data Engineer, MIS, and IT roles. SQL questions focus on
production data, wafer yield analysis, time-series aggregations, and supply chain metrics.

---

**TSMC-Q1 [High]: Monthly production drop detection — find wafer lots with >25% production decline vs previous month.**
```sql
WITH MonthlyProduction AS (
    SELECT
        ChipType,
        YEAR(ProductionDate)  AS Yr,
        MONTH(ProductionDate) AS Mo,
        SUM(WaferCount)       AS TotalWafers
    FROM WaferProduction
    GROUP BY ChipType, YEAR(ProductionDate), MONTH(ProductionDate)
),
WithPrevious AS (
    SELECT *,
           LAG(TotalWafers) OVER (PARTITION BY ChipType ORDER BY Yr, Mo) AS PrevMonthWafers
    FROM MonthlyProduction
)
SELECT ChipType, Yr, Mo, TotalWafers, PrevMonthWafers,
       ROUND(100.0 * (PrevMonthWafers - TotalWafers) / NULLIF(PrevMonthWafers, 0), 2) AS DropPct
FROM WithPrevious
WHERE TotalWafers < PrevMonthWafers * 0.75  -- more than 25% drop
ORDER BY DropPct ASC;
```

**TSMC-Q2 [High]: Identify top customers by revenue contribution percentage (customer segmentation).**
```sql
WITH CustomerRevenue AS (
    SELECT CustomerID, SUM(OrderValue) AS TotalRevenue
    FROM Orders
    GROUP BY CustomerID
),
TotalRevenue AS (
    SELECT SUM(TotalRevenue) AS GrandTotal FROM CustomerRevenue
)
SELECT c.CustomerID,
       c.TotalRevenue,
       ROUND(100.0 * c.TotalRevenue / t.GrandTotal, 2) AS RevenuePct,
       SUM(ROUND(100.0 * c.TotalRevenue / t.GrandTotal, 2))
           OVER (ORDER BY c.TotalRevenue DESC
                 ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS CumulativePct
FROM CustomerRevenue c
CROSS JOIN TotalRevenue t
ORDER BY c.TotalRevenue DESC;
-- Cumulative % identifies Pareto customers (top 20% driving 80% revenue)
```

**TSMC-Q3 [Medium]: Calculate wafer yield rate per production line per quarter.**
```sql
SELECT
    ProductionLine,
    YEAR(TestDate)    AS Yr,
    DATEPART(QUARTER, TestDate) AS Qtr,
    COUNT(*)          AS TotalWafers,
    SUM(CASE WHEN Result = 'PASS' THEN 1 ELSE 0 END) AS PassCount,
    ROUND(100.0 * SUM(CASE WHEN Result = 'PASS' THEN 1 ELSE 0 END) / COUNT(*), 2) AS YieldRate
FROM WaferTest
GROUP BY ProductionLine, YEAR(TestDate), DATEPART(QUARTER, TestDate)
ORDER BY ProductionLine, Yr, Qtr;
```

**TSMC-Q4 [Medium]: Find chip types where yield rate improved for 3 consecutive months.**
```sql
WITH MonthlyYield AS (
    SELECT ChipType,
           YEAR(TestDate)  AS Yr,
           MONTH(TestDate) AS Mo,
           ROUND(100.0 * SUM(CASE WHEN Result='PASS' THEN 1 ELSE 0 END) / COUNT(*), 2) AS YieldRate
    FROM WaferTest
    GROUP BY ChipType, YEAR(TestDate), MONTH(TestDate)
),
WithLags AS (
    SELECT *,
           LAG(YieldRate, 1) OVER (PARTITION BY ChipType ORDER BY Yr, Mo) AS Prev1,
           LAG(YieldRate, 2) OVER (PARTITION BY ChipType ORDER BY Yr, Mo) AS Prev2
    FROM MonthlyYield
)
SELECT ChipType, Yr, Mo, YieldRate
FROM WithLags
WHERE YieldRate > Prev1 AND Prev1 > Prev2;
```

**TSMC-Q5 [Medium]: Click-through rate analysis for marketing (common analytics question).**
```sql
SELECT
    CampaignID,
    COUNT(*)                                                          AS TotalImpressions,
    SUM(CASE WHEN EventType = 'click' THEN 1 ELSE 0 END)            AS TotalClicks,
    ROUND(100.0 *
          SUM(CASE WHEN EventType = 'click' THEN 1 ELSE 0 END) /
          NULLIF(COUNT(*), 0), 2)                                     AS CTR_Pct
FROM MarketingEvents
GROUP BY CampaignID
ORDER BY CTR_Pct DESC;
```

---

### 4.2 MediaTek

**Context**: MediaTek asks questions focused on chipset sales analytics, regional demand forecasting,
product feedback analysis, and string/timestamp handling. Online screening has 6 SQL MCQs + 3 coding problems.

---

**MediaTek-Q1 [High]: Aggregate chipset sales by region and quarter, show quarter-over-quarter change.**
```sql
WITH QuarterlySales AS (
    SELECT Region, YEAR(SaleDate) AS Yr, DATEPART(QUARTER, SaleDate) AS Qtr, SUM(Units) AS TotalUnits
    FROM ChipsetSales
    GROUP BY Region, YEAR(SaleDate), DATEPART(QUARTER, SaleDate)
)
SELECT Region, Yr, Qtr, TotalUnits,
       LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr) AS PrevQtrUnits,
       TotalUnits - LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr) AS QoQChange
FROM QuarterlySales
ORDER BY Region, Yr, Qtr;
```

**MediaTek-Q2 [High]: Find average product star ratings grouped by month (feedback analysis).**
```sql
SELECT
    ProductID,
    FORMAT(ReviewDate, 'yyyy-MM') AS ReviewMonth,
    ROUND(AVG(CAST(StarRating AS FLOAT)), 2) AS AvgRating,
    COUNT(*) AS ReviewCount
FROM ProductReviews
GROUP BY ProductID, FORMAT(ReviewDate, 'yyyy-MM')
ORDER BY ProductID, ReviewMonth;
```

**MediaTek-Q3 [High]: Filter North America tech companies with revenue over a threshold.**
```sql
SELECT CompanyName, Country, AnnualRevenue, Industry
FROM Companies
WHERE Country IN ('USA', 'Canada', 'Mexico')
  AND Industry = 'Technology'
  AND AnnualRevenue > 1000000000
ORDER BY AnnualRevenue DESC;
```

**MediaTek-Q4 [Medium]: Find products with declining ratings over 3 consecutive months.**
```sql
WITH MonthlyRating AS (
    SELECT ProductID,
           YEAR(ReviewDate) AS Yr, MONTH(ReviewDate) AS Mo,
           AVG(CAST(StarRating AS FLOAT)) AS AvgRating
    FROM ProductReviews
    GROUP BY ProductID, YEAR(ReviewDate), MONTH(ReviewDate)
),
WithLags AS (
    SELECT *,
           LAG(AvgRating, 1) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS Prev1,
           LAG(AvgRating, 2) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS Prev2
    FROM MonthlyRating
)
SELECT ProductID, Yr, Mo, AvgRating
FROM WithLags
WHERE AvgRating < Prev1 AND Prev1 < Prev2;
```

**MediaTek-Q5 [Medium]: String parsing — extract domain from email addresses.**
```sql
SELECT Email,
       SUBSTRING(Email, CHARINDEX('@', Email) + 1, LEN(Email)) AS Domain,
       LEFT(Email, CHARINDEX('@', Email) - 1)                  AS Username
FROM CustomerEmails;
```

**MediaTek-Q6 [Low]: What is the difference between CHAR, VARCHAR, and NVARCHAR? (MCQ type)**
> - `CHAR(n)`: fixed-length, non-Unicode (1 byte/char); pads with spaces
> - `VARCHAR(n)`: variable-length, non-Unicode (1 byte/char + 2-byte overhead)
> - `NVARCHAR(n)`: variable-length, Unicode (2 bytes/char); use for multilingual data (Chinese, Japanese characters)
> MediaTek often stores product descriptions in multiple languages → `NVARCHAR` is standard choice

---

### 4.3 Foxconn (Hon Hai Precision Industry)

**Context**: World's largest EMS (Electronics Manufacturing Services) company. SQL questions focus on
production line efficiency, equipment maintenance, defect analysis, and supply chain logistics.

---

**Foxconn-Q1 [High]: Production line efficiency — calculate output rate vs target per line per shift.**
```sql
SELECT
    LineID, ShiftDate, Shift,
    ActualOutput, TargetOutput,
    ROUND(100.0 * ActualOutput / NULLIF(TargetOutput, 0), 2) AS EfficiencyPct,
    CASE
        WHEN ActualOutput >= TargetOutput            THEN 'On Target'
        WHEN ActualOutput >= TargetOutput * 0.9      THEN 'Near Target'
        ELSE 'Below Target'
    END AS Status
FROM ProductionShift
ORDER BY ShiftDate DESC, LineID;
```

**Foxconn-Q2 [High]: Running total of defects ordered by date per production line.**
```sql
SELECT
    LineID, InspectionDate, DefectCount,
    SUM(DefectCount) OVER (
        PARTITION BY LineID
        ORDER BY InspectionDate
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningDefects
FROM QualityInspection
ORDER BY LineID, InspectionDate;
```

**Foxconn-Q3 [High]: Top 3 defect types by count per factory per month.**
```sql
SELECT FactoryID, DefectMonth, DefectType, DefectCount
FROM (
    SELECT
        FactoryID,
        FORMAT(InspectionDate, 'yyyy-MM') AS DefectMonth,
        DefectType,
        COUNT(*) AS DefectCount,
        DENSE_RANK() OVER (
            PARTITION BY FactoryID, FORMAT(InspectionDate, 'yyyy-MM')
            ORDER BY COUNT(*) DESC
        ) AS rnk
    FROM DefectLog
    GROUP BY FactoryID, FORMAT(InspectionDate, 'yyyy-MM'), DefectType
) ranked
WHERE rnk <= 3
ORDER BY FactoryID, DefectMonth, rnk;
```

**Foxconn-Q4 [Medium]: Equipment maintenance prediction — find machines overdue for maintenance.**
```sql
SELECT
    MachineID, LastMaintenanceDate, MaintenanceIntervalDays,
    DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate) AS NextDueDate,
    DATEDIFF(DAY, DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate), GETDATE()) AS DaysOverdue
FROM Equipment
WHERE DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate) < GETDATE()
ORDER BY DaysOverdue DESC;
```

**Foxconn-Q5 [Medium]: Supplier performance — average delivery delay per supplier.**
```sql
SELECT
    SupplierID, SupplierName,
    COUNT(*) AS TotalOrders,
    AVG(DATEDIFF(DAY, ExpectedDelivery, ActualDelivery)) AS AvgDelayDays,
    SUM(CASE WHEN ActualDelivery > ExpectedDelivery THEN 1 ELSE 0 END) AS LateDeliveries,
    ROUND(100.0 * SUM(CASE WHEN ActualDelivery <= ExpectedDelivery THEN 1 ELSE 0 END) / COUNT(*), 2) AS OnTimePct
FROM PurchaseOrders po
JOIN Suppliers s ON po.SupplierID = s.SupplierID
GROUP BY po.SupplierID, s.SupplierName
ORDER BY AvgDelayDays DESC;
```

**Foxconn-Q6 [Medium]: Department salary breakdown — highest, lowest, average per department.**
```sql
SELECT
    DepartmentID,
    COUNT(*) AS HeadCount,
    MIN(Salary)   AS MinSalary,
    MAX(Salary)   AS MaxSalary,
    ROUND(AVG(Salary), 2) AS AvgSalary,
    SUM(Salary)   AS TotalSalaryBudget
FROM Employee
GROUP BY DepartmentID
ORDER BY TotalSalaryBudget DESC;
```

---

### 4.4 ASUS (ASUSTeK Computer) and Acer

**Context**: Consumer electronics / PC brands. Focus on product sales analytics, customer support ticketing,
inventory management, and ERP data queries.

---

**ASUS/Acer-Q1 [High]: Find best-selling products per category for the last 3 months.**
```sql
SELECT Category, ProductID, ProductName, TotalSold
FROM (
    SELECT
        p.Category, p.ProductID, p.ProductName,
        SUM(od.Quantity) AS TotalSold,
        RANK() OVER (PARTITION BY p.Category ORDER BY SUM(od.Quantity) DESC) AS rnk
    FROM OrderDetails od
    JOIN Products p ON od.ProductID = p.ProductID
    JOIN Orders o ON od.OrderID = o.OrderID
    WHERE o.OrderDate >= DATEADD(MONTH, -3, GETDATE())
    GROUP BY p.Category, p.ProductID, p.ProductName
) t
WHERE rnk = 1
ORDER BY Category;
```

**ASUS/Acer-Q2 [High]: Customer support — average resolution time per issue category.**
```sql
SELECT
    Category,
    COUNT(*) AS TotalTickets,
    ROUND(AVG(CAST(DATEDIFF(HOUR, CreatedAt, ResolvedAt) AS FLOAT)), 1) AS AvgResolutionHours,
    SUM(CASE WHEN DATEDIFF(HOUR, CreatedAt, ResolvedAt) > 24 THEN 1 ELSE 0 END) AS TicketsOver24h
FROM SupportTickets
WHERE ResolvedAt IS NOT NULL
GROUP BY Category
ORDER BY AvgResolutionHours DESC;
```

**ASUS/Acer-Q3 [Medium]: Inventory alert — products with stock below reorder point.**
```sql
SELECT p.ProductID, p.ProductName, p.Category,
       i.CurrentStock, p.ReorderPoint,
       p.ReorderPoint - i.CurrentStock AS ShortfallQty
FROM Products p
JOIN Inventory i ON p.ProductID = i.ProductID
WHERE i.CurrentStock < p.ReorderPoint
ORDER BY ShortfallQty DESC;
```

**ASUS/Acer-Q4 [Medium]: Warranty claim rate per product model per year.**
```sql
SELECT
    p.ModelName,
    YEAR(w.ClaimDate) AS ClaimYear,
    COUNT(w.ClaimID) AS TotalClaims,
    COUNT(DISTINCT w.SerialNumber) AS UniqueUnits,
    ROUND(100.0 * COUNT(w.ClaimID) / NULLIF(SUM(s.UnitsSold), 0), 2) AS ClaimRatePct
FROM WarrantyClaims w
JOIN Products p ON w.ProductID = p.ProductID
JOIN SalesData s ON p.ProductID = s.ProductID AND YEAR(w.ClaimDate) = YEAR(s.SaleDate)
GROUP BY p.ModelName, YEAR(w.ClaimDate)
ORDER BY ClaimRatePct DESC;
```

---

### 4.5 Quanta Computer / Compal / Pegatron / Wistron (Contract Manufacturers)

**Context**: ODM/OEM contract manufacturers. MIS/IT interviews focus on BOM (Bill of Materials),
MES (Manufacturing Execution System), inventory tracking, and production planning.

---

**ODM-Q1 [High]: Bill of Materials (BOM) explosion — find all components of a product recursively.**
```sql
WITH BOM_CTE AS (
    -- Anchor: top-level product
    SELECT ParentID, ComponentID, Quantity, 1 AS Level, CAST(ComponentID AS NVARCHAR(500)) AS BOMPath
    FROM BillOfMaterials
    WHERE ParentID = @ProductID

    UNION ALL

    -- Recursive: sub-components
    SELECT b.ParentID, b.ComponentID, b.Quantity * cte.Quantity AS Quantity, cte.Level + 1,
           cte.BOMPath + ' > ' + CAST(b.ComponentID AS NVARCHAR(500))
    FROM BillOfMaterials b
    INNER JOIN BOM_CTE cte ON b.ParentID = cte.ComponentID
)
SELECT ComponentID, Level, SUM(Quantity) AS TotalRequired, BOMPath
FROM BOM_CTE
GROUP BY ComponentID, Level, BOMPath
ORDER BY Level, ComponentID
OPTION (MAXRECURSION 20);
```

**ODM-Q2 [High]: MES — find production orders not completed on time.**
```sql
SELECT
    WorkOrderID, ProductID, PlannedStartDate, PlannedEndDate, ActualEndDate,
    DATEDIFF(HOUR, PlannedEndDate, ActualEndDate) AS HoursLate,
    CASE WHEN ActualEndDate IS NULL THEN 'In Progress'
         WHEN ActualEndDate > PlannedEndDate THEN 'Late'
         ELSE 'On Time'
    END AS CompletionStatus
FROM WorkOrders
WHERE PlannedEndDate < GETDATE()
ORDER BY HoursLate DESC;
```

**ODM-Q3 [High]: First-pass yield (FPY) per work center — % of units passing quality check on first attempt.**
```sql
SELECT
    WorkCenterID,
    COUNT(*) AS TotalUnits,
    SUM(CASE WHEN PassOnFirstAttempt = 1 THEN 1 ELSE 0 END) AS FirstPassUnits,
    ROUND(100.0 * SUM(CASE WHEN PassOnFirstAttempt = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS FPY_Pct
FROM QualityResults
GROUP BY WorkCenterID
ORDER BY FPY_Pct ASC;
```

**ODM-Q4 [Medium]: Inventory turnover — how many times inventory was sold/used in a period.**
```sql
SELECT
    ProductID,
    SUM(QuantitySold) AS TotalSold,
    AVG(StockLevel) AS AvgInventory,
    ROUND(CAST(SUM(QuantitySold) AS FLOAT) / NULLIF(AVG(StockLevel), 0), 2) AS InventoryTurnover
FROM InventoryHistory
WHERE RecordDate BETWEEN @StartDate AND @EndDate
GROUP BY ProductID
ORDER BY InventoryTurnover DESC;
```

**ODM-Q5 [Medium]: Find components with no movement (zero consumption) in last 90 days — slow-moving inventory.**
```sql
SELECT c.ComponentID, c.ComponentName, c.CurrentStock, c.UnitCost,
       c.CurrentStock * c.UnitCost AS StockValue
FROM Components c
WHERE c.ComponentID NOT IN (
    SELECT DISTINCT ComponentID FROM ConsumptionLog
    WHERE ConsumptionDate >= DATEADD(DAY, -90, GETDATE())
)
ORDER BY StockValue DESC;
```

---

### 4.6 Delta Electronics / MediaTek / Largan Precision (Precision Manufacturing)

**Context**: High-precision component manufacturers. SQL questions emphasize quality metrics,
yield analysis, process control, and anomaly detection.

---

**Precision-Q1 [High]: Statistical process control (SPC) — find measurements outside 3-sigma limits.**
```sql
WITH Stats AS (
    SELECT ProcessID,
           AVG(CAST(Measurement AS FLOAT)) AS Mean,
           STDEV(Measurement) AS StdDev
    FROM QualityMeasurements
    GROUP BY ProcessID
)
SELECT qm.ProcessID, qm.MeasurementID, qm.Measurement, qm.MeasurementTime,
       s.Mean, s.StdDev,
       ABS(qm.Measurement - s.Mean) / NULLIF(s.StdDev, 0) AS SigmaDeviation
FROM QualityMeasurements qm
JOIN Stats s ON qm.ProcessID = s.ProcessID
WHERE ABS(qm.Measurement - s.Mean) > 3 * s.StdDev
ORDER BY SigmaDeviation DESC;
```

**Precision-Q2 [High]: Track cumulative defect rate per shift, raise alert when rate exceeds 2%.**
```sql
SELECT ShiftID, ShiftDate, Factory,
       TotalProduced, TotalDefects,
       ROUND(100.0 * TotalDefects / NULLIF(TotalProduced, 0), 3) AS DefectRatePct,
       CASE WHEN 100.0 * TotalDefects / NULLIF(TotalProduced, 0) > 2 THEN 'ALERT' ELSE 'OK' END AS QualityStatus
FROM ProductionShiftSummary
ORDER BY DefectRatePct DESC;
```

---

### 4.7 HTC / Synnex / Tech Distribution Companies

**Context**: Sales analytics, customer order management, channel performance, and product lifecycle analysis.

---

**HTC/Synnex-Q1 [High]: Channel performance — sales by partner tier (Gold, Silver, Bronze).**
```sql
SELECT
    PartnerTier,
    COUNT(DISTINCT PartnerID) AS PartnerCount,
    SUM(SalesAmount) AS TotalSales,
    ROUND(AVG(SalesAmount), 2) AS AvgSalesPerPartner,
    ROUND(100.0 * SUM(SalesAmount) / SUM(SUM(SalesAmount)) OVER (), 2) AS SalesPct
FROM PartnerSales
GROUP BY PartnerTier
ORDER BY TotalSales DESC;
```

**HTC/Synnex-Q2 [Medium]: Product lifecycle — find products in declining phase (sales down 3+ months).**
```sql
WITH MonthlySales AS (
    SELECT ProductID, YEAR(SaleDate) AS Yr, MONTH(SaleDate) AS Mo, SUM(Quantity) AS Units
    FROM Sales
    GROUP BY ProductID, YEAR(SaleDate), MONTH(SaleDate)
),
WithLags AS (
    SELECT *,
           LAG(Units,1) OVER (PARTITION BY ProductID ORDER BY Yr,Mo) AS M1,
           LAG(Units,2) OVER (PARTITION BY ProductID ORDER BY Yr,Mo) AS M2,
           LAG(Units,3) OVER (PARTITION BY ProductID ORDER BY Yr,Mo) AS M3
    FROM MonthlySales
)
SELECT DISTINCT ProductID
FROM WithLags
WHERE Units < M1 AND M1 < M2 AND M2 < M3;
```

---

### 4.8 General Taiwan Company Interview Patterns

**Pattern 1 — ERP Data Query (common in SAP shops: TSMC, Foxconn, Delta)**

> Most Taiwan manufacturing companies use SAP ERP with SQL Server or Oracle backend.
> Common tables: Sales Orders (VBAK/VBAP), Purchase Orders (EKKO/EKPO), Material Master (MARA/MARD).
> Questions: join order header + line items, calculate open order value, find overdue POs, stock valuation.

```sql
-- Open purchase order value by vendor (SAP-style schema)
SELECT v.VendorName, COUNT(po.POID) AS OpenOrders,
       SUM(pol.Quantity * pol.UnitPrice) AS OpenOrderValue
FROM PurchaseOrders po
JOIN PurchaseOrderLines pol ON po.POID = pol.POID
JOIN Vendors v ON po.VendorID = v.VendorID
WHERE po.Status = 'Open'
GROUP BY v.VendorName
ORDER BY OpenOrderValue DESC;
```

**Pattern 2 — Time-Series / IoT Data (common for Industry 4.0 companies)**

```sql
-- Average sensor reading per machine per hour with anomaly flag
SELECT MachineID,
       DATEADD(HOUR, DATEDIFF(HOUR, 0, ReadingTime), 0) AS HourBucket,
       ROUND(AVG(SensorValue), 2) AS AvgValue,
       ROUND(STDEV(SensorValue), 2) AS StdDevValue,
       CASE WHEN AVG(SensorValue) > 85 OR MIN(SensorValue) < 10 THEN 'ANOMALY' ELSE 'NORMAL' END AS Status
FROM SensorReadings
GROUP BY MachineID, DATEADD(HOUR, DATEDIFF(HOUR, 0, ReadingTime), 0)
ORDER BY MachineID, HourBucket;
```

**Pattern 3 — Stored Procedure Design (MIS/Database Developer roles)**

> Taiwan MIS roles frequently ask candidates to write stored procedures for common business operations.

```sql
-- Stored procedure template commonly asked
CREATE PROCEDURE usp_GetEmployeePerformance
    @DeptID     INT,
    @StartDate  DATE,
    @EndDate    DATE
AS
BEGIN
    SET NOCOUNT ON;
    SELECT e.EmployeeID, e.Name, e.DepartmentID,
           COUNT(t.TaskID) AS TasksCompleted,
           ROUND(AVG(t.Score), 2) AS AvgScore,
           DENSE_RANK() OVER (ORDER BY AVG(t.Score) DESC) AS PerfRank
    FROM Employee e
    LEFT JOIN TaskCompletion t ON e.EmployeeID = t.EmployeeID
                               AND t.CompletedDate BETWEEN @StartDate AND @EndDate
    WHERE e.DepartmentID = @DeptID
    GROUP BY e.EmployeeID, e.Name, e.DepartmentID;
END;
```

---

### 4.9 Taiwan Company Interview — High Priority Conceptual Questions

**TW-Q1 [High]: What database design would you choose for a MES (Manufacturing Execution System)?**
> - Star schema for reporting: FactProduction (WO, Machine, Shift, Product, Qty, Defects), Dimensions (DimDate, DimMachine, DimProduct, DimShift)
> - OLTP schema for real-time: normalized tables for WorkOrders, Operations, Resources, QualityResults
> - Partition tables by date (ProductionDate) for performance on large historical datasets
> - Columnstore index on reporting tables
> - Row-Level Security per factory/line for multi-plant scenarios

**TW-Q2 [High]: A production report query is running slowly during shift change (peak load). How do you fix it?**
> 1. Check execution plan — identify Table Scans, Key Lookups
> 2. Ensure indexes exist on date columns and line/shift FK columns
> 3. Use covering index (INCLUDE non-key report columns)
> 4. Move heavy reports to a readable AG secondary (separate I/O from production writes)
> 5. Pre-aggregate into summary tables via scheduled SQL Agent job
> 6. Implement Query Store — force a known good plan

**TW-Q3 [High]: How do you handle concurrent production data inserts from multiple lines without blocking?**
> - Use READ COMMITTED SNAPSHOT ISOLATION (RCSI) — readers don't block writers
> - Partition by LineID or date to reduce lock contention at page level
> - Use row-level locking (narrow indexed primary key)
> - In-Memory OLTP table for high-frequency insert scenarios (DURABILITY = SCHEMA_AND_DATA)
> - Batch reads away from production inserts using RCSI or readable secondary

**TW-Q4 [High]: You need to archive 3 years of historical production data. What approach?**
> 1. **Temporal Tables**: if data must remain queryable with `FOR SYSTEM_TIME AS OF` — automatic, no code change
> 2. **Partition Switching**: create a staging table with same structure, switch old partition out, move to archive database
> 3. **Scheduled ETL**: move old records to ArchiveDB nightly, delete from OLTP in batches
> 4. **Stretch Database (Azure)**: cold data automatically moved to Azure SQL (SQL Server 2016+)
> Best for Taiwan manufacturing: Partition Switching + separate ArchiveDB on cheaper storage tier

**TW-Q5 [Medium]: How do you ensure data consistency in a distributed factory system (multiple plants)?**
> - Transactional Replication for near-real-time sync to HQ reporting database
> - Conflict-free schema: auto-increment IDs scoped per plant (plant prefix or GUID)
> - Distributed transactions (MSDTC) — use sparingly due to performance cost
> - Application-level eventual consistency with CDC for async reconciliation
> - Always On AG with synchronous commit between critical sites

**TW-Q6 [Medium]: What is your approach to database version control and deployment in a CI/CD pipeline?**
> - Use migration scripts (numbered: 001_create_table.sql, 002_add_column.sql)
> - Tools: Redgate SQL Compare, Flyway, Liquibase, or DACPAC/SSDT
> - Store all scripts in Git alongside application code
> - Test on Dev → UAT → Production environments
> - Never deploy schema changes during peak production hours
> - Always have rollback scripts ready

**TW-Q7 [Medium]: What is the difference between Change Data Capture (CDC) and Change Tracking?**
> | Feature | CDC | Change Tracking |
> |---|---|---|
> | What it captures | Before + after values of changed rows | Only what rows changed (row key) |
> | Storage | Change tables in database | Internal system tables |
> | Latency | Asynchronous (log reader) | Synchronous |
> | Overhead | Higher | Lower |
> | Use case | ETL, data warehouse sync, audit | Sync scenarios, detect changed rows |
> | SQL Agent required | Yes (log reader + cleanup jobs) | No |

---

### 4.10 Common Taiwan Interview Coding Challenges (From DataLemur / LeetCode Sources)

**Challenge 1: Find total sales and market share per product category.**
```sql
SELECT
    Category,
    SUM(SalesAmount)                                                  AS CategorySales,
    SUM(SUM(SalesAmount)) OVER ()                                     AS TotalSales,
    ROUND(100.0 * SUM(SalesAmount) / SUM(SUM(SalesAmount)) OVER (), 2) AS MarketSharePct
FROM Sales s
JOIN Products p ON s.ProductID = p.ProductID
GROUP BY Category
ORDER BY CategorySales DESC;
```

**Challenge 2: Identify users/workers who were active every day in the past week.**
```sql
SELECT UserID
FROM ActivityLog
WHERE ActivityDate >= DATEADD(DAY, -7, CAST(GETDATE() AS DATE))
GROUP BY UserID
HAVING COUNT(DISTINCT ActivityDate) = 7;
```

**Challenge 3: Calculate 7-day rolling average of daily production output.**
```sql
SELECT ProductionDate, DailyOutput,
       ROUND(AVG(CAST(DailyOutput AS FLOAT)) OVER (
           ORDER BY ProductionDate
           ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ), 2) AS RollingAvg7Day
FROM DailyProduction
ORDER BY ProductionDate;
```

**Challenge 4: Rank employees within each department and find the top 2 performers.**
```sql
SELECT DepartmentID, EmployeeID, Name, PerformanceScore
FROM (
    SELECT DepartmentID, EmployeeID, Name, PerformanceScore,
           ROW_NUMBER() OVER (PARTITION BY DepartmentID ORDER BY PerformanceScore DESC) AS rnk
    FROM Employee
) t
WHERE rnk <= 2
ORDER BY DepartmentID, rnk;
```

**Challenge 5: Month-over-month revenue growth for the past 12 months.**
```sql
WITH Monthly AS (
    SELECT FORMAT(OrderDate, 'yyyy-MM') AS Mo,
           YEAR(OrderDate) AS Yr, MONTH(OrderDate) AS MonthNum,
           SUM(Amount) AS Revenue
    FROM Orders
    WHERE OrderDate >= DATEADD(MONTH, -12, GETDATE())
    GROUP BY FORMAT(OrderDate, 'yyyy-MM'), YEAR(OrderDate), MONTH(OrderDate)
)
SELECT Mo, Revenue,
       LAG(Revenue) OVER (ORDER BY Yr, MonthNum) AS PrevRevenue,
       ROUND(100.0 * (Revenue - LAG(Revenue) OVER (ORDER BY Yr, MonthNum))
             / NULLIF(LAG(Revenue) OVER (ORDER BY Yr, MonthNum), 0), 2) AS MoMGrowthPct
FROM Monthly
ORDER BY Yr, MonthNum;
```

---

---

## SECTION 4 — PERFORMANCE TUNING: TOPICS, QUESTIONS & SCENARIOS {#performance}

> Covers: Query Tuning · Indexes · Execution Plans · Statistics · Locking · Memory · I/O · CPU
>         Wait Statistics · DMVs · Parameter Sniffing · TempDB · Parallelism · Columnstore
>
> Priority tags: `[High]` `[Medium]` `[Low]`

---

### PERFORMANCE TOPICS

| # | Area | Key Concepts |
|---|------|-------------|
| 1 | Core Performance Concepts | Four pillars, query pipeline, SARGability, seeks vs scans, buffer pool |
| 2 | Index Performance | Column selection, fragmentation, covering indexes, clustered vs NCI, filtered indexes |
| 3 | Execution Plan Analysis | Plan reading, estimated vs actual, join algorithms, operator costs |
| 4 | Statistics & Cardinality | Histograms, auto-update thresholds, Cardinality Estimator versions |
| 5 | Parameter Sniffing | Detection, OPTION (RECOMPILE), OPTIMIZE FOR, plan guides, Query Store fix |
| 6 | Locking, Blocking & Deadlocks | Blocking chains, deadlock graphs, isolation levels, RCSI |
| 7 | Memory Performance | Memory grants, spills, PLE, RESOURCE_SEMAPHORE |
| 8 | I/O Performance | File stall analysis, log write latency, read-ahead |
| 9 | CPU & Parallelism | MAXDOP, CXPACKET, Cost Threshold for Parallelism |
| 10 | TempDB Performance | TempDB consumers, PFS/GAM contention, file count |
| 11 | Wait Statistics | Top waits, wait type meanings, filtering benign waits |
| 12 | DMV-Based Monitoring | Live queries, historical stats, index usage, lock waits |
| 13 | Query Store | Plan regression fix, Automatic Plan Correction |
| 14 | Performance Scenarios | 15 real-world troubleshooting scenarios |
| 15 | Performance Cheat Sheet | First-responder checklist, index guide, server settings |

---

### PERFORMANCE INTERVIEW QUESTIONS

#### 4.1 Core Performance Concepts

---

##### Q-P1 `[High]` — What are the main pillars of SQL Server performance tuning?

> Four core areas — every performance problem maps to one or more:
>
> | Pillar | Covers |
> |--------|--------|
> | **CPU** | High compile time, recompilations, excessive parallelism, bad join algorithms |
> | **Memory** | Buffer pool pressure, memory grant spills, plan cache churn |
> | **I/O** | Missing indexes causing scans, slow disks, log write latency |
> | **Locking** | Blocking, deadlocks, long-running transactions, isolation level mismatches |
>
> Start with **wait statistics** — they tell you which pillar is the bottleneck right now.

---

##### Q-P2 `[High]` — What is the SQL Server query processing pipeline?

> 1. **Parse** — syntax check, generate parse tree
> 2. **Bind (Algebrize)** — resolve object/column names, generate algebraized tree
> 3. **Optimize** — Query Optimizer generates candidate plans, picks lowest-cost plan (cost-based optimizer)
> 4. **Plan cache lookup** — check if a reusable cached plan exists (trivial plan, simple plan, or full optimization)
> 5. **Execute** — Storage Engine reads data pages, applies operators, returns rows
>
> Performance levers exist at every step: statistics affect optimization; plan cache affects reuse; indexes affect execution.

---

##### Q-P3 `[High]` — What is a SARGable predicate and why does it matter?

> **SARGable** = Search ARGument ABLE — a predicate that allows the query optimizer to use an index seek rather than a full index/table scan.
>
> **Non-SARGable** (forces scan):
> ```sql
> WHERE YEAR(OrderDate) = 2024          -- function on indexed column
> WHERE CONVERT(VARCHAR, Amount) = '500' -- implicit/explicit conversion
> WHERE LastName + FirstName = 'JohnDoe' -- expression on column
> WHERE Salary / 12 > 5000              -- arithmetic on column
> ```
>
> **SARGable equivalent** (enables seek):
> ```sql
> WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01'
> WHERE Amount = 500
> WHERE LastName = 'Doe' AND FirstName = 'John'
> WHERE Salary > 60000
> ```
>
> **Rule**: never apply a function or transformation to an indexed column in a WHERE/JOIN predicate.

---

##### Q-P4 `[High]` — What is the difference between a seek, scan, and lookup in an execution plan?

> | Operator | What it does | Performance |
> |----------|-------------|-------------|
> | **Index Seek** | Traverses B-tree to specific key range; reads only matching rows | Best |
> | **Index Scan** | Reads every leaf page of the index | Worse |
> | **Table Scan** | Reads every page of the heap (no clustered index) | Worst for large tables |
> | **Key Lookup** | After non-clustered index seek, fetches remaining columns from clustered index | 1 extra I/O per row — dangerous at scale |
> | **RID Lookup** | Like Key Lookup but against a heap | Same danger |
>
> **Fix for Key Lookup**: make the index a **covering index** by adding needed columns to the INCLUDE clause.

---

##### Q-P5 `[High]` — What is the Buffer Pool and why does it matter for performance?

> The Buffer Pool is SQL Server's main memory cache. Data pages are read from disk into the buffer pool on first access and stay cached for subsequent reads.
>
> - **Page Life Expectancy (PLE)**: how long (seconds) a page stays in buffer pool before being evicted. Healthy: > 300 seconds; ideally thousands.
> - Low PLE = memory pressure = frequent physical reads = high I/O waits (PAGEIOLATCH)
> - Each database page is 8 KB; buffer pool pages correspond 1:1 to database pages
> - `sys.dm_os_performance_counters` WHERE `counter_name = 'Page life expectancy'`

---

##### Q-P6 `[Medium]` — What is lazy writing vs checkpoint in SQL Server?

> - **Checkpoint**: periodically writes dirty pages from buffer pool to disk to minimize crash recovery time.
> - **Lazy Writer**: background thread that evicts old/cold pages from buffer pool when memory pressure occurs. Writes dirty pages to disk before discarding them.
> - Neither replaces the transaction log for durability — WAL (Write-Ahead Logging) guarantees log records are written before the page is considered committed.

---

##### Q-P7 `[Medium]` — What is the difference between logical reads and physical reads?

> - **Logical reads**: pages read from the buffer pool (in-memory) — fast
> - **Physical reads**: pages read from disk into the buffer pool — slow
> - **Read-ahead reads**: pages SQL Server pre-fetches speculatively before they are needed (for scans)
> - `SET STATISTICS IO ON` shows reads per table per query

---

#### 4.2 Index Performance

---

##### Q-P8 `[High]` — How do you choose the right columns for a non-clustered index?

> **Column selection formula**:
> 1. **Key columns** (in WHERE/JOIN): put the most selective (highest cardinality) column first
> 2. **Equality before range**: `WHERE Status = 'Active' AND OrderDate > '2024-01-01'` → index on `(Status, OrderDate)`
> 3. **INCLUDE columns**: add columns needed in SELECT that aren't needed for seeks — avoids Key Lookup without bloating key
>
> ```sql
> CREATE NONCLUSTERED INDEX ix_orders_status_region_date
> ON Orders (Status, Region, OrderDate)
> INCLUDE (CustomerID, Amount);
> ```

---

##### Q-P9 `[High]` — What is index fragmentation and how do you fix it?

> Fragmentation occurs when index pages are out of logical order (external) or have too much free space (internal) due to page splits from INSERT/UPDATE.
>
> ```sql
> SELECT i.name, ips.avg_fragmentation_in_percent, ips.page_count
> FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED') ips
> JOIN sys.indexes i ON ips.object_id = i.object_id AND ips.index_id = i.index_id
> WHERE ips.page_count > 1000
> ORDER BY ips.avg_fragmentation_in_percent DESC;
> ```
>
> | Fragmentation | Action |
> |--------------|--------|
> | < 5% | None — not worth the overhead |
> | 5% – 30% | `ALTER INDEX ... REORGANIZE` — online, incremental |
> | > 30% | `ALTER INDEX ... REBUILD` — offline or `WITH (ONLINE=ON)` on Enterprise |
>
> ```sql
> ALTER INDEX ix_orders_date ON Orders REORGANIZE;
> ALTER INDEX ix_orders_date ON Orders REBUILD WITH (ONLINE = ON, FILLFACTOR = 85);
> ```

---

##### Q-P10 `[High]` — What is a covering index and when should you create one?

> A covering index contains all columns referenced by a query (key + INCLUDE) so SQL Server never needs to do a Key Lookup.
>
> ```sql
> -- Before (Key Lookup occurs):
> CREATE INDEX ix_emp_dept ON Employee (DepartmentID);
>
> -- After (covering — no lookup needed):
> CREATE INDEX ix_emp_dept_cover ON Employee (DepartmentID)
> INCLUDE (EmployeeName, Salary, HireDate);
> ```
>
> **When to add**: execution plan shows Key Lookup with high estimated rows.

---

##### Q-P11 `[High]` — What is the difference between a clustered and non-clustered index for performance?

> | Aspect | Clustered | Non-Clustered |
> |--------|-----------|---------------|
> | Data storage | Leaf = actual data rows | Leaf = key + pointer to data row |
> | Range queries | Very efficient (rows physically ordered) | Efficient seeks; scans may need many lookups |
> | Count per table | One | Up to 999 |
> | Best key | Narrow, unique, ever-increasing (INT IDENTITY) | Any selective column(s) |
>
> **Worst clustered key**: GUID (NEWID()) — causes heavy page splits. Use NEWSEQUENTIALID() if GUID required.

---

##### Q-P12 `[High]` — How do you find and evaluate missing index recommendations?

> ```sql
> SELECT TOP 20
>     ROUND(migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans), 0) AS EstimatedImpact,
>     mid.statement AS TableName, mid.equality_columns, mid.inequality_columns, mid.included_columns
> FROM sys.dm_db_missing_index_group_stats migs
> JOIN sys.dm_db_missing_index_groups     mig  ON migs.group_handle = mig.index_group_handle
> JOIN sys.dm_db_missing_index_details    mid  ON mig.index_handle  = mid.index_handle
> ORDER BY EstimatedImpact DESC;
> ```
>
> **Caution**: DMVs reset on restart; don't blindly create all suggested indexes — review for overlaps.

---

##### Q-P13 `[Medium]` — What is a filtered index and when is it useful?

> A filtered index has a WHERE clause — only indexes rows matching the filter. Smaller, faster to maintain, better statistics for the subset.
>
> ```sql
> CREATE NONCLUSTERED INDEX ix_orders_active
> ON Orders (CustomerID, OrderDate)
> INCLUDE (Amount, Status)
> WHERE Status = 'Active';
> ```
>
> Best for: soft-delete patterns (WHERE IsDeleted = 0), partial data subsets, nullable column indexes.

---

##### Q-P14 `[Medium]` — When does SQL Server not use an index even if one exists?

> 1. Low cardinality — few distinct values; scan cheaper
> 2. Large percentage of rows returned (> ~30%) — table scan beats many lookups
> 3. Non-SARGable predicate — function on indexed column prevents seek
> 4. Outdated statistics — optimizer estimates wrong row counts
> 5. Implicit conversion — data type mismatch forces conversion → scan
> 6. Index disabled or corrupted
> 7. Table too small — optimizer prefers table scan for very small tables

---

##### Q-P15 `[Medium]` — What is index over-indexing and what are its costs?

> Having too many indexes on a write-heavy table causes:
> - Every INSERT must update ALL non-clustered indexes
> - Every UPDATE on indexed column must update that index
> - Every DELETE must remove from ALL indexes
> - Increased lock contention, wasted storage, plan cache pollution
>
> ```sql
> -- Find unused indexes (zero reads, many writes)
> SELECT OBJECT_NAME(i.object_id) AS TableName, i.name AS IndexName,
>        ius.user_seeks + ius.user_scans + ius.user_lookups AS TotalReads,
>        ius.user_updates AS WriteCount
> FROM sys.indexes i
> LEFT JOIN sys.dm_db_index_usage_stats ius
>     ON i.object_id = ius.object_id AND i.index_id = ius.index_id AND ius.database_id = DB_ID()
> WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
>   AND i.type_desc <> 'HEAP'
>   AND (ius.user_seeks + ius.user_scans + ius.user_lookups = 0 OR ius.user_seeks IS NULL)
> ORDER BY ius.user_updates DESC;
> ```

---

#### 4.3 Execution Plan Analysis

---

##### Q-P16 `[High]` — How do you read an execution plan and what should you look for first?

> Plans are read **right to left, top to bottom** (data flows from leaf operators to the root SELECT).
>
> **Priority checks in order**:
> 1. **Thick arrows** → high row count/data volume at that step
> 2. **Estimated vs Actual rows** mismatch → bad cardinality estimate → stale statistics or parameter sniffing
> 3. **Warning triangles** → implicit conversion, missing index, spill to tempdb, non-SARGable predicate
> 4. **Key Lookup** → non-covering index; add INCLUDE columns
> 5. **Table Scan / Index Scan** → missing index or non-SARGable predicate
> 6. **Sort** operator with high cost → missing index to pre-sort data
> 7. **Hash Match** with spill warning → memory grant too small → statistics issue

---

##### Q-P17 `[High]` — What is the difference between an estimated and actual execution plan?

> | Type | When generated | Row counts | Use case |
> |------|----------------|------------|---------|
> | **Estimated** | Before execution (compile time) | Estimated only | Safe to run on production; no query executed |
> | **Actual** | After execution (runtime) | Both estimated AND actual | Shows real row counts, memory grants, spills, operator times |
>
> The actual plan reveals the **discrepancy between what the optimizer expected vs what actually happened** — this is the root cause of most performance problems.

---

##### Q-P18 `[High]` — What are the three join algorithms in SQL Server and when does each get chosen?

> | Join Type | Chosen when | Notes |
> |-----------|-------------|-------|
> | **Nested Loop** | Outer set is small, inner has index seek | Best for small sets |
> | **Hash Match** | No useful indexes, large unordered inputs | High memory; can spill |
> | **Merge Join** | Both inputs pre-sorted on join key | Very efficient when sorted |
>
> ```sql
> OPTION (LOOP JOIN)   -- force nested loop
> OPTION (HASH JOIN)   -- force hash match
> OPTION (MERGE JOIN)  -- force merge join
> ```

---

##### Q-P19 `[Medium]` — What does a "thick arrow" between operators mean?

> The width of the arrow represents estimated row count flowing between operators. A very thick arrow means a large number of rows is passing through — directly translating to CPU/memory/I/O cost.
>
> If the arrow going INTO a costly operator is thick but OUT is thin, the operator is doing heavy filtering — check if filtering could be pushed earlier (better index, earlier WHERE clause).

---

##### Q-P20 `[Medium]` — What is operator cost percentage in an execution plan?

> Each operator shows its **percentage of total batch cost** (estimated). Focus tuning on operators with the highest cost %.
>
> These are estimates — use the actual plan and "Actual Number of Rows" for accuracy.
>
> **Common high-cost operators to fix**:
> - Sort (high cost) → add index to pre-sort
> - Hash Match (high cost + spill) → add index, fix statistics, increase memory
> - Table Scan → add clustered or covering index
> - Key Lookup (repeated) → add INCLUDE columns

---

#### 4.4 Statistics and Cardinality

---

##### Q-P21 `[High]` — What are statistics and why are they critical for performance?

> Statistics are histograms describing the distribution of data values in a column or index. The Query Optimizer uses them to estimate how many rows a predicate will return (cardinality estimate), which drives join order, join algorithm, and index selection.
>
> ```sql
> DBCC SHOW_STATISTICS('Sales.Orders', 'ix_orders_date');
> ```
>
> **Stale statistics** → wrong cardinality estimates → wrong plan → slow query.

---

##### Q-P22 `[High]` — When do statistics get updated automatically and what triggers a recompile?

> Auto-update threshold: **20% + 500 rows** changed. SQL Server 2016+ with trace flag 2371: `sqrt(1000 × table_rows)` (lower threshold, more sensitive).
>
> ```sql
> UPDATE STATISTICS TableName;           -- all stats on table
> UPDATE STATISTICS TableName idx_name;  -- specific index
> EXEC sp_updatestats;                    -- all tables in database
> ```
>
> **Recompile triggers**: stats auto-updated, schema change, SET option change, proc marked for recompile, dramatic row count change.

---

##### Q-P23 `[High]` — How do you detect stale or bad statistics?

> ```sql
> SELECT OBJECT_NAME(s.object_id) AS TableName, s.name AS StatName,
>        sp.last_updated, sp.rows, sp.rows_sampled,
>        ROUND(100.0 * sp.rows_sampled / NULLIF(sp.rows, 0), 1) AS SamplePct,
>        sp.modification_counter
> FROM sys.stats s
> CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
> WHERE OBJECTPROPERTY(s.object_id, 'IsUserTable') = 1
> ORDER BY sp.modification_counter DESC;
> ```
>
> **Signs in execution plan**: Estimated rows = 1 but actual = 500,000 (nested loop chosen instead of hash) or vice versa.

---

##### Q-P24 `[Medium]` — What is the Cardinality Estimator and what changed in SQL Server 2014?

> The Cardinality Estimator (CE) translates statistics histograms into row count estimates.
>
> | Version | Key change |
> |---------|-----------|
> | SQL 2012 and earlier | Column independence assumption |
> | SQL 2014+ (CE120) | Better multi-predicate correlation, ascending key detection |
> | SQL 2017+ (CE140) | Adaptive joins, memory grant feedback |
>
> ```sql
> -- Force legacy CE if new CE causes regression:
> OPTION (USE HINT ('FORCE_LEGACY_CARDINALITY_ESTIMATION'))
> ```

---

#### 4.5 Parameter Sniffing

---

##### Q-P25 `[High]` — What is parameter sniffing, when is it a problem, and what are all the fixes?

> **Definition**: When a stored procedure is first compiled, SQL Server uses the actual parameter values to estimate row counts and generate the plan. This plan is cached and reused for all subsequent calls — even when those calls use very different parameters for which the plan is suboptimal.
>
> **Fixes**:
>
> | Fix | Trade-off |
> |-----|-----------|
> | `OPTION (RECOMPILE)` | Recompiles every execution; CPU overhead |
> | `OPTION (OPTIMIZE FOR (@p = value))` | Optimizes for one specific value |
> | `OPTION (OPTIMIZE FOR UNKNOWN)` | Uses column average statistics |
> | Local variable workaround | Compiler can't sniff locals; uses average stats |
> | Query Store force plan | No code change; survives restart |
>
> ```sql
> -- OPTION (RECOMPILE)
> SELECT * FROM Orders WHERE Status = @Status OPTION (RECOMPILE);
>
> -- OPTIMIZE FOR UNKNOWN
> SELECT * FROM Orders WHERE Status = @Status OPTION (OPTIMIZE FOR (@Status UNKNOWN));
> ```

---

##### Q-P26 `[High]` — How do you detect if parameter sniffing is causing a problem?

> ```sql
> SELECT TOP 20
>     qs.execution_count,
>     qs.total_elapsed_time / qs.execution_count AS avg_elapsed_ms,
>     qs.min_elapsed_time, qs.max_elapsed_time,
>     qs.max_elapsed_time - qs.min_elapsed_time  AS elapsed_variance,
>     SUBSTRING(st.text, (qs.statement_start_offset/2)+1, 200) AS query_snippet
> FROM sys.dm_exec_query_stats qs
> CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
> WHERE qs.max_elapsed_time > qs.min_elapsed_time * 10   -- 10x variance
> ORDER BY elapsed_variance DESC;
> ```
>
> **Another signal**: proc runs in 100ms when called directly but takes 30s when called from application — plan compiled for different first-time parameters.

---

##### Q-P27 `[Medium]` — What is the plan cache and how does plan reuse work?

> Plan cache stores compiled plans to avoid re-optimization. Lookup key: exact text match for ad-hoc SQL, or object hash for stored procs/sp_executesql.
>
> ```sql
> -- Find top plan cache consumers
> SELECT TOP 20 cp.usecounts, cp.size_in_bytes, SUBSTRING(st.text, 1, 200) AS QueryText
> FROM sys.dm_exec_cached_plans cp
> CROSS APPLY sys.dm_exec_sql_text(cp.plan_handle) st
> ORDER BY cp.size_in_bytes DESC;
>
> DBCC FREEPROCCACHE;              -- clear all (dev/test only)
> DBCC FREEPROCCACHE (plan_handle); -- clear single plan
> ```
>
> **Plan cache bloat fix**: enable `Optimize for Ad Hoc Workloads` — stores only a stub on first execution.

---

#### 4.6 Locking, Blocking, and Deadlocks

---

##### Q-P28 `[High]` — What is blocking in SQL Server and how do you diagnose it?

> Blocking occurs when one session holds a lock on a resource and another session needs an incompatible lock on that same resource.
>
> ```sql
> SELECT
>     r.session_id AS WaitingSession, r.blocking_session_id AS BlockingSession,
>     r.wait_type, r.wait_time / 1000 AS WaitSeconds,
>     SUBSTRING(wt.text, 1, 200) AS WaitingQuery,
>     SUBSTRING(bt.text, 1, 200) AS BlockingQuery
> FROM sys.dm_exec_requests r
> JOIN sys.dm_exec_sessions s ON r.blocking_session_id = s.session_id
> CROSS APPLY sys.dm_exec_sql_text(r.sql_handle)            wt
> CROSS APPLY sys.dm_exec_sql_text(s.most_recent_sql_handle) bt
> WHERE r.blocking_session_id > 0
> ORDER BY r.wait_time DESC;
> ```
>
> **Head blocker**: the session with `blocking_session_id = 0` that appears in others' blocking chains is the root cause.

---

##### Q-P29 `[High]` — What is a deadlock, how does SQL Server detect and resolve it, and how do you prevent it?

> **Deadlock**: Session A holds Lock on Resource 1, waits for Resource 2. Session B holds Lock on Resource 2, waits for Resource 1.
>
> SQL Server's lock monitor checks every 5 seconds. It picks a **victim** (lowest DEADLOCK_PRIORITY, then lowest cost) and rolls it back with error 1205.
>
> ```sql
> -- Capture deadlock XML from system_health extended event
> SELECT xdr.value('@timestamp', 'datetime2') AS DeadlockTime, xdr.query('.') AS DeadlockGraph
> FROM (SELECT CAST(target_data AS XML) AS target_data
>       FROM sys.dm_xe_session_targets t JOIN sys.dm_xe_sessions s ON t.event_session_address = s.address
>       WHERE s.name = 'system_health' AND t.target_name = 'ring_buffer') AS data
> CROSS APPLY target_data.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS XEventData(xdr);
> ```
>
> **Prevention**:
> 1. Access objects in the **same order** across all transactions
> 2. **Keep transactions short**
> 3. Enable **RCSI** — eliminates reader-writer deadlocks
> 4. **Index properly** — reduce lock duration

---

##### Q-P30 `[High]` — What are isolation levels and how do they affect locking performance?

> | Isolation Level | Dirty Read | Non-Repeatable | Phantom | Locking Behavior |
> |----------------|------------|---------------|---------|-----------------|
> | READ UNCOMMITTED | Yes | Yes | Yes | No shared locks |
> | READ COMMITTED | No | Yes | Yes | Shared locks released after each read |
> | REPEATABLE READ | No | No | Yes | Shared locks held until transaction end |
> | SERIALIZABLE | No | No | No | Range locks held until transaction end |
> | SNAPSHOT | No | No | No | No read locks; uses version store |
> | RCSI | No | Yes | Yes | No read locks; uses version store |
>
> **RCSI** is the best general-purpose choice for OLTP: eliminates reader-writer blocking with no application code changes.
> ```sql
> ALTER DATABASE MyDB SET READ_COMMITTED_SNAPSHOT ON;
> ```

---

##### Q-P31 `[Medium]` — What is lock escalation and when is it a problem?

> SQL Server escalates to table-level locks when a transaction acquires more than **5,000 locks** on a single table. Problem: table lock blocks ALL other readers/writers.
>
> ```sql
> ALTER TABLE LargeTable SET (LOCK_ESCALATION = DISABLE);
> -- Or for partitioned tables (escalation stops at partition level):
> ALTER TABLE LargeTable SET (LOCK_ESCALATION = AUTO);
> ```
>
> **Better long-term fix**: batch large DML to keep row lock count below 5,000.

---

##### Q-P32 `[Medium]` — What are the real-world risks of WITH (NOLOCK)?

> Beyond dirty reads:
> 1. **Page splits mid-read** — a row may be read TWICE or SKIPPED entirely during a scan
> 2. **Partial row reads** — mix of old and new column values in a single row
> 3. **Corruption-like data** — NULLs where NOT NULL is defined
>
> **Better alternative**: Enable RCSI — consistent committed data with no blocking and no dirty reads.

---

#### 4.7 Memory Performance

---

##### Q-P33 `[High]` — What is a memory grant and what happens when it spills?

> Sort and Hash Match operators require a pre-allocated memory grant. If actual data exceeds the granted memory, the excess is written to **tempdb** (spill to disk) — drastically slower.
>
> **Detect**: execution plan shows Sort/Hash Match with warning icon → "Tempdb Spill Details"
>
> **Fix**:
> - Update statistics (wrong estimate → wrong grant)
> - Add indexes to avoid the Sort/Hash entirely
> - SQL Server 2017+ Memory Grant Feedback automatically adjusts grants for repeated executions

---

##### Q-P34 `[High]` — What is Page Life Expectancy (PLE) and how do you monitor it?

> PLE = average time (seconds) a page remains in the buffer pool.
>
> ```sql
> SELECT cntr_value AS PLE_Seconds FROM sys.dm_os_performance_counters
> WHERE counter_name = 'Page life expectancy' AND object_name LIKE '%Buffer Manager%';
> ```
>
> | PLE Value | Interpretation |
> |-----------|---------------|
> | < 300 | Critical — severe memory pressure |
> | 300 – 1000 | Concerning |
> | > 1000 | Healthy for most workloads |
> | > 10,000 | Excellent |

---

##### Q-P35 `[Medium]` — What is the RESOURCE_SEMAPHORE wait and how do you fix it?

> Means a query is waiting for a **memory grant** before it can execute.
>
> **Causes**: many concurrent large queries, max server memory set too low, bad statistics causing over-estimated grants.
>
> **Fixes**: increase `max server memory`, fix statistics, add indexes to eliminate Sort/Hash, use Resource Governor to limit concurrent heavy queries.

---

#### 4.8 I/O Performance

---

##### Q-P36 `[High]` — How do you identify I/O bottlenecks in SQL Server?

> ```sql
> SELECT DB_NAME(vfs.database_id) AS DatabaseName, mf.physical_name,
>        CASE WHEN vfs.num_of_reads = 0 THEN 0
>             ELSE vfs.io_stall_read_ms / vfs.num_of_reads END AS AvgReadLatencyMs,
>        CASE WHEN vfs.num_of_writes = 0 THEN 0
>             ELSE vfs.io_stall_write_ms / vfs.num_of_writes END AS AvgWriteLatencyMs
> FROM sys.dm_io_virtual_file_stats(NULL, NULL) vfs
> JOIN sys.master_files mf ON vfs.database_id = mf.database_id AND vfs.file_id = mf.file_id
> ORDER BY vfs.io_stall DESC;
> ```
>
> | File type | Acceptable | Warning | Critical |
> |-----------|-----------|---------|---------|
> | Data files | < 10ms | 10–30ms | > 30ms |
> | Log files | < 5ms | 5–15ms | > 15ms |
> | tempdb | < 5ms | 5–15ms | > 15ms |

---

##### Q-P37 `[High]` — What is the transaction log and why is log write latency critical?

> Every committed transaction must have its log records written to disk **before the commit returns** (WAL). Slow log file = every commit waits for disk → high `WRITELOG` wait → application throughput collapses.
>
> **Fixes**: move log to fast SSD/NVMe, use `DELAYED_DURABILITY` (risk: ~1MB/100ms data loss on crash), batch commits in application, fix VLF fragmentation.

---

##### Q-P38 `[Medium]` — What is read-ahead I/O and when is it used?

> SQL Server predicts which pages a scan will need and issues asynchronous I/O requests before those pages are actually requested. Fires during sequential access patterns (table scan, index scan, range scan). Does NOT fire for selective index seeks.

---

#### 4.9 CPU and Parallelism

---

##### Q-P39 `[High]` — What is MAXDOP and how should you configure it?

> **MAXDOP** = maximum CPU cores a single query can use.
>
> | NUMA nodes | Physical cores | Recommended MAXDOP |
> |-----------|----------------|-------------------|
> | Single NUMA | ≤ 8 cores | 0 (use all) |
> | Single NUMA | > 8 cores | 8 |
> | Multiple NUMA | Any | = cores per NUMA node, max 8 |
>
> ```sql
> sp_configure 'max degree of parallelism', 8;
> RECONFIGURE;
> -- Or per query: OPTION (MAXDOP 4)
> ```

---

##### Q-P40 `[High]` — What is CXPACKET wait and what does it mean?

> `CXPACKET` occurs when parallel query threads wait for each other to synchronize. Not necessarily a problem — it means parallelism is running.
>
> **When it IS a problem**: data skew (one thread does much more work than others), or too many concurrent parallel queries saturating CPU.
>
> ```sql
> -- Raise Cost Threshold for Parallelism to prevent trivial queries going parallel:
> sp_configure 'cost threshold for parallelism', 50;
> RECONFIGURE;
> ```

---

##### Q-P41 `[Medium]` — What is Cost Threshold for Parallelism and why should you raise it?

> Default = 5 cost units (set in 1998 — too low for modern hardware). Many trivial queries exceed 5 and get parallelized unnecessarily.
>
> **Recommendation**: raise to **25–50** for modern OLTP systems.

---

##### Q-P42 `[Medium]` — What causes excessive CPU usage in SQL Server?

> 1. Missing indexes → full table scans
> 2. Implicit conversions → function call per row
> 3. Excessive recompilations → plan recompiled every execution
> 4. Scalar UDF in SELECT/WHERE (pre-2019) → row-by-row execution
> 5. Cursor processing → RBAR instead of set-based operations
> 6. Large sorts in tempdb
>
> ```sql
> -- Top queries by CPU time
> SELECT TOP 20 qs.total_worker_time / qs.execution_count AS avg_cpu_ms,
>        qs.execution_count, SUBSTRING(st.text, (qs.statement_start_offset/2)+1, 200) AS QueryText
> FROM sys.dm_exec_query_stats qs
> CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
> ORDER BY qs.total_worker_time DESC;
> ```

---

#### 4.10 TempDB Performance

---

##### Q-P43 `[High]` — What uses tempdb and how do you reduce tempdb pressure?

> **TempDB consumers**: temp tables (#temp), table variables (@table), Sort/Hash Match spills, RCSI version store, DBCC CHECKDB, triggers, cursors, XML variables.
>
> ```sql
> -- Multiple data files (one per CPU core, max 8) — reduces allocation contention
> ALTER DATABASE tempdb MODIFY FILE (NAME = tempdev, SIZE = 10240MB);
>
> -- Find sessions generating most tempdb usage
> SELECT TOP 10 s.session_id, s.login_name,
>        tsu.user_objects_alloc_page_count * 8   AS UserObjKB,
>        tsu.internal_objects_alloc_page_count * 8 AS InternalObjKB
> FROM sys.dm_db_task_space_usage tsu
> JOIN sys.dm_exec_sessions s ON tsu.session_id = s.session_id
> ORDER BY (tsu.user_objects_alloc_page_count + tsu.internal_objects_alloc_page_count) DESC;
> ```

---

##### Q-P44 `[High]` — What is the PFS/GAM/SGAM contention problem in tempdb?

> Under high concurrency, multiple sessions compete for latches on shared allocation pages (PFS, GAM, SGAM), causing `PAGELATCH_EX` waits on tempdb pages 1, 2, 3.
>
> ```sql
> SELECT wait_type, waiting_tasks_count, wait_time_ms FROM sys.dm_os_wait_stats
> WHERE wait_type LIKE 'PAGELATCH%' ORDER BY wait_time_ms DESC;
> ```
>
> **Fix**: add multiple tempdb data files (one per core, up to 8). SQL Server spreads allocations across files.
> **SQL Server 2016+**: trace flag 1118 behavior is now the default.

---

#### 4.11 Wait Statistics

---

##### Q-P45 `[High]` — How do you use wait statistics to identify the bottleneck?

> ```sql
> SELECT TOP 20 wait_type, waiting_tasks_count, wait_time_ms, max_wait_time_ms,
>        ROUND(100.0 * wait_time_ms / SUM(wait_time_ms) OVER (), 2) AS WaitPct
> FROM sys.dm_os_wait_stats
> WHERE wait_type NOT IN (
>     'SLEEP_TASK','SLEEP_SYSTEMTASK','SQLTRACE_BUFFER_FLUSH','WAITFOR',
>     'LAZYWRITER_SLEEP','CHECKPOINT_QUEUE','BROKER_TO_FLUSH','BROKER_TASK_STOP',
>     'CLR_AUTO_EVENT','XE_DISPATCHER_WAIT','XE_TIMER_EVENT','SP_SERVER_DIAGNOSTICS_SLEEP'
> )
> ORDER BY wait_time_ms DESC;
> ```

---

##### Q-P46 `[High]` — What does each major wait type tell you?

> | Wait Type | Root Cause | Fix |
> |-----------|------------|-----|
> | `PAGEIOLATCH_SH/_EX` | Reading data from disk (buffer miss) | Add RAM, indexes, faster storage |
> | `WRITELOG` | Log write latency | Move log to faster disk, batch commits |
> | `LCK_M_X/LCK_M_S` | Lock contention / blocking | Short transactions, RCSI, better indexes |
> | `CXPACKET` | Parallel query thread sync | Tune MAXDOP, raise CTP |
> | `RESOURCE_SEMAPHORE` | Waiting for memory grant | Fix stats, add indexes, more memory |
> | `SOS_SCHEDULER_YIELD` | CPU pressure | Optimize queries, reduce CPU work |
> | `ASYNC_NETWORK_IO` | Client reading results slowly | Reduce result set, paginate |
> | `LATCH_EX` on tempdb | TempDB allocation contention | Add tempdb data files |
> | `HADR_SYNC_COMMIT` | AG synchronous commit wait | Check network to secondary; consider async |

---

#### 4.12 DMV-Based Monitoring

---

##### Q-P47 `[High]` — Write a query to find the top 10 most expensive queries right now.

> ```sql
> SELECT TOP 10
>     r.session_id, r.status, r.cpu_time, r.total_elapsed_time, r.reads, r.writes,
>     r.wait_type, r.wait_time, DB_NAME(r.database_id) AS DatabaseName,
>     SUBSTRING(st.text, (r.statement_start_offset/2)+1,
>         ((CASE r.statement_end_offset WHEN -1 THEN DATALENGTH(st.text)
>           ELSE r.statement_end_offset END - r.statement_start_offset)/2) + 1) AS CurrentStatement
> FROM sys.dm_exec_requests r
> CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) st
> WHERE r.session_id > 50
> ORDER BY r.cpu_time DESC;
> ```

---

##### Q-P48 `[High]` — Write a query to find historically expensive queries (since last restart).

> ```sql
> SELECT TOP 20
>     qs.total_elapsed_time / qs.execution_count   AS avg_elapsed_ms,
>     qs.total_worker_time  / qs.execution_count   AS avg_cpu_ms,
>     qs.total_logical_reads / qs.execution_count  AS avg_logical_reads,
>     qs.execution_count, DB_NAME(st.dbid) AS DatabaseName,
>     SUBSTRING(st.text, (qs.statement_start_offset/2)+1, 200) AS QueryText
> FROM sys.dm_exec_query_stats qs
> CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
> ORDER BY qs.total_worker_time DESC;
> ```

---

##### Q-P49 `[Medium]` — How do you find all sessions waiting for locks right now?

> ```sql
> SELECT r.session_id AS WaitingSession, r.wait_type, r.wait_time / 1000.0 AS WaitSeconds,
>        r.blocking_session_id AS BlockedBy, SUBSTRING(st.text, 1, 200) AS WaitingQuery
> FROM sys.dm_exec_requests r
> JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
> CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) st
> WHERE r.wait_type LIKE 'LCK%'
> ORDER BY r.wait_time DESC;
> ```

---

##### Q-P50 `[Medium]` — How do you track index usage to decide what to drop?

> ```sql
> SELECT OBJECT_NAME(i.object_id) AS TableName, i.name AS IndexName, i.type_desc,
>        ius.user_seeks, ius.user_scans, ius.user_lookups,
>        ius.user_seeks + ius.user_scans + ius.user_lookups AS TotalReads,
>        ius.user_updates AS TotalWrites
> FROM sys.indexes i
> LEFT JOIN sys.dm_db_index_usage_stats ius
>     ON i.object_id = ius.object_id AND i.index_id = ius.index_id AND ius.database_id = DB_ID()
> WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1 AND i.index_id > 0
> ORDER BY TotalReads ASC, ius.user_updates DESC;
> ```
>
> Indexes with **zero reads and many writes** are candidates for removal. Run for at least one full business cycle before dropping.

---

#### 4.13 Query Store

---

##### Q-P51 `[High]` — How do you use Query Store to fix a plan regression?

> ```sql
> -- Step 1: Find regressed queries
> SELECT qsq.query_id, qsrs.avg_duration / 1000 AS avg_duration_ms, qsp.plan_id, qsp.is_forced_plan
> FROM sys.query_store_query qsq
> JOIN sys.query_store_plan  qsp  ON qsq.query_id  = qsp.query_id
> JOIN sys.query_store_runtime_stats qsrs ON qsp.plan_id = qsrs.plan_id
> ORDER BY qsrs.avg_duration DESC;
>
> -- Step 2: Force the good plan
> EXEC sys.sp_query_store_force_plan @query_id = 42, @plan_id = 7;
>
> -- Step 3: Unforce when no longer needed
> EXEC sys.sp_query_store_unforce_plan @query_id = 42, @plan_id = 7;
> ```

---

##### Q-P52 `[Medium]` — What is Automatic Plan Correction (SQL Server 2017+)?

> SQL Server 2017+ automatically detects plan regressions and forces the last known good plan.
>
> ```sql
> ALTER DATABASE MyDB SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
>
> SELECT name, reason, score, details FROM sys.dm_db_tuning_recommendations ORDER BY score DESC;
> ```
>
> **How it works**: detects when avg_duration increases by > 10% after a plan change. Forces the previous plan and monitors if performance improves.

---

#### 4.14 Performance Scenario Questions

---

##### Scenario P1 `[High]` — "A query runs fast for the developer but slow in production."

> 1. Check if plans differ — get plan from plan cache and compare with developer's plan
> 2. Test with `OPTION (RECOMPILE)` — if now fast, parameter sniffing is the cause
> 3. Check data volume differences — dev may have less data; optimizer picks different plan
> 4. Check SET options — SSMS has different defaults than application connection strings (ARITHABORT, etc.)
> 5. Check statistics freshness — `STATS_DATE(object_id, stats_id)` on involved tables
>
> ```sql
> DBCC USEROPTIONS;  -- check SET options for current session
> ```

---

##### Scenario P2 `[High]` — "CPU is at 100% on SQL Server."

> ```sql
> -- Find what's running with highest CPU
> SELECT TOP 10 r.session_id, r.cpu_time, r.status, r.wait_type,
>        SUBSTRING(st.text, 1, 300) AS QueryText
> FROM sys.dm_exec_requests r
> CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) st
> WHERE r.session_id > 50 ORDER BY r.cpu_time DESC;
>
> -- Check for compilation storm
> SELECT cntr_value FROM sys.dm_os_performance_counters
> WHERE counter_name IN ('SQL Compilations/sec', 'SQL Re-Compilations/sec');
> ```
>
> **Findings and fixes**: CXPACKET high → lower MAXDOP, raise CTP | SOS_SCHEDULER_YIELD high → fix missing indexes | High recompilations → fix temp table stats changes

---

##### Scenario P3 `[High]` — "The transaction log file is growing rapidly."

> ```sql
> SELECT name, log_reuse_wait_desc FROM sys.databases;
> ```
>
> | `log_reuse_wait_desc` | Fix |
> |----------------------|-----|
> | `LOG_BACKUP` | Take a log backup immediately |
> | `ACTIVE_TRANSACTION` | Find and kill long-running transaction |
> | `REPLICATION` | Check log reader agent latency |
> | `AVAILABILITY_REPLICA` | Check AG secondary redo queue |
>
> ```sql
> DBCC OPENTRAN;  -- find open transactions
> BACKUP LOG MyDatabase TO DISK = 'NUL';  -- emergency log backup to reclaim space
> ```

---

##### Scenario P4 `[High]` — "A stored procedure suddenly became slow after an update."

> 1. **Plan regression**: `EXEC sp_recompile 'dbo.MyProcedure'` — if now fast, old cached plan was bad
> 2. **Parameter sniffing**: test with `OPTION (RECOMPILE)` at query level
> 3. **Data growth**: `UPDATE STATISTICS dbo.LargeTable WITH FULLSCAN`
> 4. **Index fragmentation**: `ALTER INDEX ALL ON dbo.LargeTable REBUILD`
> 5. **Blocking**: check `sys.dm_exec_requests` for LCK waits on the session

---

##### Scenario P5 `[High]` — "Users report intermittent slowness every few minutes."

> | Cause | Evidence | Fix |
> |-------|---------|-----|
> | Auto-statistics update | Recompile in `sys.dm_exec_requests` | `AUTO_UPDATE_STATISTICS_ASYNC ON` |
> | Auto-grow event | Write stall spike in `sys.dm_io_virtual_file_stats` | Pre-size files, instant file initialization |
> | Checkpoint spike | High write I/O every few minutes | Move to SSD |
> | Scheduled job conflicting | SQL Agent job running DML | Reschedule to off-peak |

---

##### Scenario P6 `[High]` — "A JOIN query between two large tables is extremely slow."

> 1. Get actual execution plan → identify operator costs
> 2. Check join algorithm — nested loop with large inputs → force HASH JOIN
> 3. Verify indexes exist on join columns
> 4. Check for implicit conversion warning in plan — fix data type mismatches
> 5. Update statistics on both tables
> 6. Break query into steps with temp tables to materialize intermediate results

---

##### Scenario P7 `[High]` — "TempDB is filling up. How do you find what's using it?"

> ```sql
> -- Overall tempdb usage breakdown
> SELECT SUM(user_object_reserved_page_count) * 8 / 1024.0    AS UserObjects_MB,
>        SUM(internal_object_reserved_page_count) * 8 / 1024.0 AS InternalObjects_MB,
>        SUM(version_store_reserved_page_count) * 8 / 1024.0   AS VersionStore_MB
> FROM sys.dm_db_file_space_usage;
>
> -- Sessions using the most tempdb space
> SELECT TOP 20 s.session_id, s.login_name,
>        (tsu.user_objects_alloc_page_count - tsu.user_objects_dealloc_page_count) * 8 AS UserObjKB
> FROM sys.dm_db_session_space_usage tsu
> JOIN sys.dm_exec_sessions s ON tsu.session_id = s.session_id
> WHERE tsu.session_id > 50
> ORDER BY tsu.user_objects_alloc_page_count DESC;
> ```

---

##### Scenario P8 `[High]` — "How do you design a table to handle 100,000 inserts per second?"

> 1. **Clustered key**: `INT IDENTITY` or `BIGINT IDENTITY` — sequential, no page splits
> 2. **RCSI**: prevent readers from blocking writers
> 3. **Minimal non-clustered indexes**: every extra index slows inserts
> 4. **In-Memory OLTP**: `MEMORY_OPTIMIZED = ON` for extreme throughput
> 5. **Delayed durability**: if slight data loss on crash is acceptable
> 6. **Batch inserts**: Table-Valued Parameters or `SqlBulkCopy`
> 7. **Partition by time**: spread inserts across partitions; enables archival via partition switch

---

##### Scenario P9 `[Medium]` — "Replication is falling behind."

> ```sql
> SELECT COUNT(*) AS PendingCommands FROM distribution.dbo.MSrepl_commands;
> ```
>
> **Common causes**: Log Reader can't keep up with log volume, large transactions flooding the distributor queue, network bottleneck between distributor and subscriber, subscriber applying changes slowly (missing indexes on subscriber).

---

##### Scenario P10 `[Medium]` — "Always On AG secondary is falling behind."

> ```sql
> SELECT ar.replica_server_name, drs.redo_queue_size, drs.redo_rate,
>        drs.estimated_redo_completion_time
> FROM sys.dm_hadr_database_replica_states drs
> JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id
> ORDER BY drs.redo_queue_size DESC;
> ```
>
> Large redo queue → secondary I/O bound (upgrade storage) | Large send queue → network saturation (enable compression)

---

##### Scenario P11 `[Medium]` — "How would you improve a data warehouse query that aggregates 500 million rows?"

> 1. **Columnstore Index** — single biggest improvement; batch mode execution, 5-10x compression
> 2. **Partition elimination** — query must reference partition column in WHERE
> 3. **Pre-aggregation** — build summary tables for common roll-ups
> 4. **MAXDOP = 0** on DW server (let queries use all cores)
> 5. **Readable AG secondary** — offload heavy reporting from OLTP primary

---

##### Scenario P12 `[Medium]` — "How do you batch delete 200 million rows without downtime?"

> ```sql
> DECLARE @Deleted INT = 1;
> WHILE @Deleted > 0
> BEGIN
>     DELETE TOP (10000) FROM LargeTable WHERE CreatedDate < DATEADD(YEAR, -3, GETDATE());
>     SET @Deleted = @@ROWCOUNT;
> END;
> ```
>
> **Better for partitioned tables**: partition switch (metadata-only, milliseconds)
> ```sql
> ALTER TABLE LargeTable SWITCH PARTITION 1 TO LargeTable_Archive PARTITION 1;
> TRUNCATE TABLE LargeTable_Archive;
> ```

---

##### Scenario P13 `[Medium]` — "Application is experiencing timeout errors randomly."

> ```sql
> -- Active blocking chains
> SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time/1000 AS WaitSec
> FROM sys.dm_exec_requests r WHERE r.blocking_session_id > 0;
>
> -- Long-running open transactions holding locks
> SELECT s.session_id, DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS OpenSeconds
> FROM sys.dm_exec_sessions s
> JOIN sys.dm_tran_session_transactions st ON s.session_id = st.session_id
> JOIN sys.dm_tran_active_transactions at ON st.transaction_id = at.transaction_id
> WHERE at.transaction_type = 1 ORDER BY OpenSeconds DESC;
> ```
>
> **Most common cause**: background job holds a transaction open while doing unrelated work (email, web service call), blocking OLTP queries until they time out.

---

##### Scenario P14 `[Medium]` — "How do you find and fix implicit conversion performance issues?"

> **Detection**: execution plan warning "Type conversion in expression may affect CardinalityEstimate"
>
> ```sql
> -- Find implicit conversions in plan cache
> SELECT TOP 20 SUBSTRING(st.text, 1, 300) AS QueryText
> FROM sys.dm_exec_query_stats qs
> CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
> CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
> WHERE CAST(qp.query_plan AS NVARCHAR(MAX)) LIKE '%PlanAffectingConvert%'
> ORDER BY qs.total_worker_time DESC;
> ```
>
> | Cause | Fix |
> |-------|-----|
> | VARCHAR vs NVARCHAR | Use `N'value'` prefix |
> | INT vs BIGINT | Match parameter type to column type |
> | Application sends wrong type | Fix ORM mapping |

---

##### Scenario P15 `[Low]` — "How do you monitor SQL Server 24/7 without a third-party tool?"

> 1. **Extended Events (System Health)**: always-on, captures deadlocks, long queries, errors
> 2. **SQL Server Agent alerts**: alert on Severity 17-25, error 1205 (deadlock), performance conditions
> 3. **Custom Agent job**: collect snapshot of `sys.dm_exec_requests`, PLE, blocking chains into monitoring table every 1 minute
> 4. **Query Store**: historical query performance, plan changes — no external storage needed
> 5. **Windows PerfMon**: SQL Server counters logged to file for trend analysis

---

#### 4.15 Performance Tuning Cheat Sheet

---

##### First Responder Checklist (When Something Is Slow)

```
1. Is it blocking?
   → sys.dm_exec_requests WHERE blocking_session_id > 0
   → If yes: find head blocker, check transaction duration, evaluate RCSI

2. What are the top waits right now?
   → sys.dm_os_wait_stats (filtered)
   → PAGEIOLATCH = I/O   LCK = Locking   CXPACKET = Parallelism   WRITELOG = Log I/O

3. What query is consuming most resources?
   → sys.dm_exec_requests (live)   sys.dm_exec_query_stats (historical)

4. Is the execution plan good?
   → Run with actual execution plan
   → Check: seeks vs scans, key lookups, cardinality errors, spills

5. Are statistics up to date?
   → sys.dm_db_stats_properties / DBCC SHOW_STATISTICS
   → UPDATE STATISTICS if stale

6. Are there missing indexes?
   → sys.dm_db_missing_index_details
   → Execution plan warnings

7. Is tempdb under pressure?
   → sys.dm_db_file_space_usage   sys.dm_db_session_space_usage

8. Is memory sufficient?
   → Page Life Expectancy   sys.dm_os_memory_clerks   RESOURCE_SEMAPHORE waits

9. Is I/O the bottleneck?
   → sys.dm_io_virtual_file_stats   avg read/write latency targets

10. Is CPU saturated?
    → CXPACKET waits   SOS_SCHEDULER_YIELD   recompilation counters
```

---

##### Wait Type → Diagnosis → Fix

```
PAGEIOLATCH_SH / _EX  →  Buffer miss, disk read      →  Add RAM / SSD / indexes
WRITELOG              →  Log flush latency            →  Fast SSD for log file
LCK_M_X              →  Row/page/table lock wait     →  Short transactions, RCSI
CXPACKET             →  Parallel thread sync         →  Lower MAXDOP / raise CTP
RESOURCE_SEMAPHORE    →  Memory grant wait            →  Fix stats / add memory
SOS_SCHEDULER_YIELD   →  CPU saturation              →  Fix missing indexes / cursors
ASYNC_NETWORK_IO      →  Client too slow reading     →  Reduce result set, paginate
LATCH_EX on tempdb    →  Allocation contention        →  Add tempdb files
OLEDB                →  Linked server wait           →  Use OPENQUERY / optimize
HADR_SYNC_COMMIT     →  AG synchronous commit wait   →  Fast network / async commit
```

---

##### Index Selection Quick Guide

```
Query type                     → Recommended index
─────────────────────────────────────────────────────
Exact match on one column      → Non-clustered on that column
Range on one column            → Clustered or non-clustered (column first)
Equality + range               → Composite: equality col first, range col second
Query returns many columns     → Add INCLUDE cols to non-clustered
Partial data subset            → Filtered index (WHERE clause on index)
Analytical aggregations        → Columnstore index
High-concurrency inserts       → INT IDENTITY clustered key; minimal NCI count
Full-text search               → Full-text index
```

---

##### Performance Settings to Check on Every New Server

```sql
SELECT name, value_in_use FROM sys.configurations WHERE name IN (
    'max server memory (MB)',
    'max degree of parallelism',
    'cost threshold for parallelism',
    'optimize for ad hoc workloads'
);

SELECT name, is_read_committed_snapshot_on FROM sys.databases WHERE database_id = DB_ID();

SELECT desired_state_desc, actual_state_desc, max_storage_size_mb FROM sys.database_query_store_options;

SELECT COUNT(*) AS TempDBDataFiles FROM sys.master_files WHERE database_id = 2 AND type = 0;
```

---

*End of MSSQL Complete Reference Guide*
