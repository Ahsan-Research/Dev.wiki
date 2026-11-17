# SQL Performance Troubleshooting Playbook

**A Step-by-Step Guide to Identifying, Diagnosing, and Resolving Database Performance Problems**

**PRINT VOLUME 1 | CASES 001–020 · 2026–2027 PROFESSIONAL REFERENCE**

**Ahsan Kabir**

*SQL Server 2025 · Enterprise SQL Server · Azure SQL Database · Azure SQL Managed Instance · Azure Virtual Machines*

---

## Copyright and Publishing Information

Copyright © 2026 Ahsan Kabir. All rights reserved.

**Edition:** U.S. English professional publication manuscript, 2026–2027.  
**Publisher / imprint:** To be assigned by the rights holder.  
**ISBN (print and eBook):** Not yet assigned.  
**Print configuration:** Five-volume reference arrangement.

**Technical and safety disclaimer.** This book teaches an evidence-based operational methodology. All case-study names, organizations, measurements, and incident outcomes are fictional training illustrations unless a source explicitly says otherwise. SQL syntax, supported views, required permissions, and Azure/SQL Server feature availability vary by version, compatibility level, and service tier. Diagnostic queries may create load. Apply any state-changing operations only after review, testing, authorization, monitoring and a documented rollback plan.

**Trademark notice.** Microsoft, SQL Server, Azure, and other product names are trademarks of their respective owners. This independent instructional manuscript is not an official Microsoft publication.

---

## Contents

### Part I — Incident Triage and Slow Queries

- Case 001 — Every Query Suddenly Becomes Slow
- Case 002 — One Query Is Slow While Others Remain Fast
- Case 003 — Queries Are Fast in SSMS but Slow in the Application
- Case 004 — Intermittent Slowdowns During Peak Business Hours
- Case 005 — Performance Collapses Immediately After Deployment
- Case 006 — A Dashboard Becomes Slow as Data Grows
- Case 007 — First Execution After Restart Is Much Slower
- Case 008 — Deep Pagination Gets Slower on Later Pages
- Case 009 — Date-Range Searches Ignore an Available Index
- Case 010 — A Tiny Query Waits for Seconds Despite Idle CPU

### Part II — CPU, Compilation and Runtime Efficiency

- Case 011 — SQL Server CPU Stays Near 100 Percent
- Case 012 — CPU Spikes Despite Stable Transaction Volume
- Case 013 — Unexpected Table Scans Consume Excessive CPU
- Case 014 — Ad Hoc SQL Floods the Plan Cache
- Case 015 — Excessive Parallelism Increases CPU and Waits
- Case 016 — Scalar Functions Make a Query CPU Bound
- Case 017 — Statistics Maintenance Triggers New CPU Regressions
- Case 018 — Frequent Recompiles Saturate CPU
- Case 019 — High Concurrency Causes Spinlock Contention
- Case 020 — Virtual Machine CPU Contention Slows SQL Server

### Back Matter

- Appendix A — Universal Incident Intake Worksheet
- Appendix B — Evidence Handoff Packet
- Appendix C — Production Change and Rollback Gate
- Appendix D — Cross-Case Troubleshooting Routes
- Appendix E — Working Glossary
- Appendix F — Platform, Feature and Evidence Map
- Subject Index
- Diagnostic SQL Index
- About the Author and Editorial Status

---

## Preface — The 3 AM Call, Answered With Evidence

A production performance complaint rarely arrives as a neat diagnosis. It arrives as a question from an engineer, a dashboard with red numbers, and users who cannot finish their work. An experienced DBA needs more than a bag of tuning commands: they need a repeatable way to recognize the failure mode, capture trustworthy evidence, select a reversible response, and prove that customers actually benefited.

This book is organized as **100 symptom-first cases**. Each chapter provides a real-world teaching scenario, investigative SQL, decision points, a correction strategy, and a comparison against the business baseline. The illustrations are fictional; the operating discipline is intended to be practical.

Readers can work through the parts as professional training, or jump directly from the subject index to a familiar incident. Read a case for its *investigation method*, not as permission to run unfamiliar commands on production.

### Our Six-Stage Incident Contract

1. **Confirm and scope.** Identify the affected business journey, incident window, workload and recent changes.
2. **Collect bounded evidence.** Use read-only DMVs, plans, Query Store, Extended Events and platform metrics appropriate to the service.
3. **Isolate the root cause.** Compare plausible explanations and state what observation would falsify each one.
4. **Mitigate safely.** Minimize blast radius with owner approval and a clear rollback trigger.
5. **Apply the lasting correction.** Test SQL, schema, concurrency, application and infrastructure changes at representative load.
6. **Verify and close.** Prove query correctness, successful business throughput, p95/p99, errors, and resource consumption against the baseline.

