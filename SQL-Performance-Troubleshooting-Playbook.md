
## A Step-by-Step Guide to Identifying, Diagnosing, and Resolving Database Performance Problems

### 100 Real-World Troubleshooting Scenarios - 
### SQL Server 2025 · On-Premises · Hybrid · Azure SQL Database · Managed Instance · Azure VMs

**2026–2027 Professional Edition · 100 Symptom-First SQL Server Troubleshooting Cases**  
**Author:** Ahsan Kabir  
**Coverage:** SQL Server on-premises (including SQL Server 2025), hybrid SQL Server, SQL Server on Azure Virtual Machines, Azure SQL Database, Azure SQL Managed Instance  
**Audience:** SQL Server DBAs, SREs, database developers, performance specialists, enterprise and cloud data architects  
**Working status:** Proposed book blueprint and chapter idea catalog, not the completed manuscript.

> **The operating principle:** Start with the symptom. Capture reliable evidence. Prove the root cause. Make a reversible change. Verify the improvement against a baseline.



## How to use this book during an incident

1. Find the closest **symptom** in the searchable case directory below.
2. Establish scope and severity, record timestamp, application/service, database, build, compatibility level, hosting platform and recent changes.
3. Capture a before-change baseline and safe evidence before changing SQL state. In time-critical incidents, follow the local incident-command process.
4. Execute the **six numbered actions** in the selected case, adapting platform-specific tooling and permissions.
5. Record who approved the mitigation and how it can be reversed; perform necessary application/data-integrity checks after the fix.
6. Close the incident only after verification from SQL metrics **and** business transaction metrics. Escalate if the result is inconclusive.

### Severity and change-safety guidance

- **Observation:** Read-only DMVs, Query Store reports, execution plan review, Azure metrics and suitably filtered Extended Events are preferable first actions. Even diagnostic operations can impose overhead; sample selectively.
- **Low-risk mitigation:** Reduce the frequency of a noncritical job, tune application throttling, or select a tested query-scoped approach, subject to operational approval.
- **Change-controlled actions:** CREATE/DROP INDEX, UPDATE STATISTICS, Query Store plan forcing/unforcing, isolation-level changes, service-tier scale-up, VM/disk/cache modifications and availability-topology changes require validation and rollback.
- **Potentially disruptive actions:** KILL, bulk cache clearing, service restarts, database-wide feature toggles, shrink, rebuilding large indexes and changing synchronous replication should **not** be reflexive first steps.
- **Security:** Respect least privilege, mask customer identifiers and literals in traces/plan exports, and do not publish production SQL text or infrastructure identifiers.
- **Performance metric discipline:** Compare like-for-like request mix and concurrency. A faster single statement is not a win if error rate, p95/p99 latency, write throughput or spend worsens.

### Platform availability reminders

| Tag | Scope | Diagnostic / operational caveat |
|---|---|---|
| ALL | Patterns apply across eligible SQL Server family services | Exact DMVs, permissions, Query Store/XE availability and engine/tier limits differ. |
| SQL | SQL Server on-premises | Instance/OS configuration generally available with sufficient rights. |
| VM | SQL Server on Azure Virtual Machines | Both guest SQL and Azure VM/disks/storage constraints matter. |
| HYB | Hybrid and cross-environment applications | Correlate application/server/network/region latencies, not just SQL timing. |
| DB | Azure SQL Database | No OS/host access; use database-scoped DMVs, Query Store and Azure Monitor; features depend on tier. |
| MI | Azure SQL Managed Instance | More instance capabilities than Azure SQL DB, but still managed; supported update policy matters. |
| SQL25 | SQL Server 2025 / 17.x | Check compatibility 170 and feature prerequisites; do not assume all features are on. |

**Important 2025 feature gates:** OPPO requires compatible product support and database compatibility level **170** with `OPTIONAL_PARAMETER_OPTIMIZATION` enabled. PSP starts at compatibility **160** for eligible query shapes; 2025 includes additional enhancements at **170**. Optimized locking is available in SQL Server 2025 but not on by default; it is enabled by default in Azure SQL Database and in supported MI policies. Check the linked official documentation before enabling or changing any feature.

## Case directory

**Demand ratings:** VH = very high, H = high, E = emerging; these are editorial estimates, **not** measured Google search volume.

### Part I — Incident Triage and Slow Queries

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [001](#case-001) | Every Query Suddenly Becomes Slow | VH | ALL |
| [002](#case-002) | One Query Is Slow While Others Remain Fast | VH | ALL |
| [003](#case-003) | Queries Are Fast in SSMS but Slow in the Application | VH | ALL |
| [004](#case-004) | Intermittent Slowdowns During Peak Business Hours | VH | ALL |
| [005](#case-005) | Performance Collapses Immediately After Deployment | VH | ALL |
| [006](#case-006) | A Dashboard Becomes Slow as Data Grows | H | ALL |
| [007](#case-007) | First Execution After Restart Is Much Slower | H | ALL |
| [008](#case-008) | Deep Pagination Gets Slower on Later Pages | H | ALL |
| [009](#case-009) | Date-Range Searches Ignore an Available Index | VH | ALL |
| [010](#case-010) | A Tiny Query Waits for Seconds Despite Idle CPU | VH | ALL |

### Part II — CPU, Compilation and Parallelism

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [011](#case-011) | SQL Server CPU Stays Near 100 Percent | VH | ALL |
| [012](#case-012) | CPU Spikes Despite Stable Transaction Volume | VH | ALL |
| [013](#case-013) | Unexpected Table Scans Consume Excessive CPU | VH | ALL |
| [014](#case-014) | Ad Hoc SQL Floods the Plan Cache | H | SQL,VM,MI |
| [015](#case-015) | Excessive Parallelism Increases CPU and Waits | H | ALL |
| [016](#case-016) | Scalar Functions Make a Query CPU Bound | H | ALL |
| [017](#case-017) | Statistics Maintenance Triggers New CPU Regressions | H | ALL |
| [018](#case-018) | Frequent Recompiles Saturate CPU | H | ALL |
| [019](#case-019) | High Concurrency Causes Spinlock Contention | E | SQL,VM,MI |
| [020](#case-020) | Virtual Machine CPU Contention Slows SQL Server | H | VM,HYB |

### Part III — Execution Plans, Indexes and Statistics

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [021](#case-021) | A Query Scans Millions of Rows Instead of Seeking | VH | ALL |
| [022](#case-022) | Key Lookups Dominate an Execution Plan | VH | ALL |
| [023](#case-023) | Implicit Conversion Prevents Index Usage | VH | ALL |
| [024](#case-024) | Outdated Statistics Produce Bad Row Estimates | VH | ALL |
| [025](#case-025) | Parameter-Sensitive Plans Cause Unstable Runtime | VH | ALL |
| [026](#case-026) | Cardinality Estimation Gets a Skewed Join Wrong | H | ALL |
| [027](#case-027) | A Missing Covering Index Causes Excessive Reads | VH | ALL |
| [028](#case-028) | Too Many Indexes Make Inserts and Updates Slow | H | ALL |
| [029](#case-029) | The Optimizer Refuses to Use a Filtered Index | H | ALL |
| [030](#case-030) | Columnstore Analytics Runs Slower Than Expected | H | SQL,VM,DB,MI |

### Part IV — Blocking, Deadlocks and Concurrency

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [031](#case-031) | A Blocking Chain Freezes an Entire Application | VH | ALL |
| [032](#case-032) | Deadlock Victim Error 1205 Interrupts Transactions | VH | ALL |
| [033](#case-033) | An Idle Session Holds Locks for Minutes | VH | ALL |
| [034](#case-034) | Lock Escalation Causes Sudden Blocking | H | ALL |
| [035](#case-035) | Readers Block Writers or Writers Block Readers | VH | ALL |
| [036](#case-036) | Serializable Transactions Create a Hotspot | H | ALL |
| [037](#case-037) | Last-Page Insert Contention Slows High-Volume Inserts | H | ALL |
| [038](#case-038) | Application Timeouts Leave Transactions Open | VH | ALL |
| [039](#case-039) | Snapshot Isolation Causes Version Store Pressure | H | ALL |
| [040](#case-040) | Hot-Row Updates Still Serialize Under Optimized Locking | E | SQL25,DB,MI |

### Part V — Memory, Spills and tempdb

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [041](#case-041) | RESOURCE_SEMAPHORE Waits Make Queries Stall | VH | ALL |
| [042](#case-042) | Sort Spills Flood tempdb | H | ALL |
| [043](#case-043) | Hash Join Spills Cause Sudden Slowdowns | H | ALL |
| [044](#case-044) | The Operating System Pressures SQL Server Memory | VH | SQL,VM |
| [045](#case-045) | Plan Cache Bloat Wastes SQL Server Memory | H | SQL,VM,MI |
| [046](#case-046) | One Query Requests an Enormous Memory Grant | VH | ALL |
| [047](#case-047) | Memory Grant Feedback Does Not Stabilize Performance | E | SQL,VM,DB,MI |
| [048](#case-048) | tempdb Allocation Latches Limit Throughput | VH | SQL,VM,MI |
| [049](#case-049) | tempdb Log Growth Interrupts Batch Processing | H | SQL,VM,MI |
| [050](#case-050) | tempdb Metadata Contention Slows Temporary Table Workloads | H | SQL,VM,MI |

### Part VI — Storage, Log Files and I/O Bottlenecks

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [051](#case-051) | PAGEIOLATCH Waits Indicate Slow Reads | VH | ALL |
| [052](#case-052) | WRITELOG Waits Delay Every Commit | VH | ALL |
| [053](#case-053) | Large Transactions Saturate Log Throughput | H | ALL |
| [054](#case-054) | IO_COMPLETION Waits Persist During Data Operations | H | SQL,VM,MI |
| [055](#case-055) | ASYNC_NETWORK_IO Waits Slow Result Delivery | H | ALL |
| [056](#case-056) | File Autogrowth Pauses Production Queries | VH | ALL |
| [057](#case-057) | Too Many Virtual Log Files Slow Recovery | H | SQL,VM,MI |
| [058](#case-058) | Index Maintenance Competes with OLTP Work | H | ALL |
| [059](#case-059) | Backups Consume the I/O Bandwidth Needed by Queries | H | SQL,VM,MI |
| [060](#case-060) | Frequent File Shrinks Trigger Repeat Performance Problems | H | ALL |

### Part VII — Query Store, Extended Events and Wait Forensics

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [061](#case-061) | Query Store Stops Capturing Important Evidence | H | ALL |
| [062](#case-062) | A Forced Plan Becomes Worse as Data Changes | H | ALL |
| [063](#case-063) | A Critical Query Is Missing from Query Store | H | ALL |
| [064](#case-064) | Query-Level Wait Patterns Change After a Release | H | ALL |
| [065](#case-065) | Extended Events Collection Adds Too Much Overhead | H | SQL,VM,MI |
| [066](#case-066) | Deadlock Graphs Are Missing During an Incident | VH | ALL |
| [067](#case-067) | Lifetime Wait Stats Point to the Wrong Bottleneck | H | SQL,VM,MI |
| [068](#case-068) | CXPACKET and CXCONSUMER Are Misinterpreted | H | ALL |
| [069](#case-069) | SOS_SCHEDULER_YIELD Is Misdiagnosed as I/O | H | SQL,VM,MI |
| [070](#case-070) | Resource Governor Limits an Otherwise Healthy Workload | E | SQL,VM,MI |

### Part VIII — Always On, Hybrid Connectivity and Availability

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [071](#case-071) | HADR_SYNC_COMMIT Slows User Transactions | H | SQL,VM,HYB |
| [072](#case-072) | Secondary Replica Redo Queue Keeps Growing | H | SQL,VM,HYB |
| [073](#case-073) | Availability Group Send Queue Creates Data Lag | H | SQL,VM,HYB |
| [074](#case-074) | Read-Only Routing Directs Queries to a Slow Replica | H | SQL,VM,HYB |
| [075](#case-075) | Failover Causes Long Reconnection Times | H | SQL,VM,HYB |
| [076](#case-076) | Synchronous Cross-Region Replicas Raise Commit Latency | H | SQL,VM,HYB |
| [077](#case-077) | Log Shipping Secondary Falls Behind | H | SQL,VM,HYB |
| [078](#case-078) | Distributed Availability Groups Have Unstable Lag | E | SQL,VM,HYB |
| [079](#case-079) | Hybrid Application-to-Database Latency Is Excessive | H | HYB,VM,DB,MI |
| [080](#case-080) | Linked-Server Queries Stall Across Environments | H | SQL,VM,HYB,MI |

### Part IX — Azure SQL Database, Managed Instance and Azure VMs

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [081](#case-081) | Azure SQL Database CPU Reaches Its Compute Limit | VH | DB |
| [082](#case-082) | Azure SQL Database Data I/O Reaches 100 Percent | VH | DB |
| [083](#case-083) | Azure SQL Log Write Percent Stays Saturated | H | DB |
| [084](#case-084) | DTU or vCore Sizing Does Not Match Workload | H | DB |
| [085](#case-085) | Azure SQL Serverless Resume Adds Connection Delay | H | DB |
| [086](#case-086) | One Elastic Pool Database Affects Other Databases | H | DB |
| [087](#case-087) | Managed Instance General Purpose Storage Is Latency Bound | H | MI |
| [088](#case-088) | Managed Instance Reaches Worker or Session Limits | H | MI |
| [089](#case-089) | SQL Server on Azure VM Hits Disk or VM IOPS Limits | VH | VM |
| [090](#case-090) | Azure VM tempdb Storage Configuration Causes Slowdowns | H | VM |

### Part X — SQL Server 2025, Upgrades, Automation and Validation

| Case | Title | Demand | Applies to |
|---:|---|:---:|---|
| [091](#case-091) | A Compatibility-Level Upgrade Regresses Queries | VH | SQL25,DB,MI |
| [092](#case-092) | Optional Parameter Plan Optimization Does Not Engage | E | SQL25,DB |
| [093](#case-093) | Parameter Sensitive Plan Optimization Is Ineffective | H | SQL,VM,DB,MI |
| [094](#case-094) | Optimized Locking Is Disabled or Misconfigured | E | SQL25,DB,MI |
| [095](#case-095) | Dynamic SQL Compilation Storms Reduce Throughput | E | SQL25 |
| [096](#case-096) | Degree of Parallelism Feedback Causes Plan Variability | E | SQL,VM,DB,MI |
| [097](#case-097) | Cardinality Estimation Feedback Is Not Helping | E | SQL,VM,DB,MI |
| [098](#case-098) | Automatic Tuning Recommendations Need Human Review | E | DB,SQL25 |
| [099](#case-099) | AI-Generated Index Advice Harms Write Throughput | E | ALL |
| [100](#case-100) | An Optimization Looks Faster but Fails End-to-End SLAs | H | ALL |

---

# Detailed Resolution Runbooks

Each case contains **one symptom statement and six reproducible investigation/response actions**. The actions are decision aids: do not apply fixes until observations support that root cause.

## Part I — Incident Triage and Slow Queries

<a id="case-001"></a>
### Case 001 — Every Query Suddenly Becomes Slow

**Observed symptom:** Broad application slowdown.  
**Primary starting evidence:** Compare baseline, waits, OS and app telemetry.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Broad application slowdown”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Correlate incident start with SQL waits, OS/VM CPU, disk latency, connection pool, application telemetry and recent changes.
3. **Isolate root cause.** Compare one simple server-side query with its end-to-end application call; identify whether time accrues inside SQL or outside.
4. **Mitigate safely.** Throttle a confirmed runaway workload or revert the most recent problematic release under incident command. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Repair the measured bottleneck: unblock transactions, correct resource pressure, fix network, or tune the responsible statement. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Re-run representative business transactions and confirm p95 latency, timeouts, CPU and waits return to baseline. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.


--
# Case 001 — Every Query Suddenly Becomes Slow

**SQL Performance Troubleshooting Playbook (2026–2027)**  
**A Step-by-Step Guide to Identifying, Diagnosing, and Resolving Database Performance Problems**  
**Author:** Ahsan Kabir  
**Applies to:** SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Managed Instance; Azure SQL Database; hybrid application/database environments.  
**Difficulty:** Intermediate. **Incident priority:** Potentially high. **Demand estimate:** Very High (editorial estimate, not measured search volume).

> **Golden rule:** First determine whether the time is being spent **inside SQL Server** or **outside it**. Then determine whether SQL requests are **running** or **waiting**. Do not change production until evidence supports the change.

## The 9:15 AM production incident

Imagine it's Monday morning, 9:15 AM. You've just opened your first coffee when the application-support engineer calls:

> “Everything is slow. The order screen takes 20 seconds, reports aren't loading, and customers are getting timeouts. SQL Server must be having a problem!”

That last sentence sounds familiar. The database is often the first suspect. Sometimes it is responsible. Other times the culprit is an application deployment, a connection-pool problem, an overloaded host, a network path, storage latency, or an open transaction holding locks.

Our example is **fictional but technically realistic**. The application usually responds in 1.2 seconds, now takes 18.5 seconds, and serves roughly 450 affected users. The slowdown began at 9:12 AM. Our aim is to restore service and understand why, not to perform random tuning.

### Before touching anything: three questions

1. **What changed?** Was there a release, ETL job, failover, data load, backup, antivirus scan, index maintenance job, Azure scaling event, or networking change?
2. **What exactly is slow?** All applications? A single database? Only one application server? Reads, writes, or connection establishment?
3. **Where is time disappearing?** In SQL execution, SQL waits, connection acquisition, network transit, or application-side processing?

**Field note:** If a DBA starts by rebuilding every index, they may add I/O and log pressure to an incident already caused by storage saturation. Resist the urge to “do something” until you know what the thing should be.

## The 60-second decision map

| What you observe | First investigation | Do not assume |
|---|---|---|
| Many requests are blocked by a common session | Blocking chain / open transaction | A deadlock or a missing index is proven |
| CPU utilization is high and SQL requests consume CPU | Expensive queries, compilation, parallelism | More CPU is necessarily the permanent fix |
| `PAGEIOLATCH_%` with rising file-read latency | Storage and read workload | Every latch wait indicates defective storage |
| `WRITELOG` with slow log writes | Transaction log throughput and commit pattern | Log-file shrink will help |
| SQL statements are quick, application calls remain slow | Connection pool, network, API, app host | SQL Server is responsible |
| Azure SQL database resource percentages approach 100% | Service-tier CPU/data/log/worker limits | Increasing service tier is the only fix |

**Important:** A wait type is a clue, not proof. Correlate multiple measurements taken during the incident.

## Step 1 — Confirm and scope the incident

Talk to application support for two minutes, not twenty. Record:

- Incident start time in **UTC** and local time, with timezone noted.
- Affected application(s), database(s), users, and business transaction(s).
- Current application p50/p95 latency and timeout rate versus the same hour yesterday or last week.
- Recent deployments, ETL, jobs, changes, failovers, resource scaling, and backups.
- Whether the problem affects connections, query execution, or response delivery.

### Script 1 — Identify the database and SQL platform

Run this in the affected database. It reads metadata only.

```sql
/* CASE 001 / SCRIPT 1
   PURPOSE: Capture the environment and incident timestamp.
   SAFETY: Read-only. Run in the affected database.
*/
SELECT
    SYSUTCDATETIME() AS observed_utc,
    DB_NAME() AS connected_database,
    @@SPID AS diagnostic_session_id,
    SERVERPROPERTY('ProductVersion') AS product_version,
    SERVERPROPERTY('Edition') AS edition,
    SERVERPROPERTY('EngineEdition') AS engine_edition,
    (SELECT compatibility_level
     FROM sys.databases
     WHERE database_id = DB_ID()) AS compatibility_level;
```

**How to read it:** `observed_utc` gives all teams a consistent clock. `engine_edition` helps identify Azure SQL Database (typically 5) versus Managed Instance (typically 8), but it **cannot tell you whether regular SQL Server is on-premises or on an Azure VM**; confirm the hosting model from infrastructure inventory. The compatibility level matters later if a query plan has regressed.

**Expected decision:** If all databases on a host are slow, suspect a shared instance/VM/infrastructure bottleneck first. If just one application is slow, compare its behavior with other applications using the same database.

## Step 2 — Look at the requests that are slow **right now**

A slow-query report from yesterday is interesting; an active request that is blocking 100 customers is more urgent.

### Script 2 — Current requests and waits

```sql
/* CASE 001 / SCRIPT 2
   PURPOSE: Show active user requests, their waits, and SQL text.
   SAFETY: Read-only. Output may contain sensitive SQL text; protect it.
   PERMISSIONS: SQL Server 2022+ typically requires VIEW SERVER
                PERFORMANCE STATE for server-wide visibility.
   AZURE SQL DB: Visibility is database-scoped and permission/tier-
                 dependent; use VIEW DATABASE STATE or relevant
                 performance-monitoring permissions as documented.
*/
SELECT TOP (25)
    r.session_id,
    s.program_name,
    r.status,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time AS current_wait_ms,
    r.cpu_time AS request_cpu_ms,
    r.total_elapsed_time AS elapsed_ms,
    r.logical_reads,
    LEFT(REPLACE(REPLACE(t.text, CHAR(13), ' '), CHAR(10), ' '), 240)
        AS batch_text_preview
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Important output columns:**

- `elapsed_ms`: wall-clock time since the request began; it is not exclusively CPU time.
- `request_cpu_ms`: CPU accumulated by this request, possibly across parallel workers.
- `wait_type` and `current_wait_ms`: **current** wait, not all waiting since the request began.
- `blocking_session_id`: positive ID points to another SQL session holding a resource; other negative codes require separate interpretation.
- `logical_reads`: pages accessed from the buffer pool; high values can indicate too much work even when disks are fast.

### Example output (illustrative)

| session_id | status | blocker | wait_type | CPU ms | elapsed ms | logical_reads |
|---:|---|---:|---|---:|---:|---:|
| 85 | suspended | 91 | LCK_M_X | 58 | 18410 | 320 |
| 86 | suspended | 91 | LCK_M_X | 41 | 17180 | 270 |
| 102 | running | 0 | NULL | 9020 | 10150 | 817000 |

**Translation into DBA language:** Sessions 85 and 86 are waiting for locks that session 91 appears to hold. Session 102 is doing a great deal of CPU/read work and deserves a separate look. We have **not** established that the database as a whole is CPU-bound, and session 91 may be sleeping and absent from the active-requests list.

**Decision:** If many requests have the same positive blocker, continue with Step 3A. If most active work is expensive CPU work, Step 3B. If neither explains the event, use Steps 3C and 4.

## Step 3A — Investigate the blocking path

### Script 3 — Locate blocking sessions and open transactions

```sql
/* CASE 001 / SCRIPT 3
   PURPOSE: Show blocked requests and the state of their blockers.
   SAFETY: Read-only. Does not end any session or transaction.
*/
SELECT TOP (50)
    r.session_id AS blocked_session_id,
    r.blocking_session_id AS blocker_session_id,
    r.wait_type,
    r.wait_time AS current_wait_ms,
    bs.status AS blocker_session_status,
    bs.open_transaction_count AS blocker_open_transactions,
    bs.last_request_end_time AS blocker_last_request_end_time,
    bs.program_name AS blocker_program
FROM sys.dm_exec_requests AS r
LEFT JOIN sys.dm_exec_sessions AS bs
    ON bs.session_id = r.blocking_session_id
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
```

**Example interpretation:** If blocker 91 is `sleeping` and has `open_transaction_count = 1`, ask the application owner whether an error or timeout left the transaction open. Confirm the blocking chain and locks before concluding that this session is the head blocker.

**Immediate mitigation (requires approval):** Have the application owner commit or roll back a demonstrably abandoned transaction. If that cannot be done, escalation may authorize terminating the specific session, but understand that rollback itself may run for a long time.

**Permanent solution:** Fix application `BEGIN TRAN`/`COMMIT`/`ROLLBACK` handling, error paths, and transaction duration. Avoid letting HTTP request timeouts leave database transactions open. Add a blocked-process monitoring policy if appropriate.

**Never do automatically:** `KILL 91`, restart SQL Server, switch the entire database to a different isolation level, or turn off locking. Those can create more damage than the original incident.

## Step 3B — Investigate a CPU-heavy workload

High CPU is not a tuning instruction. It is a measurement. Find what changed and which queries are responsible.

### Script 4 — Top CPU-consuming cached plans

```sql
/* CASE 001 / SCRIPT 4
   PURPOSE: Find CPU-intensive statements in the plan cache.
   SAFETY: Read-only. Values are cumulative since the plan entered
           cache, not necessarily CPU consumed during this incident.
*/
SELECT TOP (10)
    qs.execution_count,
    CAST(qs.total_worker_time / 1000.0 AS decimal(18,1))
        AS total_cpu_ms,
    CAST(qs.total_worker_time /
         NULLIF(qs.execution_count, 0) / 1000.0 AS decimal(18,1))
        AS avg_cpu_ms,
    CAST(qs.total_logical_reads * 1.0 /
         NULLIF(qs.execution_count, 0) AS decimal(18,1))
        AS avg_logical_reads,
    qs.last_execution_time,
    LEFT(REPLACE(REPLACE(t.text, CHAR(13), ' '), CHAR(10), ' '), 240)
        AS batch_text_preview
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_worker_time DESC;
```

**How to read it:** A high `total_cpu_ms` can come from one expensive query or a cheap query executed millions of times. `avg_cpu_ms` and `execution_count` distinguish those cases. If average logical reads grew after a deployment, inspect the execution plan for scans, estimate errors, implicit conversions, spills, or parameter sensitivity.

**Immediate mitigation:** Under incident control, pause a confirmed runaway report/ETL workload or revert a documented bad release. Avoid killing the largest CPU session just because its number is high; it might be a legitimate critical batch.

**Permanent solution:** Tune the statement against representative data and parameters. Correct a measured indexing/statistics/plan issue. Consider compute scaling only when measured demand and platform limits justify it.

## Step 3C — Use Query Store to check *when* a query got slow

Query Store is especially useful when a problem began after a deployment, but it only helps when it captured the relevant workload and has sufficient retention. Results are from completed/recorded executions; a still-running query might not have appeared yet.

### Script 5 — Recent high-duration Query Store statements

```sql
/* CASE 001 / SCRIPT 5
   PURPOSE: Find expensive queries recorded during the last hour.
   SAFETY: Read-only. Execute in the affected database.
   NOTE: Runtime statistics are aggregated by intervals. Filtering
         last_execution_time can include work from an overlapping
         interval. This is not a precise incident-only CPU total.
*/
SELECT TOP (10)
    q.query_id,
    SUM(rs.count_executions) AS recorded_executions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,1)) AS weighted_avg_duration_ms,
    CAST(
        SUM(rs.avg_cpu_time * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,1)) AS weighted_avg_cpu_ms,
    MAX(rs.last_execution_time) AS last_execution_utc,
    MAX(CONVERT(nvarchar(240), qt.query_sql_text)) AS statement_preview
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
JOIN sys.query_store_plan AS p
    ON p.query_id = q.query_id
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
WHERE rs.last_execution_time >= DATEADD(HOUR, -1, SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY q.query_id
ORDER BY weighted_avg_duration_ms DESC;
```

**How to read it:** Compare against the same query's healthy period using Query Store's built-in **Regressed Queries**, **Top Resource Consuming Queries**, and **Query Wait Statistics** reports. If duration worsened precisely when a plan changed, inspect both plans. Never force an old plan on faith; first consider data skew, index changes, and the risks of plan forcing.

## Step 4 — Check the shared resource layer

Sometimes no single query is at fault. Many ordinary queries may be competing for a saturated CPU, log, or data I/O allowance. Check SQL metrics together with **OS/VM, Azure Monitor, and application monitoring**. No T-SQL statement can reliably prove end-to-end network or application latency by itself.

### Script 6A — Azure SQL Database resource pressure

**Azure SQL Database only; do not run on Managed Instance.**

```sql
/* CASE 001 / SCRIPT 6A
   PURPOSE: Spot Azure SQL Database CPU/data/log/worker pressure.
   SAFETY: Read-only. Approximately 15-second samples; about 1 hour.
*/
SELECT TOP (20)
    end_time AS sample_end_utc,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**How to read it:** Values near 100% indicate proximity to the **service tier's allowance**, not the physical server's total capacity. If `avg_log_write_percent` is repeatedly near its limit during the slowdown, inspect transaction/write volume and log-intensive batches before deciding to scale.

### Script 6B — Azure SQL Managed Instance resource pressure

**Azure SQL Managed Instance only.** Data may appear with a reporting delay; compare against Azure Monitor for incident-level detail.

```sql
/* CASE 001 / SCRIPT 6B
   PURPOSE: View recent Managed Instance CPU telemetry.
   SAFETY: Read-only. Managed Instance-specific catalog view.
*/
SELECT TOP (20)
    end_time AS sample_end_utc,
    avg_cpu_percent
FROM sys.server_resource_stats
ORDER BY end_time DESC;
```

**On-premises SQL Server / SQL Server on Azure VM:** Use CPU, memory pressure, disk latency, and networking metrics from the host and hypervisor. Azure VM environments also need VM and disk throughput/IOPS limit checks. Do not treat a SQL wait as a substitute for host telemetry.

### Script 7 — Measure database-file latency over a short sample

This small read-only sampling script creates **one session-local temporary table**; it does not alter the user database. Run during representative load. Ten seconds may be too short for a quiet system; repeat or extend the observation if needed.

```sql
/* CASE 001 / SCRIPT 7
   PURPOSE: Compare file I/O counters across a 10-second interval.
   SAFETY: Reads DMV counters; writes only to a #temp table.
*/
DROP TABLE IF EXISTS #io_start;

SELECT file_id,
       num_of_reads,
       io_stall_read_ms,
       num_of_writes,
       io_stall_write_ms
INTO #io_start
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL);

WAITFOR DELAY '00:00:10';

SELECT
    f.name AS database_file,
    v.num_of_reads - b.num_of_reads AS interval_reads,
    CAST((v.io_stall_read_ms - b.io_stall_read_ms) * 1.0 /
         NULLIF(v.num_of_reads - b.num_of_reads, 0)
         AS decimal(12,2)) AS read_latency_ms,
    v.num_of_writes - b.num_of_writes AS interval_writes,
    CAST((v.io_stall_write_ms - b.io_stall_write_ms) * 1.0 /
         NULLIF(v.num_of_writes - b.num_of_writes, 0)
         AS decimal(12,2)) AS write_latency_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL) AS v
JOIN #io_start AS b ON b.file_id = v.file_id
JOIN sys.database_files AS f ON f.file_id = v.file_id;

DROP TABLE #io_start;
```

**How to read it:** A persistently slow log file alongside `WRITELOG` waits suggests investigating log throughput and commit patterns. Slow data-file reads alongside `PAGEIOLATCH_%` waits can indicate a read I/O bottleneck. Do not apply universal “good/bad” latency thresholds without understanding workload, file type, tier limits, and the baseline; samples with only a few operations can mislead.

## Step 5 — Isolate the application from SQL Server

This is where a DBA sometimes saves the day by **not** changing SQL Server.

### Script 8 — Confirm simple database responsiveness

```sql
/* CASE 001 / SCRIPT 8
   PURPOSE: Basic connectivity/round-trip check only.
   SAFETY: Read-only; extremely low overhead.
   WARNING: A fast SELECT here does NOT prove the application query
            or the database is healthy under production load.
*/
SELECT
    SYSUTCDATETIME() AS server_utc,
    DB_NAME() AS database_name;
```

Next, identify one **approved, representative, read-only** application statement and execute it in a controlled diagnostic session with realistic parameter values, security context and SET options. If the query is costly, do this in a representative staging environment instead of repeating it during the incident.

```sql
/* OPTIONAL: Only around a reviewed, representative SELECT.
   These SET options report CPU/elapsed time and logical I/O in SSMS.
   Do not copy a production DML statement into this test.
*/
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Insert an APPROVED parameterized SELECT from your workload here.
-- Compare its SQL-side time with the application's end-to-end time.

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**Interpretation:** If SQL-side execution stays near 50 ms while the application endpoint takes 8 seconds, compare the request's connection-pool wait, client fetch time, serialization, downstream calls, app-server CPU/GC, and network latency. Be careful: SSMS and the application may use different parameters, cached plans, SET options, result-set consumption patterns or security contexts.

## Step 6 — Choose the fix that matches the evidence

| Proven observation | Safe containment | Permanent correction | Required verification |
|---|---|---|---|
| Blocking chain behind abandoned transaction | Coordinate a controlled commit/rollback or approved session termination | Fix transaction/error handling; shorten transactions | No sustained blocking; correct transaction outcomes |
| New deployment changed a query plan | Approved rollback or limited workload isolation | Correct query, stats, index, or plan regression after testing | CPU, reads, duration, writes, and p95 latency improve |
| Heavy report or ETL saturates CPU | Pause or throttle the **confirmed** noncritical workload | Schedule workload; optimize query; adjust capacity if justified | Peak CPU, user latency, and batch completion remain acceptable |
| Excessive log writes | Reduce or reschedule write-heavy batch | Fix transaction batching; right-size log/storage tier | Lower log latency/pressure; commit throughput recovers |
| Cloud database hits resource allowance | Approved temporary scale-up when necessary | Optimize workload and right-size for sustained demand | No new tier saturation; cost and p95 recorded |
| SQL is healthy; app is slow | Route issue to app/network owners with evidence | Fix pool, network, retry storms, API, or downstream dependency | End-to-end p95 and error rate return to baseline |

### Production change guardrails

Before executing a change, record owner/approval, precise change, expected benefit, potential adverse impact, rollback procedure, and monitoring trigger. A mitigation is **not** the same as a permanent fix. Avoid blanket `DBCC FREEPROCCACHE`, server restarts, indiscriminate index rebuilds, and speculative global configuration changes.

## Step 7 — Verify the fix, not just the symptom

The problem is not solved simply because a page loaded quickly once. Re-run representative business transactions and confirm the system stays healthy at normal concurrency.

| Metric | Before (illustrative) | After (illustrative) | Interpretation |
|---|---:|---:|---|
| Application p95 latency | 18.5 seconds | 1.3 seconds | Near the 1.2-second healthy baseline |
| Requests blocked > 5 sec | 32 | 0 | Blocking eliminated during observation |
| Timeouts per minute | 26 | 0 | Customer impact stopped |
| SQL instance CPU | 44% | 42% | CPU was not the root cause in this example |
| Open transaction on blocker 91 | 1 | 0 | Transaction closed after application-team review |

**Case conclusion:** In this illustrative version, a connection had left a transaction open, blocking many ordinary queries. The emergency solution was an approved rollback of the confirmed abandoned transaction. The permanent fix was to repair application transaction handling. CPU hardly changed—proof that restarting the server or adding CPU would not have solved the real problem.

### Closure checklist

- [ ] Normal business transactions and write operations pass validation.
- [ ] App p95/p99 and timeout rates are back within their established baselines.
- [ ] Blocking, query CPU, reads, file latency, and resource utilization agree with the proposed explanation.
- [ ] The suspected change is supported by evidence, not coincidence.
- [ ] Mitigation, permanent fix, owner, rollback, and incident timeline are recorded.
- [ ] Monitoring and alert thresholds are improved for early detection.

## Instructor's final note

> When everything is slow, don't start tuning everything. Start measuring **where the time went**. Most production incidents are solved faster when a DBA asks one disciplined question at a time.

The most valuable DBA isn't necessarily the person who types the fastest SQL. It's the person who can explain, calmly and convincingly, **why this particular SQL statement or infrastructure change will resolve this particular incident**.

## Supported platforms and caveats

| Platform | Appropriate first steps | Important caveat |
|---|---|---|
| SQL Server on-premises | Scripts 1–5, 7–8 plus OS metrics | Instance-level DMV visibility requires privileges; SQL Server 2022+ changes performance permissions |
| SQL Server on Azure VM | Scripts 1–5, 7–8 plus Azure Monitor VM/disk metrics | On-prem-style engine DMVs apply, but VM/disk limits also matter |
| Azure SQL Managed Instance | Scripts 1–5, 6B, 7–8 as permitted | `sys.server_resource_stats` is MI-specific; management access differs from SQL Server |
| Azure SQL Database | Scripts 1–5, 6A, 7–8 as permitted | Visibility is database-scoped; use `sys.dm_db_resource_stats`, not MI resource view |
| Hybrid application/database | Database scripts plus app/API/network traces | A T-SQL-only investigation cannot measure the full application path |

## Microsoft Learn references (checked November 2026)

- [Troubleshoot slow-running queries](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-slow-running-queries)
- [Troubleshoot slow SQL Server performance across all queries](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-entire-sqlserver-slow)
- [Monitor Azure SQL Database with DMVs](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-with-dmvs)
- [Understand and resolve Azure SQL Database blocking](https://learn.microsoft.com/en-us/azure/azure-sql/database/understand-resolve-blocking)
- [Query Store performance tuning](https://learn.microsoft.com/en-us/sql/relational-databases/performance/tune-performance-with-the-query-store)
- [Azure SQL Database resource statistics](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-resource-stats-azure-sql-database)
- [Azure SQL Managed Instance server resource statistics](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-resource-stats-azure-sql-database)

**Editorial note:** All SQL samples are intended as diagnostic examples and must be tested against the target platform, version, permissions and workload. Example outputs and incident metrics are fictional; no production change has been performed or verified on an actual server.

--

<a id="case-002"></a>
### Case 002 — One Query Is Slow While Others Remain Fast

**Observed symptom:** One endpoint has high latency.  
**Primary starting evidence:** Query Store, actual plan and query-level waits.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“One endpoint has high latency”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Retrieve the affected query_id and before/after plans from Query Store; capture actual plan in a safe test environment.
3. **Isolate root cause.** Compare parameter values, actual versus estimated rows, reads, CPU time and query-level waits against a healthy execution.
4. **Mitigate safely.** If a known-good plan exists, consider temporary Query Store forcing with monitoring and a clear unforce plan. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite non-SARGable predicates, correct estimates, update targeted statistics or add a benchmarked index. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check elapsed time, CPU, logical reads and row correctness across typical and outlier parameters. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

---

> **Golden rule:** When *one query* gets slow while everything else stays fast, don't tune the whole server. Find the statement, compare it with its own healthy history, and change only what the evidence supports.

## The 10:05 AM order-history mystery

It's Tuesday at 10:05 AM. The application support team calls:

> “Checkout is fine. Login is fine. Customers can browse products. But the **Order History** page sometimes takes 12 seconds. Yesterday it was almost instant. Can you increase SQL Server memory?”

You could answer, “Sure, I’ll order more memory, and perhaps a new coffee machine.” But a server-wide change is a poor response to one slow endpoint. If most queries are healthy, ask what makes **this one** different.

Our example is **fictional but technically realistic**. The `GET /api/orders/history` endpoint usually returns in **180 ms** at the application p95. At 9:55 AM its p95 jumped to **12.4 seconds**. Checkout and product search remain within their SLAs. SQL Server CPU is not saturated. Some customers are much slower than others.

**What we suspect initially:** A query execution plan regression, perhaps aggravated by skewed parameter values. That is a hypothesis, not yet a diagnosis. Other credible explanations include one missing or unusable index, stale row estimates, blocking, spills, an application change, or a slow downstream dependency.

### The three questions that matter first

1. **Which exact SQL statement powers the endpoint?** An endpoint may execute multiple statements. Capture a request/correlation ID and ask for the SQL text, stored procedure name, or database query identifier.
2. **Was it ever fast?** Compare the same statement, parameter distribution, and business volume during a healthy period.
3. **Where is the extra time?** Compare application elapsed time with SQL duration, CPU, logical reads, waits, and plan shape.

**Field note from the DBA trenches:** A 12-second query is not necessarily “bad SQL.” It may be an excellent plan for 50 rows and an awful plan for five million. The optimizer does not read minds; it chooses plans from statistics and the compilation context available to it.

## The 60-second decision map

| Evidence from the affected statement | Strong next question | What not to assume |
|---|---|---|
| Same query ID, new plan ID, big duration jump | Did a plan regression occur? | The new plan must be wrong for *all* parameter values |
| Same plan ID, larger row counts/read volume | Did data distribution or workload change? | A plan change is required to explain the slowdown |
| High `avg_logical_io_reads` | Scan, lookups, spills, or simply larger results? | A missing-index suggestion is automatically safe |
| Low CPU relative to duration, high lock waits | Is this query blocked? | All slow queries need new indexes |
| Similar SQL duration, much slower API response | Is time in serialization, connection pooling, or network? | SQL Server is the bottleneck |
| One parameter value slow, another fast | Are estimates or parameter-sensitive plans involved? | `OPTION (RECOMPILE)` is universally the best fix |

### How to use this case

Most scripts below are **read-only**. Run them **in the affected user database**, not `master`. Replace marked example query IDs, dates, object names, and application search terms. The optional plan-forcing commands are deliberately **commented out** so the chapter cannot accidentally apply a production change when pasted into SSMS.

**Permissions:** On SQL Server 2022/2025, accessing database performance Query Store views generally requires `VIEW DATABASE PERFORMANCE STATE`; earlier releases commonly use `VIEW DATABASE STATE`. Azure visibility depends on role, database, service tier, and permissions. SQL text and plans can contain sensitive information—handle outputs accordingly.

---

## Step 1 — Confirm the symptom and protect the baseline

First, ask for the endpoint name, a request ID, the start of the regression (in UTC), example fast and slow customer IDs if permitted, and the normal versus current p50/p95 latency. Record whether a deployment, statistics refresh, index change, parameter distribution shift, or database compatibility-level change occurred.

| Measure | Healthy period | Incident period | Where captured |
|---|---:|---:|---|
| `GET /api/orders/history` p95 | 180 ms | 12,400 ms | APM / application logs |
| SQL duration per execution | ~140 ms | ~11,900 ms | Query Store / measured execution |
| Other API endpoints | Normal | Normal | APM |
| SQL Server CPU | Normal | Normal | SQL / host / Azure metrics |

*All numbers in this chapter are illustrative training values.*

### Script 1 — Verify which database and version you're investigating

```sql
/* CASE 002 / SCRIPT 01
   PURPOSE: Capture database/platform and diagnostic UTC timestamp.
   SAFETY: Read-only. Run inside the affected user database.
   NOTE: EngineEdition does not distinguish SQL Server on-prem
         from SQL Server running on an Azure virtual machine.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    @@SPID AS DiagnosticSessionId,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition,
    d.compatibility_level AS CompatibilityLevel
FROM sys.databases AS d
WHERE d.database_id = DB_ID();
```

**How to read it:** You need the affected database and its compatibility level, not just the name of the production server. Query Store IDs are **database-local**, and optimizer behaviors depend partly on database compatibility and configuration. Azure SQL Database typically reports engine edition `5`; Azure SQL Managed Instance reports `8`.

### Script 2 — Check whether Query Store has useful history

```sql
/* CASE 002 / SCRIPT 02
   PURPOSE: Check current Query Store status and capture policy.
   SAFETY: Read-only. Run in affected database.
*/
SELECT
    actual_state_desc,
    desired_state_desc,
    query_capture_mode_desc,
    wait_stats_capture_mode_desc,
    current_storage_size_mb,
    max_storage_size_mb,
    readonly_reason
FROM sys.database_query_store_options;
```

**How to read it:** `READ_WRITE` means Query Store can continue collecting. `READ_ONLY` may mean historical data exists but current events are not being stored as you expect. `OFF` or a capture policy excluding your statement means a missing query is not proof that it never ran. Wait statistics require an enabled capture mode. **Do not clear or reset Query Store during incident analysis.** If there is no usable history, move to current-request monitoring and a controlled test.

---

## Step 2 — Identify the slow SQL statement

Suppose the application developer tells you the stored procedure is `dbo.usp_GetCustomerOrders`. That helps, but it doesn't tell you whether the stored procedure contains one slow statement or ten. Query Store tracks the statements it captures and associates plans with **query IDs**. We want the statement associated with the slow request.

### Script 3 — Locate the query ID from a recognizable SQL fragment

```sql
/* CASE 002 / SCRIPT 03
   PURPOSE: Search Query Store for candidate SQL text/query IDs.
   SAFETY: Read-only.
   ACTION: Replace the text fragment with one distinctive to
           the real query. Search inside the affected database.
   TIP: If a procedure has many statements, confirm the *right*
        query_id using its plan, timing, and application evidence.
*/
DECLARE @SearchText nvarchar(200) = N'%dbo.Orders%';

SELECT TOP (25)
    q.query_id,
    q.object_id,
    OBJECT_SCHEMA_NAME(q.object_id) AS ObjectSchema,
    OBJECT_NAME(q.object_id) AS ObjectName,
    q.query_hash,
    LEFT(qt.query_sql_text, 1200) AS SQLTextPreview
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE qt.query_sql_text LIKE @SearchText
ORDER BY q.query_id DESC;
```

**How to read it:** The result may contain several candidates, including different context settings or variations of the statement. Verify the SQL text and query behavior before choosing a query ID. A changed SQL statement can become **a different query ID**; in that case, compare equivalent old and new statements rather than assuming one ID contains the full history.

**Example investigation note:** We identified query ID **1832** as the order-history statement. The number is a fictional placeholder; on your server it will be different.

### Script 4 — Check whether the slow statement is active right now

```sql
/* CASE 002 / SCRIPT 04
   PURPOSE: Observe current requests in this database.
   SAFETY: Read-only. Does NOT run the slow query again.
   NOTE: This is a snapshot; repeat or use application telemetry
         if the statement finishes between your samples.
*/
SELECT TOP (20)
    r.session_id,
    r.status,
    r.wait_type,
    r.blocking_session_id,
    r.cpu_time AS CPU_ms,
    r.total_elapsed_time AS Elapsed_ms,
    r.logical_reads,
    LEFT(t.text, 1500) AS BatchTextPreview
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.database_id = DB_ID()
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**What does it mean?** One active request may show high elapsed time but little CPU because it is **waiting**. Another may show high CPU and logical reads. Neither pattern proves a bad plan by itself. Use Query Store for history and a controlled actual plan for deeper diagnosis.

---

## Step 3 — Compare the query against its healthy history

This is the heart of the case. Instead of comparing the problem query to every other query on the server, compare it to **itself**—before and after the regression.

### Script 5 — Compare Query Store execution statistics by plan and time window

```sql
/* CASE 002 / SCRIPT 05
   PURPOSE: Compare old versus recent plan performance.
   SAFETY: Read-only.
   PREP: Replace 1832 with the correct Query Store query_id.
   WINDOW: Last 24 hours, splitting the last 2 hours as Recent.

   IMPORTANT:
   - Query Store duration and CPU averages are MICROSECONDS;
     divide by 1000 for milliseconds.
   - Weighted means use execution counts, NOT a simple average
     of the averages from each stats interval.
   - Active intervals can contain multiple rows, intentionally
     included in SUMs.
   - Interval boundaries can blur an exact incident start time.
*/
DECLARE @QueryId bigint = 1832;  -- REPLACE
DECLARE @SplitUTC datetimeoffset =
    TODATETIMEOFFSET(DATEADD(HOUR, -2, SYSUTCDATETIME()), '+00:00');
DECLARE @StartUTC datetimeoffset =
    TODATETIMEOFFSET(DATEADD(HOUR, -24, SYSUTCDATETIME()), '+00:00');

SELECT
    CASE WHEN i.start_time < @SplitUTC
         THEN 'Before (within 24 h)' ELSE 'Recent (last 2 h)' END
         AS ComparisonWindow,
    p.plan_id,
    p.is_forced_plan,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,2)) AS AvgDuration_ms,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,2)) AS AvgCPU_ms,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0  -- Regular/completed executions
  AND i.start_time >= @StartUTC
GROUP BY
    CASE WHEN i.start_time < @SplitUTC
         THEN 'Before (within 24 h)' ELSE 'Recent (last 2 h)' END,
    p.plan_id,
    p.is_forced_plan
ORDER BY ComparisonWindow, p.plan_id;
```

**Example output (fictional):**

| Period | Plan | Runs | Avg duration | Avg CPU | Avg logical reads |
|---|---:|---:|---:|---:|---:|
| Before | 701 | 1,480 | 145 ms | 95 ms | 230 pages |
| Recent | 744 | 320 | 11,700 ms | 8,900 ms | 84,000 pages |

**Pause and interpret:** Query ID 1832 now uses plan 744, and average logical reads increased dramatically. That's strong evidence of a **plan-associated regression**. But the data alone cannot say whether the change is caused by parameter values, data volume, statistics, a different index, or something else. The first plan may have disappeared from the result because the window excludes its executions; Query Store retention can also limit history.

**Instructor's tip:** Don't compare averages from 50 tiny executions to a new period containing only one giant customer. Inspect **parameter mix, output row counts, and high-percentile latency** before declaring the plan universally bad.

### Script 6 — Retrieve Query Store plan status and XML

```sql
/* CASE 002 / SCRIPT 06
   PURPOSE: Open old/new stored plan XML and forcing status.
   SAFETY: Read-only. Query Store holds COMPILED/ESTIMATED plans;
           this is NOT an actual runtime execution plan.
*/
DECLARE @QueryId bigint = 1832; -- REPLACE

SELECT
    p.query_id,
    p.plan_id,
    p.is_forced_plan,
    p.force_failure_count,
    p.last_force_failure_reason_desc,
    p.last_execution_time,
    TRY_CONVERT(xml, p.query_plan) AS QueryPlanXML
FROM sys.query_store_plan AS p
WHERE p.query_id = @QueryId
ORDER BY p.plan_id;
```

Open each XML in SSMS. Compare **index seek versus scan**, join choice, estimated rows, implicit conversions, and the presence of expensive sort/hash operators. Query Store retains *compiled plans*, not the actual row counts observed by an execution. A compelling plan comparison explains *what changed*, not automatically *why*.

**Field note:** A scan is not inherently evil. Reading an entire small table can be cheaper than random lookups. Ask whether the scan is reasonable **for the number of rows returned**.

---

## Step 4 — Check query-level waits and parameter differences

### Script 7 — Find the query's main wait categories

```sql
/* CASE 002 / SCRIPT 07
   PURPOSE: Summarize Query Store waits for the affected query.
   SAFETY: Read-only.
   REQUIREMENT: Query Store wait capture enabled and supported.
   NOTE: Wait time is aggregated by interval/plan/category.
         Parallelism can make worker waits unlike wall-clock time.
*/
DECLARE @QueryId bigint = 1832;  -- REPLACE
DECLARE @StartUTC datetimeoffset =
    TODATETIMEOFFSET(DATEADD(HOUR, -2, SYSUTCDATETIME()), '+00:00');

SELECT TOP (15)
    p.plan_id,
    ws.wait_category_desc,
    SUM(ws.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_plan AS p
JOIN sys.query_store_wait_stats AS ws
    ON ws.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = ws.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND ws.execution_type = 0
  AND i.start_time >= @StartUTC
GROUP BY p.plan_id, ws.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**How to read it:** High Lock-category waits point toward blocking; Buffer IO toward waits for data pages; Memory toward grants; CPU-category waits may indicate scheduler contention. Query Store wait categories are broad; use an active-request snapshot or more focused tools to see exact wait types. If the query has mostly CPU time and large logical reads, focus first on query shape, estimates, and access paths.

### The parameter problem: why the same query can run both fast and slow

Suppose our procedure looks like this in **a fictional training database**:

```sql
/* EXAMPLE ONLY — requires the sample application's schema.
   Do not run blindly on a production server.
*/
EXEC dbo.usp_GetCustomerOrders @CustomerID = 1042;     -- typical customer
EXEC dbo.usp_GetCustomerOrders @CustomerID = 880001;   -- very large customer
```

A plan optimized for a typical customer with 15 orders may be poor for a wholesale customer with 800,000 orders. The reverse is also possible. SQL Server may choose different plans depending on compilation context and supported query-processing features.

**How to prove parameter sensitivity safely:** Obtain legitimate anonymized parameter examples from application telemetry; execute them in a representative test environment with realistic statistics; compare actual row counts, reads, CPU, and elapsed time. Query Store does **not** generally record each runtime parameter value. Don't assume you can retrieve every parameter from Query Store.

### Script 8 — Capture CPU and I/O for two parameter values in a test database

```sql
/* CASE 002 / SCRIPT 08 — TEST/STAGING ONLY
   PURPOSE: Compare representative and outlier parameter values.
   PREREQUISITES: Sample procedure and realistic test data exist.
   RISK: Executes real queries and can be resource-intensive.
   TIP: In SSMS, enable Include Actual Execution Plan (Ctrl+M)
        BEFORE execution; review estimated vs actual rows.
*/
SET STATISTICS IO ON;    -- Reports logical/physical reads
SET STATISTICS TIME ON;  -- Reports CPU and elapsed time

-- Replace with approved, sanitized examples from your workload.
EXEC dbo.usp_GetCustomerOrders @CustomerID = 1042;
EXEC dbo.usp_GetCustomerOrders @CustomerID = 880001;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**How to read the Messages pane:** `logical reads` are 8-KB page accesses, not disk operations. `CPU time` measures CPU consumed; `elapsed time` measures wall-clock time. Compare two parameter values with their **row counts and returned bytes** in mind. A huge result legitimately needs more work than a tiny one.

**Actual execution plan clues:** A major estimated-versus-actual row mismatch suggests a cardinality-estimation problem; a scan touching millions of pages may reveal a poor access path; spills or oversized memory grants may add more context. On a busy production system, don't capture arbitrary expensive actual plans without assessing overhead.

---

## Step 5 — Decide how to mitigate without gambling on production

Suppose we have confirmed that plan 701 is fast for the representative production parameter mix, while plan 744 produces a severe regression. A temporary force of plan 701 may restore service **if the plan is valid and appropriately tested**.

### Script 9 — Optional temporary plan forcing, intentionally disabled

```sql
/* CASE 002 / SCRIPT 09 — PRODUCTION CHANGE, DISABLED BY DEFAULT
   PURPOSE: Temporary mitigation for a CONFIRMED plan regression.
   REQUIRES: ALTER permission on the database; change approval.

   BEFORE USING:
   1. Confirm query_id and plan_id in this same database.
   2. Test known-good plan across common and outlier parameters.
   3. Capture current plan-forcing state and baseline metrics.
   4. Set monitoring/rollback owner and time window.
   5. Review automatic tuning/secondary replica configuration.

   Remove the comment markers ONLY through approved change control.
*/

/*
EXEC sys.sp_query_store_force_plan
    @query_id = 1832,  -- REPLACE with validated query ID
    @plan_id  = 701;   -- REPLACE with validated good plan ID
*/

-- SAFE MONITORING QUERY (read-only)
DECLARE @QueryId bigint = 1832; -- REPLACE
SELECT
    plan_id,
    is_forced_plan,
    force_failure_count,
    last_force_failure_reason_desc,
    last_execution_time
FROM sys.query_store_plan
WHERE query_id = @QueryId;
```

**How to understand the risk:** Forcing is a **mitigation**, not a permanent tune-up. SQL Server attempts to reproduce the selected plan, but forcing can fail or yield a materially different performance outcome. A plan that helps common parameters may hurt outliers. Continue monitoring. SQL Server 2025 and Azure SQL may also have readable-replica plan-forcing scope differences; use the applicable replica procedures and visibility when relevant.

### Script 10 — The explicit rollback (also disabled by default)

```sql
/* CASE 002 / SCRIPT 10 — CHANGE ROLLBACK, DISABLED BY DEFAULT
   If the forced plan causes regressions, unforce it after
   confirming the scope and obtaining incident authorization.
*/
/*
EXEC sys.sp_query_store_unforce_plan
    @query_id = 1832,  -- REPLACE
    @plan_id  = 701;   -- REPLACE
*/
```

**What if there is no known-good historical plan?** Don't invent a plan ID or force an arbitrary one. Prioritize evidence collection, isolate a high-cost workload if operationally appropriate, and make a controlled query/index fix in staging. Query Store may be unavailable, read-only, or missing the old plan.

---

## Step 6 — Correct the actual cause, not only the symptom

A safe mitigation buys time. Now investigate what made the optimizer or workload behave differently.

### Root cause A — A non-SARGable predicate hides an indexable search

Here's a very common example using a fictional `dbo.Orders(OrderDate, OrderID, CustomerID)` table.

**Harder for SQL Server to seek efficiently:**

```sql
/* TRAINING EXAMPLE — illustrative table/columns */
DECLARE @TargetDate date = '2026-11-15';

SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE CONVERT(date, OrderDate) = @TargetDate;
```

Applying a function to an indexed column can make some access paths harder to use, although SQL Server can optimize certain conversion patterns. For a robust half-open time range, prefer:

```sql
/* TRAINING EXAMPLE — test semantic equivalence with your data */
DECLARE @TargetDate date = '2026-11-15';

SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= @TargetDate
  AND OrderDate < DATEADD(day, 1, @TargetDate);
```

**Why this helps:** The column remains unwrapped, so an index on `OrderDate` can support a range seek if selectivity and plan cost justify it. Validate time-zone boundaries, datatype conversions, NULL semantics, query results, and the actual execution plan. If the query text was changed, it may appear under a **new Query Store query ID**—don't assume the previous query ID contains both versions.

### Root cause B — Statistics do not describe today's data well

### Script 11 — Inspect statistics freshness on the affected table

```sql
/* CASE 002 / SCRIPT 11
   PURPOSE: Inspect table statistics to inform next steps.
   SAFETY: Read-only; replace dbo.Orders with real target table.
   NOTE: A high modification_counter alone does not prove
         that updating statistics will fix the query.
*/
SELECT
    s.name AS StatisticsName,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter,
    s.auto_created,
    s.user_created
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties
    (s.object_id, s.stats_id) AS sp
WHERE s.object_id = OBJECT_ID(N'dbo.Orders')
ORDER BY sp.modification_counter DESC;
```

**How to read it:** Recently modified data, skewed values, a sampled histogram, or stale estimates can contribute to plan problems. But updating statistics can trigger **another plan change**, so scope and test that change. Never run blanket full-scan updates during peak hours without understanding their CPU/I/O cost.

### Root cause C — The needed index is missing or unsuitable

A candidate index might support filtering by customer and returning orders in date order. The definition depends on actual predicates, output columns, and write patterns.

```sql
/* TRAINING DESIGN IDEA — NOT FOR DIRECT PRODUCTION EXECUTION
   Illustrative only; validate against existing indexes and workload.

CREATE INDEX IX_Orders_CustomerID_OrderDate
ON dbo.Orders (CustomerID, OrderDate DESC)
INCLUDE (TotalAmount);
*/
```

**What you must measure:** Improvement in logical reads and duration for typical **and outlier customers**, plus increased storage, insert/update/delete cost, index maintenance, locking, and deployment risk. A new index is an expensive permanent commitment if it duplicates an existing one.

### Root cause D — Parameter sensitivity, especially with skewed data

Check whether the database/version/compatibility configuration can use supported **Parameter Sensitive Plan (PSP) optimization** or related Intelligent Query Processing features. SQL Server 2025's **Optional Parameter Plan Optimization (OPPO)** addresses supported optional predicate patterns; it is **not** a blanket replacement for testing parameter-sensitive queries. Depending on the proven behavior, consider an adjusted query shape, targeted indexing, a carefully chosen hint, or statement-level `OPTION (RECOMPILE)` **only after measuring compilation overhead and all parameter classes**.

### Root cause E — The SQL statement is fast; the endpoint isn't

Compare SQL duration with end-to-end request time for the **same correlation ID**. If SQL finishes in 120 ms but the API takes 12 seconds, investigate connection-pool waits, application threads, serialization, large result payloads, network transfer, and other services. Don't force a query plan to solve an application-side bottleneck.

---

## Step 7 — Verify the fix, including the difficult customers

Let's assume we identified a bad plan regression and tested a targeted long-term fix. After applying it through change control, measure performance under the same workload conditions—not just by executing the query once in SSMS.

### Script 12 — Query Store verification for the recent window

```sql
/* CASE 002 / SCRIPT 12
   PURPOSE: Verify duration/CPU/reads by plan for recent executions.
   SAFETY: Read-only. Include both pre- and post-change windows
           when using this for formal before/after reporting.
*/
DECLARE @QueryId bigint = 1832;  -- REPLACE
DECLARE @StartUTC datetimeoffset =
    TODATETIMEOFFSET(DATEADD(HOUR, -1, SYSUTCDATETIME()), '+00:00');

SELECT
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,2)) AS AvgDuration_ms,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,2)) AS AvgCPU_ms,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions) /
         NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= @StartUTC
GROUP BY p.plan_id
ORDER BY AvgDuration_ms DESC;
```

**Remember:** Query Store execution averages do **not** replace application-side **p95**. The time window contains only completed regular executions in this script; inspect aborted/exception executions separately when timeouts matter. A recent Query Store interval may contain both before- and after-change executions, so choose clean intervals or use more precise application measurements.

### A before-and-after story (illustrative, not a real benchmark)

| Metric | Before | After | How to verify |
|---|---:|---:|---|
| Order-history endpoint p95 | 12.4 s | 0.21 s | Application APM |
| SQL average duration | 11.7 s | 0.16 s | Query Store |
| SQL average CPU | 8.9 s | 0.11 s | Query Store |
| Logical read pages | 84,000 | 250 | Query Store / STATISTICS IO |
| Result correctness | At risk until tested | Matched | Row/count/edge-case tests |
| Checkout latency | Normal | Still normal | Regression monitoring |

This is the outcome we want: the slow endpoint is fast **and** other user journeys remain healthy. A single “fast” screenshot from SSMS is not sufficient proof.

### DBA closure checklist

- [ ] Endpoint/request ID, regression onset, and time zone recorded.
- [ ] Exact SQL statement located; Query Store `query_id` and `plan_id` validated.
- [ ] Current and historical plans compared with execution counts and parameter mix.
- [ ] CPU, duration, logical reads, waits, and result volume explained.
- [ ] Actual plan obtained safely for representative and outlier parameters.
- [ ] Temporary mitigation approved; rollback/unforce path documented if used.
- [ ] Permanent correction tested against read **and** write workloads.
- [ ] Query results, NULL/date boundaries, and user-visible behavior validated.
- [ ] Endpoint p95, timeouts, and SQL resource use returned to expected baseline.
- [ ] Monitoring owner, thresholds, and follow-up review recorded.

## Final instructor's takeaway

The next time someone says, “One screen is slow—please tune SQL Server,” avoid the temptation to change global settings. Find the statement. Ask what *used* to happen. Compare its own history in Query Store. Look at the plans, real row counts, waits, and parameters. Then apply the smallest defensible fix and prove it worked.

A seasoned DBA is not the person who knows the most magic commands. It's the person who knows **which command is justified, when not to run it, and how to verify the outcome**.

> **One-line memory aid:** **Find the query → Compare the plans → Check waits and parameters → Fix the cause → Verify every important workload.**

---

**Production applicability note:** All illustrative object names, IDs, timestamps, execution times, and result values must be replaced or verified in a real environment. Diagnostic scripts are read-only except the **commented-out** plan-force and rollback examples and the explicitly labeled test-only workload scripts.


---


<a id="case-003"></a>
### Case 003 — Queries Are Fast in SSMS but Slow in the Application

**Observed symptom:** App-only timeouts.  
**Primary starting evidence:** Compare parameters, SET options, fetch time and network.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“App-only timeouts”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture application RPC parameters, data types, connection SET options, timeouts and its actual result-consumption duration.
3. **Isolate root cause.** Reproduce from SSMS using the identical parameter values and SET options; separate database duration from network/fetch time.
4. **Mitigate safely.** Limit excessive fetched rows or temporarily mitigate the impacted endpoint while gathering connection telemetry. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Parameterize calls correctly, align types, resolve plan differences and optimize client-side row processing. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare end-to-end and server-only p95 latency with the same payload and user concurrency. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.



---

# Case 003 — Queries Are Fast in SSMS but Slow in the Application


> **The golden rule:** “It runs fast in SSMS” does **not** mean “SQL Server is innocent.” Until the application and SSMS execute the same command with the same parameters, types, connection context, and result-consumption behavior, you have not performed the same test.

## The 11:20 AM mystery: “But it runs in 150 milliseconds on my laptop!”

It's Wednesday at 11:20 AM. The customer-support dashboard has begun timing out. The application engineer calls:

> “The customer-order endpoint sometimes times out after 30 seconds. I copied the SELECT into SSMS, clicked Execute, and it finished instantly. This cannot be a database problem, right?”

There is a familiar DBA trap hiding in that sentence. The developer may have tested a different customer, a slightly different query, a different data type, a different default connection setting, or a query that returns only a few hundred rows instead of 150,000. SSMS is also not doing everything the application does after SQL Server begins sending the results. Some applications deserialize rows, call other services, build large JSON documents, and only then send the HTTP response.

Don't blame SQL Server just because the endpoint timed out. And don't declare the database healthy just because a query finished quickly in SSMS. **Measure the whole journey.**

### Illustrative incident timeline

| Item | Healthy state | During incident |
|---|---:|---:|
| Endpoint | `GET /api/customers/{id}/orders` | Same endpoint |
| Application p95 | 420 ms | 30,000 ms (timeout) |
| SSMS test (different customer) | 150 ms | 150 ms |
| SQL CPU across instance | Normal | Normal |
| Main symptom | Fast pages | Some customers time out |

*The characters, timings and results in this chapter are fictional teaching examples, not measurements from a real production system.*

**Our working hypotheses:** parameter-sensitive plan behavior, client-versus-SSMS connection SET options, an application parameter type mismatch, slow result fetching/serialization, or a network hop. We will keep these possibilities separate until the evidence supports one or more of them.

## The 60-second DBA decision map

| What you observe | What it suggests | Where to go next |
|---|---|---|
| SSMS uses customer 42; app uses customer 98124 | Different data volume / parameter sensitivity | Repeat with **same values and data types** |
| App query takes 18 s on server, SSMS query 150 ms | Different execution plan or execution conditions | Compare SQL text, plans, parameters and SET options |
| Server-side SQL duration ~180 ms; HTTP request ~10 s | Delay after, before, or outside the query | Measure connection-pool, network, fetch and serialization time |
| High `ASYNC_NETWORK_IO` during large result streaming | Client is not consuming results fast enough *or* delivery path is slow | Count returned rows; inspect fetch pattern and network |
| Different cached plan `set_options` bitmasks | Connections compiled under different settings | Examine plan differences; test identical context |
| High lock waits in app session only | App transaction/isolation context differs | Inspect transaction lifespan and blocking |
| Many timeout or canceled executions | Application abandons work before normal completion | Compare client timeout, Query Store aborts, and elapsed stages |

**Remember:** `ASYNC_NETWORK_IO` does not by itself prove the network cable is defective. A client slowly reading one row at a time can create that wait even on a healthy network.

## Before you run anything: platform and safety rules

- **Read-only first:** Scripts 1–9 and 12–13 only collect evidence. The optional plan-forcing commands in Script 11 are commented out.
- **Run inside the affected user database**, not `master`, unless an action specifically calls for instance-level access.
- **Azure SQL Database:** Query Store and connection-context scripts are useful; `sys.dm_exec_requests` visibility and many instance-level DMVs differ from SQL Server/Managed Instance. Do not assume you can see other sessions in the same way.
- **SQL Server on an Azure VM:** It is still the SQL Server engine, but you must also check Azure VM, disk, and network telemetry.
- **Access control:** Performance DMVs and Query Store may need server/database performance-state privileges depending on platform/version/tier. Ask for least-privilege access rather than broad administrator credentials.
- **Security:** Query text, literal parameters, user IDs, client addresses, and execution plans can contain personal or commercially sensitive data. Redact before placing diagnostics in tickets or your book.
- **No quick-fix roulette:** Do not routinely restart SQL Server, clear the plan cache, disable parameter sniffing server-wide, or change `ARITHABORT` globally.

---

## Step 1 — Confirm what is actually slow

Ask the application engineer for **one slow request's correlation ID**, its UTC timestamp, the exact database name, and which SQL operation it executed. Ask whether the HTTP timer includes waiting for a pooled connection, running SQL, reading the rows, formatting JSON, and calling external services. Those operations are not interchangeable.

### Script 1 — Capture database, platform, and connection identity

```sql
/* CASE 003 / SCRIPT 01
   PURPOSE: Capture the context of this diagnostic connection.
   SAFETY: Read-only. Run in the affected database.
   RUN FROM: SSMS; later, run the same query through the real
             application connection (temporarily, with approval).
   CAUTION: APP_NAME() and HOST_NAME() are client-supplied identifiers.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    @@SPID AS SessionId,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('EngineEdition') AS EngineEdition,
    APP_NAME() AS ClientApplication,
    HOST_NAME() AS ClientHost,
    @@OPTIONS AS RuntimeSetOptionsBitmap;
```

**How to read it:** The same database name and product version do not prove identical execution context. We need the actual **connection** used by the application. A query run from a new SSMS connection reports **SSMS's** options, not the application's options.

### What to request from the application team

Capture these stages separately, preferably through APM or application logging:

| Stage | What should be measured? | Example |
|---|---|---:|
| Pool / connection acquisition | Time to acquire or open a usable DB connection | 15 ms |
| Command execution | Time until the command yields the first row/result, when the driver supports measuring it | 180 ms |
| Row fetching | Time spent consuming all remaining rows | 8,300 ms |
| Serialization | Time to transform objects into JSON or another payload | 1,200 ms |
| Remaining HTTP work | Middleware, downstream calls, response delivery | 405 ms |
| **End-to-end request** | **Total observed by application/APM** | **10,100 ms** |

*These illustrative stage timings are designed to add up to 10.1 seconds. Actual instrumentation boundaries differ by driver and framework.*

**Instructor's note:** If the application spends 8.3 seconds reading rows, a 180 ms SSMS demonstration has not reproduced the application workload. It's the difference between cooking dinner and simply smelling what's in the oven.

## Step 2 — Capture the *exact* command the application sends

This is where many investigations fail. Developers show us the query **they think** the application executes, not necessarily the query it sends on the wire. ORM frameworks and drivers can bind parameter types or generate SQL differently than expected.

Write down: SQL text, stored-procedure or RPC name, parameter **values**, parameter **SQL types and lengths**, database, user/security context, transaction isolation, session options, and approximate returned-row count. Do not include customer-identifying values in exported evidence; use carefully approved representative test IDs.

### Script 2 — Examine the current request (SQL Server and Managed Instance)

```sql
/* CASE 003 / SCRIPT 02
   PURPOSE: Locate the affected request while it is running.
   SAFETY: Read-only.
   PREFERRED PLATFORMS: SQL Server on-prem, SQL Server on
                        Azure VM, Azure SQL Managed Instance.
   PERMISSIONS: May require server performance-state visibility.
   NOTE: This is a point-in-time snapshot, not application history.
   SECURITY: Statement text may contain sensitive literals.
*/
SELECT TOP (25)
    r.session_id,
    s.program_name,
    s.host_name,
    r.status,
    r.command,
    r.wait_type,
    r.blocking_session_id,
    r.cpu_time AS CpuMs,
    r.total_elapsed_time AS ElapsedMs,
    r.reads AS PhysicalReads,
    r.logical_reads AS LogicalReads,
    LEFT(t.text, 1000) AS BatchTextPreview
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**What to look for:** If the app request is active and accumulating CPU or waiting on locks, SQL-side investigation is warranted. If it finishes quickly yet the API keeps running, investigate time spent outside completed SQL calls. The `BatchTextPreview` may not be the single statement within a multi-statement batch; use request offsets or targeted telemetry if necessary.

**Azure SQL Database note:** Instance-wide visibility through `sys.dm_exec_requests` is not the same as on SQL Server/Managed Instance. Prefer application instrumentation, Query Store, and supported database-scoped views. Check permissions and current platform behavior before relying on session-wide capture.

**Alternative capture:** For a short, narrowly scoped incident, an approved Extended Events session can collect `rpc_completed` or `sql_batch_completed` for the affected app/database, with duration, CPU and reads. Have the DBA select the smallest event scope and limited duration; avoid capturing unrestricted SQL text or sensitive parameter values. This chapter deliberately does not provide a blanket “enable tracing for everything” command.

## Step 3 — Compare connection SET options, not merely SQL text

Let's say the developer copies the exact SELECT and passes the correct parameter. SSMS is still fast. Could two connections compile different plans? Yes.

SET options can influence compilation, plan reuse, and some query semantics. `ARITHABORT` differences are a common historical example, but **different ARITHABORT values do not automatically prove that ARITHABORT is the root cause**. The important evidence is which plan each context selected and why.

### Script 3 — Read SET options in the **same application connection**

```sql
/* CASE 003 / SCRIPT 03
   PURPOSE: Inspect options for the current connection.
   SAFETY: Read-only.
   RUN TWICE: (1) through the affected application connection
              (2) in SSMS, for comparison.
   NOTE: A new connection may not reproduce the pooled one.
*/
SELECT
    @@SPID AS SessionId,
    @@OPTIONS AS OptionsBitmap,
    CASE WHEN (@@OPTIONS & 64) = 64
         THEN 'ON' ELSE 'OFF' END AS ARITHABORT;

DBCC USEROPTIONS WITH NO_INFOMSGS;
```

**How to read it:** `DBCC USEROPTIONS` returns readable settings such as `arithabort`, `ansi_warnings`, `quoted_identifier`, and the transaction isolation level. Compare those settings **from the app connection** and **from SSMS**. An identical result is useful evidence; a difference is a lead for plan comparison, not proof of a fix.

### Script 4 — See whether cached plans compiled with different options

```sql
/* CASE 003 / SCRIPT 04
   PURPOSE: Inspect compile-time SET-option bitmap of cached
            plans matching a distinctive SQL text fragment.
   SAFETY: Read-only; scans cached query metadata.
   NOTE: Plan cache is temporary and may omit the affected SQL.
   REPLACE: @SqlFragment with a distinctive, non-sensitive
            piece of the affected query.
*/
DECLARE @SqlFragment nvarchar(200) = N'%dbo.Orders%';

SELECT TOP (30)
    qs.query_hash,
    qs.execution_count,
    cp.objtype AS CacheObjectType,
    CONVERT(int, pa.value) AS CompileSetOptions,
    CASE WHEN (CONVERT(int, pa.value) & 4096) = 4096
         THEN 'ON' ELSE 'OFF' END AS CompiledArithAbortBit,
    qs.plan_handle,
    LEFT(t.text, 350) AS SqlPreview
FROM sys.dm_exec_query_stats AS qs
JOIN sys.dm_exec_cached_plans AS cp
    ON cp.plan_handle = qs.plan_handle
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
CROSS APPLY sys.dm_exec_plan_attributes(qs.plan_handle) AS pa
WHERE pa.attribute = 'set_options'
  AND t.text LIKE @SqlFragment
ORDER BY qs.execution_count DESC;
```

**How to read it:** Two entries can have similar SQL text or the same query hash but different `CompileSetOptions` values. That can produce separate cache entries and different plans. The plan attribute bit `4096` represents the compile-time `ARITH_ABORT` flag; it is **not the same bitmap** as the session `@@OPTIONS` bit 64. Do not compare those integers as though they were identical definitions.

**A senior DBA's advice:** Never recommend “SET ARITHABORT ON for everybody” just to make the incident disappear in a test. Correct the underlying plan-quality or parameterization problem and test any session-setting change for query semantics, indexed views/computed columns, workload behavior, and plan reuse.

## Step 4 — Use Query Store to compare server-side history

If the application times out but SSMS seems fast, Query Store can help answer an important question: *was SQL actually spending more time executing, or did the client consume the data slowly?* Query Store is especially useful because its per-plan data persists beyond a fleeting request snapshot, subject to collection policy and retention.

### Script 5 — Check Query Store status

```sql
/* CASE 003 / SCRIPT 05
   PURPOSE: Confirm Query Store has useful data.
   SAFETY: Read-only. Execute in affected user database.
*/
SELECT
    actual_state_desc,
    desired_state_desc,
    query_capture_mode_desc,
    wait_stats_capture_mode_desc,
    current_storage_size_mb,
    max_storage_size_mb,
    readonly_reason
FROM sys.database_query_store_options;
```

If Query Store is `OFF` or `READ_ONLY`, missing recent evidence is not proof the query never ran. Do not reset or clear Query Store during an incident.

### Script 6 — Find the statement and its Query Store ID

```sql
/* CASE 003 / SCRIPT 06
   PURPOSE: Identify the statement captured by Query Store.
   SAFETY: Read-only.
   ACTION: Replace @SearchText with recognizable SQL text.
   CAUTION: One endpoint can run multiple database statements.
*/
DECLARE @SearchText nvarchar(200) = N'%dbo.Orders%';

SELECT TOP (25)
    q.query_id,
    q.query_hash,
    q.object_id,
    LEFT(qt.query_sql_text, 1200) AS SqlTextPreview
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE qt.query_sql_text LIKE @SearchText
ORDER BY q.query_id DESC;
```

**How to read it:** A Query Store `query_id` belongs to a statement and can have multiple plans. Some differences in context or parameterization can produce different query IDs. Match the correct candidate using the complete statement, time period, plan, and affected endpoint—not a table-name match alone.

### Script 7 — Compare successful and aborted executions by plan

```sql
/* CASE 003 / SCRIPT 07
   PURPOSE: Compare duration, CPU and logical reads by plan.
   SAFETY: Read-only.
   REPLACE: @QueryId with the ID from Script 06.
   TIME WINDOW: Last 24 hours (adjust to your incident).
   UNITS: Query Store duration and CPU are microseconds;
          divide by 1000 for milliseconds.
   DETAIL: execution_type 0 = regular, 3 = client-aborted,
           4 = exception-aborted.
*/
DECLARE @QueryId bigint = 1832;  -- EXAMPLE ONLY

SELECT
    p.plan_id,
    rs.execution_type_desc,
    SUM(rs.count_executions) AS Executions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,1)
    ) AS WeightedAvgDurationMs,
    CAST(
        SUM(rs.avg_cpu_time * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,1)
    ) AS WeightedAvgCpuMs,
    CAST(
        SUM(rs.avg_logical_io_reads * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0)
        AS decimal(18,1)
    ) AS WeightedAvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND i.start_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY p.plan_id, rs.execution_type_desc
ORDER BY p.plan_id, rs.execution_type_desc;
```

**Interpretation example:**

| Evidence | App-associated plan | SSMS-associated plan |
|---|---:|---:|
| Successful executions (example) | 420 | 18 |
| Average SQL duration | 11,600 ms | 145 ms |
| Average logical reads | 97,000 | 430 |
| Aborted executions | 58 | 0 |

*Illustrative training figures. You must independently establish which plan was used by each client; Query Store does not label a plan “the app plan” merely because it was slow.*

If SQL duration is high for the affected query, focus on server execution, waits, plans, and parameter sensitivity. If SQL duration is low but the HTTP request is slow, focus on the application's timeline; network and result consumption can still contribute to server duration in certain situations.

### Script 8 — Inspect Query Store wait categories for the query

```sql
/* CASE 003 / SCRIPT 08
   PURPOSE: Find wait categories collected for one query.
   SAFETY: Read-only.
   PREREQUISITE: Query Store wait capture must be enabled.
   NOTE: Categories summarize wait families; use requests,
         Extended Events, and telemetry for finer detail.
*/
DECLARE @QueryId bigint = 1832;  -- EXAMPLE ONLY

SELECT TOP (15)
    p.plan_id,
    ws.wait_category_desc,
    SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_plan AS p
JOIN sys.query_store_wait_stats AS ws
    ON ws.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = ws.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND ws.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY p.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** A lock wait suggests blocking or transaction differences. A network-related wait category invites inspection of row delivery and consumption. CPU-oriented results prompt plan/row-estimate analysis. Wait time is not automatically the root cause and should be correlated with actual requests.

## Step 5 — Reproduce the *same* request in a safe test environment

A proper comparison uses the **same SQL text or RPC**, the **same parameter values**, the **same SQL parameter metadata**, and—when investigating plan differences—the same SET options, database, compatibility level, and representative data distribution. A different security context or transaction can matter too.

### Why a copied SSMS query can be misleading

Consider an order-history query. The app submits `@CustomerId = 98124`, a customer with 150,000 orders. The engineer tests SSMS with `@CustomerId = 42`, a customer with 14 orders. They may be testing different costs, different output sizes, and different plan behavior. The test has taught us almost nothing about the slow request.

### Script 9 — Reproduce the exact parameterized call in a staging clone

```sql
/* CASE 003 / SCRIPT 09
   PURPOSE: Demonstrate controlled, parameterized replay.
   RUN ON: Approved staging/test database with representative data.
   SAFETY: SELECT-only example, but large reads can be expensive;
           do not replay high-volume production statements casually.
   ASSUMED DEMO SCHEMA:
     dbo.Orders(OrderID, CustomerID, OrderDate, TotalAmount)
   CRITICAL: Match the real application's SQL parameter *types*.
             The following values/types are EXAMPLES ONLY.
*/
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

EXEC sys.sp_executesql
    @stmt = N'
      SELECT TOP (@PageSize)
          o.OrderID, o.OrderDate, o.TotalAmount
      FROM dbo.Orders AS o
      WHERE o.CustomerID = @CustomerID
        AND o.OrderDate >= @StartDate
      ORDER BY o.OrderDate DESC, o.OrderID DESC;',
    @params = N'
      @CustomerID int,
      @StartDate datetime2(0),
      @PageSize int',
    @CustomerID = 98124,
    @StartDate = '2026-01-01T00:00:00',
    @PageSize = 50;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** The SSMS **Messages** tab reports CPU, elapsed time, and logical/physical I/O information for the query execution. Inspect an actual execution plan in the representative test environment, then repeat with a small customer and a high-volume customer. Never assume `TOP 50` proves the original application request—which may have returned all rows—would be fast.

**Important nuance:** A SQL Server query can complete its data processing quickly while the API still takes much longer to finish. `SET STATISTICS TIME` in SSMS is useful, but not an end-to-end application benchmark. If the server has to wait for a slow client to receive its results, server-observed duration can also increase.

## Step 6 — Is the client fetching too many rows?

Imagine the developer says, “Our endpoint asks for every order since 2016, then filters it in C# to show the most recent 50.” That is not a database-engine disaster. It is an application/data-access design issue that becomes painful as the data grows.

### Watch for `ASYNC_NETWORK_IO`

SQL Server may report `ASYNC_NETWORK_IO` when it has rows ready to send but the client is not consuming them fast enough. Possible explanations include too many rows, slow client-side processing, an overloaded application host, or genuine network latency. Investigate **all four** before declaring a network outage.

### Script 10 — Review row counts and a bounded query pattern

```sql
/* CASE 003 / SCRIPT 10
   PURPOSE: Demonstrate how to return only the rows needed.
   RUN ON: Approved staging/test environment first.
   ASSUMED DEMO SCHEMA: dbo.Orders.
   NOTE: A parameterized @PageSize must be validated by the app.
*/
DECLARE @CustomerID int = 98124;
DECLARE @PageSize int = 50;

/* Count first only when it is operationally safe; on very large
   tables an exact COUNT can itself require substantial work. */
SELECT COUNT_BIG(*) AS RowsForCustomer
FROM dbo.Orders
WHERE CustomerID = @CustomerID;

/* Return a bounded, deliberately selected result set. */
SELECT TOP (@PageSize)
    OrderID,
    OrderDate,
    TotalAmount
FROM dbo.Orders
WHERE CustomerID = @CustomerID
ORDER BY OrderDate DESC, OrderID DESC;
```

**What's the permanent fix?** Apply filtering and a validated page size at the database query, select only fields the endpoint needs, and avoid expensive per-row remote calls while streaming. For deep pagination, consider keyset pagination with a stable ordering and an appropriate, benchmarked index rather than repeatedly skipping huge numbers of rows.

**Potential index (not a universal instruction):** `CustomerID, OrderDate DESC, OrderID DESC` may be a useful leading key pattern for this specific illustrative query. Confirm existing keys, plan, write overhead, storage cost, and real workload before creating anything.

## Step 7 — Could SQL parameter types be different?

A classic hidden difference: SSMS declares `@CustomerCode varchar(24)` because the database column is `varchar(24)`, while an ORM sends `@CustomerCode nvarchar(4000)`.

Depending on data types, collation and expression context, SQL Server can introduce an implicit conversion that changes index usage or cardinality estimation. The mismatch is not always slow; inspect the actual plan for `CONVERT_IMPLICIT`, scan behavior, estimates and warnings.

### Script 11 — Show the intended typed parameter call

```sql
/* CASE 003 / SCRIPT 11
   PURPOSE: Illustrate explicit matching of parameter metadata.
   RUN ON: Staging/test; fictitious Customers table.
   ASSUMED COLUMN: dbo.Customers.CustomerCode varchar(24).
   ACTION: Compare this with the *actual* driver binding.
*/
EXEC sys.sp_executesql
    @stmt = N'
      SELECT CustomerID, CustomerCode
      FROM dbo.Customers
      WHERE CustomerCode = @CustomerCode;',
    @params = N'@CustomerCode varchar(24)',
    @CustomerCode = 'CUST-001234';

/* Avoid assuming a generic ORM nvarchar parameter behaves
   identically. Do not alter an application's parameter binding
   until you verify column types and business requirements. */
```

**Lesson:** Parameterization helps performance and security when done properly. It must still respect the target column type, length, and intended semantics. Use strongly typed driver parameters; don't concatenate user input into SQL just to avoid an execution-plan issue.

## Step 8 — Choose the right fix: a decision table

| Confirmed root cause | Safe initial mitigation | Lasting resolution |
|---|---|---|
| Different parameter values / sensitive plan | Limit or route pathological requests if authorized; consider a proven plan mitigation | Validate parameter-sensitive plan strategy, statistics, indexing and query design |
| Different SET options and different compiled plans | Reproduce in a controlled session matching the app | Standardize intentional connection settings after testing; fix underlying unstable query |
| Large result and slow client fetch | Restrict requested page size or temporarily disable unbounded export | Push filtering/pagination to SQL, optimize materialization and streaming |
| Incorrect parameter SQL type | Correct one endpoint's binding after tests | Use explicit, matching driver parameter types and lengths |
| Network or application-host constraints | Reduce payload and route through healthy capacity where authorized | Fix packet loss, connection path, host saturation, or proxy configuration |
| Connection pool starvation | Reduce runaway concurrency or mitigate an affected worker pool | Fix connection lifetime, transactions, pool sizing and burst behavior |
| Server-side waits or poor plan | Address the measured wait or regression | Tune the responsible query, schema, or workload; verify under realistic load |
| Timeout occurs before any SQL execution | Confirm queue/pool and client timer boundaries | Fix application scheduling/connection management; don't tune a SQL query that never ran |

### Optional emergency plan mitigation — **disabled on purpose**

If Query Store proves that a different plan is responsible, and you have a **known-good plan tested with representative parameters**, a temporary forcing decision may be appropriate. This is **not** the default treatment for “fast in SSMS, slow in app,” and the plan can fail to force or harm another parameter class.

```sql
/* CASE 003 / OPTIONAL CHANGE (DO NOT EXECUTE AS-IS)
   PURPOSE: Show an approved, reversible plan forcing process.
   WARNING: Database behavior change. Confirm query_id, plan_id,
            user impact, approval, monitoring and rollback trigger.
*/
/*
EXEC sys.sp_query_store_force_plan
     @query_id = 1832,
     @plan_id  = 701;

-- Explicit reversal, after checking the current forced-plan state:
EXEC sys.sp_query_store_unforce_plan
     @query_id = 1832,
     @plan_id  = 701;
*/
```

**DBA field note:** If you cannot explain why one plan performs better for the **real** parameter distribution, forcing that plan just because it looks good in SSMS can exchange today's incident for tomorrow's incident.

## Step 9 — Verify the result end to end

In our illustrative incident, the team discovers two problems:

1. The application selected a customer with far more history than the developer's SSMS test. Its unbounded query fetched a very large result set.
2. The application performed a costly object transformation **during row fetching**, dramatically increasing the time SQL Server spent waiting for the client to consume data.

The fix is to request only the 50 orders the page needs and to avoid slow per-row processing during database streaming. The team also aligns application parameter metadata with the schema. The evidence does **not** establish a bad network or justify an instance restart.

### Example before-and-after evidence

| Metric | Before | After | Validation |
|---|---:|---:|---|
| HTTP p95 for affected endpoint | 10.1 s | 0.46 s | APM, same payload/traffic profile |
| Server-side query duration | 0.18–0.65 s | 0.15–0.24 s | Query Store / trace, comparable samples |
| Rows sent to app | 150,000 | 50 | App logs / response contract |
| App fetch + transformation | 9.5 s | 0.12 s | Application stage timers |
| Timeout rate | 12% | 0% | APM / load test |
| Returned order correctness | Original needed page | Same 50 orders | Ordered result comparison |

*Fictional training measurements. The server-side duration ranges reflect different executions; they are not claimed as a controlled benchmark.*

### Script 12 — Verify query performance over the recent window

```sql
/* CASE 003 / SCRIPT 12
   PURPOSE: Compare recent query duration and reads by plan.
   SAFETY: Read-only.
   REPLACE: @QueryId with the affected Query Store query ID.
   IMPORTANT: Also validate app p95 and actual result payload.
*/
DECLARE @QueryId bigint = 1832;  -- EXAMPLE ONLY

SELECT
    p.plan_id,
    SUM(rs.count_executions) AS CompletedExecutions,
    CAST(
      SUM(rs.avg_duration * rs.count_executions) /
      NULLIF(SUM(rs.count_executions), 0) / 1000.0
      AS decimal(18,1)
    ) AS AvgDurationMs,
    CAST(
      SUM(rs.avg_logical_io_reads * rs.count_executions) /
      NULLIF(SUM(rs.count_executions), 0)
      AS decimal(18,1)
    ) AS AvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -1, SYSUTCDATETIME())
GROUP BY p.plan_id
ORDER BY p.plan_id;
```

**How to read it:** Compare with the **same query, parameter distribution, concurrency, and service workload** before the fix. A 20% SQL speedup means little if the application is still spending 15 seconds in serialization. Conversely, a dramatic reduction in returned rows is not a valid “fix” if the endpoint's contract requires all rows; agree on correct functionality first.

## DBA closure checklist

- [ ] Identified the exact endpoint and collected its correlation ID and UTC time window.
- [ ] Confirmed the exact SQL text/RPC and parameter **values, types, lengths**, and database.
- [ ] Compared real application session options with SSMS session options.
- [ ] Determined whether SQL server duration or application/network/row fetch time dominates.
- [ ] Investigated Query Store plans, historical duration, aborts and query-level waits.
- [ ] Checked actual plan warnings, estimates, returned rows and parameter sensitivity when warranted.
- [ ] Chosen a mitigation with explicit approval, expected side effects and rollback condition.
- [ ] Applied a permanent correction that preserves required results and security.
- [ ] Validated p95 end-to-end latency **and** SQL execution metrics under representative concurrency.
- [ ] Validated normal and outlier customers and both read/write regression scenarios.
- [ ] Confirmed timeouts, error rates, and resource waits returned to baseline.
- [ ] Assigned an owner and a monitoring threshold for recurrence.

## Final instructor's takeaway

The next time somebody says, “It's fast in SSMS, so SQL Server cannot be the problem,” smile and ask:

> “Did you run **the same query**, with **the same parameters and SQL types**, under **the same connection settings**, from **the same network path**, and consume **the same number of rows**?”

If the answer is no, you are comparing two different experiments. The job of a DBA isn't to win the argument between “database problem” and “application problem.” It's to prove where the time went and make a safe, measurable correction.

**Find it → Measure it → Reproduce it → Explain it → Fix it → Verify it.**

---

*Production notice: scripts are training examples and were not executed against a live SQL Server. Confirm schema, permissions, feature availability, workload impact, privacy requirements and change control before using them in a real environment.*


---

<a id="case-004"></a>
### Case 004 — Intermittent Slowdowns During Peak Business Hours

**Observed symptom:** Latency spikes at peak load.  
**Primary starting evidence:** Correlate resource metrics, waits and concurrency.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Latency spikes at peak load”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Overlay Query Store runtime windows with CPU, log throughput, blocking, batch requests and scheduled jobs.
3. **Isolate root cause.** Reproduce peak concurrency in staging, checking if latency tracks saturation, lock queues or plan changes.
4. **Mitigate safely.** Reschedule noncritical batch jobs or rate-limit peak callers if approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune top resource consumers, shorten transactions, add capacity only if measured contention remains. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare peak-hour p95 latency, queue depth, throughput and resource headroom on equivalent business days. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

---

# Case 004 — Intermittent Slowdowns During Peak Business Hours

> **Our golden rule:** A server that is fast at 8 AM and painfully slow at 10 AM is telling us something. Find out what changed at 10 AM before changing server settings.

---

## 1. The 10:00 AM mystery: the database that only misbehaves during business hours

It's Monday morning. Your dashboard looks excellent at 8:30 AM. Order entry takes less than a quarter of a second, CPU looks comfortable, and nobody has opened a support ticket. Even the coffee seems cooperative.

At 10:07 AM the application lead calls:

> “The order screen keeps freezing between 10 and 11 every morning. It works again by lunchtime. Can you please increase SQL Server memory?”

This is where an experienced DBA resists the temptation to become a hardware salesperson.

**The important question is:** What happens at 10:00 AM that does not happen at 8:30 AM?

Is the application receiving four times as many requests? Did a reporting job start? Are users waiting behind a transaction? Did Azure SQL reach a service-tier limit? Or did the application pool run out of available connections?

### Our fictional incident record

| Measurement | 8:30–9:00 AM (healthy) | 10:00–10:30 AM (slow) |
|---|---:|---:|
| Order-entry p95 latency | 240 ms | 7.2 sec |
| API requests per minute | 680 | 2,850 |
| Concurrent active SQL requests | 16 | 128 |
| SQL Server CPU | 38% | 56% |
| Requests blocked on locks | 0–2 | 53 |
| Business-user complaints | None | Repeated timeouts |

*Numbers in this chapter are illustrative training data, not a real customer incident.*

Notice the surprise: CPU is not close to 100%. Yet users are waiting seconds. We have evidence of a **concurrency and waiting problem**, not necessarily insufficient CPU.

**Field note from the DBA trenches:** A bottleneck does not need to reach 100% CPU to wreck response times. If 50 requests queue behind one long transaction, those 50 users will still insist the entire database is slow.

---

## 2. The basic idea: throughput, concurrency, and waiting

Three concepts make peak-hour incidents easier to understand:

- **Throughput:** How much useful work completes per second or minute—orders, API requests, or SQL batches.
- **Concurrency:** How many operations are active or competing for resources at the same time.
- **Latency:** How long an individual operation takes from the user's point of view. Prefer application **p95** latency to one lucky test in SSMS.

A query that takes 100 ms with five users might take several seconds with 500 users. Not because its SQL text suddenly changed, but because those sessions compete for CPU, workers, locks, storage, memory grants, network capacity, and log throughput.

Two kinds of pressure are common:

1. **Saturation:** CPU, I/O, log writes, or worker capacity approaches a limit. New work queues behind the limit.
2. **Contention:** Sessions wait on shared resources such as locks or hot pages. Even moderate CPU can accompany terrible latency.

The DBA's job is to tell the two apart using evidence collected **during the same peak window**.

### Our six-stage action plan

1. **Confirm and scope** the exact peak interval and affected transactions.
2. **Collect evidence** from Query Store, live waits, resource monitors, application telemetry, and jobs.
3. **Isolate root cause** with correlation and a controlled concurrency test.
4. **Mitigate safely** with an approved reversible operational change.
5. **Apply lasting correction** to the specific bottleneck.
6. **Verify and close** during a comparable business peak, not only at midnight.

---

## 3. Step 1 — Put every measurement on the same clock

The first task is not a clever tuning trick. It is agreeing on **time**.

The application team may say “10:00 AM,” the Azure portal may show UTC, SQL Agent job history may use server-local time, and Query Store interval columns contain a time-zone offset. Correlating these without conversion produces impressive-looking, completely misleading charts.

**Ask support for:** affected endpoint and business action; timezone; exact incident start/end; p50/p95 latency; completed requests per minute; timed-out requests; deployment and job timelines; user or tenant cohort; typical request payload; and a healthy comparison window.

### SQL Script 01 — Identify the environment and capture time

**Run on:** All listed SQL platforms. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 01
PURPOSE: Capture a common UTC timestamp and identify the engine.
RUN ON: SQL Server / Azure VM / Azure SQL DB / Managed Instance.
SAFETY: READ ONLY.

ENGINE EDITION QUICK GUIDE:
  5 = Azure SQL Database
  8 = Azure SQL Managed Instance
  Other values: Consult edition; these cannot, by themselves,
  tell on-premises SQL Server from SQL Server on an Azure VM.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    SYSDATETIMEOFFSET() AS ServerLocalTimeWithOffset,
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**What should you learn?** Save the UTC capture time alongside every snapshot, and identify which SQL monitoring features are supported on this platform.

**Watch out:** This query shows the clock and platform; it does not identify a performance problem.

---

## 4. Step 2 — Check whether Query Store can tell us what changed

Query Store is extremely useful for intermittent incidents because the slow query may be gone by the time the DBA logs in. Query Store groups execution statistics into intervals; it can help us compare business-hour versus quiet-hour behavior. It is *not* a raw trace of every individual request, and its average duration is **not** the application's p95.

### SQL Script 02 — Check Query Store settings

**Run on:** SQL Server 2017+ with Query Store, Azure SQL Database, or Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 02
PURPOSE: Confirm Query Store is available and recording data.
RUN IN: The affected user database.
SAFETY: READ ONLY.

If Query Store is OFF, READ_ONLY, or full, do not assume
missing performance history proves there was no incident.
*/
SELECT
    desired_state_desc,
    actual_state_desc,
    readonly_reason,
    current_storage_size_mb,
    max_storage_size_mb,
    interval_length_minutes,
    query_capture_mode_desc,
    wait_stats_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to interpret:** `READ_WRITE` usually indicates normal collection; `READ_ONLY` means data might no longer be captured. Check retention and storage policies before making changes. If Query Store was not collecting, use Azure Monitor, your APM tool, and any existing monitoring repository rather than enabling new instrumentation blindly in a peak incident.

### SQL Script 03 — See the shape of peak-hour query durations

**Run on:** Platforms supporting Query Store. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 03
PURPOSE: Compare workload duration, CPU and execution counts
         across Query Store time intervals in the last 24h.
RUN IN: Affected database. Requires Query Store read access.
SAFETY: READ ONLY.

IMPORTANT:
 - Query Store duration/CPU are in MICROSECONDS.
 - This aggregates captured, successfully completed executions.
 - It is NOT end-to-end app p95 or total server throughput.
 - Query Store capture mode can omit some queries.
 - Current interval may still be receiving updates.
*/
SELECT
    i.start_time AS IntervalStartUTC,
    i.end_time AS IntervalEndUTC,
    SUM(rs.count_executions) AS CapturedExecutions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18, 2)
    ) AS WeightedAvgDurationMS,
    CAST(
        SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18, 2)
    ) AS WeightedAvgCPU_MS
FROM sys.query_store_runtime_stats AS rs
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY i.start_time, i.end_time
ORDER BY i.start_time DESC;
```

**Illustrative output:**

| Interval (UTC) | Captured executions | Avg duration | Avg CPU |
|---|---:|---:|---:|
| 03:00–03:15 | 5,800 | 145 ms | 82 ms |
| 04:00–04:15 | 11,400 | 3,700 ms | 95 ms |
| 06:00–06:15 | 6,100 | 160 ms | 89 ms |

If duration goes up dramatically while CPU per query stays similar, many queries may be *waiting* instead of executing expensive work. But do not conclude that from averages alone: query mix can change. Compare named business queries and Query Store wait categories next.

**Practical interpretation:** “The database works normally before and after the rush, but during the rush the same business requests wait.” That's a much stronger hypothesis than “perhaps we need another CPU.”

---

## 5. Step 3 — Find the expensive queries during the actual incident window

We don't want the biggest query from last week. We want the statements that mattered **during the peak**, including statements whose execution plans changed.

### SQL Script 04 — Find top resource consumers in a chosen peak window

**Run on:** Query Store-capable platforms. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 04
PURPOSE: Find high-CPU / high-duration queries during a peak.
RUN IN: Affected database; Query Store must contain this window.
SAFETY: READ ONLY.

EDIT BOTH UTC TIME VALUES to match your incident.
Intervals that overlap the window are included in full;
this is an interval approximation, not per-execution timing.
*/
DECLARE @PeakFromUTC datetimeoffset = '2026-11-12T04:00:00+00:00';
DECLARE @PeakToUTC   datetimeoffset = '2026-11-12T05:00:00+00:00';

SELECT TOP (20)
    q.query_id,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / 1000.0 AS decimal(19, 1)) AS TotalCPU_MS,
    CAST(SUM(rs.avg_duration * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18, 1)) AS AvgDuration_MS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18, 1)) AS AvgLogicalReads,
    MIN(CAST(qt.query_sql_text AS nvarchar(500))) AS SQLSample
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
  ON qt.query_text_id = q.query_text_id
JOIN sys.query_store_plan AS p
  ON p.query_id = q.query_id
JOIN sys.query_store_runtime_stats AS rs
  ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE rs.execution_type = 0
  AND i.start_time < @PeakToUTC
  AND i.end_time > @PeakFromUTC
GROUP BY q.query_id, p.plan_id
ORDER BY TotalCPU_MS DESC;
```

**What are we looking for?** A stored procedure suddenly executed thousands of times, a single large scan dominating CPU, or an otherwise familiar query whose duration increased while its plan or parameters changed. If no relevant query appears, investigate uncaptured statements, aborted executions, client-side waits, and non-query resource consumers.

**Field note:** A query can become the top CPU consumer *because* traffic increased. That's an important workload finding, but it does not automatically mean the query has a new bad plan.

---

## 6. Step 4 — Ask Query Store what those queries were waiting for

A busy server isn't always CPU-bound. Think of a crowded bank: the customers may be queued behind one teller, even while the rest of the building's lights and computers are working fine.

### SQL Script 05 — Query-level wait categories during the peak

**Run on:** Query Store installations collecting wait statistics. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 05
PURPOSE: Rank Query Store WAIT CATEGORIES during the peak.
RUN IN: The affected database.
SAFETY: READ ONLY.

EDIT the UTC dates. Query Store must capture wait statistics.
One category combines multiple individual wait types.
*/
DECLARE @PeakFromUTC datetimeoffset = '2026-11-12T04:00:00+00:00';
DECLARE @PeakToUTC   datetimeoffset = '2026-11-12T05:00:00+00:00';

SELECT TOP (20)
    q.query_id,
    ws.wait_category_desc,
    CAST(SUM(ws.total_query_wait_time_ms)
         AS decimal(19, 0)) AS TotalWaitMS
FROM sys.query_store_wait_stats AS ws
JOIN sys.query_store_plan AS p
  ON p.plan_id = ws.plan_id
JOIN sys.query_store_query AS q
  ON q.query_id = p.query_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = ws.runtime_stats_interval_id
WHERE ws.execution_type = 0
  AND i.start_time < @PeakToUTC
  AND i.end_time > @PeakFromUTC
GROUP BY q.query_id, ws.wait_category_desc
ORDER BY TotalWaitMS DESC;
```

**Example result:**

| Query ID | Wait category | Total wait time |
|---:|---|---:|
| 2120 | Lock | 920,000 ms |
| 883 | CPU | 155,000 ms |
| 945 | Log IO | 75,000 ms |

This makes query 2120 an excellent next investigation target. The `Lock` category is a *lead*, not a confirmed offender. A wait category does not identify the blocking session or its business transaction—that requires live blocking evidence or a preexisting monitoring capture.

**Important measurement warning:** Aggregated wait time across many workers and executions can exceed the wall-clock duration of the incident. Do not compare total wait milliseconds directly with one user's response time.

---

## 7. Step 5 — Catch what is happening right now

Historical charts show the pattern. A live snapshot can identify the current culprit. Capture it during the next slowdown—or use an existing monitoring platform's samples if the incident is already over.

### SQL Script 06 — Current SQL requests, waits and blockers

**Run on:** SQL Server on-premises, SQL Server on Azure VM, and Azure SQL Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 06
PURPOSE: Spot slow, blocked or resource-hungry active requests.
PLATFORM: SQL Server, Azure VM, Managed Instance.
SAFETY: READ ONLY.

SQL Server 2022+ generally requires VIEW SERVER PERFORMANCE STATE.
Azure SQL Database has different DMV visibility; use its
platform-specific resource metrics and Query Store instead.
*/
SELECT TOP (30)
    SYSUTCDATETIME() AS CaptureTimeUTC,
    r.session_id,
    DB_NAME(r.database_id) AS DatabaseName,
    s.program_name,
    r.status,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time AS CurrentWaitMS,
    r.cpu_time AS CPU_MS,
    r.total_elapsed_time AS ElapsedMS,
    r.logical_reads,
    r.writes
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
  ON r.session_id = s.session_id
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**If you see:** many `LCK_M_%` waits with the same blocker, follow the locking branch. Many runnable requests alongside CPU pressure suggest scheduler contention. Many `WRITELOG` waits suggest log-throughput pressure; verify actual log metrics. `PAGEIOLATCH_%` suggests read waits; verify storage latency and workload I/O.

**Do not overread one snapshot:** A wait that lasts a few milliseconds is normal. Repeated samples or historical telemetry are more convincing.

### SQL Script 07 — Identify the blocking chain

**Run on:** SQL Server on-premises, SQL Server on Azure VM, Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 07
PURPOSE: Find blocked requests and the session they wait on.
SAFETY: READ ONLY.

A SLEEPING head blocker may not appear in sys.dm_exec_requests,
so join to sys.dm_exec_sessions to inspect open transactions.
Do NOT automatically KILL a session based on this output.
*/
SELECT TOP (40)
    r.session_id AS BlockedSession,
    r.blocking_session_id AS BlockingSession,
    r.wait_type,
    r.wait_time AS CurrentWaitMS,
    b.status AS BlockerSessionStatus,
    b.open_transaction_count AS BlockerOpenTransactions,
    b.last_request_end_time AS BlockerLastRequestEnd,
    b.program_name AS BlockerProgram
FROM sys.dm_exec_requests AS r
LEFT JOIN sys.dm_exec_sessions AS b
  ON b.session_id = r.blocking_session_id
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
```

**Example:** Twenty blocked requests all point to session 91. Session 91 is sleeping with one open transaction. This raises suspicion of an abandoned transaction. Confirm lock ownership and application activity before coordinating a commit, rollback, or—with explicit approval—session termination. Rollback can take longer than expected.

### SQL Script 08 — Is runnable work piling up?

**Run on:** SQL Server on-premises, SQL Server on Azure VM, Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 08
PURPOSE: Examine current scheduler queue pressure.
SAFETY: READ ONLY.

This is a MOMENT-IN-TIME measure. Capture repeated snapshots
at peak and quiet times instead of using a universal threshold.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    COUNT(*) AS OnlineVisibleSchedulers,
    SUM(runnable_tasks_count) AS RunnableTasks,
    SUM(current_tasks_count) AS CurrentTasks,
    SUM(work_queue_count) AS WorkQueueTasks
FROM sys.dm_os_schedulers
WHERE status = 'VISIBLE ONLINE';
```

If runnable work grows repeatedly during the peak and CPU is saturated, investigate expensive active queries and workload concurrency. If CPU remains moderate and many sessions are suspended on locks, increasing cores is unlikely to remove the blocking.

---

## 8. Step 6 — Check the jobs that run just when the trouble starts

Here is a practical experience many DBAs recognize: a batch job looked harmless at night when the data set was small. Months later it grows, its duration overlaps business hours, and the daily slowdown begins exactly when the job starts.

### SQL Script 09 — Find currently running SQL Agent jobs

**Run on:** SQL Server on-premises, SQL Server on Azure VM, and supported Azure SQL Managed Instance SQL Agent. **Safety:** Read-only. **Not for:** Azure SQL Database.

```sql
/*
CASE 004 - SCRIPT 09
PURPOSE: Find SQL Agent jobs running right now.
SAFETY: READ ONLY.

Requires permission to see SQL Agent job history/activity.
Execute in a context with access to msdb.
Azure SQL Database does NOT run SQL Server Agent.
*/
SELECT
    j.name AS JobName,
    a.start_execution_date AS JobStartLocal,
    a.last_executed_step_id,
    a.stop_execution_date AS JobStopLocal
FROM msdb.dbo.sysjobactivity AS a
JOIN msdb.dbo.sysjobs AS j
  ON j.job_id = a.job_id
WHERE a.session_id =
      (SELECT MAX(session_id) FROM msdb.dbo.syssessions)
  AND a.start_execution_date IS NOT NULL
  AND a.stop_execution_date IS NULL
ORDER BY a.start_execution_date;
```

**Check next:** SQL Agent's history for recent completed runs, job schedules, and whether batch operations overlap the morning demand curve. On Azure SQL Database, check Azure Elastic Jobs, Automation runbooks, Data Factory, Functions, and other application-side schedulers instead.

**Our fictional discovery:** At 10:00 AM, the `InventoryReconciliation` job begins a large update transaction. The new morning traffic surge sends dozens of order-entry sessions into the same rows or tables. The job is not necessarily expensive in CPU terms; it is **holding a lock while users wait**.

**Senior DBA field note:** When the database is fast again at 11:30, do not congratulate yourself on the sudden success of the optimizer. The blocking transaction may simply have finished.

---

## 9. Step 7 — Compare Azure resource limits to the incident window

Peak-hour SQL throttling can be service-tier-specific. In Azure SQL Database, look at resource percentages relative to the database's configured limits. In Managed Instance, use its instance-level resource history. On SQL Server VMs, monitor the guest OS and Azure VM/disk metrics together.

### SQL Script 10 — Azure SQL Database only

```sql
/*
CASE 004 - SCRIPT 10
PURPOSE: Recent Azure SQL Database resource consumption.
PLATFORM: Azure SQL Database ONLY.
SAFETY: READ ONLY.

One row about every 15 seconds; retained approximately 1 hour.
Percentages are relative to the database's service limits.
NOT supported in Azure SQL Managed Instance.
*/
SELECT TOP (60)
    end_time AS IntervalEndUTC,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**How to read it:** sustained values near the service limit that coincide with p95 spikes suggest saturation. High `avg_log_write_percent` directs you to log write patterns and the service's log throughput limit; high `max_worker_percent` suggests a concurrency/worker constraint. A brief spike is not, by itself, proof of the primary bottleneck.

### SQL Script 11 — Azure SQL Managed Instance only

```sql
/*
CASE 004 - SCRIPT 11
PURPOSE: Managed Instance resource history near peak hours.
PLATFORM: Azure SQL Managed Instance ONLY.
SAFETY: READ ONLY.

The view is instance-wide, with historical resource samples.
Check SKU and instance-generation specifics where applicable.
*/
SELECT TOP (80)
    start_time AS IntervalStartUTC,
    end_time AS IntervalEndUTC,
    sku,
    virtual_core_count,
    avg_cpu_percent,
    io_request,
    io_bytes_read,
    io_bytes_written
FROM sys.server_resource_stats
ORDER BY end_time DESC;
```

**Don't mix scopes:** Azure SQL Database's `sys.dm_db_resource_stats` and Managed Instance's `sys.server_resource_stats` are not interchangeable. For on-premises and Azure VMs, the equivalent correlation needs OS/VM CPU, disk latency, and instance metrics from your monitoring system.

---

## 10. Step 8 — Check storage latency when waits point to I/O

Not every peak slowdown is caused by locks. A heavy report or backup can compete for I/O with production queries, or a cloud disk can reach its provisioned throughput cap.

### SQL Script 12 — Identify candidate slow files

**Run on:** SQL Server on-premises, SQL Server on Azure VM, and Managed Instance where the necessary DMVs are accessible. **Safety:** Read-only.

```sql
/*
CASE 004 - SCRIPT 12
PURPOSE: Identify files with elevated average I/O latency.
SAFETY: READ ONLY.

IMPORTANT:
The DMV counters are CUMULATIVE, not peak-hour measurements.
Compare two samples or use your historical monitoring data.
These averages can conceal short peak-hour spikes.
*/
SELECT TOP (30)
    DB_NAME(vfs.database_id) AS DatabaseName,
    mf.name AS LogicalFile,
    mf.type_desc AS FileType,
    vfs.num_of_reads,
    CAST(1.0 * vfs.io_stall_read_ms /
         NULLIF(vfs.num_of_reads, 0) AS decimal(12, 2))
         AS AvgReadLatencyMS,
    vfs.num_of_writes,
    CAST(1.0 * vfs.io_stall_write_ms /
         NULLIF(vfs.num_of_writes, 0) AS decimal(12, 2))
         AS AvgWriteLatencyMS
FROM sys.dm_io_virtual_file_stats(NULL, NULL) AS vfs
JOIN sys.master_files AS mf
  ON mf.database_id = vfs.database_id
 AND mf.file_id = vfs.file_id
ORDER BY AvgWriteLatencyMS DESC;
```

**How to interpret:** A file with higher lifetime average latency is a candidate. It does not prove latency was high at 10:00 AM. Compare interval deltas and Azure disk/storage metrics, then ask which workload generated the I/O. Consider backup, reporting, scans, log write volume, disk IOPS and throughput limits.

---

## 11. Step 9 — Separate a capacity issue from a query or job issue

A business surge can expose a bottleneck that was always present, just previously hidden. To distinguish causes, reproduce realistic concurrency in an isolated environment with representative data volumes.

### Controlled performance test

Use a staging environment with production-like indexes, statistics, parameter skew, data volume, and as much infrastructure similarity as feasible.

1. Replay the healthy baseline workload using a load tool or representative application tests.
2. Ramp concurrency gradually: e.g., 25, 50, 100, then 200 active users, without overwhelming shared services.
3. Keep the same realistic read/write mix and request payload sizes.
4. Measure p50/p95/p99 latency, throughput, timeout rate, SQL waits, CPU, log writes, worker usage, and blocking.
5. Repeat once **without** the suspected batch job, then once **with** the job (staging only).
6. Change one variable at a time; record the new bottleneck and the results.

**Interpret the experiment:**

| Experiment result | What it suggests | Next move |
|---|---|---|
| Latency jumps only when batch job overlaps | Job contention | Examine transactions, scheduling and indexes |
| Latency rises with runnable queue and CPU saturation | CPU capacity or costly workload | Tune top consumers; assess capacity |
| CPU is moderate but lock waits explode | Blocking/lock contention | Shorten transactions, change access pattern |
| Azure log write approaches limit with longer commits | Log throughput bottleneck | Reduce write amplification or review tier |
| SQL query latency stable; API p95 jumps | App or downstream queueing | Inspect connection pools, app hosts, APIs |

**Important:** Observing correlation is not the same as proving causation. Use targeted changes or controlled replays to confirm the proposed explanation.

---

## 12. Step 10 — Mitigate safely while the business is waiting

In our fictional incident, the order-entry workload is blocked by the reconciliation job's long transaction. The team has proved the overlap using a job timeline and a blocking chain.

A suitable **temporary mitigation** might be to postpone noncritical reconciliation until after the order-entry rush. But we must involve the business owner. Deferring inventory adjustments may have operational or compliance consequences.

**Approved mitigation record:**

| Field | Example |
|---|---|
| Incident | INC-2026-004 |
| Proposed action | Pause future reconciliation runs during the 10–11 AM rush |
| Approval | Operations owner and incident commander |
| Expected impact | Order-entry lock waits decrease; reporting data may be delayed |
| Rollback trigger | Stock accuracy risk, missed deadline, or new performance regression |
| Evidence to capture | Job schedule, wait/blocked-session snapshots, p95 latency, job completion |

**Never run an unreviewed `KILL`, restart the instance, clear plan cache, disable locking, or globally change `MAXDOP` merely because peak hours are slow.** These actions can generate outages or remove the evidence you need.

---

## 13. Step 11 — Build the permanent fix

In the example, a single huge update transaction was a poor fit for interactive business traffic. The lasting repair is to redesign the maintenance operation and test it under peak-like concurrency.

Possible improvements include:

- Break the work into **small, bounded, restartable transactions**, with clear commit boundaries, retry/idempotency logic, and auditing.
- Support the batch's search predicates with a **benchmarked** index, provided write overhead and storage cost are acceptable.
- Avoid unnecessary full-table scans or sorts during peak windows.
- Choose a schedule based on business data-freshness requirements, not DBA convenience alone.
- Reduce chatty application requests, shorten user transactions, and review isolation-level options **only when correctness is preserved**.
- Increase CPU, worker, I/O, or service-tier capacity **only after** tuning and measurement show sustained limits.

### SQL Script 13 — Optional safe testing scaffold for a batch redesign

**Run on:** Nonproduction, after replacing placeholders. **Safety:** The example is a commented design pattern, **not a turnkey production update**.

```sql
/*
CASE 004 - SCRIPT 13
BATCH-DESIGN EXAMPLE ONLY — DO NOT RUN IN PRODUCTION.

Intent: Replace one very large transaction with bounded,
committed chunks only after business/consistency review.

Your implementation MUST define:
  - Exactly which rows qualify, with stable keys/order
  - Idempotency, retries, and progress checkpoints
  - Constraints, triggers and concurrent-update correctness
  - Max batch size and lock/log impact
  - Transaction rollback, deadlock retry, monitoring

Conceptual pseudocode:

WHILE (more eligible rows remain)
BEGIN
    BEGIN TRANSACTION;
        UPDATE TOP (500) ... WHERE ...;
        -- Record committed progress atomically.
    COMMIT TRANSACTION;

    -- Recheck queue depth/incident metrics before next batch.
END

Do not treat this as syntactically runnable SQL.
*/
```

**Why the caution?** “Commit every 500 rows” sounds simple until a mid-batch failure, duplicate processing, or concurrent update creates incorrect inventory. A faster incorrect database is not a successful performance fix.

---

## 14. Step 12 — Verify it during another comparable peak

Do **not** close the incident just because the application is fast at 6 PM. If the problem occurred only at 10 AM, the most persuasive verification is at 10 AM under comparable load.

### Example before-and-after comparison

| Metric | Peak before change | Comparable peak after change |
|---|---:|---:|
| Order-entry p95 latency | 7.2 sec | 380 ms |
| API requests per minute | 2,850 | 2,900 |
| Concurrent blocked requests | 53 | 1 |
| SQL Server CPU | 56% | 51% |
| Order-entry timeout rate | 9.4% | 0.2% |
| Inventory reconciliation | Long blocking transaction | Completed in controlled batches |

*Illustrative results only; compare similar days, workload volume, payloads and user concurrency.*

**Interpretation:** The fix improves latency at roughly the same or slightly higher throughput; lock waits fall and the business batch still completes. That is far more compelling than “I ran a query in SSMS and it was fast.”

### Closure checklist

- [ ] Exact peak start/end and timezone recorded.
- [ ] User-facing p95 latency and timeout rate compared against baseline.
- [ ] CPU, I/O, log and worker pressure captured for the same window.
- [ ] Blocking, waits, Query Store and jobs correlated—not just viewed separately.
- [ ] The suspected cause was confirmed with a controlled test or strong evidence.
- [ ] Immediate mitigation and permanent correction were approved and documented.
- [ ] Read/write correctness, concurrency, and batch completion validated.
- [ ] Rollback instructions and monitoring thresholds documented.
- [ ] Equivalent next business peak observed without regression.

---

## 15. DBA's one-page emergency quick-fix card

**Symptom:** Database is fine early and late, but slow during 10 AM–11 AM / month-end / seasonal business peaks.

**Question 1 — What changed at peak?** Traffic, batch jobs, parameter mix, app deployment, cloud scaling, or external calls?

**Question 2 — Where is the time spent?** Compare end-to-end app p95 against server-side query duration and waits in the *same interval*.

**Question 3 — Which evidence path?**

| Observation | First check | Likely next action |
|---|---|---|
| Long lock waits; many requests share blocker | Scripts 05–07 | Identify head transaction and job overlap |
| Runnable queue high, CPU busy | Scripts 04, 06, 08 | Tune top CPU users; evaluate capacity |
| Azure CPU/worker/data I/O/log % near limits | Script 10 | Query tuning, pool/tier assessment |
| Managed Instance CPU or I/O spikes | Script 11 | Review MI workload and capacity |
| File I/O latency grows in interval data | Script 12 + storage telemetry | Isolate hot files and workload |
| SQL is quick; API p95 still high | App APM and pool metrics | Fix client/app/downstream bottleneck |
| Job starts at exact slowdown time | Script 09, job records | Test rescheduling/shorter transactions |

**Mitigate:** Approve a reversible reduction of confirmed competing work. **Resolve:** Fix the underlying query, transaction, job, or capacity limit. **Verify:** Repeat the same business-hour workload and compare p95, throughput, waits, timeouts, and correctness.

> **The field lesson:** Peak-hour problems are not mysterious. The trick is to catch the database under the conditions that make it unhappy—and stop tuning conditions that don't exist when users are complaining.

---

## 16. Notes for the author and instructor

- The scenario, metrics, names and times are invented for training. Replace them with anonymized measurements if available.
- Leave all observational diagnostic scripts read-only. Put configuration changes and approved remediations in separate, clearly marked sections.
- Query Store runtime intervals are aggregates; report **app p95** from application telemetry, not by labeling Query Store average duration as p95.
- Check SQL Server version, edition, permission, Query Store capture mode, and Azure-specific availability before executing each example.
- Never promise that one index, more CPU, or moving a batch job automatically resolves every peak-hour incident. Use the **evidence → hypothesis → safe test → verified correction** pattern.

**End of Case 004.**


--


<a id="case-005"></a>
### Case 005 — Performance Collapses Immediately After Deployment

**Observed symptom:** New release triggers a spike.  
**Primary starting evidence:** Correlate release timestamp with Query Store plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“New release triggers a spike”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Find the deployment time and compare Query Store plan IDs, SQL changes, schema changes and application release metrics.
3. **Isolate root cause.** Separate query-plan regression from additional traffic, data changes, migrations or new indexes.
4. **Mitigate safely.** Roll back the implicated deployment or force a verified prior plan under change control. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct the code/index/statistics or compatibility change; remove temporary forced plan once stable. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Run the release regression suite and compare p95, query reads, errors and CPU with pre-release baseline. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

# Case 005 — Performance Collapses Immediately After Deployment



---

## 1. The 11:35 AM release that ruined everyone's lunch

It's Thursday morning. Your development team announces that the new release is ready. User acceptance testing passed, the deployment pipeline shows green, and the release manager sends the message every DBA likes to receive: “Deployment completed successfully.”

At 11:42 AM, the support channel lights up.

> “The Order History page is taking ten seconds to open. Checkout is timing out. It was perfectly fine before the release. Can we just restart SQL Server?”

This is a real-world pattern familiar to anyone who has supported a busy production system. The deployment succeeded **technically**—the files copied, scripts ran, and the website started—but the system did not succeed **operationally**. Users are paying the price.

The temptation is to blame the newest code immediately. Sometimes that is correct. Sometimes the release is simply when marketing launched a promotion and traffic quadrupled. Or a schema migration rebuilt an index, changing statistics. Or a long data migration is still running in the background.

Our job is to discover which of those explanations matches the evidence.

### Our fictional production incident

| Measurement | Before release | After release |
|---|---:|---:|
| Deployment completion | — | 11:35 AM |
| Order History endpoint p95 | 210 ms | 9.8 sec |
| Application timeout rate | 0.2% | 14.0% |
| CPU on the database platform | 36% | 82% |
| Average logical reads per target query | 310 | 96,000 |
| Query Store plan observed | Plan 701 | Plan 744 |
| Orders processed per minute | 920 | 450 |

*All names, dates, plan IDs, and measurements in this case are fictional examples for training. Times in the incident story are local business times unless a SQL example explicitly says UTC.*

**Field note from the DBA trenches:** “The release succeeded” is not the same as “the application works well under production load.” Database performance belongs in the deployment acceptance criteria, not in tomorrow's incident report.

---

## 2. Basic discussion — four reasons a release can make a database slow

Before opening SSMS, separate four possible causes:

1. **A changed SQL statement or plan.** The release altered a predicate, parameter type, join, query hint, stored procedure, or index. The optimizer chooses a costly access strategy.
2. **More work than before.** New code calls the same SQL ten times per page, pulls more rows, creates an N+1 query pattern, or attracts much more user traffic. Each query may be reasonably fast, but total load is not.
3. **A database or data change.** Index creation/removal, statistics refresh, compatibility-level change, schema migration, backfill, or bulk update changes the workload or plan choice.
4. **A non-SQL dependency.** Client connection pooling, authentication, network paths, cache misses, API serialization, or newly added downstream services slow the endpoint.

We will not confuse correlation with causation. We will build a timeline, compare evidence before and after the deployment, and only then select a fix.

### Our six-stage response

1. **Confirm and scope** — Establish what changed, exactly when, and who is affected.
2. **Collect evidence** — Compare Query Store, plans, waits, deployment and application metrics.
3. **Isolate** — Separate plan regression, new SQL volume, schema effects, and other causes.
4. **Mitigate safely** — Use an approved reversible action (for example, release rollback or temporary known-good plan forcing).
5. **Correct permanently** — Repair the verified application, query, indexing, statistics, or configuration defect.
6. **Verify and close** — Test reads, writes, correctness, errors, p95, throughput, and rollback readiness.

### Production safety before any script

- The diagnostic scripts below are **read-only**, except the explicitly marked optional change example, which is **commented out** by default.
- Run Query Store queries in the **affected database**. The first investigation is generally database-scoped; do not start by changing instance-wide settings.
- Dynamic-management-view visibility requires appropriate permissions. On SQL Server 2022/2025, many performance DMVs require `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE`; behavior differs by platform and role.
- Avoid executing heavy queries merely to capture actual plans during a production incident. Reproduce them against a representative nonproduction environment, or use already-collected safe telemetry.
- Do not assume that a rollback of a deployed application also reverses database schema or data migrations. Confirm migration reversibility with the release owner.

---

## 3. Step 1 — Put the deployment and incident on the same clock

The release manager says “11:35.” Azure Monitor uses UTC; the pipeline may show another time zone; Query Store stores time-zone-aware intervals. First, normalize timestamps and preserve the deployment ID, commit, migration batch, application version, and feature-flag changes.

**Ask for a minimal incident record:** exact release start/end in UTC; first failing request in UTC; impacted endpoints and tenants; deploy and migration logs; API latency and request rates; error counts; connection pool metrics; database CPU, I/O, waits; and whether the new version can be rolled back independently of database changes.

### SQL Script 01 — Identify platform and capture a synchronized timestamp

**Run on:** All listed SQL platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 01
PURPOSE: Capture database identity, server/platform and UTC time.
RUN ON: SQL Server, Azure VM, Azure SQL Database or Managed Instance.
SAFETY: READ ONLY.

NOTE:
  EngineEdition = 5 usually identifies Azure SQL Database.
  EngineEdition = 8 identifies Azure SQL Managed Instance.
  Other values do not distinguish on-premises SQL Server from Azure VM.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    SYSDATETIMEOFFSET() AS LocalTimeWithOffset,
    DB_NAME() AS CurrentDatabase,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**How to read it:** Save this timestamp with your snapshots. If you compare release logs in local time with Query Store in UTC, convert them explicitly; otherwise you may end up blaming a query plan that changed *after* the actual incident.

---

## 4. Step 2 — Check whether Query Store has usable evidence

Query Store is the database flight recorder: it retains query identities, compiled plans, aggregated execution metrics, and—when configured—query-level wait categories. It is invaluable for release regressions because the worst request may already be finished by the time you connect.

But the recorder must have been collecting during the incident. A `READ_ONLY` Query Store, a short retention period, or changed query identity can leave gaps.

### SQL Script 02 — Inspect Query Store health

**Run on:** Query Store-capable SQL Server, Azure SQL Database, Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 02
PURPOSE: Confirm Query Store collected data during deployment.
RUN IN: The affected user database.
SAFETY: READ ONLY.

If state is READ_ONLY or OFF, missing Query Store rows do not
prove that the application did not run the query.
*/
SELECT
    actual_state_desc,
    desired_state_desc,
    readonly_reason,
    current_storage_size_mb,
    max_storage_size_mb,
    interval_length_minutes,
    query_capture_mode_desc,
    wait_stats_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** `READ_WRITE` generally means Query Store can collect new runtime information. `READ_ONLY` may mean storage quota or another limit stopped collection; investigate the reason instead of enabling or clearing anything in the middle of an outage.

**Important limitation:** Query Store reports **aggregated time intervals**, not a row for every HTTP request. A normal interval might straddle the release time, and asynchronous flushing can delay visibility of the latest data. Its average SQL duration is **not** API p95 latency.

---

## 5. Step 3 — See whether database execution changed when the release landed

Think like a detective building a timeline. If server-side query duration rises at 11:35 while the application starts failing at 11:42, that is meaningful. But we still need to know *which* statements worsened.

### SQL Script 03 — Query Store timeline around the release

**Run on:** All supported Query Store platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 03
PURPOSE: Show database-wide SQL duration and CPU by Query Store interval.
RUN IN: The affected database.
SAFETY: READ ONLY.

CHANGE THE UTC WINDOW below to match your deployment.
The window is illustrative; do not reuse the date blindly.

UNITS: avg_duration and avg_cpu_time are MICROSECONDS.
Divide by 1000 to report MILLISECONDS.

WARNING: These are weighted averages of completed SQL executions,
NOT API p95 latency. A workload-mix shift can change the averages.
*/
DECLARE @StartUTC datetimeoffset(0) = '2026-11-12T09:00:00+00:00';
DECLARE @EndUTC   datetimeoffset(0) = '2026-11-12T14:00:00+00:00';

SELECT
    i.start_time AS IntervalStartUTC,
    i.end_time AS IntervalEndUTC,
    SUM(rs.count_executions) AS CompletedExecutions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)
    ) AS WeightedAvgDuration_MS,
    CAST(
        SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)
    ) AS WeightedAvgCPU_MS
FROM sys.query_store_runtime_stats AS rs
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE rs.execution_type = 0
  AND i.end_time > @StartUTC
  AND i.start_time < @EndUTC
GROUP BY i.start_time, i.end_time
ORDER BY i.start_time;
```

### Fictional output

| UTC interval | Completed SQL executions | Weighted average duration | Weighted average CPU |
|---|---:|---:|---:|
| 10:00–11:00 | 31,400 | 120 ms | 78 ms |
| 11:00–12:00 | 35,200 | 1,750 ms | 920 ms |
| 12:00–13:00 | 37,100 | 2,480 ms | 1,570 ms |

**What does the DBA learn?** SQL duration and CPU increased in the deployment period. But the 11:00–12:00 Query Store interval contains activity both before and after 11:35; it cannot isolate the exact minute on its own. Pair it with application deployment logs or a more granular monitor.

**A small but useful habit:** Tell the application team whether the delay exists in SQL **execution**, in **result delivery**, or later in the **HTTP request**. A slow API after release is not always a slow database.

---

## 6. Step 4 — Find the specific queries that regressed

Now we move from “the database feels slower” to “this query became ten times more expensive.”

### SQL Script 04 — Compare query IDs in clean before/after windows

**Run on:** All supported Query Store platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 04
PURPOSE: Rank the same Query Store query_id before and after release.
RUN IN: The affected database.
SAFETY: READ ONLY.

SET TWO NON-OVERLAPPING UTC WINDOWS FULLY OUTSIDE THE RELEASE.
Example: deployment at 11:35 UTC; compare 10–11 with 12–13.
Only whole Query Store intervals contained in a window are counted.
If your Query Store interval is too coarse, adjust analysis windows
or use APM / Azure Monitor data for precise release-minute comparisons.

IMPORTANT:
- Queries newly introduced by the release may have NO 'before' row.
- Recreated modules can receive new query identities.
- Grouping by query_id does not prove the same parameter distribution.
*/
DECLARE @BeforeStart datetimeoffset(0) = '2026-11-12T10:00:00+00:00';
DECLARE @BeforeEnd   datetimeoffset(0) = '2026-11-12T11:00:00+00:00';
DECLARE @AfterStart  datetimeoffset(0) = '2026-11-12T12:00:00+00:00';
DECLARE @AfterEnd    datetimeoffset(0) = '2026-11-12T13:00:00+00:00';

;WITH Windowed AS
(
    SELECT
        p.query_id,
        CASE
            WHEN i.start_time >= @BeforeStart
             AND i.end_time <= @BeforeEnd THEN 'Before'
            WHEN i.start_time >= @AfterStart
             AND i.end_time <= @AfterEnd THEN 'After'
        END AS Phase,
        rs.count_executions,
        rs.avg_duration,
        rs.avg_cpu_time,
        rs.avg_logical_io_reads
    FROM sys.query_store_plan AS p
    JOIN sys.query_store_runtime_stats AS rs
        ON rs.plan_id = p.plan_id
    JOIN sys.query_store_runtime_stats_interval AS i
        ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE rs.execution_type = 0
), PerPhase AS
(
    SELECT
        query_id, Phase,
        SUM(count_executions) AS Executions,
        SUM(avg_duration * count_executions)
           / NULLIF(SUM(count_executions), 0) / 1000.0 AS AvgMs,
        SUM(avg_cpu_time * count_executions)
           / NULLIF(SUM(count_executions), 0) / 1000.0 AS AvgCpuMs,
        SUM(avg_logical_io_reads * count_executions)
           / NULLIF(SUM(count_executions), 0) AS AvgLogicalReads
    FROM Windowed
    WHERE Phase IS NOT NULL
    GROUP BY query_id, Phase
)
SELECT TOP (25)
    b.query_id,
    b.Executions AS BeforeExecutions,
    a.Executions AS AfterExecutions,
    CAST(b.AvgMs AS decimal(18,1)) AS BeforeAvgMs,
    CAST(a.AvgMs AS decimal(18,1)) AS AfterAvgMs,
    CAST(a.AvgMs / NULLIF(b.AvgMs,0) AS decimal(18,1)) AS SlowdownFactor,
    CAST(b.AvgLogicalReads AS decimal(18,1)) AS BeforeLogicalReads,
    CAST(a.AvgLogicalReads AS decimal(18,1)) AS AfterLogicalReads
FROM PerPhase AS b
JOIN PerPhase AS a
    ON b.query_id = a.query_id
WHERE b.Phase = 'Before' AND a.Phase = 'After'
ORDER BY (a.AvgMs - b.AvgMs) * a.Executions DESC;
```

### Fictional results

| Query ID | Before avg | After avg | Before reads | After reads | Slowdown |
|---:|---:|---:|---:|---:|---:|
| 1832 | 145 ms | 8,900 ms | 310 | 96,000 | 61.4x |
| 2054 | 75 ms | 100 ms | 220 | 245 | 1.3x |
| 1720 | 31 ms | 33 ms | 90 | 94 | 1.1x |

Query 1832 clearly deserves immediate attention. Its average logical reads rose from hundreds to tens of thousands. That points toward substantially more data access—but we still need to explain *why*.

**Field note:** The query with the worst slowdown factor is not necessarily the one causing the most business impact. Prioritize the regression's **total additional resource cost**, affected user journey, frequency, and criticality. Query 1832 may dominate, while an individually slower query that runs once per day may not matter.

---

## 7. Step 5 — Find its text and compare the plans

### SQL Script 05 — Look up the query and its recorded plans

**Run on:** All supported Query Store platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 05
PURPOSE: Retrieve SQL text and plan metadata for a known query_id.
RUN IN: The affected database.
SAFETY: READ ONLY.

Replace 1832 with the query_id found by Script 04.
For large XML, inspect only the selected plan in SSMS.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    q.query_id,
    p.plan_id,
    p.is_forced_plan,
    p.compatibility_level,
    p.last_compile_start_time,
    p.last_execution_time,
    p.force_failure_count,
    p.last_force_failure_reason_desc,
    LEFT(t.query_sql_text, 2000) AS SqlText,
    TRY_CAST(p.query_plan AS xml) AS CompiledPlanXml
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS t
    ON t.query_text_id = q.query_text_id
JOIN sys.query_store_plan AS p
    ON p.query_id = q.query_id
WHERE q.query_id = @QueryId
ORDER BY p.plan_id;
```

**In SSMS:** Open the XML plans side by side. Focus on scans vs. seeks, estimated rows, joins, implicit conversions, memory grants, and index choices. Query Store plans are *compiled* plans; they do not contain all the actual runtime row counts from a particular execution.

### Our fictional evidence

- **Plan 701, before release:** Index Seek on `IX_Orders_Customer_OrderDate`; about 310 logical reads per execution.
- **Plan 744, after release:** Large scan plus sort; about 96,000 logical reads per execution.
- **Deployment diff:** A new date-formatting predicate was introduced in the Order History query.

This makes a newly introduced SQL expression a plausible root cause. We now need to reproduce it on representative data and compare results—not simply declare that every index scan is wrong.

### SQL Script 06 — Check query-level wait categories

**Run on:** SQL Server 2017+ with Query Store wait capture, Azure SQL Database, Managed Instance. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 06
PURPOSE: See where the query spent waiting time in the after window.
RUN IN: The affected database.
SAFETY: READ ONLY.

Waits are aggregated by Query Store interval and plan.
They are not a direct p95 response-time measurement.
*/
DECLARE @QueryId bigint = 1832;
DECLARE @StartUTC datetimeoffset(0) = '2026-11-12T12:00:00+00:00';
DECLARE @EndUTC datetimeoffset(0)   = '2026-11-12T13:00:00+00:00';

SELECT
    w.plan_id,
    w.wait_category_desc,
    SUM(w.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS w
JOIN sys.query_store_plan AS p
    ON p.plan_id = w.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = w.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND w.execution_type = 0
  AND i.start_time >= @StartUTC
  AND i.end_time <= @EndUTC
GROUP BY w.plan_id, w.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**How to interpret:** Dominant buffer I/O waits suggest slow or excessive physical reads; CPU-related categories indicate scheduling pressure; lock categories raise blocking questions. Wait categories point you toward evidence, not toward an automatic fix. If no wait data appears, verify that capture was enabled and the interval was retained.

---

## 8. Step 6 — Was it really a plan regression?

The release may have made SQL slower without changing plans at all. A few essential comparisons:

| Evidence | Most likely direction |
|---|---|
| Same statement, new plan, much higher reads | Investigate plan-choice regression, statistics, indexes, parameter sensitivity |
| New statement appears only after release | Investigate changed SQL and new workload; it may have no matching old `query_id` |
| Same plan, executions per minute jump 10x | Investigate application call frequency, N+1 calls, new traffic |
| Application HTTP p95 rises, SQL duration stable | Investigate app processing, connection pooling, network, downstream dependencies |
| Queries wait behind a long schema migration | Investigate locks, DDL, backfill and migration transaction design |
| CPU/data I/O/log percentages hit cloud tier limits | Investigate resource saturation; optimize or scale with evidence |

### SQL Script 07 — Look at live requests and blocking

**Run on:** On-premises SQL Server, SQL Server on Azure VM, Managed Instance. **Safety:** Read-only. Azure SQL Database permissions and visibility are database-scoped and vary by tier; use per-database views and Azure tooling there.

```sql
/*
CASE 005 - SCRIPT 07
PURPOSE: Inspect current long-running or blocked user requests.
SAFETY: READ ONLY.

A session can appear slow because it is WAITING, not using CPU.
Do not kill a blocker without proving ownership and impact.
*/
SELECT TOP (25)
    r.session_id,
    r.database_id,
    s.program_name,
    r.status,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time AS WaitMs,
    r.cpu_time AS CpuMs,
    r.total_elapsed_time AS ElapsedMs,
    r.logical_reads
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Many `LCK_M_%` waits point toward lock contention; a high CPU and logical-read request may be inefficient; `ASYNC_NETWORK_IO` may indicate slow client consumption. Do not assume the first symptom proves the cause.

---

## 9. Step 7 — Examine the database changes made by the deployment

A release can change a stored procedure, remove an index, introduce a computed predicate, alter column types, change compatibility level, or bulk-update data distribution. It can also create a new Query Store identity if a module was dropped and recreated.

The **authoritative change list** is your migration repository and deployment audit, not an inference from object timestamps.

### SQL Script 08 — Check potentially modified objects

**Run on:** All listed SQL platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 08
PURPOSE: Find objects with recent metadata modification times.
RUN IN: The affected database.
SAFETY: READ ONLY.

CAUTION:
- modify_date is a clue, not a comprehensive DDL audit trail.
- It can change for reasons other than a direct code release.
- Compare results with release pipeline/migration logs.
*/
SELECT TOP (30)
    SCHEMA_NAME(o.schema_id) AS SchemaName,
    o.name AS ObjectName,
    o.type_desc,
    o.create_date,
    o.modify_date
FROM sys.objects AS o
WHERE o.is_ms_shipped = 0
ORDER BY o.modify_date DESC;
```

### SQL Script 09 — Examine statistics on a suspected table

**Run on:** All listed SQL platforms when the table exists. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 09
PURPOSE: Check recent statistics updates and modifications.
RUN IN: The affected database.
SAFETY: READ ONLY.

Change dbo.Orders to the actual affected table.
If the table does not exist, this returns no rows.
modification_counter applies to the statistics' leading column;
it is not a perfect measure of all changed table rows.
*/
SELECT
    s.name AS StatisticsName,
    p.last_updated,
    p.rows,
    p.rows_sampled,
    p.modification_counter
FROM sys.stats AS s
CROSS APPLY sys.dm_db_stats_properties(
    s.object_id, s.stats_id
) AS p
WHERE s.object_id = OBJECT_ID(N'dbo.Orders')
ORDER BY p.last_updated DESC;
```

**What do we do with these results?** If a statistic changed around deployment and the plan's row estimates became bad, consider a targeted statistics correction **after** comparing execution plans and data distribution. An indiscriminate `UPDATE STATISTICS` against every table may cause new recompiles and additional regressions; avoid the shotgun approach.

---

## 10. Step 8 — Don't overlook workload volume and scheduled jobs

The database might be doing a thousand reasonable things instead of one unreasonable thing. Query Store has per-query execution counts; compare **executions per minute** and total CPU, not just average duration.

Ask the developer: “Did your release add a lookup inside a loop? Did the page change from one API call to 100 calls? Did a new feature flag turn on a costly report?”

### SQL Script 10 — Find currently running SQL Agent jobs

**Run on:** On-premises SQL Server, SQL Server on Azure VM, supported Managed Instance SQL Agent. **Not Azure SQL Database.** **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 10
PURPOSE: Show SQL Agent jobs active at the time of investigation.
SAFETY: READ ONLY.
PLATFORM: SQL Server / Azure VM / Managed Instance SQL Agent.
NOT SUPPORTED: Azure SQL Database.

This is a CURRENT-state query, not a historical deployment audit.
Ask for job history if the deployment has already ended.
*/
SELECT
    j.name AS JobName,
    a.start_execution_date AS JobStartTime,
    a.last_executed_step_id
FROM msdb.dbo.sysjobactivity AS a
JOIN msdb.dbo.sysjobs AS j ON j.job_id = a.job_id
WHERE a.session_id =
    (SELECT MAX(session_id) FROM msdb.dbo.syssessions)
  AND a.start_execution_date IS NOT NULL
  AND a.stop_execution_date IS NULL
ORDER BY a.start_execution_date;
```

A schema migration that is still updating millions of rows may be more urgent than one slightly worse SELECT plan. Be cautious: interrupting a large data migration may require a long rollback and might leave application/database version compatibility in a complex state.

---

## 11. Step 9 — Azure SQL: confirm that the release didn't hit a service-tier limit

On Azure SQL Database, a release might double log writes or introduce much more parallel work. That can hit the configured service-tier limit even though no single query looks disastrous.

### SQL Script 11 — Azure SQL Database only: recent resource pressure

```sql
/*
CASE 005 - SCRIPT 11
PURPOSE: Check Azure SQL Database compute, I/O, log and worker limits.
SAFETY: READ ONLY.
RUN ON: Azure SQL Database only (not Managed Instance).

Recent detail is retained for about one hour; for earlier events,
use historical Azure Monitor data or appropriate historical views.
*/
SELECT TOP (60)
    end_time,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

If CPU, data I/O, or log-write percentages consistently approach the tier limit during the incident, investigate the workload causing that demand. A temporary scale-up can be a mitigation under approved cloud change procedures, but it should not hide an obvious application defect.

### SQL Script 12 — Azure SQL Managed Instance only

```sql
/*
CASE 005 - SCRIPT 12
PURPOSE: Examine recent Managed Instance resource use.
SAFETY: READ ONLY.
RUN ON: Azure SQL Managed Instance only.

MI does not use sys.dm_db_resource_stats for this purpose.
*/
SELECT TOP (60)
    end_time,
    avg_cpu_percent,
    io_request,
    io_bytes_read,
    io_bytes_written,
    virtual_core_count
FROM sys.server_resource_stats
ORDER BY end_time DESC;
```

**For SQL Server on Azure VMs:** Correlate SQL waits with Azure Monitor VM CPU, managed-disk IOPS/throughput, storage latency and VM sizing. The database engine sees SQL Server, but the underlying resource ceilings are different from an on-premises SAN.

---

## 12. Step 10 — Reproduce the changed query without making production worse

Return to our Order History example. The deployment diff shows that the developer changed a date filter to format the database column into a display string.

### The new query — a risky pattern

```sql
/*
TRAINING EXAMPLE — NOT AN INSTRUCTION TO RUN AGAINST PRODUCTION.
Assumes dbo.Orders has an OrderDate datetime/datetime2 column.
Formatting the indexed column for filtering can obstruct efficient
range access and may require evaluating many rows.
*/
DECLARE @OrderDayText varchar(10) = '2026-11-12';

SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE CONVERT(varchar(10), OrderDate, 120) = @OrderDayText;
```

This form uses a conversion on the *column*, which can make it harder for the optimizer to use an `OrderDate` index as a simple range seek. You must still inspect the plan before declaring it the culprit.

### The proposed rewrite — a seek-friendly range predicate

```sql
/*
TRAINING EXAMPLE — TEST IN STAGING BEFORE ANY RELEASE.
This half-open date interval retains all times on the target day
when OrderDate stores dates in the same intended timezone.

Check business timezone semantics and output equivalence first.
*/
DECLARE @OrderDay date = '2026-11-12';

SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= @OrderDay
  AND OrderDate < DATEADD(day, 1, @OrderDay);
```

**What should improve?** On a suitable index, the rewritten predicate can let SQL Server seek directly to the relevant time range instead of scanning and converting many rows. But an index seek is not automatically faster for every data distribution. Measure actual logical reads, CPU, elapsed time, returned row counts and plan shape using representative data.

### SQL Script 13 — Use IO and TIME measurements in a safe test

**Run on:** Representative staging environment. **Caution:** The selected workload may still be expensive. Do not use this as a production stress test.

```sql
/*
CASE 005 - SCRIPT 13
PURPOSE: Compare a candidate query and the pre-release version.
RUN ON: Representative nonproduction dataset.
SAFETY: SELECT example, but potentially expensive on a large table.

Statistics IO: logical/physical reads by object.
Statistics TIME: parse/compile and execution CPU/elapsed time.
Always compare the same parameters and result correctness.
*/
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

DECLARE @OrderDay date = '2026-11-12';

SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= @OrderDay
  AND OrderDate < DATEADD(day, 1, @OrderDay);

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**Interpretation:** If the rewrite reduces logical reads from ~96,000 to ~300 without changing the business result set, and it remains stable across representative date ranges and concurrent users, that is strong evidence for the fix. Also test the **writes**: a new index may speed reads but slow inserts and updates.

---

## 13. Step 11 — Restore service using the least risky reversible action

At this point, the business is asking for a decision, not another dashboard. We have several possible actions; choose only the one the evidence justifies.

| Confirmed situation | Mitigation to consider | What must be checked first |
|---|---|---|
| Newly released application code causes failures | Roll back application binary or disable a feature flag | Database schema compatibility and effect on in-flight transactions |
| One existing query has a verified plan-choice regression | Temporarily force a tested, known-good Query Store plan | Correct query_id, old plan_id, parameters, and unforce rollback |
| New reporting feature adds excessive workload | Limit traffic or disable noncritical feature | Business approval, customer impact, and alerting |
| Migration is blocking users | Pause/reschedule only when safely interruptible | Transaction state, migration recovery strategy, data correctness |
| Azure tier reaches limits at expected load | Temporarily scale capacity under change control | Cost, operation constraints, service impact, and continued optimization |

### SQL Script 14 — Optional Query Store plan forcing and explicit rollback

**Run on:** Supported Query Store platforms, in the affected database. **Safety:** CHANGES BEHAVIOR; commands deliberately disabled.

```sql
/*
CASE 005 - SCRIPT 14
PURPOSE: TEMPORARY mitigation for a PROVEN plan-choice regression.

REQUIREMENTS BEFORE UNCOMMENTING:
1. Confirm query 1832 is exactly the affected statement.
2. Confirm plan 701 exists for THIS query_id.
3. Test representative parameter/data distributions.
4. Obtain production change approval and record owner.
5. Define a short monitoring interval and an unforce trigger.

FORCING IS NOT GUARANTEED TO REPRODUCE THE IDENTICAL PLAN.
Do not force an old plan blindly after schema changes.
*/

-- APPLY ONLY WITH APPROVAL:
-- EXEC sys.sp_query_store_force_plan
--     @query_id = 1832,
--     @plan_id = 701;

-- ROLLBACK / STOP FORCING IF PERFORMANCE REGRESSES:
-- EXEC sys.sp_query_store_unforce_plan
--     @query_id = 1832,
--     @plan_id = 701;
```

**Think of plan forcing as a temporary detour around roadworks.** It may restore service quickly while engineering corrects the road. It is not an excuse to leave the defect in the application permanently.

### SQL Script 15 — Monitor the forcing outcome

**Run on:** Supported Query Store platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 15
PURPOSE: Confirm forced-plan metadata and detect forcing failure.
SAFETY: READ ONLY.

The is_forced_plan flag does not prove that every execution
actually achieved a fast plan. Also compare runtime statistics.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    query_id,
    plan_id,
    is_forced_plan,
    force_failure_count,
    last_force_failure_reason_desc,
    last_execution_time
FROM sys.query_store_plan
WHERE query_id = @QueryId
ORDER BY plan_id;
```

**Caution:** A deployment rollback can be harder than it sounds. Reverting application code may not undo data transformations or DDL. If schema and application versions are incompatible, a **forward corrective release** may be safer than a blind rollback. Decide with the release manager, database owner and application team.

---

## 14. Step 12 — Build the durable solution

For our fictional incident, the correct long-term fix is to restore a seek-friendly Order History date predicate, compare execution plans, and ensure parameter values and data distribution behave well under the real workload.

A practical production change package should contain:

- **Root cause statement:** New `CONVERT(varchar(10), OrderDate, 120)` predicate in release X caused substantially higher reads for Order History under the observed data distribution.
- **Minimal correction:** Use a type-correct half-open date range while preserving user-visible date/time semantics.
- **Test evidence:** Representative small, large, and skewed parameter sets; identical result sets; reads/CPU/elapsed comparisons; application concurrency replay.
- **Side effects:** Check index maintenance, other endpoints, writes, lock duration, and any parameter-sensitive plans.
- **Deployment plan:** Named owner, tested rollback or forward-fix strategy, error budget and monitoring.
- **Temporary controls cleanup:** Remove forced plans/feature flags after a sustained healthy verification window and confirmation that the permanent fix stands alone.

**What if the release did not change the query?** Follow the evidence. If a migration changed statistics, investigate estimates and targeted statistics; if throughput jumped, fix excessive calls; if the deployment changed compatibility level, compare plans and database-scoped settings; if API time increased but Query Store stayed flat, investigate outside SQL.

---

## 15. Step 13 — Verify the fix against the pre-release baseline

A single fast SSMS run at 5 PM does not close an 11:35 AM production regression. Verify **the same business transaction and equivalent concurrency**.

### SQL Script 16 — Confirm target-query performance after remediation

**Run on:** Supported Query Store platforms. **Safety:** Read-only.

```sql
/*
CASE 005 - SCRIPT 16
PURPOSE: Summarize the target query's completed execution metrics
         during the post-remediation monitoring window.
RUN IN: The affected database.
SAFETY: READ ONLY.

Fill in the UTC window for your actual remediation.
This is NOT application p95; get p95 and errors from APM.
*/
DECLARE @QueryId bigint = 1832;
DECLARE @StartUTC datetimeoffset(0) = '2026-11-12T14:00:00+00:00';
DECLARE @EndUTC   datetimeoffset(0) = '2026-11-12T15:00:00+00:00';

SELECT
    p.query_id,
    p.plan_id,
    SUM(rs.count_executions) AS CompletedExecutions,
    CAST(SUM(rs.avg_duration * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,1)) AS WeightedAvgDurationMs,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,1)) AS WeightedAvgCpuMs,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS WeightedAvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= @StartUTC
  AND i.end_time <= @EndUTC
GROUP BY p.query_id, p.plan_id
ORDER BY WeightedAvgDurationMs DESC;
```

### Fictional before/incident/after comparison

| KPI | Before release | During incident | After approved fix |
|---|---:|---:|---:|
| Order History API p95 | 210 ms | 9.8 sec | 230 ms |
| Target-query avg logical reads | 310 | 96,000 | 325 |
| Database CPU at comparable load | 36% | 82% | 39% |
| Timeout rate | 0.2% | 14.0% | 0.3% |
| Orders processed/min | 920 | 450 | 935 |
| Result-set correctness | Pass | Pass | Pass |
| Critical write workflows | Pass | Degraded | Pass |

*Illustrative values; a real DBA must capture the incident and verification data and confirm a comparable request mix.*

### What makes the result convincing?

The corrected query's reads and duration return near baseline, the endpoint p95 improves, timeouts collapse, and business throughput recovers. Just as important, **writes, transaction correctness and related endpoints still work**. We have solved the business incident, not just improved one SQL chart.

### Production closure checklist

- [ ] Exact deployment ID, UTC timestamp, and first failing request recorded.
- [ ] Confirmed whether SQL time, query volume, blocking, or non-SQL time increased.
- [ ] Identified the affected query_id and verified whether its identity changed after deployment.
- [ ] Compared Query Store plan IDs, logical reads, CPU, waits, and execution frequency.
- [ ] Reviewed deployment code, schema migrations, statistics changes, and background work.
- [ ] Logged mitigation approver, change operator, user impact, and rollback trigger.
- [ ] Tested the permanent correction on representative data and load.
- [ ] Validated read and write business behavior, not just latency.
- [ ] Compared application p95, errors, throughput, and SQL resource metrics with baseline.
- [ ] Checked and removed temporary plan forcing when the permanent solution is proven.
- [ ] Added a regression test or release gate to prevent recurrence.
- [ ] Recorded the incident lesson and monitoring thresholds for the next release.

---

## 16. DBA's one-page emergency quick-fix card

**Problem:** Production latency or timeouts start immediately after a new application/database deployment.

**First five minutes**

1. Pin down exact deployment and incident timestamps **in UTC**; get release ID, changed SQL, schema/data migrations, and feature flags.
2. Confirm the affected endpoint(s) and whether SQL server-side time or only HTTP time deteriorated.
3. Inspect Query Store health; compare completed query duration, CPU, reads, and execution counts around release.
4. Identify the most costly regressed query and compare its query ID, plans and parameter distribution.
5. Inspect current blockers and Azure/VM resource ceilings if the slowdown is still happening.

**Decision table**

| You observe | Do this next |
|---|---|
| Same SQL, new slow plan | Compare plans, parameters and estimates; consider temporary tested plan forcing |
| New SQL introduced by release | Reproduce on staging; review code and indexing |
| Same SQL plan, far more calls | Investigate new feature, request volume, N+1 calls, rate limiting |
| Locks or schema migration | Investigate open transactions and migration strategy; coordinate safe containment |
| Cloud resource limit reached | Optimize demand, then consider approved temporary scaling |
| SQL time stable but API slow | Investigate application, connection pool, network and serialization |

**Approved mitigation:** Revert only the reversible, implicated part of the release, disable a verified faulty feature, or temporarily force a known-good plan when eligible. Record who approved the action and the rollback trigger.

**Close only when:** The same workload at comparable concurrency meets p95/error/throughput goals; query resources are near baseline; business writes and data correctness are verified; temporary controls have an owner and cleanup plan.

> **Senior DBA's final lesson:** A green deployment pipeline is not a green performance dashboard. When a release makes SQL Server slow, prove which part changed, fix the smallest confirmed cause, and make the next release safer.

---

## 17. Instructor notes for the professional book series

Use this chapter as a model for the remaining cases:

- **Start with a story.** A real support call helps readers recognize the symptom under pressure.
- **Explain the idea before the SQL.** Readers should know why they are running a script, not merely how.
- **Label every script.** Platform, permissions, safety status, placeholders, and what columns mean must be obvious.
- **Show sample output and interpretation.** Queries without an explanation are not training materials.
- **Separate diagnosis from a fix.** A new plan or new wait alone does not prove the root cause.
- **Give a safe mitigation and a lasting repair.** Temporary plan forcing is not a permanent substitute for correcting defective code.
- **End with business verification.** SQL metrics must agree with application response time, correctness, and throughput.

**Suggested hands-on lab:** Load a representative Orders dataset in a nonproduction environment; benchmark an indexed half-open date filter; change to a date-to-string predicate; compare Query Store plans, duration and reads; revert the query; verify correctness and performance under realistic concurrency. Never perform the deliberate regression in a production database.

**Publishing note:** SQL examples are educational and have not been executed against a specific customer's database. Validate each on the intended engine/version and against actual schemas before production use.


<a id="case-006"></a>
### Case 006 — A Dashboard Becomes Slow as Data Grows

**Observed symptom:** Read-heavy report latency.  
**Primary starting evidence:** Track logical reads, scans and filter selectivity.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Read-heavy report latency”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure dashboard query reads, joins, scans, estimated row counts and data-volume growth over time.
3. **Isolate root cause.** Test selective date/customer filters and identify whether joins or client rendering dominate.
4. **Mitigate safely.** Temporarily constrain date ranges or switch to a precomputed report if business-approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Create tested covering/filtered indexes, aggregate incrementally and rewrite repeated scans. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify dashboard correctness and p95 load time at current and projected data volumes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.
---
# Case 006 — A Dashboard Becomes Slow as Data Grows



---

## 1. The Monday-morning dashboard mystery

It is Monday, 9:30 AM. You have just checked the overnight backups and confirmed that the production databases are online. For a moment, the monitoring dashboard is green, and your coffee is still warm.

Then Finance calls.

> “The Sales Dashboard used to open in three seconds. Now it takes nearly 45 seconds. It sometimes times out. Nobody changed the report. Could you give SQL Server more RAM?”

You check the host. CPU is not pegged. Memory seems stable. No obvious blocking chain is keeping users waiting. That makes the request for more memory an attractive but unproven solution.

You ask one question: “How much has the sales table grown since the report was first released?”

The development team checks. Six months ago, `dbo.SalesOrders` held approximately **2 million rows**. Today, it holds **42 million**.

The report's SQL has not changed. The amount of work has.

### Fictional incident baseline

| Measurement | Six months ago | During incident |
|---|---:|---:|
| SalesOrders row count | ~2 million | ~42 million |
| Dashboard application p95 load time | 3.2 sec | 44.8 sec |
| Dashboard-query average logical reads | 19,000 pages | 510,000 pages |
| Dashboard-query average SQL duration | 1.4 sec | 31.0 sec |
| Database CPU utilization | 34% | 49% |
| User-visible timeout rate | 0.1% | 8.6% |

*All incident measurements, company names, tables, and SQL identifiers are illustrative. They are not observations from a real server. Use the scripts only after adapting the example schema to your own environment.*

**Field note:** A query that is fast with two million rows is not necessarily a scalable query. Data growth is the pressure test that discovers shortcuts hidden by small test datasets.

---

## 2. Basic discussion — why a working report becomes a slow report

Think of a small shop. Counting every item on the shelf is reasonable when the shop has 500 products. It becomes an expensive daily ritual when the shop grows to 500,000 products.

A SQL dashboard can fall into the same trap. It may scan years of orders, perform a date conversion on every row, join to customer tables, aggregate results, and send far more data to the web application than a chart needs.

Three concepts help us make sense of the problem:

- **Logical reads** are reads of 8 KB data pages from SQL Server's buffer pool. Many logical reads often mean a query is doing considerable work—even if those pages are already in memory. One logical read is not the same thing as one physical disk I/O.
- **Selectivity** describes how narrowly a predicate filters rows. “Last seven days for one customer” may touch far less data than “all customers for ten years.”
- **Execution plans** describe how SQL Server retrieves, joins, sorts, and aggregates rows. A scan is not inherently wrong; it may be the best plan when a report needs a large share of a table.

A useful fourth concept is **end-to-end dashboard time**. The database may finish aggregating data quickly while the application spends another 20 seconds transferring, transforming, and rendering results.

### The six-stage response

1. **Confirm and scope** — Define the affected dashboard, business time window, parameter values, application latency, and historical baseline.
2. **Collect evidence** — Measure table size, Query Store runtime history, logical reads, plans, waits, and application timing.
3. **Isolate the cause** — Compare broad versus selective filters, join behavior, result size, SQL execution time, and client rendering.
4. **Mitigate safely** — With business approval, limit expensive report ranges or switch to a validated precomputed version.
5. **Correct permanently** — Tune predicates, choose tested indexes, reduce repeated scans, or introduce incrementally maintained aggregates.
6. **Verify and close** — Prove numerical correctness, response-time improvement, write-workload safety, and performance at projected data volumes.

### Safety and platform notes

- Scripts labeled **READ-ONLY** inspect metadata or run SELECT queries. Large SELECTs can still use CPU, memory, and I/O. Run expensive reproductions against a production-like staging copy, not a stressed production database.
- Run Query Store scripts in the **affected database**. Query Store has to have captured the workload. Its metrics summarize SQL execution, not web-browser page-rendering time.
- `dbo.SalesOrders`, `dbo.Customers`, `OrderDate`, `OrderAmount`, `CustomerID`, and `Region` are **example names**. They will not exist on every SQL Server.
- Diagnostic DMV permissions vary by product and SQL Server release. For example, many SQL Server 2022/2025 DMVs require `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE`; Azure SQL Database has database-scoped access rules.
- SQL Server on an Azure VM uses the SQL Server engine and VM/storage monitoring. Azure SQL Database has service-tier limits and a different Azure resource view. Hybrid reporting adds network and cross-environment dependencies.
- Index creation, changing report semantics, and summary-table maintenance are **change operations**. The examples for them are disabled or explicitly labeled as staging-only.

---

## 3. Step 1 — Establish the affected environment and timeline

Start with the fundamentals. Which database is slow? Which service tier is involved? Which dashboard filters were used? Did the incident begin suddenly, or did the latency slowly climb for months?

### SQL Script 01 — Identify the database and engine (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 01
PURPOSE: Confirm which environment you are inspecting.
APPLIES: SQL Server, Azure VM, Azure SQL Database, Managed Instance.
SAFETY: READ-ONLY.
NOTE: Capture times in UTC; record your application timezone separately.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**Interpretation.** You are establishing the diagnostic context, not measuring performance. `EngineEdition = 5` identifies Azure SQL Database and `8` identifies Azure SQL Managed Instance. SQL Server on a VM and SQL Server on-premises cannot be reliably distinguished by this property alone.

**Ask the application team for:** Dashboard URL and request correlation ID; date/customer filters; expected row count; exact timeout; p50/p95 page-load timing; result payload size; and comparison with the same filter six months ago, if recorded.

**Pause & inspect:** If SQL Server is healthy and the report is slow only when loading a browser chart, could the result transfer or rendering stage dominate? Keep that possibility open.

---

## 4. Step 2 — Prove that the underlying table grew

Data growth is our first hypothesis. Let's measure the current volume without launching a potentially costly `COUNT(*)` of every row.

### SQL Script 02 — Approximate row count and data pages (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 02
PURPOSE: Estimate row count and base-table page usage.
APPLIES: SQL Server, Azure VM, Azure SQL Database, Managed Instance.
SAFETY: READ-ONLY; metadata-based estimate.
IMPORTANT: index_id 0 or 1 avoids multiplying the row count by
           the number of nonclustered indexes.
*/
SELECT
    OBJECT_SCHEMA_NAME(ps.object_id) AS SchemaName,
    OBJECT_NAME(ps.object_id) AS TableName,
    SUM(ps.row_count) AS ApproxRows,
    SUM(ps.used_page_count) AS BasePagesUsed,
    CAST(SUM(ps.used_page_count) * 8.0 / 1024
        AS decimal(18,1)) AS BaseUsedMB
FROM sys.dm_db_partition_stats AS ps
WHERE ps.object_id = OBJECT_ID(N'dbo.SalesOrders')
  AND ps.index_id IN (0, 1)
GROUP BY ps.object_id;
```

**How to read it.** `ApproxRows` is an approximate current row count, not a monthly growth history. `BaseUsedMB` estimates pages counted for the table's base storage representation—not the total size of every supporting nonclustered index. On columnstore, memory-optimized, or special storage structures, interpret these page counts carefully.

**Example output:** `ApproxRows = 42,000,000` and `BaseUsedMB = 9,850.0`. These are illustrative values.

To prove actual growth, compare this snapshot with prior monitoring records, database inventory reports, ETL counts, or retained storage/row-count snapshots. Query Store does not serve as a historical table-row-count database.

**Field note:** When Finance says “we haven't changed the report,” ask if they've changed the amount of data, the selected date range, or the number of customers. Query text is only one part of workload shape.

---

## 5. Step 3 — Find the dashboard SQL in Query Store

Now identify the exact query or stored procedure used by the dashboard. A busy dashboard may call multiple SQL statements, not one. Ask for the SQL text, stored procedure name, or trace/correlation identifier before guessing.

### SQL Script 03 — Find candidate dashboard queries (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 03
PURPOSE: Find Query Store entries referencing the example table.
APPLIES: All SQL platforms covered by this book, when Query Store
         is supported, enabled, and has captured the relevant query.
SAFETY: READ-ONLY.
NOTE: Replace the distinctive SQL fragment below.
*/
DECLARE @Search nvarchar(200) = N'%SalesOrders%';

SELECT TOP (30)
    q.query_id,
    q.query_hash,
    q.object_id,
    LEFT(qt.query_sql_text, 1600) AS StatementText
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON q.query_text_id = qt.query_text_id
WHERE qt.query_sql_text LIKE @Search
ORDER BY q.query_id DESC;
```

**How to read it.** The `query_id` becomes your investigation key. Confirm the matching SQL text and database; a broad text search can return multiple unrelated queries or miss dynamic SQL formatted differently.

Suppose the candidate dashboard statement has **query_id 2405**. This value is fictional. Replace it with the actual ID returned by your system.

### SQL Script 04 — Compare Query Store metrics across recent intervals (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 04
PURPOSE: See how one query's execution cost changes over time.
APPLIES: SQL Server, Azure SQL Database, Azure SQL Managed Instance.
SAFETY: READ-ONLY.
NOTE: Query Store duration and CPU are in microseconds.
      Average logical IO reads are 8-KB page reads.
      Query Store intervals are not HTTP p95 measurements.
*/
DECLARE @QueryId bigint = 2405; -- Replace this ID.

SELECT
    i.start_time AS IntervalStartUTC,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         / 1000.0 AS decimal(18,1)) AS AvgDurationMS,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         / 1000.0 AS decimal(18,1)) AS AvgCPUMS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS AvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0  -- Successful executions only
  AND i.start_time >= DATEADD(DAY, -7, SYSUTCDATETIME())
GROUP BY i.start_time, p.plan_id
ORDER BY i.start_time DESC, p.plan_id;
```

**Important detail:** Query Store can contain more than one runtime-statistics row for a plan and interval, especially for the active interval. The query uses execution-weighted aggregates to combine them. Historical charts can still have gaps due to retention or capture settings.

### Example result

| Interval | Plan | Executions | Avg duration | Avg CPU | Avg logical reads |
|---|---:|---:|---:|---:|---:|
| Earlier week | 510 | 170 | 1,400 ms | 700 ms | 19,000 |
| Current week | 510 | 182 | 31,000 ms | 17,400 ms | 510,000 |

*Example values are made up; use real Query Store interval timestamps for investigation.*

The plan ID stayed the same, but resource consumption grew dramatically. That makes **the amount of work per execution** a candidate cause. It is not yet proof: different date ranges or customer mixes could account for the change.

**Decision point:** If average logical reads are stable but application page-load time rises, investigate fetching, serialization, and rendering. If logical reads climb with the selected date span, focus on the SQL access path.

---

## 6. Step 4 — Measure one query with STATISTICS IO and TIME

Query Store gives the historical picture. `SET STATISTICS IO` and `SET STATISTICS TIME` let us examine an individual controlled execution.

**Use this in a representative staging environment.** A 42-million-row report can be expensive simply to reproduce. Never run an unbounded full-table benchmark on a struggling production server.

### SQL Script 05 — Baseline the current dashboard query (STAGING READ TEST)

```sql
/*
CASE 006 — SCRIPT 05
PURPOSE: Measure reads and timing of a representative report query.
RUN ON: A staging/test copy with realistic data distribution.
SAFETY: SELECT-ONLY, but potentially resource intensive.
ASSUMED SCHEMA: dbo.SalesOrders(OrderID, CustomerID,
                OrderDate, OrderAmount).
*/
DECLARE @StartDate date = '2026-10-01';
DECLARE @EndDate   date = '2026-10-31';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT
    CONVERT(date, o.OrderDate) AS SalesDate,
    COUNT_BIG(*) AS OrderCount,
    SUM(o.OrderAmount) AS TotalSales
FROM dbo.SalesOrders AS o
WHERE CONVERT(date, o.OrderDate)
      BETWEEN @StartDate AND @EndDate
GROUP BY CONVERT(date, o.OrderDate)
ORDER BY SalesDate;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**What to look for in SSMS Messages:** A line similar to `Table 'SalesOrders'. Scan count 1, logical reads 510000, physical reads 0 ...` and elapsed/CPU timings. Physical reads of zero do **not** prove the query is cheap. SQL Server may be doing a half-million logical page reads from cached memory.

**Caution:** `Scan count` does not directly equal “number of full table scans.” Interpret scan count together with the actual execution plan and the reads.

### Why this query may be expensive

The expression `CONVERT(date, o.OrderDate)` occurs on the filtered column. SQL Server may sometimes optimize certain date conversions into a range access, so **do not claim that every such conversion forces a scan**. In practice, test a clearly sargable half-open date range and compare real plans and reads. The `GROUP BY` date conversion is a different issue: grouping after filtering may still be appropriate.

---

## 7. Step 5 — Rewrite the filter to limit rows early

Let's change the predicate while preserving the original inclusive calendar-date semantics.

### SQL Script 06 — Candidate sargable date-range query (STAGING READ TEST)

```sql
/*
CASE 006 — SCRIPT 06
PURPOSE: Use a half-open date range to support index range access.
RUN ON: Staging first; verify date boundaries and data correctness.
SAFETY: SELECT-ONLY.
ASSUMPTIONS: OrderDate is datetime/datetime2 in the intended
             business timezone and the end date is not 9999-12-31.
*/
DECLARE @StartDate date = '2026-10-01';
DECLARE @EndDate   date = '2026-10-31';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT
    CONVERT(date, o.OrderDate) AS SalesDate,
    COUNT_BIG(*) AS OrderCount,
    SUM(o.OrderAmount) AS TotalSales
FROM dbo.SalesOrders AS o
WHERE o.OrderDate >= @StartDate
  AND o.OrderDate < DATEADD(DAY, 1, @EndDate)
GROUP BY CONVERT(date, o.OrderDate)
ORDER BY SalesDate;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Instructor's explanation:** An index can be much more useful when the query asks for a contiguous range of dates. A *seek* does not automatically beat a *scan* if 80% of the table qualifies, however; SQL Server may reasonably scan a table for broad historical reports.

**Illustrative benchmark** (not a promised result):

| Measurement | Original version | Candidate version |
|---|---:|---:|
| Logical reads | 510,000 | 62,000 |
| SQL elapsed | 31.0 sec | 4.8 sec |
| Returned day groups | 31 | 31 |
| Aggregated revenue | Same | Same |

If both queries return the same daily amounts and the candidate materially reduces reads, we have evidence that the rewritten filter helps this workload.

**Time-zone caveat:** If the stored timestamps are UTC but the dashboard uses local business dates, translate boundaries deliberately. A simple local-date cast against UTC timestamps may not preserve the user's expected date range.

---

## 8. Step 6 — Look at the actual plan, not just the elapsed seconds

An execution plan tells you whether the query performs a large scan, expensive sort or hash aggregate, repeated lookups, or other heavy operations.

### SQL Script 07 — Retrieve captured Query Store plans (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 07
PURPOSE: Retrieve Query Store's captured compiled execution plans.
SAFETY: READ-ONLY.
NOTE: These are stored/compiled plans, not actual runtime row
      counts. Obtain an actual plan in a controlled test session.
*/
DECLARE @QueryId bigint = 2405; -- Replace with verified ID.

SELECT
    p.plan_id,
    p.is_forced_plan,
    p.last_execution_time,
    TRY_CONVERT(xml, p.query_plan) AS QueryPlanXML
FROM sys.query_store_plan AS p
WHERE p.query_id = @QueryId
ORDER BY p.last_execution_time DESC;
```

**How to read the plan:**

- **Large table or clustered-index scan:** Is it reading substantially more rows than the dashboard needs? Or is the report genuinely requesting a large fraction of the table?
- **Estimated versus actual rows:** Big estimate errors can lead to an inappropriate join choice or memory grant.
- **Expensive sort or hash aggregate:** Determine whether grouping huge datasets or spilling to tempdb dominates.
- **Repeated key lookups:** A supporting index might help, but a new wide index may add heavy write cost.
- **Join multiplication:** If dimension tables are not unique on the joining key, row counts and SUM totals can be inflated—not just slower.

**Important:** Read the complete plan. A warning icon is a clue, not a final root-cause verdict.

---

## 9. Step 7 — Confirm whether joins make the dashboard expensive

Suppose the dashboard groups orders by customer region. If each order is joined to a large customer dimension or an incorrectly duplicated dimension, execution cost—and possibly the revenue total—can grow.

### SQL Script 08 — Investigate potential join fan-out (STAGING READ TEST)

```sql
/*
CASE 006 — SCRIPT 08
PURPOSE: Check whether the customer join key is unique.
RUN ON: Staging or a safe copy if the dimension table is large.
SAFETY: SELECT-ONLY.
ASSUMED SCHEMA: dbo.Customers(CustomerID, Region).
*/
SELECT TOP (20)
    c.CustomerID,
    COUNT_BIG(*) AS DimensionRowsForCustomer
FROM dbo.Customers AS c
GROUP BY c.CustomerID
HAVING COUNT_BIG(*) > 1
ORDER BY DimensionRowsForCustomer DESC;
```

**Interpretation:** If `CustomerID` is supposed to be unique, a returned row exposes a data/modeling defect. A duplicated customer row can multiply matching orders and overstate revenue. A slow dashboard with wrong financial totals is a much bigger problem than a slow dashboard alone.

If the dimension represents slowly changing history with multiple rows by design, do **not** delete those rows. Instead join on the correct version-effective date or surrogate key.

### SQL Script 09 — Example selective join for a regional report (STAGING READ TEST)

```sql
/*
CASE 006 — SCRIPT 09
PURPOSE: Aggregate only the requested date range and region.
RUN ON: Representative test environment.
ASSUMPTION: Customers has one matching row per CustomerID.
SAFETY: SELECT-ONLY.
*/
DECLARE @StartDate date = '2026-10-01';
DECLARE @EndDate date = '2026-10-31';
DECLARE @Region nvarchar(50) = N'West';

SELECT
    CONVERT(date, o.OrderDate) AS SalesDate,
    COUNT_BIG(*) AS OrderCount,
    SUM(o.OrderAmount) AS TotalSales
FROM dbo.SalesOrders AS o
JOIN dbo.Customers AS c
    ON c.CustomerID = o.CustomerID
WHERE o.OrderDate >= @StartDate
  AND o.OrderDate < DATEADD(DAY, 1, @EndDate)
  AND c.Region = @Region
GROUP BY CONVERT(date, o.OrderDate)
ORDER BY SalesDate;
```

**What to compare:** Is the main cost the Orders range, the Customer lookup, or the aggregate? Compare the customer distribution, join plan, and output counts for small and large regions.

---

## 10. Step 8 — Inspect existing indexes before proposing another one

A covering index can eliminate expensive base-table lookups, but it also consumes storage and increases the cost of `INSERT`, `UPDATE`, and `DELETE`. Never build an index merely because the missing-index feature suggests one.

### SQL Script 10 — Inspect indexes on the report table (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 10
PURPOSE: Inspect current index key and included columns.
SAFETY: READ-ONLY.
RUN ON: The affected database.
*/
SELECT
    i.name AS IndexName,
    i.type_desc AS IndexType,
    i.is_unique,
    ic.key_ordinal,
    ic.is_included_column,
    c.name AS ColumnName
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
    ON i.object_id = ic.object_id
   AND i.index_id = ic.index_id
JOIN sys.columns AS c
    ON c.object_id = ic.object_id
   AND c.column_id = ic.column_id
WHERE i.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id, ic.key_ordinal,
         ic.is_included_column, ic.index_column_id;
```

**How to read it:** If `OrderDate` appears as a leading index key and `OrderAmount` is available at the leaf level (as a key or included column), the optimizer may already have an efficient access path. Investigate whether the existing index is actually selected and whether a large fraction of rows still qualifies.

### SQL Script 11 — Candidate index change (DISABLED; APPROVAL REQUIRED)

```sql
/*
CASE 006 — SCRIPT 11
PURPOSE: Example date-first covering index candidate.
SAFETY: CHANGES SCHEMA — COMMENTED OUT BY DEFAULT.

BEFORE ENABLING:
1. Compare existing indexes for overlap and redundant coverage.
2. Benchmark SELECT reads/latency on representative data.
3. Measure INSERT/UPDATE/DELETE and maintenance overhead.
4. Check storage, logging, edition/service-tier, and deployment window.
5. Obtain change approval and plan rollback.
*/

/*
CREATE INDEX IX_SalesOrders_OrderDate_CustomerID
ON dbo.SalesOrders (OrderDate, CustomerID)
INCLUDE (OrderAmount);
*/

/*
ROLLBACK EXAMPLE — ONLY under approved change control:
DROP INDEX IX_SalesOrders_OrderDate_CustomerID
ON dbo.SalesOrders;
*/
```

**Why choose those columns?** `OrderDate` supports a common date range. `CustomerID` may help a subsequent join. `OrderAmount` can avoid fetching the base row just to calculate revenue. But a customer-specific report may benefit from a different key order, such as `(CustomerID, OrderDate)`.

**Field note:** An index that makes a dashboard fly but doubles order-entry write latency is not a successful optimization. Check both sides of the business.

---

## 11. Step 9 — Decide when the dashboard needs a different architecture

What if the report asks for ten years of sales totals? Even a well-indexed query may need to aggregate millions of orders every time an executive opens the page.

Sometimes the problem isn't a bad plan. It's a report design that performs a major calculation repeatedly.

A common alternative is an **incrementally maintained summary table**: calculate daily sales totals once, update them as new or corrected orders arrive, and let the dashboard read a few hundred summary rows instead of millions of transactions.

### SQL Script 12 — Prototype the daily summary calculation (STAGING READ TEST)

```sql
/*
CASE 006 — SCRIPT 12
PURPOSE: Prototype daily aggregates from detailed orders.
RUN ON: Staging / representative test copy.
SAFETY: SELECT-ONLY; may scan many rows.
NOTE: In a production design, account for returns, cancellations,
      corrections, late-arriving data, and business timezone.
*/
DECLARE @StartDate date = '2026-10-01';
DECLARE @EndDate date = '2026-10-31';

SELECT
    CONVERT(date, OrderDate) AS SalesDate,
    COUNT_BIG(*) AS OrderCount,
    SUM(OrderAmount) AS TotalSales
FROM dbo.SalesOrders
WHERE OrderDate >= @StartDate
  AND OrderDate < DATEADD(DAY, 1, @EndDate)
GROUP BY CONVERT(date, OrderDate)
ORDER BY SalesDate;
```

A production summary design needs an ownership and freshness contract:

- How often should it refresh—every minute, every hour, or nightly?
- Does a cancellation subtract revenue? What if an order is backdated?
- Will the ETL use an idempotent checkpoint or change-tracking/watermark method?
- How is a missed or failed batch replayed without double-counting?
- How do we reconcile totals with the authoritative order ledger?

Do not introduce an always-stale cache in exchange for a pretty performance graph. Finance may quite reasonably prefer a slower correct number to a fast wrong one.

---

## 12. Step 10 — Separate SQL execution time from dashboard rendering

The SQL query can finish in 600 ms while the browser takes another 15 seconds drawing charts or serializing an enormous JSON payload.

Ask the application team to instrument four timings independently:

| Stage | Example metric | Owner |
|---|---|---|
| Connection acquisition | Connection-pool wait | Application team |
| Database execution / result delivery | Query Store and client command timings | DBA + application team |
| Server-side transformation | JSON serialization and application CPU | Application team |
| Browser rendering | Page/visual paint time and payload size | Front-end team |

For a reporting endpoint that returns 150,000 detailed rows but displays 31 daily bars, the solution may be to return only 31 aggregated records. A better SQL index alone cannot fix unnecessary browser work.

**DBA lesson:** Measure what the user feels (end-to-end p95) and what SQL does (query CPU, reads, waits, duration). Neither metric tells the whole story by itself.

---

## 13. Step 11 — Check Azure-specific resource ceilings

Azure SQL Database workloads may slow because of CPU, data I/O, or log-write limits defined by the purchased service tier. Observe the tier metrics at the same time as the dashboard spike before recommending scaling.

### SQL Script 13 — Azure SQL Database resource pressure (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 13
PURPOSE: Check recent Azure SQL Database resource utilization.
APPLIES: Azure SQL Database only.
NOT FOR: Azure SQL Managed Instance.
SAFETY: READ-ONLY.
*/
SELECT TOP (60)
    end_time,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**How to interpret it:** Persistent values close to 100% indicate resource pressure relative to a service-tier limit. They do not identify the offending query. Correlate the same interval with Query Store and application telemetry. A very expensive reporting query may need rewriting even when a higher tier would temporarily hide the symptom.

For **Azure SQL Managed Instance**, use Managed Instance resource telemetry (including `sys.server_resource_stats`, where available) and Azure Monitor. For **SQL Server on Azure VMs**, inspect host CPU, storage IOPS/latency, and VM/disk limits in addition to SQL metrics. In **hybrid environments**, measure the cross-network round trip, report-data transfer, and the location of reporting/ETL dependencies.

---

## 14. Step 12 — Prove the new query returns the correct business answer

We should never exchange financial correctness for speed. A change to date filters, joins, or summary logic must preserve order counts and sales totals for the same business inputs.

### SQL Script 14 — Reconcile old and candidate aggregation (STAGING TEST)

```sql
/*
CASE 006 — SCRIPT 14
PURPOSE: Compare original and candidate daily aggregates.
RUN ON: Staging. May perform two expensive reads.
SAFETY: SELECT-ONLY.
NOTE: Compare using the same date boundaries and filters.
*/
DECLARE @StartDate date = '2026-10-01';
DECLARE @EndDate date = '2026-10-31';

;WITH OldResult AS
(
    SELECT CONVERT(date, OrderDate) AS SalesDate,
           COUNT_BIG(*) AS OrderCount,
           SUM(OrderAmount) AS TotalSales
    FROM dbo.SalesOrders
    WHERE CONVERT(date, OrderDate)
          BETWEEN @StartDate AND @EndDate
    GROUP BY CONVERT(date, OrderDate)
),
NewResult AS
(
    SELECT CONVERT(date, OrderDate) AS SalesDate,
           COUNT_BIG(*) AS OrderCount,
           SUM(OrderAmount) AS TotalSales
    FROM dbo.SalesOrders
    WHERE OrderDate >= @StartDate
      AND OrderDate < DATEADD(DAY, 1, @EndDate)
    GROUP BY CONVERT(date, OrderDate)
)
SELECT
    COALESCE(o.SalesDate, n.SalesDate) AS SalesDate,
    o.OrderCount AS OldCount,
    n.OrderCount AS NewCount,
    o.TotalSales AS OldSales,
    n.TotalSales AS NewSales
FROM OldResult AS o
FULL OUTER JOIN NewResult AS n
  ON o.SalesDate = n.SalesDate
WHERE o.SalesDate IS NULL OR n.SalesDate IS NULL
   OR o.OrderCount <> n.OrderCount
   OR o.TotalSales <> n.TotalSales
   OR (o.TotalSales IS NULL AND n.TotalSales IS NOT NULL)
   OR (o.TotalSales IS NOT NULL AND n.TotalSales IS NULL)
ORDER BY SalesDate;
```

**Expected outcome:** No rows returned *when both forms are logically equivalent for the tested schema and date semantics*. If rows appear, stop and investigate differences before shipping the change. A zero-row result in one test interval does not prove correctness for every timezone, status filter, and historical correction case.

---

## 15. Step 13 — Verify performance at today's and tomorrow's data sizes

A report that works at 42 million rows can become slow again at 100 million. Performance verification needs to model current and projected data volume.

### Example acceptance criteria (illustrative, set with the business)

| Metric | Before | Proposed acceptance target |
|---|---:|---:|
| Dashboard p95 load time | 44.8 sec | <= 4 sec at similar concurrency |
| SQL query average logical reads | 510,000 | <= 65,000 pages for the same filters |
| Dashboard timeouts | 8.6% | < 0.5% |
| Read results and sales totals | Historical baseline | Exact business-equivalent results |
| Order-entry write latency | Current baseline | No unacceptable regression |
| Projected 100M-row performance | Not tested | Load-test and record result |

Do not treat these example thresholds as Microsoft product standards. SLOs must come from your own product requirements and business owners.

### SQL Script 15 — Monitor query performance after the change (READ-ONLY)

```sql
/*
CASE 006 — SCRIPT 15
PURPOSE: Confirm SQL duration and reads remain improved.
SAFETY: READ-ONLY.
NOTE: Uses Query Store's recent successful executions.
      Do not label average SQL duration as application p95.
*/
DECLARE @QueryId bigint = 2405; -- Change to actual (possibly new) ID.

SELECT
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         / 1000.0 AS decimal(18,1)) AS AvgDurationMS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS AvgLogicalReads,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         / 1000.0 AS decimal(18,1)) AS AvgCPUMS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND rs.last_execution_time >= DATEADD(HOUR, -4, SYSUTCDATETIME())
GROUP BY p.plan_id
ORDER BY AvgDurationMS DESC;
```

**Important:** Rewriting SQL may create a **new Query Store query ID**. If so, find the new statement and compare its results with the original query ID. Comparing two different parameter distributions or report date ranges is not a fair before/after benchmark.

### Verification checklist

- [ ] The customer-visible dashboard p95 is within the approved target at comparable concurrency.
- [ ] SQL logical reads, duration, CPU, and waits improved for the same selected filters.
- [ ] The actual execution plan confirms a plausible reason for the improvement.
- [ ] Financial totals, record counts, date boundaries, null handling, and join correctness are preserved.
- [ ] Inserts and updates remain healthy if an index or materialized summary was added.
- [ ] The report is acceptable for broad historical ranges and projected growth—not just last week's data.
- [ ] Azure service-tier and storage metrics have acceptable headroom where relevant.
- [ ] The temporary date-limit/report fallback has a removal plan and accountable owner.
- [ ] A repeatable performance regression test is added to the release process.

---

## 16. Root-cause decision table — what should I do next?

| Evidence | Working explanation | Next DBA action |
|---|---|---|
| Logical reads rise with date span | The query processes much more source data | Compare selective range queries and the actual plan |
| Similar reads, much slower execution | Waits, I/O, CPU pressure, blocking, or memory | Compare waits, concurrency, and resource metrics |
| A new plan appears with worse estimates | Plan or statistics regression | Inspect statistics, cardinality, parameters, and plan operators |
| Date filter wraps an indexed column | Index range access may be less effective | Benchmark equivalent half-open range predicate |
| Many key lookups on a selective query | Index does not cover needed output | Consider a targeted index after write-cost testing |
| Large scans for all-history reporting | The workload legitimately requests most rows | Evaluate preaggregation, partitioning strategy, or analytical architecture |
| SQL returns fast, web page still slow | Fetching/serialization/rendering bottleneck | Reduce returned rows and trace application timings |
| Join increases row count unexpectedly | Data-model or join cardinality problem | Validate dimension uniqueness and join semantics |
| Azure data I/O near service limit | Resource ceiling may contribute | Find expensive statements; optimize before scaling |
| Fast after query change, write latency worsens | Index or summary maintenance trade-off | Rebalance design and validate full workload |

---

## 17. Safe mitigation vs. permanent correction

**Mitigation:** Temporarily restrict the default dashboard to the last 30 or 90 days *only if the business accepts that scope*, or temporarily route the dashboard to an approved, sufficiently fresh precomputed dataset. Label the visible date range clearly. Establish who authorized the change and when it will be reviewed.

**Permanent correction:** Tune a verified high-read query, correct non-sargable or unnecessarily broad filtering, validate join cardinality, add an index only after comparing current index coverage, or adopt a summary/reporting architecture with well-defined refresh and reconciliation behavior.

**Rollback triggers:** Unexpected changes in totals, unacceptable order-entry write latency, sustained CPU/log pressure, or data-refresh failures. A new index can be dropped after approved review; an altered ETL or reporting path may require a more involved rollback.

**Why not just scale the server?** Capacity is sometimes the right answer. But if the dashboard doubles its reads every time the dataset doubles, a bigger server may simply postpone the next incident. Optimize the measured inefficiency first, then size for legitimate business growth.

---

## 18. DBA's one-page emergency quick-fix card

**Symptom:** A dashboard that was fast months ago now times out while other application functions remain normal.

**First ten minutes:**

1. Confirm dashboard filters, current p95, recent incidents, request IDs, and expected results.
2. Establish current table/data volume and retrieve the historical growth trend.
3. Find the dashboard query in Query Store and compare average duration, CPU, reads, and plan IDs.
4. If safe, reproduce representative filters in staging with `SET STATISTICS IO/TIME`.
5. Compare actual plans, row estimates, date-range selectivity, joins, and data returned to the client.

**If you find…**

- **Unnecessary whole-history reading:** Filter earlier, return smaller aggregates, or introduce validated summary data.
- **Bad join cardinality:** Correct the join/model before tuning indexes; wrong totals are a correctness defect.
- **Missing useful access path:** Benchmark a narrow covering index, including write cost and maintenance.
- **SQL fast, browser slow:** Trace payload size, network transfer, serialization, and rendering.
- **Azure service-tier limit:** Verify resource saturation, optimize heavy queries, and consider capacity after evidence.

**Close only when:** The same business filters produce correct numbers; user p95 improves at comparable concurrency; SQL reads and resource usage are controlled; and the design passes projected data-growth testing.

> **Senior DBA's lesson:** You cannot stop a successful business from producing more data. You can stop a dashboard from doing unnecessary work every time someone opens it.

---

## 19. Instructor notes and hands-on lab

**Training objective:** Teach learners how to move from the vague complaint “our dashboard is getting slower” to a quantified, repeatable diagnosis involving row counts, logical reads, plan quality, filter selectivity, join correctness, and end-to-end response time.

**Hands-on lab (nonproduction):**

1. Create or use a representative `SalesOrders` dataset at two different sizes; retain a consistent distribution of order dates and customers.
2. Run the same broad dashboard query at both sizes and record reads, CPU, duration, and the plan.
3. Apply the half-open date-range rewrite and measure again with identical filters.
4. Check current indexes; add a candidate covering index only in the lab; benchmark both dashboard reads and order-entry writes.
5. Compare a daily aggregation prototype with the detailed query, including returned totals and freshness requirements.
6. Test a broad historical range and a future-growth volume—not just a narrowly selected date.
7. Produce a one-page incident report documenting the evidence, change, rollback plan, and measured improvement.

**Publishing note:** All schema names, SQL examples, measurements, and incident details are educational. Scripts are not validated against a specific production environment. Test platform-specific syntax, permissions, schema assumptions, and business semantics before any use. This chapter deliberately omits a separate references section to match the requested book format.


---



<a id="case-007"></a>
### Case 007 — First Execution After Restart Is Much Slower

**Observed symptom:** Cold-cache first-use delay.  
**Primary starting evidence:** Compare compilation, physical I/O and warm-cache behavior.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Cold-cache first-use delay”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Record cache state, physical reads, compilation time and elapsed time on first and subsequent executions.
3. **Isolate root cause.** Compare cold-cache slowdown from storage reads with one-time expensive compilation or initialization.
4. **Mitigate safely.** Prewarm critical application paths through normal safe requests when an operational need is proven. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Optimize large cold-start reads, compile-heavy queries and startup dependency patterns instead of indiscriminately clearing cache. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Test after a controlled restart in nonproduction and compare first-run, steady-state and storage metrics. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

---
# Case 007 — First Execution After Restart Is Much Slower



---

## 1. The 8:05 AM surprise — “It was fast yesterday!”

It's Monday morning. Your infrastructure team finished planned maintenance at 7:30 AM. SQL Server started normally, the databases are online, and the application health checks are green.

At 8:05 AM, the first finance user opens the Monthly Revenue dashboard. The page spins for 14 seconds.

The support engineer calls:

> “The dashboard is slow after the restart. But when I clicked Refresh, it came back in 400 milliseconds. I tried again—still fast. Should we restart SQL Server one more time?”

That last suggestion deserves a polite smile and a firm **no**. Restarting again could recreate the exact condition we're trying to diagnose.

A senior DBA asks three more useful questions:

1. Was SQL Server actually restarted, or did the database fail over, resume from pause, or get a new application instance?
2. Did the first request need to **compile** a plan, **read** data from storage, or both?
3. How much of the delay happened inside SQL Server, and how much happened in the application or connection path?

### Example incident — training data, not a production measurement

| Observation | First execution | Later execution |
|---|---:|---:|
| Dashboard end-to-end time | 14.2 seconds | 0.42 seconds |
| SQL execution time | 11.8 seconds | 0.35 seconds |
| SQL compilation elapsed time | 2,100 ms | 0 ms (plan reused) |
| Physical reads from an illustrative query | 38,000 pages | 0 pages |
| Logical reads | 105,000 pages | 105,000 pages |
| SQL Server CPU utilization | Moderate | Moderate |

Why would logical reads stay the same while physical reads fall? Because the query may still need to access the same logical data pages; the later execution can find them already in SQL Server's buffer cache. **A warm cache reduces storage work; it does not automatically make an inefficient query efficient.**

## 2. The simple explanation: SQL Server has more than one cache

Imagine opening a restaurant after a long holiday. The kitchen team is back, but food supplies need to be brought from storage, equipment must warm up, and everyone must remember which station handles which order. Once operations are underway, the second customer often gets served more quickly.

SQL Server has similar one-time costs, although the mechanisms are different:

| Component | What it keeps | What may happen after a restart |
|---|---|---|
| **Buffer pool / data cache** | Database pages in memory | Queries may need additional reads from storage |
| **Plan cache** | Compiled execution plans available for reuse | Queries may need to compile before execution |
| **Application connection pool** | Reusable application connections | First requests may pay connection/login costs |
| **Application caches / initialization** | Object mappings, configuration, compiled templates, tokens | The first API request may trigger setup work |
| **Cloud compute state** | Service-tier-specific compute and memory state | Serverless resume and some failovers can add initial latency |

**Important distinction:** A cold data cache and a cold plan cache are separate problems. A first-run delay may reflect both, only one, or neither. Server restart is not the only event that invalidates plans or evicts data pages.

### What we're trying to decide

- **Physical I/O dominated:** First run reads many pages from storage; second run has far fewer physical reads, but similar logical reads and plan shape.
- **Compilation dominated:** First run spends significant time parsing/optimizing; subsequent runs reuse a plan. Storage reads need not be high.
- **Plan changed:** After startup, SQL Server compiled a *different and worse* plan; the issue may persist rather than disappear after one use.
- **Application dominated:** Server-side SQL stays fast, but the endpoint takes longer to connect, authenticate, initialize, fetch, or render.
- **Resource congestion:** Many users simultaneously reconnect and run heavy startup queries, causing genuine contention.

---

## 3. Step 1 — Confirm what restarted and when

Don't rely only on an email that says “the server restarted.” In hybrid and cloud systems, the OS, SQL Server process, database replica, and application service have separate lifecycles.

### SQL Script 01 — Identify the environment

```sql
/*
CASE 007 - SCRIPT 01
PURPOSE: Record the current SQL environment and UTC time.
SAFETY: Read-only.
RUN ON: SQL Server, Azure VM, Managed Instance, Azure SQL Database.
*/
SELECT
    SYSUTCDATETIME()                    AS CaptureTimeUTC,
    DB_NAME()                           AS DatabaseName,
    SERVERPROPERTY('ProductVersion')   AS ProductVersion,
    SERVERPROPERTY('Edition')          AS Edition,
    SERVERPROPERTY('EngineEdition')    AS EngineEdition;
```

`EngineEdition` helps distinguish Azure SQL Database (`5`) and Managed Instance (`8`) from ordinary Database Engine editions. This property does **not** tell you whether an ordinary SQL Server instance runs in your data center or on an Azure VM.

### SQL Script 02 — Database Engine process start time

```sql
/*
CASE 007 - SCRIPT 02
PURPOSE: See when the SQL Server Database Engine process started.
SAFETY: Read-only.
RUN ON: SQL Server on-premises or Azure VM;
        also use on Managed Instance where DMV visibility permits.
DO NOT USE AS: A reliable Azure SQL Database logical-server restart clock.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    sqlserver_start_time AS DatabaseEngineStartTime
FROM sys.dm_os_sys_info;
```

**How to read it:** If the engine started at 07:32 and the first slow request was 08:05, a cold-cache hypothesis is reasonable. It is **not proven**: something else may also have changed. Compare SQL error logs, failover events, deployment telemetry, storage maintenance, and application restarts.

**Managed-service caveat:** Azure SQL Database can fail over, move, or resume without an administrator-issued instance restart. Use Azure service, connection, and monitoring history to establish the actual event.

### Write down the incident timeline

| Event | Illustrative time (UTC) | Evidence source |
|---|---|---|
| Planned SQL process restart | 01:32 | SQL startup logs / platform logs |
| Application instances available | 01:40 | Deployment and health telemetry |
| First slow dashboard request | 02:05 | Application trace / correlation ID |
| Second dashboard request fast | 02:06 | Application trace |
| Database snapshot taken | 02:07 | Script 01 timestamp |

Use **one common time zone**, preferably UTC, when comparing logs from SQL Server, Azure, application servers, and APM systems.

---

## 4. Step 2 — Capture SQL timing and page reads on first and second execution

This is the heart of the case. We need the same query, the same parameter values, the same SET options, and the same environment. One test after an uncontrolled production restart is rarely enough to reach a confident conclusion.

### SQL Script 03 — Repeat a representative read-only query

```sql
/*
CASE 007 - SCRIPT 03
PURPOSE: Compare compile time, CPU, elapsed time, and I/O.
SAFETY: The SQL text below is SELECT-only, but it may be EXPENSIVE.
RUN ON: Representative STAGING / test database, not peak production.

SETUP:
- Replace dbo.Orders with your actual table.
- Replace CustomerID, OrderDate, OrderAmount as appropriate.
- Use the SAME @CustomerId on each run.
- Capture the SSMS Messages tab for each EXEC.
- To measure a genuinely cold first run, use a controlled
  nonproduction restart/failover test; don't flush caches.
*/
DECLARE @CustomerId int = 12345;

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

PRINT 'RUN 1: first representative execution';
EXEC sys.sp_executesql
    N'SELECT COUNT_BIG(*) AS OrdersCount,
             SUM(OrderAmount) AS TotalAmount
      FROM dbo.Orders
      WHERE CustomerID = @CustomerId;',
    N'@CustomerId int',
    @CustomerId = @CustomerId;

PRINT 'RUN 2: same parameter and statement';
EXEC sys.sp_executesql
    N'SELECT COUNT_BIG(*) AS OrdersCount,
             SUM(OrderAmount) AS TotalAmount
      FROM dbo.Orders
      WHERE CustomerID = @CustomerId;',
    N'@CustomerId int',
    @CustomerId = @CustomerId;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**What the Messages tab tells us:**

- **`SQL Server parse and compile time`** — time spent preparing the statement for execution. Reused plans normally avoid significant recompilation costs.
- **`SQL Server Execution Times`** — CPU and elapsed time for statement execution.
- **`logical reads`** — pages accessed through the buffer pool, *not* the number of disk reads.
- **`physical reads`** — pages read from storage by the query; do not overlook separate **`read-ahead reads`**, and for Azure SQL Hyperscale, page-server reads.

### Example Messages output — simplified

| Metric | Run 1 (cold) | Run 2 (warm) |
|---|---:|---:|
| Parse/compile elapsed | 2,100 ms | 0 ms |
| SQL execution elapsed | 11,800 ms | 350 ms |
| Logical reads | 105,000 | 105,000 |
| Physical reads | 38,000 | 0 |
| Read-ahead reads | 17,000 | 0 |

These numbers are fictional. The actual result depends on plan choices, storage speed, memory, read-ahead, concurrent traffic, and Query Store/optimizer behavior.

### Instructor's explanation

I tell junior DBAs to imagine a warehouse worker looking for products. **Logical reads** are the warehouse shelves examined. **Physical reads** represent pages that must be fetched from external storage instead of already being available in memory.

If run 1 and run 2 access roughly the same number of logical pages but run 1 incurs substantial physical I/O, we have evidence that cold data pages matter. If run 1 also shows a long compilation phase, a cold plan cache contributes too.

**Important:** The exact number of physical reads in `STATISTICS IO` is not the entire storage-I/O story. Read-ahead and platform-specific page-server reads can also contribute; consider storage latency and waits before declaring the I/O layer at fault.

---

## 5. Step 3 — Use Query Store to establish the historical pattern

The test script gives us immediate measurements. Query Store can show whether the same query's duration, CPU, and physical reads were worse in intervals around restart or failover.

### SQL Script 04 — Confirm Query Store status

```sql
/*
CASE 007 - SCRIPT 04
PURPOSE: Verify the database has usable Query Store history.
SAFETY: Read-only.
RUN ON: SQL Server 2016+, Azure SQL Database, Managed Instance.
*/
SELECT
    actual_state_desc,
    desired_state_desc,
    readonly_reason,
    query_capture_mode_desc,
    interval_length_minutes
FROM sys.database_query_store_options;
```

If Query Store is off or has no relevant history, don't manufacture a before/after story from the plan cache. Plan cache entries are volatile, while Query Store retains **aggregated** history where captured. Query Store history does not, by itself, uniquely identify the first execution after startup.

### SQL Script 05 — Find a Query Store ID for the slow statement

```sql
/*
CASE 007 - SCRIPT 05
PURPOSE: Search for the affected statement in Query Store.
SAFETY: Read-only.
RUN IN: The affected database.
EDIT: Supply a distinctive fragment of the real query.
NOTE: Multiple query IDs can use similar SQL text.
*/
DECLARE @TextFragment nvarchar(200) = N'%dbo.Orders%';

SELECT TOP (30)
    q.query_id,
    q.query_hash,
    LEFT(qt.query_sql_text, 500) AS StatementPreview
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON q.query_text_id = qt.query_text_id
WHERE qt.query_sql_text LIKE @TextFragment
ORDER BY q.query_id DESC;
```

Confirm the correct query with the application owner and execution window. Different SET options and compilation contexts can result in separate Query Store entries. The text may contain sensitive literals; follow your organization's data-handling policy when exporting output.

### SQL Script 06 — Compare query duration and I/O by time window

```sql
/*
CASE 007 - SCRIPT 06
PURPOSE: Find intervals with slow runs or more physical reads.
SAFETY: Read-only.
RUN IN: A database with Query Store enabled.
EDIT: Replace the illustrative query ID 1832.

Query Store duration and CPU are in microseconds;
convert them to milliseconds with /1000.0.
Runtime stats are aggregated, NOT one row per execution.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    i.start_time AS IntervalStart,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,1)) AS AvgDuration_MS,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0) / 1000.0
         AS decimal(18,1)) AS AvgCPU_MS,
    CAST(SUM(rs.avg_physical_io_reads * rs.count_executions)
         / NULLIF(SUM(rs.count_executions), 0)
         AS decimal(18,1)) AS AvgPhysicalReadPages,
    MAX(rs.max_duration) / 1000.0 AS MaxDuration_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(DAY, -2, SYSUTCDATETIME())
GROUP BY i.start_time, p.plan_id
ORDER BY i.start_time DESC, p.plan_id;
```

**How to interpret it:** If the interval just after restart shows longer durations, increased physical reads, and little change in CPU per execution, cold data may be involved. If the plan ID or logical reads changed, investigate a plan regression as well. If the interval includes multiple executions, the averages can hide a single very slow first run.

---

## 6. Step 4 — Inspect the plan cache without clearing it

A common mistake is to assume that a plan is in the cache merely because the query ran before. Plans can be evicted or invalidated. Likewise, a plan with a recent creation time may have been recompiled long after the restart.

### SQL Script 07 — Cached query compilation and recent execution clues

```sql
/*
CASE 007 - SCRIPT 07
PURPOSE: Inspect cached-plan age and last execution.
SAFETY: Read-only.
RUN ON: SQL Server on-premises, Azure VM, Managed Instance;
        Azure SQL Database subject to database-level visibility.
EDIT: Replace search fragment as required.

CAUTION:
- Plan cache is not persistent incident history.
- Times in these DMV columns use server-local time.
- This can scan metadata for many cached queries.
*/
SELECT TOP (20)
    qs.creation_time AS PlanCompiledAt,
    qs.last_execution_time AS LastExecutionAt,
    qs.execution_count,
    qs.plan_generation_num,
    qs.last_physical_reads,
    qs.last_logical_reads,
    CAST(qs.last_worker_time / 1000.0
         AS decimal(18,1)) AS LastCPU_MS,
    CAST(qs.last_elapsed_time / 1000.0
         AS decimal(18,1)) AS LastElapsed_MS,
    LEFT(st.text, 400) AS CachedBatchPreview
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
WHERE st.text LIKE N'%dbo.Orders%'
ORDER BY qs.last_execution_time DESC;
```

**What this proves:** The plan's current cache entry has a compile time, recent execution counters, and per-execution stats. **What it does not prove:** Whether the previous plan was faster, whether the entire restart emptied every relevant cache, or whether a first-run slowdown came exclusively from compilation.

If `last_physical_reads` is near zero now, that is consistent with a warm cache *for the most recent execution*—not proof about the earlier first execution. Capture snapshots during an approved restart test for stronger evidence.

### SQL Script 08 — Check current database buffer-pool occupancy (optional)

```sql
/*
CASE 007 - SCRIPT 08
PURPOSE: See approximate data-cache occupancy for this database.
SAFETY: Read-only, but scanning the buffer-descriptor DMV
        can be expensive on very large memory systems.
RUN ON: Conventional SQL Server on-premises / Azure VM,
        when permitted and operationally appropriate.
DO NOT PRESENT AS: A universal Azure SQL Database metric.
*/
SELECT
    DB_NAME(database_id) AS DatabaseName,
    COUNT_BIG(*) AS Cached8KBPages,
    CAST(COUNT_BIG(*) * 8.0 / 1024.0
         AS decimal(18,1)) AS CachedMB
FROM sys.dm_os_buffer_descriptors
WHERE database_id = DB_ID()
GROUP BY database_id;
```

If cache occupancy grows during a controlled post-restart workload, that supports a warming hypothesis. A single snapshot does not establish the cache hit ratio or prove that the cache was cold earlier.

---

## 7. Step 5 — Confirm whether storage I/O is adding the missing time

A cold cache forces the engine to fetch pages that are not already in the buffer pool. That can make the first execution slow, especially if the query reads large amounts of data or storage latency is high.

### SQL Script 09 — File-level I/O latency snapshot

```sql
/*
CASE 007 - SCRIPT 09
PURPOSE: Review data-file read latency for the current DB.
SAFETY: Read-only.
RUN ON: SQL Server, Azure VM, Azure SQL Database,
        Managed Instance, subject to permissions/visibility.

IMPORTANT:
These are CUMULATIVE counters. To study a particular
incident, take two timestamped snapshots and compare deltas.
*/
SELECT
    SYSUTCDATETIME() AS CapturedUTC,
    df.name AS LogicalFileName,
    df.type_desc AS FileType,
    vfs.num_of_reads,
    vfs.io_stall_read_ms,
    CAST(vfs.io_stall_read_ms * 1.0
        / NULLIF(vfs.num_of_reads, 0)
        AS decimal(18,2)) AS AvgReadLatencyMS_SinceReset,
    vfs.num_of_bytes_read
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL) AS vfs
JOIN sys.database_files AS df
    ON df.file_id = vfs.file_id
ORDER BY AvgReadLatencyMS_SinceReset DESC;
```

**Reading the result:** Large read latencies may deserve investigation, but these figures span the counter lifetime. A 30-second sample containing the actual cold query, supplemented by Azure Monitor or operating-system storage metrics, is more useful than a lifetime average. For Azure SQL Hyperscale, some cold reads may involve page-server behavior not fully captured by a simplistic local-disk explanation.

### SQL Script 10 — Check currently waiting requests

```sql
/*
CASE 007 - SCRIPT 10
PURPOSE: Check whether the observed query is waiting on I/O,
         locks, memory, or CPU scheduling during slow startup.
SAFETY: Read-only.
RUN ON: SQL Server / VM / Managed Instance; Azure SQL Database
        provides restricted database-scope visibility.
*/
SELECT TOP (25)
    r.session_id,
    r.status,
    r.wait_type,
    r.wait_time AS WaitTimeMS,
    r.blocking_session_id,
    r.cpu_time AS CPUTimeMS,
    r.total_elapsed_time AS ElapsedMS,
    r.reads AS PhysicalReadCount,
    r.logical_reads AS LogicalReadCount
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

An I/O-related wait can provide a clue, but it is not a standalone root-cause diagnosis. Sampling an active request may miss a wait that occurred only during its first few seconds. Use Query Store, Extended Events where already configured, storage telemetry, and repeatable tests to build a coherent explanation.

---

## 8. Step 6 — Check startup storms, jobs, and the application

Sometimes what looks like an empty-cache penalty is really a queue of simultaneous startup work. After a maintenance window, web services reconnect, scheduled reports restart, and dozens of application instances issue the same initial queries.

### SQL Script 11 — Look for currently running SQL Agent jobs

```sql
/*
CASE 007 - SCRIPT 11
PURPOSE: Check whether scheduled SQL Agent work overlaps startup.
SAFETY: Read-only.
RUN ON: SQL Server on-premises, Azure VM,
        or SQL Agent-capable Managed Instance.
NOT FOR: Azure SQL Database.
REQUIRES: Suitable msdb visibility.
*/
SELECT
    j.name AS JobName,
    a.start_execution_date,
    a.last_executed_step_id
FROM msdb.dbo.sysjobactivity AS a
JOIN msdb.dbo.sysjobs AS j
    ON j.job_id = a.job_id
WHERE a.session_id = (
    SELECT MAX(session_id)
    FROM msdb.dbo.syssessions
)
AND a.start_execution_date IS NOT NULL
AND a.stop_execution_date IS NULL
ORDER BY a.start_execution_date;
```

Also compare application telemetry:

| Application measurement | Why it matters |
|---|---|
| Connection acquisition and login | Connection pools and authentication can incur startup costs |
| SQL command duration | Helps distinguish engine time from endpoint time |
| Time to first row / time to consume all rows | Reveals slow fetching or client processing |
| Cache population and startup hooks | First-use work may happen outside SQL Server |
| Request p50, p95, p99 and concurrency | Exposes tail latency and cold-start storms |

**Field note:** Don't ask a developer to “run it in SSMS” and assume it is an equivalent reproduction. Check identical parameters, SET options, payload size, row consumption, and application host conditions.

---

## 9. Azure SQL Database: do not confuse cold buffer pages with serverless resume

Azure SQL Database, especially the serverless compute tier, introduces another possibility: the database might have been paused during inactivity and must resume before accepting normal traffic. That can manifest as a connection delay or transient connection error, not merely a slow SQL execution.

### SQL Script 12 — Recent Azure SQL Database resource pressure

```sql
/*
CASE 007 - SCRIPT 12
PURPOSE: Inspect recent resource-limit pressure.
SAFETY: Read-only.
RUN ON: Azure SQL Database only.
NOT FOR: Azure SQL Managed Instance.

A paused database can't be queried until it resumes.
This view does not measure application connection retry time.
*/
SELECT TOP (30)
    end_time,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Resource saturation *after* the database is connected can make early work slow, but these readings do not establish how long the initial resume or retry took. Inspect Azure resource monitoring and connection-failure logs to distinguish platform resume from actual SQL query execution.

For Managed Instance, use applicable instance-level resource monitoring (including `sys.server_resource_stats` when available), not `sys.dm_db_resource_stats` as though the platforms were identical.

### A safe Azure action

If a business-critical application is affected by serverless pause/resume latency, evaluate **its configured auto-pause policy**, minimum compute, and application retry logic with the application owner. Keeping compute available may improve first-use responsiveness but changes cost. Don't turn off auto-pause without measuring the need and the budget effect.

---

## 10. Step 7 — Select the right resolution, not the most dramatic one

| Evidence | Likely cause | Safe mitigation | Durable fix |
|---|---|---|---|
| First run high physical/read-ahead I/O; later low | Cold data pages | Low-rate, approved normal read-only requests for critical workflows | Reduce scanned data; optimize access path; assess storage latency |
| First run long compile; reads similar | One-time compilation | Stage critical read-only requests in a controlled post-restart test | Simplify excessive compile complexity; improve stable plan reuse |
| New plan has higher logical reads every time | Plan regression | Consider a tested, approved prior plan if suitable | Tune SQL/statistics/indexes; evaluate parameter sensitivity |
| SQL duration fast, HTTP duration slow | App or connection startup | Gradual traffic ramp and coordinated app warm-up | Fix connection/caching initialization and retries |
| Many simultaneous expensive first requests | Startup workload storm | Stagger scheduled and application startup traffic | Rate-limit/resequence initialization; optimize heavy consumers |
| Azure serverless first connection retries | Paused compute | Approved change to readiness / retry behavior | Review auto-pause/compute tradeoffs and resilience |

### Example permanent SQL improvement — reduce unnecessary cold reads

Suppose the dashboard query reads every order and applies a function to the date filter. It may scan a very large history each time the cache is cold.

**Less desirable candidate:**

```sql
/* TRAINING EXAMPLE: dbo.Orders schema is illustrative. */
DECLARE @ReportDay date = '2026-11-15';

SELECT COUNT_BIG(*) AS OrdersCount
FROM dbo.Orders
WHERE CONVERT(varchar(10), OrderDate, 120)
      = CONVERT(varchar(10), @ReportDay, 120);
```

**Candidate rewrite for staging validation:**

```sql
/*
Keep the indexed column as a raw range predicate.
Compare result correctness, plan, reads, writes, and latency.
*/
DECLARE @ReportDay date = '2026-11-15';

SELECT COUNT_BIG(*) AS OrdersCount
FROM dbo.Orders
WHERE OrderDate >= @ReportDay
  AND OrderDate < DATEADD(DAY, 1, @ReportDay);
```

This candidate may use an index on `OrderDate` efficiently if the index and selectivity support it. A rewrite alone does not guarantee a seek or faster performance. Confirm that date/time-zone interpretation and returned totals remain correct.

### Optional targeted index — disabled by default

```sql
/*
OPTIONAL CHANGE EXAMPLE — DO NOT RUN AS IS IN PRODUCTION.
Only after workload testing, index-design review,
write-impact measurement, and change approval.

CREATE INDEX IX_Orders_OrderDate
ON dbo.Orders (OrderDate);

Rollback must be change-controlled as well.
*/
```

### Do not “fix” cold cache by clearing more cache

Avoid these as troubleshooting shortcuts on production systems:

- `DBCC FREEPROCCACHE` — can force widespread recompilation.
- `DBCC DROPCLEANBUFFERS` — can manufacture additional physical I/O.
- Unplanned SQL Server restarts — erase volatile evidence and recreate cold-start load.
- Forced cache warming with enormous table scans — can saturate storage and displace useful pages.
- Blanket `OPTION (RECOMPILE)` — may increase repeated compilation overhead rather than fix startup delay.

When a controlled cache experiment is necessary, use an **isolated nonproduction environment** with the correct approvals, not a shared production server.

---

## 11. Step 8 — Warm critical paths safely, if justified

Warm-up is an *operational mitigation*, not a substitute for efficient SQL. The safest warm-up uses ordinary, idempotent read-only requests that represent actual business use, at a controlled rate.

**Example restart-day procedure:**

1. Bring up the database and confirm the service's normal health state.
2. Keep business traffic at an agreed controlled ramp level.
3. Execute a small approved list of **read-only** application endpoints through the normal application path, using representative safe parameters.
4. Record connection time, query time, physical I/O, and endpoint p95 while traffic increases gradually.
5. Stop or reduce warm-up if storage queues, CPU, worker pressure, or application errors rise unexpectedly.
6. Hand over to normal business traffic and continue monitoring.

**Why through the application?** A SQL-only warm-up may fill pages and cache plans but still miss application startup work, such as authentication, service discovery, and data serialization.

**Do not warm up** payment posting, order submission, emails, external API actions, financial settlement, or other side-effecting operations merely to make a dashboard start faster.

---

## 12. Verification — Measure the first request as well as steady-state performance

A warm second request is not enough. The business complaint concerns the **first** request after a known event.

### Illustrative benchmark

| Metric | Before improvement: first | After improvement: first | Steady state after |
|---|---:|---:|---:|
| SQL elapsed | 11.8 s | 1.7 s | 0.35 s |
| SQL compile elapsed | 2.1 s | 0.45 s | near 0 s |
| Physical + read-ahead pages | 55,000 | 9,000 | 0–small |
| Logical pages | 105,000 | 14,000 | 14,000 |
| App p95 first-use | 14.2 s | 2.1 s | 0.42 s |

*Fictional numbers demonstrating how a useful validation table might look. No improvement is guaranteed.*

The example permanent fix reduces both initial and repeat workload, not merely hiding the problem by warming data.

### Correct controlled-restart test (nonproduction)

- **Before test:** Record current query plans, workload, row counts, indexes, parameters, hardware/service tier, and application build.
- **First restart test:** Restart only the approved test system, run one representative end-to-end request, and capture compile, I/O, waits, and app latency.
- **Warm test:** Run the identical request two or three more times without changing parameters or environment.
- **Change one variable:** Apply the candidate SQL/index/application fix, then repeat the test with equivalent data and a comparable environment.
- **Check other workloads:** Include reads, writes, concurrency, background processing, and correctness—not only the dashboard.
- **Production acceptance:** Where possible, observe the next planned maintenance or failover; compare first-run and steady-state metrics with the agreed baseline.

> **Do not claim to reproduce a cold start by running the query twice on an already warm production server.** Both runs can be warm; the difference you're trying to measure may have already disappeared.

---

## 13. DBA quick diagnosis — Result → meaning → next action

| What you find | What it suggests | What to check next |
|---|---|---|
| First run has far more physical I/O, same logical reads | Cold data cache | Storage latency, read-ahead, scan footprint |
| First run has long compile, minimal physical I/O | Cold plan cache / expensive compilation | Compile time, cache reuse, plan complexity |
| First and second runs both slow, many logical reads | Inefficient query or plan | Actual plan, indexing, statistics, filters |
| Query Store shows a different plan after restart | Potential plan regression | Parameter values, estimates, CPU, reads |
| Server execution fast but app request slow | External startup/fetch delay | Connection pool, app traces, retries |
| First rush of users creates high waits | Startup concurrency storm | Jobs, worker limits, blocking, traffic ramp |
| Azure serverless first request gets a transient error | Pause/resume behavior | Connection retries, Azure telemetry, pricing choice |

---

## 14. A realistic closing conversation

By 9:30 AM, the DBA has compared one controlled first run with repeated warm executions in staging. The report query did two expensive things: it used a poor filtering pattern that read far more data than required, and it needed a relatively costly initial compilation.

The DBA doesn't try to “keep memory hot forever.” Instead, the team improves the date filter, validates a suitable index, and changes the application deployment checklist to include a limited read-only readiness test.

The next morning, the support engineer asks:

> “So was SQL Server broken after the restart?”

You reply:

> “No. We were asking SQL Server to do too much work before breakfast. We reduced the work, measured the first request, and confirmed the application no longer surprises users.”

The important lesson is that **a repeat execution can be fast for the wrong reason**: its data and plan may already be cached. A lasting fix should perform acceptably when caches are cold *and* when they are warm.

---

## 15. Production incident closure checklist

- [ ] Confirmed whether the event was a service restart, failover, database resume, or application restart.
- [ ] Recorded incident time and all comparison timestamps in a common time zone.
- [ ] Captured identical parameter values and connection settings for test runs.
- [ ] Measured first-run versus later-run compile CPU/elapsed time.
- [ ] Compared logical, physical, read-ahead, and platform-specific page-server reads where applicable.
- [ ] Reviewed Query Store plans, historical intervals, and their capture limitations.
- [ ] Compared file I/O latency over the incident window rather than trusting lifetime averages.
- [ ] Checked connection pooling, initialization, retries, and application fetch time.
- [ ] Documented temporary mitigation, approval, owner, and rollback conditions.
- [ ] Validated permanent change on equivalent data, including read and write regressions.
- [ ] Tested first-use latency after a controlled nonproduction restart.
- [ ] Confirmed acceptable p95 and error rates under representative concurrency.
- [ ] Set alert thresholds and assigned a post-maintenance monitoring owner.

## 16. Hands-on DBA lab — A cold-versus-warm comparison

**Objective:** Demonstrate why a query may run slower after a restart, then test an optimization without clearing production caches.

**Environment:** Isolated test SQL Server or approved test Azure deployment, representative database, SSMS or compatible SQL editor, Query Store enabled where available, application tracing if possible.

**Lab A: Establish a baseline.** Select a reporting query on a sufficiently large test dataset. Capture actual plan, logical reads, and elapsed/CPU time over several runs. Save the results in a comparison worksheet.

**Lab B: Reproduce cold start safely.** Use an approved, scheduled restart in the isolated test environment. Execute the same statement and parameters, collecting the first-run Messages output. Repeat twice and compare. Do **not** clear production caches.

**Lab C: Classify the cause.** Estimate how much of the slowdown belongs to compilation, physical/read-ahead I/O, SQL waits, application initialization, and network/fetch time. If data is ambiguous, record the uncertainty instead of guessing.

**Lab D: Improve the cause.** Test one narrow candidate—an index-supported predicate, simpler query, stable plan strategy, or controlled application startup. Preserve the original query for rollback and validate output equivalence.

**Lab E: Re-test and explain.** Repeat an equivalent controlled restart experiment. Present the before/after table and explain to a teammate why the change improved **first-use performance**, not just a warm subsequent execution.

### Instructor's micro-challenge

A query shows the following values:

- **First run:** 7,500 ms elapsed, 200 ms CPU, 28,000 physical reads, 75,000 logical reads.
- **Second run:** 330 ms elapsed, 180 ms CPU, 0 physical reads, 75,000 logical reads.

**Question:** Is this primarily a CPU or cold-data/I/O problem?

**Answer:** The evidence points toward cold data/I/O as a major contributor: CPU time and logical reads are similar, while physical reads and elapsed time change dramatically. Confirm storage latency, read-ahead activity, and the true application path before closing the incident. The query may still benefit from reducing its high logical-read footprint.

---

## One-page emergency DBA quick-fix card

**Symptom:** The first query or application request after restart is very slow, then repeated executions are fast.

**Do this first:**

1. Identify exactly what restarted or resumed and correlate the timeline.
2. Capture the same query/parameters on first and subsequent runs in a controlled environment (`SET STATISTICS IO, TIME`).
3. **High physical/read-ahead I/O first run?** Investigate cold pages, query scan footprint, and storage.
4. **High compilation time first run?** Investigate plan reuse, compile complexity, and plan changes.
5. **SQL fast but app slow?** Investigate connection establishment, retry logic, and application initialization.
6. Optimize the true bottleneck; use safe, limited read-only warm-up only when justified.
7. Re-test first-run *and* steady-state performance after an approved nonproduction restart.

**Never use automatic production restarts or cache-clearing commands as your default diagnostic technique.**

**Senior DBA field note:** A query that's fast on its second run has told you only half the story. Your job is to understand what the first run had to pay for.

---

*Editorial status: Professional training-chapter draft. Sample schema names, permissions, environment details, and performance measurements must be adapted and lab-tested before production use. No standalone Microsoft Learn references section, as requested for this book series.*


---

<a id="case-008"></a>
### Case 008 — Deep Pagination Gets Slower on Later Pages

**Observed symptom:** Page 1000 loads slowly.  
**Primary starting evidence:** Compare OFFSET/FETCH plans and rows scanned.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Page 1000 loads slowly”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure offset size, rows read and execution plan for early and deep result pages.
3. **Isolate root cause.** Compare OFFSET/FETCH with keyset pagination using stable unique sort keys.
4. **Mitigate safely.** Cap excessively deep page requests where product requirements allow. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use seek-based pagination with supporting ordered index; handle duplicate sort keys deterministically. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check page continuity, no missing/duplicate rows and stable latency for shallow and deep navigation. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.
---

# Case 008 — Deep Pagination Gets Slower on Later Pages


**Platforms:** Microsoft SQL Server on-premises, hybrid, SQL Server on Azure VMs, Azure SQL Database, Azure SQL Managed Instance  
**Reader-demand estimate:** High (editorial judgment, not measured search volume)  
**Symptoms:** Page 1 is fast; Page 1000 is slow or times out.  
**Primary evidence:** OFFSET/FETCH values, logical reads, execution plans, index order, row count, API latency.  
**Chapter promise:** Find out whether the database is spending time *finding* the page or *rendering* it, then replace unnecessary row skipping with a stable, tested navigation pattern.

> **Production safety:** Diagnostic SELECT queries are read-only, but an unselective query over millions of rows can still consume significant resources. Benchmark potentially expensive deep pages in a staging database with representative data, not repeatedly against a busy production system. Any index changes, feature changes, or API behavior changes require change control and rollback planning.

---

## 1. The 10:30 AM mystery: Page 1 takes milliseconds, Page 1000 takes seconds

It's Tuesday morning. The support team says that the Customer Orders screen has become unusable for users who browse older transactions.

> “Page 1 loads in less than a tenth of a second. Page 1000 takes almost twelve seconds. But every page contains only fifty rows. Isn't SQL Server supposed to return just fifty?”

The developer is right about the *result size*, but not necessarily about the *work done to find those results*.

Our imaginary eight-million-row `dbo.SalesOrders` table has an Order History query using `ORDER BY ... OFFSET ... FETCH NEXT ...`. At page 1000 with 50 rows per page, SQL Server must find the correct ordered position after 49,950 earlier rows. Depending on the plan, it may scan an ordered index, sort candidate rows, perform lookups, or process still more rows to satisfy filters.

| Example metric | Page 1 | Page 1000 |
|---|---:|---:|
| Page size | 50 | 50 |
| Rows skipped | 0 | 49,950 |
| End-to-end p95 latency | 80 ms | 11,800 ms |
| Table size | 8 million orders | 8 million orders |

*All example measurements are illustrative, not benchmark promises.*

**Field note:** A query can return 50 rows while examining tens of thousands of rows. Work performed is not the same thing as rows returned.

## 2. Basic discussion: what are OFFSET and keyset pagination?

Imagine an enormous filing cabinet ordered by date. To find the first fifty orders, you take the first fifty files. For page 1000, an OFFSET-style search first walks past earlier files. Keyset pagination takes a different approach: it remembers the last date and unique order ID already displayed, then resumes *after* that pair.

- **OFFSET/FETCH:** `Skip N ordered rows, then return M rows.` Easy page-number navigation, but deep offsets can become increasingly expensive.
- **Keyset (seek-based) pagination:** `Return the next M rows after this known sort key.` Often efficient for next/previous navigation when filters and indexes support it.
- **Important limitation:** Keyset pagination does **not** magically jump to any arbitrary numbered page. If the user insists on opening page 1000 directly, the app needs an anchor, bookmark, indexed date filter, precomputed position, or another product design.

Our example uses a unique, deterministic ordering:

```sql
ORDER BY OrderDate DESC, OrderID DESC
```

`OrderDate` may repeat. `OrderID` is the unique tie-breaker. If both columns are immutable for the life of the page-navigation session, the application can build a stable cursor. If their values can change, the pagination design needs an explicit consistency policy.

**The question for the DBA:** Is SQL Server slow because it must skip rows, because the sort is not index-supported, because the filter is unselective, or because the application does something costly *after* SQL returns the page?

---

## 3. The six-stage DBA troubleshooting routine

1. **Confirm and scope.** Identify affected pages, requested sort and filters, page size, observed SQL latency, and application p95. Capture start time, recent releases, and healthy baseline.
2. **Collect evidence.** Review row counts, actual OFFSET values, Query Store runtime history, `STATISTICS IO/TIME`, execution plan, sorts, scans, and lookups.
3. **Isolate.** Compare page 1/page 100/page 1000 on representative data. Test a stable keyset query and inspect whether SQL time or app rendering dominates.
4. **Mitigate safely.** Under product approval, cap extreme page requests or provide date filters, bookmarks, export, or a precomputed report. Do not silently hide required results.
5. **Correct permanently.** Introduce ordered seek pagination and tested indexes, or redesign deep random access; prove equivalent result ordering and correct filtering.
6. **Verify.** Measure shallow and deep navigation, no missing/duplicate rows under the agreed consistency model, resource headroom, and regression of INSERT/UPDATE/DELETE workloads.

---

## 4. Step 1 — Confirm the database, version and page contract

Before tuning, determine whether the endpoint supports **Next/Previous** or direct jumps to **Page 1000**. A UX that requires random jumps cannot simply replace page numbers with a cursor without further design.

Ask the developer:

- What is the exact T-SQL or stored procedure, including the actual `ORDER BY`?
- Is the sort unique? Are sort columns nullable or mutable?
- Are there tenant, status, date, customer, or security filters?
- Is the page size truly fixed at 50? Are there unbounded `pageSize` inputs?
- Do users navigate sequentially, jump to a page, or export all records?
- Is the app waiting for SQL, rendering 50 complex objects, or requesting a separate expensive `COUNT(*)`?

### SQL Script 01 — Environment fingerprint

```sql
/*
CASE 008 - SCRIPT 01
PURPOSE: Record database and engine context.
SAFETY: READ ONLY; supported on all target SQL platforms.
NOTE: EngineEdition alone does not distinguish SQL Server on
      an Azure VM from SQL Server installed on premises.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**Interpretation:** Confirm the *affected database*. Query Store is per database, and index structures may differ between staging and production. Write down the exact timestamp and timezone of the incident.

### SQL Script 02 — Approximate rows and relevant indexes

```sql
/*
CASE 008 - SCRIPT 02
PURPOSE: Estimate current table rows from partition metadata.
SAFETY: READ ONLY.
NOTE: Metadata row count is approximate; it is not a history
      of table growth. Run in the database containing the table.
*/
DECLARE @ObjectId int = OBJECT_ID(N'dbo.SalesOrders');

SELECT
    OBJECT_SCHEMA_NAME(@ObjectId) AS SchemaName,
    OBJECT_NAME(@ObjectId) AS TableName,
    SUM(p.row_count) AS ApproxRows
FROM sys.dm_db_partition_stats AS p
WHERE p.object_id = @ObjectId
  AND p.index_id IN (0, 1);
```

**Interpretation:** A large table alone does not prove an inefficient query. It tells us that deep offsets may become meaningful and provides scale for the benchmark.

---

## 5. Step 2 — Reproduce the OFFSET problem safely

### SQL Script 03 — Page 1 benchmark

```sql
/*
CASE 008 - SCRIPT 03
PURPOSE: Benchmark the first page.
RUN ON: Representative staging or approved low-impact workload.
SAFETY: SELECT only, but read cost depends on index design.
IMPORTANT: Turn on 'Include Actual Execution Plan' in SSMS
           during the approved test if you need actual rows.
*/
DECLARE @PageSize int = 50;

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.SalesOrders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 0 ROWS
FETCH NEXT @PageSize ROWS ONLY;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**What to note:** Logical reads, CPU and elapsed time from SSMS Messages; actual-row counts and sort operations from the execution plan. The `50` returned rows are only the final output.

### SQL Script 04 — Page 1000 benchmark

```sql
/*
CASE 008 - SCRIPT 04
PURPOSE: Benchmark the same query with a deep offset.
RUN ON: Representative staging only unless separately approved.
SAFETY: SELECT only, but can consume significant resources.
*/
DECLARE @PageNumber bigint = 1000;
DECLARE @PageSize int = 50;
DECLARE @Offset bigint = (@PageNumber - 1) * @PageSize;

SELECT @PageNumber AS RequestedPage,
       @PageSize AS RowsPerPage,
       @Offset AS RowsSkipped;

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.SalesOrders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET @Offset ROWS
FETCH NEXT @PageSize ROWS ONLY;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Look for:** An ordered index scan advancing through many records; a large Sort/Top N Sort; residual predicates; key lookups; spilled sorting; and growing logical reads. A well-chosen index may make OFFSET tolerable for some workloads, but that doesn't eliminate the cost of skipping progressively more positions.

### Worked example — what do the numbers tell us?

| Benchmark | Rows returned | Logical reads | Elapsed time |
|---|---:|---:|---:|
| Page 1 with OFFSET | 50 | 120 | 80 ms |
| Page 100 with OFFSET | 50 | 4,900 | 620 ms |
| Page 1000 with OFFSET | 50 | 68,000 | 11,800 ms |

*Hypothetical example. Real readings depend on indexing and workload.*

**DBA explanation:** The number of rows returned stayed constant while query work increased. We have evidence that the database is doing more work to locate the requested page. Next we need to understand why and whether a better access method exists.

---

## 6. Step 3 — Check whether the sort is backed by an index

An efficient navigation query usually benefits from an index whose key order matches the filter and order-by requirements.

### SQL Script 05 — Inspect index key order

```sql
/*
CASE 008 - SCRIPT 05
PURPOSE: Examine index keys, sort directions and includes.
SAFETY: READ ONLY; run in the affected database.
*/
SELECT
    i.name AS IndexName,
    i.type_desc AS IndexType,
    i.is_unique,
    c.name AS ColumnName,
    ic.key_ordinal,
    ic.is_descending_key,
    ic.is_included_column
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
    ON ic.object_id = i.object_id
   AND ic.index_id = i.index_id
JOIN sys.columns AS c
    ON c.object_id = ic.object_id
   AND c.column_id = ic.column_id
WHERE i.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id, ic.key_ordinal, ic.index_column_id;
```

**Interpretation:** For a global newest-order listing, a candidate index is keyed on `(OrderDate DESC, OrderID DESC)` and can include just the columns the endpoint returns. For a *single customer* listing, leading with `CustomerID` and then ordering columns may be more appropriate. Index design must follow the actual query, not the chapter title.

A SELECT that projects every large text/blob column can force a very wide index or many lookups. Don't blindly create a covering index that duplicates half the table.

### SQL Script 06 — Locate pagination SQL in Query Store

```sql
/*
CASE 008 - SCRIPT 06
PURPOSE: Find possible pagination statements captured in Query Store.
SAFETY: READ ONLY; run in the relevant database.
NOTE: Similar SQL texts can have multiple Query Store query IDs.
*/
SELECT TOP (30)
    q.query_id,
    q.query_hash,
    LEFT(qt.query_sql_text, 1500) AS SQLText
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE qt.query_sql_text LIKE N'%SalesOrders%'
  AND qt.query_sql_text LIKE N'%OFFSET%'
ORDER BY q.query_id DESC;
```

**What to do next:** Confirm the endpoint's exact statement and query ID; do not select a query solely because its text contains the table name.

### SQL Script 07 — Compare historical plan reads and duration

```sql
/*
CASE 008 - SCRIPT 07
PURPOSE: Review Query Store execution history for one query ID.
SAFETY: READ ONLY.
NOTE: Query Store aggregates executions by plan and time
      interval. Averages may mix shallow and deep pages.
*/
DECLARE @QueryId bigint = 1832; -- Replace with confirmed ID.

SELECT TOP (60)
    i.start_time AS IntervalStart,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(
      SUM(rs.avg_duration * rs.count_executions)
      / NULLIF(SUM(rs.count_executions), 0) / 1000.0
      AS decimal(18,2)) AS AvgDuration_MS,
    CAST(
      SUM(rs.avg_logical_io_reads * rs.count_executions)
      / NULLIF(SUM(rs.count_executions), 0)
      AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(DAY, -7, SYSUTCDATETIME())
GROUP BY i.start_time, p.plan_id
ORDER BY i.start_time DESC, p.plan_id;
```

**Interpretation:** A high average read count gives you a direction, but Query Store does not automatically label executions as Page 1 or Page 1000. Match the historical data with application telemetry that logs page size and offset. Query Store compilation context or changed plans can further complicate comparisons.

---

## 7. Step 4 — Introduce keyset pagination

A stable cursor records the last visible pair `(OrderDate, OrderID)` on the previous page. Since we sort both columns descending, the *next* page must contain rows whose date is earlier, or whose date is equal but order ID is smaller.

### SQL Script 08 — Return the first page

```sql
/*
CASE 008 - SCRIPT 08
PURPOSE: First page of the stable ordering.
SAFETY: READ ONLY.
IMPORTANT: Application stores the LAST visible row's
           OrderDate and OrderID as the next-page cursor.
*/
DECLARE @PageSize int = 50;

SELECT TOP (@PageSize)
    OrderID,
    OrderDate,
    CustomerID,
    TotalAmount
FROM dbo.SalesOrders
ORDER BY OrderDate DESC, OrderID DESC;
```

For instance, the final row of the response might have `OrderDate = 2026-11-10 14:25:00.000` and `OrderID = 7849921`. These are fictional; the application must use values returned by the real query.

### SQL Script 09 — Fetch the next page using the cursor

```sql
/*
CASE 008 - SCRIPT 09
PURPOSE: Seek to rows after the last visible composite key.
SAFETY: READ ONLY.
IMPORTANT: Replace example cursor values with the last
           visible row actually returned by SCRIPT 08.
ASSUMPTIONS:
- OrderDate is NOT NULL, and OrderID is unique and NOT NULL.
- Both cursor column types match the real table exactly.
- Both sorting columns are stable during browsing.
*/
DECLARE @PageSize int = 50;
DECLARE @LastOrderDate datetime2(3)
    = '2026-11-10T14:25:00.000';
DECLARE @LastOrderID bigint = 7849921;

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT TOP (@PageSize)
    OrderID,
    OrderDate,
    CustomerID,
    TotalAmount
FROM dbo.SalesOrders
WHERE OrderDate < @LastOrderDate
   OR (OrderDate = @LastOrderDate
       AND OrderID < @LastOrderID)
ORDER BY OrderDate DESC, OrderID DESC;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Why this can help:** With an index aligned to the sort and filters, SQL Server can find and return the next small set without having to count all pages from the beginning. Confirm the actual plan: the optimizer is not required to use a particular seek shape, and the `OR` expression may be handled differently depending on the index and workload.

**Critical detail:** The cursor must come from the last *visible* row, not from an extra `TOP 51` lookahead row. If you fetch 51 to detect a next page, return only 50 and build the cursor from row 50.

### SQL Script 10 — Previous page navigation

```sql
/*
CASE 008 - SCRIPT 10
PURPOSE: Fetch rows before the first visible row of a page.
SAFETY: READ ONLY.
ASSUMPTION: Inputs are the FIRST visible row of current page.
NOTE: Reverse the returned ASC order in the application to
      display the same newest-first descending sort.
*/
DECLARE @PageSize int = 50;
DECLARE @FirstOrderDate datetime2(3)
    = '2026-11-10T14:25:00.000';
DECLARE @FirstOrderID bigint = 7849970;

SELECT TOP (@PageSize)
    OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.SalesOrders
WHERE OrderDate > @FirstOrderDate
   OR (OrderDate = @FirstOrderDate
       AND OrderID > @FirstOrderID)
ORDER BY OrderDate ASC, OrderID ASC;
```

**Why the order is ASC:** To find the nearest preceding 50 rows, SQL Server retrieves the older-list counterpart in reverse traversal order. The application reverses those 50 rows for display; simply sorting DESC inside the SQL query would instead choose the wrong 50 rows.

---

## 8. Step 5 — Design the supporting index carefully

### SQL Script 11 — Candidate covering ordered index (DO NOT EXECUTE IN PRODUCTION AS-IS)

```sql
/*
CASE 008 - SCRIPT 11
PURPOSE: Example index aligned to global OrderDate pagination.
STATUS: DISABLED CHANGE EXAMPLE.
REQUIRES: Tested migration script, free space, maintenance
          assessment, approval, rollback and write regression.
DO NOT RUN THIS DDL BLINDLY ON PRODUCTION.
*/
/*
CREATE NONCLUSTERED INDEX IX_SalesOrders_OrderDate_OrderID
ON dbo.SalesOrders
(
    OrderDate DESC,
    OrderID DESC
)
INCLUDE (CustomerID, TotalAmount);
*/
```

If the real query has `WHERE CustomerID = @CustomerId`, a better candidate is often:

```sql
/*
ALTERNATIVE DESIGN FOR CUSTOMER-SCOPED LISTINGS.
Choose based on tested queries and existing indexes.
*/
/*
CREATE NONCLUSTERED INDEX IX_SalesOrders_Customer_OrderDate_ID
ON dbo.SalesOrders
(
    CustomerID,
    OrderDate DESC,
    OrderID DESC
)
INCLUDE (TotalAmount);
*/
```

**Field note:** An index can make read navigation faster and still hurt a business-critical system if it adds heavy writes, storage, log volume, or maintenance. Check for overlapping indexes before adding another one.

---

## 9. Step 6 — Handle filters, duplicates and correctness

### SQL Script 12 — Customer-filtered keyset pagination

```sql
/*
CASE 008 - SCRIPT 12
PURPOSE: Apply the SAME customer filter on every page.
SAFETY: READ ONLY.
NOTE: The cursor is meaningful only together with the
      original sort, customer, security scope, and filters.
*/
DECLARE @CustomerId int = 42;
DECLARE @PageSize int = 50;
DECLARE @LastOrderDate datetime2(3)
    = '2026-11-10T14:25:00.000';
DECLARE @LastOrderID bigint = 7849921;

SELECT TOP (@PageSize)
    OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.SalesOrders
WHERE CustomerID = @CustomerId
  AND
  (
      OrderDate < @LastOrderDate
      OR (OrderDate = @LastOrderDate
          AND OrderID < @LastOrderID)
  )
ORDER BY OrderDate DESC, OrderID DESC;
```

**Why the parentheses matter:** Without proper grouping, `OR` can accidentally permit rows from other customers. In a multitenant database, that is not merely a performance problem; it can become a data-exposure problem.

If `OrderDate` can be NULL, or if users can sort by mutable fields like `Status` or `LastUpdatedDate`, this simple predicate is insufficient without a precisely defined NULL and consistency policy. The chapter's assumed training schema treats `OrderDate` as NOT NULL and effectively immutable.

### SQL Script 13 — Check non-unique dates (lab only)

```sql
/*
CASE 008 - SCRIPT 13
PURPOSE: Show why OrderDate alone is not a stable cursor.
RUN ON: Staging, because aggregate scan can be expensive.
SAFETY: SELECT only, but may read the full index/table.
*/
SELECT TOP (10)
    OrderDate,
    COUNT_BIG(*) AS OrdersWithSameTimestamp
FROM dbo.SalesOrders
GROUP BY OrderDate
HAVING COUNT_BIG(*) > 1
ORDER BY OrdersWithSameTimestamp DESC;
```

**Interpretation:** If many rows share a date, `WHERE OrderDate < @LastOrderDate` alone will skip orders with that same date that were not yet displayed. Conversely, using `<=` without a unique tie-breaker can repeat rows. Composite `(OrderDate, OrderID)` solves this *ordering ambiguity* for an unchanged dataset.

### SQL Script 14 — Verify adjacent pages return identical IDs (staging)

```sql
/*
CASE 008 - SCRIPT 14
PURPOSE: Compare PAGE 2 via OFFSET with PAGE 2 via keyset.
RUN ON: Staging with stable, unchanged test data.
SAFETY: SELECTs and session-local temp-table work only.
ASSUMPTIONS: OrderDate NOT NULL; OrderID unique.
Expected result: zero rows (no differences).
*/
DECLARE @PageSize int = 50;
DECLARE @CursorDate datetime2(3);
DECLARE @CursorId bigint;

DROP TABLE IF EXISTS #Page1Keys;

SELECT TOP (@PageSize) OrderID, OrderDate
INTO #Page1Keys
FROM dbo.SalesOrders
ORDER BY OrderDate DESC, OrderID DESC;

SELECT TOP (1)
    @CursorDate = OrderDate,
    @CursorId = OrderID
FROM #Page1Keys
ORDER BY OrderDate ASC, OrderID ASC;

IF @CursorId IS NULL
    THROW 50001, 'No rows: test data required.', 1;

;WITH OffsetPage2 AS
(
    SELECT OrderID
    FROM dbo.SalesOrders
    ORDER BY OrderDate DESC, OrderID DESC
    OFFSET @PageSize ROWS FETCH NEXT @PageSize ROWS ONLY
),
KeysetPage2 AS
(
    SELECT TOP (@PageSize) OrderID
    FROM dbo.SalesOrders
    WHERE OrderDate < @CursorDate
       OR (OrderDate = @CursorDate AND OrderID < @CursorId)
    ORDER BY OrderDate DESC, OrderID DESC
),
OnlyOffset AS
(
    SELECT OrderID FROM OffsetPage2
    EXCEPT SELECT OrderID FROM KeysetPage2
),
OnlyKeyset AS
(
    SELECT OrderID FROM KeysetPage2
    EXCEPT SELECT OrderID FROM OffsetPage2
)
SELECT 'Only OFFSET' AS Difference, OrderID FROM OnlyOffset
UNION ALL
SELECT 'Only KEYSET', OrderID FROM OnlyKeyset;

DROP TABLE IF EXISTS #Page1Keys;
```

**How to read the result:** Zero rows means these two approaches produced the same second-page *set* for the test. The UI must still verify the correct ordering. This is not a guarantee under concurrent changes; tests should use a consistent dataset or agreed snapshot semantics.

---

## 10. What about new orders arriving between page requests?

There are two separate questions:

1. **Is ordering deterministic?** `ORDER BY OrderDate DESC, OrderID DESC` is unique if `OrderID` is unique. That fixes the tie problem.
2. **Is the underlying data fixed?** Users may insert, delete, or update orders while someone navigates. Deterministic ordering does not freeze a changing dataset.

OFFSET is especially vulnerable to shifting positions: an order inserted ahead of page 2 may cause an order from page 1 to appear again. Keyset usually handles the *forward continuation* more naturally if sort keys are immutable, but it does not provide a frozen snapshot, and deletes or backdated inserts can still change which rows exist.

**Choose a consistency contract:**

- For live feeds: define that results are a moving view; cursor continues from an immutable unique key.
- For audit/export: use a consistent snapshot or materialized report/selection. Do not leave a long-running database snapshot transaction open across human page navigation without considering version-store pressure.
- For business dashboards: a cutoff timestamp plus immutable ordering can narrow the moving dataset, but any backdated inserts or updates still require explicit semantics.

**Security:** Treat client-provided cursors as untrusted. Bind them as typed parameters; validate tenant and filter scope; consider signing opaque tokens when they contain application state.

---

## 11. What about clicking Page 1000 directly?

This is a product question as much as a SQL question. A keyset cursor identifies a known position, not an arbitrary ordinal.

| User experience | Practical navigation design |
|---|---|
| Next / Previous | Keyset with `(OrderDate, OrderID)` cursor |
| Jump to a specific date | Apply indexed date filter, then seek |
| Jump to Page 1000 | Require anchor mapping or accept explicit OFFSET cost |
| Random access in a frozen report | Build a materialized export/report snapshot |
| Audit record lookup | Search by exact order ID, date, customer, or range |
| UI needs approximate total page count | Compute separately with caching/approximation where acceptable |

Do not return an expensive `COUNT_BIG(*)` for every page request unless the total is genuinely needed and its cost is acceptable. Do not silently change the meaning of a numbered-page interface when switching to a cursor API.

---

## 12. Step 7 — Mitigate safely during a live incident

Suppose Page 1000 is currently generating repeated timeouts under peak traffic.

An incident manager may approve one or more **temporary** measures: a maximum depth for interactive browsing, a date-range filter, a report-export workflow, or a cached snapshot. If the application contract requires unrestricted deep paging, communicate the limitation and get explicit product approval rather than changing behavior secretly.

For every mitigation, record:

| Operational item | Example |
|---|---|
| Affected endpoint | `/orders/history` |
| Reason | Very deep offsets causing excessive reads |
| Change | Temporarily require a narrower date range |
| Approval | Application owner and incident commander |
| Possible side effects | Fewer historical rows visible in interactive UI |
| Rollback trigger | Required business workflow cannot be completed |
| Owner and review | Named owner, expiry, and re-evaluation |

**Never run `DBCC FREEPROCCACHE`, `DBCC DROPCLEANBUFFERS`, or restart SQL Server as a routine pagination fix.** Those actions affect unrelated workloads and do not correct the page-navigation algorithm.

---

## 13. Step 8 — Prove the permanent correction

### Example before/after benchmark

| Metric | OFFSET Page 1000 | Keyset after known anchor |
|---|---:|---:|
| Records returned | 50 | 50 |
| Logical reads | 68,000 | 180 |
| SQL elapsed time | 11.8 sec | 0.095 sec |
| API p95 latency | 12.4 sec | 0.24 sec |
| Duplicate/missing IDs in static test | Not observed | Not observed |

*Illustrative values only. Keyset performance assumes a useful anchor and supporting ordered access path. A direct page-number jump is not covered by this comparison.*

### Minimum production verification

1. Benchmark the **same filters, tenant, sort and page size** before and after.
2. Compare shallow and deep sequential navigation with equivalent concurrency.
3. Verify exact returned IDs and sort order for a stable test dataset.
4. Test repeated timestamps and the final page, empty page, and page-size boundaries.
5. Test inserts, deletes, and updates under the documented consistency contract.
6. Confirm any additional index does not harm inserts/updates/deletes or increase storage and log overhead beyond approved limits.
7. Confirm application p50/p95, SQL duration, logical reads, timeout rate, and API error rate.
8. Track query behavior as the table grows beyond the current dataset size.

### Example acceptance criteria (set to match actual business targets)

- Page 1 p95 below 300 ms.
- Deep **sequential** page p95 below 500 ms with an available anchor.
- Identical order IDs and order on static data across two implementations.
- No page-to-page duplicate IDs under the agreed test conditions.
- No unacceptable increase in order-insert or order-update latency.

*Targets above are hypothetical, not SQL Server product guarantees.*

---

## 14. Hands-on DBA lab: reproduce the issue in a test database

The following **optional lab** creates a small synthetic table in a disposable **nonproduction** database. Do not run it in a production database or one with similarly named real objects.

### SQL Script 15 — Create disposable demonstration data (nonproduction only)

```sql
/*
CASE 008 - SCRIPT 15
PURPOSE: Build 100,000 fake orders in a lab database.
CHANGES DATA: YES -- NONPRODUCTION ONLY.
WARNING: Do not run against a production database.
This lab intentionally does not match every production index.
*/
IF OBJECT_ID(N'dbo.PaginationLabOrders', N'U') IS NOT NULL
    THROW 50002, 'Lab table exists. Use a fresh test database.', 1;

CREATE TABLE dbo.PaginationLabOrders
(
    OrderID bigint NOT NULL CONSTRAINT PK_PaginationLabOrders
        PRIMARY KEY CLUSTERED,
    OrderDate datetime2(3) NOT NULL,
    CustomerID int NOT NULL,
    TotalAmount decimal(12,2) NOT NULL
);

;WITH Digits AS
(
    SELECT d.n
    FROM (VALUES (0),(1),(2),(3),(4),(5),(6),(7),(8),(9)) AS d(n)
),
Numbers AS
(
    SELECT TOP (100000)
        ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS rn
    FROM Digits a
    CROSS JOIN Digits b
    CROSS JOIN Digits c
    CROSS JOIN Digits d
    CROSS JOIN Digits e
)
INSERT dbo.PaginationLabOrders
    (OrderID, OrderDate, CustomerID, TotalAmount)
SELECT
    CONVERT(bigint, rn),
    DATEADD(minute, CONVERT(int, rn / 5),
            CONVERT(datetime2(3), '2025-01-01T00:00:00')),
    CONVERT(int, rn % 5000) + 1,
    CONVERT(decimal(12,2), (rn % 9000) / 10.0)
FROM Numbers;

SELECT COUNT_BIG(*) AS LabRowCount
FROM dbo.PaginationLabOrders;
```

**Lab observation:** You should have 100,000 rows with duplicate timestamps (five or more rows can share the same minute). This makes the composite tie-breaker visible.

### SQL Script 16 — Compare both algorithms against lab data

```sql
/*
CASE 008 - SCRIPT 16
PURPOSE: Compare OFFSET and keyset in staging.
SAFETY: SELECT only; reads the test table.
Run with actual execution plan if useful.
*/
DECLARE @PageSize int = 50;
DECLARE @Offset bigint = 49950;

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

PRINT 'OFFSET page 1000';
SELECT OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.PaginationLabOrders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY;

PRINT 'FIRST page for keyset';
SELECT TOP (@PageSize)
    OrderID, OrderDate, CustomerID, TotalAmount
FROM dbo.PaginationLabOrders
ORDER BY OrderDate DESC, OrderID DESC;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**Instructor note:** This lab's immediate keyset example retrieves the **first** page, not page 1000. To compare page 1000 *fairly*, you must provide the keyset query with the real anchor from page 999 or test adjacent pages via Script 14. Keyset's advantage is continuation from an already known position, not free random jumping.

### SQL Script 17 — Test an ordered lab index (nonproduction only)

```sql
/*
CASE 008 - SCRIPT 17
PURPOSE: Observe impact of an ordered covering index.
CHANGES SCHEMA: YES -- NONPRODUCTION LAB ONLY.
*/
CREATE NONCLUSTERED INDEX IX_PaginationLabOrders_Date_ID
ON dbo.PaginationLabOrders (OrderDate DESC, OrderID DESC)
INCLUDE (CustomerID, TotalAmount);

-- Re-run Script 16 and compare plan, reads and elapsed time.
-- Clean up only in the disposable lab database:
-- DROP TABLE dbo.PaginationLabOrders;
```

**Pause and inspect:** After adding the index, does OFFSET become cheaper? Does its cost still rise at deep pages? What happens to keyset continuation when you provide the cursor? What extra maintenance will a similar production index impose on order inserts?

---

## 15. Common mistakes to avoid

**Mistake 1: Returning only 50 rows must be cheap.** False. SQL may still sort, scan, skip, and perform lookups for many rows.

**Mistake 2: Replacing OFFSET with `WHERE OrderDate < @date`.** Incomplete. Duplicate timestamps can cause missing rows. Add a unique tie-breaker and matching comparison.

**Mistake 3: Using `ORDER BY OrderDate` only.** Nonunique ordering gives unstable page boundaries.

**Mistake 4: Dropping the tenant/customer filter from the next-page query.** This changes semantics and potentially exposes data. Bind the same filter set each time.

**Mistake 5: Claiming keyset makes direct Page 1000 jumps instantaneous.** A cursor needs a known anchor; jumping to arbitrary ordinals requires an additional strategy.

**Mistake 6: Creating indexes without testing writes.** Read gains can introduce storage and insert/update overhead.

**Mistake 7: Treating a changing data set as frozen.** Define whether the product displays a live feed or a consistent report snapshot.

---

## 16. One-page emergency DBA quick-fix card

**Problem:** Page 1 is fast; later pages time out.

**Run first:**

1. Capture actual `@PageNumber`, `@PageSize`, filters, sort keys, and API timing.
2. Inspect the current index design (Script 05).
3. Benchmark Page 1 and a representative deep page with `STATISTICS IO/TIME` (Scripts 03–04; staging).
4. Review actual plans for scans, Sort, Top, key lookups, and rows processed.
5. Retrieve query history from Query Store (Scripts 06–07).
6. Test composite keyset continuation (Scripts 08–09) with the same filters.
7. Test the proposed index only in a representative environment (Script 11).
8. Verify adjacent page correctness (Script 14), concurrent-write expectations, and API p95.

**Likely finding → next step**

| Evidence | Likely issue | Next move |
|---|---|---|
| Logical reads scale sharply with OFFSET | Row-skipping cost | Keyset for sequential navigation |
| Sort of large candidate set | Missing matching ordered access path | Benchmark an appropriate index |
| Lots of key lookups | Noncovering index | Evaluate narrow INCLUDE columns |
| Same date produces inconsistent pages | Nonunique sort | Add unique OrderID tie-breaker |
| SQL is fast; API remains slow | Client fetch/render/count | Instrument app and network |
| Users require jump to arbitrary page | UX/product contract | Anchor or snapshot strategy |
| High write regressions after new index | Index maintenance overhead | Redesign or roll back index |

**Permanent fix:** Choose an algorithm/index combination that matches actual navigation patterns. Measure both read and write effects.

**Verification:** Compare response time, SQL logical reads, plan shape, returned IDs, ordering, throughput, and error rate under equivalent business conditions.

> **Final field note:** You can't avoid doing work that the business truly requires. But you can avoid making SQL Server count the same 49,950 rows every time someone clicks Next. The trick is knowing where you left off—and proving the next page contains exactly the right orders.

---

## 17. Instructor's closing discussion

This chapter is not about memorizing one clever WHERE clause. It's about learning to recognize when the application asks the database for a position (`Page 1000`) and when it really needs a continuation (`the next 50 orders`). Those are different contracts.

A strong DBA checks the execution plan, validates the filtering and security boundary, reviews concurrency effects, and negotiates the application experience with the product team. Only then does the DBA create or change an index.

**Remember the production sequence:**

**Find the offset → Measure the work → Inspect the ordered index → Test a known cursor → Preserve correctness → Deploy safely → Verify under load.**

**Editorial status:** Practical manuscript draft; scripts and performance claims must be lab-tested against the target engine version, schema, data distribution, permissions, and application requirements before publication or production use.


---
<a id="case-009"></a>
### Case 009 — Date-Range Searches Ignore an Available Index

**Observed symptom:** Filtering produces scans.  
**Primary starting evidence:** Inspect SARGability and actual predicates.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Filtering produces scans”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect actual seek/scan predicates, conversions and expressions applied to the indexed date column.
3. **Isolate root cause.** Test a half-open range predicate using parameters of the correct type against an equivalent data set.
4. **Mitigate safely.** Reduce affected search range temporarily without changing semantics if approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Replace functions on the filtered column with SARGable `>= @Start AND < @End` range logic and validate index design. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare read counts, plan shape and boundary-date correctness including time zones and midnight cases. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.
---

# Case 009 — Date-Range Searches Ignore an Available Index


**Applies to:** SQL Server on-premises, SQL Server on Azure Virtual Machines, hybrid deployments, Azure SQL Database, and Azure SQL Managed Instance  
**Demand estimate:** Very High (editorial estimate, not measured keyword volume)  
**Primary symptom:** A date-filtered query scans a large table or index despite an apparently suitable date index.

> **The five-minute DBA takeaway:** Don't immediately create another index. Check the exact filter, the parameter data types, the actual execution plan's *Seek Predicates* versus residual *Predicate*, and how many pages the query reads. Rewrite the search using correct date types and a half-open range; only then decide whether a different index is justified.

---

## 1. The 9:40 AM mystery — “We already have an index!”

It's a busy morning. The Finance team reports that the Order Search screen now takes 18 seconds whenever someone chooses a month. The application team says no major changes were made to the report. An index already exists on `OrderDate`, so everybody assumes SQL Server is ignoring it.

The developer joins your call:

> “We created an index on OrderDate last year. Why is SQL Server scanning millions of orders just to find October's orders?”

You pull up the SQL statement. It contains this familiar-looking expression:

```sql
WHERE CONVERT(char(7), OrderDate, 120) = '2026-10'
```

Aha. The application is converting each order date into a formatted year-month string before comparing it with the search value. That might make the query harder for the optimizer to satisfy using a simple index range lookup.

Before announcing victory, though, you ask a senior-DBA question: **“Does the plan really scan because of that expression, or would a scan still be cheaper for this particular month?”**

That is the investigation we're going to conduct together.

### Incident snapshot (illustrative, not an actual customer record)

| Metric | Normal target | During incident |
|---|---:|---:|
| Search response p95 | 450 ms | 18.2 sec |
| Rows in `dbo.SalesOrders` | — | 28 million |
| Logical reads for monthly search | Under 5,000 (target) | 325,000 |
| SQL Server CPU | Normal baseline | Moderate |
| Existing date index | Present | Present, but ineffective for this query |

The story isn't “SQL Server hates indexes.” The story is that **an index is useful only when its design and the query's access pattern work together.**

---

## 2. A quick, practical explanation of SARGability

Imagine a library whose books are arranged by publication date.

If you ask, “Show me books dated October 2026,” the librarian can go straight to the first October book and stop after the last October book.

But what if you ask the librarian to take *every* book, rewrite its date as a seven-character string, and then compare the string with `2026-10`? The library still has a date index, but your request makes finding the answer unnecessarily complicated.

This is the idea behind **SARGability**—a *Search ARGumentable* predicate. A SARGable condition is structured so SQL Server can potentially use an index efficiently to locate the matching range.

These two expressions express the same October 2026 period **when `OrderDate` uses the assumed date/time semantics**, but may lead to different access methods:

```sql
-- Potentially expensive: a function applied to the column.
WHERE CONVERT(char(7), OrderDate, 120) = '2026-10';

-- Usually more index-friendly: direct comparison to boundaries.
WHERE OrderDate >= '2026-10-01'
  AND OrderDate <  '2026-11-01';
```

**Nuance that matters:** A SARGable predicate does *not* guarantee an Index Seek. A scan can be the correct choice when most rows qualify, the index lacks needed columns, or lookup costs exceed the cost of scanning. Also, certain expressions such as some `CONVERT(date, datetime_column)` predicates have special optimizations: don't label every column conversion automatically unseekable. Inspect the *actual plan*.

### The two things we're trying to prove

1. **Access-path problem:** The predicate prevents or discourages a selective, ordered index access path.
2. **Business-logic problem:** A rewrite must return **exactly the same relevant records**, including the first and last possible timestamps and the intended time-zone convention.

A fast query that omits midnight orders is not a fix. It's a bug with impressive benchmark numbers.

---

## 3. The DBA's incident plan: six steps, no guesswork

1. **Confirm the scope** — Which search, dates, users and deployment window are affected? Record query text, parameter types, response p95, and a healthy comparison period.
2. **Collect evidence** — Inspect schema, existing indexes, Query Store history, actual plan, logical reads, CPU and duration.
3. **Prove the cause** — Compare the original expression with a typed, half-open date range on the same data and parameters.
4. **Mitigate safely** — Use an approved smaller search window only if it preserves agreed business requirements; never silently omit data.
5. **Fix permanently** — Correct SQL and parameter binding, then test targeted index/statistics changes only if needed.
6. **Verify thoroughly** — Validate date boundaries, time-zone handling, query results, logical reads, p95 latency, and write-workload impact.

**Production safety:** Scripts 01–11 and 13–14 below are read-only, though benchmark SELECTs can be resource-intensive. Script 12 shows a *disabled* DDL change for staging; Script 15 shows *disabled* statistics maintenance. Avoid running expensive scans on production solely to collect a benchmark; use a representative test environment whenever possible.

---

## 4. Step 1 — Confirm we're looking at the right database and column

Start by checking the database context, version, and the real data type of the searched column. A surprising number of investigations go sideways because someone tests a `datetime2` column in staging while production has a string column—or because the application's date represents a different time zone.

### SQL Script 01 — Environment and column definition

```sql
/*
CASE 009 — SCRIPT 01
PURPOSE: Confirm environment and the type of the searched column.
RUN ON: All target platforms; run in the affected database.
SAFETY: Read-only.
ASSUMED TABLE: dbo.SalesOrders (replace with your real table).
*/
SELECT
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('EngineEdition') AS EngineEdition,
    SYSUTCDATETIME() AS CaptureTimeUTC;

SELECT
    s.name AS SchemaName,
    t.name AS TableName,
    c.name AS ColumnName,
    ty.name AS DataType,
    c.max_length,
    c.scale,
    c.is_nullable
FROM sys.tables AS t
JOIN sys.schemas AS s ON s.schema_id = t.schema_id
JOIN sys.columns AS c ON c.object_id = t.object_id
JOIN sys.types AS ty ON ty.user_type_id = c.user_type_id
WHERE t.object_id = OBJECT_ID(N'dbo.SalesOrders')
  AND c.name = N'OrderDate';
```

**How to read it:** If `OrderDate` is `datetime2(3)`, that gives us millisecond-resolution timestamps; `datetime` and `datetimeoffset` have different storage and conversion details. **Do not convert everything to strings just because the UI displays a date as text.** The API should ideally send typed parameters that match the column's intended semantics.

### SQL Script 02 — Inspect the indexes that already exist

```sql
/*
CASE 009 — SCRIPT 02
PURPOSE: Identify index key order and included columns.
SAFETY: Read-only; database catalog metadata.
RUN ON: All target platforms, in the affected database.
*/
SELECT
    i.name AS IndexName,
    i.type_desc,
    i.is_disabled,
    ic.key_ordinal,
    ic.is_included_column,
    c.name AS ColumnName,
    ic.is_descending_key
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
    ON ic.object_id = i.object_id AND ic.index_id = i.index_id
JOIN sys.columns AS c
    ON c.object_id = ic.object_id AND c.column_id = ic.column_id
WHERE i.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id, ic.is_included_column, ic.key_ordinal, ic.index_column_id;
```

**DBA interpretation:** An index beginning with `OrderDate` may support a date range directly. But an index whose first key is `CustomerID` and second key is `OrderDate` serves a different pattern; it often works best when the query also filters by `CustomerID`. Included columns help avoid lookups but do not extend the seekable key range.

**Pause & inspect:** Can you identify the index's leading key column? Is it really appropriate for *this* filter, or is it merely an index that happens to contain `OrderDate` somewhere?

---

## 5. Step 2 — Find the actual query and its historical performance

The developer's pasted SQL is not always identical to the command the driver sends. The application may use `nvarchar` instead of `datetime2`, inject a conversion, or add tenant and status filters. Use the captured statement and its Query Store history to avoid tuning an imaginary query.

### SQL Script 03 — Find likely statements in Query Store

```sql
/*
CASE 009 — SCRIPT 03
PURPOSE: Find queries referring to the affected table.
PREREQUISITE: Query Store enabled and capturing the workload.
SAFETY: Read-only.
IMPORTANT: Confirm the actual query_id before using it.
*/
DECLARE @Pattern nvarchar(250) = N'%SalesOrders%';

SELECT TOP (30)
    q.query_id,
    q.query_hash,
    LEFT(qt.query_sql_text, 1500) AS QueryText
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE qt.query_sql_text LIKE @Pattern
ORDER BY q.query_id DESC;
```

**What to look for:** Does the Query Store text contain `CONVERT`, `FORMAT`, `DATEDIFF`, `YEAR`/`MONTH`, or some other expression applied to the date column? Is there an implicit parameter conversion? Does the query apply additional equality filters that could make an index scan understandable?

### SQL Script 04 — Compare duration, CPU and reads for the selected query

```sql
/*
CASE 009 — SCRIPT 04
PURPOSE: Compare plans and weighted averages for one query.
PREREQUISITES: Query Store data and permissions.
SAFETY: Read-only.
NOTES:
- Replace the example query_id.
- Query Store duration and CPU use microseconds.
- Average logical I/O reads are 8-KB pages.
- Historical intervals are aggregates, NOT one execution.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)) AS AvgDuration_MS,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)) AS AvgCPU_MS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)
        AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS ri
    ON ri.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND ri.start_time >= DATEADD(day, -7, SYSUTCDATETIME())
GROUP BY p.plan_id
ORDER BY AvgDuration_MS DESC;
```

**Example output (fictional):**

| Plan ID | Executions | Average duration | Avg logical read pages |
|---:|---:|---:|---:|
| 744 | 3,200 | 14,820 ms | 325,000 |
| 701 | 2,900 | 410 ms | 2,600 |

This difference is strong evidence for further plan comparison, not absolute proof that the expression is the only cause. Check date-range size, parameter values, concurrent workload, plan differences, and any schema changes.

**DBA field note:** When the filter is monthly, compare the *same month and same customer scope*. February and December may have radically different selectivity. An unfair comparison can make a poor fix look good.

---

## 6. Step 3 — Reproduce original query behavior in a controlled environment

Here is an illustrative query using the problematic pattern. It deliberately converts each row's `OrderDate` to a year-month string. Use the real application SQL when diagnosing a real case, not this example blindly.

### SQL Script 05 — Baseline the original query

```sql
/*
CASE 009 — SCRIPT 05
PURPOSE: Capture baseline logical reads, CPU and elapsed time.
RUN ON: Staging/test database with realistic data volume.
SAFETY: SELECT only, but may scan many pages and be expensive.
ASSUMED COLUMNS: OrderID, OrderDate, TotalAmount.
*/
DECLARE @MonthKey char(7) = '2026-10';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrdersInMonth,
       SUM(TotalAmount) AS SalesAmount
FROM dbo.SalesOrders
WHERE CONVERT(char(7), OrderDate, 120) = @MonthKey;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

In SSMS, read the **Messages** tab for `logical reads`, `physical reads`, `CPU time`, and `elapsed time`. Capture the **actual execution plan** in staging (SSMS: *Include Actual Execution Plan*, Ctrl+M) and inspect the filter operators.

### Example output (fictional)

```text
Table 'SalesOrders'. Scan count 1, logical reads 325000,
physical reads 0, read-ahead reads 0.
SQL Server Execution Times: CPU time = 7600 ms, elapsed time = 12300 ms.
```

The `physical reads 0` line does **not** mean this query is cheap. A scan can read hundreds of thousands of pages from memory. The real question is whether the query needs to examine that many pages to return October's totals.

### What to inspect in the actual execution plan

| Plan attribute | What it tells you | Why it matters |
|---|---|---|
| Index Scan / Table Scan | Broad access path | The engine may inspect far more rows than needed |
| Index Seek | Ordered access into an index | Potentially effective, but check range width and residual filtering |
| Seek Predicates | What narrowed the index access | Ideally contains `OrderDate >= ... AND OrderDate < ...` |
| Predicate (residual) | What is filtered after row retrieval | A row-by-row expression may still be doing expensive work |
| Actual Rows Read | Rows visited to satisfy the operator | Can be much larger than rows returned |
| Actual vs Estimated Rows | Optimizer estimation quality | Big mismatches can cause poor access and join choices |
| Key Lookup | Additional row fetches | Many lookups can make a scan cheaper |
| Plan-affecting conversion | Type conversion affecting estimates/seeks | Check parameter and column data types |

**Important distinction:** A plan shape is evidence, not a verdict. Even an Index Seek might read millions of rows if the specified range is broad. A scan can be the optimizer's correct decision for a low-selectivity predicate.

### SQL Script 06 — Optional actual plan in staging

```sql
/*
CASE 009 — SCRIPT 06
PURPOSE: Capture actual plan XML for a controlled test.
RUN ON: Staging only, or an approved low-impact reproduction.
CAUTION: Executes the query and may be resource-intensive.
*/
DECLARE @MonthKey char(7) = '2026-10';

SET STATISTICS XML ON;
SELECT COUNT_BIG(*) AS OrdersInMonth,
       SUM(TotalAmount) AS SalesAmount
FROM dbo.SalesOrders
WHERE CONVERT(char(7), OrderDate, 120) = @MonthKey;
SET STATISTICS XML OFF;
```

Do not enable actual-plan capture indiscriminately for every query on a busy production system. Start with Query Store's compiled plans and controlled experiments.

---

## 7. Step 4 — Rewrite the search as a typed, half-open range

Instead of transforming every stored timestamp into text, transform the user's month choice into two boundaries **once**, before executing the query.

For October 2026, the boundaries are:

- Start: `2026-10-01 00:00:00` (included)
- End: `2026-11-01 00:00:00` (excluded)

This captures all timestamps on October 31 regardless of the column's fractional-second precision. It also avoids the dangerous end-of-day trick of hard-coding `23:59:59.997` or `23:59:59.999`.

### SQL Script 07 — Candidate corrected query

```sql
/*
CASE 009 — SCRIPT 07
PURPOSE: Search a month using typed half-open boundaries.
RUN ON: Staging first; SELECT only.
ASSUMPTION: OrderDate stores timestamps in the same time
            convention as the chosen boundaries.
*/
DECLARE @StartDate datetime2(3) = '2026-10-01T00:00:00.000';
DECLARE @EndExclusive datetime2(3) = '2026-11-01T00:00:00.000';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrdersInMonth,
       SUM(TotalAmount) AS SalesAmount
FROM dbo.SalesOrders
WHERE OrderDate >= @StartDate
  AND OrderDate <  @EndExclusive;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Why this may help:** The optimizer can match the predicate to ordered `OrderDate` keys directly. An appropriate index may allow a limited range scan or seek rather than inspecting unrelated periods.

**Why it might not help much:** If October contains most of the table, the query needs to read a lot of data regardless. If the index doesn't cover `TotalAmount`, many lookups might be more expensive than scanning. If the application sends other predicates, index key order may matter more than this rewrite.

### Example controlled comparison (fictional)

| Measure | Original conversion | Typed half-open range |
|---|---:|---:|
| Orders returned | 86,240 | 86,240 |
| Total sales | $12.4m | $12.4m |
| Logical reads | 325,000 | 3,100 |
| CPU time | 7,600 ms | 140 ms |
| Elapsed SQL time | 12,300 ms | 230 ms |
| Access path | Large scan | Selective index range access |

The goal isn't to achieve these exact numbers. The goal is to *measure the improvement on your real workload*, without changing the answer returned to the application.

---

## 8. Step 5 — Match parameter types to the column and test the actual application call

A query can be correct in SSMS and still perform poorly if the application sends a differently typed parameter or an unexpected time zone. `OrderDate` might be `datetime`, `datetime2`, or `datetimeoffset`; the correct comparison values must be compatible with its type and meaning.

### SQL Script 08 — A parameterized example with explicit types

```sql
/*
CASE 009 — SCRIPT 08
PURPOSE: Reproduce a typed application-style call.
RUN ON: Staging first.
IMPORTANT: Match actual column precision and app parameters.
*/
DECLARE @FromDate datetime2(3) = '2026-10-01T00:00:00.000';
DECLARE @ToDate   datetime2(3) = '2026-11-01T00:00:00.000';

EXEC sys.sp_executesql
    N'SELECT COUNT_BIG(*) AS OrderCount
      FROM dbo.SalesOrders
      WHERE OrderDate >= @FromDate
        AND OrderDate <  @ToDate;',
    N'@FromDate datetime2(3), @ToDate datetime2(3)',
    @FromDate = @FromDate,
    @ToDate = @ToDate;
```

**DBA discussion:** The driver should bind date parameters as date/time types rather than formatting them into strings. But `datetime2(3)` is *our example type*, not a universal requirement. Check the production column and application driver. Also inspect the actual plan for `CONVERT_IMPLICIT` warnings and type conversions on the **indexed column**.

### SQL Script 09 — Examine statistics on the date column

```sql
/*
CASE 009 — SCRIPT 09
PURPOSE: Inspect statistics modification and refresh history.
SAFETY: Read-only.
NOTE: Metadata visibility depends on permissions.
*/
SELECT
    s.name AS StatisticName,
    c.name AS LeadingColumn,
    p.last_updated,
    p.rows,
    p.rows_sampled,
    p.modification_counter
FROM sys.stats AS s
JOIN sys.stats_columns AS sc
    ON sc.object_id = s.object_id
   AND sc.stats_id = s.stats_id
   AND sc.stats_column_id = 1
JOIN sys.columns AS c
    ON c.object_id = sc.object_id
   AND c.column_id = sc.column_id
OUTER APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) AS p
WHERE s.object_id = OBJECT_ID(N'dbo.SalesOrders')
  AND c.name = N'OrderDate'
ORDER BY s.name;
```

If row estimates are badly wrong, inspect relevant statistics and the distribution of date values. Don't run a blanket `UPDATE STATISTICS` on every table out of habit; refresh only when the evidence supports it and assess the potential for plan changes.

---

## 9. Step 6 — Verify tricky date boundaries (including midnight)

This is where good DBAs protect the business from a deceptively fast bug.

Suppose a customer placed an order at `2026-10-31 23:59:59.9999999`. A careless end-of-month filter could exclude it. The half-open October range should include it but exclude an order recorded exactly at `2026-11-01 00:00:00`.

### SQL Script 10 — A small self-contained boundary test

```sql
/*
CASE 009 — SCRIPT 10
PURPOSE: Prove inclusive start / exclusive end behavior.
SAFETY: Read-only; uses an in-memory VALUES set.
*/
DECLARE @StartDate datetime2(7) = '2026-10-01T00:00:00';
DECLARE @EndExclusive datetime2(7) = '2026-11-01T00:00:00';

WITH Examples AS
(
    SELECT CAST(v.OrderMoment AS datetime2(7)) AS OrderMoment
    FROM (VALUES
      ('2026-09-30T23:59:59.9999999'),
      ('2026-10-01T00:00:00.0000000'),
      ('2026-10-31T23:59:59.9999999'),
      ('2026-11-01T00:00:00.0000000')
    ) AS v(OrderMoment)
)
SELECT
    OrderMoment,
    CASE WHEN OrderMoment >= @StartDate
           AND OrderMoment < @EndExclusive
         THEN 'INCLUDED' ELSE 'EXCLUDED'
    END AS OctoberResult
FROM Examples
ORDER BY OrderMoment;
```

**Expected:** September's final moment = excluded; October's first and final moments = included; November's first moment = excluded.

### What about time zones and daylight saving time?

If your database stores UTC but the user selects “October” in New York local time, `2026-10-01 00:00 UTC` is not necessarily the start of October **in New York**. Convert the two **local calendar boundaries separately** into UTC, then compare the UTC column to those UTC boundaries.

### SQL Script 11 — Correctly form local-to-UTC boundaries (read-only)

```sql
/*
CASE 009 — SCRIPT 11
PURPOSE: Convert local month boundaries to UTC.
RUN ON: SQL Server 2016+, Azure SQL Database, Managed Instance.
SAFETY: Read-only.

ASSUMPTION: OrderDateUTC stores UTC datetime2 values.
TIME ZONE: Example uses Windows zone 'Eastern Standard Time'.
WHY TWO CONVERSIONS? DST can change the UTC offset
                       between the start and end dates.
*/
DECLARE @LocalStart datetime2(0) = '2026-10-01T00:00:00';
DECLARE @LocalEnd   datetime2(0) = '2026-11-01T00:00:00';

DECLARE @StartUTC datetime2(0) =
    CAST((@LocalStart AT TIME ZONE 'Eastern Standard Time'
          AT TIME ZONE 'UTC') AS datetime2(0));

DECLARE @EndUTC datetime2(0) =
    CAST((@LocalEnd AT TIME ZONE 'Eastern Standard Time'
          AT TIME ZONE 'UTC') AS datetime2(0));

SELECT @StartUTC AS StartUTC, @EndUTC AS EndExclusiveUTC;

/* Example usage; replace OrderDateUTC with real column:
SELECT COUNT_BIG(*)
FROM dbo.SalesOrders
WHERE OrderDateUTC >= @StartUTC
  AND OrderDateUTC <  @EndUTC;
*/
```

**Critical note:** `AT TIME ZONE` applies time-zone rules that can change over time; verify the business's required time-zone policy, daylight-saving transitions, and historical calendar rules. `datetimeoffset` columns require deliberate offset-aware comparisons. Avoid wrapping the stored date column in `AT TIME ZONE` inside a high-volume filter when you can convert the boundaries once instead.

---

## 10. Step 7 — If the predicate is fixed but performance is still poor

The next mistake is assuming that a perfectly written range filter guarantees a fast query. Let's consider the remaining branches.

| Evidence | What may be happening | Next action |
|---|---|---|
| Half-open range, yet table scan remains | Month contains most rows, or scan is cheaper | Check selectivity and compare true I/O and CPU costs |
| Seek plus huge residual predicate | Only some conditions are seekable | Inspect `Seek Predicates` and residual `Predicate` separately |
| Seek plus thousands of key lookups | Index doesn't cover selected columns | Test a covering index with write-cost measurement |
| Seek uses wrong leading key | Existing index is keyed for a different workload | Reconsider index key order using real filters |
| Estimates are far below actual | Statistics/data skew or parameter sensitivity | Inspect histograms, parameters, plan variants |
| SQL is fast but API remains slow | Fetch, rendering, connection or network delay | Compare server-only and end-to-end timings |
| Reads increase after adding an index | New index changes plan or lookups | Compare plans; roll back if regression verified |
| Query only slow on large periods | Actual workload demand grows with selectivity | Consider summary tables, partition-aware design, or alternate user experience |

### Optional index design — staging and approval only

A narrow index might support a monthly aggregation. But choose the index keys and included columns based on the real WHERE, JOIN, GROUP BY and SELECT clauses.

### SQL Script 12 — Candidate index (disabled by default)

```sql
/*
CASE 009 — SCRIPT 12
PURPOSE: Illustrate an index supporting a selective date range.
WARNING: DDL changes the database; requires approval.
RUN ON: Representative staging environment FIRST.
REVIEW: Existing indexes, storage, inserts/updates, maintenance.
ROLLBACK: DROP the test index under an approved change.

CREATE NONCLUSTERED INDEX IX_SalesOrders_OrderDate_Case009
ON dbo.SalesOrders (OrderDate)
INCLUDE (TotalAmount);

-- Approved rollback example:
-- DROP INDEX IX_SalesOrders_OrderDate_Case009
-- ON dbo.SalesOrders;
*/
```

An index like this may help when the date range is selective and the aggregation only needs `OrderDate` and `TotalAmount`. It might not be the best index for a `CustomerID + date` search or for an analytical scan of the majority of the table. Do **not** add every displayed column to `INCLUDE` without checking storage and write penalties.

### SQL Script 13 — Verify original and corrected query row sets match

```sql
/*
CASE 009 — SCRIPT 13
PURPOSE: Confirm the rewritten filter does not drop or add OrderIDs.
RUN ON: Representative staging environment.
SAFETY: SELECT only; can be expensive.
ASSUMPTION: OrderID uniquely identifies each order.
*/
DECLARE @MonthKey char(7) = '2026-10';
DECLARE @StartDate datetime2(3) = '2026-10-01T00:00:00';
DECLARE @EndExclusive datetime2(3) = '2026-11-01T00:00:00';

WITH OldRows AS
(
    SELECT OrderID FROM dbo.SalesOrders
    WHERE CONVERT(char(7), OrderDate, 120) = @MonthKey
),
NewRows AS
(
    SELECT OrderID FROM dbo.SalesOrders
    WHERE OrderDate >= @StartDate
      AND OrderDate < @EndExclusive
)
SELECT COUNT_BIG(*) AS MissingFromNew
FROM (SELECT OrderID FROM OldRows
      EXCEPT
      SELECT OrderID FROM NewRows) AS Difference;

/* Reverse comparison: records introduced by the rewrite. */
WITH OldRows AS
(
    SELECT OrderID FROM dbo.SalesOrders
    WHERE CONVERT(char(7), OrderDate, 120) = @MonthKey
),
NewRows AS
(
    SELECT OrderID FROM dbo.SalesOrders
    WHERE OrderDate >= @StartDate
      AND OrderDate < @EndExclusive
)
SELECT COUNT_BIG(*) AS UnexpectedInNew
FROM (SELECT OrderID FROM NewRows
      EXCEPT
      SELECT OrderID FROM OldRows) AS Difference;
```

**How to read this:** `MissingFromNew = 0` is necessary, but not sufficient. Also run the reverse comparison, verify business totals, investigate `NULL` and time-zone semantics, and confirm all required customer/tenant filters are preserved.

### SQL Script 14 — Azure SQL Database resource context

```sql
/*
CASE 009 — SCRIPT 14
PURPOSE: Check whether Azure SQL Database resource caps
are contributing to slow date searches.
RUN ON: Azure SQL Database only, in the affected database.
NOT FOR: Azure SQL Managed Instance.
SAFETY: Read-only.
*/
SELECT TOP (20)
    end_time,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

For SQL Server on-premises and Azure VMs, use server/VM CPU, storage and memory telemetry. For Azure SQL Managed Instance, monitor instance-level metrics and appropriate platform views instead of assuming Azure SQL Database's `sys.dm_db_resource_stats` is available.

### SQL Script 15 — Targeted statistics maintenance (disabled by default)

```sql
/*
CASE 009 — SCRIPT 15
PURPOSE: Example of statistics maintenance only when
estimation problems justify it.
WARNING: Changes database state; may recompile plans.
APPROVAL: Required. Test on production-like data.

-- Change the statistic name after inspecting sys.stats.
-- UPDATE STATISTICS dbo.SalesOrders IX_SalesOrders_OrderDate
-- WITH RESAMPLE;

Do not execute this by habit. Confirm the statistic exists,
its sampling is appropriate, and a maintenance window or
safe production plan is in place.
*/
```

---

## 11. Step 8 — Immediate mitigation and the permanent fix

Imagine your real investigation demonstrates that a monthly report is scanning 28 million order records because the application formats the indexed date column inside the WHERE clause.

**Immediate containment:** With business approval, temporarily constrain the date range shown by the affected screen *only if the product owner agrees to the reduced scope*. Communicate any limitation clearly. Don't silently change the requested reporting period or hide records.

**Permanent correction:** Replace the column-side formatting predicate with properly typed, half-open ranges; ensure the application sends correct parameters; assess existing indexes and targeted statistics. Confirm the same result set and all applicable business filters.

**Change-control record:** Document the owner, exact SQL/code version, expected improvements, regression risks, monitoring window, rollback owner, and the trigger to back out. If an index was added, measure write throughput, log volume and index storage before declaring success.

### An honest comparison of fixes

| Idea | Good when | Risk / limitation |
|---|---|---|
| Rewrite date predicate | Conversion obscures index range | Must preserve original date and time-zone semantics |
| Correct parameter types | Implicit conversion distorts plan | Driver and column types must be coordinated |
| Refresh targeted statistics | Estimates shown to be stale | Plans may change and regress other parameter values |
| Create suitable index | Selective access path missing | Extra storage and write overhead |
| Change report UX | Huge historic ranges are inherently expensive | Business approval needed |
| Pre-aggregate report data | Repeated expensive aggregates dominate | Refresh consistency and staleness policy needed |
| Add more CPU/scale service | Measured capacity limit remains | Doesn't repair wasteful scan logic |

---

## 12. Step 9 — Verify the fix, including edge cases

The best DBA demonstration uses the **same month, user parameters, data snapshot, and concurrency** before and after the change.

### Example before/after results (fictional)

| Verification item | Before | After |
|---|---:|---:|
| API search p95 latency | 18.2 seconds | 520 ms |
| SQL logical read pages | 325,000 | 3,100 |
| SQL CPU | 7,600 ms | 140 ms |
| Returned OrderIDs | 86,240 | 86,240 |
| End-of-month boundary errors | Unknown | 0 in targeted tests |
| Nightly order insert throughput | Baseline | No material regression |

**Pass criteria:** The result set is the same; the correct time zone and date window are applied; database reads, CPU and duration improve; application p95 meets target; and concurrent writes are not materially harmed.

**Do not conclude victory from a single execution.** Compare at least typical and high-volume months, boundary cases, and realistic concurrency. Record Query Store plan IDs and the tested deployment version.

### Production closure checklist

- [ ] Confirm affected endpoint, time window, parameters and table definition.
- [ ] Capture a representative original execution plan and logical reads.
- [ ] Compare actual Seek Predicates, residual predicates and rows read.
- [ ] Verify the date range meaning (UTC, local, date-only, time precision).
- [ ] Benchmark the half-open range on representative data.
- [ ] Confirm both directions of result-set equivalence plus key aggregates.
- [ ] Confirm appropriate index design and statistics health.
- [ ] Test large and small date ranges and concurrent read/write workloads.
- [ ] Monitor application p95, SQL CPU, logical reads and timeouts.
- [ ] Document owner, rollback and recurring-alert thresholds.

---

## 13. Hands-on lab — Prove the issue without touching production

**Lab objective:** Watch how a date column transformed into a string can change query access patterns and how a typed range can make an index more useful.

**Environment:** A nonproduction database in which creating and dropping objects is permitted. Use appropriately sized *synthetic* data. The following starter is intentionally small and may show *scans* even with a good predicate because a scan is cheaper on a tiny dataset. Scale it gradually in the lab if you need an observable access-method difference.

```sql
/*
LAB — SQL Server / Azure SQL Database / Managed Instance.
NONPRODUCTION ONLY. Creates and inserts into a table.
Use your own dedicated training database.
*/

CREATE TABLE dbo.Case009Orders
(
    OrderID bigint IDENTITY(1,1) NOT NULL PRIMARY KEY,
    OrderDate datetime2(3) NOT NULL,
    TotalAmount decimal(12,2) NOT NULL
);

;WITH n AS
(
    SELECT TOP (10000)
        ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) - 1 AS rn
    FROM sys.all_objects AS a
    CROSS JOIN sys.all_objects AS b
)
INSERT dbo.Case009Orders (OrderDate, TotalAmount)
-- Spread 10,000 rows across more than two years so that
-- the September 2026 search is selective.
SELECT DATEADD(HOUR, CONVERT(int,rn) * 2,
               CAST('2025-01-01T00:00:00' AS datetime2(3))),
       CAST(25.00 + (rn % 125) AS decimal(12,2))
FROM n;

CREATE INDEX IX_Case009Orders_OrderDate
ON dbo.Case009Orders (OrderDate)
INCLUDE (TotalAmount);

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Compare actual plan and reads for this expression:
SELECT COUNT_BIG(*), SUM(TotalAmount)
FROM dbo.Case009Orders
WHERE CONVERT(char(7), OrderDate, 120) = '2026-09';

-- Compare with a direct half-open date range:
SELECT COUNT_BIG(*), SUM(TotalAmount)
FROM dbo.Case009Orders
WHERE OrderDate >= '2026-09-01T00:00:00'
  AND OrderDate <  '2026-10-01T00:00:00';

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;

-- Cleanup, only when finished with the dedicated lab:
-- DROP TABLE dbo.Case009Orders;
```

**Lab discussion:** This example distributes records across more than two years to make September 2026 a fairly narrow range. Even so, 10,000 rows may be too small for an obvious plan difference. A scan may remain cheaper. Repeat with a larger synthetic dataset and a narrower date window if necessary, and compare actual plan shape and logical reads. Notice how *index usefulness depends on selectivity, plan cost, and returned columns*.

### Pause & inspect — three questions

1. Why might a table scan be correct even with a perfectly SARGable predicate?
2. Why is `OrderDate < next_day` safer than an artificially chosen `23:59:59.997` boundary?
3. Why must a reporting date in a user's time zone be converted into **two** UTC boundaries rather than shifting both by a fixed offset?

**Suggested answers:** (1) Large ranges, small tables or expensive lookups may favor scans; (2) timestamp precision varies by data type and shouldn't dictate whether end-of-day records are excluded; (3) daylight-saving or other offset changes may occur between the boundaries.

---

## 14. Emergency DBA quick-fix card (one page)

**Problem:** Date filter performs a scan even though an index exists.

**Start with evidence:** Confirm SQL text and parameter types; inspect actual plan `Seek Predicates`, residual `Predicate`, rows read, logical reads and query-level duration.

**Fast diagnosis:**

- Function on date column? Try equivalent *typed, half-open boundaries* in staging.
- Implicit conversion on date column? Align driver parameter type with the column.
- Still scanning? Check selectivity, coverage, leading index keys, statistics and plan cost.
- Query fast in SQL but slow in the API? Examine client/network/rendering separately.
- Time-zone report? Convert user calendar bounds to the stored time basis **before** filtering.

**Safe resolution:** Correct date range logic, then approve only tested index/statistics changes. Do not clear the cache or rebuild every index as a reflex.

**Verification:** Same result rows; correct midnight and DST boundaries; improved reads/CPU/p95; no write-side regression; documented rollback.

**One sentence to remember:** **An available index is not the same thing as a usable access path.**

---

## 15. Senior DBA field lesson — The index was never the villain

Back in our fictional incident, the developer originally wanted another index. But the table already had an index on `OrderDate`.

The decisive step was inspecting the SQL and the execution plan together. We saw that the application was converting the date column into text to compare month labels. After testing a typed October range on production-like data, the DBA confirmed the same result rows with a much smaller read footprint.

The permanent solution was not a dramatic server configuration change. It was a better question to the optimizer.

And that's one of the most important habits for a performance engineer: **Don't ask the database to do unnecessary work, then buy more hardware to help it work harder.**

**Case 009 troubleshooting chain:**

**Observe the scan → inspect the predicate → confirm data types → compare plans and reads → test a half-open range → verify dates and results → implement the smallest safe fix → monitor the real application.**

*This is an instructional case chapter, not a claim that every date-column function forces a scan. Reproduce all scripts in the correct environment and verify behavior on the intended SQL Server platform before production use.*

---
<a id="case-010"></a>
### Case 010 — A Tiny Query Waits for Seconds Despite Idle CPU

**Observed symptom:** Low CPU but high elapsed time.  
**Primary starting evidence:** Inspect session wait type and blocking session.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Low CPU but high elapsed time”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check sys.dm_exec_requests for wait_type, wait_time, blocking_session_id and elapsed versus CPU time.
3. **Isolate root cause.** Determine whether the delay is a lock, scheduler, I/O, network, memory grant or external wait.
4. **Mitigate safely.** If blocked, contact the owning transaction team; avoid killing an unidentified head blocker. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Remove the proved wait source: shorten transaction, repair resource, reduce result transfer or correct client behavior. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Repeat the tiny query during incident-like load and confirm wait time and p95 latency normalize. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

---
# Case 010 — A Tiny Query Waits for Seconds Despite Idle CPU



**Reader-demand estimate:** Very High (qualitative)  
**Symptom:** Low CPU, unexpectedly high query elapsed time  
**Starting evidence:** `sys.dm_exec_requests`, per-task waits, blocking chains, application telemetry  
**Chapter goal:** Show the reader how to identify what a query is **waiting for**, rather than blindly trying to make it use more CPU.

> **Book promise:** Begin with the user's complaint. Run a small, clearly commented diagnostic script. Understand the result. Follow the evidence to a safe solution. Verify the outcome.

---

## 1. The 2:15 PM mystery — the server is idle, but the application is not

It is Thursday afternoon. Your SQL Server dashboard looks unusually peaceful: CPU at about 12%, no alarming memory pressure, and no obvious disk saturation. You are considering the radical idea of drinking a coffee while it is still hot.

Then your application support channel lights up.

> **Support engineer:** “The Order Status screen takes almost 20 seconds, and customers are getting timeouts. It runs this query. How can one row be so slow?”

```sql
-- Illustrative query only: table and key are from the story.
SELECT OrderStatus
FROM dbo.Orders
WHERE OrderID = 105728;
```

One table. A single order ID. One expected row. The developer confirms that `OrderID` is indexed. Yet the request is taking **18.6 seconds**.

Here is the first useful clue: the SQL request accumulated **3 milliseconds of CPU** during those 18.6 seconds. The server as a whole is not busy, either.

That difference changes our troubleshooting strategy. We should not begin by rebuilding indexes or increasing the CPU allocation. We need to ask a better question:

> **What is stopping this query from moving forward?**

### Incident snapshot — invented figures for training

| Observation | Normal | During incident |
|---|---:|---:|
| Order Status API p95 | 30 ms | 19.1 sec |
| SQL statement elapsed | 8 ms | 18.6 sec |
| SQL statement CPU time | 2 ms | 3 ms |
| Server CPU utilization | 10–20% | 12% |
| Application timeouts | 0.1% | 11% |

These figures are not benchmark guarantees or measurements from a live customer environment.

### An experienced DBA's first move

Do not tune the query until you have found out whether it is running, blocked, queued, or waiting for a dependency. The first minute of careful evidence collection is usually worth more than a rushed change that erases the clues.

---

## 2. Basic discussion — CPU time, elapsed time, and waits

Think of a bank teller. Processing your withdrawal takes 20 seconds, but you stand in line for 15 minutes. Your visit takes 15 minutes and 20 seconds, even though the actual work takes only 20 seconds.

A SQL request has a similar distinction:

- **Elapsed time:** Wall-clock duration since the request began, including work and waiting.
- **CPU time:** CPU processing consumed by the request. Parallel execution can complicate the comparison because CPU accumulates across workers.
- **Wait type:** The resource or event a request or task is currently waiting for.
- **Blocking session:** The identified owner preventing a request from acquiring a lock or other resource, when such an owner can be determined.
- **Wait duration:** The age of a *current wait*, not necessarily the entire time that the request has been slow.

**Important:** Low server CPU plus a high elapsed time does not, by itself, prove blocking. It could indicate data I/O, a memory grant, a saturated worker pool, slow client row consumption, an external dependency, or an application delay outside SQL Server.

### Six useful wait clues

| Evidence | What it often suggests | What to verify next |
|---|---|---|
| `LCK_M_%` | A lock is delaying progress | Blocking session, lock mode, open transaction |
| `PAGEIOLATCH_%` | A database page is being brought from storage | Physical reads, file latency, query access path |
| `WRITELOG` | A commit/log-flush dependency | Log-write latency, transaction pattern, log throughput |
| `RESOURCE_SEMAPHORE` | Waiting for query execution memory | Memory-grant queues and competing queries |
| `THREADPOOL` | Insufficient available worker threads | Active requests, blocked workers, connection pressure |
| `ASYNC_NETWORK_IO` | SQL is waiting for the client to consume results | Row counts, client processing and network path |

Other wait families (`SOS_SCHEDULER_YIELD`, `PAGELATCH_%`, `OLEDB`, or `PREEMPTIVE_%`) require their own careful investigations. A wait name is a lead—not a verdict.

> **Field note:** Don't say “the network is slow” simply because you see `ASYNC_NETWORK_IO`. In many cases the client application is just reading rows slowly.

---

## 3. The emergency DBA route: five decisions before changing anything

1. **Confirm:** Is the affected SQL request slow on the server, or is only the API slow?
2. **Observe:** Is the session suspended, runnable, or actively running? What is its current wait?
3. **Trace:** If it is blocked, who owns the resource, and is that session blocked in turn?
4. **Classify:** If it is not blocked, follow the relevant I/O, worker, memory, network, or external-wait branch.
5. **Fix and prove:** Apply the smallest approved correction, then compare like-for-like production metrics.

The next scripts follow this order. All diagnostic scripts below are read-only unless clearly marked as **nonproduction lab** or **optional change**.

### Before running DMV scripts

- Connect to the **correct database and service**.
- Capture an **UTC timestamp** and application correlation/request ID.
- SQL Server 2022 and 2025 commonly require `VIEW SERVER PERFORMANCE STATE` for server-level DMV visibility; earlier versions often use `VIEW SERVER STATE`.
- Azure SQL Database has database-scoped visibility and service-tier-specific permissions. Do **not** assume you can see every session on a logical server.
- In Azure SQL Database, session IDs should be interpreted within their database context.
- Avoid high-frequency polling during a serious incident; controlled snapshots and appropriate Extended Events are preferable.

---

## 4. Step 1 — Confirm the platform and the time

### SQL Script 01 — Know which engine you are troubleshooting

```sql
/*
CASE 010 - SCRIPT 01
PURPOSE: Record time, database, and SQL engine type.
SAFETY: Read-only.
PLATFORMS: SQL Server, Azure VM, Managed Instance, Azure SQL DB.
*/
SELECT
    SYSUTCDATETIME()                 AS CaptureTimeUTC,
    DB_NAME()                        AS ConnectedDatabase,
    @@SPID                           AS MySessionID,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition')        AS Edition,
    SERVERPROPERTY('EngineEdition')  AS EngineEdition;
```

**Read it like a DBA:** The timestamp lets you match database observations with application logs and Azure Monitor. The engine edition helps determine which further scripts are appropriate. For example, engine edition 5 generally indicates Azure SQL Database; 8 indicates Azure SQL Managed Instance. A normal SQL Server instance running on a VM cannot be classified as “Azure-hosted” using this property alone.

**Do not claim success yet:** This script provides context, not the bottleneck.

---

## 5. Step 2 — Inspect active requests: the most important first SQL

### SQL Script 02 — Spot waiting sessions and compare CPU with elapsed time

```sql
/*
CASE 010 - SCRIPT 02
PURPOSE:
  Show current requests, waits, blockers, CPU, and elapsed time.
SAFETY: Read-only; one controlled snapshot.
PLATFORMS: SQL Server/VM/MI; on Azure SQL DB output is scoped
           to what the connected user/database is allowed to see.
*/
SELECT TOP (30)
    r.session_id,
    DB_NAME(r.database_id) AS DatabaseName,
    s.program_name,
    r.status,
    r.command,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time AS CurrentWait_MS,
    r.last_wait_type,
    r.wait_resource,
    r.cpu_time AS CPU_MS,
    r.total_elapsed_time AS Elapsed_MS,
    r.logical_reads,
    r.reads AS PhysicalReadOperations,
    r.start_time
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

### Example output

| Session | Status | Blocked by | Wait | Current wait | CPU | Elapsed |
|---:|---|---:|---|---:|---:|---:|
| 85 | suspended | 91 | `LCK_M_S` | 18,400 ms | 3 ms | 18,600 ms |
| 86 | suspended | 91 | `LCK_M_S` | 11,900 ms | 2 ms | 12,100 ms |
| 104 | running | 0 | NULL | 0 ms | 5 ms | 9 ms |

This is the turning point of the investigation. Sessions 85 and 86 are waiting for shared locks; both identify session **91** as the blocker. Session 104 is progressing normally.

### What the columns really mean

- **`Elapsed_MS`** — how long the request has been alive; not necessarily time spent on CPU.
- **`CPU_MS`** — accumulated request CPU time; parallel plans require additional care.
- **`wait_type`** — current request-level wait, which can change between snapshots.
- **`CurrentWait_MS`** — duration of the current wait, not cumulative lifetime waiting.
- **`blocking_session_id`** — who is identified as blocking; `0` does not guarantee that the request is healthy.
- **`wait_resource`** — sometimes helps identify the exact lock or resource being requested.

**Special blocker IDs:** `-2` may denote an orphaned distributed transaction; `-3` a deferred-recovery transaction; `-4`/`-5` indicate an undetermined or untracked latch owner. Do not interpret them as normal user session numbers or issue a `KILL` based on them.

**Critical lesson:** An indexed query can wait 18 seconds for a lock. The index can be completely healthy while the transaction lifecycle is not.

---

## 6. Step 3 — Check task-level waits when the request snapshot is inconclusive

A parallel query can have multiple worker tasks, each with a different wait. The request-level view does not always tell the entire story.

### SQL Script 03 — Inspect currently waiting tasks

```sql
/*
CASE 010 - SCRIPT 03
PURPOSE: See the waits of individual SQL worker tasks.
SAFETY: Read-only.
NOTE: Parallel requests can produce multiple rows per session.
*/
SELECT TOP (40)
    w.session_id,
    w.exec_context_id,
    w.wait_type,
    w.wait_duration_ms AS WaitDuration_MS,
    w.blocking_session_id,
    LEFT(w.resource_description, 250) AS ResourceDescription
FROM sys.dm_os_waiting_tasks AS w
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = w.session_id
WHERE s.is_user_process = 1
ORDER BY w.wait_duration_ms DESC;
```

If session 85 has a long `LCK_M_S` wait here too, the blocking hypothesis is strengthened. If the request appears under multiple wait types, investigate at task level rather than summing waits as if they were sequential wall-clock time.

> **Field note:** Parallel worker waits can overlap. Ten tasks each waiting one second do not prove that the user waited ten seconds.

---

## 7. Step 4 — Follow the blocking chain to the source

A blocker may itself be waiting on someone else. Imagine three cars stopped at a red light. Honking at the second car won't help if the first car is the real obstruction.

### SQL Script 04 — Map blocked sessions to their identified blockers

```sql
/*
CASE 010 - SCRIPT 04
PURPOSE: Show a simple live blocking map.
SAFETY: Read-only.
LIMITATION: A one-hop snapshot, not a recursive graph.
*/
SELECT
    r.session_id AS WaitingSession,
    r.blocking_session_id AS BlockingSession,
    r.wait_type,
    r.wait_time AS Wait_MS,
    waiter.program_name AS WaitingApplication,
    blocker.status AS BlockingSessionStatus,
    blocker.open_transaction_count AS BlockerOpenTranCount,
    blocker.program_name AS BlockingApplication
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS waiter
    ON waiter.session_id = r.session_id
LEFT JOIN sys.dm_exec_sessions AS blocker
    ON blocker.session_id = r.blocking_session_id
WHERE r.blocking_session_id > 0
ORDER BY r.wait_time DESC;
```

Suppose requests 85, 86, and 90 are blocked by session 91, while session 91 does not appear as a currently executing request. That absence matters: **the head blocker may be sleeping and therefore absent from `sys.dm_exec_requests`**.

This is a common reason a DBA misses a blocking incident by checking only active requests.

### Example blocking chain

```text
Session 91 (sleeping, open transaction)
       |
       +--> Session 85 (Order Status: LCK_M_S)
       +--> Session 86 (Order Search: LCK_M_S)
       +--> Session 90 (Shipping API: LCK_M_U)
```

This is a *hypothesis*, not yet proof that session 91 has abandoned its transaction. The next scripts inspect the session, transaction, and locks.

---

## 8. Step 5 — Inspect the suspected sleeping head blocker

### SQL Script 05 — Examine session 91 without touching it

```sql
/*
CASE 010 - SCRIPT 05
PURPOSE:
  Inspect the suspected head blocking session, even if sleeping.
SAFETY: Read-only.
ACTION: Change @BlockerSessionId to the confirmed session ID.
*/
DECLARE @BlockerSessionId smallint = 91;

SELECT
    s.session_id,
    s.status,
    s.login_name,
    s.host_name,
    s.program_name,
    s.open_transaction_count,
    s.last_request_start_time,
    s.last_request_end_time,
    r.command AS ActiveCommand,
    r.wait_type AS ActiveWait,
    r.blocking_session_id AS IsBlockedBy
FROM sys.dm_exec_sessions AS s
LEFT JOIN sys.dm_exec_requests AS r
    ON r.session_id = s.session_id
WHERE s.session_id = @BlockerSessionId;
```

### Example result

| Session | Status | Application | Open transactions | Last request ended |
|---:|---|---|---:|---|
| 91 | sleeping | OrderProcessingService | 1 | 14:12:04 |

The session is no longer running a statement but still has an open transaction. That is consistent with a familiar application problem: begin a transaction, update an order, encounter an exception, and leave the connection without a proper commit or rollback.

**But pause before acting.** An open transaction is not, by itself, conclusive proof that this session owns the lock blocking our order. Inspect the transaction and held locks. Also verify the business purpose with the application owner.

### SQL Script 06 — Inspect transaction age and state

```sql
/*
CASE 010 - SCRIPT 06
PURPOSE: Find active transaction(s) associated with the blocker.
SAFETY: Read-only.
NOTE: Transaction timestamps use SQL Server's reported local time.
*/
DECLARE @BlockerSessionId smallint = 91;

SELECT
    st.session_id,
    at.transaction_id,
    at.name AS TransactionName,
    at.transaction_begin_time,
    DATEDIFF(SECOND, at.transaction_begin_time,
             SYSDATETIME()) AS AgeSeconds,
    at.transaction_type,
    at.transaction_state
FROM sys.dm_tran_session_transactions AS st
JOIN sys.dm_tran_active_transactions AS at
    ON at.transaction_id = st.transaction_id
WHERE st.session_id = @BlockerSessionId
ORDER BY at.transaction_begin_time;
```

If the transaction began minutes before the incident and has not completed, examine what the application was doing. A long transaction is not always wrong—some business processes are legitimately long—but holding a lock that blocks customer traffic for 20 seconds demands attention.

### SQL Script 07 — Inspect locks held by the suspected blocker

```sql
/*
CASE 010 - SCRIPT 07
PURPOSE: Review lock requests held/awaited by a specific session.
SAFETY: Read-only.
NOTE: The resource ID is not a friendly row identifier by itself.
*/
DECLARE @BlockerSessionId smallint = 91;

SELECT TOP (50)
    request_session_id AS SessionID,
    resource_database_id AS DatabaseID,
    resource_type,
    request_mode AS LockMode,
    request_status AS LockStatus,
    resource_associated_entity_id AS AssociatedEntityID,
    request_owner_type,
    request_owner_id
FROM sys.dm_tran_locks
WHERE request_session_id = @BlockerSessionId
ORDER BY resource_type, request_status;
```

**Interpretation:** Granted locks on the same database resources that waiting requests need support the blocking explanation. However, key/page lock resource mapping can be intricate; correlate with `wait_resource` or Extended Events rather than assuming a numeric resource ID is a table or row ID.

### SQL Script 08 — Inspect the most recent submitted batch

```sql
/*
CASE 010 - SCRIPT 08
PURPOSE: Get the most recent input submitted by the blocker.
SAFETY: Read-only.
IMPORTANT: The last submitted batch might not be the statement
           that originally acquired the held lock.
*/
DECLARE @BlockerSessionId int = 91;

SELECT
    session_id,
    event_type,
    LEFT(event_info, 4000) AS RecentInput
FROM sys.dm_exec_input_buffer(@BlockerSessionId, NULL);
```

If the output displays an `UPDATE dbo.Orders ...` batch, that is a useful lead. But it may display only the most recent request; it is not a complete transaction history. Use application tracing, transaction logs available through approved tooling, or a previously configured lightweight Extended Events capture when necessary.

---
## 9. The likely root cause — but don't skip the other possibilities

Our example now has a coherent story:

1. A simple order-status query has almost no CPU usage.
2. It is waiting on `LCK_M_S`.
3. It identifies session 91 as the blocker.
4. Session 91 is sleeping but has an open transaction.
5. Its transaction has been open since the start of the incident.
6. Lock evidence and the application trace show the same order-processing workflow.

**Working diagnosis:** A service updated an order but failed to finish the transaction after an exception. The `UPDATE` held an incompatible lock, so the read had to wait. This diagnosis is applicable when the workload and isolation mode actually use locking reads; row-versioned reads may behave differently.

But suppose Script 02 had shown `blocking_session_id = 0`. What then? A reliable troubleshooting book must teach the DBA what to do if the first hypothesis is wrong.

---

## 10. Alternative branch A — CPU is low, but workers are queued

A low overall CPU percentage does not guarantee that an individual query is getting scheduled immediately. Worker exhaustion, scheduler pressure, and CPU constraints on a VM or database service tier can be relevant.

### SQL Script 09 — Inspect runnable tasks on SQL Server / Azure VM / MI

```sql
/*
CASE 010 - SCRIPT 09
PURPOSE: Snapshot SQL Server scheduler queues.
SAFETY: Read-only.
PLATFORMS: Traditional SQL Server, Azure VM, Managed Instance
           where visibility is permitted.
WARNING: A single instantaneous reading is not a trend.
*/
SELECT
    scheduler_id,
    cpu_id,
    status,
    runnable_tasks_count,
    current_tasks_count,
    active_workers_count,
    work_queue_count
FROM sys.dm_os_schedulers
WHERE status = N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC, scheduler_id;
```

### How to interpret

- A recurring queue of **runnable tasks** can point to CPU scheduling pressure even when a one-minute CPU average looks modest.
- **`THREADPOOL`** waits can indicate worker pressure, sometimes caused by a large number of blocked sessions retaining workers.
- Compare several snapshots, CPU metrics, worker usage, and the affected workload. Do not scale up because a single scheduler temporarily showed one runnable task.

**Possible correction:** Resolve the blocking or runaway concurrency first. Then examine connection-pool settings, workload limits, and appropriate compute capacity.

---

## 11. Alternative branch B — A tiny query is waiting for memory

Some queries appear tiny in SQL text yet produce a costly sort, join, or aggregation after expansion through views, functions, or parameter-sensitive plans. They may wait for workspace memory.

### SQL Script 10 — Investigate memory-grant requests

```sql
/*
CASE 010 - SCRIPT 10
PURPOSE:
  Identify requests with memory grants and those still waiting.
SAFETY: Read-only.
NOTE: This is query execution workspace memory, not a full
      measurement of the SQL Server buffer pool.
*/
SELECT TOP (30)
    session_id,
    request_id,
    requested_memory_kb,
    granted_memory_kb,
    used_memory_kb,
    grant_time,
    wait_time_ms,
    queue_id,
    wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY
    CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
    requested_memory_kb DESC;
```

### Read the result

If `grant_time` is `NULL` and `wait_time_ms` is increasing, the query may be waiting for a memory grant. Correlate that observation with `RESOURCE_SEMAPHORE` waits and other concurrent memory-consuming queries.

**Possible correction:** Reduce unnecessary memory demand by fixing large sorts, incorrect cardinality estimates, parameter-sensitive plans, and excessive concurrent requests. Add memory or capacity only when the data justifies it.

---

## 12. Alternative branch C — The query is waiting for storage

Imagine a query requiring a page that isn't currently in memory. SQL Server must bring it from storage. CPU can be almost idle while that read completes.

### SQL Script 11 — Database-file I/O latency snapshot

```sql
/*
CASE 010 - SCRIPT 11
PURPOSE:
  Review cumulative read/write latency per database file.
SAFETY: Read-only.
PLATFORMS: SQL Server / Azure VM / MI / Azure SQL Database,
           subject to service-specific DMV visibility.
IMPORTANT: Cumulative averages are not current-incident latency.
           For incident proof, capture twice and compare deltas.
*/
SELECT
    DB_NAME() AS DatabaseName,
    df.name AS LogicalFileName,
    df.type_desc,
    vfs.num_of_reads,
    vfs.num_of_writes,
    CAST(
      1.0 * vfs.io_stall_read_ms /
      NULLIF(vfs.num_of_reads, 0)
      AS decimal(18,2)
    ) AS AvgReadLatency_MS,
    CAST(
      1.0 * vfs.io_stall_write_ms /
      NULLIF(vfs.num_of_writes, 0)
      AS decimal(18,2)
    ) AS AvgWriteLatency_MS
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL) AS vfs
JOIN sys.database_files AS df
    ON df.file_id = vfs.file_id
ORDER BY AvgReadLatency_MS DESC;
```

**How to interpret:** Check whether the request has `PAGEIOLATCH_%` or `WRITELOG` waits, whether the query is performing unexpected reads, and whether the file/storage latency increased during the incident. These totals are cumulative: a high lifetime average is not proof that storage is slow right now.

**Possible correction:** Improve the access path, reduce unnecessary I/O, fix storage throttling/latency, or reduce log pressure. Do not create a new index simply because you saw one I/O wait.

---

## 13. Alternative branch D — The server has rows, but the client isn't consuming them

The application may fetch rows one at a time and perform expensive processing before asking for the next row. SQL Server could then wait for the client to accept more results.

### SQL Script 12 — Identify active network-consumption waits

```sql
/*
CASE 010 - SCRIPT 12
PURPOSE:
  Identify currently active user requests waiting on client consumption.
SAFETY: Read-only.
*/
SELECT
    r.session_id,
    s.program_name,
    r.status,
    r.wait_type,
    r.wait_time AS CurrentWait_MS,
    r.total_elapsed_time AS Elapsed_MS,
    r.cpu_time AS CPU_MS,
    r.row_count AS RowsReturnedSoFar
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
WHERE r.wait_type = N'ASYNC_NETWORK_IO'
ORDER BY r.wait_time DESC;
```

**How to interpret:** This wait can indicate delayed result consumption. It does not prove a network link is faulty. Ask the application team to measure time spent reading the result stream, processing each row, serializing JSON, and sending the response to the user.

**Possible correction:** Return only necessary columns and rows, improve streaming/batching, reduce N+1 processing, or repair actual network and client bottlenecks.

**Don't confuse server-side SQL completion with end-to-end application latency.** A server query may run quickly while the application spends another 15 seconds transforming its response.

---

## 14. Step 6 — Use Query Store to see whether this happens repeatedly

A live DMV snapshot is useful during the incident, but it disappears when the request finishes. Query Store may provide a historical picture of query runtime and wait categories if it was enabled and capturing the workload.

### SQL Script 13 — Query Store wait categories for the slow statement

```sql
/*
CASE 010 - SCRIPT 13
PURPOSE:
  Identify captured wait categories for a known Query Store query ID.
SAFETY: Read-only.
RUN IN: The affected database.
IMPORTANT:
  - Replace @QueryId.
  - Query Store wait-stat capture must be enabled.
  - Values are aggregated and are NOT individual-request waits.
*/
DECLARE @QueryId bigint = 1832;

SELECT TOP (20)
    p.query_id,
    ws.wait_category_desc,
    SUM(ws.total_query_wait_time_ms) AS TotalWait_MS
FROM sys.query_store_wait_stats AS ws
JOIN sys.query_store_plan AS p
    ON p.plan_id = ws.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = ws.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND i.end_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY p.query_id, ws.wait_category_desc
ORDER BY TotalWait_MS DESC;
```

### How to read it

If **Lock** dominates the query's captured wait categories during the relevant period, compare that period against the application timeouts and the live blocking evidence. If I/O, memory, CPU, or network-related categories dominate, follow the corresponding branch.

Query Store wait categories are grouped information. They do not identify a particular head blocking session or prove the entire application p95 latency.

### SQL Script 14 — Query Store runtime trend for the same query

```sql
/*
CASE 010 - SCRIPT 14
PURPOSE:
  Compare average query duration and CPU by capture interval.
SAFETY: Read-only.
NOTE: Duration/CPU in Query Store are reported in microseconds.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    i.start_time AS IntervalStartUTC,
    SUM(rs.count_executions) AS Executions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)
    ) AS AvgDuration_MS,
    CAST(
        SUM(rs.avg_cpu_time * rs.count_executions) /
        NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18,2)
    ) AS AvgCPU_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.end_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY i.start_time
ORDER BY i.start_time DESC;
```

**Interpretation:** If average duration jumps while average CPU per execution remains stable, waiting is a plausible factor. Compare like-for-like parameters, workload volume, plans and Query Store wait categories. Average SQL duration here is **not** the application's p95.

---

## 15. Azure SQL Database: check the resource limits before blaming an idle server

On Azure SQL Database, the service-tier limits matter more than an on-premises host CPU reading. A database may hit worker, data I/O, or log-write constraints while a larger host has spare capacity.

### SQL Script 15 — Azure SQL Database only

```sql
/*
CASE 010 - SCRIPT 15
PURPOSE:
  Review recent Azure SQL Database resource consumption.
SAFETY: Read-only.
NOT FOR: Azure SQL Managed Instance.
DETAIL: Approximately 15-second rows, roughly 1 hour retained.
*/
SELECT TOP (40)
    end_time AS IntervalEndUTC,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

If `max_worker_percent` stays close to 100% around the incident, investigate worker pressure and blocked or overly concurrent work. If CPU is low but log-write percentage is saturated, examine the write workload. This is not necessarily the same kind of issue as the sample lock blocker.

**Managed Instance:** Use the MI-specific `sys.server_resource_stats` in the appropriate context plus Azure Monitor. Do not run the Azure SQL Database-only resource view as if all managed cloud products expose identical telemetry.

**Hybrid deployments:** Compare SQL execution duration with application gateway time, network round-trip, connection-acquisition time, and client processing. The delay may happen outside the database.

---

## 16. Decision table — what should the DBA do next?

| Confirmed evidence | First practical step | Lasting correction direction |
|---|---|---|
| `LCK_M_%`, positive blocker ID | Identify head blocker and transaction | Shorter transactions, correct app commit/rollback |
| Sleeping blocker, open transaction, matching locks | Contact owner; establish business state | Fix error paths, connection lifecycle, transaction scope |
| `RESOURCE_SEMAPHORE` and memory-grant queue | Examine grants and heavy concurrent queries | Query/estimate tuning; capacity if justified |
| `THREADPOOL` and queued work | Investigate worker consumption and blocked requests | Reduce concurrency, solve blocking, optimize workload |
| `PAGEIOLATCH_%` and slow file reads | Check physical I/O and access plan | Improve read path or storage configuration |
| `WRITELOG` and log throughput pressure | Check log-write metrics and transaction rate | Reduce unnecessary writes, improve log throughput |
| `ASYNC_NETWORK_IO` | Trace client fetching and payload size | Fix result transfer/consumption or network if proven |
| Query healthy but API slow | Trace application request stages | Fix connection pool, external dependency, serialization |

A single suspicious wait is insufficient. We need corroborating evidence that explains the customer-visible delay.

---

## 17. Step 7 — Safe mitigation for the example blocking incident

Our case's best-supported explanation is a transaction in the `OrderProcessingService` holding an incompatible lock. So what should we do right now?

### Response sequence under incident control

1. **Record evidence:** Affected query, wait type, blocked sessions, head blocker, transaction age, application identity, and business impact.
2. **Confirm ownership:** Ask the responsible application team what order-processing operation is in progress and whether it is safe to finish or abort.
3. **Prefer owner-controlled completion:** Correctly **COMMIT** or **ROLLBACK** the transaction in the session where it is running, if its business state is understood.
4. **Escalate if necessary:** If the application cannot recover, discuss approved session termination with the incident commander. Consider transaction rollback time and high-availability consequences.
5. **Monitor recovery:** Watch blocked-request count and application p95 while checking transaction correctness.

### Do not run these reflexively

```sql
/*
DANGEROUS EXAMPLES — DO NOT EXECUTE AS A TROUBLESHOOTING SHORTCUT.

KILL 91;             -- May initiate a lengthy rollback.
DBCC FREEPROCCACHE;  -- Invalidates plan cache; may trigger compile storm.
DBCC DROPCLEANBUFFERS; -- Removes clean data pages from cache.

These are NOT generic performance remedies.
*/
```

**Why the caution?** The wrong session could be executing a legitimate financial transaction, a rollback might take longer than the original wait, and clearing caches can make unrelated applications slower.

### What success looks like

When the approved transaction completes or rolls back, the blocked SELECT should be able to proceed. The server didn't suddenly become faster at using CPU. The requested lock became available.

---

## 18. Step 8 — Permanent fix: make application transactions reliable

Suppose the code did something like this:

```text
Begin transaction
Update order status
Call external payment or notification service
Exception occurs
Connection returns without a reliable rollback
```

The underlying design problem is that a database transaction remains open while the application waits on an external dependency or fails to clean up after an error.

A more robust design should generally:

- Keep a transaction's scope as short as business correctness allows.
- Avoid holding database locks while waiting for HTTP, email, or payment APIs.
- Handle errors and cancellations with explicit rollback behavior.
- Use reliable application transaction disposal/cleanup and appropriate timeouts.
- Use idempotent or outbox-based patterns when coordinating external services, instead of pretending external calls are part of a simple SQL transaction.
- Test the **failure path**, not only the successful checkout path.

### SQL Script 16 — Defensive transaction pattern (code-review illustration)

```sql
/*
CASE 010 - SCRIPT 16
PURPOSE:
  Illustrate a short transaction with reliable error handling.
STATUS: COMMENTED-OUT DESIGN EXAMPLE — DO NOT RUN IN PRODUCTION.
ASSUMES dbo.Orders(OrderID, OrderStatus) exists.

In production, replace with reviewed stored-procedure/application code.
*/

/*
SET XACT_ABORT ON;
DECLARE @OrderID bigint = 105728;
DECLARE @NewStatus nvarchar(30) = N'Processed';

BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE dbo.Orders
       SET OrderStatus = @NewStatus
     WHERE OrderID = @OrderID;

    -- Keep expensive external calls OUTSIDE this transaction.
    -- Verify affected row count and business invariants here.

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
*/
```

**Instructor note:** `SET XACT_ABORT ON` and TRY/CATCH improve error handling, but they are not substitutes for correct application connection management. Validate retry semantics, row-count expectations, isolation level, and concurrent updates before deployment. Never “fix” lock waiting by scattering `NOLOCK` hints over financial queries; dirty reads can produce wrong results.

---

## 19. Step 9 — Verify under incident-like conditions

A query returning quickly once after the incident is not enough. We must establish that the *same business request* now meets its objectives when tested at comparable concurrency.

### SQL Script 17 — Confirm whether blocking remains

```sql
/*
CASE 010 - SCRIPT 17
PURPOSE:
  Count currently blocked user requests in this scope.
SAFETY: Read-only.
NOTE: Use alongside application p95 and Query Store metrics.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    COUNT(*) AS BlockedUserRequests,
    MAX(r.wait_time) AS LongestCurrentWait_MS
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
WHERE s.is_user_process = 1
  AND r.blocking_session_id > 0;
```

### Example before-and-after validation

| Metric | Before | After approved transaction correction |
|---|---:|---:|
| Order Status API p95 | 19.1 sec | 32 ms |
| Tiny SQL statement elapsed | 18.6 sec | 9 ms |
| SQL request CPU | 3 ms | 3 ms |
| Concurrent blocked requests | 28 | 0 |
| Application timeout rate | 11% | 0.1% |
| Returned order status | Correct | Still correct |

These are **illustrative**, not results measured on a SQL Server instance.

Note the CPU value: it barely changes. That's exactly the point of this case. We didn't accelerate the CPU calculation; we removed the reason the query was waiting.

### Final production acceptance criteria

- The incident's **specific wait** is no longer occurring abnormally.
- Blocking counts and wait duration return to a comparable healthy level.
- API p95/p99, timeout rate, and business transaction outcomes recover.
- The application remains correct under concurrent reads and writes.
- The corrective change has a rollback plan and owner.
- Observability is sufficient to detect the same failure in the future.

---

## 20. Hands-on lab — reproduce a tiny blocked query safely

**Nonproduction only.** Use a disposable test database. The scripts below intentionally create a blocking scenario. Do not run them on a live business table, and do not leave the Session A transaction open after the exercise.

If your database uses read-committed snapshot isolation, the lab deliberately uses `READCOMMITTEDLOCK` on the reader to demonstrate traditional locking behavior. Production reads under row-versioning isolation may behave differently.

### LAB A — Prepare a tiny table in a disposable test database

```sql
/* LAB 010-A — NONPRODUCTION ONLY */
CREATE TABLE dbo.Case010OrderLab
(
    OrderID int NOT NULL PRIMARY KEY,
    OrderStatus varchar(20) NOT NULL
);

INSERT INTO dbo.Case010OrderLab (OrderID, OrderStatus)
VALUES (105728, 'Pending');
```

### LAB B — In SSMS Session A, start a transaction and leave it open

```sql
/* LAB 010-B — SESSION A — NONPRODUCTION ONLY */
BEGIN TRANSACTION;

UPDATE dbo.Case010OrderLab
SET OrderStatus = 'Processing'
WHERE OrderID = 105728;

-- Intentionally DO NOT COMMIT YET.
-- Keep this SSMS window open only for the brief lab.
-- ROLLBACK TRANSACTION;  -- Run this when instructed below.
```

### LAB C — In a separate SSMS Session B, run the tiny SELECT

```sql
/* LAB 010-C — SESSION B — NONPRODUCTION ONLY */
SELECT OrderStatus
FROM dbo.Case010OrderLab WITH (READCOMMITTEDLOCK)
WHERE OrderID = 105728;
```

The SELECT waits because Session A holds a conflicting lock. Leave Session B waiting briefly and move to a third connection.

### LAB D — In SSMS Session C, inspect the wait

```sql
/* LAB 010-D — SESSION C — NONPRODUCTION ONLY */
SELECT
    session_id,
    blocking_session_id,
    wait_type,
    wait_time AS CurrentWait_MS,
    cpu_time AS CPU_MS,
    total_elapsed_time AS Elapsed_MS
FROM sys.dm_exec_requests
WHERE blocking_session_id > 0;
```

Notice the difference between elapsed and CPU. **Now return to Session A and run `ROLLBACK TRANSACTION;`.** Session B should then proceed. Cleanup after all sessions finish:

```sql
/* LAB 010-E — CLEANUP — NONPRODUCTION ONLY */
DROP TABLE dbo.Case010OrderLab;
```

**What this teaches:** The SELECT itself did not become computationally expensive. It was delayed by an incompatible lock. One session's transaction behavior affected another session's response time.

**Lab safety:** Use unique disposable objects. Do not repeat the blocking lab in production, and be aware that actual locking behavior can vary by isolation level and service configuration.

---

## 21. The one-page emergency DBA quick-fix card

### CASE 010 — Tiny query, huge duration, low CPU

**START:** Get the application request ID, database, time window, and the exact SQL/parameter values.

**RUN:** Script 02 (`sys.dm_exec_requests`). Find `wait_type`, `blocking_session_id`, request CPU, and elapsed.

**IF A POSITIVE BLOCKER APPEARS:** Run Scripts 04–08. Identify the head blocker, verify its transaction and locks, contact the owner. **Never terminate a mystery session.**

**IF NO BLOCKER APPEARS:** Use Script 03 and follow the evidence: workers (09), memory grants (10), storage (11), client consumption (12), Query Store (13–14), Azure DB capacity (15).

**FIX:** Use approved, reversible containment first. Then correct the transaction/application/resource problem that evidence supports.

**VERIFY:** Use Script 17 plus server-side and end-to-end application p95, timeouts, correctness, and concurrency.

### Three questions to ask before incident closure

1. Can we explain exactly **where the missing seconds went**?
2. Does the proposed fix prevent the failure **without changing the correct business result**?
3. Do we have monitoring to catch it before the next customer calls?

---

## 22. Senior DBA field notes — lessons learned the hard way

**Field note 1 — Idle CPU can be a clue, not comfort.** An almost-idle server may host many waiting requests. User-perceived latency doesn't require CPU saturation.

**Field note 2 — Blocking chains often have one root.** Fix the head blocker, not 25 individual blocked queries.

**Field note 3 — Sleeping is not harmless.** A sleeping SQL session can still own an open transaction and hold locks.

**Field note 4 — The last query isn't always the guilty query.** The most recent submitted batch might not be the statement that acquired the lock minutes earlier.

**Field note 5 — A wait type is a starting point.** Validate it against transactions, locks, resources, Query Store, and application traces.

**Field note 6 — Cloud monitoring has its own scope.** On-premise host metrics and Azure SQL Database service-tier metrics are not interchangeable.

**Field note 7 — Correctness outranks the benchmark.** Faster incorrect order statuses, dirty reads, lost updates, or incomplete payments are not performance victories.

**Field note 8 — Never use `NOLOCK` as a universal blocking cure.** Investigate row versioning, transaction boundaries, indexing, and intended isolation semantics instead.

---

## 23. Practice questions for the reader

**Question 1.** A request has elapsed 25 seconds, used only 4 ms of CPU, and currently shows `LCK_M_S` blocked by session 92. What should you inspect before changing an index?

*Expected reasoning:* Identify session 92, check its active/sleeping status, open transaction, lock ownership, and responsible application workflow.

**Question 2.** Server CPU is 10%; the request has `ASYNC_NETWORK_IO`. Does this prove a network hardware problem?

*Answer:* No. Investigate whether the application reads, processes, or serializes rows too slowly, as well as actual network metrics.

**Question 3.** What does `blocking_session_id = -5` mean?

*Answer:* It is not a normal user SPID. It indicates that a latch owner could not be determined/tracked in that context; it does not independently prove a performance incident.

**Question 4.** Why is Query Store not enough to identify the exact sleeping blocker?

*Answer:* Query Store summarizes query-level runtime and wait categories. Use live/session and transaction evidence to establish the blocking chain and owner.

**Question 5.** After the block clears, CPU time is still 3 ms but elapsed time falls from 18,600 ms to 9 ms. Was the query fixed?

*Answer:* The immediate waiting problem appears resolved. Confirm business correctness and stability under the same application concurrency; then fix the application transaction lifecycle to prevent recurrence.

---

## 24. Closing lesson — SQL Server wasn't slow; SQL Server was waiting

For our Order Status query, the investigation led from a simple symptom to a specific, evidence-supported cause: a sleeping session kept a transaction open, held an incompatible lock, and delayed another query that needed almost no CPU.

The permanent resolution is not “add two CPUs” or “rebuild every index.” It is to correct the transaction lifecycle and verify that failure paths clean up properly.

> **The golden rule of Case 010:** Before making a slow query *run faster*, prove whether it is actually *running*.

### Final six-step flow

**Confirm the symptom → Inspect active requests → Identify the wait → Trace the owner or resource → Correct the proven cause → Verify business latency and correctness.**

---

### Editorial note

This is a training manuscript with illustrative schema names, data, plans, and performance measurements. Scripts that depend on permissions, isolation level, environment topology, or product-specific capabilities must be reviewed and tested in the target environment. The chapter intentionally omits a separate bibliography section, matching the established format of the book.


---

## Part II — CPU, Compilation and Parallelism

<a id="case-011"></a>
### Case 011 — SQL Server CPU Stays Near 100 Percent

**Observed symptom:** Sustained high CPU.  
**Primary starting evidence:** Identify top CPU query hashes and plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Sustained high CPU”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Rank active and historical statements by CPU, logical reads, executions and plan changes; check OS versus SQL process CPU.
3. **Isolate root cause.** Determine whether high CPU is attributable to query execution, compilation, external services or virtualization.
4. **Mitigate safely.** Pause an approved runaway batch or throttle identified hot requests rather than restart the SQL service. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Reduce repeated scans, improve predicates/joins, update targeted statistics or address plan regression. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare sustained CPU, total worker time, throughput and p95 response under comparable load. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.
---
# Case 011 — SQL Server CPU Stays Near 100 Percent


---

## The case at a glance

**Observed symptom:** SQL Server CPU remains between 95% and 100% for a sustained period, while users report timeouts and slow requests.  
**First evidence:** OS/VM versus SQL-process CPU, active request CPU, cached-query statistics, Query Store runtime history, scheduler runnable queues, application p95 latency.  
**DBA mission:** Prove who is using CPU, why demand has increased, whether SQL Server has reached its CPU capacity, and whether optimizing the workload or increasing capacity is the correct remedy.

> **Golden rule:** High CPU is evidence of pressure, not a root-cause diagnosis. Find the workload and the mechanism before changing the server.

### Our six-stage investigation

1. **Confirm and scope** — When did CPU rise, who is affected, and what changed?
2. **Collect evidence** — Compare SQL-process CPU, host CPU, current workers, historical queries, and Query Store intervals.
3. **Isolate the cause** — Determine whether it is expensive execution, excessive frequency, compile storms, changed plans, or non-SQL/virtualization contention.
4. **Mitigate safely** — Contain a proven runaway workload under authorization; preserve evidence; avoid uncontrolled restart/cache clearing.
5. **Correct permanently** — Remove the measured source of work: inefficient predicates, repeated scans, excess calls, stale estimates, plan regression, or resource misconfiguration.
6. **Verify and close** — Repeat at comparable workload; measure CPU, throughput, query worker time, logical reads, application p95, and regression risk.

---

## 1. The 9:07 AM phone call: “SQL Server is stuck at 100%!”

Picture a busy Monday morning. A retail company's order-processing platform has just entered its daily rush. The application team has deployed no known changes overnight. Orders are arriving, the customer-care dashboard is live, and the first coffee of the day is still warm.

At 9:07 AM, the on-call engineer calls:

> **Support:** “Every screen is crawling. CPU is 99%. Can you restart SQL Server?”
>
> **DBA:** “We can discuss recovery options—but first tell me when it started and which process owns that CPU.”
>
> **Support:** “The graph went vertical at 8:56 AM. Web traffic is up, but not enough to explain this.”

That's a much better starting point than restarting the instance. A restart may temporarily clear a bad cached plan, but it also clears useful evidence and can trigger a burst of compilations and cold reads when traffic returns.

Suppose this is our *fictional* incident:

| Indicator | Normal morning | During incident |
|---|---:|---:|
| Host CPU | 35–50% | 98% |
| SQL Server process CPU | 30–45% | 94–97% |
| Orders completed/minute | 1,150 | 730 |
| Order API p95 latency | 250 ms | 9.6 sec |
| Application timeouts | 0.1% | 11.8% |
| Deployments in past hour | None reported | Needs confirmation |

The most interesting row may be the throughput: **CPU is nearly doubled, but fewer orders finish.** The server is busy; the business is not getting more useful work done.

Our job is to discover which SQL statements consume the CPU and what made them expensive.

### Instructor's field note

A healthy busy server may use 80–90% CPU for a predictable batch and still meet every service-level objective. The *incident* is sustained CPU pressure **plus** degraded throughput or latency, not a magical threshold by itself.

---

## 2. Basic discussion: where SQL Server CPU time goes

Think of a warehouse. Workers can spend time moving orders efficiently, or they can spend hours walking through every aisle to find one item. Adding workers to the second situation may make the aisles more crowded; correcting the picking route may solve the problem.

SQL Server's optimizer chooses an execution plan that determines how a query locates, joins, sorts, and aggregates rows. CPU is used when the engine performs that work. Common causes of abnormal CPU consumption include:

- **Too many logical reads:** repeated table/index scans or poor access patterns.
- **Too many executions:** a cheap query executed hundreds of thousands of times.
- **Expensive operators:** sorts, hashes, repeated nested loops, scalar calculations, and row-by-row processing.
- **Plan regression:** a newly compiled plan processes far more rows than a previous plan.
- **Compile/recompile storms:** SQL Server spends significant time optimizing SQL instead of reusing viable plans.
- **Parallelism/concurrency pressure:** many workers compete for CPU, sometimes aggravated by an inefficient plan.
- **External CPU pressure:** antivirus, monitoring agents, other processes, or hypervisor contention may affect performance even when SQL queries aren't the primary CPU consumer.

**CPU time versus elapsed time:** CPU time measures worker processing effort, while elapsed time includes waiting. With parallel plans, cumulative worker CPU can exceed wall-clock elapsed time. A single long-running request can use a great deal of CPU—but a high-frequency 5 ms query can be the largest CPU consumer across the instance.

### Important units

| Source | Relevant columns | Interpretation |
|---|---|---|
| `sys.dm_exec_requests` | `cpu_time`, `total_elapsed_time` | Milliseconds for the active request |
| `sys.dm_exec_query_stats` | `total_worker_time`, `total_elapsed_time` | Microseconds accumulated by completed executions in cached plans |
| `sys.query_store_runtime_stats` | `avg_cpu_time`, `avg_duration` | Microseconds averaged within Query Store intervals |
| `sys.dm_os_schedulers` | `runnable_tasks_count` | Point-in-time tasks queued to obtain CPU time |
| Azure SQL `sys.dm_db_resource_stats` | `avg_cpu_percent` | Percentage of the database service objective's CPU limit, not host-wide CPU |

**Never compare these values without converting units and understanding their scope.**

---

## 3. Before you begin: permissions and production safety

Our diagnostic queries are deliberately **read-only** unless clearly labeled otherwise. Read-only doesn't always mean zero impact: scanning a large DMV, requesting an XML plan, or repeating a heavy business query during an outage still consumes resources. Run a small number of targeted samples.

- SQL Server 2022/2025 server-level performance DMVs commonly require `VIEW SERVER PERFORMANCE STATE` (or an appropriately privileged principal).
- SQL Server 2019 and earlier and Azure SQL Managed Instance often use `VIEW SERVER STATE` for the same DMVs.
- Azure SQL Database exposes **database-scoped visibility**, with permissions that depend on the service objective and roles. It is not a full host-wide view.
- Query Store views may require `VIEW DATABASE PERFORMANCE STATE` on newer SQL Server versions; Azure permissions depend on configuration.
- OS process attribution needs Windows/Linux/VM/host telemetry or Azure monitoring. T-SQL alone does not reliably identify every competing host process.

Use only the code labeled for your platform. In particular, Azure SQL Database is **not** an Azure VM, and `sys.server_resource_stats` is for **Azure SQL Managed Instance**, not Azure SQL Database.

### SQL Script 01 — Confirm the environment and timestamp

```sql
/*
CASE 011 / SCRIPT 01 — ENVIRONMENT CHECK
PURPOSE: Record the target, UTC time, product edition,
         and engine edition before gathering evidence.
SAFETY: READ ONLY. Run on ALL supported platforms.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS CurrentDatabase,
    CONVERT(nvarchar(128), SERVERPROPERTY('ProductVersion')) AS ProductVersion,
    CONVERT(nvarchar(128), SERVERPROPERTY('Edition')) AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**Read the result:** Capture the UTC time in your incident notes. `EngineEdition = 5` denotes Azure SQL Database; `8` denotes Managed Instance. An Azure VM generally reports normal SQL Server engine metadata—use infrastructure records to identify hosting.

**If this fails:** Verify connection/database selection and permissions before continuing. Do not change settings merely to run a monitoring query.

---

## 4. Step 1 — Confirm that SQL Server owns the high CPU

The dashboard says 99%—but 99% of **what**? The Windows server? A container? The SQL process? An Azure SQL service-tier limit? These are different measurements.

On on-premises SQL Server or an Azure VM, inspect OS/VM telemetry at the same moment:

- Overall CPU usage and per-core trends.
- `sqlservr.exe` (Windows) or `sqlservr` (Linux) CPU share versus other processes.
- CPU ready/steal time in the virtualization layer where available.
- The frequency of SQL requests, current concurrency, and business throughput.

**Example:** Host CPU is 99%, but `sqlservr.exe` is at 28% while a backup encryption or security process consumes the majority. Tuning an index will not fix that.

Conversely, if the SQL process accounts for nearly all the pressure, move immediately to expensive requests and cached or historical query evidence.

### SQL Script 02 — See active requests using CPU *now*

```sql
/*
CASE 011 / SCRIPT 02 — ACTIVE REQUESTS
PURPOSE: See currently executing user requests and their
         CPU time, elapsed time, logical reads and waits.
SAFETY: READ ONLY. Requires suitable DMV permissions.
NOTE: On Azure SQL Database, only permitted database
      sessions are visible; instance-wide visibility varies.
*/
SELECT TOP (25)
    r.session_id,
    DB_NAME(r.database_id) AS DatabaseName,
    s.program_name,
    r.status,
    r.cpu_time AS CPU_MS,
    r.total_elapsed_time AS Elapsed_MS,
    r.logical_reads,
    r.reads AS PhysicalReads,
    r.wait_type,
    r.blocking_session_id,
    r.query_hash,
    LEFT(t.text, 600) AS SQLBatchSample
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON s.session_id = r.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.cpu_time DESC;
```

**What to look for:** Does one live request have very high CPU? Do dozens of sessions from the same `program_name` each consume CPU? Is CPU large while elapsed time is also large? Is the current wait `SOS_SCHEDULER_YIELD`, suggesting that workers are yielding CPU and competing for scheduler time?

**Important limitation:** `cpu_time` here is accumulated during the currently active request. It is not a CPU *percentage*, and a single snapshot cannot calculate what percentage of an entire host is consumed. A fast query that completed just before the snapshot will not appear here.

### Example output (fictional)

| Session | Application | CPU ms | Elapsed ms | Logical reads |
|---:|---|---:|---:|---:|
| 82 | OrderAPI | 42,000 | 49,000 | 2,180,000 |
| 96 | OrderAPI | 36,000 | 43,500 | 1,870,000 |
| 104 | Dashboard | 500 | 7,400 | 9,000 |

Two active OrderAPI requests are doing a very large amount of work. The Dashboard request is slow but has spent relatively little time on CPU; it may be a victim of the general pressure, not the principal cause.

**Next action:** Search for the high-CPU statement or its `query_hash` in cached-plan and Query Store history.

---

## 5. Step 2 — Rank cached SQL statements by total CPU

A useful distinction:

- **A single expensive execution:** one report consumes 30 seconds of CPU.
- **An inexpensive but overused execution:** one lookup consumes 4 ms of CPU, but it runs 200,000 times every 10 minutes.

Both can saturate CPU. We therefore examine **total CPU**, **average CPU**, **execution count**, and **logical reads** together.

### SQL Script 03 — Top cached statements by cumulative CPU

```sql
/*
CASE 011 / SCRIPT 03 — TOP CACHED CPU STATEMENTS
PURPOSE: Find expensive completed statements from the
         currently cached execution plans.
SAFETY: READ ONLY.
UNITS: sys.dm_exec_query_stats worker time is in
       MICROSECONDS; / 1000 converts to milliseconds.
CAUTION: Values are cumulative since plan compilation,
         not necessarily limited to this incident.
*/
SELECT TOP (20)
    qs.query_hash,
    qs.plan_handle,
    qs.execution_count,
    CONVERT(decimal(18,1),
        qs.total_worker_time / 1000.0) AS TotalCPU_MS,
    CONVERT(decimal(18,2),
        qs.total_worker_time / 1000.0 /
        NULLIF(qs.execution_count, 0)) AS AvgCPU_MS,
    CONVERT(decimal(18,0),
        qs.total_logical_reads * 1.0 /
        NULLIF(qs.execution_count, 0)) AS AvgLogicalReads,
    qs.creation_time,
    qs.last_execution_time,
    LEFT(st.text, 800) AS SQLBatchSample
FROM sys.dm_exec_query_stats AS qs
OUTER APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
ORDER BY qs.total_worker_time DESC;
```

### How to read the output

Suppose one statement shows:

| Executions | Total CPU ms | Avg CPU ms | Avg logical reads |
|---:|---:|---:|---:|
| 180,000 | 720,000 | 4 | 1,900 |

It looks cheap at **4 ms per execution**. But repeated 180,000 times, it has consumed **720 seconds of accumulated worker CPU**. Several CPU cores could be busy servicing this call pattern.

Another query might have only 6 executions but average 20,000 ms of CPU each. That is a different optimization problem.

**Caveat:** Plan-cache numbers reset when plans are removed or after an engine restart. Plans still executing may not yet have updated the finished-execution statistics. Use Query Store to correlate time windows instead of assuming a cache ranking proves what happened at 9 AM.

### SQL Script 04 — Group cached statements by query hash

```sql
/*
CASE 011 / SCRIPT 04 — GROUP BY QUERY HASH
PURPOSE: Group matching query shapes that may have
         several cached plans or compilation contexts.
SAFETY: READ ONLY.
NOTE: Query hashes are investigation aids, not globally
      unique business identifiers. Inspect SQL text too.
*/
SELECT TOP (20)
    qs.query_hash,
    SUM(qs.execution_count) AS TotalExecutions,
    CONVERT(decimal(18,1),
        SUM(qs.total_worker_time) / 1000.0) AS TotalCPU_MS,
    CONVERT(decimal(18,2),
        SUM(qs.total_worker_time) / 1000.0 /
        NULLIF(SUM(qs.execution_count), 0)) AS AvgCPU_MS,
    CONVERT(decimal(18,0),
        SUM(qs.total_logical_reads) * 1.0 /
        NULLIF(SUM(qs.execution_count), 0)) AS AvgLogicalReads,
    COUNT(*) AS CachedStatementEntries
FROM sys.dm_exec_query_stats AS qs
GROUP BY qs.query_hash
ORDER BY SUM(qs.total_worker_time) DESC;
```

**Why we use both scripts:** Script 03 shows individual cached plan/statement entries. Script 04 provides a broad view across multiple entries for a query shape. Similar hashes can occur in different database contexts; confirm text and database before proposing a fix.

---

## 6. Step 3 — Prove *when* the CPU-consuming query became expensive

The cache says a query used 720 seconds of CPU. Did that happen today or last week? Query Store is better suited to this question because it captures query plans and runtime data in time intervals.

Query Store may be disabled, capture selectively, or be in read-only state. If so, use existing monitoring traces, safe live sampling, and application telemetry rather than interpreting missing rows as proof that nothing ran.

### SQL Script 05 — Check Query Store status

```sql
/*
CASE 011 / SCRIPT 05 — QUERY STORE HEALTH
PURPOSE: Confirm that Query Store was enabled and
         collecting relevant performance evidence.
SAFETY: READ ONLY. Run inside the affected database.
*/
SELECT
    actual_state_desc,
    desired_state_desc,
    readonly_reason,
    query_capture_mode_desc,
    current_storage_size_mb,
    max_storage_size_mb,
    interval_length_minutes
FROM sys.database_query_store_options;
```

**Interpretation:** `READ_WRITE` means Query Store is able to capture, subject to its settings. `READ_ONLY` can preserve older history but not necessarily the current incident. Capture policies can exclude infrequent statements.

### SQL Script 06 — Top Query Store CPU plans in the last four hours

```sql
/*
CASE 011 / SCRIPT 06 — CPU BY QUERY STORE PLAN
PURPOSE: Rank captured queries/plans by total CPU
         in recent Query Store runtime intervals.
SAFETY: READ ONLY. Run in the affected database.
UNITS: avg_cpu_time is MICROSECONDS.
NOTE: Interval overlap and capture policies mean this
      is approximate time-window attribution, not a
      second-by-second CPU process meter.
*/
SELECT TOP (20)
    q.query_id,
    q.query_hash,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CONVERT(decimal(18,1),
        SUM(rs.avg_cpu_time * rs.count_executions)
        / 1000.0) AS TotalCPU_MS,
    CONVERT(decimal(18,2),
        SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)
        / 1000.0) AS AvgCPU_MS,
    CONVERT(decimal(18,0),
        SUM(rs.avg_logical_io_reads * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)) AS AvgReads,
    LEFT(CONVERT(nvarchar(4000), qt.query_sql_text), 400)
        AS SQLSample
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
JOIN sys.query_store_plan AS p
    ON p.query_id = q.query_id
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -4, SYSUTCDATETIME())
GROUP BY
    q.query_id,
    q.query_hash,
    p.plan_id,
    CONVERT(nvarchar(4000), qt.query_sql_text)
ORDER BY TotalCPU_MS DESC;
```

**Teaching note:** The current Query Store interval can have several in-memory and persisted rows; summing rows by plan and interval is intentional. Interval metrics are averages multiplied by execution counts, so these are estimates of cumulative CPU in captured executions, not CPU percentages. Because an interval can straddle the four-hour boundary, narrow-window comparisons require care.

### Example finding

At 8:55 AM, query 1845 changed from plan 710 to plan 742:

| Plan | Executions (sample window) | Average CPU | Average reads |
|---:|---:|---:|---:|
| 710 | 6,200 | 15 ms | 460 |
| 742 | 5,900 | 125 ms | 48,900 |

Now we have a concrete lead: CPU per execution and logical reads jumped on the new plan at roughly the incident start. But perhaps the workload began using different parameter values; a plan change alone is not proof of cause.

---

## 7. Step 4 — Compare plan behavior before and after the spike

### SQL Script 07 — Query Store plan timeline for one query

```sql
/*
CASE 011 / SCRIPT 07 — PLAN-BY-INTERVAL COMPARISON
PURPOSE: See when a known query_id's plans changed
         in CPU cost, duration, reads and frequency.
SAFETY: READ ONLY. Replace @QueryId.
*/
DECLARE @QueryId bigint = 1845;

SELECT
    i.start_time AS IntervalStartUTC,
    p.plan_id,
    p.is_forced_plan,
    SUM(rs.count_executions) AS Executions,
    CONVERT(decimal(18,2),
        SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)
        / 1000.0) AS AvgCPU_MS,
    CONVERT(decimal(18,2),
        SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)
        / 1000.0) AS AvgDuration_MS,
    CONVERT(decimal(18,0),
        SUM(rs.avg_logical_io_reads * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)) AS AvgReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -24, SYSUTCDATETIME())
GROUP BY i.start_time, p.plan_id, p.is_forced_plan
ORDER BY i.start_time, p.plan_id;
```

**How a DBA uses it:** Compare execution counts, CPU/execution, reads/execution, and duration **within comparable intervals**. A rise in aggregate CPU can come from more executions, more CPU per execution, or both. Look for the exact mechanism.

**Plan inspection:** Query Store's stored plan is a compiled plan. For actual-versus-estimated row counts, capture an *actual execution plan* in a representative, appropriately sized test environment. Look for excessive scans, high-cost joins, sorts/hashes, poor cardinality estimates, memory spills, missing predicates, and implicit conversions. Never force a plan solely because its plan ID was previously associated with lower averages.

### SQL Script 08 — Show Query Store plan XML for review

```sql
/*
CASE 011 / SCRIPT 08 — RETRIEVE STORED PLAN XML
PURPOSE: Open the Query Store *compiled* plan in SSMS.
SAFETY: READ ONLY.
CAUTION: Avoid retrieving many large XML plans during
         an incident. Query Store plan XML is not an
         actual-execution plan with real row counts.
*/
DECLARE @PlanId bigint = 742;

SELECT
    plan_id,
    query_id,
    is_forced_plan,
    TRY_CONVERT(xml, query_plan) AS CompiledPlanXML
FROM sys.query_store_plan
WHERE plan_id = @PlanId;
```

---

## 8. Step 5 — Is this CPU pressure, excessive compiling, or something else?

Imagine that no single expensive plan dominates, but compilation traffic has tripled. A new application release could be sending thousands of unique literal SQL statements instead of parameterized queries. That causes repeated optimization work and more entries in the plan cache.

Alternatively, the hypervisor may be oversubscribed, or another host process may be taking CPU away from SQL Server. We should test competing explanations.

### SQL Script 09 — Check runnable scheduler queues

```sql
/*
CASE 011 / SCRIPT 09 — CPU SCHEDULER QUEUES
PURPOSE: Find workers waiting to run on CPU schedulers.
SAFETY: READ ONLY.
APPLIES: SQL Server on-premises and Azure VMs;
         Managed Instance where DMV access permits.
CAUTION: Snapshot data; repeat a few times if needed.
         Not a portable host CPU-percent calculation.
*/
SELECT
    scheduler_id,
    cpu_id,
    status,
    runnable_tasks_count,
    current_tasks_count,
    active_workers_count,
    work_queue_count,
    pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status = N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC, scheduler_id;
```

**Interpretation:** Persistent nonzero runnable queues across visible online schedulers, combined with high SQL-process CPU and rising latency, support CPU pressure. A single snapshot with `runnable_tasks_count = 2` is not sufficient proof of saturation. The `work_queue_count` is about workers awaiting assignment; it is not interchangeable with runnable tasks waiting for CPU.

### SQL Script 10 — Sample compilation and request rates

```sql
/*
CASE 011 / SCRIPT 10 — COMPILATION RATE SAMPLE
PURPOSE: Calculate 10-second rates from cumulative
         SQL Server performance counters.
SAFETY: READ ONLY, but waits 10 seconds intentionally.
APPLIES: SQL Server on-premises / Azure VM;
         Managed Instance only if counters are exposed.
NOTE: Counter names ending /sec are cumulative in
      this DMV; subtract samples to compute actual rates.
*/
DECLARE @Start datetime2(3) = SYSUTCDATETIME();
DECLARE @Sample TABLE
(
    CounterName nvarchar(128) PRIMARY KEY,
    FirstValue bigint NOT NULL
);

INSERT INTO @Sample (CounterName, FirstValue)
SELECT counter_name, MAX(cntr_value)
FROM sys.dm_os_performance_counters
WHERE object_name LIKE N'%:SQL Statistics%'
  AND counter_name IN
  (
      N'Batch Requests/sec',
      N'SQL Compilations/sec',
      N'SQL Re-Compilations/sec'
  )
GROUP BY counter_name;

WAITFOR DELAY '00:00:10';

SELECT
    p.counter_name,
    CONVERT(decimal(18,2),
        (MAX(p.cntr_value) - s.FirstValue) * 1.0 /
        NULLIF(DATEDIFF(MILLISECOND, @Start,
            SYSUTCDATETIME()) / 1000.0, 0)) AS PerSecond
FROM sys.dm_os_performance_counters AS p
JOIN @Sample AS s
    ON s.CounterName = p.counter_name
WHERE p.object_name LIKE N'%:SQL Statistics%'
GROUP BY p.counter_name, s.FirstValue
ORDER BY p.counter_name;
```

**Interpretation:** Compare the rate of SQL compilations and recompilations with batch requests during both healthy and incident periods. A high ratio can suggest excessive dynamic or frequently recompiled statements, but compilation counters are not themselves a CPU profiler. Review actual query workloads and plans before changing parameterization behavior.

**Operational nuance:** This example assumes one relevant SQL Statistics counter set. If your environment exposes multiple similarly named sets or the counter resets during sampling, review the raw output and adapt the grouping. Do not run rapid, repeated samples during a critical incident without a reason.

### SQL Script 11 — Check current waits, not just CPU

```sql
/*
CASE 011 / SCRIPT 11 — ACTIVE TASK WAITS
PURPOSE: Check whether the apparently slow workload
         is actually blocked or waiting on I/O/memory.
SAFETY: READ ONLY; appropriate permissions required.
*/
SELECT TOP (30)
    wt.session_id,
    wt.wait_type,
    wt.wait_duration_ms,
    wt.blocking_session_id,
    wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

If the main symptom is waiting on `LCK_M_%`, `PAGEIOLATCH_%`, or `RESOURCE_SEMAPHORE`, the high CPU may be only one part of the problem. Do not assume that fixing the biggest wait will fix CPU or vice versa. `SOS_SCHEDULER_YIELD` can be associated with CPU-intensive queries, but it must be interpreted alongside utilization, logical reads, runnable queues, and workload context.

---

## 9. Query Store wait categories: the missing context

Query Store can capture wait categories associated with completed query plans. CPU-related wait evidence helps show a query is competing to run, while lock or I/O waits suggest a different limiting resource.

### SQL Script 12 — Query Store waits for an identified query

```sql
/*
CASE 011 / SCRIPT 12 — QUERY STORE WAIT CATEGORIES
PURPOSE: Review captured waits for a known query_id.
SAFETY: READ ONLY.
REQUIRES: Query Store wait-stat capture enabled.
NOTE: Categories represent sampled/aggregated waits,
      not the entire execution timeline of one request.
*/
DECLARE @QueryId bigint = 1845;

SELECT TOP (20)
    p.plan_id,
    w.wait_category_desc,
    SUM(w.total_query_wait_time_ms) AS TotalWait_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_wait_stats AS w
    ON w.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = w.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND w.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -4, SYSUTCDATETIME())
GROUP BY p.plan_id, w.wait_category_desc
ORDER BY TotalWait_MS DESC;
```

**Example interpretation:** If plan 742 shows considerable `CPU` wait-category time *and* elevated average CPU per execution, it may be competing for scheduler time while doing expensive work. If it instead shows long `Lock` waits, resolve blocking separately. Neither category alone authorizes an index change or a restart.

---

## 10. Step 6 — Check indexes, predicates and statistics before proposing a fix

For our story, a newly deployed reporting query is scanning a large `SalesOrders` table every time the OrderAPI asks for a single day of transactions.

Suppose the code looks like this:

### SQL Script 13 — A CPU-heavy date filter (demonstration only)

```sql
/*
CASE 011 / SCRIPT 13 — POOR FILTER DESIGN
ILLUSTRATIVE SCHEMA: dbo.SalesOrders
  (OrderID, OrderDate, CustomerID, OrderAmount)
PURPOSE: Show a predicate that can cause a large scan.
SAFETY: READ-ONLY SELECT; may be expensive on large data.
RUN ONLY IN REPRESENTATIVE STAGING.
*/
DECLARE @DayText char(10) = '2026-11-15';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrdersForDay
FROM dbo.SalesOrders
WHERE CONVERT(char(10), OrderDate, 120) = @DayText;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Why this might be expensive:** SQL Server is asked to transform the indexed date column into a character string as part of the predicate. Many such expressions prevent efficient range seeking. The optimizer may scan a large index or table and use CPU evaluating the predicate. Some conversions are specially optimized, so verify the *actual plan* and measurements rather than assuming every conversion guarantees a scan.

### SQL Script 14 — A typed half-open date range

```sql
/*
CASE 011 / SCRIPT 14 — CANDIDATE QUERY FIX
PURPOSE: Preserve date semantics without converting
         the indexed OrderDate column in the WHERE clause.
SAFETY: READ-ONLY SELECT; staging test first.
IMPORTANT: Align boundaries with the column's stored
           time zone and data type.
*/
DECLARE @DayStart datetime2(3) = '2026-11-15T00:00:00.000';
DECLARE @DayEndExclusive datetime2(3) = '2026-11-16T00:00:00.000';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrdersForDay
FROM dbo.SalesOrders
WHERE OrderDate >= @DayStart
  AND OrderDate < @DayEndExclusive;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Instructor discussion:** This is a candidate fix only if `OrderDate` filtering is actually involved in the CPU-heavy workload. It may reduce the number of pages scanned. If most of the table falls in the date range, a scan may still be sensible. Verify matching result counts, proper UTC/local boundaries, IO, CPU, elapsed time, and an actual execution plan.

### SQL Script 15 — Inspect statistics freshness for a known table

```sql
/*
CASE 011 / SCRIPT 15 — STATISTICS PROPERTIES
PURPOSE: Look for old estimates or significant changes
         in data distribution before updating statistics.
SAFETY: READ ONLY. Run in the affected database.
*/
SELECT
    st.name AS StatisticsName,
    p.last_updated,
    p.rows,
    p.rows_sampled,
    p.modification_counter,
    st.auto_created,
    st.user_created
FROM sys.stats AS st
OUTER APPLY sys.dm_db_stats_properties(
    st.object_id, st.stats_id) AS p
WHERE st.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY p.modification_counter DESC;
```

`modification_counter` concerns changes to the leading statistics column (with special cases for memory-optimized tables). It is not a generic counter for every column of every row. An older `last_updated` date does not automatically mean statistics are wrong; inspect cardinality errors and actual data distribution first.

### SQL Script 16 — Candidate index change (disabled)

```sql
/*
CASE 011 / SCRIPT 16 — OPTIONAL INDEX DESIGN
PURPOSE: Show one possible supporting index for a
         selective OrderDate aggregation.
STATUS: DISABLED DDL — NOT SAFE TO APPLY BLINDLY.
BEFORE USE:
  - Review current indexes and execution plans.
  - Measure read/query gains in staging.
  - Estimate write amplification and storage cost.
  - Obtain change approval and plan rollback.
*/

/*
CREATE INDEX IX_SalesOrders_OrderDate_Example
ON dbo.SalesOrders (OrderDate)
INCLUDE (OrderAmount);
*/

/*
-- Example rollback only if this index was created:
DROP INDEX IX_SalesOrders_OrderDate_Example
ON dbo.SalesOrders;
*/
```

**Don't treat an index as free:** It can reduce SELECT CPU while increasing INSERT/UPDATE/DELETE work, log generation, storage, and maintenance. Test a full representative workload, especially when the business system is write-heavy.

---

## 11. Step 7 — Distinguish costly queries from excessive traffic

Suppose the query's average CPU rises from 15 ms to 125 ms after plan 742 appears. That supports a plan/query inefficiency explanation.

But suppose average CPU stays at 5 ms, while executions rise from 4,000 to 60,000 per minute. That is mainly a **volume** issue. The application could be issuing redundant calls, an endpoint could be misconfigured, or a retry loop could amplify request traffic.

### Root-cause decision table

| Evidence | Likely issue | Next diagnostic | Preferred correction |
|---|---|---|---|
| CPU/execution rises, reads/execution rises | Plan or query regression | Compare plans, parameters, statistics | Fix access path or plan strategy |
| CPU/execution stable, executions surge | Call frequency/traffic | Correlate API logs, retries, Query Store count | Reduce redundant calls; throttle safely |
| Compile rate unusually high | Compilations/recompilations | Inspect dynamic SQL and plan reuse | Correct parameterization/plan reuse |
| SQL-process CPU modest; host CPU very high | Non-SQL process | OS/VM process counters | Repair competing process/service |
| High scheduler queues and SQL CPU | CPU contention | Current queries and system concurrency | Tune or contain hot workload |
| CPU low but requests slow | Waiting not execution | Current waits and blockers | Follow the specific wait path |
| Azure CPU limit reached | Service-tier saturation | Azure metrics and top query CPU | Optimize workload; evaluate scaling |

**Practical rule:** Decide whether the workload is doing **more expensive work per call** or simply **many more calls**. It affects both the correct fix and the way you measure success.

---

## 12. Azure SQL Database and Managed Instance: don't assume host CPU semantics

In Azure SQL Database, `avg_cpu_percent` is a percentage of the database's allowed CPU capacity for its service objective. It is not necessarily the CPU usage of a dedicated virtual machine or of the underlying physical host. Azure metrics distinguish user workload CPU and broader engine activity in some views.

### SQL Script 17 — Azure SQL Database resource utilization

```sql
/*
CASE 011 / SCRIPT 17 — AZURE SQL DATABASE
PURPOSE: Review recent database-level CPU and I/O
         percentages relative to the service limits.
PLATFORM: AZURE SQL DATABASE ONLY.
NOT FOR: Azure SQL Managed Instance.
SAFETY: READ ONLY.
*/
SELECT TOP (60)
    end_time,
    avg_cpu_percent,
    avg_instance_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** If `avg_cpu_percent` repeatedly approaches 100% and the business reports rising p95, investigate the top Query Store CPU consumers first. If CPU is near the limit even after optimization, right-sizing the service objective may be warranted. `sys.dm_db_resource_stats` samples at roughly 15-second intervals and retains a short history (about an hour); use Azure Monitor for longer time horizons.

### SQL Script 18 — Azure SQL Managed Instance resource utilization

```sql
/*
CASE 011 / SCRIPT 18 — AZURE MANAGED INSTANCE
PURPOSE: Review CPU utilization at the managed-instance
         service tier, rather than a SQL Database scope.
PLATFORM: AZURE SQL MANAGED INSTANCE ONLY.
SAFETY: READ ONLY.
*/
SELECT TOP (60)
    start_time,
    end_time,
    avg_cpu_percent,
    virtual_core_count,
    sku
FROM sys.server_resource_stats
ORDER BY start_time DESC;
```

**Managed Instance note:** `sys.server_resource_stats` is platform-specific and may have version-dependent details. Verify the available columns. SQL Server running inside an Azure VM should instead use OS/VM CPU monitoring combined with SQL Server DMVs and Query Store.

**Hybrid note:** When the app connects from on-premises to Azure or vice versa, network latency can worsen app response time. Network delays alone do not explain SQL CPU staying near 100%; prove the SQL workload consumes the CPU before blaming cross-environment connectivity.

---

## 13. Step 8 — Mitigate safely when production is suffering

Our illustrative incident suggests the OrderAPI began using a costly plan around 8:55 AM. At 9:07 AM, users are timing out. We need a containment plan—but not a panic button.

**First discuss risk with the incident commander:** Which business transactions may be interrupted? Can you pause a specific analytical batch or disable a single feature? What telemetry will confirm that containment worked? How will it be reversed?

| Confirmed finding | Safer *candidate* mitigation | Risks and safeguards |
|---|---|---|
| Noncritical batch dominates CPU | Pause or reschedule its next execution | Obtain owner approval; preserve checkpoints |
| New endpoint produces excessive traffic | Rate-limit only the identified endpoint | Preserve business-critical traffic and retries |
| Confirmed plan regression | Consider temporary Query Store plan forcing | Test representative parameters; monitor forcing status; have unforce procedure |
| Expensive report competing with OLTP | Limit report concurrency or schedule it off-peak | Avoid incorrect or incomplete reports |
| Azure workload exceeds service CPU limits | Consider temporary approved scale-up | Check pricing, tier limits, propagation time |

### Optional Query Store mitigation — intentionally disabled

```sql
/*
CASE 011 / OPTIONAL CHANGE — FORCE A VERIFIED PLAN
WARNING: This changes behavior. DO NOT run unreviewed.
REQUIREMENTS:
 - Correct query and plan IDs, matching database.
 - A known-good prior plan tested for realistic parameters.
 - Production approval, monitoring and rollback plan.

-- Example only; uncomment only after approval:
EXEC sys.sp_query_store_force_plan
     @query_id = 1845,
     @plan_id = 710;

-- Reversal example, when required:
EXEC sys.sp_query_store_unforce_plan
     @query_id = 1845,
     @plan_id = 710;
*/
```

**Plan forcing can fail or prove unsuitable** after data changes; it is not a substitute for a permanent correction. Review forcing status/reasons and performance. Avoid instance-wide `DBCC FREEPROCCACHE`, random MAXDOP changes, unreviewed statistics updates, and SQL service restarts as reflexive remedies. These can create fresh CPU bursts or hide the evidence you need.

---

## 14. Step 9 — Build the permanent fix around measured CPU work

In our scenario, a post-release plan changed from an efficient index access path to a repeated scan. Rewriting the predicate, validating parameter types, updating specifically relevant statistics **when justified**, or implementing a tested index can reduce the actual work per request.

The lasting plan should answer these questions:

1. **Why did CPU rise?** Increased reads/execution, increased executions, heavy compilations, or infrastructure competition?
2. **Which exact change fixes it?** Query rewrite, plan correction, application retry reduction, batch redesign, targeted stats, or a validated index?
3. **What else could regress?** Other parameter values, write throughput, different customer sizes, off-peak reports, or Azure cost?
4. **What is the rollback?** Restore old code, remove an optional index, unforce a plan, or reverse a traffic-policy change.
5. **How will recurrence be detected?** CPU service-tier utilization, Top N query CPU, application p95, timeout rate, and execution frequency.

### A small field story: the “cheap” query that wasn't cheap

At a previous fictional customer, the team insisted a lookup couldn't be a problem because it completed in 5 ms. But it had been added inside a loop that executed once per line item. A page showing 100 orders now triggered thousands of lookups. The query was individually quick; the application was collectively expensive.

A single well-structured query or properly batched request reduced network round trips and repeated SQL work. The lesson wasn't “add more CPU.” It was “stop asking for the same work thousands of times.”

---

## 15. Step 10 — Verify under comparable business load

A common failure in troubleshooting: CPU was 99% at 9 AM, a change was made at 6 PM, CPU fell to 20%, and the case was declared closed. Of course CPU fell—users went home.

A valid comparison requires similar concurrency, request rates, report mix, dataset size, and time-of-day conditions. Compare **service outcome** as well as the engine's workload cost.

### Example verification (fictional numbers)

| Metric | Healthy baseline | During incident | After validated fix |
|---|---:|---:|---:|
| SQL-process CPU | 38% | 96% | 43% |
| Orders completed/minute | 1,150 | 730 | 1,180 |
| Order API p95 | 250 ms | 9.6 sec | 270 ms |
| Query 1845 avg CPU/execution | 15 ms | 125 ms | 17 ms |
| Query 1845 avg logical reads | 460 | 48,900 | 520 |
| Application timeouts | 0.1% | 11.8% | 0.1% |

The table supports an improvement only if the request mix and transaction correctness are comparable and the after-state persists through a meaningful peak window.

### SQL Script 19 — Recheck the Query Store CPU baseline

```sql
/*
CASE 011 / SCRIPT 19 — POST-FIX QUERY VERIFICATION
PURPOSE: Compare execution frequency, average CPU,
         reads and duration for the identified query.
SAFETY: READ ONLY.
Use the same query_id, business period and parameters
as the pre-change review whenever possible.
*/
DECLARE @QueryId bigint = 1845;

SELECT
    i.start_time AS IntervalStartUTC,
    SUM(rs.count_executions) AS Executions,
    CONVERT(decimal(18,2),
        SUM(rs.avg_cpu_time * rs.count_executions) /
        NULLIF(SUM(rs.count_executions),0) / 1000.0)
        AS AvgCPU_MS,
    CONVERT(decimal(18,0),
        SUM(rs.avg_logical_io_reads * rs.count_executions) /
        NULLIF(SUM(rs.count_executions),0))
        AS AvgLogicalReads,
    CONVERT(decimal(18,2),
        SUM(rs.avg_duration * rs.count_executions) /
        NULLIF(SUM(rs.count_executions),0) / 1000.0)
        AS AvgElapsed_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR,-24,SYSUTCDATETIME())
GROUP BY i.start_time
ORDER BY i.start_time;
```

**Remember:** This query aggregates by Query Store interval. It is not an endpoint p95 query, and the database may have multiple plans during an interval. Collect application p95 from application telemetry; correlate the timestamps in UTC.

---

## 16. Practical investigation lab (nonproduction)

**Purpose:** Teach the difference between high CPU per call and high aggregate CPU from repeated calls—without generating dangerous load on production.

**Lab setup:** In a disposable, representative training database, use a small sample of `dbo.SalesOrders` with `OrderDate`, `OrderID`, and `OrderAmount` and an approved test workload. Do not run infinite loops or deliberate CPU burners on shared resources.

### Lab A — Baseline a selective date filter

1. Choose a one-day range with a modest number of rows.
2. Enable `SET STATISTICS IO/TIME` around an approved `SELECT` in staging.
3. Capture logical reads, worker CPU and elapsed time.
4. Save the estimated and actual execution plans where appropriate.

### Lab B — Compare an expression-wrapped predicate

1. Run Script 13 against the same data, then Script 14.
2. Verify the same row counts; check date/time boundaries.
3. Compare logical reads, access method, and CPU.
4. Explain whether the original predicate caused unnecessary work in **your** dataset.

### Lab C — Compare request frequency

1. Use a bounded application load test at a fixed concurrency.
2. Record Query Store executions and avg CPU per execution.
3. Increase requests gradually within a preapproved envelope.
4. Observe throughput versus p95 and scheduler queues.
5. Stop the test if it approaches agreed CPU, latency or error thresholds.

### Lab D — Produce an incident decision record

Document the exact query ID/hash, before/after plans, evidence of the root cause, chosen mitigation, risk owner, change approval, rollback trigger, verification sample window, and final business result.

**Micro-challenge:** If SQL CPU stays at 95% while throughput falls after a release, what evidence separates (a) a new expensive plan from (b) three times as many requests? Answer: compare CPU per execution and reads per execution **alongside** execution frequency and the application request rate over matching time windows.

---

## 17. The one-page DBA emergency quick-fix card

> **CASE 011: SQL Server CPU Stays Near 100%**
>
> **Symptom:** Sustained CPU pressure and degraded business transactions.
>
> **1 — Confirm ownership.** Compare SQL process CPU with host/VM CPU (or Azure SQL tier CPU). Record time and affected services.
>
> **2 — Identify current work.** Use Script 02 for active requests. Check CPU ms, logical reads, query hash and application name.
>
> **3 — Rank historical consumers.** Use Scripts 03–07. Compare CPU per call, total CPU, execution frequency and Query Store plans.
>
> **4 — Rule out alternatives.** Use scheduler, compilation and wait evidence. Check OS processes and virtualization when SQL doesn't own the host CPU.
>
> **5 — Mitigate with approval.** Contain proven runaway batches or calls; consider a tested known-good plan. Do not restart blindly.
>
> **6 — Fix the measured cause.** Tune the expensive plan, reduce unnecessary requests, adjust targeted stats or indexes, or right-size proven capacity limits.
>
> **7 — Verify at comparable load.** Recheck worker CPU, reads, throughput, errors, p95, and write-side regressions.

### Closing checklist

- [ ] Exact incident start and business impact recorded.
- [ ] Host/VM/service-tier CPU distinguished from SQL process CPU.
- [ ] Top query IDs/hashes and statement text confirmed.
- [ ] CPU per execution compared with number of executions.
- [ ] Query Store plans reviewed over before/after windows.
- [ ] Compilation, waiting, other-process and virtualization hypotheses assessed.
- [ ] Change owner, risk, approval and rollback trigger recorded.
- [ ] Query results and critical read/write transactions validated.
- [ ] CPU, p95, throughput, timeouts and query worker time retested under representative concurrency.
- [ ] Monitoring threshold and recurrence-prevention owner assigned.

---

## 18. Senior DBA field notes — five mistakes worth avoiding

**Mistake 1: “CPU is at 100%; add more CPU immediately.”**  
Sometimes necessary, but first prove whether work per request increased or call frequency exploded. Scaling an inefficient query can become an expensive subscription to the same problem.

**Mistake 2: “The longest request must be using the most CPU.”**  
A blocked request can be slow with almost no CPU. Rank CPU consumed, not just elapsed duration.

**Mistake 3: “A scan means SQL Server is broken.”**  
Scans can be the correct plan for broad ranges. The issue is unnecessary work for the actual filter and dataset, not the word *Scan* in an execution plan.

**Mistake 4: “Clear the plan cache; it helped last time.”**  
Instance-wide cache clearing discards valuable plans and can generate fresh compilation CPU. A targeted, reviewed correction is safer and more informative.

**Mistake 5: “CPU dropped after the fix, so we're done.”**  
CPU also drops when traffic drops. Validate matching workload, transaction correctness and the application's service-level metrics.

### Final instructor's takeaway

A SQL Server instance at 100% CPU is not telling you *why* it is busy. It is telling you that you have a limited amount of processing capacity and a workload demanding more work than expected.

The experienced DBA doesn't begin by throwing hardware at the dashboard. They ask:

> **Who consumed the CPU? Did each request become more expensive, or did the number of requests explode? What changed? And how do we prove the correction improved the business outcome?**

That is the difference between making the CPU graph greener and genuinely solving a production problem.

---

**Editorial production note:** These are training examples. Object names, identifiers, date values and measured results are illustrative. Execute read-only diagnostics with appropriate privileges and review their resource cost; test all proposed DDL, plan forcing, capacity adjustments and workload changes in an approved representative environment. This edition intentionally contains **no separate Microsoft Learn references section**.



---

<a id="case-012"></a>
### Case 012 — CPU Spikes Despite Stable Transaction Volume

**Observed symptom:** CPU rises without more requests.  
**Primary starting evidence:** Compare pre/post plans and recompilations.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“CPU rises without more requests”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Overlay CPU timeline with batch volume, compile activity, Query Store plan IDs and recent changes.
3. **Isolate root cause.** Check CPU per request: if volume is flat but per-query cost rises, locate the regressed query or expensive compile.
4. **Mitigate safely.** Use a documented good plan as a temporary mitigation only if it is safe for representative parameters. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct the regression in SQL, statistics or application calls; remove forced plans after validation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify CPU per request and execution counts return to historical patterns without increased waits. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-013"></a>
### Case 013 — Unexpected Table Scans Consume Excessive CPU

**Observed symptom:** High reads and processor use.  
**Primary starting evidence:** Rank queries by CPU and logical reads.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“High reads and processor use”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect top logical-read queries and actual plans for large scans or expensive residual filters.
3. **Isolate root cause.** Confirm whether scans are necessary for the result cardinality or caused by missing selectivity and poor estimates.
4. **Mitigate safely.** Reduce a nonessential batch/report scan frequency during peak time if possible. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite predicates, reduce projected columns and add measured selective indexes rather than following every missing-index hint. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare CPU, reads, plan choice and insert/update overhead before accepting the index. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-014"></a>
### Case 014 — Ad Hoc SQL Floods the Plan Cache

**Observed symptom:** Many single-use plans.  
**Primary starting evidence:** Inspect plan-cache distribution and compilation rates.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Many single-use plans”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect plan-cache single-use distribution, compile/sec and ad hoc query patterns on the supported platform.
3. **Isolate root cause.** Determine whether literal-generated statements are bloating cache or whether plan reuse would cause parameter sensitivity.
4. **Mitigate safely.** Disable a poorly behaved application query generator path temporarily if it is overwhelming service. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use sp_executesql/typed parameters, safe ORM parameterization and carefully assess optimize-for-ad-hoc-workloads where available. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Monitor compilation CPU, cache size, execution correctness and parameter-skew regressions after change. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-015"></a>
### Case 015 — Excessive Parallelism Increases CPU and Waits

**Observed symptom:** High CPU under parallel query load.  
**Primary starting evidence:** Inspect plans, DOP, CX waits and throughput.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“High CPU under parallel query load”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect expensive parallel plans, per-query DOP, CPU/elapsed ratio, CX waits and thread usage.
3. **Isolate root cause.** Test query-level DOP changes and plan rewrites under concurrent workloads; distinguish useful parallelism from coordination cost.
4. **Mitigate safely.** Throttle one offending report or reduce its parallelism with an approved query-scoped control if clearly beneficial. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Fix expensive operators, and tune MAXDOP/cost threshold only after capacity and workload-wide testing. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure total throughput, p95 latency, runnable queues and CPU with the same concurrency. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-016"></a>
### Case 016 — Scalar Functions Make a Query CPU Bound

**Observed symptom:** Slow row-by-row function calls.  
**Primary starting evidence:** Examine actual plan and UDF inlining eligibility.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Slow row-by-row function calls”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Identify scalar UDF operators/calls and inspect whether the function is eligible for inlining in the current version.
3. **Isolate root cause.** Compare plan shape and CPU with function logic expressed as set-based joins/apply or inline TVFs in test.
4. **Mitigate safely.** Reduce the call frequency or scope of the affected report temporarily. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite row-by-row scalar logic into set-based expressions, preserving null and error semantics. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm matching results and improved CPU, reads and p95 runtime under realistic row counts. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-017"></a>
### Case 017 — Statistics Maintenance Triggers New CPU Regressions

**Observed symptom:** CPU rises after statistics update.  
**Primary starting evidence:** Compare estimated rows and Query Store plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“CPU rises after statistics update”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Locate statistics update jobs and compare Query Store plans, estimates and row distributions before/after maintenance.
3. **Isolate root cause.** Check whether sampled statistics changed plan shape for skewed columns; test targeted fullscan only where justified.
4. **Mitigate safely.** Temporarily force a proven earlier plan when safe and time-boxed. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Adjust statistics objects, sampling, incremental maintenance or plan strategy based on distribution and workload. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate multiple parameter shapes and post-maintenance execution stability in a replay test. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-018"></a>
### Case 018 — Frequent Recompiles Saturate CPU

**Observed symptom:** High compile CPU and low throughput.  
**Primary starting evidence:** Capture recompilation reasons and schema changes.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“High compile CPU and low throughput”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Collect compilation and recompilation counters, recompile reasons and schema-change events.
3. **Isolate root cause.** Identify OPTION(RECOMPILE), temp-table schema churn, volatile stats or repeated metadata invalidation.
4. **Mitigate safely.** Throttle the worst compile-heavy call path if the incident is active. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct avoidable recompilation triggers and stabilize statement form; retain recompilation where it is measurably beneficial. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm reduced compilations per second and CPU without introducing bad reusable plans. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-019"></a>
### Case 019 — High Concurrency Causes Spinlock Contention

**Observed symptom:** CPU pressure without clear top query.  
**Primary starting evidence:** Investigate spinlock stats and scheduler symptoms.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“CPU pressure without clear top query”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture short-interval CPU, scheduler health and supported spinlock statistics without resetting counters.
3. **Isolate root cause.** Identify a specific spinlock class and correlate with concurrent operations, builds and known vendor guidance.
4. **Mitigate safely.** Limit the confirmed high-concurrency operation while preserving service where feasible. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Apply a supported patch/design correction for the proven contention class; avoid undocumented trace flags. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare contention rates and throughput under load; escalate with diagnostic package if unresolved. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-020"></a>
### Case 020 — Virtual Machine CPU Contention Slows SQL Server

**Observed symptom:** High host or guest scheduling delay.  
**Primary starting evidence:** Compare SQL CPU, guest and hypervisor metrics.  
**Applies to:** `VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“High host or guest scheduling delay”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check guest vCPU utilization, VM size, Azure Monitor CPU metrics and host contention indicators where exposed.
3. **Isolate root cause.** Compare SQL runnable tasks with guest scheduling and VM-level limits; distinguish SQL CPU saturation from host contention.
4. **Mitigate safely.** Scale to a suitable VM size during an approved window if evidence supports an infrastructure limit. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Right-size vCPUs, adjust workload placement and optimize costly SQL statements. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm reduced scheduling delay, stable CPU headroom and unchanged service costs within target. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part III — Execution Plans, Indexes and Statistics

<a id="case-021"></a>
### Case 021 — A Query Scans Millions of Rows Instead of Seeking

**Observed symptom:** Unexpected large scan.  
**Primary starting evidence:** Actual plan, seek predicates and row estimates.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Unexpected large scan”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture actual plan with actual rows, scans, seek predicates and residual predicate costs.
3. **Isolate root cause.** Determine whether a scan is actually cheaper for large result sets and whether the filter is SARGable.
4. **Mitigate safely.** Temporarily constrain nonessential scans during peak load. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite predicates and add/select an appropriate index after validating row selectivity and write impact. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check logical reads, CPU and consistency for both selective and broad filter values. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-022"></a>
### Case 022 — Key Lookups Dominate an Execution Plan

**Observed symptom:** Thousands of repeated lookups.  
**Primary starting evidence:** Actual plan, lookup count and read totals.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Thousands of repeated lookups”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Read actual plan lookup count, row estimates, bookmark lookup cost and projected columns.
3. **Isolate root cause.** Compare query shape with INCLUDE-column coverage and test index width/write costs.
4. **Mitigate safely.** Limit repeated polling or projected columns while the hot query is repaired. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Create a selective covering index or rewrite to obtain fewer rows before lookup. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify total reads and latency improve without excessive write latency or storage increase. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-023"></a>
### Case 023 — Implicit Conversion Prevents Index Usage

**Observed symptom:** Plan warning and slow predicate.  
**Primary starting evidence:** Check data types and CONVERT_IMPLICIT warning.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Plan warning and slow predicate”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Find CONVERT_IMPLICIT warnings, actual parameter metadata and column data types.
3. **Isolate root cause.** Test both comparison directions to identify conversion of an indexed column rather than the parameter.
4. **Mitigate safely.** Fix incorrect application parameter typing in the smallest affected service path first. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Align application/SQL types and collations; use explicit conversions on parameters, not indexed columns. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm index seek eligibility, unchanged comparison semantics and reduced logical reads. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-024"></a>
### Case 024 — Outdated Statistics Produce Bad Row Estimates

**Observed symptom:** Estimated rows differ greatly.  
**Primary starting evidence:** Inspect statistics freshness and distributions.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Estimated rows differ greatly”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check actual-vs-estimated cardinality and statistics last update, sample percentage and histogram steps.
3. **Isolate root cause.** Determine whether skew, ascending keys or stale modifications are the true estimate problem.
4. **Mitigate safely.** Update specific statistics with an appropriate sample in a controlled window if evidence warrants. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Refine statistics design or query shape and schedule maintenance tuned to data volatility. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify estimates, plan selection and parameter-specific performance after the update. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-025"></a>
### Case 025 — Parameter-Sensitive Plans Cause Unstable Runtime

**Observed symptom:** Procedure alternates fast and slow.  
**Primary starting evidence:** Compare parameter values, variants and plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Procedure alternates fast and slow”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture executions for small and large parameter values, plan variants and runtime distributions.
3. **Isolate root cause.** Identify plan sensitivity versus blocking or data growth; check PSP eligibility under version and compat level.
4. **Mitigate safely.** Use a targeted Query Store hint/known-good plan only if it works for all impacted parameter classes. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Enable or tune supported PSP behavior, rewrite query, or separate materially different access patterns. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Run parameter matrix tests and validate both tail latency and plan stability. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-026"></a>
### Case 026 — Cardinality Estimation Gets a Skewed Join Wrong

**Observed symptom:** Wrong join and underestimated rows.  
**Primary starting evidence:** Compare actual versus estimated rows.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Wrong join and underestimated rows”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare estimated/actual rows at the problem join and examine skew and multi-column correlations.
3. **Isolate root cause.** Test updated multi-column statistics, key order or alternative join strategies in a test copy.
4. **Mitigate safely.** Apply a short-lived query-specific plan mitigation if an existing safe plan is available. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Refactor filters/joins or improve statistics to address the proven cardinality mistake. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify cost for small and large data distributions and ensure join output correctness. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-027"></a>
### Case 027 — A Missing Covering Index Causes Excessive Reads

**Observed symptom:** Read-heavy frequent query.  
**Primary starting evidence:** Inspect reads, seeks, lookups and index inventory.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Read-heavy frequent query”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Rank frequency and logical reads, inspect lookup operators and current index overlap.
3. **Isolate root cause.** Test a single narrow INCLUDE-index candidate versus query rewrite and compare write impact.
4. **Mitigate safely.** Reduce unnecessary projected columns and query frequency as an immediate workaround. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Deploy only the tested index with documented storage and maintenance cost. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm improved read latency plus acceptable insert/update throughput and index size. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-028"></a>
### Case 028 — Too Many Indexes Make Inserts and Updates Slow

**Observed symptom:** Write latency climbs after adding indexes.  
**Primary starting evidence:** Inspect write workload and index usage.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Write latency climbs after adding indexes”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure write latency, index count, index usage and transaction log volume before/after new index additions.
3. **Isolate root cause.** Find overlapping indexes and confirm whether each is needed by rare critical reads or constraints.
4. **Mitigate safely.** Stop automatic creation of additional indexes while validating workload evidence. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Consolidate redundant nonunique indexes through reviewed changes; never remove constraint-backed indexes casually. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Monitor INSERT/UPDATE p95, log bytes and query regressions after each drop. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-029"></a>
### Case 029 — The Optimizer Refuses to Use a Filtered Index

**Observed symptom:** Filtered index remains unused.  
**Primary starting evidence:** Compare filter definition and parameter semantics.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Filtered index remains unused”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect filtered index predicate, actual query predicate, ANSI settings and parameterization semantics.
3. **Isolate root cause.** Reproduce with known literals and typed parameters to find why the optimizer cannot prove filter eligibility.
4. **Mitigate safely.** Avoid forcing the filtered index unless test cases demonstrate correct coverage and stable plans. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Adjust query predicate/index filter and statistics; consider a general-purpose index for unstable parameter ranges. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check plan use, result correctness for rows inside/outside filter and performance across parameter values. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-030"></a>
### Case 030 — Columnstore Analytics Runs Slower Than Expected

**Observed symptom:** Analytical scan or aggregate lag.  
**Primary starting evidence:** Inspect rowgroup health and batch-mode plans.  
**Applies to:** `SQL,VM,DB,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Analytical scan or aggregate lag”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect actual plans for batch mode, columnstore rowgroup sizes, deleted row percentage and segment elimination.
3. **Isolate root cause.** Check whether small batches, many delta rowgroups or selective OLTP-like access defeat columnstore advantages.
4. **Mitigate safely.** Reschedule massive loads or queries that compete during peak OLTP activity. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Optimize loading/rowgroup maintenance and query design; test rowstore alternatives for highly selective operations. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Benchmark aggregate throughput, CPU and load cost across realistic columnstore volumes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part IV — Blocking, Deadlocks and Concurrency

<a id="case-031"></a>
### Case 031 — A Blocking Chain Freezes an Entire Application

**Observed symptom:** Many sessions wait on one blocker.  
**Primary starting evidence:** Find head blocker and open transaction.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Many sessions wait on one blocker”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Find head blocker from blocking_session_id chains and correlate with its open transaction and SQL text.
3. **Isolate root cause.** Trace the head blocker's application workflow, lock duration, isolation level and missing access path.
4. **Mitigate safely.** Coordinate application-level commit/rollback; terminate only with owner approval and rollback-impact assessment. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Shorten transactions, improve lookup indexes and move noncritical work outside locks. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure blocking duration, deadlocks, transaction rate and application p95 under concurrency. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-032"></a>
### Case 032 — Deadlock Victim Error 1205 Interrupts Transactions

**Observed symptom:** Intermittent transaction failures.  
**Primary starting evidence:** Collect deadlock graph via Extended Events.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Intermittent transaction failures”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture xml_deadlock_report from system_health where available or a configured Extended Events session.
3. **Isolate root cause.** Read victim/process/resource edges; find statement order, isolation and index access mismatch.
4. **Mitigate safely.** Retry known transient deadlock victims with bounded backoff and idempotency safeguards. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Standardize table access order, shorten transactions and add appropriate selective indexes. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify deadlock count drops across a concurrency stress test, not just a single run. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Safety:** Do not terminate a session or roll back a business transaction without understanding open work, impact, and recovery time.

<a id="case-033"></a>
### Case 033 — An Idle Session Holds Locks for Minutes

**Observed symptom:** Blocking with sleeping blocker.  
**Primary starting evidence:** Check open transaction and client connection.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Blocking with sleeping blocker”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Join sleeping sessions to transaction DMVs and check open_transaction_count and held locks.
3. **Isolate root cause.** Identify owning service and transaction start; ensure the connection is not part of a legitimate long transaction.
4. **Mitigate safely.** Contact application owner to close transaction; consider KILL only when approved and rollback cost is understood. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use explicit try/catch rollback and transaction scope boundaries in application code. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Ensure no old sleeping transaction persists and blocking duration stays below threshold. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Safety:** Do not terminate a session or roll back a business transaction without understanding open work, impact, and recovery time.

<a id="case-034"></a>
### Case 034 — Lock Escalation Causes Sudden Blocking

**Observed symptom:** Broad blocking during batch updates.  
**Primary starting evidence:** Inspect lock escalation events and batch size.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Broad blocking during batch updates”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture lock escalation events, affected table, row counts and update/delete batch size.
3. **Isolate root cause.** Test whether a large scan creates thousands of locks and whether an index would localize writes.
4. **Mitigate safely.** Split an authorized bulk operation into smaller committed chunks if business semantics permit. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Optimize filtering/access path and batch design; avoid globally disabling escalation as first response. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure lock counts, blocking duration, log volume and batch completion time. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Safety:** Do not terminate a session or roll back a business transaction without understanding open work, impact, and recovery time.

<a id="case-035"></a>
### Case 035 — Readers Block Writers or Writers Block Readers

**Observed symptom:** Reports and updates interfere.  
**Primary starting evidence:** Check isolation, RCSI and lock waits.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Reports and updates interfere”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure shared/exclusive lock waits and check READ_COMMITTED_SNAPSHOT and transaction isolation settings.
3. **Isolate root cause.** Establish whether row versioning fits the application's consistency requirements and tempdb/version-store capacity.
4. **Mitigate safely.** Schedule report queries away from critical writes if that is the least disruptive containment. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Consider RCSI after compatibility review, or shorten writer transactions and narrow read scans. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Test data-consistency semantics, version storage and read/write p95 under stress. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-036"></a>
### Case 036 — Serializable Transactions Create a Hotspot

**Observed symptom:** Throughput falls under SERIALIZABLE.  
**Primary starting evidence:** Inspect key-range locks and plan access paths.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Throughput falls under SERIALIZABLE”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Collect key-range locks, transaction boundaries, chosen access paths and isolation levels.
3. **Isolate root cause.** Verify which invariant requires SERIALIZABLE and whether a unique index can narrow the protected range.
4. **Mitigate safely.** Reduce scope/duration of serializable work after business sign-off. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use the least restrictive correct isolation or redesign critical section with appropriate constraints. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate race-condition correctness and throughput with overlapping requests. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-037"></a>
### Case 037 — Last-Page Insert Contention Slows High-Volume Inserts

**Observed symptom:** PAGELATCH_EX under insert load.  
**Primary starting evidence:** Inspect latch resource and clustered key pattern.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“PAGELATCH_EX under insert load”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Confirm PAGELATCH_EX on an allocation or last-page insert hotspot rather than storage PAGEIOLATCH.
3. **Isolate root cause.** Examine sequential clustered keys, insert distribution and latch resource pages.
4. **Mitigate safely.** Smooth noncritical insert spikes or use batching while investigating. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Test OPTIMIZE_FOR_SEQUENTIAL_KEY where supported, adjust key design or partition workload hot spots. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare latch wait time, inserts/sec and index fragmentation under expected load. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-038"></a>
### Case 038 — Application Timeouts Leave Transactions Open

**Observed symptom:** Timeout followed by blocking storm.  
**Primary starting evidence:** Correlate cancellations and transaction state.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Timeout followed by blocking storm”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Correlate command timeouts/attention events with open transactions, pool reuse and blocked sessions.
3. **Isolate root cause.** Reproduce an exception pathway and check whether the client leaves a transaction uncommitted.
4. **Mitigate safely.** Recycle only offending application connections under incident direction, avoiding broad service restarts. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Implement robust finally/catch rollback, cancellation handling and connection lifetime discipline. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Inject timeouts in staging and assert all transactions clean up without lingering blockers. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Safety:** Do not terminate a session or roll back a business transaction without understanding open work, impact, and recovery time.

<a id="case-039"></a>
### Case 039 — Snapshot Isolation Causes Version Store Pressure

**Observed symptom:** Version storage grows during long reads.  
**Primary starting evidence:** Inspect active snapshot transactions and version usage.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Version storage grows during long reads”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure version-store usage and oldest active snapshot transactions on the relevant platform.
3. **Isolate root cause.** Find report/transaction that prevents version cleanup; inspect snapshot isolation workload.
4. **Mitigate safely.** Cancel or close the confirmed runaway long snapshot after approval. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Shorten readers, implement pagination, capacity planning and long-running transaction alerts. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify version store trends, tempdb/persistent version-store pressure and query behavior. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-040"></a>
### Case 040 — Hot-Row Updates Still Serialize Under Optimized Locking

**Observed symptom:** Many sessions contend on the same logical row.  
**Primary starting evidence:** Identify hot keys, transaction IDs and blocking graph.  
**Applies to:** `SQL25,DB,MI` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Many sessions contend on the same logical row”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect transaction-ID locks, row keys and long-lived write transactions; confirm optimized locking platform state.
3. **Isolate root cause.** Reproduce contention on a single business key and separate logical serialization from classic lock overhead.
4. **Mitigate safely.** Rate-limit or queue updates to the hot entity where application behavior permits. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Shard logical counters/queues or redesign hot-key update flow; optimized locking cannot remove true same-row conflicts. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure write throughput, blocking and functional consistency under identical key contention. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part V — Memory, Spills and tempdb

<a id="case-041"></a>
### Case 041 — RESOURCE_SEMAPHORE Waits Make Queries Stall

**Observed symptom:** Queries await memory grants.  
**Primary starting evidence:** Inspect sys.dm_exec_query_memory_grants and plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Queries await memory grants”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check waiting queries in sys.dm_exec_query_memory_grants and RESOURCE_SEMAPHORE wait distribution.
3. **Isolate root cause.** Identify huge requested grants, wrong row estimates, concurrency and whether memory is genuinely scarce.
4. **Mitigate safely.** Pause or throttle the proven over-granting report under incident control. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct estimates, split oversized operations or adjust memory grants with measured query-scoped options. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify grant queue length, spill rates, workload throughput and p95 latency without starving other sessions. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-042"></a>
### Case 042 — Sort Spills Flood tempdb

**Observed symptom:** Large sort operations spill to disk.  
**Primary starting evidence:** Actual plan spill warnings and tempdb writes.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Large sort operations spill to disk”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect actual execution plan sort warnings, input rows, grants and tempdb write volume.
3. **Isolate root cause.** Determine whether sort is avoidable with a supporting ordered index or caused by underestimated cardinality.
4. **Mitigate safely.** Limit size or concurrency of the worst sorting report until fixed. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use suitable index order, remove unnecessary ORDER BY/DISTINCT or repair estimates and grant behavior. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm no significant sort spills, acceptable memory grants and stable query elapsed time. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-043"></a>
### Case 043 — Hash Join Spills Cause Sudden Slowdowns

**Observed symptom:** Hash warning and heavy tempdb reads.  
**Primary starting evidence:** Check actual plan spill details and estimates.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Hash warning and heavy tempdb reads”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture actual hash join spill levels/bytes, estimated vs actual rows and memory grants.
3. **Isolate root cause.** Check join keys, duplicate inflation, parameter skew and inaccurate statistics.
4. **Mitigate safely.** Throttle affected batch or temporarily select a known safe plan only after testing. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Repair filtering/statistics, index join inputs or rewrite the join to reduce build-side memory demand. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare spill bytes, logical/physical reads, CPU and output row accuracy. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-044"></a>
### Case 044 — The Operating System Pressures SQL Server Memory

**Observed symptom:** Paging and unstable buffer cache.  
**Primary starting evidence:** Compare SQL memory and OS available memory.  
**Applies to:** `SQL,VM` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Paging and unstable buffer cache”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare OS available memory, paging, SQL max server memory, locked pages and non-SQL process consumption.
3. **Isolate root cause.** Determine whether SQL or external applications/VM sizing create the pressure; inspect cache churn.
4. **Mitigate safely.** Stop a verified nonessential memory consumer or rebalance approved VM resources. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Set max server memory to leave room for OS/other services; add RAM only when justified. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Observe OS free memory, paging, buffer behavior, throughput and stability across peak load. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-045"></a>
### Case 045 — Plan Cache Bloat Wastes SQL Server Memory

**Observed symptom:** Excess single-use cached plans.  
**Primary starting evidence:** Inspect cache store consumption and query patterns.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Excess single-use cached plans”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure cached plan memory and one-use plan distribution; correlate with query generator behavior.
3. **Isolate root cause.** Check whether memory usage actually displaces useful plans or triggers compilation pressure.
4. **Mitigate safely.** Reduce ad hoc workload frequency and stop problematic query generators where feasible. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Parameterize templates and review caching policy where supported; keep query semantics stable. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm plan-cache composition, compile CPU and cache-related waits improve over days. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-046"></a>
### Case 046 — One Query Requests an Enormous Memory Grant

**Observed symptom:** Other queries are starved.  
**Primary starting evidence:** Compare requested, granted and used memory.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Other queries are starved”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture requested/granted/used memory for the top consumer and the actual plan's grant details.
3. **Isolate root cause.** Find bad estimates, wide sort/hash operators or plan sensitivity causing the request.
4. **Mitigate safely.** Limit concurrency for the specific analytic request if it blocks more important work. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite large sorts/joins, improve statistics or apply supported per-query grant constraints after load tests. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare memory-grant efficiency, queue times, spills and throughput across parameter extremes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-047"></a>
### Case 047 — Memory Grant Feedback Does Not Stabilize Performance

**Observed symptom:** Grant sizes oscillate across executions.  
**Primary starting evidence:** Inspect plan feedback state and runtime variation.  
**Applies to:** `SQL,VM,DB,MI` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Grant sizes oscillate across executions”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Collect consecutive executions with actual plan grant feedback state, granted vs max used memory and parameter values.
3. **Isolate root cause.** Identify fluctuating cardinalities, Query Store READ_WRITE status and percentile/persistence eligibility.
4. **Mitigate safely.** Reduce high-impact variant concurrency or separate highly different parameter classes temporarily. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct parameter sensitivity/query shape; only disable feedback for a proven bad query after controlled A/B testing. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure grant distribution and spill/RESOURCE_SEMAPHORE balance across sustained repeated executions. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-048"></a>
### Case 048 — tempdb Allocation Latches Limit Throughput

**Observed symptom:** PAGELATCH waits on tempdb pages.  
**Primary starting evidence:** Correlate tempdb page patterns and file layout.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“PAGELATCH waits on tempdb pages”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Identify PAGELATCH_UP/PAGELATCH_EX waits on tempdb allocation pages and measure file layout.
3. **Isolate root cause.** Distinguish allocation latch contention from slow tempdb disk reads or metadata waits.
4. **Mitigate safely.** Reduce temp-object creation frequency in noncritical batches while fixing. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use appropriately sized equally configured tempdb files per current guidance and tune temp-table workloads. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare latch waits, throughput and tempdb file growth during matched concurrency tests. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-049"></a>
### Case 049 — tempdb Log Growth Interrupts Batch Processing

**Observed symptom:** Autogrowth and slow temporary writes.  
**Primary starting evidence:** Inspect tempdb log activity and space usage.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Autogrowth and slow temporary writes”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check tempdb log utilization, log growth events, long-running tempdb transactions and version-store contributions.
3. **Isolate root cause.** Identify a single large sort/hash, index operation or long transaction generating log demand.
4. **Mitigate safely.** Throttle or reschedule the confirmed tempdb-heavy job and ensure sufficient free space. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Pre-size tempdb log, reduce repeated spills/temporary writes and fix transaction boundaries. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify tempdb log growth stops recurring and log write stalls remain within measured target. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-050"></a>
### Case 050 — tempdb Metadata Contention Slows Temporary Table Workloads

**Observed symptom:** Many sessions create and drop temp objects.  
**Primary starting evidence:** Inspect metadata latch waits and temp-object churn.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Many sessions create and drop temp objects”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture tempdb metadata latch waits and high-frequency CREATE/DROP temporary object activity.
3. **Isolate root cause.** Check memory-optimized tempdb metadata feature compatibility and whether workload churn is the cause.
4. **Mitigate safely.** Reduce temporary object churn from highest-frequency requests if possible. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Reuse temp tables where appropriate, reduce metadata operations and evaluate supported memory-optimized tempdb metadata settings. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate reduced latch contention and no incompatibility under concurrency stress tests. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part VI — Storage, Log Files and I/O Bottlenecks

<a id="case-051"></a>
### Case 051 — PAGEIOLATCH Waits Indicate Slow Reads

**Observed symptom:** Large physical-read wait time.  
**Primary starting evidence:** Measure file latency and query read patterns.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Large physical-read wait time”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare PAGEIOLATCH wait deltas, physical read latency, buffer cache and storage metrics.
3. **Isolate root cause.** Find which files and queries generate reads; distinguish cold-cache I/O from saturated disks.
4. **Mitigate safely.** Temporarily reduce large read-heavy jobs if competing with critical traffic. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune scans and cache fit or upgrade the measured storage limitation; avoid treating all PAGEIOLATCH waits as disk faults. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure file read latency, physical reads, p95 query response and throughput after change. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-052"></a>
### Case 052 — WRITELOG Waits Delay Every Commit

**Observed symptom:** Transaction commits are slow.  
**Primary starting evidence:** Correlate log-write latency and write rate.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Transaction commits are slow”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Record WRITELOG wait rate, transaction log disk latency, commits/sec and log bytes flushed.
3. **Isolate root cause.** Separate slow log media from too many tiny commits, HA synchronous commit and log throttling.
4. **Mitigate safely.** Throttle bulk writes or batch commits where transaction semantics allow. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Move log to suitable low-latency storage/VM tier or optimize commit frequency and transaction size. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm commit latency, log flush times and log throughput improve with durability intact. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-053"></a>
### Case 053 — Large Transactions Saturate Log Throughput

**Observed symptom:** Batch loads slow and log grows.  
**Primary starting evidence:** Inspect log generation, waits and transaction size.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Batch loads slow and log grows”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture log generation rate, transaction duration, waits and active VLF/log-size usage.
3. **Isolate root cause.** Identify whether a single bulk transaction or sustained application throughput saturates the log path.
4. **Mitigate safely.** Break approved loads into committed batches or pause competing writes. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Optimize bulk-load design, log storage and recovery strategy within durability requirements. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify transaction time, log write percent/latency, recovery behavior and no new blocking. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-054"></a>
### Case 054 — IO_COMPLETION Waits Persist During Data Operations

**Observed symptom:** I/O-dependent operations lag.  
**Primary starting evidence:** Inspect file I/O and storage-level metrics.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“I/O-dependent operations lag”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect IO_COMPLETION wait samples along with file I/O stats and maintenance job timing.
3. **Isolate root cause.** Map completion waits to reads/writes, file create/grow operations, backup or other storage actions.
4. **Mitigate safely.** Postpone noncritical I/O-intensive maintenance after checking business impact. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Resolve slow file/storage path, I/O contention or excessive data movement based on correlation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Recheck waits, file latency and concurrent request latency at the same activity level. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-055"></a>
### Case 055 — ASYNC_NETWORK_IO Waits Slow Result Delivery

**Observed symptom:** SQL waits while app receives rows.  
**Primary starting evidence:** Check fetch speed and response payload.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“SQL waits while app receives rows”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare ASYNC_NETWORK_IO waits with client fetch time, row counts, packet size and application CPU.
3. **Isolate root cause.** Confirm SQL is waiting for slow client consumption rather than a SQL engine/network hardware defect.
4. **Mitigate safely.** Reduce result set size or pause bulk client exports during peak user load. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Stream/process rows efficiently, use targeted pagination and optimize application/network route. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify lower fetch duration, bytes returned and end-to-end p95 while SQL operator cost stays controlled. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-056"></a>
### Case 056 — File Autogrowth Pauses Production Queries

**Observed symptom:** Latency coincides with file growth.  
**Primary starting evidence:** Correlate autogrowth events and disk capacity.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Latency coincides with file growth”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Find database and log autogrowth events, free space, growth increment and storage latency.
3. **Isolate root cause.** Match pause timestamps to file expansion and determine whether repeated tiny growth is the cause.
4. **Mitigate safely.** Create approved free space by proactively growing files during a low-load window. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Pre-size data/log files, select sensible fixed growth increments and review capacity forecasting. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm no growth events in regular peak windows and stable database response time. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-057"></a>
### Case 057 — Too Many Virtual Log Files Slow Recovery

**Observed symptom:** Database recovery or log operations delay.  
**Primary starting evidence:** Inspect VLF count and log growth history.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Database recovery or log operations delay”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect current log VLF count, log fragmentation pattern and recovery/backup history.
3. **Isolate root cause.** Test if long restart/recovery is actually caused by VLF structure versus outstanding transactions.
4. **Mitigate safely.** Avoid frequent tiny log growth and ensure backup/log space is adequate during incident. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Plan supported log resizing/growth remediation without repeatedly shrinking production files. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Record lower VLF count only if needed and verify recovery duration and backup behavior. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-058"></a>
### Case 058 — Index Maintenance Competes with OLTP Work

**Observed symptom:** Maintenance causes business-hour latency.  
**Primary starting evidence:** Measure maintenance I/O, CPU and blocking.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Maintenance causes business-hour latency”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Correlate index maintenance windows with write volume, CPU, log generation, blocking and query latency.
3. **Isolate root cause.** Check index fragmentation relevance, ONLINE/RESUMABLE capability and whether maintenance is justified at all.
4. **Mitigate safely.** Stop or reschedule unnecessary rebuilds during the incident using approved controls. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Target maintenance to measured benefit, use appropriate index options and update stats selectively. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare maintenance duration, log volume, blocking and post-maintenance query stability. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-059"></a>
### Case 059 — Backups Consume the I/O Bandwidth Needed by Queries

**Observed symptom:** Queries slow during backup window.  
**Primary starting evidence:** Correlate backup throughput and disk pressure.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Queries slow during backup window”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Overlay backup duration, throughput, file reads and concurrent SQL waits with business latency.
3. **Isolate root cause.** Identify whether backup job saturates VM/network/storage path rather than SQL compute.
4. **Mitigate safely.** Shift schedule or limit backup I/O rate using supported tooling if policy permits. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use appropriate backup compression/striping/storage design and capacity planning. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify RPO/RTO and restore tests remain valid while foreground p95 latency improves. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-060"></a>
### Case 060 — Frequent File Shrinks Trigger Repeat Performance Problems

**Observed symptom:** High I/O after shrinking files.  
**Primary starting evidence:** Track growth-shrink cycles and fragmentation.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“High I/O after shrinking files”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check shrink job history, auto-growth events, page movement and index fragmentation.
3. **Isolate root cause.** Confirm alternating shrink/grow cycle is the actual latency contributor.
4. **Mitigate safely.** Disable the nonessential recurring shrink job after approved change management. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Right-size data files and maintain reserve capacity; shrink only for exceptional, justified reclamation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm stable file size, low growth frequency and no recurring I/O spikes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part VII — Query Store, Extended Events and Wait Forensics

<a id="case-061"></a>
### Case 061 — Query Store Stops Capturing Important Evidence

**Observed symptom:** No historical plans during incident.  
**Primary starting evidence:** Inspect Query Store state, limits and retention.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“No historical plans during incident”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect sys.database_query_store_options for actual state, readonly_reason and max storage size.
3. **Isolate root cause.** Check capture policy, cleanup pressure, internal limits and whether the database is READ_ONLY.
4. **Mitigate safely.** Increase approved Query Store storage budget or adjust capture policy after confirming root cause. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune Query Store retention, intervals and stale-query cleanup to preserve useful diagnostic history. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify READ_WRITE state, new runtime intervals and manageable storage growth. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-062"></a>
### Case 062 — A Forced Plan Becomes Worse as Data Changes

**Observed symptom:** Forced plan no longer performs.  
**Primary starting evidence:** Compare forced versus alternative plans and metrics.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Forced plan no longer performs”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect forced-plan status, last force failure reason, runtime trends and data-shape changes.
3. **Isolate root cause.** Compare forced versus newly compiled alternatives in a safe A/B test across parameter sets.
4. **Mitigate safely.** If a forced plan is confirmed harmful, unforce that specific query plan under change control. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Repair source query/stats/index and set an accountable review/expiry for future plan forcing. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Track p95, CPU, reads and plan errors across workload distribution after unforcing. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-063"></a>
### Case 063 — A Critical Query Is Missing from Query Store

**Observed symptom:** Troublesome SQL has no history.  
**Primary starting evidence:** Inspect capture policy and query eligibility.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Troublesome SQL has no history”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check Query Store capture mode, execution frequency, query text variations and supported exclusions.
3. **Isolate root cause.** Distinguish query not executed from query omitted by capture filters, eviction or native compiled behavior.
4. **Mitigate safely.** Temporarily use appropriately filtered Extended Events if Query Store cannot capture the required statement. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Adjust supported capture settings and normalize excessive text variants without increasing overhead unboundedly. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify query_id appears with representative runtime intervals, plans and wait data. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-064"></a>
### Case 064 — Query-Level Wait Patterns Change After a Release

**Observed symptom:** Different waits after deployment.  
**Primary starting evidence:** Compare Query Store wait categories by interval.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Different waits after deployment”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare Query Store wait categories by query_id, plan and time interval around the release.
3. **Isolate root cause.** Check whether wait increase reflects per-execution delay or simply more executions; correlate resource saturation.
4. **Mitigate safely.** Revert the affected code path or temporarily force a safe known plan if root cause is proven. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Eliminate root wait via lock/resource/query improvement rather than masking the wait label. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure per-execution waits, p95 latency and production rate at comparable traffic. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-065"></a>
### Case 065 — Extended Events Collection Adds Too Much Overhead

**Observed symptom:** Tracing worsens response times.  
**Primary starting evidence:** Review event predicates, actions and targets.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Tracing worsens response times”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inventory active XE sessions, event predicates, targets, file rollover and dropped-event stats.
3. **Isolate root cause.** Check whether a broad high-volume event or synchronous action creates instrumentation overhead.
4. **Mitigate safely.** Stop only the newly added unnecessary diagnostic session after preserving its evidence. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Add narrow filters, asynchronous event_file targets, bounded retention and right-sized capture windows. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare trace event rate, CPU/I/O and observability completeness before/after changes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-066"></a>
### Case 066 — Deadlock Graphs Are Missing During an Incident

**Observed symptom:** Deadlocks occur without usable evidence.  
**Primary starting evidence:** Check system_health and targeted XEvent session.  
**Applies to:** `ALL` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Deadlocks occur without usable evidence”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check system_health availability on SQL/MI and event_file retention; on Azure SQL DB inspect configured custom XE sessions.
3. **Isolate root cause.** Reproduce representative deadlock in staging and verify the correct xml_deadlock_report target and permissions.
4. **Mitigate safely.** Temporarily add a narrowly scoped deadlock event session if evidence is missing. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Maintain durable, low-overhead deadlock capture and monitor file rollover/retention appropriately per platform. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm deadlock XML capture, victim identification and alert delivery without high event loss. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-067"></a>
### Case 067 — Lifetime Wait Stats Point to the Wrong Bottleneck

**Observed symptom:** Historical waits dominate current view.  
**Primary starting evidence:** Compare deltas over incident windows.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Historical waits dominate current view”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Collect interval-based waits with timestamps and workload levels rather than relying on accumulated totals.
3. **Isolate root cause.** Compare wait deltas to specific query waits and resource pressure; filter idle/background waits carefully.
4. **Mitigate safely.** Avoid altering production configuration based only on top cumulative wait names. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Build a repeatable sampled wait-and-query baseline with incident time correlation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check sampled waits align with p95 latency and bottleneck removal after changes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-068"></a>
### Case 068 — CXPACKET and CXCONSUMER Are Misinterpreted

**Observed symptom:** Parallel waits trigger knee-jerk DOP edits.  
**Primary starting evidence:** Correlate parallel waits with query plans.  
**Applies to:** `ALL` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Parallel waits trigger knee-jerk DOP edits”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect parallel query plans, DOP, CXPACKET/CXCONSUMER timing and runnable-task pressure.
3. **Isolate root cause.** Decide whether parallelism is useful or a symptom of bad row estimates and excessive scans.
4. **Mitigate safely.** Reduce DOP for one confirmed harmful query only after concurrency testing. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Fix high-read operations and tune parallelism policy with current version-specific guidance. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify throughput, CPU efficiency and response times, not merely disappearance of CX waits. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-069"></a>
### Case 069 — SOS_SCHEDULER_YIELD Is Misdiagnosed as I/O

**Observed symptom:** Runnable pressure with high CPU.  
**Primary starting evidence:** Check scheduler queues and top CPU statements.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Runnable pressure with high CPU”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture runnable queues, active worker CPU, SOS_SCHEDULER_YIELD deltas and expensive plans.
3. **Isolate root cause.** Check for CPU-bound loops/scans, host scheduler pressure or spinlock contention rather than I/O.
4. **Mitigate safely.** Pause one excessive CPU-intensive job if it is impacting critical workload. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Remove CPU hot loops, optimize access paths and adjust capacity only on measured evidence. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm lower CPU time per request, runnable queues and p95 latency. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-070"></a>
### Case 070 — Resource Governor Limits an Otherwise Healthy Workload

**Observed symptom:** Latency varies by workload group.  
**Primary starting evidence:** Inspect classifier and resource pool stats.  
**Applies to:** `SQL,VM,MI` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Latency varies by workload group”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect classifier functions, workload groups/pools and performance counters on supported products.
3. **Isolate root cause.** Determine whether workload capping, concurrency queues or actual hardware saturation explains the slowdown.
4. **Mitigate safely.** Temporarily adjust the affected workload assignment only with resource-governance approval. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct pool/priority policy and align CPU or memory caps to verified service objectives. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify protected workloads remain protected and the affected workload meets its SLO. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part VIII — Always On, Hybrid Connectivity and Availability

<a id="case-071"></a>
### Case 071 — HADR_SYNC_COMMIT Slows User Transactions

**Observed symptom:** Commit waits rise with synchronous AG.  
**Primary starting evidence:** Measure replica log flush and network RTT.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Commit waits rise with synchronous AG”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Correlate HADR_SYNC_COMMIT waits with primary log flush, secondary hardening and network latency.
3. **Isolate root cause.** Check synchronous replica health, log transport and secondary disk bottlenecks during slow commits.
4. **Mitigate safely.** Reduce optional synchronous-region exposure only through HA risk sign-off and approved failover planning. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Repair secondary log storage/network, topology placement or transaction log generation causes. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate commit latency, replica health, data protection objectives and synchronization state. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-072"></a>
### Case 072 — Secondary Replica Redo Queue Keeps Growing

**Observed symptom:** Read replica lags behind primary.  
**Primary starting evidence:** Inspect redo queue, redo rate and secondary I/O.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Read replica lags behind primary”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure redo_queue_size and redo_rate alongside secondary CPU, read workload and I/O.
3. **Isolate root cause.** Identify long-running secondary queries, heavy log generation or slow redo disk.
4. **Mitigate safely.** Throttle nonessential readable-secondary workloads or pause bulk primary writes if approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Increase secondary redo capacity, tune read routing and fix storage or query pressure. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm redo queue drains sustainably and lag stays within monitoring thresholds. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-073"></a>
### Case 073 — Availability Group Send Queue Creates Data Lag

**Observed symptom:** Log send backlog grows.  
**Primary starting evidence:** Measure send queue, network throughput and primary load.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Log send backlog grows”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check log_send_queue_size, send_rate, transport state and primary log generation volume.
3. **Isolate root cause.** Determine if network bandwidth, disconnected endpoint or secondary hardening is the limiting link.
4. **Mitigate safely.** Postpone high-log-volume batch jobs while investigating a transport bottleneck. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Resolve connectivity/network or replica constraints; adjust topology where approved. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm send queue clears without weakening required RPO/RTO and AG remains healthy. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-074"></a>
### Case 074 — Read-Only Routing Directs Queries to a Slow Replica

**Observed symptom:** Report latency differs by replica.  
**Primary starting evidence:** Verify routing and replica performance metrics.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Report latency differs by replica”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture which replica serves reads, its Query Store/runtime metrics, redo load and query statistics.
3. **Isolate root cause.** Compare plans, indexes, statistics, resource sizing and max connections between primary and secondary.
4. **Mitigate safely.** Redirect critical reads to a healthy allowed replica or temporarily the primary if approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Right-size/tune readable secondaries, read-only routing lists and replica-specific query behavior. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate read p95, replica routing and primary-write impact under production-like load. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-075"></a>
### Case 075 — Failover Causes Long Reconnection Times

**Observed symptom:** App unavailable after failover.  
**Primary starting evidence:** Check listener, client retries and DNS behavior.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“App unavailable after failover”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Time DNS/listener resolution, driver retries, TCP connect, authentication and recovery readiness during failover tests.
3. **Isolate root cause.** Distinguish DNS/connection string misconfiguration from AG recovery delay and application retry policy.
4. **Mitigate safely.** Restart only affected app connection pools after a planned failover if necessary. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Configure supported multi-subnet/failover-aware drivers, sensible retry backoff and listener settings. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure failover recovery time, user error rates and retry success across tested subnets. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-076"></a>
### Case 076 — Synchronous Cross-Region Replicas Raise Commit Latency

**Observed symptom:** Remote acknowledgments slow OLTP.  
**Primary starting evidence:** Measure RTT and synchronization mode.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Remote acknowledgments slow OLTP”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure cross-region round-trip times, primary transaction p95 and synchronous commit waits.
3. **Isolate root cause.** Quantify how much additional RTT the synchronous replica adds versus local secondary hardening.
4. **Mitigate safely.** Reduce optional cross-region synchronous commitments only with documented availability and data-loss-risk approval. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Re-evaluate regional HA/DR topology and async/sync placement against RPO/RTO and latency SLOs. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify commit latency, failover behavior and agreed recovery objectives in controlled drills. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-077"></a>
### Case 077 — Log Shipping Secondary Falls Behind

**Observed symptom:** Restore queue accumulates.  
**Primary starting evidence:** Inspect backup-copy-restore job history.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Restore queue accumulates”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare transaction log backup, copy and restore job timestamps, sizes and error history.
3. **Isolate root cause.** Determine whether backup generation, transfer bandwidth or restore throughput is the slowest stage.
4. **Mitigate safely.** Retry the failed stage or allocate approved temporary transfer capacity after checking backup chain. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Repair job schedules, network paths, restore throughput and alerting for each stage. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm secondary delay and backup-chain integrity across successive log files. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-078"></a>
### Case 078 — Distributed Availability Groups Have Unstable Lag

**Observed symptom:** Inter-site replication delay.  
**Primary starting evidence:** Inspect distributed AG state and transport.  
**Applies to:** `SQL,VM,HYB` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Inter-site replication delay”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect global and forwarder replica queues, endpoint connectivity, log send/redo rates and region metrics.
3. **Isolate root cause.** Identify the link or replica where lag begins; compare waits and logs during the same interval.
4. **Mitigate safely.** Pause nonessential high-log-volume work and mitigate unstable network path under HA procedures. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Improve cross-region network, replica sizing or topology after a recovery-risk assessment. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Monitor send/redo queues and simulate planned failover without breaching RPO/RTO. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **HA/DR safety:** Protect agreed RPO/RTO, failover sequencing, and data-loss commitments when making replica, routing or sync-mode changes.

<a id="case-079"></a>
### Case 079 — Hybrid Application-to-Database Latency Is Excessive

**Observed symptom:** App is slow only across hybrid link.  
**Primary starting evidence:** Measure round trips and chatty call patterns.  
**Applies to:** `HYB,VM,DB,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“App is slow only across hybrid link”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure end-to-end API call and SQL execution durations, packet round trips and app-to-database RTT.
3. **Isolate root cause.** Identify excessive chatty ORM/database calls, VPN/ExpressRoute path latency or TLS/connection establishment overhead.
4. **Mitigate safely.** Batch optional calls or shift a read-heavy component closer to data if safe. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use set-based calls, connection pooling and well-placed app services; fix network routing with network team. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify end-to-end p95, RTT, call count and consistency across local and cloud callers. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-080"></a>
### Case 080 — Linked-Server Queries Stall Across Environments

**Observed symptom:** Distributed query takes minutes.  
**Primary starting evidence:** Inspect remote query plans and data movement.  
**Applies to:** `SQL,VM,HYB,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Distributed query takes minutes”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure linked-server wait types, remote query duration, returned rows and remote plan.
3. **Isolate root cause.** Check whether predicate pushdown occurs or whether enormous remote datasets are pulled locally.
4. **Mitigate safely.** Limit affected scheduled distributed report or materialize a bounded extract temporarily. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Rewrite as parameterized remote execution/OPENQUERY where appropriate, stage data near consumers and optimize both endpoints. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify bytes transferred, remote CPU, correctness and total elapsed time including network. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

## Part IX — Azure SQL Database, Managed Instance and Azure VMs

<a id="case-081"></a>
### Case 081 — Azure SQL Database CPU Reaches Its Compute Limit

**Observed symptom:** CPU percent stays near 100.  
**Primary starting evidence:** Query Store and Azure resource utilization metrics.  
**Applies to:** `DB` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“CPU percent stays near 100”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Capture sys.dm_db_resource_stats or Azure metrics CPU percent, compute tier and top CPU queries.
3. **Isolate root cause.** Check if high CPU is caused by a plan regression, a new workload or a persistent resource ceiling.
4. **Mitigate safely.** Temporarily scale compute within the approved budget only when needed to restore service. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune top CPU query and concurrency; choose a sustainable vCore/service tier after workload analysis. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm CPU headroom, p95 latency, throttling symptoms and hourly compute cost. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-082"></a>
### Case 082 — Azure SQL Database Data I/O Reaches 100 Percent

**Observed symptom:** Resource dashboard shows I/O saturation.  
**Primary starting evidence:** Inspect data I/O percent and high-read queries.  
**Applies to:** `DB` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Resource dashboard shows I/O saturation”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect avg_data_io_percent, database I/O metrics, top physical-read queries and scan-heavy plans.
3. **Isolate root cause.** Separate scan amplification from service-tier data-I/O limits and background operations.
4. **Mitigate safely.** Delay discretionary full scans/ETL or scale tier during an approved emergency. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune scans, indexes and data access before buying permanent I/O capacity. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify data I/O percentage, read latency, logical reads and query p95 after correction. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-083"></a>
### Case 083 — Azure SQL Log Write Percent Stays Saturated

**Observed symptom:** Commit throughput stalls.  
**Primary starting evidence:** Review log write percent and write-intensive SQL.  
**Applies to:** `DB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Commit throughput stalls”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect avg_log_write_percent, write batch rate, transaction size and affected DML plans.
3. **Isolate root cause.** Check whether long transactions, excessive indexes, auditing or tier caps drive log pressure.
4. **Mitigate safely.** Reduce discretionary write batches and apply bounded commit batching when semantics allow. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Optimize write amplification, indexes and service tier after measuring steady-state log demand. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm log write percent remains below saturation, commits succeed and write latency normalizes. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-084"></a>
### Case 084 — DTU or vCore Sizing Does Not Match Workload

**Observed symptom:** Resource peaks or high cost.  
**Primary starting evidence:** Compare CPU, I/O, memory and workload baseline.  
**Applies to:** `DB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Resource peaks or high cost”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Correlate DTU/vCore/worker limits with peak CPU, I/O, memory and actual query throughput.
3. **Isolate root cause.** Identify which dimension is saturated instead of scaling compute blindly.
4. **Mitigate safely.** Use a short approved scale-up to protect service while the primary bottleneck is fixed. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Choose suitable purchasing model, tier and compute size from a representative peak baseline. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate response time, concurrency, resource headroom and Azure bill after right-sizing. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-085"></a>
### Case 085 — Azure SQL Serverless Resume Adds Connection Delay

**Observed symptom:** First connection is slow after inactivity.  
**Primary starting evidence:** Correlate resume events and auto-pause setting.  
**Applies to:** `DB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“First connection is slow after inactivity”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Measure serverless pause state, auto-resume duration, cold connection attempts and first-query latency.
3. **Isolate root cause.** Separate wake-up delay from actual SQL compilation/physical-read cold-start time.
4. **Mitigate safely.** Prevent pause for a critical window by approved auto-pause policy or workload schedule changes. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Use provisioned compute or tune auto-pause/delay for strict latency requirements; document cost tradeoff. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare first-connection p95, steady-state p95 and idle compute cost. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-086"></a>
### Case 086 — One Elastic Pool Database Affects Other Databases

**Observed symptom:** Several tenants slow at once.  
**Primary starting evidence:** Inspect pool and database-level utilization.  
**Applies to:** `DB` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Several tenants slow at once”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Compare each elastic-pool member's CPU, workers and data/log I/O with pool-wide limits.
3. **Isolate root cause.** Identify noisy-neighbor database and correlate peaks to its jobs and query shapes.
4. **Mitigate safely.** Throttle/reschedule the identified tenant's optional workloads or temporarily move service if approved. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Set per-database limits, tune top statements and resize/redesign pool allocation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify p95 latency and fair resource use for all member databases alongside monthly spend. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-087"></a>
### Case 087 — Managed Instance General Purpose Storage Is Latency Bound

**Observed symptom:** High file latency under load.  
**Primary starting evidence:** Inspect MI file limits, IOPS and tier metrics.  
**Applies to:** `MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“High file latency under load”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect Managed Instance file I/O latency, storage tier utilization and heavy scan/write query plans.
3. **Isolate root cause.** Determine whether General Purpose remote storage latency, log path, or SQL scans dominate.
4. **Mitigate safely.** Reschedule optional I/O-heavy operations or approved compute/storage adjustment. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Tune hot queries, data/log access and evaluate tier migration where actual workload requires different storage behavior. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Compare physical I/O latency, service SLO and total MI cost with baseline. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-088"></a>
### Case 088 — Managed Instance Reaches Worker or Session Limits

**Observed symptom:** Connections fail or queue.  
**Primary starting evidence:** Inspect resource governance and active sessions.  
**Applies to:** `MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Connections fail or queue”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check supported worker/session counters, connection telemetry and query concurrency during failure periods.
3. **Isolate root cause.** Identify leaking connections, unbounded app parallelism, blockers or long-running requests.
4. **Mitigate safely.** Reduce connection storm via app pool limits or request backpressure, preserving critical requests. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Fix connection leaks, pool configuration and resource sizing; optimize long-lived requests. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify peak workers/sessions, connection errors and stable transaction throughput. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-089"></a>
### Case 089 — SQL Server on Azure VM Hits Disk or VM IOPS Limits

**Observed symptom:** Latency despite healthy-looking SQL plans.  
**Primary starting evidence:** Compare disk caps, uncached IOPS and VM throughput.  
**Applies to:** `VM` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Latency despite healthy-looking SQL plans”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check VM and data-disk IOPS, throughput, latency and storage-credit or burst metrics with SQL file stats.
3. **Isolate root cause.** Compare observed limit with both VM aggregate ceiling and individual disk caps; check host-cache configuration.
4. **Mitigate safely.** Throttle bulk I/O, or temporarily move to a suitable disk/VM SKU after an approved plan. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Right-size VM/disks, stripe where appropriate, use validated caching and optimize SQL reads/writes. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm uncached/total IOPS headroom, file latency, backup speed and p95 query response. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

<a id="case-090"></a>
### Case 090 — Azure VM tempdb Storage Configuration Causes Slowdowns

**Observed symptom:** tempdb stalls or disappears after reprovisioning.  
**Primary starting evidence:** Check temp disk lifecycle and SQL IaaS setup.  
**Applies to:** `VM` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“tempdb stalls or disappears after reprovisioning”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Inspect tempdb file paths and sizes, local SSD availability, provisioning behavior and contention waits.
3. **Isolate root cause.** Determine whether tempdb is on unexpectedly slow storage, incorrectly recreated after VM reimage, or suffering allocation latches.
4. **Mitigate safely.** Reduce spill-heavy jobs if tempdb storage is the immediate chokepoint. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Plan supported tempdb placement on Azure VM temporary SSD where appropriate, with safe restart/provisioning automation. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Validate tempdb survives intended service lifecycle behavior, has correct permissions and meets wait/latency targets. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

> **Azure cost/scope:** Confirm service-tier quotas, available monitoring scope, approval for scaling, and cost impact; tenant OS counters do not exist for Azure SQL Database.

## Part X — SQL Server 2025, Upgrades, Automation and Validation

<a id="case-091"></a>
### Case 091 — A Compatibility-Level Upgrade Regresses Queries

**Observed symptom:** Slow queries follow compatibility change.  
**Primary starting evidence:** Compare plans and CE behavior with Query Store.  
**Applies to:** `SQL25,DB,MI` · **Reader-demand estimate:** `VH`

1. **Confirm and scope.** Confirm the reported behavior (“Slow queries follow compatibility change”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Record SQL build, old/new compatibility level, Query Store plans and regression timing.
3. **Isolate root cause.** A/B test changed CE/IQP behavior against exact workload and test old/new plan hints rather than flip database-wide blindly.
4. **Mitigate safely.** Temporarily force verified good plans for impacted queries or revert application upgrade path if necessary. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Adopt targeted Query Store hints/query rewrites and remediate features/estimates before planned compatibility migration. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Verify all critical queries, plan variants and release checks at the chosen compatibility level. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-092"></a>
### Case 092 — Optional Parameter Plan Optimization Does Not Engage

**Observed symptom:** Optional-filter queries reuse poor plan.  
**Primary starting evidence:** Check level 170, eligibility and skipped-reason events.  
**Applies to:** `SQL25,DB` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Optional-filter queries reuse poor plan”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Verify engine/platform support, database compatibility level 170 and OPTIONAL_PARAMETER_OPTIMIZATION database setting.
3. **Isolate root cause.** Inspect optional predicates, OPPO skip reasons/Extended Events and query variant plans; check unsupported query shapes.
4. **Mitigate safely.** For a critical optional filter, use validated explicit IF branches or dynamic typed parameterized SQL instead of assuming OPPO will help. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Correct unsupported/non-SARGable optional predicate shape, or enable feature only after testing eligible platform/configuration. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Check query variants for NULL and non-NULL inputs and compare CPU, reads and p95 latency. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-093"></a>
### Case 093 — Parameter Sensitive Plan Optimization Is Ineffective

**Observed symptom:** Skewed parameters still cause variance.  
**Primary starting evidence:** Inspect PSP variants and eligibility.  
**Applies to:** `SQL,VM,DB,MI` · **Reader-demand estimate:** `H`

1. **Confirm and scope.** Confirm the reported behavior (“Skewed parameters still cause variance”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check compatibility >=160, Query Store visibility and whether PSP is enabled on the platform.
3. **Isolate root cause.** Use parameter matrices and dispatcher/query variant plans to confirm eligible equality predicates and cardinality skew.
4. **Mitigate safely.** Use a targeted known-good plan or statement decomposition when PSP is not applicable. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Refresh relevant statistics, refactor problematic predicates or adjust PSP/query-scoped settings with controlled A/B evidence. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Measure runtime for representative parameter groups, not only the value used in compilation. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-094"></a>
### Case 094 — Optimized Locking Is Disabled or Misconfigured

**Observed symptom:** Expected concurrency gains do not occur.  
**Primary starting evidence:** Check engine, tier, ADR, RCSI and opt-in state.  
**Applies to:** `SQL25,DB,MI` · **Reader-demand estimate:** `E`

1. **Confirm and scope.** Confirm the reported behavior (“Expected concurrency gains do not occur”). Capture start time, affected users/transactions, current concurrency and matching healthy baseline; document any recent deployment or configuration change.
2. **Collect evidence.** Check SQL Server 2025 or supported Azure platform and inspect ADR, optimized locking and RCSI requirements.
3. **Isolate root cause.** Measure lock footprint and blocking before/after; identify lock types and version store pressure.
4. **Mitigate safely.** Do not change database-wide settings during an incident unless an explicit compatibility/rollback decision has been made. Record scope, operator, expected side effects, approval and rollback trigger before changing production behavior.
5. **Apply lasting correction.** Enable/adjust supported optimized locking settings only after prerequisites and workload tests; alternatively fix hot transactions directly. Stage/replay-test the change on equivalent data and include both read and write regression checks when relevant.
6. **Verify and close.** Confirm lower lock memory/blocking without breaking isolation expectations or inflating version storage. Compare with the pre-change baseline and document a monitoring threshold and regression/rollback plan.

<a id="case-095"></a>
### Case 095 — Dynamic 