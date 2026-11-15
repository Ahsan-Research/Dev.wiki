# The SQL Server DBA Field Manual
## A Complete Guide to Production Diagnostics, Performance Tuning, High Availability & Disaster Recovery

---

### Table of Contents

* **Part I: Core Engine Performance & Resource Bottlenecks**
  * **Chapter 1:** High CPU Utilization & Query Tuning
  * **Chapter 2:** Blocking, Deadlocks & Lock Escalation
  * **Chapter 3:** TempDB Contention & Allocation Bottlenecks
  * **Chapter 4:** Memory Pressure & Buffer Pool Exhaustion
  * **Chapter 5:** I/O Latency, Storage Bottlenecks & Slow Disk Reads/Writes
* **Part II: Indexing, Query Plans & Execution Engine Internals**
  * **Chapter 6:** Index Fragmentation, Missing Indexes & Statistics Maintenance
  * **Chapter 7:** Parameter Sniffing & Plan Cache Bloat
  * **Chapter 8:** Query Store Analysis & Plan Regression Remediation
  * **Chapter 9:** In-Memory OLTP (Hekaton) Memory & Checkpoint Management
  * **Chapter 10:** Columnstore Index Maintenance & Batch Mode Execution
* **Part III: High Availability, Disaster Recovery & Data Protection**
  * **Chapter 11:** Always On Availability Groups Synchronization & Failover Engineering
  * **Chapter 12:** Transaction Log Architecture, `Error 9002` & VLF Management
  * **Chapter 13:** Backup Throughput, Restore Validation & Corruption Recovery (`DBCC CHECKDB`)
  * **Chapter 14:** Transactional Replication Latency & Agent Error Remediation
  * **Chapter 15:** Disaster Recovery Drills, RPO/RTO Validation & Emergency Failover
* **Part IV: Operations, Security, Upgrades & Deep Telemetry**
  * **Chapter 16:** SQL Server Agent Governance & Automated Alerting
  * **Chapter 17:** Security Auditing, Failed Logins & Orphaned Users
  * **Chapter 18:** Linked Server Performance & Distributed Query Optimization
  * **Chapter 19:** SQL Server Upgrades, Migrations & Compatibility Level Tuning
  * **Chapter 20:** Extended Events & Production Telemetry Architecture

---

# Part I: Core Engine Performance & Resource Bottlenecks

## Chapter 1: High CPU Utilization & Query Tuning

### 1.1 Understanding CPU Bottlenecks in SQL Server
Sustained CPU utilization above 85%–95% on a database server degrades throughput across every active session. Before tuning queries, a Senior DBA must answer one critical question: *Is SQL Server consuming the CPU, or is an external operating system process (antivirus, backup agent, monitoring daemon) starving the SQL Server schedulers?*

SQL Server manages its own thread scheduling through SQLOS (`SOS_SCHEDULER_YIELD`). When a worker thread exhausts its 4-millisecond quantum and voluntarily yields the processor—only to wait in the runnable queue because all cores are busy—CPU pressure becomes visible in both OS counters and Dynamic Management Views (DMVs).

### 1.2 Real-Time CPU Triage Script
Execute the following diagnostic script to separate SQL Server CPU consumption from external processes and immediately surface the top active and historical CPU-intensive queries.

```sql
-- 1. Check SQL Server vs. External OS CPU Utilization (Last 30 Minutes)
DECLARE @ts_now BIGINT = (SELECT cpu_ticks / (cpu_ticks / ms_ticks) FROM sys.dm_os_sys_info);

SELECT TOP (30)
    DATEADD(ms, -1 * (@ts_now - [timestamp]), GETDATE()) AS EventTime,
    SQLProcessUtilization AS SQLServer_CPU_Pct,
    SystemIdle AS SystemIdle_Pct,
    100 - SystemIdle - SQLProcessUtilization AS OtherProcess_CPU_Pct
FROM (
    SELECT 
        record.value('(./Record/@id)[1]', 'int') AS record_id,
        record.value('(./Record/SchedulerMonitorEvent/SystemHealth/SystemIdle)[1]', 'int') AS SystemIdle,
        record.value('(./Record/SchedulerMonitorEvent/SystemHealth/ProcessUtilization)[1]', 'int') AS SQLProcessUtilization,
        [timestamp]
    FROM (
        SELECT [timestamp], CONVERT(XML, record) AS record
        FROM sys.dm_os_ring_buffers
        WHERE ring_buffer_type = N'RING_BUFFER_SCHEDULER_MONITOR'
          AND record LIKE '%<SystemHealth>%'
    ) AS x
) AS y
ORDER BY record_id DESC;

-- 2. Identify Currently Running CPU-Intensive Requests
SELECT 
    r.session_id,
    s.login_name,
    s.host_name,
    DB_NAME(r.database_id) AS database_name,
    r.status,
    r.command,
    r.cpu_time AS cpu_time_ms,
    r.total_elapsed_time AS elapsed_time_ms,
    r.logical_reads,
    r.wait_type,
    r.wait_time,
    SUBSTRING(qt.text, (r.statement_start_offset / 2) + 1,
        ((CASE r.statement_end_offset 
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE r.statement_end_offset 
          END - r.statement_start_offset) / 2) + 1) AS active_statement,
    qp.query_plan
FROM sys.dm_exec_requests r
INNER JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) qt
CROSS APPLY sys.dm_exec_query_plan(r.plan_handle) qp
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.cpu_time DESC;

-- 3. Top 10 Historical CPU-Consuming Queries in the Plan Cache
SELECT TOP (10)
    qs.total_worker_time / 1000 AS total_cpu_ms,
    qs.execution_count,
    (qs.total_worker_time / qs.execution_count) / 1000 AS avg_cpu_ms,
    qs.total_logical_reads,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    DB_NAME(qt.dbid) AS database_name,
    SUBSTRING(qt.text, (qs.statement_start_offset / 2) + 1,
        ((CASE qs.statement_end_offset 
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE qs.statement_end_offset 
          END - qs.statement_start_offset) / 2) + 1) AS query_text,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
ORDER BY qs.total_worker_time DESC;
```

### 1.3 Diagnosing CPU Anti-Patterns in Execution Plans
When inspecting the XML execution plans returned above, look for four classic CPU multipliers:

1. **Implicit Data Type Conversions (`CONVERT_IMPLICIT`):**
   * *Symptom:* A warning triangle on the `SELECT` or `Index Scan` operator showing `CONVERT_IMPLICIT(nvarchar(50), [ColumnName], 0)`. When an application passes a `NVARCHAR` parameter against a `VARCHAR` indexed column, SQL Server must convert every single row in the index before evaluating the predicate, turning an Index Seek into a full Index Scan.
   * *Fix:* Match parameter data types strictly to the underlying column definition in application code or stored procedure signatures.
2. **Non-SARGable Predicates:**
   * *Symptom:* Functions wrapped around indexed columns in the `WHERE` clause (e.g., `WHERE YEAR(OrderDate) = 2026` or `WHERE LEFT(AccountCode, 3) = 'ABC'`).
   * *Fix:* Rewrite predicates as open range expressions: `WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01'` and `WHERE AccountCode LIKE 'ABC%'`.
3. **Scalar User-Defined Functions (UDFs):**
   * *Symptom:* Low estimated cost in the graphical plan, yet massive CPU consumption in `sys.dm_exec_query_stats`. Prior to SQL Server 2019 Scalar UDF Inlining, scalar functions execute row-by-row in single-threaded mode and inhibit parallelism across the entire query.
   * *Fix:* Rewrite scalar UDFs into inline Table-Valued Functions (iTVFs) using `CROSS APPLY`, or upgrade to compatibility level 150+ where UDF inlining is supported.
4. **Excessive Parallelism (`CXPACKET` / `CXCONSUMER`):**
   * *Symptom:* Small, sub-millisecond OLTP queries going parallel across 16 or 32 cores because `Cost Threshold for Parallelism` is still set to its legacy default of `5`.
   * *Fix:* Raise `Cost Threshold for Parallelism` to `50` and configure `MAXDOP` according to NUMA node topology (typically `8` or the number of physical cores per NUMA node).

### 1.4 Production Remediation & Governance
```sql
-- Safely configure Parallelism settings without restarting SQL Server
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;

EXEC sp_configure 'cost threshold for parallelism', 50;
EXEC sp_configure 'max degree of parallelism', 8;
RECONFIGURE;
```

---

## Chapter 2: Blocking, Deadlocks & Lock Escalation