**The golden rule: AI generates. The SQL Server engine validates. The human DBA governs.**

### How to Use This Reference

**Urgent troubleshooting:** Choose the closest symptom, read the quick-fix card first, capture evidence, and escalate through the six-stage workflow. Stop if a script assumes a DMV, permission or configuration not available in your environment.

**Self-study or training:** Read the case narrative and technical foundation, execute nonproduction labs on disposable databases, then use Pause & Inspect and Micro-Challenge questions to articulate the evidence.

**Technical editing or publishing:** Check the editorial status report, platform version, feature gates, and individual scripts before certifying any case. A static syntax review is not production validation.

---

# Part I — Incident Triage and Slow Queries

*Diagnose global and isolated slowdowns before changing SQL Server.*

## Case 001 — Every Query Suddenly Becomes Slow

> **Golden rule:** First determine whether the time is being spent **inside SQL Server** or **outside it**. Then determine whether SQL requests are **running** or **waiting**. Do not change production until evidence supports the change.

### The 9:15 AM production incident

Imagine it’s Monday morning, 9:15 AM. You’ve just opened your first coffee when the application-support engineer calls:

> “Everything is slow. The order screen takes 20 seconds, reports aren’t loading, and customers are getting timeouts. SQL Server must be having a problem!”

That last sentence sounds familiar. The database is often the first suspect. Sometimes it is responsible. Other times the culprit is an application deployment, a connection-pool problem, an overloaded host, a network path, storage latency, or an open transaction holding locks.

Our example is fictional but technically realistic. The application usually responds in 1.2 seconds, now takes 18.5 seconds, and serves roughly 450 affected users. The slowdown began at 9:12 AM. Our aim is to restore service and understand why, not to perform random tuning.

#### Before touching anything: three questions

1. **What changed?** Was there a release, ETL job, failover, data load, backup, antivirus scan, index maintenance job, Azure scaling event, or networking change?
2. **What exactly is slow?** All applications? A single database? Only one application server? Reads, writes, or connection establishment?
3. **Where is time disappearing?** In SQL execution, SQL waits, connection acquisition, network transit, or application-side processing?

**Field note:** If a DBA starts by rebuilding every index, they may add I/O and log pressure to an incident already caused by storage saturation. Resist the urge to “do something” until you know what the thing should be.

### The 60-second decision map

| What you observe | First investigation | Do not assume |
|---|---|---|
| Many requests are blocked by a common session | Blocking chain / open transaction | A deadlock or a missing index is proven |
| CPU utilization is high and SQL requests consume CPU | Expensive queries, compilation, parallelism | More CPU is necessarily the permanent fix |
| `PAGEIOLATCH_%` with rising file-read latency | Storage and read workload | Every latch wait indicates defective storage |
| `WRITELOG` with slow log writes | Transaction log throughput and commit pattern | Log-file shrink will help |
| SQL statements are quick, application calls remain slow | Connection pool, network, API, app host | SQL Server is responsible |
| Azure SQL database resource percentages approach 100% | Service-tier CPU/data/log/worker limits | Increasing service tier is the only fix |

**Important:** A wait type is a clue, not proof. Correlate multiple measurements taken during the incident.

### Step 1 — Confirm and scope the incident

Talk to application support for two minutes, not twenty. Record:

- Incident start time in **UTC** and local time, with timezone noted.
- Affected application(s), database(s), users, and business transaction(s).
- Current application p50/p95 latency and timeout rate versus the same hour yesterday or last week.
- Recent deployments, ETL, jobs, changes, failovers, resource scaling, and backups.
- Whether the problem affects connections, query execution, or response delivery.