### 2.1 How Locking Becomes Blocking
In pessimistic concurrency control (such as SQL Server's default `READ COMMITTED` isolation level), readers acquire Shared (`S`) locks and writers acquire Exclusive (`X`) locks. `S` and `X` locks are incompatible. When a session holds an `X` lock over a long-running transaction, dozens of subsequent sessions queue behind it. Within seconds, connection pools exhaust and applications throw timeout exceptions.

### 2.2 Mapping the Live Blocking Chain
To resolve an active blocking incident, never blindly kill random SPIDs. Use a recursive Common Table Expression (CTE) to trace the exact tree back to the **Head Blocker**—the session that is blocking others while not being blocked itself.

```sql
WITH BlockingTree AS (
    -- Anchor: Identify Head Blockers (blocking others, not blocked themselves)
    SELECT 
        s.session_id,
        0 AS blocking_session_id,
        0 AS level,
        CAST(s.session_id AS VARCHAR(MAX)) AS blocking_chain,
        s.login_name,
        s.host_name,
        s.program_name,
        s.status,
        r.wait_type,
        r.wait_time,
        r.wait_resource,
        s.open_transaction_count,
        COALESCE(r.sql_handle, c.most_recent_sql_handle) AS sql_handle
    FROM sys.dm_exec_sessions s
    INNER JOIN sys.dm_exec_connections c ON s.session_id = c.session_id
    LEFT JOIN sys.dm_exec_requests r ON s.session_id = r.session_id
    WHERE s.session_id IN (SELECT blocking_session_id FROM sys.dm_exec_requests WHERE blocking_session_id > 0)
      AND ISNULL(r.blocking_session_id, 0) = 0

    UNION ALL

    -- Recursive Member: Sessions blocked by the previous level
    SELECT 
        r.session_id,
        r.blocking_session_id,
        bt.level + 1,
        bt.blocking_chain + ' -> ' + CAST(r.session_id AS VARCHAR(20)),
        s.login_name,
        s.host_name,
        s.program_name,
        s.status,
        r.wait_type,
        r.wait_time,
        r.wait_resource,
        s.open_transaction_count,
        r.sql_handle
    FROM sys.dm_exec_requests r
    INNER JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
    INNER JOIN BlockingTree bt ON r.blocking_session_id = bt.session_id
)
SELECT 
    bt.level,
    bt.blocking_chain,
    bt.session_id,
    bt.blocking_session_id,
    bt.login_name,
    bt.host_name,
    bt.status,
    bt.open_transaction_count,
    bt.wait_type,
    bt.wait_time / 1000.0 AS wait_seconds,
    bt.wait_resource,
    qt.text AS sql_text
FROM BlockingTree bt
OUTER APPLY sys.dm_exec_sql_text(bt.sql_handle) qt
ORDER BY bt.blocking_chain;
```

### 2.3 Extracting and Parsing Deadlock Graphs (`Error 1205`)
A deadlock occurs when Session A holds a lock on Resource 1 and requests Resource 2, while Session B holds a lock on Resource 2 and requests Resource 1. SQL Server's Lock Monitor detects this cycle every 5 seconds (or faster) and terminates the session with the lowest rollback cost (`Error 1205`).

SQL Server automatically captures all deadlock graphs inside the built-in `system_health` Extended Events session.

```sql
SELECT TOP (20)
    XEvent.value('(@timestamp)[1]', 'datetime2') AS DeadlockTimeUTC,
    XEvent.query('.') AS DeadlockGraphXML
FROM (
    SELECT CAST(target_data AS XML) AS TargetData
    FROM sys.dm_xe_session_targets st
    INNER JOIN sys.dm_xe_sessions s ON s.address = st.event_session_address
    WHERE s.name = 'system_health'
      AND st.target_name = 'ring_buffer'
) AS Data
CROSS APPLY TargetData.nodes('RingBufferTarget/event[@name="xml_deadlock_report"]') AS XEventData(XEvent)
ORDER BY DeadlockTimeUTC DESC;
```

When reading the XML deadlock graph:
* **`<victim-list>`:** Identifies the `process id` that SQL Server rolled back.
* **`<process-list>`:** Shows the `isolationlevel`, `lastbatchstarted`, and exact `<inputbuf>` SQL text for both processes.
* **`<resource-list>`:** Reveals whether the conflict was a `keylock`, `pagelock`, or `objectlock`, along with the `hobtid` (Heap or B-Tree ID) and lock modes (`S`, `U`, `X`).

### 2.4 Architectural Remediation
1. **Enable Read Committed Snapshot Isolation (RCSI):** RCSI eliminates reader-writer blocking by using row versioning in `tempdb` instead of acquiring Shared (`S`) locks during `SELECT` queries.
   ```sql
   ALTER DATABASE [YourDatabase] SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;
   ```
2. **Enforce Consistent Object Access Order:** Ensure all stored procedures and application transactions modify tables in the exact same sequence (e.g., always update `Orders` before `OrderDetails`).
3. **Add Covering Indexes for Update/Delete Predicates:** Without an index on foreign keys or `WHERE` predicates, an `UPDATE` statement scans the entire table, taking Update (`U`) locks on thousands of rows and escalating to a full table lock (`OBJECT` lock escalation triggers at ~5,000 locks).

---

## Chapter 3: TempDB Contention & Allocation Bottlenecks

### 3.1 Anatomy of TempDB Contention
`tempdb` is a single shared resource for the entire SQL Server instance. Every user database shares it for temporary tables (`#temp`), table variables (`@temp`), hash joins, sort spills, cursor worktables, and row versioning (RCSI / Triggers / Online Index Rebuilds).

Under heavy concurrency, multiple worker threads simultaneously allocate and deallocate pages in `tempdb`. To track free space, SQL Server uses three special system allocation pages:
* **PFS (Page Free Space):** Page `1`, and every `8,088` pages thereafter (`Page % 8088 = 1`).
* **GAM (Global Allocation Map):** Page `2`, and every `511,232` pages thereafter (`Page % 511232 = 2`).
* **SGAM (Shared Global Allocation Map):** Page `3`, and every `511,232` pages thereafter (`Page % 511232 = 3`).

Because only one thread can modify an allocation bitmap page in memory at any microsecond, concurrent threads stack up on `PAGELATCH_UP` or `PAGELATCH_EX` waits pointing to `2:1:1`, `2:1:2`, or `2:1:3`.

### 3.2 Detecting Allocation Contention & Heavy Consumers
```sql
-- 1. Decode PAGELATCH Waits on TempDB (Database ID 2)
SELECT 
    wt.session_id,
    wt.wait_type,
    wt.wait_duration_ms,
    wt.resource_description,
    CASE 
        WHEN CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) = 1 
          OR CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) % 8088 = 0 THEN 'PFS Contention'
        WHEN CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) = 2 
          OR CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) % 511232 = 0 THEN 'GAM Contention'
        WHEN CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) = 3 
          OR (CAST(PARSENAME(REPLACE(wt.resource_description, ':', '.'), 1) AS INT) - 1) % 511232 = 0 THEN 'SGAM Contention'
        ELSE 'Data/Index Page Latch'
    END AS ContentionType,
    qt.text AS sql_text
FROM sys.dm_os_waiting_tasks wt
INNER JOIN sys.dm_exec_requests r ON wt.session_id = r.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) qt
WHERE wt.wait_type LIKE 'PAGELATCH%'
  AND wt.resource_description LIKE '2:%';

-- 2. Identify Sessions Consuming the Most TempDB Space
SELECT 
    ssu.session_id,
    s.login_name,
    s.host_name,
    (ssu.user_objects_alloc_page_count - ssu.user_objects_dealloc_page_count) * 8 / 1024.0 AS user_objects_mb,
    (ssu.internal_objects_alloc_page_count - ssu.internal_objects_dealloc_page_count) * 8 / 1024.0 AS internal_objects_mb,
    qt.text AS last_executed_sql
FROM sys.dm_db_session_space_usage ssu
INNER JOIN sys.dm_exec_sessions s ON ssu.session_id = s.session_id
INNER JOIN sys.dm_exec_connections c ON s.session_id = c.session_id
OUTER APPLY sys.dm_exec_sql_text(c.most_recent_sql_handle) qt
WHERE (ssu.user_objects_alloc_page_count + ssu.internal_objects_alloc_page_count) > 0
ORDER BY (user_objects_mb + internal_objects_mb) DESC;
```

### 3.3 TempDB Configuration Best Practices
1. **Multiple Equal-Sized Data Files:** Create 1 data file per logical CPU core up to **8 files**. If contention persists beyond 8 files, add files in increments of 4. Every `.mdf`/`.ndf` file *must* have the exact same initial size and exact same fixed autogrowth increment (e.g., `4096 MB` initial, `512 MB` autogrowth) so SQL Server's proportional fill algorithm distributes allocations evenly.
2. **Uniform Extents & Proportional Fill:** From SQL Server 2016 onward, the behaviors of legacy Trace Flags `1117` (grow all files together) and `1118` (allocate full uniform extents, eliminating mixed-extent SGAM contention) are enabled by default for `tempdb`.
3. **TempDB Metadata Memory-Optimization (SQL Server 2019+):** If contention shifts from PFS/GAM pages to system catalog tables (`sysobjvalues`, `sysmultiobjrefs`), enable memory-optimized `tempdb` metadata:
   ```sql
   ALTER SERVER CONFIGURATION SET MEMORY_OPTIMIZED TEMPDB_METADATA = ON;
   -- Requires SQL Server service restart to take effect
   ```

---

## Chapter 4: Memory Pressure & Buffer Pool Exhaustion

### 4.1 Internal vs. External Memory Pressure
SQL Server is designed to cache as much data in RAM as possible inside the **Buffer Pool** so queries read from memory instead of slow disks. Healthy SQL Servers routinely use 85%–90% of system RAM. True memory pressure occurs when:
* **External Pressure:** Windows reports low available physical memory (`Available Physical Memory` drops below 500 MB–1 GB), forcing Windows to page SQL Server's working set out to the OS pagefile.
* **Internal Pressure:** SQL Server's internal memory clerks (Buffer Pool, Plan Cache, Lock Manager, Query Workspace Memory Grants) compete for space inside `max server memory`.

### 4.2 Memory Health & Clerk Diagnostics
```sql
-- 1. OS & SQL Server Process Memory State
SELECT 
    total_physical_memory_kb / 1024 AS total_os_ram_mb,
    available_physical_memory_kb / 1024 AS available_os_ram_mb,
    system_memory_state_desc
FROM sys.dm_os_sys_memory;

SELECT 
    physical_memory_in_use_kb / 1024 AS sql_used_ram_mb,
    locked_page_allocations_kb / 1024 AS locked_pages_mb,
    page_fault_count,
    memory_utilization_percentage,
    process_physical_memory_low,
    process_virtual_memory_low
FROM sys.dm_os_process_memory;

-- 2. Page Life Expectancy (PLE) & Memory Grants Pending
SELECT 
    object_name,
    counter_name,
    instance_name,
    cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Page life expectancy', 'Memory Grants Pending', 'Buffer cache hit ratio')
  AND (instance_name = '' OR instance_name LIKE 'Buffer Node%');

-- 3. Top Memory Consumers by Clerk
SELECT TOP (10)
    type AS memory_clerk_type,
    SUM(pages_kb) / 1024 AS allocated_mb
FROM sys.dm_os_memory_clerks
GROUP BY type
ORDER BY allocated_mb DESC;
```

### 4.3 Diagnosing Workspace Memory Grants (`RESOURCE_SEMAPHORE`)
When a query executes a large `SORT` or `HASH JOIN`, SQL Server reserves workspace memory before the query begins. If inaccurate statistics cause SQL Server to overestimate row counts, a single query can request several gigabytes of RAM, starving concurrent queries and causing `RESOURCE_SEMAPHORE` waits.

```sql
SELECT 
    mg.session_id,
    s.login_name,
    mg.request_time,
    mg.grant_time,
    mg.requested_memory_kb / 1024.0 AS requested_mb,
    mg.granted_memory_kb / 1024.0 AS granted_mb,
    mg.used_memory_kb / 1024.0 AS used_mb,
    mg.max_used_memory_kb / 1024.0 AS max_used_mb,
    mg.ideal_memory_kb / 1024.0 AS ideal_mb,
    mg.wait_order,
    qt.text AS sql_text
FROM sys.dm_exec_query_memory_grants mg
INNER JOIN sys.dm_exec_sessions s ON mg.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(mg.sql_handle) qt
ORDER BY mg.requested_memory_kb DESC;
```

### 4.4 Calculating `max server memory`
Never leave `max server memory (MB)` at its default (`2147483647 MB`). Reserve memory for the OS, drivers, backup agents, and thread stacks using the standard sizing baseline:
* Reserve **4 GB** for the OS.
* Reserve **1 GB** for every 4 GB of RAM between 4 GB and 16 GB.
* Reserve **1 GB** for every 8 GB of RAM above 16 GB.

*Example for a 128 GB dedicated SQL Server:* $4 + 3 + 14 = 21\text{ GB}$ reserved for OS/overhead $\rightarrow$ Set `max server memory` to `109568` MB (~107 GB).

```sql
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'max server memory (MB)', 109568;
RECONFIGURE;
```

---

## Chapter 5: I/O Latency, Storage Bottlenecks & Slow Disk Reads/Writes

### 5.1 Storage Latency Thresholds
Storage subsystems are almost always the slowest physical component in a database server. SQL Server tracks cumulative read and write stall times for every database file since the last service restart in `sys.dm_io_virtual_file_stats`.

* **Transaction Log Files (`.ldf`):** Ideal latency is **< 1–5 ms**. Anything consistently above **10 ms** causes `WRITELOG` bottlenecks that cap transaction throughput.
* **Data Files (`.mdf` / `.ndf`):** Ideal latency on NVMe/SSD SANs is **< 5–10 ms**. Sustained latency above **15–20 ms** triggers severe `PAGEIOLATCH_SH` (read) and `PAGEIOLATCH_EX` (write) waits.

### 5.2 Database File-Level I/O Latency Audit
```sql
SELECT 
    DB_NAME(vfs.database_id) AS database_name,
    mf.name AS logical_file_name,
    mf.type_desc AS file_type,
    mf.physical_name,
    vfs.num_of_reads,
    vfs.num_of_writes,
    CASE WHEN vfs.num_of_reads = 0 THEN 0 
         ELSE CAST(vfs.io_stall_read_ms / (1.0 * vfs.num_of_reads) AS DECIMAL(10, 2)) 
    END AS avg_read_latency_ms,
    CASE WHEN vfs.num_of_writes = 0 THEN 0 
         ELSE CAST(vfs.io_stall_write_ms / (1.0 * vfs.num_of_writes) AS DECIMAL(10, 2)) 
    END AS avg_write_latency_ms,
    CAST((vfs.num_of_bytes_read / 1048576.0) AS DECIMAL(12, 2)) AS total_mb_read,
    CAST((vfs.num_of_bytes_written / 1048576.0) AS DECIMAL(12, 2)) AS total_mb_written
FROM sys.dm_io_virtual_file_stats(NULL, NULL) vfs
INNER JOIN sys.master_files mf 
    ON vfs.database_id = mf.database_id AND vfs.file_id = mf.file_id
ORDER BY avg_read_latency_ms DESC, avg_write_latency_ms DESC;
```

### 5.3 Finding Top Disk-Intensive Queries
Before requesting expensive SAN upgrades, verify that unoptimized queries are not flooding storage with unnecessary physical reads:

```sql
SELECT TOP (15)
    qs.total_physical_reads,
    qs.total_physical_reads / qs.execution_count AS avg_physical_reads,
    qs.total_logical_reads,
    qs.execution_count,
    DB_NAME(qt.dbid) AS database_name,
    SUBSTRING(qt.text, (qs.statement_start_offset / 2) + 1,
        ((CASE qs.statement_end_offset 
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE qs.statement_end_offset 
          END - qs.statement_start_offset) / 2) + 1) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
ORDER BY qs.total_physical_reads DESC;
```

### 5.4 Storage & I/O Optimization Strategy
1. **Isolate I/O Workloads:** Place Data files, Transaction Log files, and `tempdb` files on separate physical LUNs/volumes so sequential log writes do not compete with random data reads.
2. **Format Volumes with 64 KB NTFS Allocation Units:** SQL Server reads and writes data in 64 KB extents (eight 8 KB pages). Formatting database volumes with a 64 KB cluster size prevents split I/Os at the filesystem layer.
3. **Enable Instant File Initialization (IFI):** Grant the `Perform Volume Maintenance Tasks` (`SeManageVolumePrivilege`) security policy to the SQL Server service account so data file growth and restores do not waste hours zeroing out disk space.
4. **Apply `PAGE` Compression on Large Read-Heavy Tables:** Page compression reduces disk footprint by 40%–70%, trading a minor amount of CPU for a massive reduction in physical disk I/O and higher Buffer Pool density.

---

# Part II: Indexing, Query Plans & Execution Engine Internals

## Chapter 6: Index Fragmentation, Missing Indexes & Statistics Maintenance

### 6.1 The Truth About Fragmentation on Modern Storage
Logical fragmentation occurs when the logical ordering of index pages no longer matches their physical ordering on disk. While fragmentation heavily penalized spinning hard drives (HDDs), on modern enterprise flash storage (NVMe/SAN), fragmentation primarily hurts performance by reducing **page density** (`avg_page_space_used_in_percent`). Low page density means SQL Server must read twice as many 8 KB pages into memory to retrieve the same number of rows.

### 6.2 Auditing Fragmentation, Missing Indexes, and Unused Indexes
```sql
-- 1. Audit Index Fragmentation & Page Density (Indexes >= 1,000 Pages)
SELECT 
    OBJECT_SCHEMA_NAME(ips.object_id) + '.' + OBJECT_NAME(ips.object_id) AS table_name,
    i.name AS index_name,
    i.type_desc,
    ips.index_depth,
    ips.page_count,
    CAST(ips.avg_fragmentation_in_percent AS DECIMAL(5, 2)) AS fragmentation_pct,
    CAST(ips.avg_page_space_used_in_percent AS DECIMAL(5, 2)) AS page_density_pct
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED') ips
INNER JOIN sys.indexes i 
    ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.page_count >= 1000
  AND ips.index_id > 0
  AND ips.avg_fragmentation_in_percent > 10
ORDER BY ips.avg_fragmentation_in_percent DESC;

-- 2. High-Impact Missing Indexes
SELECT TOP (20)
    DB_NAME(mid.database_id) AS database_name,
    mid.statement AS table_name,
    CAST(migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) * (migs.user_seeks + migs.user_scans) AS BIGINT) AS improvement_measure,
    migs.user_seeks,
    migs.user_scans,
    CAST(migs.avg_user_impact AS DECIMAL(5, 2)) AS avg_impact_pct,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns
FROM sys.dm_db_missing_index_groups mig
INNER JOIN sys.dm_db_missing_index_group_stats migs ON mig.index_group_handle = migs.group_handle
INNER JOIN sys.dm_db_missing_index_details mid ON mig.index_handle = mid.index_handle
WHERE mid.database_id = DB_ID()
ORDER BY improvement_measure DESC;

-- 3. Unused or Write-Heavy Indexes Hurting DML Performance
SELECT 
    OBJECT_SCHEMA_NAME(i.object_id) + '.' + OBJECT_NAME(i.object_id) AS table_name,
    i.name AS index_name,
    i.type_desc,
    ISNULL(ius.user_seeks, 0) + ISNULL(ius.user_scans, 0) + ISNULL(ius.user_lookups, 0) AS total_reads,
    ISNULL(ius.user_updates, 0) AS total_writes,
    ps.row_count
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats ius 
    ON i.object_id = ius.object_id AND i.index_id = ius.index_id AND ius.database_id = DB_ID()
INNER JOIN sys.dm_db_partition_stats ps 
    ON i.object_id = ps.object_id AND i.index_id = ps.index_id
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
  AND i.is_primary_key = 0
  AND i.is_unique_constraint = 0
  AND i.type_desc = 'NONCLUSTERED'
  AND (ISNULL(ius.user_seeks, 0) + ISNULL(ius.user_scans, 0) + ISNULL(ius.user_lookups, 0)) < 100
  AND ISNULL(ius.user_updates, 0) > 10000
ORDER BY total_writes DESC;
```

### 6.3 Maintenance Thresholds & Best Practices
* **Do Not Blindly Rebuild All Indexes:** Rebuilding an index generates massive transaction log volume, consumes heavy CPU/I/O, and flushes execution plans.
* **Standard Thresholds:**
  * `< 10%` fragmentation: Do nothing.
  * `10% – 30%` fragmentation: `ALTER INDEX ... REORGANIZE` (online, minimal log, does not update statistics).
  * `> 30%` fragmentation: `ALTER INDEX ... REBUILD WITH (ONLINE = ON, SORT_IN_TEMPDB = ON, MAXDOP = 4)` (automatically updates index statistics with a full scan).
* **Prioritize Statistics Over Rebuilds:** Outdated statistics are far more destructive to query performance than index fragmentation. Run `UPDATE STATISTICS` nightly on modified tables (using Ola Hallengren's `IndexOptimize` with `@OnlyModifiedStatistics = 'Y'`).

---

## Chapter 7: Parameter Sniffing & Plan Cache Bloat

### 7.1 How Parameter Sniffing Works
When a stored procedure or parameterized query compiles for the first time, SQL Server's Query Optimizer "sniffs" the input parameter values and builds an execution plan tailored to the estimated row count for those specific values. That plan is then stored in the Procedure Cache and reused for all subsequent executions.

If the first execution passes a parameter that returns **5 rows**, SQL Server chooses a `Nested Loops` join with an `Index Seek` + `Key Lookup`. When a subsequent execution passes a parameter for a skewed customer returning **2,000,000 rows**, SQL Server reuses that exact `Nested Loops` plan—performing 2,000,000 random Key Lookups and turning a 2-second query into a 3-minute outage.

### 7.2 Detecting Plan Cache Bloat and Parameter Sniffing
```sql
-- 1. Check Plan Cache Bloat (Single-Use Ad-Hoc Plans)
SELECT 
    objtype AS cache_object_type,
    COUNT(*) AS plan_count,
    SUM(CAST(size_in_bytes AS BIGINT)) / 1048576 AS total_mb,
    SUM(CASE WHEN usecounts = 1 THEN 1 ELSE 0 END) AS single_use_plans,
    SUM(CASE WHEN usecounts = 1 THEN CAST(size_in_bytes AS BIGINT) ELSE 0 END) / 1048576 AS single_use_mb
FROM sys.dm_exec_cached_plans
GROUP BY objtype
ORDER BY total_mb DESC;

-- 2. Find Queries with High Variance Between Min and Max Execution Time (Classic Sniffing Symptom)
SELECT TOP (15)
    DB_NAME(qt.dbid) AS database_name,
    OBJECT_NAME(qt.objectid, qt.dbid) AS procedure_name,
    qs.execution_count,
    qs.min_elapsed_time / 1000.0 AS min_elapsed_ms,
    qs.max_elapsed_time / 1000.0 AS max_elapsed_ms,
    (qs.total_elapsed_time / qs.execution_count) / 1000.0 AS avg_elapsed_ms,
    qs.min_logical_reads,
    qs.max_logical_reads,
    qs.plan_handle
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
WHERE qs.execution_count > 10
  AND qs.max_elapsed_time > (qs.min_elapsed_time * 50)
ORDER BY qs.max_elapsed_time DESC;
```

### 7.3 Remediation Techniques Compared

| Technique | Mechanism | Best Use Case | Drawback |
| :--- | :--- | :--- | :--- |
| **`OPTION (RECOMPILE)`** | Compiles a fresh plan on every single execution using exact runtime values. | Reporting procedures run a few times per minute with wildly varying parameters. | High CPU overhead if executed thousands of times per second. |
| **`OPTIMIZE FOR UNKNOWN`** | Uses average density vector statistics instead of sniffed values. | Uniformly distributed data where an "average" plan works well for all values. | Suboptimal for extreme outliers. |
| **`OPTIMIZE FOR (@p = val)`** | Compiles the plan using a known, representative parameter value. | Ensuring the critical 99% workload never gets poisoned by a rare edge-case parameter. | Requires knowing the dominant data skew. |
| **PSP Optimization (SQL 2022)** | Automatically caches up to 3 distinct plans per query based on parameter cardinality buckets. | Equality predicates on skewed columns in Compatibility Level 160. | Only applies to equality predicates (`=`) in SQL 2022+. |

### 7.4 Eliminating Ad-Hoc Plan Cache Bloat
Enable `optimize for ad hoc workloads` on every production instance. On the first execution of an unparameterized query, SQL Server stores only a tiny ~300-byte stub instead of a multi-megabyte full execution plan, only caching the full plan if the exact query executes a second time.

```sql
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'optimize for ad hoc workloads', 1;
RECONFIGURE;
```

---

## Chapter 8: Query Store Analysis & Plan Regression Remediation

### 8.1 Query Store as a Flight Data Recorder
Introduced in SQL Server 2016 and enabled by default in SQL Server 2022, **Query Store** persists historical execution plans and runtime performance metrics directly inside the user database. Unlike DMVs—which lose all history upon service restart or memory pressure—Query Store lets a DBA travel back in time to pinpoint the exact hour a query regressed and force its previous high-performing plan with a single command.

### 8.2 Auditing Query Store Configuration
```sql
SELECT 
    DB_NAME() AS database_name,
    actual_state_desc,
    readonly_reason,
    current_storage_size_mb,
    max_storage_size_mb,
    query_capture_mode_desc,
    size_based_cleanup_mode_desc,
    stale_query_threshold_days
FROM sys.database_query_store_options;

-- Recommended Production Configuration
ALTER DATABASE [YourDatabase] SET QUERY_STORE = ON;
ALTER DATABASE [YourDatabase] SET QUERY_STORE (
    OPERATION_MODE = READ_WRITE,
    CLEANUP_POLICY = (STALE_QUERY_THRESHOLD_DAYS = 30),
    DATA_FLUSH_INTERVAL_SECONDS = 900,
    MAX_STORAGE_SIZE_MB = 2048,
    INTERVAL_LENGTH_MINUTES = 60,
    SIZE_BASED_CLEANUP_MODE = AUTO,
    QUERY_CAPTURE_MODE = AUTO
);
```

### 8.3 Detecting Regressed Queries
The following script compares query performance over the **last 24 hours** against the **previous 7-day baseline** to isolate queries whose average duration has degraded by more than 200%.

```sql
WITH BaselineStats AS (
    SELECT 
        p.query_id,
        AVG(rs.avg_duration) AS baseline_avg_duration_us,
        AVG(rs.avg_cpu_time) AS baseline_avg_cpu_us,
        SUM(rs.count_executions) AS baseline_executions
    FROM sys.query_store_runtime_stats rs
    INNER JOIN sys.query_store_plan p ON rs.plan_id = p.plan_id
    INNER JOIN sys.query_store_runtime_stats_interval rsi ON rs.runtime_stats_interval_id = rsi.runtime_stats_interval_id
    WHERE rsi.start_time >= DATEADD(DAY, -8, GETUTCDATE())
      AND rsi.start_time < DATEADD(DAY, -1, GETUTCDATE())
    GROUP BY p.query_id
),
RecentStats AS (
    SELECT 
        p.query_id,
        AVG(rs.avg_duration) AS recent_avg_duration_us,
        AVG(rs.avg_cpu_time) AS recent_avg_cpu_us,
        SUM(rs.count_executions) AS recent_executions
    FROM sys.query_store_runtime_stats rs
    INNER JOIN sys.query_store_plan p ON rs.plan_id = p.plan_id
    INNER JOIN sys.query_store_runtime_stats_interval rsi ON rs.runtime_stats_interval_id = rsi.runtime_stats_interval_id
    WHERE rsi.start_time >= DATEADD(DAY, -1, GETUTCDATE())
    GROUP BY p.query_id
)
SELECT TOP (20)
    r.query_id,
    CAST(b.baseline_avg_duration_us / 1000.0 AS DECIMAL(12, 2)) AS baseline_ms,
    CAST(r.recent_avg_duration_us / 1000.0 AS DECIMAL(12, 2)) AS recent_ms,
    CAST(((r.recent_avg_duration_us - b.baseline_avg_duration_us) / NULLIF(b.baseline_avg_duration_us, 0)) * 100 AS DECIMAL(10, 1)) AS degradation_pct,
    r.recent_executions,
    qt.query_sql_text
FROM RecentStats r
INNER JOIN BaselineStats b ON r.query_id = b.query_id
INNER JOIN sys.query_store_query q ON r.query_id = q.query_id
INNER JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
WHERE r.recent_avg_duration_us > (b.baseline_avg_duration_us * 2.0)
  AND r.recent_executions >= 50
ORDER BY (r.recent_avg_duration_us - b.baseline_avg_duration_us) * r.recent_executions DESC;
```

### 8.4 Plan Forcing & Query Store Hints
Once you identify the `query_id` and its historical `plan_id` from `sys.query_store_plan`, stabilize production immediately:

```sql
-- Force a known good execution plan
EXEC sp_query_store_force_plan @query_id = 4821, @plan_id = 9104;

-- Unforce the plan after deploying a permanent index or code fix
EXEC sp_query_store_unforce_plan @query_id = 4821, @plan_id = 9104;

-- SQL Server 2022+: Inject query hints without modifying vendor/application code
EXEC sp_query_store_set_hints @query_id = 4821, @value = N'OPTION (MAXDOP 2, RECOMPILE)';
```

---

## Chapter 9: In-Memory OLTP (Hekaton) Memory & Checkpoint Management

### 9.1 Architectural Differences of In-Memory OLTP
In-Memory OLTP (`MEMORY_OPTIMIZED = ON`) tables do not reside in the standard 8 KB Buffer Pool, nor do they use locks or latches. Instead, rows are stored as contiguous C structs in memory using lock-free multi-version concurrency control (MVCC) and compiled into native C DLLs (`NATIVE_COMPILATION`). Because In-Memory tables cannot spill to disk when RAM fills up, exhausted memory immediately fails all `INSERT` and `UPDATE` operations with `Error 701` or `Error 41805`.

### 9.2 Monitoring Memory Consumers, Hash Buckets, and Checkpoint Files
```sql
-- 1. Memory Allocation per Memory-Optimized Table
SELECT 
    OBJECT_NAME(tms.object_id) AS table_name,
    tms.memory_allocated_for_table_kb / 1024.0 AS table_allocated_mb,
    tms.memory_used_by_table_kb / 1024.0 AS table_used_mb,
    tms.memory_allocated_for_indexes_kb / 1024.0 AS index_allocated_mb,
    tms.memory_used_by_indexes_kb / 1024.0 AS index_used_mb
FROM sys.dm_db_xtp_table_memory_stats tms
ORDER BY table_allocated_mb DESC;

-- 2. Audit Hash Index Bucket Sizing (High avg_chain_length indicates bucket starvation)
SELECT 
    OBJECT_NAME(his.object_id) AS table_name,
    i.name AS index_name,
    his.total_bucket_count,
    his.empty_bucket_count,
    CAST((his.empty_bucket_count * 100.0) / his.total_bucket_count AS DECIMAL(5, 2)) AS empty_bucket_pct,
    his.avg_chain_length,
    his.max_chain_length
FROM sys.dm_db_xtp_hash_index_stats his
INNER JOIN sys.indexes i ON his.object_id = i.object_id AND his.index_id = i.index_id;

-- 3. Audit Checkpoint File Pairs (CFPs) on Disk
SELECT 
    state_desc,
    file_type_desc,
    COUNT(*) AS file_count,
    SUM(file_size_in_bytes) / 1048576.0 AS total_size_mb
FROM sys.dm_db_xtp_checkpoint_files
GROUP BY state_desc, file_type_desc
ORDER BY state_desc;
```

### 9.3 Resource Pool Binding & Durability Governance
* **Bind to a Dedicated Resource Pool:** Always bind any database containing memory-optimized tables to a Resource Governor pool capped at 60%–70% of `max server memory` so runaway In-Memory growth never starves the Buffer Pool.
  ```sql
  CREATE RESOURCE POOL Pool_Hekaton WITH (MAX_MEMORY_PERCENT = 60);
  ALTER RESOURCE GOVERNOR RECONFIGURE;
  EXEC sp_xtp_bind_db_resource_pool 'YourHekatonDB', 'Pool_Hekaton';
  ALTER DATABASE [YourHekatonDB] SET OFFLINE WITH ROLLBACK IMMEDIATE;
  ALTER DATABASE [YourHekatonDB] SET ONLINE;
  ```
* **Choose Appropriate Durability:** Use `DURABILITY = SCHEMA_AND_DATA` for financial/transactional data, and `DURABILITY = SCHEMA_ONLY` for transient session state or ETL staging tables where zero disk logging provides maximum speed.

---

## Chapter 10: Columnstore Index Maintenance & Batch Mode Execution

### 10.1 How Columnstore Indexes Work
Unlike traditional B-Tree rowstore indexes that store all columns of a row together on 8 KB pages, a **Clustered Columnstore Index (CCI)** pivots data vertically into column segments compressed inside **Rowgroups** (ideally `1,048,576` rows per compressed rowgroup).

When small trickle inserts (`< 102,400` rows per batch) hit a Columnstore table, rows land in an uncompressed B-Tree **Deltastore** (`OPEN` rowgroup). Once a Deltastore reaches 1,048,576 rows, it transitions to `CLOSED`, and a background thread called the **Tuple Mover** compresses it into a `COMPRESSED` rowgroup. Deleted rows are not physically removed immediately; they are marked in a **Delete Bitmap**, degrading scan performance until maintenance occurs.

### 10.2 Auditing Rowgroups & Trim Reasons
```sql
SELECT 
    OBJECT_SCHEMA_NAME(rg.object_id) + '.' + OBJECT_NAME(rg.object_id) AS table_name,
    i.name AS index_name,
    rg.partition_number,
    rg.state_desc,
    COUNT(*) AS rowgroup_count,
    SUM(rg.total_rows) AS total_rows,
    SUM(rg.deleted_rows) AS deleted_rows,
    CAST(SUM(rg.deleted_rows) * 100.0 / NULLIF(SUM(rg.total_rows), 0) AS DECIMAL(5, 2)) AS deleted_pct,
    rg.trim_reason_desc
FROM sys.dm_db_column_store_row_group_physical_stats rg
INNER JOIN sys.indexes i ON rg.object_id = i.object_id AND rg.index_id = i.index_id
GROUP BY OBJECT_SCHEMA_NAME(rg.object_id), OBJECT_NAME(rg.object_id), i.name, rg.partition_number, rg.state_desc, rg.trim_reason_desc
ORDER BY table_name, rg.partition_number, rg.state_desc;
```

*Interpreting `trim_reason_desc`:*
* **`NO_TRIM`:** Optimal 1,048,576-row rowgroup.
* **`BULKLOAD`:** Bulk insert batches were smaller than 1,048,576 rows (always load in batches of $\ge 102,400$ rows to bypass the Deltastore).
* **`MEMORY_LIMITATION`:** Insufficient query memory grant forced SQL Server to close rowgroups prematurely.

### 10.3 Targeted Columnstore Maintenance
Instead of rebuilding an entire multi-billion-row table, reorganize with `COMPRESS_ALL_ROW_GROUPS = ON` to merge small fragmented rowgroups and purge deleted rows online:

```sql
-- Compress open/closed deltastores and merge fragmented rowgroups online
ALTER INDEX [CCI_FactSales] ON [dbo].[FactSales] 
REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON);

-- Second pass removes TOMBSTONE rowgroups created during the merge
ALTER INDEX [CCI_FactSales] ON [dbo].[FactSales] REORGANIZE;
```

---

# Part III: High Availability, Disaster Recovery & Data Protection

## Chapter 11: Always On Availability Groups Synchronization & Failover Engineering

### 11.1 Understanding AG Data Movement
In an Always On Availability Group (AG), the Primary replica captures transaction log records in the Log Cache and sends log blocks across the network to each Secondary replica.
* **Send Queue (`log_send_queue_size`):** Log records generated on the Primary that have not yet been sent to the Secondary. High send queues indicate **network bandwidth saturation** or Primary CPU bottlenecks.
* **Redo Queue (`redo_queue_size`):** Log records already hardened to disk on the Secondary that have not yet been replayed into the Secondary's data files. High redo queues indicate **Secondary disk I/O latency**, heavy read-only reporting queries blocking the redo thread (`DIRTY_PAGE_TABLE` / `LCK_M_SCH_M`), or parallel redo contention.

### 11.2 AG Health, Latency & Estimated RTO Diagnostic Script
```sql
SELECT 
    ag.name AS ag_name,
    ar.replica_server_name,
    ars.role_desc,
    ar.availability_mode_desc,
    DB_NAME(drs.database_id) AS database_name,
    drs.synchronization_state_desc,
    drs.synchronization_health_desc,
    drs.is_suspended,
    drs.suspend_reason_desc,
    drs.log_send_queue_size AS log_send_queue_kb,
    drs.log_send_rate AS log_send_rate_kb_sec,
    drs.redo_queue_size AS redo_queue_kb,
    drs.redo_rate AS redo_rate_kb_sec,
    CASE WHEN drs.redo_rate = 0 THEN 0 
         ELSE CAST(drs.redo_queue_size / (1.0 * drs.redo_rate) AS DECIMAL(10, 1)) 
    END AS estimated_redo_rto_seconds
FROM sys.dm_hadr_database_replica_states drs
INNER JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id
INNER JOIN sys.availability_groups ag ON ar.group_id = ag.group_id
INNER JOIN sys.dm_hadr_availability_replica_states ars ON ar.replica_id = ars.replica_id
ORDER BY ag.name, drs.redo_queue_size DESC;
```

### 11.3 Investigating Unexpected Failovers
When an AG fails over unexpectedly, correlate three logs within the exact 2-minute window of the event:
1. **SQL Server Error Log (`sp_readerrorlog`):** Look for `Error 19407` (lease between Availability Group and Windows Server Failover Cluster expired—usually caused by severe OS CPU starvation or VM vMotion stun) or `Error 35206` (connection timeout between replicas).
2. **`AlwaysOn_health` Extended Events Session:** Inspect `availability_replica_state_change` and `error_reported` events.
3. **Windows Failover Cluster Log:** Run PowerShell `Get-ClusterLog -TimeSpan 30 -Destination C:\Temp` to inspect WSFC quorum votes and network heartbeats.

### 11.4 Hardening AG Timeouts & Redo Performance
* **Prevent False Failovers in Virtualized Environments:** Increase `LeaseTimeout` from 20,000 ms to `40000` ms and `SessionTimeout` to `15` seconds if transient SAN snapshots or VM pauses occur.
* **Resolve Parallel Redo Contention:** On high-core Secondary replicas running heavy read workloads, parallel redo threads can contend on `PARALLEL_REDO_TRAN_TURN` latches. If redo queues climb while Secondary CPU is moderate, test disabling parallel redo via Trace Flag `3459`.

---

## Chapter 12: Transaction Log Architecture, `Error 9002` & VLF Management

### 12.1 Why the Transaction Log Fills Up (`Error 9002`)
Every database modification is written sequentially to the Write-Ahead Log (`.ldf`) before data pages are flushed to disk. In `FULL` or `BULK_LOGGED` recovery models, SQL Server **never** truncates inactive Virtual Log Files (VLFs) until a `BACKUP LOG` completes *and* no other subsystem still needs those log records.

### 12.2 Immediate `Error 9002` Triage
```sql
-- 1. Check Log Space Used and the Exact Blocker Preventing Log Truncation
SELECT 
    d.name AS database_name,
    d.recovery_model_desc,
    d.log_reuse_wait_desc,
    CAST(ls.total_log_size_in_bytes / 1048576.0 AS DECIMAL(12, 2)) AS total_log_mb,
    CAST(ls.used_log_space_in_bytes / 1048576.0 AS DECIMAL(12, 2)) AS used_log_mb,
    CAST(ls.used_log_space_in_percent AS DECIMAL(5, 2)) AS used_pct
FROM sys.databases d
CROSS APPLY sys.dm_db_log_space_usage ls
WHERE d.database_id = ls.database_id;

-- 2. Check Oldest Uncommitted Transaction if log_reuse_wait_desc = 'ACTIVE_TRANSACTION'
DBCC OPENTRAN;
```

*Interpreting `log_reuse_wait_desc`:*
* **`LOG_BACKUP`:** No transaction log backup has run recently. Take an immediate `BACKUP LOG`.
* **`ACTIVE_TRANSACTION`:** An open transaction (often an abandoned SSMS window or uncommitted application transaction) is pinning the log head. Identify the SPID via `DBCC OPENTRAN` and evaluate whether to `KILL` it.
* **`AVAILABILITY_REPLICA`:** A Secondary AG replica is disconnected or lagging far behind, preventing the Primary from truncating log records the Secondary still needs.
* **`REPLICATION`:** The Log Reader Agent has stopped or failed to scan the transaction log.

### 12.3 Emergency Mitigation Without Breaking the LSN Chain
**Never** switch a production `FULL` recovery database to `SIMPLE` recovery to clear a full log unless you accept complete loss of point-in-time recoverability until a new `FULL` backup completes. Instead:
1. Run `BACKUP LOG [YourDB] TO DISK = 'N:\EmergencyBackup\YourDB_Emergency.trn' WITH COMPRESSION;`
2. If the backup drive is also full or `ACTIVE_TRANSACTION` prevents truncation, temporarily add a secondary log file on another drive with free space:
   ```sql
   ALTER DATABASE [YourDB] ADD LOG FILE (
       NAME = N'YourDB_TempLog',
       FILENAME = N'E:\TempLog\YourDB_TempLog.ldf',
       SIZE = 4096MB,
       FILEGROWTH = 512MB
   );
   ```
   Once the blocking transaction finishes and normal log backups resume, empty (`DBCC SHRINKFILE (YourDB_TempLog, EMPTYFILE)`) and remove (`ALTER DATABASE [YourDB] REMOVE FILE YourDB_TempLog`) the temporary file.

### 12.4 Virtual Log File (VLF) Fragmentation Audit & Fix
Small autogrowth increments (e.g., `1 MB` or `10%`) create tens of thousands of tiny VLFs, slowing database startup, crash recovery, and AG redo by an order of magnitude. Keep total VLF counts **under 1,000**.

```sql
-- Audit VLF Count per Database (SQL Server 2016 SP2+)
SELECT 
    d.name AS database_name,
    COUNT(li.vlf_sequence_number) AS total_vlfs,
    SUM(CASE WHEN li.vlf_active = 1 THEN 1 ELSE 0 END) AS active_vlfs,
    CAST(SUM(li.vlf_size_mb) AS DECIMAL(12, 2)) AS total_log_size_mb
FROM sys.databases d
CROSS APPLY sys.dm_db_log_info(d.database_id) li
GROUP BY d.name
ORDER BY total_vlfs DESC;

-- Remediation: Shrink fragmented log and pre-size cleanly in 8,192 MB increments
USE [YourDB];
DBCC SHRINKFILE (N'YourDB_log', 1024);
ALTER DATABASE [YourDB] MODIFY FILE (NAME = N'YourDB_log', SIZE = 8192MB, FILEGROWTH = 1024MB);
```

---

## Chapter 13: Backup Throughput, Restore Validation & Corruption Recovery (`DBCC CHECKDB`)

### 13.1 Measuring Backup & Restore Throughput
A backup is worthless if it takes 14 hours to restore during an outage. Monitor live backup/restore progress and historical MB/sec throughput regularly:

```sql
-- 1. Live Backup / Restore Progress & Estimated Completion
SELECT 
    r.session_id,
    r.command,
    DB_NAME(r.database_id) AS database_name,
    CAST(r.percent_complete AS DECIMAL(5, 2)) AS pct_complete,
    DATEADD(MILLISECOND, r.estimated_completion_time, GETDATE()) AS estimated_completion_time,
    r.total_elapsed_time / 60000.0 AS elapsed_minutes,
    r.wait_type
FROM sys.dm_exec_requests r
WHERE r.command IN ('BACKUP DATABASE', 'BACKUP LOG', 'RESTORE DATABASE', 'RESTORE LOG', 'DBCC');

-- 2. Historical Full Backup Throughput (MB/sec)
SELECT TOP (20)
    bs.database_name,
    bs.backup_start_date,
    DATEDIFF(SECOND, bs.backup_start_date, bs.backup_finish_date) AS duration_sec,
    CAST(bs.backup_size / 1048576.0 AS DECIMAL(12, 2)) AS uncompressed_mb,
    CAST(bs.compressed_backup_size / 1048576.0 AS DECIMAL(12, 2)) AS compressed_mb,
    CAST((bs.backup_size / 1048576.0) / NULLIF(DATEDIFF(SECOND, bs.backup_start_date, bs.backup_finish_date), 0) AS DECIMAL(10, 2)) AS throughput_mb_sec
FROM msdb.dbo.backupset bs
WHERE bs.type = 'D'
ORDER BY bs.backup_start_date DESC;
```

### 13.2 High-Throughput Striped Backup Template
For multi-terabyte databases, stripe backups across 4 to 8 files using tuned `BUFFERCOUNT` and `MAXTRANSFERSIZE` parameters and always include `CHECKSUM` to detect page corruption during the backup stream:

```sql
BACKUP DATABASE [EnterpriseDB]
TO 
    DISK = N'\\BackupShare\SQL\EnterpriseDB_Full_01.bak',
    DISK = N'\\BackupShare\SQL\EnterpriseDB_Full_02.bak',
    DISK = N'\\BackupShare\SQL\EnterpriseDB_Full_03.bak',
    DISK = N'\\BackupShare\SQL\EnterpriseDB_Full_04.bak'
WITH 
    COMPRESSION,
    CHECKSUM,
    STATS = 5,
    BUFFERCOUNT = 64,
    MAXTRANSFERSIZE = 4194304; -- 4 MB
```

### 13.3 Corruption Incident Playbook (`Error 823` / `824` / `825`)
* **Error 823:** Hard OS/storage I/O failure—Windows could not read or write the sector at all.
* **Error 824:** Logical consistency failure—Windows read the 8 KB page, but SQL Server detected a bad page checksum or torn page.
* **Error 825:** Read-retry warning—an I/O failed initially but succeeded on retry. Treat `Error 825` as an urgent hardware failure warning!

```sql
-- 1. Inspect Recorded Suspect Pages
SELECT * FROM msdb.dbo.suspect_pages;

-- 2. Run Full Integrity Check
DBCC CHECKDB ([EnterpriseDB]) WITH NO_INFOMSGS, ALL_ERRORMSGS;
```

**Recovery Hierarchy:**
1. **Corruption isolated to a Nonclustered Index:** Drop and recreate the nonclustered index (`DROP INDEX` / `CREATE INDEX`). Zero data loss.
2. **Corruption isolated to a few data pages (Enterprise Edition):** Perform an online **Page Restore** (`RESTORE DATABASE [EnterpriseDB] PAGE = '1:48920' FROM DISK = ...`) followed by log backups up to the current tail. Zero data loss.
3. **Widespread corruption:** Restore from the last known clean Full + Differential + Transaction Log backup chain. **Never** run `DBCC CHECKDB WITH REPAIR_ALLOW_DATA_LOSS` unless no clean backup exists anywhere, and always take a full copy of the corrupted `.mdf`/`.ldf` files first.

---

## Chapter 14: Transactional Replication Latency & Agent Error Remediation

### 14.1 Pinpointing Replication Bottlenecks
Transactional Replication relies on two asynchronous agents:
1. **Log Reader Agent:** Reads marked transactions from the Publisher's transaction log and writes them into `MSrepl_transactions` and `MSrepl_commands` inside the `distribution` database.
2. **Distribution Agent:** Reads commands from `distribution` and applies them to the Subscriber.

Run the following script against the `distribution` database to determine whether commands are piling up because the Distribution Agent is slow or because the Log Reader Agent is stalled:

```sql
USE [distribution];
GO

-- 1. Un-delivered Commands per Publication & Subscriber
SELECT 
    p.publication,
    s.subscriber_db,
    COUNT(c.command_id) AS undelivered_commands
FROM dbo.MSrepl_commands c WITH (NOLOCK)
INNER JOIN dbo.MSpublications p WITH (NOLOCK) ON c.publisher_database_id = p.publisher_id
INNER JOIN dbo.MSsubscriptions s WITH (NOLOCK) ON p.publication_id = s.publication_id AND c.article_id = s.article_id
GROUP BY p.publication, s.subscriber_db
ORDER BY undelivered_commands DESC;

-- 2. Recent Distribution Agent Errors
SELECT TOP (20)
    da.name AS agent_name,
    dh.time,
    dh.runstatus,
    dh.delivery_latency / 1000.0 AS latency_seconds,
    dh.comments
FROM dbo.MSdistribution_history dh WITH (NOLOCK)
INNER JOIN dbo.MSdistribution_agents da WITH (NOLOCK) ON dh.agent_id = da.id
WHERE dh.error_id <> 0
ORDER BY dh.time DESC;
```

### 14.2 Measuring End-to-End Latency with Tracer Tokens
```sql
USE [PublishedDB];
GO
-- Post a tracer token to measure exact Publisher -> Distributor -> Subscriber latency
EXEC sys.sp_posttracertoken @publication = N'Pub_Orders';

-- Wait 15 seconds, then inspect latency breakdown
EXEC sys.sp_helptracertokenhistory @publication = N'Pub_Orders';
```

### 14.3 Resolving Common Replication Errors Without Full Reinitialization
* **`Error 20598` (The row was not found at the Subscriber when applying the replicated command):** Someone deleted or modified rows directly on the Subscriber. Use Microsoft's `tablediff.exe` utility to generate the exact `INSERT`/`UPDATE` T-SQL reconciliation script for the missing rows, apply it on the Subscriber, and the Distribution Agent will resume automatically.
* **Adding a New Article Without Reinitializing All Tables:** Ensure `@immediate_sync` and `@allow_anonymous` are set to `'false'` on the publication (`EXEC sp_changepublication`), add the article (`sp_addarticle`), and run the Snapshot Agent—it will generate snapshot files *only* for the newly added table.

---

## Chapter 15: Disaster Recovery Drills, RPO/RTO Validation & Emergency Failover

### 15.1 Defining RPO and RTO
* **RPO (Recovery Point Objective):** The maximum acceptable data loss measured in time (e.g., `RPO = 0` for Synchronous AGs; `RPO = 15 minutes` for Asynchronous AGs or Log Shipping).
* **RTO (Recovery Time Objective):** The maximum acceptable downtime from disaster declaration until applications are fully operational on the DR site (e.g., `RTO = 15 minutes`).

### 15.2 Pre-Drill DR Readiness Audit
Before executing a DR failover drill, verify that every server-level object missing from user databases exists on the DR instance:
* SQL Server Logins with matching SIDs (`sp_help_revlogin` or `dbatools` `Copy-DbaLogin`).
* SQL Server Agent Jobs, Schedules, Operators, and Database Mail profiles.
* Linked Servers, Credentials, and Server-level Triggers.
* Availability Group Listener DNS registration (`RegisterAllProvidersIP = 0` for legacy clients that do not support `MultiSubnetFailover=True`).

### 15.3 Planned Zero-Data-Loss Failover vs. Unplanned Forced Failover

#### Runbook A: Planned Zero-Data-Loss Failover (Controlled DR Drill)
```sql
-- Step 1: On Primary Replica, switch DR replica to SYNCHRONOUS_COMMIT
ALTER AVAILABILITY GROUP [AG_Prod]
MODIFY REPLICA ON N'SQL-DR-01' WITH (AVAILABILITY_MODE = SYNCHRONOUS_COMMIT);

-- Step 2: Monitor sys.dm_hadr_database_replica_states until synchronization_state_desc = 'SYNCHRONIZED'

-- Step 3: Connect to the DR Replica (SQL-DR-01) and execute clean failover
ALTER AVAILABILITY GROUP [AG_Prod] FAILOVER;
```

#### Runbook B: Emergency Unplanned Forced Failover (`ALLOW_DATA_LOSS`)
When the Primary data center is completely destroyed or unreachable, `ALTER AVAILABILITY GROUP ... FAILOVER` will fail because the Primary cannot coordinate synchronization. Execute a forced failover on the surviving DR node:

```sql
-- Step 1: Connect directly to surviving DR Replica (SQL-DR-01) and force quorum/failover
ALTER AVAILABILITY GROUP [AG_Prod] FORCE_FAILOVER_ALLOW_DATA_LOSS;

-- Step 2: Data movement on any secondary replicas is automatically suspended after forced failover.
-- Resume data movement on secondary databases once surviving replicas reconnect:
ALTER DATABASE [EnterpriseDB] SET HADR RESUME;
```

### 15.4 Executive Post-Drill Sign-Off Template
Document every DR test with objective metrics:
1. **Failover Start Timestamp (UTC):** Exact time failover initiated.
2. **Database Online Timestamp (UTC):** Exact time DR replica accepted read/write connections.
3. **DNS / Application Verification Timestamp (UTC):** Exact time application smoke tests succeeded.
4. **Achieved RTO vs. Target RTO:** e.g., `6 minutes 40 seconds` vs. `15 minutes` target (**PASS**).
5. **Achieved RPO vs. Target RPO:** e.g., `0 seconds` (Synchronized) or `12 seconds` (Async send queue lag) (**PASS**).

---

# Part IV: Operations, Security, Upgrades & Deep Telemetry

## Chapter 16: SQL Server Agent Governance & Automated Alerting

### 16.1 Auditing Failed Jobs and Hung Executions
Silent SQL Agent job failures lead to unexecuted backups, stale statistics, and missed business reports. Query `msdb` daily to audit failures and detect jobs running significantly longer than their historical baseline:

```sql
-- 1. Failed SQL Agent Jobs in the Last 7 Days
SELECT 
    j.name AS job_name,
    jh.step_id,
    jh.step_name,
    msdb.dbo.agent_datetime(jh.run_date, jh.run_time) AS run_datetime,
    jh.run_duration AS duration_hhmmss,
    jh.message AS error_message
FROM msdb.dbo.sysjobhistory jh
INNER JOIN msdb.dbo.sysjobs j ON jh.job_id = j.job_id
WHERE jh.run_status = 0 -- Failed
  AND msdb.dbo.agent_datetime(jh.run_date, jh.run_time) >= DATEADD(DAY, -7, GETDATE())
ORDER BY run_datetime DESC;
```

### 16.2 Configuring Critical Severity & Corruption Alerts
Every production SQL Server must notify the DBA team immediately when Severity 17–25 errors (insufficient resources, hardware/engine failures) or I/O corruption errors (`823`, `824`, `825`) occur:

```sql
USE [msdb];
GO

-- Create DBA Operator
EXEC msdb.dbo.sp_add_operator 
    @name = N'DBA_Team', 
    @enabled = 1, 
    @email_address = N'dba-alerts@yourdomain.com';

-- Configure Alerts for Severity 17-25 and Errors 823, 824, 825
DECLARE @AlertName NVARCHAR(128);
DECLARE @Severity INT = 17;

WHILE @Severity <= 25
BEGIN
    SET @AlertName = N'SEV_' + CAST(@Severity AS NVARCHAR(2)) + N'_Alert';
    EXEC msdb.dbo.sp_add_alert 
        @name = @AlertName, 
        @severity = @Severity, 
        @enabled = 1, 
        @delay_between_responses = 300;
    EXEC msdb.dbo.sp_add_notification 
        @alert_name = @AlertName, 
        @operator_name = N'DBA_Team', 
        @notification_method = 1;
    SET @Severity += 1;
END;

-- Corruption Alerts (823, 824, 825)
EXEC msdb.dbo.sp_add_alert @name = N'Error_823_IO_Failure', @message_id = 823, @severity = 0, @enabled = 1, @delay_between_responses = 60;
EXEC msdb.dbo.sp_add_notification @alert_name = N'Error_823_IO_Failure', @operator_name = N'DBA_Team', @notification_method = 1;

EXEC msdb.dbo.sp_add_alert @name = N'Error_824_Logical_Corruption', @message_id = 824, @severity = 0, @enabled = 1, @delay_between_responses = 60;
EXEC msdb.dbo.sp_add_notification @alert_name = N'Error_824_Logical_Corruption', @operator_name = N'DBA_Team', @notification_method = 1;

EXEC msdb.dbo.sp_add_alert @name = N'Error_825_Read_Retry', @message_id = 825, @severity = 0, @enabled = 1, @delay_between_responses = 60;
EXEC msdb.dbo.sp_add_notification @alert_name = N'Error_825_Read_Retry', @operator_name = N'DBA_Team', @notification_method = 1;
```

---

## Chapter 17: Security Auditing, Failed Logins & Orphaned Users

### 17.1 Auditing Privileged Accounts & Failed Logins (`Error 18456`)
```sql
-- 1. Audit Server-Level Sysadmin & High-Privilege Role Members
SELECT 
    p.name AS login_name,
    p.type_desc,
    p.is_disabled,
    r.name AS server_role
FROM sys.server_role_members srm
INNER JOIN sys.server_principals r ON srm.role_principal_id = r.principal_id
INNER JOIN sys.server_principals p ON srm.member_principal_id = p.principal_id
WHERE r.name IN ('sysadmin', 'securityadmin', 'serveradmin', 'dbcreator')
ORDER BY r.name, p.name;

-- 2. Extract Failed Login Attempts (Error 18456) from Current Error Log
EXEC sys.xp_readerrorlog 0, 1, N'Login failed';
```

*Common `Error 18456` State Codes:*
* **State 5:** Invalid userid (login does not exist).
* **State 6:** Attempt to use a Windows login name with SQL Authentication.
* **State 8:** Password did not match.
* **State 11 / 12:** Valid login, but server access failed (default database offline or inaccessible).
* **State 38:** Database specified in connection string does not exist or user lacks permission to open it.

### 17.2 Detecting and Fixing Orphaned Database Users
When a database is restored to a different SQL Server instance, database users (`sys.database_principals`) retain the Security Identifier (SID) from the source server, which no longer matches the SQL Login's SID (`sys.server_principals`) on the destination server.

```sql
-- Identify Orphaned Users and Generate Modern ALTER USER Remediation Statements
SELECT 
    dp.name AS orphaned_user,
    dp.type_desc,
    'ALTER USER [' + dp.name + '] WITH LOGIN = [' + sp.name + '];' AS remediation_command
FROM sys.database_principals dp
INNER JOIN sys.server_principals sp ON dp.name = sp.name
WHERE dp.type IN ('S', 'U')
  AND dp.sid <> sp.sid
  AND dp.name NOT IN ('dbo', 'guest', 'INFORMATION_SCHEMA', 'sys');
```

### 17.3 Security Hardening Baseline
1. **Disable or Rename `sa`:** Disable the built-in `sa` login (`ALTER LOGIN [sa] DISABLE;`) after confirming named Windows Group `sysadmin` accounts are active.
2. **Enforce Principle of Least Privilege:** Never grant `db_owner` to application service accounts. Grant `db_datareader`, `db_datawriter`, and `EXECUTE` on specific schemas.
3. **Encrypt Data in Transit & at Rest:** Enforce TLS 1.2/1.3 (`Force Encryption = Yes` in SQL Server Configuration Manager) and enable Transparent Data Encryption (TDE) on sensitive production databases.

---

## Chapter 18: Linked Server Performance & Distributed Query Optimization

### 18.1 Why Four-Part Linked Server Queries Perform Poorly
When you write a query joining a local table to a remote table using four-part naming (`[RemoteSRV].[SalesDB].[dbo].[Invoices]`), SQL Server often lacks permission to read remote distribution statistics. Without statistics, the local Query Optimizer assumes the remote table has very few rows—pulling **millions of unfiltered rows** across the network into local `tempdb` to perform a local filter or join (`Remote Scan` instead of `Remote Query`).

### 18.2 Refactoring with `OPENQUERY`
`OPENQUERY` forces the remote server to execute the entire `SELECT` and `WHERE` clause locally on the remote instance, transmitting only the final matching result set across the wire.

```sql
-- ANTI-PATTERN: Four-part naming pulling millions of rows across the network
SELECT l.CustomerName, r.InvoiceTotal
FROM dbo.LocalCustomers l
INNER JOIN [RemoteERP].[FinanceDB].[dbo].[Invoices] r 
    ON l.CustomerID = r.CustomerID
WHERE r.InvoiceDate >= '2026-01-01';

-- OPTIMIZED PATTERN: Push filtering to the remote server via OPENQUERY into a temp table
SELECT *
INTO #RemoteInvoices
FROM OPENQUERY([RemoteERP], '
    SELECT CustomerID, InvoiceTotal
    FROM FinanceDB.dbo.Invoices
    WHERE InvoiceDate >= ''2026-01-01''
');

CREATE CLUSTERED INDEX IX_Temp_CustomerID ON #RemoteInvoices (CustomerID);

SELECT l.CustomerName, r.InvoiceTotal
FROM dbo.LocalCustomers l
INNER JOIN #RemoteInvoices r ON l.CustomerID = r.CustomerID;
```

### 18.3 Linked Server Security & Timeout Governance
* **Never Map Remote Logins to `sa`:** Under Security $\rightarrow$ "For a login not defined in the list above, connections will:", always select **"Not be made"**. Explicitly map only the specific service accounts required.
* **Set Query & Connection Timeouts:** Configure `connection timeout` (`15` seconds) and `query timeout` (`60` seconds) on the Linked Server properties so a hung remote server cannot indefinitely block local application threads.

---

## Chapter 19: SQL Server Upgrades, Migrations & Compatibility Level Tuning

### 19.1 Zero-Surprise Upgrade Architecture
Upgrading SQL Server versions introduces a newer **Cardinality Estimator (CE)** and optimizer rules. While 95% of queries run faster under a modern compatibility level, 5% may experience plan regressions due to changed cardinality assumptions. Microsoft's gold-standard upgrade workflow decouples the **engine upgrade** from the **compatibility level upgrade** using Query Store.

### 19.2 Step-by-Step Safe Upgrade Runbook
1. **Pre-Migration Assessment:** Run Azure Data Studio's **SQL Server Migration Extension** (formerly DMA) against the source instance to flag deprecated T-SQL syntax (e.g., `*=`, `RAISERROR` integer format, `TEXT`/`NTEXT` columns) and breaking changes.
2. **Stage & Cut Over:** Use Backup/Restore, Log Shipping, or Distributed Availability Groups to migrate the database to the new SQL Server 2022 instance.
3. **Keep Legacy Compatibility Level Initially:** Immediately after cutover, keep the database at its old compatibility level (e.g., `130` for SQL 2016) and enable **Query Store** (`OPERATION_MODE = READ_WRITE`) for 3–7 days to capture a complete production workload baseline on the new hardware.
4. **Upgrade Compatibility Level Safely:**
   ```sql
   ALTER DATABASE [EnterpriseDB] SET COMPATIBILITY_LEVEL = 160;
   ```
5. **Monitor & Remediate Regressions:** Use Query Store's *Regressed Queries* report over the next 48 hours. If any critical query regresses under CE 160, force its captured CE 130 plan (`sp_query_store_force_plan`) immediately without rolling back the server upgrade.

### 19.3 Post-Migration Validation Checklist
```sql
USE [EnterpriseDB];
GO
-- 1. Validate data purity (checks for invalid datetime/float values from legacy versions)
DBCC CHECKDB WITH DATA_PURITY, NO_INFOMSGS;

-- 2. Refresh page/row counts
DBCC UPDATEUSAGE (0);

-- 3. Update all statistics with a full scan to populate modern histograms
EXEC sp_updatestats;
```

---

## Chapter 20: Extended Events & Production Telemetry Architecture

### 20.1 Why SQL Server Profiler is Obsolete in Production
Launching the SQL Server Profiler GUI against a busy production server can degrade overall throughput by **15% to 40%** because Profiler streams synchronous rowsets over the network to a client application. **Extended Events (XE)** is SQL Server's lightweight, asynchronous event-handling engine built directly into SQLOS, adding less than 1%–2% overhead even under heavy OLTP workloads.

### 20.2 Creating a Production-Safe Slow Query & Timeout Capture Session
The following session captures any query exceeding **3 seconds (`3,000,000` microseconds)** or any client query timeout (`attention` event), writing asynchronously to rolling 100 MB `.xel` files on disk with automatic memory protection.

```sql
CREATE EVENT SESSION [Capture_Slow_Queries_And_Timeouts] ON SERVER 
ADD EVENT sqlserver.rpc_completed (
    ACTION (
        sqlserver.client_app_name,
        sqlserver.client_hostname,
        sqlserver.database_name,
        sqlserver.session_id,
        sqlserver.sql_text,
        sqlserver.username
    )
    WHERE (
        [duration] >= 3000000 -- 3 seconds in microseconds
        AND [sqlserver].[is_system] = 0
    )
),
ADD EVENT sqlserver.sql_batch_completed (
    ACTION (
        sqlserver.client_app_name,
        sqlserver.client_hostname,
        sqlserver.database_name,
        sqlserver.session_id,
        sqlserver.sql_text,
        sqlserver.username
    )
    WHERE (
        [duration] >= 3000000 -- 3 seconds in microseconds
        AND [sqlserver].[is_system] = 0
    )
),
ADD EVENT sqlserver.attention (
    ACTION (
        sqlserver.client_app_name,
        sqlserver.client_hostname,
        sqlserver.database_name,
        sqlserver.session_id,
        sqlserver.sql_text,
        sqlserver.username
    )
    WHERE ([sqlserver].[is_system] = 0)
)
ADD TARGET package0.event_file (
    SET filename = N'C:\SQLTelemetry\SlowQueries.xel',
        max_file_size = (100), -- 100 MB per file
        max_rollover_files = (5) -- Keep max 500 MB on disk
)
WITH (
    MAX_MEMORY = 4096 KB,
    EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS,
    MAX_DISPATCH_LATENCY = 5 SECONDS,
    STARTUP_STATE = ON
);
GO

-- Start the Extended Events Session
ALTER EVENT SESSION [Capture_Slow_Queries_And_Timeouts] ON SERVER STATE = START;
GO
```

### 20.3 Shredding `.xel` Files into Relational Diagnostics
Use `sys.fn_xe_file_target_read_file` to parse captured XML events into a clean table for root-cause analysis:

```sql
SELECT TOP (50)
    xed.event_data.value('(@timestamp)[1]', 'datetime2') AS event_time_utc,
    xed.event_data.value('(@name)[1]', 'varchar(50)') AS event_name,
    xed.event_data.value('(action[@name="database_name"]/value)[1]', 'sysname') AS database_name,
    xed.event_data.value('(action[@name="username"]/value)[1]', 'sysname') AS username,
    xed.event_data.value('(action[@name="client_hostname"]/value)[1]', 'sysname') AS client_host,
    xed.event_data.value('(data[@name="duration"]/value)[1]', 'bigint') / 1000.0 AS duration_ms,
    xed.event_data.value('(data[@name="cpu_time"]/value)[1]', 'bigint') / 1000.0 AS cpu_ms,
    xed.event_data.value('(data[@name="logical_reads"]/value)[1]', 'bigint') AS logical_reads,
    COALESCE(
        xed.event_data.value('(data[@name="statement"]/value)[1]', 'nvarchar(max)'),
        xed.event_data.value('(data[@name="batch_text"]/value)[1]', 'nvarchar(max)'),
        xed.event_data.value('(action[@name="sql_text"]/value)[1]', 'nvarchar(max)')
    ) AS executed_sql
FROM (
    SELECT CAST(event_data AS XML) AS event_data
    FROM sys.fn_xe_file_target_read_file(N'C:\SQLTelemetry\SlowQueries*.xel', NULL, NULL, NULL)
) AS RawEvents
CROSS APPLY RawEvents.event_data.nodes('event') AS xed(event_data)
ORDER BY event_time_utc DESC;
```