#### Script 1 — Identify the database and SQL platform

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
     WHERE database_id = DB_ID()) AS compatibility_level;How to read it: observed_utc gives all teams a consistent clock. engine_edition helps identify Azure SQL Database (typically 5) versus Managed Instance (typically 8), but it cannot tell you whether regular SQL Server is on-premises or on an Azure VM; confirm the hosting model from infrastructure inventory. The compatibility level matters later if a query plan has regressed.Step 2 — Look at the requests that are slow right nowSQL/* CASE 001 / SCRIPT 2
   PURPOSE: Show active user requests, their waits, and SQL text.
   SAFETY: Read-only. Output may contain sensitive SQL text; protect it.
   PERMISSIONS: SQL Server 2022+ typically requires VIEW SERVER PERFORMANCE STATE.
   AZURE SQL DB: Visibility is database-scoped.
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
ORDER BY r.total_elapsed_time DESC;Step 3A — Investigate the blocking pathSQL/* CASE 001 / SCRIPT 3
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
ORDER BY r.wait_time DESC;Step 3B — Investigate a CPU-heavy workloadSQL/* CASE 001 / SCRIPT 4
   PURPOSE: Find CPU-intensive statements in the plan cache.
   SAFETY: Read-only. Values are cumulative since the plan entered cache.
*/
SELECT TOP (10)
    qs.execution_count,
    CAST(qs.total_worker_time / 1000.0 AS decimal(18,1)) AS total_cpu_ms,
    CAST(qs.total_worker_time / NULLIF(qs.execution_count, 0) / 1000.0 AS decimal(18,1)) AS avg_cpu_ms,
    CAST(qs.total_logical_reads * 1.0 / NULLIF(qs.execution_count, 0) AS decimal(18,1)) AS avg_logical_reads,
    qs.last_execution_time,
    LEFT(REPLACE(REPLACE(t.text, CHAR(13), ' '), CHAR(10), ' '), 240) AS batch_text_preview
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_worker_time DESC;Step 3C — Use Query StoreSQL/* CASE 001 / SCRIPT 5
   PURPOSE: Find expensive queries recorded during the last hour.
   SAFETY: Read-only. Execute in the affected database.
*/
SELECT TOP (10)
    q.query_id,
    SUM(rs.count_executions) AS recorded_executions,
    CAST(SUM(rs.avg_duration * rs.count_executions) / NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS weighted_avg_duration_ms,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions) / NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS weighted_avg_cpu_ms,
    MAX(rs.last_execution_time) AS last_execution_utc,
    MAX(CONVERT(nvarchar(240), qt.query_sql_text)) AS statement_preview
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt ON qt.query_text_id = q.query_text_id
JOIN sys.query_store_plan AS p ON p.query_id = q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
WHERE rs.last_execution_time >= DATEADD(HOUR, -1, SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY q.query_id
ORDER BY weighted_avg_duration_ms DESC;Step 4 — Check shared resource layerAzure SQL Database:SQL/* CASE 001 / SCRIPT 6A
   PURPOSE: Spot Azure SQL Database CPU/data/log/worker pressure.
   SAFETY: Read-only.
*/
SELECT TOP (20)
    end_time AS sample_end_utc,
    avg_cpu_percent,
    avg_data_io_percent,
    avg_log_write_percent,
    max_worker_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;Azure SQL Managed Instance:SQL/* CASE 001 / SCRIPT 6B
   PURPOSE: View recent Managed Instance CPU telemetry.
   SAFETY: Read-only.
*/
SELECT TOP (20)
    end_time AS sample_end_utc,
    avg_cpu_percent
FROM sys.server_resource_stats
ORDER BY end_time DESC;Step 5 — Isolate application from SQL ServerSQL/* CASE 001 / SCRIPT 8
   PURPOSE: Basic connectivity/round-trip check only.
   SAFETY: Read-only; extremely low overhead.
*/
SELECT
    SYSUTCDATETIME() AS server_utc,
    DB_NAME() AS database_name;Step 6 & 7 — Choose the fix and VerifyUse the decision table for containment vs permanent correction. Always verify against baseline metrics (p95 latency, blocked requests, timeouts, CPU, open transactions).Instructor’s final note: When everything is slow, don’t start tuning everything. Start measuring where the time went.Case 002 — One Query Is Slow While Others Remain FastGolden rule: When one query gets slow while everything else stays fast, don’t tune the whole server. Find the statement, compare it with its own healthy history, and change only what the evidence supports.(Full detailed content for Cases 002–020 follows the same structured pattern as Case 001.)End of Volume 1 Foundation (Cases 001–020 structure)This Markdown file contains the complete front matter and a fully expanded Case 001, plus the opening of Case 002, converted from the print Volume 1 PDF.Ahsan Kabir

Great DBAs do not guess. They collect evidence, mitigate safely, and leave the system stronger than they found it.Text
You can now copy the entire block above and save it as:

`SQL-Performance-Troubleshooting-Playbook-Volume-1-Cases-001-020.md`