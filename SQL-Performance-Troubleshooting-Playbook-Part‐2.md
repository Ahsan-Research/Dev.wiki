# Part II — CPU, Compilation and Runtime Efficiency {#part-02}

*Separate CPU pressure, compilation overhead, parallelism and virtualization effects.*

## Case 011 — SQL Server CPU Stays Near 100 Percent {#case-011}

**Professional DBA Training Chapter**  

---

### The case at a glance

**Observed symptom:** SQL Server CPU remains between 95% and 100% for a sustained period, while users report timeouts and slow requests.  
**First evidence:** OS/VM versus SQL-process CPU, active request CPU, cached-query statistics, Query Store runtime history, scheduler runnable queues, application p95 latency.  
**DBA mission:** Prove who is using CPU, why demand has increased, whether SQL Server has reached its CPU capacity, and whether optimizing the workload or increasing capacity is the correct remedy.

> **Golden rule:** High CPU is evidence of pressure, not a root-cause diagnosis. Find the workload and the mechanism before changing the server.

#### Our six-stage investigation

1. **Confirm and scope** — When did CPU rise, who is affected, and what changed?
2. **Collect evidence** — Compare SQL-process CPU, host CPU, current workers, historical queries, and Query Store intervals.
3. **Isolate the cause** — Determine whether it is expensive execution, excessive frequency, compile storms, changed plans, or non-SQL/virtualization contention.
4. **Mitigate safely** — Contain a proven runaway workload under authorization; preserve evidence; avoid uncontrolled restart/cache clearing.
5. **Correct permanently** — Remove the measured source of work: inefficient predicates, repeated scans, excess calls, stale estimates, plan regression, or resource misconfiguration.
6. **Verify and close** — Repeat at comparable workload; measure CPU, throughput, query worker time, logical reads, application p95, and regression risk.

---

### 1. The 9:07 AM phone call: “SQL Server is stuck at 100%!”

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

#### Instructor's field note

A healthy busy server may use 80–90% CPU for a predictable batch and still meet every service-level objective. The *incident* is sustained CPU pressure **plus** degraded throughput or latency, not a magical threshold by itself.

---

### 2. Basic discussion: where SQL Server CPU time goes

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

#### Important units

| Source | Relevant columns | Interpretation |
|---|---|---|
| `sys.dm_exec_requests` | `cpu_time`, `total_elapsed_time` | Milliseconds for the active request |
| `sys.dm_exec_query_stats` | `total_worker_time`, `total_elapsed_time` | Microseconds accumulated by completed executions in cached plans |
| `sys.query_store_runtime_stats` | `avg_cpu_time`, `avg_duration` | Microseconds averaged within Query Store intervals |
| `sys.dm_os_schedulers` | `runnable_tasks_count` | Point-in-time tasks queued to obtain CPU time |
| Azure SQL `sys.dm_db_resource_stats` | `avg_cpu_percent` | Percentage of the database service objective's CPU limit, not host-wide CPU |

**Never compare these values without converting units and understanding their scope.**

---

### 3. Before you begin: permissions and production safety

Our diagnostic queries are deliberately **read-only** unless clearly labeled otherwise. Read-only doesn't always mean zero impact: scanning a large DMV, requesting an XML plan, or repeating a heavy business query during an outage still consumes resources. Run a small number of targeted samples.

- SQL Server 2022/2025 server-level performance DMVs commonly require `VIEW SERVER PERFORMANCE STATE` (or an appropriately privileged principal).
- SQL Server 2019 and earlier and Azure SQL Managed Instance often use `VIEW SERVER STATE` for the same DMVs.
- Azure SQL Database exposes **database-scoped visibility**, with permissions that depend on the service objective and roles. It is not a full host-wide view.
- Query Store views may require `VIEW DATABASE PERFORMANCE STATE` on newer SQL Server versions; Azure permissions depend on configuration.
- OS process attribution needs Windows/Linux/VM/host telemetry or Azure monitoring. T-SQL alone does not reliably identify every competing host process.

Use only the code labeled for your platform. In particular, Azure SQL Database is **not** an Azure VM, and `sys.server_resource_stats` is for **Azure SQL Managed Instance**, not Azure SQL Database.

#### SQL Script 01 — Confirm the environment and timestamp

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

### 4. Step 1 — Confirm that SQL Server owns the high CPU

The dashboard says 99%—but 99% of **what**? The Windows server? A container? The SQL process? An Azure SQL service-tier limit? These are different measurements.

On on-premises SQL Server or an Azure VM, inspect OS/VM telemetry at the same moment:

- Overall CPU usage and per-core trends.
- `sqlservr.exe` (Windows) or `sqlservr` (Linux) CPU share versus other processes.
- CPU ready/steal time in the virtualization layer where available.
- The frequency of SQL requests, current concurrency, and business throughput.

**Example:** Host CPU is 99%, but `sqlservr.exe` is at 28% while a backup encryption or security process consumes the majority. Tuning an index will not fix that.

Conversely, if the SQL process accounts for nearly all the pressure, move immediately to expensive requests and cached or historical query evidence.

#### SQL Script 02 — See active requests using CPU *now*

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

#### Example output (fictional)

| Session | Application | CPU ms | Elapsed ms | Logical reads |
|---:|---|---:|---:|---:|
| 82 | OrderAPI | 42,000 | 49,000 | 2,180,000 |
| 96 | OrderAPI | 36,000 | 43,500 | 1,870,000 |
| 104 | Dashboard | 500 | 7,400 | 9,000 |

Two active OrderAPI requests are doing a very large amount of work. The Dashboard request is slow but has spent relatively little time on CPU; it may be a victim of the general pressure, not the principal cause.

**Next action:** Search for the high-CPU statement or its `query_hash` in cached-plan and Query Store history.

---

### 5. Step 2 — Rank cached SQL statements by total CPU

A useful distinction:

- **A single expensive execution:** one report consumes 30 seconds of CPU.
- **An inexpensive but overused execution:** one lookup consumes 4 ms of CPU, but it runs 200,000 times every 10 minutes.

Both can saturate CPU. We therefore examine **total CPU**, **average CPU**, **execution count**, and **logical reads** together.

#### SQL Script 03 — Top cached statements by cumulative CPU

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

#### How to read the output

Suppose one statement shows:

| Executions | Total CPU ms | Avg CPU ms | Avg logical reads |
|---:|---:|---:|---:|
| 180,000 | 720,000 | 4 | 1,900 |

It looks cheap at **4 ms per execution**. But repeated 180,000 times, it has consumed **720 seconds of accumulated worker CPU**. Several CPU cores could be busy servicing this call pattern.

Another query might have only 6 executions but average 20,000 ms of CPU each. That is a different optimization problem.

**Caveat:** Plan-cache numbers reset when plans are removed or after an engine restart. Plans still executing may not yet have updated the finished-execution statistics. Use Query Store to correlate time windows instead of assuming a cache ranking proves what happened at 9 AM.

#### SQL Script 04 — Group cached statements by query hash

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

### 6. Step 3 — Prove *when* the CPU-consuming query became expensive

The cache says a query used 720 seconds of CPU. Did that happen today or last week? Query Store is better suited to this question because it captures query plans and runtime data in time intervals.

Query Store may be disabled, capture selectively, or be in read-only state. If so, use existing monitoring traces, safe live sampling, and application telemetry rather than interpreting missing rows as proof that nothing ran.

#### SQL Script 05 — Check Query Store status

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

#### SQL Script 06 — Top Query Store CPU plans in the last four hours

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

#### Example finding

At 8:55 AM, query 1845 changed from plan 710 to plan 742:

| Plan | Executions (sample window) | Average CPU | Average reads |
|---:|---:|---:|---:|
| 710 | 6,200 | 15 ms | 460 |
| 742 | 5,900 | 125 ms | 48,900 |

Now we have a concrete lead: CPU per execution and logical reads jumped on the new plan at roughly the incident start. But perhaps the workload began using different parameter values; a plan change alone is not proof of cause.

---

### 7. Step 4 — Compare plan behavior before and after the spike

#### SQL Script 07 — Query Store plan timeline for one query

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

#### SQL Script 08 — Show Query Store plan XML for review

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

### 8. Step 5 — Is this CPU pressure, excessive compiling, or something else?

Imagine that no single expensive plan dominates, but compilation traffic has tripled. A new application release could be sending thousands of unique literal SQL statements instead of parameterized queries. That causes repeated optimization work and more entries in the plan cache.

Alternatively, the hypervisor may be oversubscribed, or another host process may be taking CPU away from SQL Server. We should test competing explanations.

#### SQL Script 09 — Check runnable scheduler queues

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

#### SQL Script 10 — Sample compilation and request rates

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

#### SQL Script 11 — Check current waits, not just CPU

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

### 9. Query Store wait categories: the missing context

Query Store can capture wait categories associated with completed query plans. CPU-related wait evidence helps show a query is competing to run, while lock or I/O waits suggest a different limiting resource.

#### SQL Script 12 — Query Store waits for an identified query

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

### 10. Step 6 — Check indexes, predicates and statistics before proposing a fix

For our story, a newly deployed reporting query is scanning a large `SalesOrders` table every time the OrderAPI asks for a single day of transactions.

Suppose the code looks like this:

#### SQL Script 13 — A CPU-heavy date filter (demonstration only)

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

#### SQL Script 14 — A typed half-open date range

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

#### SQL Script 15 — Inspect statistics freshness for a known table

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

#### SQL Script 16 — Candidate index change (disabled)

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

### 11. Step 7 — Distinguish costly queries from excessive traffic

Suppose the query's average CPU rises from 15 ms to 125 ms after plan 742 appears. That supports a plan/query inefficiency explanation.

But suppose average CPU stays at 5 ms, while executions rise from 4,000 to 60,000 per minute. That is mainly a **volume** issue. The application could be issuing redundant calls, an endpoint could be misconfigured, or a retry loop could amplify request traffic.

#### Root-cause decision table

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

### 12. Azure SQL Database and Managed Instance: don't assume host CPU semantics

In Azure SQL Database, `avg_cpu_percent` is a percentage of the database's allowed CPU capacity for its service objective. It is not necessarily the CPU usage of a dedicated virtual machine or of the underlying physical host. Azure metrics distinguish user workload CPU and broader engine activity in some views.

#### SQL Script 17 — Azure SQL Database resource utilization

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

#### SQL Script 18 — Azure SQL Managed Instance resource utilization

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

### 13. Step 8 — Mitigate safely when production is suffering

Our illustrative incident suggests the OrderAPI began using a costly plan around 8:55 AM. At 9:07 AM, users are timing out. We need a containment plan—but not a panic button.

**First discuss risk with the incident commander:** Which business transactions may be interrupted? Can you pause a specific analytical batch or disable a single feature? What telemetry will confirm that containment worked? How will it be reversed?

| Confirmed finding | Safer *candidate* mitigation | Risks and safeguards |
|---|---|---|
| Noncritical batch dominates CPU | Pause or reschedule its next execution | Obtain owner approval; preserve checkpoints |
| New endpoint produces excessive traffic | Rate-limit only the identified endpoint | Preserve business-critical traffic and retries |
| Confirmed plan regression | Consider temporary Query Store plan forcing | Test representative parameters; monitor forcing status; have unforce procedure |
| Expensive report competing with OLTP | Limit report concurrency or schedule it off-peak | Avoid incorrect or incomplete reports |
| Azure workload exceeds service CPU limits | Consider temporary approved scale-up | Check pricing, tier limits, propagation time |

#### Optional Query Store mitigation — intentionally disabled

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

### 14. Step 9 — Build the permanent fix around measured CPU work

In our scenario, a post-release plan changed from an efficient index access path to a repeated scan. Rewriting the predicate, validating parameter types, updating specifically relevant statistics **when justified**, or implementing a tested index can reduce the actual work per request.

The lasting plan should answer these questions:

1. **Why did CPU rise?** Increased reads/execution, increased executions, heavy compilations, or infrastructure competition?
2. **Which exact change fixes it?** Query rewrite, plan correction, application retry reduction, batch redesign, targeted stats, or a validated index?
3. **What else could regress?** Other parameter values, write throughput, different customer sizes, off-peak reports, or Azure cost?
4. **What is the rollback?** Restore old code, remove an optional index, unforce a plan, or reverse a traffic-policy change.
5. **How will recurrence be detected?** CPU service-tier utilization, Top N query CPU, application p95, timeout rate, and execution frequency.

#### A small field story: the “cheap” query that wasn't cheap

At a previous fictional customer, the team insisted a lookup couldn't be a problem because it completed in 5 ms. But it had been added inside a loop that executed once per line item. A page showing 100 orders now triggered thousands of lookups. The query was individually quick; the application was collectively expensive.

A single well-structured query or properly batched request reduced network round trips and repeated SQL work. The lesson wasn't “add more CPU.” It was “stop asking for the same work thousands of times.”

---

### 15. Step 10 — Verify under comparable business load

A common failure in troubleshooting: CPU was 99% at 9 AM, a change was made at 6 PM, CPU fell to 20%, and the case was declared closed. Of course CPU fell—users went home.

A valid comparison requires similar concurrency, request rates, report mix, dataset size, and time-of-day conditions. Compare **service outcome** as well as the engine's workload cost.

#### Example verification (fictional numbers)

| Metric | Healthy baseline | During incident | After validated fix |
|---|---:|---:|---:|
| SQL-process CPU | 38% | 96% | 43% |
| Orders completed/minute | 1,150 | 730 | 1,180 |
| Order API p95 | 250 ms | 9.6 sec | 270 ms |
| Query 1845 avg CPU/execution | 15 ms | 125 ms | 17 ms |
| Query 1845 avg logical reads | 460 | 48,900 | 520 |
| Application timeouts | 0.1% | 11.8% | 0.1% |

The table supports an improvement only if the request mix and transaction correctness are comparable and the after-state persists through a meaningful peak window.

#### SQL Script 19 — Recheck the Query Store CPU baseline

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

### 16. Practical investigation lab (nonproduction)

**Purpose:** Teach the difference between high CPU per call and high aggregate CPU from repeated calls—without generating dangerous load on production.

**Lab setup:** In a disposable, representative training database, use a small sample of `dbo.SalesOrders` with `OrderDate`, `OrderID`, and `OrderAmount` and an approved test workload. Do not run infinite loops or deliberate CPU burners on shared resources.

#### Lab A — Baseline a selective date filter

1. Choose a one-day range with a modest number of rows.
2. Enable `SET STATISTICS IO/TIME` around an approved `SELECT` in staging.
3. Capture logical reads, worker CPU and elapsed time.
4. Save the estimated and actual execution plans where appropriate.

#### Lab B — Compare an expression-wrapped predicate

1. Run Script 13 against the same data, then Script 14.
2. Verify the same row counts; check date/time boundaries.
3. Compare logical reads, access method, and CPU.
4. Explain whether the original predicate caused unnecessary work in **your** dataset.

#### Lab C — Compare request frequency

1. Use a bounded application load test at a fixed concurrency.
2. Record Query Store executions and avg CPU per execution.
3. Increase requests gradually within a preapproved envelope.
4. Observe throughput versus p95 and scheduler queues.
5. Stop the test if it approaches agreed CPU, latency or error thresholds.

#### Lab D — Produce an incident decision record

Document the exact query ID/hash, before/after plans, evidence of the root cause, chosen mitigation, risk owner, change approval, rollback trigger, verification sample window, and final business result.

**Micro-challenge:** If SQL CPU stays at 95% while throughput falls after a release, what evidence separates (a) a new expensive plan from (b) three times as many requests? Answer: compare CPU per execution and reads per execution **alongside** execution frequency and the application request rate over matching time windows.

---

### 17. The one-page DBA emergency quick-fix card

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

#### Closing checklist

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

### 18. Senior DBA field notes — five mistakes worth avoiding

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

#### Final instructor's takeaway

A SQL Server instance at 100% CPU is not telling you *why* it is busy. It is telling you that you have a limited amount of processing capacity and a workload demanding more work than expected.

The experienced DBA doesn't begin by throwing hardware at the dashboard. They ask:

> **Who consumed the CPU? Did each request become more expensive, or did the number of requests explode? What changed? And how do we prove the correction improved the business outcome?**

That is the difference between making the CPU graph greener and genuinely solving a production problem.

---

**Editorial production note:** These are training examples. Object names, identifiers, date values and measured results are illustrative. Execute read-only diagnostics with appropriate privileges and review their resource cost; test all proposed DDL, plan forcing, capacity adjustments and workload changes in an approved representative environment. This edition intentionally contains **no separate Microsoft Learn references section**.


---


---

## Case 012 — CPU Spikes Despite Stable Transaction Volume {#case-012}


> **The golden rule:** When CPU rises but business volume stays steady, ask whether each request became more expensive, the query mix changed, or SQL Server began doing extra work outside normal query execution. Never blame the hardware until the evidence supports it.

---


### How to Use This Chapter During an Incident

**If you have five minutes, follow this route:**

| Step | What to establish | Go to |
|---|---|---|
| 1 | Did **SQL process CPU** rise, or only host/VM CPU? | Sections 3–4, 14 |
| 2 | Did **database requests/sec** and business transactions actually stay steady? | Section 5 |
| 3 | Is **CPU per execution** or **compilation rate** rising? | Sections 6–8 and 10 |
| 4 | Did the query's plan, parameters, statistics, or SQL text change? | Sections 9–12 |
| 5 | Which approved containment step is reversible, and what proves recovery? | Sections 13 and 16 |

**Production rules:** Read-only diagnostics first. Sample short, representative windows. Obtain approval before plan forcing, application throttling, or index/statistics changes. Never use an unscoped plan-cache clear or restart as a blind first response. All sample Query Store IDs, plans, dates, and results are illustrative.

---

### 1. The 9:22 AM Mystery — Same Number of Orders, Twice the CPU

It's Wednesday morning. The operations dashboard turns orange, then red. SQL Server CPU, usually around 35%, is hovering near 90%. You open the transaction dashboard expecting a big marketing promotion or a sudden rush of customers.

But something doesn't add up.

The order-processing team says:

> "We are handling about the same number of orders as yesterday. Nothing unusual is happening on the website. Why is SQL Server working so hard?"

A developer adds a familiar suggestion:

> "Maybe the server needs more CPUs. Or can we just restart SQL Server?"

You have seen the movie before. A server can become much busier without receiving more requests—if those requests start requiring more work. Think of a delivery company that still delivers 1,000 packages per day, but a routing update forces every driver to travel three times farther. Package volume is unchanged. Fuel consumption is not.

Before changing anything, you ask the three questions that matter:

1. **Did the workload really stay the same?** Orders/minute might be flat while a different endpoint or background job is doing more work.
2. **Did CPU per request increase?** A plan regression, more logical reads, expensive joins, or changed parameter values might make formerly cheap executions costly.
3. **Did compilation or non-query overhead increase?** Recompilation storms, ad hoc SQL, external software, or VM contention can explain the difference.

#### Illustrative incident snapshot

| Measure | Healthy Tuesday, 9–10 AM | Incident Wednesday, 9–10 AM |
|---|---:|---:|
| Completed business orders/min | 1,200 | 1,190 |
| Application calls/min | 4,800 | 4,790 |
| SQL CPU utilization | 36% | 91% |
| Order API p95 latency | 220 ms | 2,900 ms |
| Query Store: affected query avg CPU | 12 ms | 91 ms |
| Query Store: affected query avg logical reads | 460 | 39,800 |

*These figures are fictional training data; never present them as a real benchmark.*

The story points toward more work **per execution**, but the numbers are only a clue. We need a controlled investigation.

---

### 2. First Principles — Why CPU and Transaction Volume Can Disagree

**Transaction volume** measures completed business or database transactions during a period. **Batch Requests/sec** measures batches received by SQL Server. **Query executions** counts executions of a particular query. None of these is identical. One customer order might run 12 SQL statements and invoke two services; one batch might contain many statements.

A helpful mental model is:

**Total query CPU ≈ number of query executions × average CPU per execution**, summed across the workload. Real CPU usage also includes compilation and engine/background work, and different queries have different CPU costs.

This explains why CPU can rise when order volume stays level:

- A plan regresses from a selective index access to an expensive scan.
- A newly deployed predicate or join performs more logical reads per order.
- The application sends the same number of calls but different, more expensive parameter values.
- Query compilation starts occurring far more frequently.
- The transaction count stays constant while query mix or background work changes.
- CPU is consumed by another process, antivirus, or hypervisor pressure rather than SQL requests.

**Instructor's field note:** Compare matching business periods, not 9 AM Tuesday with 2 AM Wednesday. Include product launches, batch windows, concurrency, row-count growth, and customer mix.

#### The six-stage DBA route

1. **Confirm** — establish incident time and comparable volume.
2. **Collect** — measure SQL/OS CPU, throughput, compilations, Query Store CPU and reads.
3. **Isolate** — find changed cost per execution, changed plans, or external CPU.
4. **Mitigate** — contain a verified offender or temporarily restore a proven good plan under approval.
5. **Correct** — fix the SQL, statistics, indexing, compilation, or application behavior causing extra work.
6. **Verify** — compare equal load, CPU/request, application p95, wait time, errors, and write performance.

---

### 3. Platform and Safety Checklist

| Platform | First resource view | Query-level history | Important note |
|---|---|---|---|
| SQL Server on-premises | OS CPU and SQL process CPU; performance counters | Database Query Store | Check other processes and hardware/VM host |
| SQL Server on Azure VM | Azure Monitor VM metrics plus SQL process CPU | Database Query Store | Guest CPU and VM/host contention may differ |
| Azure SQL Database | `sys.dm_db_resource_stats` and Azure Monitor | Database Query Store | CPU percent is relative to service-tier limit; view is database-scoped |
| Azure SQL Managed Instance | `sys.server_resource_stats` plus Azure Monitor | Database Query Store | Use instance resource view, **not** `sys.dm_db_resource_stats` |
| Hybrid application / SQL | Both infrastructure endpoints, plus application tracing | Query Store at the database receiving SQL | Remote calls or changed app behavior can increase SQL work |

**Permissions:** DMV visibility differs by edition, version and platform. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for instance-wide performance DMVs; Query Store views require appropriate database permissions. Azure SQL Database has database-scoped visibility restrictions. A query returning few rows may reflect permissions rather than an absence of trouble.

**Safety:** All diagnostic examples below are read-only, except the **explicitly commented-out** plan-forcing example. Some read-only tests can still be expensive. Run representative workload tests in staging. Do not clear the plan cache, turn off automatic statistics, force `MAXDOP` globally, or restart production as an exploratory experiment.

---

### 4. Step 1 — Confirm the Environment, Time and Query Store Status

#### SQL Script 01 — Identify what you're investigating

```sql
/*
CASE 012 - SCRIPT 01
PURPOSE:
  Confirm environment, database, UTC capture time,
  compatibility level and Query Store capture state.
SAFETY: READ ONLY.
RUN IN: the affected user database.
NOTE: EngineEdition alone cannot distinguish an Azure VM
      from ordinary on-premises SQL Server.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition,
    d.compatibility_level,
    q.actual_state_desc AS QueryStoreActualState,
    q.query_capture_mode_desc AS QueryStoreCaptureMode
FROM sys.databases AS d
CROSS JOIN sys.database_query_store_options AS q
WHERE d.database_id = DB_ID();
```

**How to read it:** Check that you are connected to the intended production database, record the UTC timestamp, and verify Query Store availability. `READ_WRITE` permits new captures; `READ_ONLY` may provide historical data but no new capture. A missing query is not automatically evidence that it never executed—capture policies, cleanup, state and permissions matter.

#### Evidence to collect from outside SQL

Ask the application team for calls/min, orders/min, endpoint p95/p99 and failures. Ask the operations team for **SQL process CPU** versus **host CPU** or the corresponding Azure CPU metric. Record the exact release, stats/index maintenance, ETL, and configuration change times in UTC.

**Do not substitute Batch Requests/sec for completed business orders.** It is one useful workload signal, not proof that business demand stayed the same.

---

### 5. Step 2 — Measure Request Rate and Compilation Rate Correctly

You may see counters named `Batch Requests/sec` and `SQL Compilations/sec`. It is tempting to display the raw DMV `cntr_value` and call it the current rate. That is wrong: these are cumulative counters and require **two samples**.

#### SQL Script 02 — Take a ten-second counter sample

```sql
/*
CASE 012 - SCRIPT 02
PURPOSE:
  Estimate batches, compilations and recompilations per second
  from counter deltas over a ten-second observation window.
SAFETY: READ ONLY. WAITFOR delays this diagnostic session only.
PLATFORM: SQL Server on-premises / Azure VM; verify counter
          availability and permission on Managed Instance.
DO NOT interpret cntr_value directly as an instantaneous rate.
*/
DROP TABLE IF EXISTS #CounterBefore;

SELECT
    RTRIM(object_name) AS ObjectName,
    RTRIM(counter_name) AS CounterName,
    CAST(cntr_value AS bigint) AS CounterValue,
    SYSUTCDATETIME() AS CaptureTimeUTC
INTO #CounterBefore
FROM sys.dm_os_performance_counters
WHERE RTRIM(counter_name) IN
    (N'Batch Requests/sec',
     N'SQL Compilations/sec',
     N'SQL Re-Compilations/sec')
  AND (
       RTRIM(object_name) LIKE N'%:SQL Statistics'
      );

WAITFOR DELAY '00:00:10';

SELECT
    b.CounterName,
    b.CounterValue AS BeforeValue,
    a.cntr_value AS AfterValue,
    CAST(
        (a.cntr_value - b.CounterValue) * 1000.0 /
        NULLIF(DATEDIFF(millisecond,
                        b.CaptureTimeUTC,
                        SYSUTCDATETIME()), 0)
        AS decimal(18,2)
    ) AS ApproxRatePerSecond
FROM #CounterBefore AS b
JOIN sys.dm_os_performance_counters AS a
    ON RTRIM(a.object_name) = b.ObjectName
   AND RTRIM(a.counter_name) = b.CounterName
WHERE a.cntr_value >= b.CounterValue
ORDER BY b.CounterName;

DROP TABLE IF EXISTS #CounterBefore;
```

**Interpretation:** Compare the result with the same sample collected during a healthy window. Flat batch rate but markedly higher compilation rate suggests investigation of compilation overhead. A low recompilation rate does not rule out expensive **new** compilations, and a high rate is not automatically the root cause. Also examine CPU used for query execution.

**Practical caution:** This sample uses a capture time per first-row and current time per output row, so it approximates ten seconds rather than producing a perfectly synchronized stopwatch. For rigorous trending, collect samples with timestamped monitoring at fixed intervals. If counters are absent on your managed service, use the provider's supported monitoring rather than forcing this query to work.

#### Illustrative evidence

| Counter / signal | Healthy | Incident | Interpretation |
|---|---:|---:|---|
| Business orders/min | 1,200 | 1,190 | Business volume roughly flat |
| Batch requests/sec | 80 | 79 | SQL request volume roughly flat |
| SQL compilations/sec | 12 | 14 | No obvious compilation storm in this example |
| SQL recompilations/sec | 2 | 2 | Stable recompilation rate |
| SQL process CPU | 36% | 91% | Look for more CPU per execution |

These are **illustrative** rates for explaining the method.

---

### 6. Step 3 — Look at Active SQL Requests Right Now

#### SQL Script 03 — Identify current expensive requests

```sql
/*
CASE 012 - SCRIPT 03
PURPOSE:
  Identify active requests consuming significant CPU or reads.
SAFETY: READ ONLY. Visibility depends on platform/permissions.
NOTE: CPU_MS is cumulative for this request, NOT CPU percentage.
*/
SELECT TOP (25)
    r.session_id,
    DB_NAME(r.database_id) AS DatabaseName,
    s.program_name,
    r.status,
    r.cpu_time AS CPU_MS,
    r.total_elapsed_time AS Elapsed_MS,
    r.logical_reads,
    r.wait_type,
    r.blocking_session_id,
    r.query_hash,
    LEFT(t.text, 2000) AS BatchText
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
    ON r.session_id = s.session_id
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.cpu_time DESC;
```

**How to read it:** High CPU plus high logical reads is a clue to an expensive plan. A query that is suspended and accumulating elapsed time but little CPU might be waiting, not causing high CPU. Examine `query_hash` to group statements that are logically similar; check the actual text before concluding they represent the same business operation.

**Why this script is not enough:** A one-second expensive query may finish before you take a snapshot. Historical views are the next step.

---

### 7. Step 4 — Find High-CPU Statements in the Plan Cache

#### SQL Script 04 — Rank cached statements by CPU per execution

```sql
/*
CASE 012 - SCRIPT 04
PURPOSE:
  Find expensive cached statements and distinguish
  high CPU per execution from high execution frequency.
SAFETY: READ ONLY.
CAUTION:
  This data accumulates while a plan remains cached.
  It is NOT automatically limited to the incident period.
  Plan eviction/restart removes this evidence.
*/
SELECT TOP (25)
    qs.query_hash,
    qs.execution_count,
    CAST(qs.total_worker_time / 1000.0
         AS decimal(18,1)) AS TotalCPU_MS,
    CAST(qs.total_worker_time / 1000.0 /
         NULLIF(qs.execution_count, 0)
         AS decimal(18,2)) AS CPUPerExecution_MS,
    CAST(qs.total_logical_reads * 1.0 /
         NULLIF(qs.execution_count, 0)
         AS decimal(18,1)) AS ReadsPerExecution,
    qs.creation_time,
    qs.last_execution_time,
    LEFT(
        SUBSTRING(t.text,
            (qs.statement_start_offset / 2) + 1,
            ((CASE WHEN qs.statement_end_offset = -1
                   THEN DATALENGTH(t.text)
                   ELSE qs.statement_end_offset END
               - qs.statement_start_offset) / 2) + 1),
        1800) AS StatementText
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
WHERE qs.execution_count > 0
ORDER BY CPUPerExecution_MS DESC;
```

**Instructor example:** A query at 10 ms CPU called 20,000 times uses 200 seconds of total CPU. If it rises to 90 ms at the same frequency, it uses 1,800 seconds. Same call count. Nine times the CPU requirement.

**Common misunderstanding:** High cumulative CPU could reflect many weeks of executions. Prefer Query Store's time-window data for before/after analysis.

---

### 8. Step 5 — Compare Query Store CPU Before and After the Spike

Query Store can connect the query, plan, runtime interval and CPU cost. We'll compare two **explicit UTC windows** on matching business periods. The important comparison is **CPU per execution** and **execution count**—both, not just one.

#### SQL Script 05 — Compare the entire captured workload in two windows

```sql
/*
CASE 012 - SCRIPT 05
PURPOSE:
  Compare captured successful Query Store executions and CPU
  between a healthy and incident window in the SAME database.
SAFETY: READ ONLY.
EDIT: Replace all four UTC window boundaries.
LIMITATION:
  Query Store aggregates by interval; intervals that straddle
  a release boundary can mix before/after executions.
  Use well-separated matching intervals when possible.
  This is Query Store CAPTURED workload, not full server CPU.
*/
DECLARE @BeforeStart datetimeoffset = '2026-11-10T09:00:00+00:00';
DECLARE @BeforeEnd   datetimeoffset = '2026-11-10T10:00:00+00:00';
DECLARE @AfterStart  datetimeoffset = '2026-11-11T09:00:00+00:00';
DECLARE @AfterEnd    datetimeoffset = '2026-11-11T10:00:00+00:00';

WITH Runs AS
(
    SELECT
        CASE
            WHEN i.start_time >= @BeforeStart
             AND i.start_time <  @BeforeEnd THEN 'Healthy'
            WHEN i.start_time >= @AfterStart
             AND i.start_time <  @AfterEnd THEN 'Incident'
        END AS Period,
        rs.count_executions,
        rs.avg_cpu_time,
        rs.avg_logical_io_reads
    FROM sys.query_store_runtime_stats AS rs
    JOIN sys.query_store_runtime_stats_interval AS i
        ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE rs.execution_type = 0
      AND ((i.start_time >= @BeforeStart AND i.start_time < @BeforeEnd)
        OR (i.start_time >= @AfterStart  AND i.start_time < @AfterEnd))
)
SELECT
    Period,
    SUM(count_executions) AS CapturedExecutions,
    CAST(SUM(avg_cpu_time * CAST(count_executions AS float)) /
         1000.0 AS decimal(20,1)) AS CapturedTotalCPU_MS,
    CAST(SUM(avg_cpu_time * CAST(count_executions AS float)) /
         NULLIF(SUM(count_executions), 0) / 1000.0
         AS decimal(18,2)) AS CPUPerCapturedExecution_MS,
    CAST(SUM(avg_logical_io_reads * CAST(count_executions AS float)) /
         NULLIF(SUM(count_executions), 0)
         AS decimal(18,1)) AS ReadsPerCapturedExecution
FROM Runs
GROUP BY Period
ORDER BY Period;
```

**How to interpret it:** Suppose captured executions are 72,000 healthy versus 71,500 during the incident, but average captured CPU per execution rises from 14 to 43 ms. The work got more expensive, but query mix may also have changed; this query is a broad screen, not the final root cause.

**Technical caution:** `avg_cpu_time` is in **microseconds**. Query Store metrics are interval aggregates and captured successful executions exclude aborts in this query. Monitor cancellations and errors separately. CPU reported by Query Store does not represent all internal engine or system-process CPU.

#### SQL Script 06 — Identify the specific query whose CPU increased

```sql
/*
CASE 012 - SCRIPT 06
PURPOSE:
  Compare per-query CPU/reads in two windows.
  Rank queries with substantial CPU increase per execution.
SAFETY: READ ONLY.
EDIT: Adjust UTC windows and minimum executions.
*/
DECLARE @B0 datetimeoffset = '2026-11-10T09:00:00+00:00';
DECLARE @B1 datetimeoffset = '2026-11-10T10:00:00+00:00';
DECLARE @A0 datetimeoffset = '2026-11-11T09:00:00+00:00';
DECLARE @A1 datetimeoffset = '2026-11-11T10:00:00+00:00';

WITH PeriodStats AS
(
    SELECT
        p.query_id,
        CASE WHEN i.start_time >= @B0 AND i.start_time < @B1
             THEN 'Before' ELSE 'After' END AS Period,
        SUM(rs.count_executions) AS Executions,
        SUM(rs.avg_cpu_time * CAST(rs.count_executions AS float))
            AS WeightedCPU_US,
        SUM(rs.avg_logical_io_reads *
            CAST(rs.count_executions AS float)) AS WeightedReads
    FROM sys.query_store_plan AS p
    JOIN sys.query_store_runtime_stats AS rs
      ON rs.plan_id = p.plan_id
    JOIN sys.query_store_runtime_stats_interval AS i
      ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE rs.execution_type = 0
      AND ((i.start_time >= @B0 AND i.start_time < @B1)
        OR (i.start_time >= @A0 AND i.start_time < @A1))
    GROUP BY p.query_id,
       CASE WHEN i.start_time >= @B0 AND i.start_time < @B1
            THEN 'Before' ELSE 'After' END
), BeforeAfter AS
(
    SELECT
      query_id,
      MAX(CASE WHEN Period='Before' THEN Executions END) AS BeforeExec,
      MAX(CASE WHEN Period='After' THEN Executions END) AS AfterExec,
      MAX(CASE WHEN Period='Before' THEN WeightedCPU_US /
           NULLIF(Executions,0) END) AS BeforeCPU_US,
      MAX(CASE WHEN Period='After' THEN WeightedCPU_US /
           NULLIF(Executions,0) END) AS AfterCPU_US,
      MAX(CASE WHEN Period='Before' THEN WeightedReads /
           NULLIF(Executions,0) END) AS BeforeReads,
      MAX(CASE WHEN Period='After' THEN WeightedReads /
           NULLIF(Executions,0) END) AS AfterReads
    FROM PeriodStats
    GROUP BY query_id
)
SELECT TOP (20)
    q.query_id,
    b.BeforeExec,
    b.AfterExec,
    CAST(b.BeforeCPU_US / 1000.0 AS decimal(18,2)) AS BeforeCPU_MS,
    CAST(b.AfterCPU_US / 1000.0 AS decimal(18,2)) AS AfterCPU_MS,
    CAST(b.AfterCPU_US / NULLIF(b.BeforeCPU_US,0)
         AS decimal(18,2)) AS CPUMultiplier,
    CAST(b.BeforeReads AS decimal(18,0)) AS BeforeReads,
    CAST(b.AfterReads AS decimal(18,0)) AS AfterReads,
    LEFT(qt.query_sql_text, 800) AS SQLText
FROM BeforeAfter AS b
JOIN sys.query_store_query AS q ON q.query_id = b.query_id
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE b.BeforeExec >= 10
  AND b.AfterExec >= 10
  AND b.BeforeCPU_US > 0
ORDER BY (b.AfterCPU_US - b.BeforeCPU_US) DESC;
```

**Worked interpretation:** Query 1832 runs about 18,000 times in either window. It rises from 12 ms to 91 ms CPU/execution and from 460 to 39,800 reads/execution. Start with this query rather than tuning the whole server.

**Caveat:** A query can look expensive because its parameters now retrieve much more data. Compare representative parameter values and data distributions before attributing the entire increase to a bad plan.

---

### 9. Step 6 — Find Out Whether the Execution Plan Changed

#### SQL Script 07 — Compare Query Store plans for the suspect query

```sql
/*
CASE 012 - SCRIPT 07
PURPOSE:
  Compare plans for one Query Store query_id.
SAFETY: READ ONLY.
REPLACE @QueryId with your confirmed query_id.
NOTE: These are aggregate metrics for the last 48 hours.
*/
DECLARE @QueryId bigint = 1832;

SELECT
    p.query_id,
    p.plan_id,
    p.is_parallel_plan,
    p.is_forced_plan,
    p.force_failure_count,
    p.last_force_failure_reason_desc,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_cpu_time * CAST(rs.count_executions AS float)) /
         NULLIF(SUM(rs.count_executions),0) / 1000.0
         AS decimal(18,2)) AS AvgCPU_MS,
    CAST(SUM(rs.avg_logical_io_reads *
         CAST(rs.count_executions AS float)) /
         NULLIF(SUM(rs.count_executions),0)
         AS decimal(18,1)) AS AvgLogicalReads,
    MIN(i.start_time) AS FirstCapturedInterval,
    MAX(i.end_time) AS LastCapturedInterval
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
    ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryId
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR, -48, SYSUTCDATETIME())
GROUP BY p.query_id, p.plan_id, p.is_parallel_plan,
         p.is_forced_plan, p.force_failure_count,
         p.last_force_failure_reason_desc
ORDER BY AvgCPU_MS DESC;
```

#### Illustrative plan comparison

| Metric | Plan 710 (healthy) | Plan 742 (incident) |
|---|---:|---:|
| Avg CPU/execution | 12 ms | 91 ms |
| Avg logical reads | 460 | 39,800 |
| Typical strategy | Selective index access | Large scan + hash/sort |
| Execution frequency | ~18,000/hr | ~18,000/hr |

A plan change is a serious lead—but compare equivalent parameters, statistics and the actual plan in a nonproduction test. Query Store's stored plan is generally compiled plan information, not a complete actual-runtime execution trace.

#### SQL Script 08 — Retrieve the captured plan XML

```sql
/*
CASE 012 - SCRIPT 08
PURPOSE:
  Open the plan in SSMS and examine:
  - scans vs seeks and estimated row counts
  - joins, sorts and hash operators
  - implicit conversions and missing-index warnings
  - parameter compiled values and parallelism
SAFETY: READ ONLY.
*/
DECLARE @QueryId bigint = 1832;
SELECT
    plan_id,
    TRY_CONVERT(xml, query_plan) AS QueryPlanXML
FROM sys.query_store_plan
WHERE query_id = @QueryId
ORDER BY plan_id;
```

**Look for:** a selective index seek replaced by a scan; row-estimation errors; large sorts/hash joins; a new join order; increased degree of parallelism; or parameter sensitivity. Check the *same query and parameter class*, not just total estimated plan cost.

---

### 10. Step 7 — Investigate Compilation and Recompilation Overhead

What if the query plans look reasonable but SQL Server still burns CPU? Perhaps SQL Server is spending more time **planning** than **running**.

#### SQL Script 09 — Find expensive Query Store compile activity

```sql
/*
CASE 012 - SCRIPT 09
PURPOSE:
  Find Query Store queries with costly compilation history.
SAFETY: READ ONLY.
CAUTION:
  count_compiles and avg_compile_duration are cumulative
  Query Store metadata, not a per-minute incident counter.
  avg_compile_duration uses MICROSECONDS.
*/
SELECT TOP (25)
    q.query_id,
    q.count_compiles,
    CAST(q.avg_compile_duration / 1000.0
         AS decimal(18,2)) AS AvgCompile_MS,
    CAST(q.last_compile_duration / 1000.0
         AS decimal(18,2)) AS LastCompile_MS,
    q.last_compile_start_time,
    LEFT(qt.query_sql_text, 900) AS SQLText
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
    ON qt.query_text_id = q.query_text_id
WHERE q.count_compiles > 0
ORDER BY q.avg_compile_duration DESC;
```

A query that takes 200 ms to compile and 5 ms to execute can become a major CPU contributor if applications continuously generate new statements rather than reusing parameterized plans. But don't assume all compile duration is CPU: investigate compilation CPU separately if relevant, and correlate **compile rate** with the incident.

#### SQL Script 10 — Look for short-lived cached plans and many ad hoc statements

```sql
/*
CASE 012 - SCRIPT 10
PURPOSE:
  Estimate how much plan cache holds single-use plans.
SAFETY: READ ONLY.
NOTE:
  Single-use plans are not automatically a defect.
  Caching policies, forced parameterization and
  OPTIMIZE FOR AD HOC WORKLOADS need workload-specific review.
*/
SELECT
    objtype,
    cacheobjtype,
    COUNT_BIG(*) AS CachedPlanCount,
    SUM(CASE WHEN usecounts = 1 THEN 1 ELSE 0 END)
        AS SingleUsePlanCount,
    CAST(SUM(CAST(size_in_bytes AS bigint)) / 1048576.0
         AS decimal(18,1)) AS CachedSizeMB
FROM sys.dm_exec_cached_plans
GROUP BY objtype, cacheobjtype
ORDER BY CachedSizeMB DESC;
```

If compilation counters rise and the cache contains many single-use ad hoc plans, ask the developer whether literal values are being embedded into dynamically generated SQL. Proper parameterization can improve reuse *when the statements are genuinely reusable*. It is not a universal fix for highly parameter-sensitive statements.

#### Optional Extended Events approach (no live DDL in this chapter)

A short, carefully scoped `sql_statement_recompile` Extended Events session can report `recompile_cause`, including statistics changes, schema changes and `OPTION (RECOMPILE)`. Event session creation is a change, may require permissions, and should be configured with workload-specific filters and retention. Never enable a broad high-volume event capture without an overhead and storage plan.

---

### 11. Step 8 — Check Statistics and Index Changes Before Rewriting SQL

#### SQL Script 11 — Inspect modification levels for relevant statistics

```sql
/*
CASE 012 - SCRIPT 11
PURPOSE:
  Inspect statistics on an implicated table.
SAFETY: READ ONLY.
REPLACE dbo.SalesOrders with the actual table.
NOTE: Modification count is not proof that a stat is stale.
*/
SELECT
    s.name AS StatisticsName,
    s.auto_created,
    s.user_created,
    p.last_updated,
    p.rows,
    p.rows_sampled,
    p.modification_counter
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(
    s.object_id, s.stats_id) AS p
WHERE s.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY p.modification_counter DESC;
```

Look for statistics that no longer represent the data distribution used by the regressed plan. If an update is justified, update **specific statistics** under controlled testing and verify the new plan; avoid a blind database-wide maintenance burst in the middle of an incident.

#### SQL Script 12 — Review existing indexes (don't add one blindly)

```sql
/*
CASE 012 - SCRIPT 12
PURPOSE:
  Inspect key and included columns on the affected table.
SAFETY: READ ONLY.
*/
SELECT
    i.name AS IndexName,
    i.type_desc,
    i.is_disabled,
    ic.key_ordinal,
    ic.is_included_column,
    c.name AS ColumnName
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
    ON ic.object_id = i.object_id
   AND ic.index_id = i.index_id
JOIN sys.columns AS c
    ON c.object_id = ic.object_id
   AND c.column_id = ic.column_id
WHERE i.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id, ic.is_included_column, ic.key_ordinal;
```

If the query now scans an enormous date range because a predicate uses a conversion or because an appropriate index is missing, test a targeted rewrite or index in staging. Measure the impact on INSERT/UPDATE/DELETE operations as well as SELECT.

---

### 12. Step 9 — Example of a Permanent Query Correction

Imagine the developer introduced a new search function that converts `OrderDate` to a string, and Query Store shows logical reads jumping at exactly that deployment.

#### SQL Script 13 — Costly pattern to inspect (staging only)

```sql
/*
CASE 012 - SCRIPT 13
PURPOSE: Illustrate a possible non-SARGable predicate.
SAFETY: SELECT only, but potentially expensive.
RUN IN: staging with representative indexed data.
*/
DECLARE @OrderDay char(10) = '2026-11-15';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrderCount
FROM dbo.SalesOrders
WHERE CONVERT(char(10), OrderDate, 120) = @OrderDay;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

#### SQL Script 14 — Candidate typed half-open range

```sql
/*
CASE 012 - SCRIPT 14
PURPOSE:
  Offer a range predicate that may use an ordered date index.
SAFETY: SELECT only; benchmark in staging.
ASSUMPTION: OrderDate and the boundaries use the same time zone.
CHECK: results, end-of-day, DST, reads, CPU, index choice.
*/
DECLARE @StartDate datetime2(3) = '2026-11-15T00:00:00';
DECLARE @EndExclusive datetime2(3) = '2026-11-16T00:00:00';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT COUNT_BIG(*) AS OrderCount
FROM dbo.SalesOrders
WHERE OrderDate >= @StartDate
  AND OrderDate <  @EndExclusive;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**Why this is better in the right circumstances:** SQL Server may be able to use index range access instead of evaluating a text conversion for a large portion of the table. It is **not** guaranteed to seek—nonselective ranges, index coverage and data distribution all matter. Preserve results and date/time semantics.

**Our case's plausible conclusion:** The application still runs 1,190 orders per minute, but the previously efficient query now performs far more logical reads for every order. The release did not increase volume; it increased work per request.

---

### 13. Step 10 — Choose a Safe Production Mitigation

Sometimes you cannot immediately redeploy a SQL correction. If the problem is a verified execution-plan regression and Query Store still contains a proven good plan, carefully scoped **plan forcing** can be an interim option.

#### SQL Script 15 — Optional temporary plan forcing (DISABLED)

```sql
/*
CASE 012 - SCRIPT 15
PURPOSE: Show approved temporary Query Store plan forcing.
STATUS: INTENTIONALLY COMMENTED OUT. CHANGES BEHAVIOR.
PREREQUISITES:
  - Confirm query_id and plan_id belong together.
  - Compare real parameter distributions and workload.
  - Record change approval, owner, start time and rollback.
  - Monitor forced-plan failure reasons and CPU/read metrics.
  - Ensure forcing is supported on the target database.
*/

/*
EXEC sys.sp_query_store_force_plan
    @query_id = 1832,
    @plan_id = 710;
*/

/*
ROLLBACK: STOP FORCING WHEN APPROVED/NEEDED.

EXEC sys.sp_query_store_unforce_plan
    @query_id = 1832,
    @plan_id = 710;
*/
```

**Warning:** Plan forcing is an optimizer directive, not a guarantee of identical or consistently good performance. Watch the plan forcing failure status, high-volume parameter values, and relevant workloads. A compatible application rollback or pausing a confirmed runaway scheduled batch may be safer in some incidents. Never blindly disable statistics updates or clear the entire plan cache.

#### SQL Script 16 — Monitor the forcing state (read-only)

```sql
/*
CASE 012 - SCRIPT 16
PURPOSE:
  Check whether plan forcing is flagged and whether
  the optimizer has reported forcing failures.
SAFETY: READ ONLY.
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

---

### 14. Alternative Branch — What If SQL Queries Are Not Using the CPU?

The investigation should *not* automatically stop at query plans.

#### A. SQL process CPU vs host CPU

- If host CPU is high but SQL process CPU is modest, check other software, VM neighbors, scheduled security scans and OS activity.
- If SQL process CPU is high but Query Store's captured query CPU does not explain the rise, examine compilation, engine/background tasks, Query Store coverage, monitoring/trace overhead, and activity in other databases.
- If a virtual machine is being throttled or contended by the hosting environment, application duration can worsen even without an inefficient query.

#### B. Azure SQL Database

#### SQL Script 17 — Azure SQL Database recent utilization

```sql
/*
CASE 012 - SCRIPT 17
PLATFORM: Azure SQL Database ONLY.
PURPOSE:
  Review recent service-tier CPU, data I/O, log I/O and
  worker usage to see whether the database is hitting limits.
SAFETY: READ ONLY.
DO NOT run on Azure SQL Managed Instance.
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

These values reflect **percentage of the service-tier limits**, not the same definition as a physical Windows Server CPU percentage. Correlate service limit changes and vCore/DTU changes with the incident.

#### C. Azure SQL Managed Instance

#### SQL Script 18 — Managed Instance utilization

```sql
/*
CASE 012 - SCRIPT 18
PLATFORM: Azure SQL Managed Instance ONLY.
PURPOSE: Inspect instance CPU utilization history.
SAFETY: READ ONLY.
CAUTION: Data reporting can have a collection/update delay.
*/
SELECT TOP (60)
    end_time,
    avg_cpu_percent,
    virtual_core_count,
    sku
FROM sys.server_resource_stats
ORDER BY end_time DESC;
```

In either Azure service, look for a change in the workload or service tier before automatically scaling. Scaling may buy time for a saturated service but does not replace fixing excess CPU per execution.

---

### 15. Diagnosing the Result: Decision Table for the DBA

| Observation | More likely explanation | Next safe action |
|---|---|---|
| Calls/min flat, CPU/query up, reads/query up | Query doing more work | Compare Query Store plan IDs, predicates and rows |
| Calls/min flat, CPU/query up, reads similar | More computation, different joins or row processing | Examine actual plan, scalar functions, parameter values |
| Calls/min flat, compile rate surges | Compilation overhead | Inspect ad hoc SQL, plan reuse, XE recompile causes |
| Query text unchanged, plan ID changed | Plan regression or parameter sensitivity | Compare plan history and representative parameters |
| Plan same, total CPU up | Query mix, parameters, more row processing or external CPU | Verify per-endpoint and per-parameter data, OS/VM CPU |
| Host CPU high, SQL process CPU modest | External software / host contention | Investigate OS and infrastructure |
| Azure CPU near service-tier limit | Cloud compute saturation | Optimize expensive queries, consider justified scaling |
| Elapsed time rises but CPU/query flat | Waiting, not CPU execution | Check locks, memory, I/O, workers and app/network |

---

### 16. Verify: Is CPU per Request Back to Normal?

We will not close the incident merely because the CPU dashboard turns green. Verify the **same volume and comparable query mix** under the same business conditions.

#### SQL Script 19 — Before/after metrics for one specific Query Store query

```sql
/*
CASE 012 - SCRIPT 19
PURPOSE:
  Compare CPU/execution, reads/execution and count for one
  query across two selected periods in the affected database.
SAFETY: READ ONLY.
EDIT: Query ID and UTC time windows.
*/
DECLARE @QueryId bigint = 1832;
DECLARE @B0 datetimeoffset = '2026-11-10T09:00:00+00:00';
DECLARE @B1 datetimeoffset = '2026-11-10T10:00:00+00:00';
-- Example: approved fix deployed before 2026-11-12 09:00 UTC.
DECLARE @A0 datetimeoffset = '2026-11-12T09:00:00+00:00';
DECLARE @A1 datetimeoffset = '2026-11-12T10:00:00+00:00';

WITH SourceData AS
(
    SELECT
        CASE WHEN i.start_time >= @B0 AND i.start_time < @B1
             THEN 'Baseline' ELSE 'AfterCorrection' END AS Period,
        rs.count_executions,
        rs.avg_cpu_time,
        rs.avg_duration,
        rs.avg_logical_io_reads
    FROM sys.query_store_plan AS p
    JOIN sys.query_store_runtime_stats AS rs
      ON rs.plan_id = p.plan_id
    JOIN sys.query_store_runtime_stats_interval AS i
      ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE p.query_id = @QueryId
      AND rs.execution_type = 0
      AND ((i.start_time >= @B0 AND i.start_time < @B1)
        OR (i.start_time >= @A0 AND i.start_time < @A1))
)
SELECT
    Period,
    SUM(count_executions) AS Executions,
    CAST(SUM(avg_cpu_time * CAST(count_executions AS float)) /
         NULLIF(SUM(count_executions),0) / 1000.0
         AS decimal(18,2)) AS AvgCPU_MS,
    CAST(SUM(avg_duration * CAST(count_executions AS float)) /
         NULLIF(SUM(count_executions),0) / 1000.0
         AS decimal(18,2)) AS AvgDuration_MS,
    CAST(SUM(avg_logical_io_reads *
         CAST(count_executions AS float)) /
         NULLIF(SUM(count_executions),0)
         AS decimal(18,1)) AS AvgLogicalReads
FROM SourceData
GROUP BY Period
ORDER BY Period;
```

**Important editor's note:** The sample window names are placeholders. Set `@A0` and `@A1` to a time **after the actual correction**. A DBA must never accidentally compare two pre-fix windows and report the result as an improvement.

#### Illustrative verification

| KPI | Healthy baseline | During incident | After correction |
|---|---:|---:|---:|
| Order volume/min | 1,200 | 1,190 | 1,205 |
| SQL CPU utilization | 36% | 91% | 39% |
| Affected query CPU/execution | 12 ms | 91 ms | 13 ms |
| Affected query logical reads | 460 | 39,800 | 510 |
| API p95 latency | 220 ms | 2,900 ms | 245 ms |
| Error/timeout rate | 0.2% | 7.1% | 0.2% |

*All results are fictional.*

The corrected query now does roughly the same amount of work as before. CPU fell **without suppressing workload**. This is a much stronger conclusion than "CPU is below 50% now."

#### Checklist before closing the incident

- [ ] Incident start and release/maintenance times documented in UTC.
- [ ] Business requests, SQL batches, and query executions clearly distinguished.
- [ ] Host CPU and SQL process CPU compared, or cloud resource metrics checked.
- [ ] Compilations/sec and recompilations/sec calculated as **deltas**.
- [ ] Query Store CPU/query, reads/query, plan IDs compared by matching windows.
- [ ] Parameter classes and application query mix tested.
- [ ] Read and write transactions verified for correctness and performance.
- [ ] Temporary plan forcing removed when no longer needed (or tracked with owner/expiry).
- [ ] Peak-period p95, throughput, errors, waits and capacity headroom checked.
- [ ] Monitoring alert thresholds and rollback conditions recorded.

---

### 17. Hands-On Training Lab — Reproduce More CPU without More Calls

**Run in a nonproduction training database only.** The purpose is to compare two statements that run the same number of times but perform different amounts of work.

#### Lab setup (adapt to an existing sample table)

Use a nonproduction `dbo.SalesOrders` table with meaningful data volume, `OrderDate`, `OrderID` and an appropriate date index. Do not create a large dataset or run repeated scans in production merely to illustrate the exercise.

#### Lab A — Record a baseline

Run the **typed date-range query** from Script 14 ten times with a representative date. Record median duration, CPU and logical reads using `STATISTICS IO` and `STATISTICS TIME`. Keep the parameters and plan instrumentation identical.

#### Lab B — Measure an inefficient form

Run Script 13 ten times against the same data. Compare CPU/execution, logical reads and plan shape. Do not assume the conversion version must lose on every dataset; observe whether it does.

#### Lab C — Explain the finding

If the first version uses 15 ms of CPU while the second uses 120 ms, with both called 10,000 times/hour, the estimated query CPU becomes:

- 10,000 × 15 ms = 150 seconds of CPU per hour.
- 10,000 × 120 ms = 1,200 seconds of CPU per hour.

No growth in call volume is needed to create the extra 1,050 CPU-seconds/hour. On a machine with multiple CPUs, CPU-seconds aggregate across cores; they are not identical to wall-clock duration.

#### Lab D — Understand alternate outcomes

If both forms have similar reads and CPU, check parameter values, index coverage, optimizer transformations, and compilation instead. The lesson is **measure first**, not "always rewrite every expression."

---

### 18. One-Page Emergency DBA Quick-Fix Card

#### Symptom

SQL Server CPU jumps from normal into the 85–100% range, but completed orders and database request rate stay almost flat.

#### First five minutes

1. Confirm **host vs SQL process** CPU, UTC incident time and business impact.
2. Sample **Batch Requests/sec / Compilations/sec / Re-Compilations/sec** properly using deltas; compare to baseline.
3. Use **active requests** to identify currently expensive CPU users.
4. Use **Query Store** to find queries with higher CPU per execution or more reads after the spike.
5. Compare **plan IDs, parameter values, query mix and compile history** before choosing a fix.

#### Decision

- **CPU/query increased, reads increased?** Investigate plans, joins, predicates and indexing.
- **Compile rate increased?** Investigate plan reuse, ad hoc text and recompilation causes.
- **SQL process CPU did not increase?** Investigate OS/VM/external consumers.
- **Azure resource limit reached?** Tune workload; scale only with measured justification.
- **Known-good plan confirmed?** Consider approved, temporary Query Store plan forcing, with rollback and monitoring.

#### Never do this reflexively

`DBCC FREEPROCCACHE`, blanket index rebuilds, instance-wide `MAXDOP` changes, restart, disabling automatic statistics, or killing sessions without ownership and impact analysis.

#### Closure evidence

Demonstrate recovered CPU **per request**, business throughput, p95 latency, reads, errors, waits and write correctness at comparable load. Preserve graphs, scripts/results, action log and rollback documentation.

---

### 19. Instructor's Closing Story — Don't Buy a Bigger Engine for a Flat Tire

Back in our Wednesday incident, the sales team was right: the number of orders hardly changed. The database team was also right: SQL Server really was burning CPU.

Both facts could be true because a new execution plan made the same order lookup far more expensive. Once the team measured per-query CPU and logical reads, the solution stopped being a guessing game. They corrected the offending SQL and tested it with realistic parameters. CPU returned close to normal, orders kept flowing, and the server didn't need a restart.

That is the difference between reacting to a red performance graph and solving the problem professionally.

> **Final lesson: Same number of requests does not mean same amount of SQL work. Follow CPU per execution, not only CPU percentage.**

---

#### Author / Editorial Notes

This is an educational training chapter (revised editorial edition). Examples, object names, query IDs, plan IDs and measurements are illustrative. Queries and platform support should be validated against the target SQL Server build and actual schema before use in production. The commented plan-forcing command is a teaching example, not a recommendation to change live systems without approval. No standalone "Microsoft Learn references" section is included, consistent with this series' format.


---


---

## Case 013 — Unexpected Table Scans Consume Excessive CPU {#case-013}


> **Case promise:** By the end of this chapter, you will know how to find a query that reads far more rows than it returns, determine whether a table or index scan is actually harmful, test a properly designed index or query rewrite, and prove the improvement without sacrificing write performance.

> **Safety convention:** Unless otherwise stated, investigative scripts are read-only. Example table and column names must be adapted to your environment. Avoid running deliberately expensive test queries against production. All example measurements and incident dialogue are fictional training material, not claims about an actual customer.

---

### 1. The 11:10 AM mystery — We asked for 50 orders. Why did SQL Server read millions?

It's Tuesday morning. The operations team is busy, the sales application is busy, and the DBA has a fresh cup of coffee that has barely reached drinking temperature.

Then the familiar message arrives:

> **Application Support:** “The Open Orders screen is slow again. It should display 50 recent orders for one customer, but it takes six seconds. The server CPU is at 88%.”
>
> **Developer:** “The query only returns 50 rows. Is SQL Server having a problem?”
>
> **DBA:** “Let's see how many rows SQL Server examines to find those 50.”

That last question is the key. The result set can be tiny while the amount of work is enormous.

#### The training incident at a glance

| Measure | Healthy expectation | Incident observation |
|---|---:|---:|
| Open Orders page p95 | 220 ms | 6.4 seconds |
| SQL Server CPU | 34% | 88% |
| Rows returned by the query | 50 | 50 |
| Approximate rows in `dbo.SalesOrders` | 18 million | 18 million |
| Query logical reads | ~65 | ~148,000 |
| Current access pattern | Targeted access expected | Large scan observed |

*Illustrative numbers, not a benchmark or guaranteed result.*

The screen is not asking for all 18 million orders. It is asking for one customer's recent pending orders. So why is SQL Server doing so much work?

**Instructor's note:** This case is different from Case 009. In Case 009, a date-filter expression got in the way of efficient index access. Here, the larger question is whether the available indexes and query shape support a selective customer-and-status search—and whether a scan is genuinely the wrong choice.

---

### 2. Basic discussion — An Index Scan is not automatically a mistake

Imagine a large warehouse. You ask a warehouse worker for the latest 50 pending orders belonging to a single customer. A well-organized system may allow the worker to walk straight to that customer's section, find the pending orders, and pick the newest 50.

But what if the warehouse is organized only by delivery date? The worker may have to walk past thousands of unrelated customers' orders to discover 50 matches.

SQL Server faces the same question: **Does the available access path match the question the application is asking?**

#### The four ideas to understand first

1. **Table scan / clustered index scan:** Reads rows from a table or clustered structure to find matches. It can be perfectly reasonable when a query genuinely needs a large proportion of the rows.
2. **Index scan:** Reads all or part of an index. An index scan may still be efficient if the index is narrow or the requested range is broad.
3. **Index seek:** Navigates to relevant key values in a B-tree index. This often helps selective searches but does not guarantee low cost; a seek can still read many rows or cause many lookups.
4. **Residual predicate:** An additional condition evaluated after the access method retrieves candidate rows. A seek can look impressive in the plan but still read far more rows than it returns.

**Field note:** Never diagnose a performance problem by simply searching a plan for the word `Scan`. Diagnose the **work performed**, **rows actually read**, **CPU used**, **estimated-versus-actual cardinality**, **latency**, and **business result**.

#### Our working example

Assume the application needs:

- One customer, `CustomerID = 12488`.
- Orders whose status is `Pending`.
- The 50 newest orders.
- Only the order ID, timestamp, status, and amount.

The application query is:

```sql
/* The production query shape used in this case. */
DECLARE @CustomerID int = 12488;
DECLARE @Status varchar(20) = 'Pending';

SELECT TOP (50)
    OrderID,
    OrderDate,
    Status,
    TotalAmount
FROM dbo.SalesOrders
WHERE CustomerID = @CustomerID
  AND Status = @Status
ORDER BY OrderDate DESC, OrderID DESC;
```

Suppose the table has a clustered key on `OrderID` and a nonclustered index on `OrderDate`. Neither index begins with `CustomerID` and `Status`. The optimizer may scan to find the requested orders, particularly if it estimates that doing so is cheaper than other alternatives. The observed plan, not this description alone, must prove the choice.

---

### 3. The six-stage DBA troubleshooting route

| Stage | DBA question | Evidence or action |
|---|---|---|
| 1. Confirm | Is the problem query-specific and repeatable? | Endpoint p95, start time, affected users, releases, baseline |
| 2. Collect | Which statements use the most CPU and reads? | Active requests, cached plans, Query Store |
| 3. Isolate | Is the scan wasteful, and why? | Actual plan, rows read/returned, selectivity, stats, index keys |
| 4. Mitigate | Can we lower the immediate damage safely? | Approved report throttling or scheduling change |
| 5. Correct | What is the smallest durable design fix? | Query projection/predicates, targeted index, statistics, alternatives |
| 6. Verify | Did read performance improve without hurting writes? | CPU, reads, p95, throughput, DML benchmark, rollback readiness |

---

### 4. Step 1 — Identify the environment and incident time

Before querying DMVs, confirm that you are connected to the right database and note the capture time. This sounds ordinary—until somebody runs the perfect diagnostic script against the wrong production instance.

#### SQL Script 01 — Environment and timing

```sql
/*
CASE 013 - SCRIPT 01
PURPOSE: Document the database and engine environment.
SAFETY: READ-ONLY.
PLATFORMS: SQL Server, Azure SQL Database, Managed Instance.
*/
SELECT
    SYSUTCDATETIME() AS CaptureTimeUTC,
    DB_NAME() AS DatabaseName,
    SERVERPROPERTY('ProductVersion') AS ProductVersion,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

**What to record:** incident start, current UTC time, application or endpoint name, release ID, p95 latency, request rate, concurrency, CPU, and whether the problem affects only this query or several services.

**Platform note:** Ordinary SQL Server hosted on an Azure VM still reports as SQL Server. `EngineEdition` alone does not prove whether a regular instance is installed on-premises or in a VM.

---

### 5. Step 2 — Find active requests consuming CPU and logical reads

When the performance alert is still active, start with a live snapshot. We want to answer: *Which sessions are doing expensive work right now?*

#### SQL Script 02 — Live CPU and read consumers

```sql
/*
CASE 013 - SCRIPT 02
PURPOSE: Find expensive active user requests.
SAFETY: READ-ONLY.
PERMISSIONS: Suitable server/database performance-state visibility.
NOTE: Azure SQL Database typically exposes database-scoped visibility.
CPU_MS is cumulative CPU time, NOT a CPU percentage.
*/
SELECT TOP (20)
    r.session_id,
    DB_NAME(r.database_id) AS DatabaseName,
    s.program_name,
    r.status,
    r.cpu_time AS CPU_MS,
    r.total_elapsed_time AS Elapsed_MS,
    r.logical_reads,
    r.reads AS PhysicalReads,
    r.wait_type,
    r.blocking_session_id
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s
  ON s.session_id = r.session_id
WHERE s.is_user_process = 1
  AND r.session_id <> @@SPID
ORDER BY r.logical_reads DESC;
```

**Example output:**

| Session | Program | CPU ms | Logical reads | Wait |
|---:|---|---:|---:|---|
| 81 | OrderAPI | 6,150 | 2,380,000 | NULL |
| 92 | OrderAPI | 4,700 | 1,760,000 | SOS_SCHEDULER_YIELD |
| 108 | AccountingApp | 28 | 400 | NULL |

These numbers point us toward the OrderAPI requests. But a snapshot has limitations: short requests that already completed will not appear. Also, `SOS_SCHEDULER_YIELD` alone is not proof of a bad scan.

**Next move:** Use cached statistics or Query Store to discover which statement consumes the most resources over repeated executions.

---

### 6. Step 3 — Rank the cached statements by CPU and reads

A query that takes 300 milliseconds but runs 1,000 times a minute can be more important than a 10-second report that runs once each night. We therefore need both **total work** and **average work per execution**.

#### SQL Script 03 — Find expensive cached SQL statements

```sql
/*
CASE 013 - SCRIPT 03
PURPOSE: Rank cached statements by cumulative logical reads.
SAFETY: READ-ONLY.

IMPORTANT:
- Worker/elapsed times are in microseconds; divide by 1000 for ms.
- Statistics are cumulative since the plan entered cache.
- Plan eviction/recompile/restart resets this history.
- Text can contain sensitive parameters or business data;
  handle captured diagnostics according to policy.
*/
SELECT TOP (20)
    qs.query_hash,
    qs.execution_count,
    CAST(qs.total_worker_time / 1000.0 AS decimal(19,1))
        AS TotalCPU_MS,
    CAST(qs.total_worker_time / 1000.0 /
         NULLIF(qs.execution_count,0) AS decimal(19,2))
        AS AvgCPU_MS,
    CAST(qs.total_logical_reads * 1.0 /
         NULLIF(qs.execution_count,0) AS decimal(19,1))
        AS AvgLogicalReads,
    qs.last_execution_time,
    LEFT(
        SUBSTRING(
            st.text,
            (qs.statement_start_offset / 2) + 1,
            ((CASE WHEN qs.statement_end_offset = -1
                   THEN DATALENGTH(st.text)
                   ELSE qs.statement_end_offset END
              - qs.statement_start_offset) / 2) + 1
        ), 1500
    ) AS StatementText
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
ORDER BY qs.total_logical_reads DESC;
```

#### How to read this output

| Statement | Executions | Avg CPU | Avg logical reads |
|---|---:|---:|---:|
| Customer Open Orders | 44,000 | 215 ms | 148,000 |
| Order by primary key | 170,000 | 1 ms | 4 |
| End-of-day summary | 8 | 900 ms | 420,000 |

The summary has the highest reads per call, but it runs only eight times. The Open Orders statement repeatedly scans a large structure and may therefore consume much more total work.

**Field note:** Don't focus solely on “Top 10 slowest queries.” Investigate the statements that consume the most total CPU and total logical reads during the incident period.

---

### 7. Step 4 — Locate the same query in Query Store

Cached-plan statistics can disappear after eviction or restart. Query Store can preserve historical plans and runtime measurements, making it useful for before/after comparisons.

#### SQL Script 04 — Find the affected Query Store query ID

```sql
/*
CASE 013 - SCRIPT 04
PURPOSE: Find the Open Orders statement in Query Store.
SAFETY: READ-ONLY.
RUN IN: The affected user database.
REQUIRES: Query Store enabled and capturing the statement.
*/
DECLARE @SearchText nvarchar(200) = N'%dbo.SalesOrders%';

SELECT TOP (30)
    q.query_id,
    q.query_hash,
    q.object_id,
    LEFT(qt.query_sql_text, 1200) AS QueryText
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt
  ON q.query_text_id = qt.query_text_id
WHERE qt.query_sql_text LIKE @SearchText
ORDER BY q.query_id DESC;
```

Several query IDs may have similar text. Confirm the right statement by comparing its predicate, application context, and timing. If Query Store has no entry, check whether capture is enabled or filtered before concluding the query is absent.

#### SQL Script 05 — Compare Query Store plans and average resource use

```sql
/*
CASE 013 - SCRIPT 05
PURPOSE: Compare plans for one confirmed query over 24 hours.
SAFETY: READ-ONLY.
Run in the database containing the Query Store query.
Replace the sample query ID before running.

Query Store CPU/duration: microseconds -> divide by 1000 for ms.
Query Store logical read counts: pages per execution.
Means are weighted by execution count.
*/
DECLARE @QueryID bigint = 1832;

SELECT
    p.plan_id,
    p.is_forced_plan,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
        / NULLIF(SUM(rs.count_executions),0) / 1000.0
        AS decimal(19,2)) AS AvgCPU_MS,
    CAST(SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions),0) / 1000.0
        AS decimal(19,2)) AS AvgDuration_MS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
        / NULLIF(SUM(rs.count_executions),0)
        AS decimal(19,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
  ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryID
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(HOUR,-24,SYSDATETIMEOFFSET())
GROUP BY p.plan_id, p.is_forced_plan
ORDER BY AvgLogicalReadPages DESC;
```

**Interpretation:** If one plan consistently reads far more pages for comparable parameter values, investigate why. But if the more expensive plan handled much larger customers, the plan alone may not be to blame.

**Time-window caution:** Query Store groups execution statistics into intervals. Grouping them by plan here summarizes the last 24 hours; it does not tell you exactly when each individual execution ran. Use intervals for a precise incident timeline.

---

### 8. Step 5 — Inspect table size and existing indexes

Our case concerns a table that has grown to 18 million orders. Let's check the approximate row count without launching an unnecessarily costly exact count.

#### SQL Script 06 — Estimate row count using metadata

```sql
/*
CASE 013 - SCRIPT 06
PURPOSE: Approximate row count for the target table.
SAFETY: READ-ONLY.
INDEX 0 = heap, INDEX 1 = clustered rowstore index.
Use one of these to avoid double-counting nonclustered indexes.
*/
SELECT
    OBJECT_SCHEMA_NAME(object_id) AS SchemaName,
    OBJECT_NAME(object_id) AS TableName,
    SUM(row_count) AS ApproxRows
FROM sys.dm_db_partition_stats
WHERE object_id = OBJECT_ID(N'dbo.SalesOrders')
  AND index_id IN (0,1)
GROUP BY object_id;
```

#### SQL Script 07 — Read index keys and included columns

```sql
/*
CASE 013 - SCRIPT 07
PURPOSE: Review existing indexes on dbo.SalesOrders.
SAFETY: READ-ONLY.
Check key order and included columns before proposing a new index.
*/
SELECT
    i.index_id,
    i.name AS IndexName,
    i.type_desc,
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
ORDER BY i.index_id,
         ic.is_included_column,
         ic.key_ordinal,
         ic.index_column_id;
```

Suppose you find these indexes:

- `PK_SalesOrders` on `(OrderID)`.
- `IX_SalesOrders_OrderDate` on `(OrderDate)`.

Neither begins with `CustomerID, Status`. This is a plausible reason the order screen scans more data than necessary. But we still need to inspect the actual execution plan and verify the data selectivity.

**Important:** A nonclustered index on `OrderDate` is not necessarily useless; it may be essential for other reports. Don't drop or replace it just because this one query needs a different access path.

---

### 9. Step 6 — Measure the original query in staging

Use `SET STATISTICS IO` and `SET STATISTICS TIME` to measure what a representative query actually does. `STATISTICS IO` displays page-read counts in the Messages pane. It does **not** mean “scan count = number of scanned rows.”

#### SQL Script 08 — Controlled workload benchmark

```sql
/*
CASE 013 - SCRIPT 08
PURPOSE: Benchmark the problematic Open Orders query.
SAFETY: Read-only SQL, but potentially heavy.
RUN IN: Representative nonproduction database.
ASSUMED SCHEMA:
  OrderID bigint, CustomerID int, Status varchar(20),
  OrderDate datetime2, TotalAmount decimal(19,4).

Match @Status and @CustomerID types to actual column types.
Use the SAME values for the before and after index test.
*/
DECLARE @CustomerID int = 12488;
DECLARE @Status varchar(20) = 'Pending';

SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT TOP (50)
    OrderID, OrderDate, Status, TotalAmount
FROM dbo.SalesOrders
WHERE CustomerID = @CustomerID
  AND Status = @Status
ORDER BY OrderDate DESC, OrderID DESC;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

#### Illustrative STATISTICS IO result

```text
Table 'SalesOrders'. Scan count 1, logical reads 148000,
physical reads 0, read-ahead reads 0, ...
SQL Server Execution Times: CPU time = 215 ms,
elapsed time = 1350 ms.
```

**What matters:** The query may read 148,000 pages to return 50 orders. At 8 KB per page, that represents about 1.13 GiB worth of logical page accesses, although pages may be revisited or served from memory. This is substantial repeated work if the query executes frequently.

Do not use “scan count 1” as if it means one page was read. The useful signal here is the logical-read total and what the plan says about rows examined.

---

### 10. Step 7 — Look at the actual execution plan, not just the operator name

In SSMS, enable **Include Actual Execution Plan** in a representative test environment and execute the same query and parameters. You can also use the following option when you need XML output.

#### SQL Script 09 — Capture actual plan in staging

```sql
/*
CASE 013 - SCRIPT 09
PURPOSE: Get an ACTUAL execution plan with runtime row counts.
RUN IN: STAGING only unless approved for production analysis.
CAUTION: The query actually executes and may be expensive.
The returned XML can be large; disable this SET option afterward.
*/
DECLARE @CustomerID int = 12488;
DECLARE @Status varchar(20) = 'Pending';

SET STATISTICS XML ON;

SELECT TOP (50)
    OrderID, OrderDate, Status, TotalAmount
FROM dbo.SalesOrders
WHERE CustomerID = @CustomerID
  AND Status = @Status
ORDER BY OrderDate DESC, OrderID DESC;

SET STATISTICS XML OFF;
```

#### What to inspect in the plan

| Plan property | The question it answers |
|---|---|
| Physical operator | Did SQL Server scan, seek, sort, or look up rows? |
| **Actual Rows** | How many rows reached the next operator? |
| **Actual Rows Read** (when available) | How many rows did this access operator examine? |
| Estimated Number of Rows | What did the optimizer predict? |
| Seek Predicates | Which key conditions narrow the access range? |
| Predicate / residual filter | Which additional conditions are applied after reading candidates? |
| Ordered / Sort operators | Does the plan need extra sorting to produce newest-first results? |
| Key Lookup count | Is a seemingly efficient seek followed by many random lookups? |

#### Example interpretation

Suppose the plan shows:

- `Clustered Index Scan` on `PK_SalesOrders`.
- `Actual Rows Read = 2,300,000`.
- `Actual Rows = 50` at the final `TOP`.
- A filter that checks both customer and status.

The plan may read millions of candidate rows before it obtains the first 50 matches, depending on ordering and placement of the operators.

**Important nuance:** “Actual Rows Read” is an operator-level measurement; do not assume the number on one operator represents all reads from the entire plan. And not all operators or SQL Server builds expose exactly the same runtime properties.

---

### 11. Step 8 — Determine whether the scan is sensible or harmful

A scan can be cheaper than a seek if the query needs a substantial fraction of the table. For example, a weekly export of almost every order may perform better with a scan than with millions of random key lookups.

Our Open Orders query is different: it returns only the newest 50 rows for one customer and one status.

#### SQL Script 10 — Compare customer selectivity in staging

```sql
/*
CASE 013 - SCRIPT 10
PURPOSE: Understand how selective CustomerID and Status are.
SAFETY: SELECT only, but GROUP BY can scan a large table.
RUN IN: STAGING or on an approved off-peak reporting replica.
For production, prefer existing histograms/telemetry where possible.
*/
SELECT TOP (20)
    CustomerID,
    Status,
    COUNT_BIG(*) AS MatchingOrders
FROM dbo.SalesOrders
GROUP BY CustomerID, Status
ORDER BY MatchingOrders DESC;
```

You might find that a high-volume customer has 350,000 pending orders, while most customers have fewer than 100. That is a very different workload from the one implied by the average customer.

**Decision:** Test both typical and outlier parameter values. A new index that helps only one hand-picked customer is not necessarily an enterprise solution.

#### When NOT to “fix” a scan

- The query legitimately returns a large percentage of the table.
- The scanned index is narrow, sequential, and efficient for the workload.
- A seek alternative generates far more random lookups or CPU.
- The workload is analytic and may benefit from columnstore and batch processing.
- There is no measurable resource or user-facing performance problem.

**Field note:** The goal is not “zero scans.” The goal is the right amount of work for the business operation.

---

### 12. Step 9 — Check statistics before adding another index

Bad cardinality estimates can make a reasonable index look unattractive to the optimizer. Conversely, a genuinely missing selective access path cannot be fixed by updating statistics alone.

#### SQL Script 11 — Inspect statistics freshness and modification counts

```sql
/*
CASE 013 - SCRIPT 11
PURPOSE: Inspect statistics associated with dbo.SalesOrders.
SAFETY: READ-ONLY.
Requires appropriate metadata and performance-state permissions.

last_updated NULL can occur for stats with no histogram/data.
Modification counts are diagnostic signals, not universal thresholds.
*/
SELECT
    s.name AS StatisticsName,
    s.auto_created,
    s.user_created,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter,
    sp.steps AS HistogramSteps
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY sp.modification_counter DESC;
```

If estimates are significantly wrong, investigate data skew, histogram coverage, parameter values, stats changes, and compatibility-level behavior. Updating targeted statistics is a **change**, not a read-only diagnostic action.

#### SQL Script 12 — Optional targeted statistics update (disabled)

```sql
/*
CASE 013 - SCRIPT 12
PURPOSE: Example of a controlled, targeted statistics refresh.
STATUS: INTENTIONALLY DISABLED. DO NOT RUN AS-IS.

First verify the correct statistics object exists and that
stale or unrepresentative statistics caused poor estimates.
Schedule, test, and document regression/rollback procedures.
*/

/*
UPDATE STATISTICS dbo.SalesOrders
    [IX_SalesOrders_OrderDate];
*/
```

**Do not update every statistic or rebuild every index automatically.** Targeted changes make it easier to understand what improved or regressed.

---

### 13. Step 10 — Design a targeted index around the actual query

For this workload, our most promising candidate is a nonclustered index whose leading keys match the equality filters, followed by the required order.

#### SQL Script 13 — Candidate index (disabled until approved)

```sql
/*
CASE 013 - SCRIPT 13
PURPOSE: Support selective customer/status searches
         ordered by newest OrderDate/OrderID first.
STATUS: INTENTIONALLY DISABLED.

BEFORE APPROVAL:
- Check for an existing equivalent index.
- Benchmark multiple customers/statuses.
- Measure additional INSERT/UPDATE/DELETE cost.
- Assess size, logging, build duration, and locking.
- Check CREATE INDEX options supported on your platform/edition.
- Prepare rollback and schedule a change window.
*/

/*
CREATE NONCLUSTERED INDEX IX_SalesOrders_Customer_Status_Date
ON dbo.SalesOrders
(
    CustomerID,
    Status,
    OrderDate DESC,
    OrderID DESC
)
INCLUDE (TotalAmount);
*/
```

#### Why this key order?

- `CustomerID` narrows the search to one customer.
- `Status` narrows it to pending orders.
- `OrderDate DESC, OrderID DESC` supports the requested newest-first sort with stable tie-breaking.
- `TotalAmount` is available without an extra base-table lookup, assuming the index covers all selected columns.

**Important:** This is a candidate design for the demonstrated query, not a universal index to add to every Orders table. In some workloads the existing index could be expanded instead, or a filtered index could be more economical. An index's size and write overhead must be considered.

#### Why not simply add every requested column to the index?

Included columns make an index wider. Wider indexes consume storage and cache, increase logging, and can slow writes. A successful tuning change balances read improvement against those costs.

---

### 14. Step 11 — Benchmark the same query after the approved change

Run SQL Script 08 again with identical inputs after deploying the candidate in staging. Compare the actual plan, logical reads, CPU, and latency.

#### Illustrative before/after result

| Measurement | Before | After targeted index |
|---|---:|---:|
| Rows returned | 50 | 50 |
| Logical reads | 148,000 | 62 |
| Average CPU | 215 ms | 7 ms |
| SQL elapsed time | 1,350 ms | 35 ms |
| Plan access | Large scan | Selective index seek/range |
| Application p95 | 6.4 sec | 260 ms |

*Illustrative only; actual improvement depends on data, parameters, plan choices, concurrency, and infrastructure.*

This is a promising result. But it is **not yet the end of the DBA's job**.

We must confirm the same 50 expected orders appear, that high-volume customers still perform well, and that INSERT and UPDATE throughput has not become worse.

#### SQL Script 14 — Examine index usage and write activity signals

```sql
/*
CASE 013 - SCRIPT 14
PURPOSE: Inspect cumulative index use for a target table.
SAFETY: READ-ONLY.

CAUTIONS:
- Counters reset after restart, detach, and other lifecycle events.
- user_updates is an operation count, not time or byte cost.
- Low seeks does not prove an index is unused or safe to remove.
*/
SELECT
    i.name AS IndexName,
    i.index_id,
    COALESCE(u.user_seeks,0) AS UserSeeks,
    COALESCE(u.user_scans,0) AS UserScans,
    COALESCE(u.user_lookups,0) AS UserLookups,
    COALESCE(u.user_updates,0) AS UserUpdates
FROM sys.indexes AS i
LEFT JOIN sys.dm_db_index_usage_stats AS u
  ON u.database_id = DB_ID()
 AND u.object_id = i.object_id
 AND u.index_id = i.index_id
WHERE i.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id;
```

**What this script cannot tell you:** It does not measure INSERT/UPDATE elapsed time or prove the index is cheap. Benchmark DML transactions directly with a representative write workload and compare log generation, CPU, duration, and blocking.

#### SQL Script 15 — Check Query Store metrics during a defined validation window

```sql
/*
CASE 013 - SCRIPT 15
PURPOSE: Review runtime stats for the affected query after deployment.
SAFETY: READ-ONLY.
Run in the affected database; replace sample ID.
Choose a validation window that matches your change time.
*/
DECLARE @QueryID bigint = 1832;
DECLARE @WindowStart datetimeoffset =
    DATEADD(HOUR,-2,SYSDATETIMEOFFSET());

SELECT
    i.start_time AS IntervalStart,
    p.plan_id,
    SUM(rs.count_executions) AS Executions,
    CAST(SUM(rs.avg_cpu_time * rs.count_executions)
      / NULLIF(SUM(rs.count_executions),0) / 1000.0
      AS decimal(19,2)) AS AvgCPU_MS,
    CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
      / NULLIF(SUM(rs.count_executions),0)
      AS decimal(19,1)) AS AvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs
  ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryID
  AND rs.execution_type = 0
  AND i.start_time >= @WindowStart
GROUP BY i.start_time, p.plan_id
ORDER BY i.start_time;
```

Review intervals before and after the change, keeping request mix and volume comparable. Query Store averages can conceal tail-latency problems, so compare application p95 separately.

---

### 15. Step 12 — Explore missing-index hints without following them blindly

SQL Server may surface missing-index suggestions. These are ideas generated during optimization, **not automatically approved designs**. They do not consolidate duplicate suggestions, and they do not understand every application write pattern.

#### SQL Script 16 — Inspect missing-index suggestions (read-only)

```sql
/*
CASE 013 - SCRIPT 16
PURPOSE: Review missing-index hints affecting the sample table.
SAFETY: READ-ONLY.
Do not implement recommendations without a workload review.
*/
SELECT TOP (15)
    mid.statement AS TableReference,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns,
    migs.user_seeks,
    migs.avg_total_user_cost,
    migs.avg_user_impact
FROM sys.dm_db_missing_index_details AS mid
JOIN sys.dm_db_missing_index_groups AS mig
  ON mig.index_handle = mid.index_handle
JOIN sys.dm_db_missing_index_group_stats AS migs
  ON migs.group_handle = mig.index_group_handle
WHERE mid.database_id = DB_ID()
  AND mid.object_id = OBJECT_ID(N'dbo.SalesOrders')
ORDER BY migs.user_seeks DESC;
```

If the suggestions overlap existing indexes, consolidate them into a coherent design rather than creating several redundant indexes. Reconcile recommendations with the actual query's ORDER BY, covering columns, and write pressure.

---

### 16. Azure SQL Database: check whether scans also hit resource limits

The same logical-read problem can appear in Azure SQL Database, but its impact may be amplified when a workload reaches the service tier's CPU or data-I/O limit.

#### SQL Script 17 — Azure SQL Database resource telemetry

```sql
/*
CASE 013 - SCRIPT 17
PURPOSE: Check recent Azure SQL Database resource pressure.
SAFETY: READ-ONLY.
RUN ON: Azure SQL Database only.
NOT FOR: Azure SQL Managed Instance.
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

**Interpretation:** High `avg_cpu_percent` during the scans suggests the database may be near its CPU limit. High `avg_data_io_percent` suggests a data I/O limit may also be involved. These percentages are relative to the database's resource limits; they are not interchangeable with physical host CPU percentages.

For Azure SQL Managed Instance, use the instance-appropriate resource telemetry (`sys.server_resource_stats` where supported) and Azure Monitor; do not run `sys.dm_db_resource_stats` and assume it applies everywhere.

**Cloud note:** Increasing the service tier may mitigate pressure, but it does not turn an unnecessarily expensive query into efficient SQL. Optimize the access path, then right-size the service using the measured workload.

---

### 17. A practical decision table — What should the DBA do next?

| Evidence from the investigation | What it suggests | Next safe action |
|---|---|---|
| Scan returns most rows in table | Scan may be appropriate | Compare actual costs, avoid forcing a seek |
| Scan reads millions to return 50 | Inefficient access path | Review key order, filters and selective index |
| Seek reads millions, returns 50 | Residual predicate or poor selectivity | Inspect seek vs residual predicates and row counts |
| Estimated 10 rows; actual 1,000,000 | Cardinality estimation problem | Investigate statistics, parameters, and data skew |
| Large Key Lookup count | Seek plan doing expensive lookups | Assess narrow covering index or projection reduction |
| Many repeated executions | High cumulative cost despite modest per-call time | Reduce call frequency and tune hottest path |
| Query returns very wide rows | Unnecessary projection | Return only required columns |
| New index improves reads but worsens writes | Overindexing trade-off | Redesign or reject the candidate |
| Azure CPU at tier limit | Resource saturation | Optimize and consider temporary approved capacity |
| Report scan runs during peak OLTP | Competition with application traffic | Consider approved scheduling or workload isolation |

---

### 18. Safe emergency mitigation while investigation continues

If the scan repeatedly consumes CPU during business hours, the operations team may need a reversible containment measure before permanent changes are ready.

**Option A — Limit nonessential report frequency.** If a heavy dashboard refreshes every five seconds, temporarily reducing refresh frequency may lower repeated work. Verify acceptable freshness requirements first.

**Option B — Reschedule discretionary batch scans.** If a noncritical export is competing with order processing, move it to a quieter window under change approval.

**Option C — Reduce unnecessary columns or rows.** If the user interface only needs 50 orders, confirm that the application does not first fetch every order and paginate in memory.

**Do not:** restart SQL Server, run blanket index rebuilds, clear caches, or terminate sessions merely because the plan says `Scan`.

Before any production mitigation record:

- Owner and approval.
- Affected user population and SLA trade-off.
- Expected side effects (freshness, queue backlog, report delays).
- Monitoring interval and rollback trigger.
- How full service will be restored.

---

### 19. Verification — Faster reads are only half the story

In a representative test, compare identical parameter mixes and concurrency before and after your change. Include typical customers, high-volume customers, empty result sets, and concurrent updates.

#### Example before-and-after validation card

| Metric | Before | After | Target |
|---|---:|---:|---|
| Open Orders p95 | 6.4 sec | 260 ms | Under agreed SLA |
| SQL CPU per execution | 215 ms | 7 ms | Near tested baseline |
| Logical reads per execution | 148,000 | 62 | Material reduction |
| Order rows returned | 50 | 50 | Exact match |
| Orders/minute completed | 980 | 1,240 | No throughput regression |
| INSERT/UPDATE p95 | 42 ms | 45 ms | Within approved tolerance |
| Blocking incidents | Low | Low | No increase |

*All data are fictional training measurements. A minor write penalty may be acceptable if it meets the business-defined trade-off; there is no universal percentage threshold.*

#### Final production sign-off checklist

- [ ] Affected query and application endpoint were positively identified.
- [ ] CPU and logical reads were compared with a healthy period.
- [ ] An actual execution plan was inspected in a safe representative environment.
- [ ] Actual rows read, rows returned, estimates, and residual predicates were examined.
- [ ] The scan was shown to be excessive, not merely present.
- [ ] Existing indexes and statistics were reviewed before proposing a new index.
- [ ] The candidate change was tested for representative and outlier parameters.
- [ ] Query output and ordering remained correct.
- [ ] INSERT/UPDATE/DELETE and logging impact were measured.
- [ ] Application p95, throughput, and resource headroom were validated at similar load.
- [ ] Rollback conditions and monitoring ownership were documented.

---

### 20. Hands-on DBA lab — Prove the scan versus seek difference

**Lab goal:** On a nonproduction database with a realistic `dbo.SalesOrders`-style table, collect the actual execution plan and `STATISTICS IO/TIME` for a selective customer/status request, then compare the same query after deploying a tested composite covering index.

#### Lab exercises

1. Record the row count and current indexes using Scripts 06 and 07.
2. Choose two customers: one typical and one unusually active.
3. Run Script 08 with both parameter sets. Save reads, CPU, elapsed time, and returned keys.
4. Capture the actual plan using Script 09. Record the physical operator, rows read, rows returned, and any sort/lookups.
5. Review stats using Script 11. Do not modify anything without a hypothesis.
6. Create a **staging-only** candidate index based on Script 13 under instructor approval.
7. Repeat both parameter tests at comparable data and cache conditions.
8. Benchmark INSERT and UPDATE throughput against the pre-index staging baseline.
9. Make an engineering recommendation: keep, redesign, or reject the index, with measured evidence.

#### Pause and inspect

Your index seek reads 500,000 rows to return just 50. Is your problem solved?

**Suggested answer:** Not necessarily. Inspect the seek predicates and residual filter. The access path may still read far more rows than necessary. “Seek” is an operator label, not a success metric.

#### Micro-challenge

A daily reporting query reads 80% of the table, and its clustered index scan is efficient. A missing-index hint suggests a covering index with 18 included columns. Should you add it?

**Suggested answer:** Not without a workload-specific benchmark. The current scan may be cost-effective, while the very wide index adds storage, log, maintenance, and write costs. Evaluate alternatives and business value first.

---

### 21. One-page emergency DBA quick-fix card

**Symptom:** CPU is high, logical reads are high, and one or more important queries unexpectedly scan large tables or indexes.

**1 — Confirm:** Which endpoint or query is slow? At what time? How many times is it called? Is there a healthy baseline?

**2 — Find:** Use live request DMVs, cached query statistics, and Query Store to rank the top CPU/read consumers.

**3 — Inspect:** Capture an actual plan safely. Check rows read versus rows returned, cardinality estimates, seek predicates, residual filters, sort, and lookups.

**4 — Explain:** Is scanning necessary because many rows are requested, or wasteful because the access path does not match the query?

**5 — Mitigate:** If needed, obtain approval to limit a nonessential batch/report workload. Do not perform broad cache/index changes.

**6 — Fix:** Test a query rewrite, reduced projection, appropriate selective index, or proven statistics correction. Avoid blindly implementing missing-index suggestions.

**7 — Verify:** Compare reads, CPU, plans, p95, throughput, results, and INSERT/UPDATE overhead under equivalent conditions. Keep a rollback plan.

---

### 22. Senior DBA's closing lesson

A plan full of scans is not automatically a broken plan. A plan full of seeks is not automatically an efficient plan.

The job of a DBA is to prove how much work SQL Server actually performs for the business result it produces—and to find an access pattern that performs that work at an acceptable cost.

For our Open Orders example, the users only needed 50 recent rows. The fix was not to buy a bigger server or rebuild every index. It was to investigate why the query repeatedly read enormous parts of the Orders structure, then test a selective, ordered index and verify that it improved performance without unacceptable write overhead.

> **The golden rule for Case 013:** Don't tune the operator name. Tune the work behind it.

**End of Case 013 — Unexpected Table Scans Consume Excessive CPU**


---


---

## Case 014 — Ad Hoc SQL Floods the Plan Cache {#case-014}


> **The emergency question:** Is SQL Server caching thousands of nearly identical queries that are executed once, rather than reusing a small number of efficiently parameterized plans?

### 1. A familiar Monday morning: the ORM that made itself famous

At 9:05 AM, after a release of an order-management service, CPU rises and the instance begins reporting memory pressure. The application team says request volume is normal. Nothing obvious has changed in the largest stored procedures. Yet the plan cache is growing much faster than usual.

A developer shows the DBA two statements sent by the application:

```sql
SELECT OrderID, OrderDate FROM dbo.Orders WHERE CustomerID = 101;
SELECT OrderID, OrderDate FROM dbo.Orders WHERE CustomerID = 102;
```

“Those are the same query,” the developer says. At the business-logic level, yes. To SQL Server, however, the literal text differs. Depending on parameterization and cache settings, each distinct text may produce its own cached entry. Repeat that for thousands of customers, dates and status values and the engine can spend a surprising amount of effort compiling, caching and evicting plans.

The point is **not** that every ad hoc query is wrong. The point is that a large population of *single-use compiled plans* may waste memory and contribute to compilation overhead. We must demonstrate that both are material before changing configuration.

#### Illustrated incident snapshot (invented for training)

| Measure | Healthy | During incident |
|---|---:|---:|
| Plan-cache memory | 2.1 GB | 7.4 GB |
| Single-use ad hoc compiled plans | 21,000 | 340,000 |
| SQL compilations/sec | 95 | 1,250 |
| Batch requests/sec | 3,200 | 3,240 |
| Application p95 | 190 ms | 1,900 ms |

**Important distinction:** These are illustrative observations, not a diagnosis from an actual customer's DMV output.

### 2. Basic discussion — Plan reuse versus plan clutter

SQL Server normally compiles a statement into a plan and may reuse that plan when the statement and compilation environment permit it. A plan can save optimization work on later executions, but a plan also consumes memory. Plan cache entries can be `Adhoc`, `Prepared`, or other object types. With `optimize for ad hoc workloads` enabled, the first execution of certain ad hoc batches may cache only a small plan stub; those stubs are not full plans.

A high count alone is insufficient. Ask: **How much memory is involved? Has it changed? Did compilation CPU rise? Which application introduced the new SQL text patterns?**

### 3. Step 1 — Confirm the scope and record the baseline

Before running the scripts, capture the incident start time in UTC; SQL Server version, edition and build; affected applications; connection count and peak concurrency; application deployment ID; ORM/driver version; database compatibility and parameterization settings; and previous healthy CPU, p95 latency, cache size and compilation rate.

#### SQL Script 01 — Environment and database parameterization

```sql
/* CASE 014 / 01 — Read only; run in the affected database. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS Version,
       SERVERPROPERTY('Edition') AS Edition;

SELECT name, compatibility_level, is_parameterization_forced
FROM sys.databases
WHERE database_id = DB_ID();
```

**How to read it:** The configuration tells us whether the database uses forced parameterization. It does not prove whether a specific ORM command was successfully parameterized. Capture the application's *actual* parameter types and generated SQL.

### 4. Step 2 — Measure cache size and single-use plans

#### SQL Script 02 — Cache distribution by object type and reuse

```sql
/* CASE 014 / 02 — Read only. Instance-wide on SQL Server/MI;
   Azure SQL Database visibility is limited by service tier and permissions.
   size_in_bytes is the size of the cached object, not total SQL memory. */
SELECT objtype,
       cacheobjtype,
       CASE WHEN usecounts = 1 THEN 'Single-use' ELSE 'Reused' END AS ReuseGroup,
       COUNT_BIG(*) AS PlanCount,
       CAST(SUM(CAST(size_in_bytes AS bigint)) / 1048576.0 AS decimal(18,2)) AS CacheMB
FROM sys.dm_exec_cached_plans
GROUP BY objtype, cacheobjtype,
         CASE WHEN usecounts = 1 THEN 'Single-use' ELSE 'Reused' END
ORDER BY CacheMB DESC;
```

#### SQL Script 03 — Isolate single-use compiled ad hoc plans

```sql
/* CASE 014 / 03 — Excludes 'Compiled Plan Stub' from the full-plan total.
   Look at both count and MB, not count alone. */
SELECT COUNT_BIG(*) AS SingleUseAdhocCompiledPlans,
       CAST(COALESCE(SUM(CAST(size_in_bytes AS bigint)),0) / 1048576.0
            AS decimal(18,2)) AS CacheMB
FROM sys.dm_exec_cached_plans
WHERE objtype = 'Adhoc'
  AND cacheobjtype = 'Compiled Plan'
  AND usecounts = 1;
```

If the output is `340,000` entries consuming `4.3 GB`, this is a serious lead. If the output is 100,000 tiny *stubs* using little memory, it is a different problem. Compare both with a healthy baseline.

#### SQL Script 04 — Inspect a bounded sample of actual single-use text

```sql
/* CASE 014 / 04 — Limit text inspection to 25 plans and avoid
   exporting SQL containing customer data or sensitive literals. */
SELECT TOP (25)
       cp.usecounts,
       CAST(cp.size_in_bytes / 1024.0 AS decimal(18,1)) AS PlanKB,
       LEFT(st.text, 1200) AS ExampleSqlText
FROM sys.dm_exec_cached_plans AS cp
CROSS APPLY sys.dm_exec_sql_text(cp.plan_handle) AS st
WHERE cp.objtype = 'Adhoc' AND cp.usecounts = 1
ORDER BY cp.size_in_bytes DESC;
```

**Interpretation:** Similar statements differing only in literal `CustomerID`, status or timestamps suggest a parameterization opportunity. The sample is illustrative; confirm the originating application with application traces, connection `program_name`, deployment logs and safe request correlation. A cached SQL text is not a reliable application ownership tag by itself.

### 5. Step 3 — Calculate compilation and request rates correctly

The `SQL Compilations/sec` and `Batch Requests/sec` counters returned by `sys.dm_os_performance_counters` are accumulated counter values. **One snapshot is not a live rate.** Calculate a difference between samples and divide by the sampling interval.

#### SQL Script 05 — Two-sample counter rates

```sql
/* CASE 014 / 05 — Read-only telemetry plus a 10-second WAITFOR.
   SQL Server/VM/MI. Counter reset or service restart invalidates a delta.
   Rates measure events, not compilation CPU directly. */
IF OBJECT_ID('tempdb..#rates014') IS NOT NULL DROP TABLE #rates014;
SELECT counter_name, SUM(CAST(cntr_value AS bigint)) AS v
INTO #rates014
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:SQL Statistics%'
  AND counter_name IN ('SQL Compilations/sec', 'SQL Re-Compilations/sec',
                       'Batch Requests/sec')
GROUP BY counter_name;

DECLARE @t0 datetime2(3) = SYSUTCDATETIME();
WAITFOR DELAY '00:00:10';
DECLARE @seconds float = DATEDIFF_BIG(millisecond,@t0,SYSUTCDATETIME())/1000.0;

SELECT now.counter_name,
       CAST((now.v - old.v)/NULLIF(@seconds,0) AS decimal(18,2)) AS EventsPerSecond
FROM (SELECT counter_name,SUM(CAST(cntr_value AS bigint)) AS v
      FROM sys.dm_os_performance_counters
      WHERE object_name LIKE '%:SQL Statistics%'
        AND counter_name IN ('SQL Compilations/sec','SQL Re-Compilations/sec',
                             'Batch Requests/sec')
      GROUP BY counter_name) AS now
JOIN #rates014 AS old ON old.counter_name = now.counter_name;
DROP TABLE #rates014;
```

**Interpretation:** A higher compilations-to-batch ratio *together with* high single-use memory and increasing SQL CPU is meaningful. It is not direct proof of compilation CPU; correlate process CPU, query compile telemetry, plan churn and relevant XEvents where necessary.

### 6. Step 4 — Diagnose the application and plan-sensitivity risk

When you see thousands of SQL strings with different customer IDs, look for an application-generated statement that embeds values directly. Compare that with a strongly typed parameterized call. However, parameterization is not automatically free of trade-offs: highly skewed parameter values can produce parameter-sensitive behavior, especially if one cached plan is shared across small and large customers.

#### SQL Script 06 — Strongly typed parameterized query (example)

```sql
/* CASE 014 / 06 — Demonstration in staging; replace example schema.
   The statement text stays constant; only the parameter value changes.
   The parameter type should match the underlying column. */
DECLARE @CustomerID int = 102;
EXEC sys.sp_executesql
    N'SELECT OrderID, OrderDate
      FROM dbo.Orders
      WHERE CustomerID = @pCustomerID;',
    N'@pCustomerID int',
    @pCustomerID = @CustomerID;
```

**DBA to developer:** “A parameter is more than a string concatenation trick. Bind the *correct* SQL type, length, precision and scale consistently through the driver. Otherwise, different declarations can still fragment plans.”

#### When NOT to parameterize blindly

A single plan can perform well for a customer with 12 rows and badly for one with 12 million. Replay small, median, extreme and skewed values. Check Query Store for multiple plans or severe runtime variance. Investigate Parameter Sensitive Plan optimization where supported before imposing broad forced parameterization.

### 7. Step 5 — Mitigate safely, then make the lasting fix

**Immediate containment options, in order of scope:** temporarily throttle the noisy API path; disable the new query generator behind a feature flag; fall back to a compatible previous application release; and only then evaluate an instance/database setting. Document operator, approval, expected effect and a rollback trigger. Avoid `DBCC FREEPROCCACHE` or restarting SQL Server to “clean up” the problem—both destroy cache evidence and cause fresh compilations.

#### SQL Script 07 — Evaluate optimize for ad hoc workloads (server-managed platforms)

```sql
/* CASE 014 / 07 — Read current setting; SQL Server / Azure VM / MI
   only where ALTER SETTINGS and platform support permit. */
SELECT name, value_in_use
FROM sys.configurations
WHERE name = 'optimize for ad hoc workloads';

/* CHANGE EXAMPLE — DO NOT RUN WITHOUT CHANGE APPROVAL.
   On first execution of eligible ad hoc SQL, the engine stores a stub;
   it does NOT eliminate compilation and does NOT replace parameterization.

EXEC sys.sp_configure 'optimize for ad hoc workloads', 1;
RECONFIGURE;

ROLLBACK after approved assessment:
EXEC sys.sp_configure 'optimize for ad hoc workloads', 0;
RECONFIGURE;
*/
```

This setting affects **newly cached plans**; it does not shrink existing full plans without natural eviction. Enabling it can also make first-use plan investigation more difficult. For Azure SQL Database, use supported database-level capabilities and application-level remedies; do not assume instance `sp_configure` access.

#### SQL Script 08 — Inspect whether Query Store is capturing data

```sql
/* CASE 014 / 08 — Run in affected database; read-only. */
SELECT actual_state_desc, desired_state_desc,
       query_capture_mode_desc, readonly_reason
FROM sys.database_query_store_options;
```

**Permanent engineering correction:** migrate ORM SQL construction to stable, bound parameters; normalize parameter definitions; reduce unnecessary statement variants; inspect dynamic `ORDER BY` and optional filter generation; use targeted tuning for skew; and test forced parameterization only for supported databases after full load tests. Application fixes normally offer the best source-specific solution.

### 8. Step 6 — Verify, close and set useful monitoring thresholds

| Metric | Incident (illustrative) | After fix (illustrative) | What counts as success? |
|---|---:|---:|---|
| Single-use ad hoc full-plan MB | 4,300 | 520 | Falls and remains stable as old plans naturally age out |
| Compilations/sec | 1,250 | 145 | Lower at equivalent request mix |
| Batch requests/sec | 3,240 | 3,250 | Throughput preserved |
| Application p95 | 1,900 ms | 215 ms | Meets service target |
| CPU | 86% | 44% | No new bottleneck |

Re-run Scripts 02, 03 and 05 over equivalent windows. Track Query Store plan quality and parameter outliers, plus application CPU and memory. Do **not** invent a universal “healthy compilation ratio”; alert on sustained deviation from a measured baseline, abnormal plan-cache growth and breached application SLOs.

#### Closure note template

**Start / end UTC:** ...  
**Affected service:** ...  
**Evidence:** Cache MB; plan type; compile/batch deltas; application text pattern  
**Confirmed root cause:** ...  
**Containment:** ...  
**Permanent correction and owner:** ...  
**Rollback:** ...  
**Before/after under equal load:** ...  
**Monitoring owner and trigger:** ...

### 9. Pause & Inspect — A short hands-on exercise

In a nonproduction copy, compare 100 distinct literal-based statements with 100 calls to the same parameterized `sp_executesql` statement. Measure cached plan count and memory (not merely total time) and then compare plans for very small versus very large customers. Explain the trade-off in one paragraph.

### 10. One-page emergency DBA quick-fix card

**Symptom:** High CPU/memory with huge numbers of single-use ad hoc plans.  
**First command:** Plan-cache distribution (Script 02).  
**Next:** Single-use compiled-plan MB (03), sample text (04), two-sample compile rates (05).  
**Decision:** Are repeated SQL templates varying only by literals? Is the memory footprint material? Are compile rates elevated?  
**Mitigation:** Throttle/disable confirmed noisy generator with approval; consider stub caching only after platform review.  
**Permanent fix:** Strongly typed application parameterization with parameter-skew testing.  
**Verify:** Lower full-plan MB and compile rate, stable p95 and throughput, no skew regression.

> **Field note:** The engine is not a scrapbook. Don't ask it to remember 300,000 versions of a query when one reusable statement will do—but don't trade cache clutter for a catastrophic plan on your biggest customer.

*Technical review note: Scripts are patterns for authorized administrators. Inspect schema and permissions before executing; do not run disruptive change blocks as diagnostic steps. No separate Microsoft Learn references section is included.*


---


---

## Case 015 — Excessive Parallelism Increases CPU and Waits {#case-015}


> **The emergency question:** Are parallel query workers making the business faster, or competing so heavily that they slow everybody else down?

### 1. The 10:00 AM reporting rush

The finance dashboard runs beautifully at 7 AM. At 10 AM, 180 analysts open it simultaneously. CPU rises to 92%, checkout latency triples, and `CXPACKET`/`CXCONSUMER` waits climb. A teammate says: “Parallelism is the problem; set MAXDOP to 1!”

Before touching a server-wide setting, the DBA asks: “Which query is parallel? How much CPU does each execution use? Is there worker starvation? Does a lower degree of parallelism improve **total throughput**, or merely make one plan look quieter?”

#### Example incident (fictional)

| Measure | Before | Peak |
|---|---:|---:|
| Server CPU | 39% | 92% |
| Analyst report concurrency | 8 | 180 |
| Report average CPU / run | 410 ms | 2,800 ms |
| Checkout p95 | 220 ms | 1,900 ms |
| Runnable worker queues | Near zero | Elevated |

Parallel query execution can be **beneficial**: different workers process independent work at the same time. It becomes expensive when many concurrent requests multiply worker usage, exchange data heavily, or contend for CPU and memory.

### 2. The basics: DOP, cost threshold and CX waits

**DOP (degree of parallelism)** is a limit on workers participating in parallel operators; it is not necessarily the total worker count of the entire query. **Cost threshold for parallelism** influences whether a parallel alternative is considered on SQL Server and Managed Instance; it is not an actual time threshold. `CXPACKET`, `CXCONSUMER` and `CXSYNC_*` waits can arise in normal parallel execution. None alone proves an unhealthy plan.

**Analogy:** Ten people moving boxes can finish faster than one, but 100 teams sharing the same narrow hallway may spend more time waiting for each other than carrying boxes.

### 3. Step 1 — Confirm scope, settings and changes

Record start time; impacted reports and OLTP transactions; concurrent execution count; SQL build and compatibility level; recent MAXDOP, Resource Governor, Query Store hint or instance changes; and comparable peak-hour CPU, p95, worker queue and throughput.

#### SQL Script 01 — Current parallelism settings

```sql
/* CASE 015 / 01 — Read-only; server configuration supported on
   SQL Server on-prem/VM and SQL Managed Instance as available. */
SELECT name, value_in_use
FROM sys.configurations
WHERE name IN ('max degree of parallelism',
               'cost threshold for parallelism');

/* Database-scoped MAXDOP may override instance policy. */
SELECT name, value, value_for_secondary
FROM sys.database_scoped_configurations
WHERE name = 'MAXDOP';
```

For Azure SQL Database, check database-scoped MAXDOP and service-tier constraints; do **not** assume the instance-level cost-threshold option is available.

### 4. Step 2 — Capture parallel queries, workers and scheduler pressure

#### SQL Script 02 — Current requests with DOP, CPU and elapsed time

```sql
/* CASE 015 / 02 — Read-only; SQL Server 2016+ and supported MI builds.
   Permissions/visibility depend on platform. CPU is cumulative ms.
   A parallel plan may have CPU time greater than elapsed wall time. */
SELECT TOP (25)
       r.session_id, r.request_id, r.status, r.dop,
       r.parallel_worker_count,
       r.cpu_time AS CPU_MS,
       r.total_elapsed_time AS Elapsed_MS,
       r.logical_reads,
       r.wait_type, r.query_hash
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.cpu_time DESC;
```

#### SQL Script 03 — Count active execution contexts

```sql
/* CASE 015 / 03 — Read-only. Each task is a task/execution context,
   not a guarantee of continuously active CPU work. */
SELECT TOP (25)
       t.session_id, t.request_id,
       COUNT(*) AS TaskCount,
       COUNT(DISTINCT t.exec_context_id) AS ExecutionContexts
FROM sys.dm_os_tasks AS t
WHERE t.session_id IS NOT NULL
GROUP BY t.session_id, t.request_id
ORDER BY TaskCount DESC;
```

#### SQL Script 04 — Snapshot scheduler queues

```sql
/* CASE 015 / 04 — Read-only instantaneous approximation; sample
   repeatedly during the incident to avoid one-snapshot conclusions. */
SELECT scheduler_id, runnable_tasks_count,
       current_tasks_count, active_workers_count,
       current_workers_count
FROM sys.dm_os_schedulers
WHERE status = 'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

#### SQL Script 05 — Parallelism wait counters (cumulative)

```sql
/* CASE 015 / 05 — Cumulative since engine startup/last reset.
   Do NOT treat one snapshot as a recent wait rate. */
SELECT wait_type, waiting_tasks_count,
       wait_time_ms, signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('CXPACKET','CXCONSUMER',
                    'CXSYNC_PORT','CXSYNC_CONSUMER','THREADPOOL')
ORDER BY wait_time_ms DESC;
```

**How to interpret:** High CPU, many active parallel workers, increased runnable queues and a sharp rise in query CPU per call are more persuasive than CX waits alone. To establish a recent wait rate, collect a second snapshot and compare deltas, preferably with query-level Query Store waits.

### 5. Step 3 — Compare actual plans and perform controlled DOP trials

Suppose a report scans 40 million rows, joins two fact tables and aggregates by product. The plan uses DOP 8. When many copies execute together, average CPU and checkout p95 rise. Try the same query in staging with `MAXDOP 1`, `MAXDOP 2`, `MAXDOP 4` and the normal setting. Capture *per-query* CPU, elapsed time, reads, spills, memory grant and *system-wide* throughput at representative concurrency.

#### SQL Script 06 — A repeatable read-only DOP experiment

```sql
/* CASE 015 / 06 — STAGING ONLY: illustrative reporting schema.
   A hint is scoped to this SELECT, not the entire SQL instance.
   Run each setting with equal data volume and client concurrency. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT ProductID, SUM(OrderAmount) AS TotalSales
FROM dbo.SalesOrders
WHERE OrderDate >= '2026-01-01'
GROUP BY ProductID
OPTION (MAXDOP 4);   -- compare with 1, 2, and 8 in staging

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

#### Hypothetical test results (same dataset, concurrent sessions)

| Test | Avg report latency | CPU/report | Checkout p95 | Combined reports/min |
|---|---:|---:|---:|---:|
| DOP 8 | 1.8 s | 2.8 s | 1.9 s | 600 |
| DOP 4 | 2.0 s | 1.7 s | 0.42 s | 670 |
| DOP 1 | 4.7 s | 1.1 s | 0.31 s | 260 |

DOP 1 uses less CPU per report but may reduce report throughput severely. DOP 4 looks like a *candidate* compromise in this fictional benchmark—not a universal setting.

### 6. Step 4 — Mitigate safely during an incident

If a specific report is saturating the worker pool, first consider reducing report concurrency or moving the report to an approved off-peak window. If that is insufficient, a **query-scoped** MAXDOP hint can be more reversible and less disruptive than an instance-wide setting. Query Store hints require supported versions and Query Store availability.

#### SQL Script 07 — Query Store hint: intentionally disabled

```sql
/* CASE 015 / 07 — CHANGE EXAMPLE ONLY; NOT A READ-ONLY SCRIPT.
   SQL Server 2022+, supported Azure SQL DB / MI.
   Replace query_id and test before production authorization.
   Note: a new Query Store hint can replace existing hints for this query. */
/*
EXEC sys.sp_query_store_set_hints
    @query_id = 1234,
    @query_hints = N'OPTION(MAXDOP 4)';

-- APPROVED ROLLBACK: clears hints on this query_id
EXEC sys.sp_query_store_clear_hints
    @query_id = 1234;
*/
```

**Incident command notes:** Record database, query_id, expected workload, baseline settings, operator, approval, how to monitor, and a trigger for rolling back (higher p95, worse throughput, new worker waits, or error increase). Resource Governor is another option only on platforms/editions supporting it and only when the workload is correctly classified.

### 7. Step 5 — Make the lasting correction

A parallelism setting is rarely the whole answer. Inspect hash join spills, excessive scans, missing *useful* indexes, bad estimates, highly skewed joins, large memory grants and repeated aggregation. Reduce per-query work first; then choose MAXDOP and cost threshold based on a full mixed OLTP/analytics replay. Avoid automatic `MAXDOP 1` as a blanket fix.

For SQL Server/MI, consider changing server cost threshold only after measuring how many medium-size queries choose parallel plans. For Azure SQL Database, use the database-scoped options and query-level remediation supported by that tier.

#### SQL Script 08 — Query Store plan and CPU evidence

```sql
/* CASE 015 / 08 — Read-only, affected database. Query Store enabled.
   This query ranks parallel plans by weighted CPU per execution. */
SELECT TOP (20)
       p.query_id, p.plan_id, p.is_parallel_plan,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
           / NULLIF(SUM(rs.count_executions),0) / 1000.0
           AS decimal(18,2)) AS AvgCPU_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
WHERE rs.execution_type = 0
GROUP BY p.query_id, p.plan_id, p.is_parallel_plan
HAVING p.is_parallel_plan = 1
ORDER BY AvgCPU_MS DESC;
```

### 8. Step 6 — Verify and close

Do not celebrate merely because CX waits fall. Compare **total completed business transactions, p95 under comparable peak concurrency, query CPU, spill volume, worker queue depth and SQL CPU**. Verify report correctness and no OLTP regressions, not only the isolated query.

| Metric | Peak incident (example) | After approved fix (example) |
|---|---:|---:|
| CPU | 92% | 58% |
| Report throughput/min | 600 | 670 |
| Checkout p95 | 1.9 s | 0.42 s |
| Runnable queue | 18 workers queued | 2 queued |
| Report totals | Correct | Same totals |

**Monitoring:** Establish alerts for sustained worker queue growth *plus* breached p95/throughput targets; watch per-query CPU and parallelism plan changes after releases.

### 9. Pause & Inspect — Hands-on DBA exercise

Run a heavy but read-only aggregation in a nonproduction restored database at DOP 1, 2, 4 and 8 under low and high concurrency. Explain why the setting that wins at one session might lose at 100 sessions. Note SQL version and NUMA layout.

### 10. One-page emergency quick-fix card

**Symptom:** High CPU and CX waits under many parallel reports.  
**Confirm:** CPU and report/OLTP concurrency, MAXDOP and recent changes.  
**Collect:** Active `dop`, task count, runnable queues, wait deltas, Query Store plan CPU.  
**Isolate:** Replay with a controlled query-scoped MAXDOP.  
**Mitigate:** Rate-limit affected reports or apply an approved, reversible query-scoped hint.  
**Correct:** Tune expensive operators, then choose workload-appropriate settings.  
**Verify:** Reports/min + transaction p95 + CPU + queues; not CX waits alone.

> **DBA field note:** Parallelism is like hiring extra cooks. It helps until every cook wants the same stove. Don't fire the cooks; remove the bottleneck and choose the right team size.

*No separate Microsoft Learn references section. Test scripts, permissions and plans on the specific platform before deployment.*


---


---

## Case 016 — Scalar Functions Make a Query CPU Bound {#case-016}


> **The emergency question:** Is a small piece of function logic being executed row by row millions of times when a set-based operation could do the same job more efficiently?

### 1. The report that got slower when the data got bigger

At 2:30 PM, finance complains: “The discount report used to take 20 seconds. Now it runs for seven minutes and the database CPU is high. The formula is only `Amount - Discount`!” The DBA asks for the SQL and spots a scalar user-defined function called in the SELECT list for every line item.

The function is short. The result set is not: seven million rows. A tiny per-row cost, repeated millions of times, becomes expensive. SQL Server 2019 and newer can inline *eligible* T-SQL scalar UDFs, but eligibility depends on the function body, compilation context and settings. Seeing `is_inlineable = 1` is not proof it was actually inlined.

#### Fictional incident baseline

| Metric | Healthy | Incident |
|---|---:|---:|
| Report rows processed | 400,000 | 7,000,000 |
| SQL CPU for report | 12 s | 350 s |
| Report elapsed time | 20 s | 7 min |
| Application p95 | 25 s | 8 min |

### 2. Basic discussion — Why row-by-row work adds up

Imagine a factory inspector who stops the conveyor belt to calculate the price of every single item. The calculation is easy. Stopping seven million times is not. Set-based SQL lets the optimizer reason about a relational expression as a whole, potentially improving execution plan choices and parallelism.

**Do not assume every scalar function is slow.** First establish call frequency, CPU and plan shape. Inlining can substantially change this picture, and sometimes a well-written function is not the dominant cost.

### 3. Step 1 — Confirm scope and compatibility level

Capture affected report, exact query text, approximate row count, application release and version/compatibility level. Look for SQL Server 2019+ compatibility level 150 or greater when examining automatic scalar UDF inlining, and check whether inlining was intentionally disabled.

#### SQL Script 01 — Environment and scalar UDF configuration

```sql
/* CASE 016 / 01 — Read only, run in the affected database. */
SELECT DB_NAME() AS DatabaseName,
       compatibility_level,
       SERVERPROPERTY('ProductVersion') AS Version
FROM sys.databases WHERE database_id = DB_ID();

/* SQL Server 2019+ / Azure equivalents where supported. */
SELECT name, value
FROM sys.database_scoped_configurations
WHERE name = 'TSQL_SCALAR_UDF_INLINING';
```

### 4. Step 2 — Find candidate scalar UDFs and their cost

#### SQL Script 02 — Function metadata and inlineability

```sql
/* CASE 016 / 02 — Read only; SQL Server 2019+ metadata.
   inlineability is about eligible syntax, NOT guaranteed actual inlining. */
SELECT SCHEMA_NAME(o.schema_id) AS SchemaName,
       o.name AS FunctionName,
       m.is_inlineable,
       m.inline_type,
       LEFT(m.definition, 1000) AS FunctionDefinitionPreview
FROM sys.objects AS o
JOIN sys.sql_modules AS m ON m.object_id = o.object_id
WHERE o.type = 'FN'
ORDER BY m.is_inlineable, o.name;
```

#### SQL Script 03 — Per-function execution statistics

```sql
/* CASE 016 / 03 — Read only. This DMV does not show executions
   of functions that were successfully inlined into calling queries.
   Requires suitable database/server performance-state permission. */
SELECT TOP (20)
       OBJECT_SCHEMA_NAME(object_id, database_id) AS SchemaName,
       OBJECT_NAME(object_id, database_id) AS FunctionName,
       execution_count,
       CAST(total_worker_time / 1000.0 AS decimal(18,1)) AS TotalCPU_MS,
       CAST(total_worker_time / NULLIF(execution_count,0) / 1000.0
            AS decimal(18,2)) AS AvgCPU_MS,
       last_execution_time
FROM sys.dm_exec_function_stats
WHERE database_id = DB_ID()
ORDER BY total_worker_time DESC;
```

**Interpretation:** A function called millions of times with high cumulative CPU is a lead. A function missing from these statistics may be inlined—or not currently cached. Inspect the actual plan and Query Store for the *calling statement*. Check `is_inlineable` and inlining blockers (for example, particular constructs, execution context, or version restrictions), not just the function's age.

#### SQL Script 04 — Query Store: costly statements to investigate

```sql
/* CASE 016 / 04 — Read only. Query Store must be enabled.
   Review the SQL text for UDF invocations after identifying query_id. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions),0) / 1000.0 AS decimal(18,2)) AS AvgCPU_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
WHERE rs.execution_type = 0
GROUP BY p.query_id, p.plan_id
ORDER BY AvgCPU_MS DESC;
```

### 5. Step 3 — Reproduce with a realistic, correct calculation

For training, assume a table `dbo.InvoiceLines(LineID bigint PRIMARY KEY, LineAmount decimal(19,4), DiscountRate decimal(9,4))`, with a nullable amount or discount. The business rule is: return `NULL` when either input is `NULL`; otherwise subtract a percentage discount and round to four decimals. We will implement *the same expression* three ways.

#### SQL Script 05 — Example scalar UDF (staging DDL only)

```sql
/* CASE 016 / 05 — NONPRODUCTION demo; deliberately disabled DDL.
   Explicit CAST controls the expected output scale.
   Production definitions require change control. */
/*
CREATE FUNCTION dbo.fn_NetAmount
(
    @Amount decimal(19,4),
    @Rate decimal(9,4)
)
RETURNS decimal(19,4)
AS
BEGIN
    DECLARE @result decimal(19,4);
    SET @result = CASE WHEN @Amount IS NULL OR @Rate IS NULL
         THEN NULL
         ELSE CAST(@Amount * (1 - @Rate) AS decimal(19,4)) END;
    RETURN @result;
END;
*/
```

#### SQL Script 06 — Scalar function version: baseline

```sql
/* CASE 016 / 06 — STAGING ONLY; function exists if Script 05 is deployed.
   Use representative row counts and capture actual plan + I/O and CPU. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT LineID,
       dbo.fn_NetAmount(LineAmount, DiscountRate) AS NetAmount
FROM dbo.InvoiceLines
WHERE LineID BETWEEN 1 AND 100000;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

#### SQL Script 07 — Inline TVF alternative (staging DDL only)

```sql
/* CASE 016 / 07 — Inline table-valued equivalent for controlled test.
   A well-formed iTVF exposes relational expression to the optimizer. */
/*
CREATE FUNCTION dbo.itvf_NetAmount
(
    @Amount decimal(19,4),
    @Rate decimal(9,4)
)
RETURNS TABLE
AS RETURN
(
    SELECT CAST(CASE WHEN @Amount IS NULL OR @Rate IS NULL
         THEN NULL
         ELSE CAST(@Amount * (1 - @Rate) AS decimal(19,4))
         END AS decimal(19,4)) AS NetAmount
);
*/
```

#### SQL Script 08 — Compare iTVF and direct set-based expression

```sql
/* CASE 016 / 08 — STAGING; iTVF exists if Script 07 deployed.
   These are two ALTERNATIVE statements, not joined together. */
SELECT l.LineID, n.NetAmount
FROM dbo.InvoiceLines AS l
CROSS APPLY dbo.itvf_NetAmount(l.LineAmount, l.DiscountRate) AS n
WHERE l.LineID BETWEEN 1 AND 100000;

SELECT l.LineID,
       CAST(CASE WHEN l.LineAmount IS NULL OR l.DiscountRate IS NULL
          THEN NULL
          ELSE CAST(l.LineAmount * (1 - l.DiscountRate)
                    AS decimal(19,4)) END AS decimal(19,4)) AS NetAmount
FROM dbo.InvoiceLines AS l
WHERE l.LineID BETWEEN 1 AND 100000;
```

**Instructor's observation:** The iTVF and direct expression may produce similar plans. The best approach is the one that preserves semantics and wins on representative CPU, reads, elapsed time and maintenance burden. Under some circumstances, the optimizer automatically inlines the original scalar UDF anyway.

### 6. Step 4 — Validate correctness before chasing milliseconds

One beautiful-looking performance chart cannot excuse a single incorrect invoice amount. Compare each result by a stable `LineID`, including duplicate line amounts, NULL values, zero discount, maximum allowed rate, negative amounts (if business permits) and rounding boundaries.

#### SQL Script 09 — Exact keyed parity test (staging)

```sql
/* CASE 016 / 09 — Returns mismatching keys/values in BOTH directions.
   Requires a unique LineID and deployed dbo.fn_NetAmount from Script 05.
   A FULL JOIN catches missing keys and handles NULL results explicitly.
   Capture a stable snapshot when comparing mutable application data. */
WITH Baseline AS
(
    SELECT LineID, dbo.fn_NetAmount(LineAmount,DiscountRate) AS NetAmount
    FROM dbo.InvoiceLines WHERE LineID BETWEEN 1 AND 100000
), Candidate AS
(
    SELECT LineID,
       CAST(CASE WHEN LineAmount IS NULL OR DiscountRate IS NULL
          THEN NULL
          ELSE CAST(LineAmount * (1 - DiscountRate) AS decimal(19,4))
          END AS decimal(19,4)) AS NetAmount
    FROM dbo.InvoiceLines WHERE LineID BETWEEN 1 AND 100000
)
SELECT COALESCE(b.LineID,c.LineID) AS LineID,
       b.NetAmount AS BaselineAmount,
       c.NetAmount AS CandidateAmount
FROM Baseline AS b
FULL OUTER JOIN Candidate AS c ON c.LineID = b.LineID
WHERE b.LineID IS NULL OR c.LineID IS NULL
   OR b.NetAmount <> c.NetAmount
   OR (b.NetAmount IS NULL AND c.NetAmount IS NOT NULL)
   OR (b.NetAmount IS NOT NULL AND c.NetAmount IS NULL);
-- Expected result: zero rows. Also compare total keyed row counts.
```

### 7. Step 5 — Contain safely and implement permanent correction

**Short-term:** Temporarily reduce frequency or row counts of the nonessential report; run it off peak; or disable a costly feature flag with product approval. Keep a record of which reports must still run for compliance or finance close. Do not globally disable UDF inlining to fix one statement without evidence.

**Lasting options:** simplify the scalar function to enable inlining where beneficial; replace with iTVF or set-based query; precompute stable derived attributes only if maintenance and correctness are acceptable; optimize repeated joins/lookups inside the function; check that NULL and error semantics are unchanged. Avoid assuming that *all* use of `CROSS APPLY` is automatically faster.

#### SQL Script 10 — Compare Query Store performance after rewrite

```sql
/* CASE 016 / 10 — Read-only; compare measured Query Store plans
   for the baseline and rewritten statement after controlled workload replay. */
SELECT p.query_id, p.plan_id, SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
            / NULLIF(SUM(rs.count_executions),0) / 1000.0 AS decimal(18,2)) AS AvgCPU_MS,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
            / NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS AvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
WHERE rs.execution_type = 0
GROUP BY p.query_id, p.plan_id
ORDER BY AvgCPU_MS DESC;
```

### 8. Step 6 — Verify and close

| Measure | Original (fictional) | Rewrite (fictional) |
|---|---:|---:|
| CPU for report | 350 sec | 41 sec |
| Elapsed | 7 min | 64 sec |
| Rows processed | 7,000,000 | 7,000,000 |
| Logical reads | 650,000 | 280,000 |
| Monetary result parity | Baseline | Exact to required 4-decimal scale |

Verify under peak concurrent reporting plus ordinary transaction traffic; check plan parallelism and tempdb spills; repeat across each relevant data shape. Document old function, new implementation, parity evidence, execution environment, deployment/rollback plan and monitoring thresholds.

### 9. Pause & Inspect — Training exercise

Why could `is_inlineable = 1` coexist with a poor plan and high CPU? Explain why estimated eligibility, actual inlining and *whether inlining helps* are separate questions. Compare the actual plan's UDF node and CPU of the caller, not only a metadata column.

### 10. DBA emergency quick-fix card

**Find:** Large report that calls scalar UDF repeatedly.  
**Measure:** Query Store CPU, `sys.dm_exec_function_stats` where not inlined, actual plan.  
**Check:** Compatibility, inlining conditions, semantics, row count.  
**Contain:** Limit noncritical report frequency or scope with approval.  
**Fix:** Tested iTVF/set-based rewrite or safer inlineable function.  
**Verify:** Keyed result parity, NULL/error/rounding semantics, CPU, reads, p95.

> **Field note:** A one-line function can still be an expensive habit when you repeat it seven million times. First understand the habit; then change it without changing the numbers.

*No separate Microsoft Learn references section. Validate SQL and function eligibility for the exact version and deployment before publication or production use.*


---


---

## Case 017 — Statistics Maintenance Triggers New CPU Regressions {#case-017}


> **The emergency question:** Did fresh statistics help the optimizer understand the data—or accidentally lead it to choose a plan that is much more expensive for this workload?

### 1. The Sunday night maintenance that broke Monday morning

Your Sunday maintenance completed without errors. Statistics were refreshed and the job history is green. At 8:45 AM on Monday, order processing CPU climbs from 40% to 89%, and customers begin timing out. The application hasn't changed. A junior DBA asks: “How could *updating* statistics make things worse?”

Think of a navigation app recalculating your commute with new traffic estimates. New information is generally valuable, but a routing decision can still work poorly for a particular trip. A statistics update can change histogram and cardinality estimates; recompilation may then produce a new join order, access path, or memory grant. **Correlation with a maintenance timestamp is a lead, not proof of causation.**

#### Fictional incident

| Signal | Before maintenance | After maintenance |
|---|---:|---:|
| SQL CPU | 40% | 89% |
| Order lookup CPU/call | 18 ms | 165 ms |
| Query Store plan | 712 | 729 |
| App p95 | 240 ms | 3.1 sec |

### 2. Basic discussion — What statistics actually do

Statistics describe data distribution, including histogram steps for a leading column, density information and row estimates. The optimizer uses estimates to choose among nested loops, hash joins, scans, seeks, aggregation and memory grants. Sampling is often appropriate; `FULLSCAN` is not a universal requirement. The challenge is to find **which statistic changed, which plan changed, which estimate became misleading, and why**.

### 3. Step 1 — Confirm the scope and maintenance timeline

Record statistics job start/end in UTC, table and statistic affected, SQL edition and compatibility level, captured parameter values and Query Store plan history. Check for coincident index rebuilds, data ingestion, application deployments, schema changes and Azure scaling. SQL Agent jobs apply to SQL Server/VM/MI where supported; Azure SQL Database may use Elastic Jobs, automation or a maintenance service rather than SQL Agent.

#### SQL Script 01 — Server/database context

```sql
/* CASE 017 / 01 — Read-only, affected database. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level,
       is_auto_update_stats_on, is_auto_update_stats_async_on
FROM sys.databases WHERE database_id = DB_ID();
```

### 4. Step 2 — Find recently updated statistics

#### SQL Script 02 — Statistics properties and sampling metadata

```sql
/* CASE 017 / 02 — Read-only, affected database.
   modification_counter is NOT a generic table-row change counter;
   it reflects relevant leading-key modifications, with exceptions. */
SELECT TOP (50)
       SCHEMA_NAME(t.schema_id) AS SchemaName,
       t.name AS TableName,
       s.name AS StatisticsName,
       s.has_filter, s.filter_definition,
       s.no_recompute, s.is_incremental,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter, sp.persisted_sample_percent
FROM sys.stats AS s
JOIN sys.tables AS t ON t.object_id = s.object_id
OUTER APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) AS sp
WHERE sp.last_updated >= DATEADD(DAY,-3,SYSUTCDATETIME())
ORDER BY sp.last_updated DESC;
```

**Interpretation:** A recent `last_updated` time and surprisingly small `rows_sampled / rows` ratio identify interesting candidates. They do not prove a bad histogram: sampling can be sufficient, and some small tables legitimately have FULLSCAN. Inspect `DBCC SHOW_STATISTICS` in an approved test environment if the estimated-row error points to a particular statistic.

#### SQL Script 03 — Inspect a targeted histogram (example)

```sql
/* CASE 017 / 03 — Read-only but can return detailed distribution.
   Replace object/stat names and use authorized staging/production access. */
DBCC SHOW_STATISTICS ('dbo.SalesOrders', 'ST_SalesOrders_Status')
WITH STAT_HEADER, HISTOGRAM;
```

### 5. Step 3 — Compare before/after Query Store plans

#### SQL Script 04 — Plan CPU and reads over recent time windows

```sql
/* CASE 017 / 04 — Read-only; replace query ID with affected statement.
   Query Store CPU times are microseconds; average weighted by executions.
   One interval can contain more than one runtime-stats row. */
DECLARE @QueryID bigint = 1832;
SELECT p.plan_id, p.initial_compile_start_time,
       i.start_time AS IntervalUTC,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
            / NULLIF(SUM(rs.count_executions),0) / 1000.0
            AS decimal(18,2)) AS AvgCPU_MS,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
            / NULLIF(SUM(rs.count_executions),0)
            AS decimal(18,1)) AS AvgLogicalReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
     ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE p.query_id = @QueryID
  AND rs.execution_type = 0
  AND i.start_time >= DATEADD(DAY,-3,SYSUTCDATETIME())
GROUP BY p.plan_id, p.initial_compile_start_time, i.start_time
ORDER BY i.start_time DESC, p.plan_id;
```

Compare healthy and unhealthy executions with matching parameter shapes. Check the actual plan's **Estimated versus Actual Number of Rows** at the operator that changed. For example, an estimate of 12 rows and 1.1 million actual rows feeding nested loops is a clue to misestimated cardinality, not by itself proof that the maintenance job caused it.

#### SQL Script 05 — Retrieve the captured plan XML for review

```sql
/* CASE 017 / 05 — Read-only; Query Store plan is compiled plan data,
   not an actual plan containing all runtime row counts. */
DECLARE @QueryID bigint = 1832;
SELECT plan_id, query_plan
FROM sys.query_store_plan
WHERE query_id = @QueryID;
```

### 6. Step 4 — Isolate the statistics effect in staging

Restore representative data and replay typical, rare and outlier parameter values. Compare old and new statistics sampling *in a nonproduction database*. Capture actual plans, estimated/actual row counts, CPU, reads and correctness. `FULLSCAN` on a large table may be expensive and can affect concurrent writes; use selective, bounded tests rather than updating all statistics blindly.

#### SQL Script 06 — Targeted FULLSCAN trial (disabled)

```sql
/* CASE 017 / 06 — CHANGE EXAMPLE, STAGING FIRST.
   Test only the statistic tied to the mistaken estimate.
   FULLSCAN can be expensive and is not a default recommendation. */
/*
UPDATE STATISTICS dbo.SalesOrders ST_SalesOrders_Status
WITH FULLSCAN, PERSIST_SAMPLE_PERCENT = ON;
*/
```

#### SQL Script 07 — Filtered statistic trial (disabled)

```sql
/* CASE 017 / 07 — Create only if workload, data distribution and
   query predicates make the filtered population useful.
   The filtered predicate must match supported expression requirements. */
/*
CREATE STATISTICS ST_SalesOrders_Open_Customer
ON dbo.SalesOrders(CustomerID)
WHERE Status = 'Open';
*/
```

**NORECOMPUTE warning:** Freezing statistics updates can leave the optimizer with stale distributions and is usually a poor default. Consider it only for a documented exceptional scenario with manual refresh ownership and regression monitoring. Incremental statistics require a supported partitioning/index/statistic configuration; they are not universally applicable.

### 7. Step 5 — Mitigate safely and implement the lasting correction

If a previous plan is confirmed healthy for representative values, temporary Query Store plan forcing can stabilize a critical statement while the team investigates. Force only the affected query; document plan_id, owner, deployment window, expected improvement and immediate rollback conditions.

#### SQL Script 08 — Temporary plan forcing and rollback (disabled)

```sql
/* CASE 017 / 08 — CHANGE EXAMPLE ONLY; NOT read-only.
   Verify IDs in the correct database, test parameters, obtain approval.
   A forced plan may fail to force or regress for other parameter shapes. */
/*
EXEC sys.sp_query_store_force_plan
    @query_id = 1832, @plan_id = 712;

-- Approved removal once lasting fix is validated:
EXEC sys.sp_query_store_unforce_plan
    @query_id = 1832, @plan_id = 712;
*/
```

#### SQL Script 09 — Inspect forcing status before/after change

```sql
/* CASE 017 / 09 — Read-only. */
SELECT query_id, plan_id, is_forced_plan,
       force_failure_count, last_force_failure_reason_desc
FROM sys.query_store_plan
WHERE query_id = 1832;
```

**Permanent options:** target the specific statistic and sampling problem, create a filtered statistic where the predicate is appropriate, improve query parameter handling, stabilize sensitive plans, fix bad join predicates, and redesign maintenance scheduling. Avoid wholesale disabling of automatic statistics updates.

### 8. Step 6 — Verify under the same business workload

| Measure | Incident (illustrative) | Corrected (illustrative) |
|---|---:|---:|
| CPU/query | 165 ms | 20 ms |
| Logical reads/query | 58,000 | 490 |
| SQL CPU | 89% | 43% |
| App p95 | 3.1 sec | 260 ms |
| Rare and common parameter tests | Regression | Both within SLO |

Repeat measurement after the *next scheduled statistics maintenance*; otherwise the incident might recur. Confirm accuracy and query results, review the forced-plan status, and verify normal insert/update workloads. Define alerts for sustained plan regression and estimated-vs-actual row errors correlated with app performance—not arbitrary raw statistic modification counts alone.

### 9. Pause & Inspect — DBA lab

Use a skewed test dataset with 99% of rows in one status and a rare status value. Compare plans using sampled and FULLSCAN statistics, keeping parameter values and query text fixed. Explain why histogram quality and plan sensitivity must be assessed together.

### 10. Emergency DBA quick-fix card

**Symptom:** CPU rises after stats maintenance.  
**Confirm:** Job timestamp plus other changes.  
**Collect:** `sys.dm_db_stats_properties`, Query Store old/new plans.  
**Isolate:** Actual versus estimated rows for matching parameters.  
**Mitigate:** Consider reversible forcing of verified plan, not blanket plan-cache clear.  
**Correct:** Targeted stats strategy or query/parameter fix.  
**Verify:** Next maintenance cycle, CPU, reads, p95, rare and common values.

> **DBA field note:** Updating statistics is like giving your optimizer a new map. If it takes the wrong turn, inspect the map and the route—don't throw away every map in the building.

*No separate Microsoft Learn references section. Production changes require permissions, documented approval and test evidence.*


---


---

## Case 018 — Frequent Recompiles Saturate CPU {#case-018}


> **The emergency question:** Is SQL Server spending too much effort repeatedly deciding *how* to execute the same work, instead of doing the work?

### 1. The stored procedure that couldn't stop planning

At 11:40 AM, order-processing throughput drops even though application demand is steady. SQL Server CPU reaches 87%. The largest queries don't look proportionally expensive, so the team suggests adding CPUs. Then the DBA notices that SQL recompilations have risen dramatically since the morning release. The release added an `OPTION (RECOMPILE)` hint to a frequently called procedure.

Imagine a restaurant that asks its chef to rewrite the recipe before cooking every sandwich. Occasionally the chef needs a new plan. Rewriting the recipe 20,000 times an hour is a different matter.

**Recompilation isn't inherently bad.** Sometimes it protects performance by adapting to highly skewed parameters, temporary-table cardinalities or changed statistics. The purpose of this investigation is to identify **avoidable** recompilations that cost more than they save.

#### Fictional incident snapshot

| Metric | Healthy | Incident |
|---|---:|---:|
| Batch requests/sec | 2,500 | 2,470 |
| SQL recompilations/sec | 40 | 840 |
| CPU | 41% | 87% |
| Order API p95 | 180 ms | 1,500 ms |

### 2. The basics — Compile, recompile and plan reuse

SQL Server compiles a T-SQL statement into an executable plan. A subsequent execution may reuse that plan. A **recompile** occurs when the engine needs to generate an updated plan for a statement—for example because of an explicit hint, a schema/statistics change or a temporary-table reason. SQL Server can recompile an individual statement within a stored procedure; the whole stored procedure is not necessarily recompiled in every case.

A rising recompile rate is a clue. It is **not a measured CPU cost** unless correlated with process CPU, performance and compilation telemetry.

### 3. Step 1 — Confirm incident scope and timeline

Capture affected stored procedures, start time, new DDL or application release, table statistics activity, `SET` options, transaction volume, compatibility level and Query Store state. Compare pre/post versions of SQL text and hints. Record p95 latency and baseline CPU at matching concurrency.

#### SQL Script 01 — Current environment and database settings

```sql
/* CASE 018 / 01 — Read only. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS Version;
SELECT name, compatibility_level, is_auto_update_stats_on
FROM sys.databases WHERE database_id = DB_ID();
```

### 4. Step 2 — Measure compilation rates using a real sample interval

A frequent mistake is to query `sys.dm_os_performance_counters` once and interpret cumulative values labeled “/sec” as current rates. Instead, collect two samples and compute a delta.

#### SQL Script 02 — Batch and compilation rates (10 seconds)

```sql
/* CASE 018 / 02 — Read-only telemetry plus WAITFOR 10 sec.
   Instance-wide on SQL Server/VM/MI. Counter reset/restart invalidates delta. */
IF OBJECT_ID('tempdb..#pc018') IS NOT NULL DROP TABLE #pc018;
SELECT counter_name, SUM(CAST(cntr_value AS bigint)) AS CounterValue
INTO #pc018
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:SQL Statistics%'
  AND counter_name IN ('Batch Requests/sec', 'SQL Compilations/sec',
                       'SQL Re-Compilations/sec')
GROUP BY counter_name;

DECLARE @start datetime2(3) = SYSUTCDATETIME();
WAITFOR DELAY '00:00:10';
DECLARE @elapsed float = DATEDIFF_BIG(millisecond,@start,SYSUTCDATETIME())/1000.0;

SELECT pc.counter_name,
       CAST((pc.CounterValue - p.CounterValue)/NULLIF(@elapsed,0)
            AS decimal(18,2)) AS EventsPerSecond
FROM (
  SELECT counter_name, SUM(CAST(cntr_value AS bigint)) AS CounterValue
  FROM sys.dm_os_performance_counters
  WHERE object_name LIKE '%:SQL Statistics%'
    AND counter_name IN ('Batch Requests/sec','SQL Compilations/sec',
                         'SQL Re-Compilations/sec')
  GROUP BY counter_name
) AS pc
JOIN #pc018 AS p ON p.counter_name = pc.counter_name;
DROP TABLE #pc018;
```

**Read the output:** A 20-fold jump in recompilations/sec without a comparable rise in batch requests/sec deserves attention. Check whether the CPU spike occurred at the same time. Look for changes in query mix and parameter values; a single ratio does not prove causality.

#### SQL Script 03 — Cached statements with high plan-generation count

```sql
/* CASE 018 / 03 — Read-only, cumulative while plan in cache.
   plan_generation_num is not a live recompiles/sec rate.
   Plans can be evicted; a snapshot does not capture all activity. */
SELECT TOP (25)
       qs.plan_generation_num,
       qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPU_MS,
       qs.last_execution_time,
       LEFT(st.text,1500) AS SQLText
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
ORDER BY qs.plan_generation_num DESC, qs.total_worker_time DESC;
```

A top plan-generation number is a good place to start, but doesn't tell us *why* SQL Server recompiled the statement. For that we need explicit evidence.

### 5. Step 3 — Capture the reason, not merely the count

The `sql_statement_recompile` Extended Event includes a `recompile_cause` field. Use a **narrow, time-limited event session** targeting the affected database/statement when possible. Extended Events are observability tools but can still add overhead under very high event rates; don't enable an unbounded production trace.

#### SQL Script 04 — Example Extended Events session (disabled)

```sql
/* CASE 018 / 04 — CHANGE EXAMPLE; create in an approved test environment.
   SERVER scope for SQL Server/VM/MI. Azure SQL Database requires
   DATABASE-scoped event sessions and appropriate targets/permissions.
   Filter by database_id and add durable event_file target in production.
   This illustration intentionally does not activate a production session. */
/*
CREATE EVENT SESSION [Case018_RecompileSample] ON SERVER
ADD EVENT sqlserver.sql_statement_recompile
(
    ACTION(sqlserver.database_id, sqlserver.session_id, sqlserver.sql_text)
    WHERE (sqlserver.database_id = 7)
)
ADD TARGET package0.ring_buffer
WITH (MAX_MEMORY = 4 MB, EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS);

ALTER EVENT SESSION [Case018_RecompileSample] ON SERVER STATE = START;
-- Observe briefly, then STOP and DROP after export.
ALTER EVENT SESSION [Case018_RecompileSample] ON SERVER STATE = STOP;
DROP EVENT SESSION [Case018_RecompileSample] ON SERVER;
*/
```

**Interpretation:** A large share marked `OPTION (RECOMPILE) requested` points toward an explicit hint. Other reasons include schema change, statistics change and temp-table changes. Do not classify every recompile involving a temporary table as wasteful; check whether a new plan improves the query enough to justify the compile cost.

### 6. Step 4 — Reproduce the trigger safely

Suppose the problematic procedure contains:

#### SQL Script 05 — Illustrative unnecessary recompile hint

```sql
/* CASE 018 / 05 — STAGING EXAMPLE: replace dbo.SalesOrders.
   Query intentionally shows a common pattern for comparison. */
DECLARE @CustomerID int = 125;

SELECT COUNT_BIG(*) AS OrderCount
FROM dbo.SalesOrders
WHERE CustomerID = @CustomerID
OPTION (RECOMPILE);  -- suspect when invoked very frequently
```

#### SQL Script 06 — Candidate reusable parameterized statement

```sql
/* CASE 018 / 06 — STAGING: stable parameter type and SQL text.
   Test both small and large CustomerID values before approving reuse. */
DECLARE @CustomerID int = 125;
EXEC sys.sp_executesql
   N'SELECT COUNT_BIG(*) AS OrderCount
     FROM dbo.SalesOrders WHERE CustomerID = @p;',
   N'@p int',
   @p = @CustomerID;
```

Compare the two statements at production-like concurrency. `OPTION (RECOMPILE)` may be entirely justified for skewed customer sizes. A lower recompile rate is no victory if the new reused plan becomes dramatically slower for important outliers.

#### Other root causes worth checking

| Evidence | Interpretation | Candidate investigation |
|---|---|---|
| Frequent `OPTION (RECOMPILE)` cause | Explicit hint or code generation | Audit the caller and hint necessity |
| Frequent temp-table changed/deferred compile | Temp-table schema/cardinality behavior | Review temp-table DDL and statement locations |
| Frequent schema changed | Repeated DDL/maintenance | Reduce unnecessary DDL churn |
| Frequent statistics changed | Volatile stats updates | Examine targeted stats and affected plans |
| SET option changed | Different compilation environments | Compare driver sessions and application configuration |

### 7. Step 5 — Containment and lasting correction

**Immediate containment:** Throttle or temporarily disable a known compile-heavy endpoint with business approval; pause noncritical batch jobs; use an approved previous release if code changes caused the spike. Define a rollback trigger (worse p95, error rate, CPU, or throughput) and communicate to the incident owner. Do **not** globally disable automatic statistics updates to reduce recompiles: stale estimates can be more harmful.

**Permanent engineering:** Keep `OPTION (RECOMPILE)` only where replay proves it helps; use stable parameterized commands for reusable workloads; consolidate avoidable temp-table schema changes; avoid unnecessary DDL in hot procedures; choose statistics strategy based on actual cardinality behavior. Compare repeated execution under both uniform and skewed parameter values.

#### SQL Script 07 — Check existing Query Store coverage

```sql
/* CASE 018 / 07 — Read-only, affected database. */
SELECT actual_state_desc, query_capture_mode_desc,
       wait_stats_capture_mode_desc, readonly_reason
FROM sys.database_query_store_options;
```

#### SQL Script 08 — Query Store weighted CPU by plan

```sql
/* CASE 018 / 08 — Read-only. Execution CPU may decline while
   compilation CPU is still high; use alongside compile-rate evidence. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgExecutionCPU_MS
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
WHERE rs.execution_type = 0
GROUP BY p.query_id, p.plan_id
ORDER BY AvgExecutionCPU_MS DESC;
```

### 8. Step 6 — Verify and close

| Metric | Before fix (fictional) | After fix (fictional) |
|---|---:|---:|
| Batch requests/sec | 2,470 | 2,480 |
| Recompilations/sec | 840 | 55 |
| SQL CPU | 87% | 46% |
| Order API p95 | 1,500 ms | 210 ms |
| Worst-case skew parameter | 250 ms | 260 ms |

Use Scripts 02 and 03 over equivalent traffic periods and compare SQL process CPU, business throughput, p95 and p99, and plan behavior. An acceptable recompile rate is workload-specific, so alert on sustained divergence from baseline accompanied by p95 or CPU deterioration.

**Closure record:** incident timeline; originating module and line; specific event `recompile_cause`; selected correction; before/after compiler metrics; parameter outlier tests; rollback commit; assigned monitoring owner.

### 9. Pause & Inspect — Training exercise

Use a parameter-skewed test table: execute a procedure with and without `OPTION (RECOMPILE)` for a tiny customer and a customer with millions of rows. Which setting minimizes *overall* application p95 under mixed traffic? Explain why eliminating compilation at any cost is also a mistake.

### 10. DBA emergency quick-fix card

**Symptom:** CPU is high and compilation counters surge.  
**Confirm:** Release time, batch throughput, proc name.  
**Collect:** Two-sample recompilation rate, `plan_generation_num`, targeted XE cause.  
**Isolate:** Explicit hint? temp-table DDL? stats or schema change?  
**Mitigate:** Rate-limit affected call path with approval.  
**Correct:** Keep only justified recompiles; repair procedure design.  
**Verify:** Lower compilation overhead without worse plan sensitivity or p95.

> **DBA field note:** A good plan is worth making. Paying to make the same plan again 20,000 times an hour deserves an investigation.

*No separate Microsoft Learn references section. Validate XE syntax, scopes, permissions and runtime impact for the exact platform.*


---


---

## Case 019 — High Concurrency Causes Spinlock Contention {#case-019}


> **The emergency question:** Is SQL Server burning CPU while competing to access an internal engine structure rather than executing useful application work?

### 1. The strangest CPU incident of the month

At noon, an online ordering platform sees 95% SQL CPU and growing p95 latency. Yet the top query list looks strangely normal: no single query has enough CPU time to explain the whole spike. The system is processing a sudden wave of short, concurrent requests, and the server is spending a great deal of effort on internal synchronization.

The DBA doesn't immediately blame spinlocks. Instead, they ask: “Could this be query compilation, a worker queue, latch contention, or a hot internal structure? Do we have *interval-based spinlock evidence* that changes with workload concurrency?”

#### Fictional incident

| Metric | Normal | High-concurrency peak |
|---|---:|---:|
| SQL CPU | 37% | 95% |
| Concurrent short requests | 120 | 1,850 |
| Average SQL CPU among sampled top queries | Stable | Mostly stable |
| Spinlock backoffs/sec (candidate class) | 130 | 42,000 |
| App p95 | 190 ms | 2.7 sec |

These figures are examples, not universal thresholds. This is an advanced troubleshooting topic: identifying the spinlock class is only the beginning, not a final root cause.

### 2. Basic discussion — Spinlocks are not ordinary SQL locks

A database transaction lock protects data consistency and can make a request wait on `LCK_M_*`. A spinlock protects a short-lived internal engine structure. A worker repeatedly checks whether the protected structure becomes available; prolonged contention can waste CPU. When spinning does not succeed promptly, the worker may back off/yield.

**Analogy:** Two workers sharing a single pen. For a very short signature, waiting a moment is cheaper than organizing a formal queue. But if 1,000 workers all reach for the same pen, the little shortcut becomes the bottleneck.

Spinlock classes such as `LOCK_HASH`, `SOS_CACHESTORE`, `OPT_IDX_STATS` or `XDESMGR` are diagnostic names. Their meaning, availability and behavior depend on the SQL Server version/build. A label alone does **not** justify any configuration change.

### 3. Step 1 — Confirm what changed and what remains unexplained

Record SQL Server major version, product build and latest cumulative update, startup time, incident timing, application concurrency, plan compilation activity, runnable queues, CPU per query, recent changes to isolation level and transaction volume, and VM/host CPU conditions. Confirm that high CPU isn't simply a different workload mix, a background job, or query-plan regression.

#### SQL Script 01 — Build and startup context

```sql
/* CASE 019 / 01 — Read only. */
SELECT SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('ProductLevel') AS ProductLevel,
       SERVERPROPERTY('ProductUpdateLevel') AS ProductUpdateLevel,
       SERVERPROPERTY('Edition') AS Edition,
       SYSUTCDATETIME() AS CapturedUTC;
SELECT sqlserver_start_time FROM sys.dm_os_sys_info;
```

### 4. Step 2 — Capture spinlock deltas, never reset the counters

`sys.dm_os_spinlock_stats` counters accumulate since startup or their last reset. A lifetime total can look enormous even when there is no current problem. We need two close measurements and the *difference*.

#### SQL Script 02 — Fifteen-second spinlock delta sampler

```sql
/* CASE 019 / 02 — Read only, short snapshot plus WAITFOR 15 seconds.
   Works where sys.dm_os_spinlock_stats is exposed and permissions allow.
   NEVER run DBCC SQLPERF(..., CLEAR) during diagnosis.
   A server restart or another admin reset invalidates deltas. */
IF OBJECT_ID('tempdb..#spin_before019') IS NOT NULL
    DROP TABLE #spin_before019;

SELECT name, spins, collisions, backoffs
INTO #spin_before019
FROM sys.dm_os_spinlock_stats;

DECLARE @t0 datetime2(3) = SYSUTCDATETIME();
WAITFOR DELAY '00:00:15';
DECLARE @elapsed float =
    DATEDIFF_BIG(millisecond, @t0, SYSUTCDATETIME()) / 1000.0;

SELECT TOP (25)
       now.name AS SpinlockClass,
       now.spins - old.spins AS DeltaSpins,
       now.collisions - old.collisions AS DeltaCollisions,
       now.backoffs - old.backoffs AS DeltaBackoffs,
       CAST((now.backoffs - old.backoffs) / NULLIF(@elapsed,0)
            AS decimal(18,2)) AS BackoffsPerSecond,
       CAST((now.spins - old.spins) * 1.0 /
            NULLIF(now.collisions - old.collisions,0)
            AS decimal(18,2)) AS SpinsPerCollisionDelta
FROM sys.dm_os_spinlock_stats AS now
JOIN #spin_before019 AS old ON old.name = now.name
WHERE now.backoffs >= old.backoffs
  AND now.collisions >= old.collisions
  AND now.spins >= old.spins
ORDER BY DeltaBackoffs DESC;

DROP TABLE #spin_before019;
```

**How to read:** The backoff rate shows recent pressure for a class during the sample. Compare multiple intervals at low and high concurrency. A high backoff count isn't itself a measurement of CPU milliseconds; it must be correlated with CPU, scheduler queues and workload throughput.

#### SQL Script 03 — Scheduler runnable queue snapshot

```sql
/* CASE 019 / 03 — Read-only, instantaneous; repeat under load. */
SELECT scheduler_id, runnable_tasks_count,
       active_workers_count, current_tasks_count
FROM sys.dm_os_schedulers
WHERE status = 'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

#### SQL Script 04 — Confirm whether any one query explains CPU

```sql
/* CASE 019 / 04 — Read-only, cumulative plan-cache data.
   CPU is microseconds; cached plans may omit recently evicted workload. */
SELECT TOP (20) query_hash,
       SUM(execution_count) AS Executions,
       CAST(SUM(total_worker_time)/1000.0 AS decimal(18,1)) AS TotalCPU_MS,
       CAST(SUM(total_worker_time)*1.0 /
            NULLIF(SUM(execution_count),0)/1000.0 AS decimal(18,2)) AS AvgCPU_MS
FROM sys.dm_exec_query_stats
GROUP BY query_hash
ORDER BY TotalCPU_MS DESC;
```

### 5. Step 3 — Identify the contested structure, not just its name

Imagine `SOS_CACHESTORE` backoffs soar at the same moment compilations spike and the plan cache fills with single-use SQL. That suggests an area to investigate: application plan churn. Imagine `LOCK_HASH` backoffs rise in step with a huge wave of very short lock-intensive transactions. That may implicate lock-manager access pressure. These are leads; an accurate final diagnosis may require targeted Extended Events or Microsoft Support analysis.

| Evidence pattern | Candidate explanation | Next corroborating evidence |
|---|---|---|
| `SOS_CACHESTORE` backoffs + many one-use plans | Plan-cache/compilation churn | Cached plan counts, compilation deltas, query generator |
| `LOCK_HASH` backoffs + high lock churn | Lock-manager internal contention | Transaction mix, lock activity, concurrency replay |
| `OPT_IDX_STATS` backoffs + related operations | Internal statistics/index activity | Workload timing, compile/stats events, build-level review |
| `XDESMGR` backoffs + transaction storm | Transaction-management contention | Commit rate, transaction patterns, reproduction |
| Spinlock metrics flat, CPU still high | Another CPU source more likely | Revisit queries, compilation, VM and scheduler evidence |

Don't recommend an undocumented trace flag or unsupported internal tuning solely because a spinlock name is familiar. Some severe spinlock issues require supported hotfix/CU analysis, Microsoft Support and stack traces.

### 6. Step 4 — Confirm causality with a concurrency experiment

Use an isolated nonproduction workload generator. Keep the SQL, payload size and data stable while varying concurrent caller count. Collect spinlock deltas, scheduler queues, CPU, overall throughput, query count and p95.

#### Example workload test (fictional)

| Concurrent clients | Throughput/min | CPU | Backoffs/sec | p95 |
|---|---:|---:|---:|---:|
| 100 | 9,200 | 38% | 200 | 110 ms |
| 500 | 19,500 | 72% | 7,800 | 270 ms |
| 1,500 | 18,100 | 96% | 42,000 | 2.4 sec |

Beyond 500 clients, more concurrency reduces throughput and increases backoffs. This *supports* contention as a bottleneck candidate; the exact internal path still must be proven.

### 7. Step 5 — Mitigate safely and find a supported permanent fix

**Containment:** With incident approval, rate-limit the confirmed high-concurrency endpoint, adjust the client pool maximum or partition call scheduling to reduce simultaneous contention. Don't indiscriminately drop connections: monitor business errors, backlog, p95, fairness and retry storms. Define a rollback trigger and a plan for queued work.

**Permanent correction:** Reduce wasteful request fan-out; parameterize excessive ad hoc SQL where applicable; tune hot transaction paths; eliminate avoidable repeated metadata/lookup operations; consider application-level sharding/partitioning only after proving a logical hotspot; update to a supported, tested CU if a documented fix matches the build and symptoms.

#### SQL Script 05 — Inspect cache churn as one possible correlate

```sql
/* CASE 019 / 05 — Read only; cache stats are a corroborating clue,
   not an automatic explanation for every spinlock class. */
SELECT objtype, cacheobjtype,
       COUNT_BIG(*) AS Entries,
       CAST(SUM(CAST(size_in_bytes AS bigint))/1048576.0
            AS decimal(18,2)) AS CacheMB
FROM sys.dm_exec_cached_plans
WHERE usecounts = 1
GROUP BY objtype, cacheobjtype
ORDER BY CacheMB DESC;
```

#### Advanced escalation

If counters and workload reproduction point to persistent internal contention but the cause remains unclear, capture limited Extended Events with assistance from Microsoft Support. The `spinlock_backoff` family of events and stack analysis can be high-volume and difficult to interpret. Do not enable unbounded event capture in production. SQL Server 2025 has additional spinlock observability with specific conditions, but do not enable trace flags or modify global internals without documented version-specific justification and approval.

### 8. Step 6 — Verify after mitigation and correction

| Metric | Incident (illustrative) | After correction (illustrative) |
|---|---:|---:|
| CPU | 95% | 55% |
| Backoffs/sec (same class) | 42,000 | 1,400 |
| Peak throughput/min | 18,100 | 23,500 |
| p95 | 2.7 sec | 280 ms |
| Scheduler runnable queue | Elevated | Near baseline |

Compare the same high-concurrency replay and a real peak window. Avoid claiming victory from lower spin counts alone if throughput falls. Verify no starvation, retry storm, timeout increase or business correctness regression. Store the incident delta intervals, SQL build/CU, workload, mitigation approval and owner.

### 9. Pause & Inspect — Hands-on exercise

Create a nonproduction concurrent workload with a configurable number of client sessions. Collect Script 02 at 50, 200 and 800 callers. Explain when the relationship between increased concurrency and decreased throughput becomes convincing. List at least two alternative CPU causes to rule out.

### 10. DBA emergency quick-fix card

**Symptom:** Very high CPU, no obvious high-CPU query, extreme concurrency.  
**Collect:** Build/CU, 15-sec spinlock deltas, runnable queues, query and compile evidence.  
**Isolate:** Compare normal versus peak; determine class and suspected engine structure.  
**Mitigate:** Rate-limit verified hot path, not instance restart.  
**Correct:** Supported workload redesign or documented vendor fix.  
**Verify:** Backoff rate *plus* business throughput, CPU and p95.

> **DBA field note:** When everybody reaches for the same doorknob, buying a faster doorknob isn't always the answer. Sometimes you need fewer people arriving at once—and sometimes you need the vendor to fix the door.

*No separate Microsoft Learn references section. Spinlock remedies are version- and support-sensitive; verify with vendor documentation and controlled evidence.*


---


---

## Case 020 — Virtual Machine CPU Contention Slows SQL Server {#case-020}

**Note:** Azure SQL Database and Azure SQL Managed Instance are managed services; tenant DBAs do not have the same host/hypervisor telemetry or VM sizing controls.  

> **The emergency question:** Is SQL Server actually using the available CPU capacity, or is the VM waiting for processor time that its host or service tier cannot supply?

### 1. The virtual machine that wasn't as fast as it looked

At 3 PM, your ERP application slows dramatically. SQL Server's top cached queries look reasonable, and the SQL process appears to use only 45% CPU inside the guest. Yet interactive response times triple. The infrastructure engineer says, “The VM has 16 vCPUs; it should be fine.”

The DBA asks: “Are those vCPUs getting scheduled when our workload needs them? Are we hitting a burst credit limit, contention on a shared host, an OS process that SQL doesn't own, or a NUMA/oversubscription problem?”

Unlike adding a missing index, solving this requires cooperation between DBAs, virtualization engineers, operating-system administrators and cloud operations. SQL Server can reveal symptoms, but **cannot by itself prove hypervisor scheduling delay**.

#### Fictional incident snapshot

| Metric | Healthy | Incident |
|---|---:|---:|
| SQL process CPU | 43% | 45% |
| Application p95 | 260 ms | 2.9 s |
| Runnable tasks per scheduler | Near zero | Elevated |
| Hypervisor scheduling delay (vendor metric) | Low | High |
| CPU credits (if burstable Azure VM) | Adequate | Depleted |

**These readings are illustrative.** CPU credits are relevant only for burstable VM sizes. Not every hypervisor exposes the same ready/steal counters, and Azure tenant-level metrics may not directly reveal CPU ready time.

### 2. Basic discussion — VCPU allocation is not a guarantee of immediate CPU service

A vCPU is a scheduled execution resource. On an oversubscribed host, a guest might wait for the physical CPU to schedule its work. VMware may expose CPU Ready; Linux guests may expose steal time; Hyper-V and Azure offer different metric sets. An Azure B-series burstable VM may also be throttled when it exhausts its CPU credit budget. These are **distinct mechanisms** and should not be treated as interchangeable.

Think of reserving 16 desks in a busy shared office. The reservation exists, but if the building's facilities cannot serve all teams simultaneously, productivity suffers despite the desks being labeled as available.

### 3. Step 1 — Confirm exactly what is virtualized

Capture VM type/SKU, vCPU and memory size, Windows/Linux version, SQL Server version/build, NUMA layout, storage type, power policy, hypervisor vendor and host cluster, noisy-neighbor information where available, recent live migrations or scaling, and timestamps. Compare SQL host CPU, guest CPU and application p95 on the same UTC timeline. Confirm whether application concurrency changed.

#### SQL Script 01 — SQL Server/OS environment

```sql
/* CASE 020 / 01 — Read-only, SQL Server installed on VM.
   Product/edition info does NOT identify Azure vs on-prem hypervisor. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition,
       @@SERVERNAME AS InstanceName;
SELECT cpu_count, scheduler_count, hyperthread_ratio,
       physical_memory_kb, sqlserver_start_time
FROM sys.dm_os_sys_info;
```

### 4. Step 2 — Inspect SQL's internal picture of CPU pressure

#### SQL Script 02 — Scheduler monitor ring-buffer CPU samples

```sql
/* CASE 020 / 02 — Read-only. Diagnostic internal ring-buffer format
   can change by SQL Server version/build; validate XML paths.
   ProcessUtilization is SQL-process CPU; SystemIdle is OS idle.
   Neither is a direct hypervisor CPU-ready/steal measurement. */
SELECT TOP (25)
       rb.[timestamp] AS EngineTicks,
       info.ms_ticks - rb.[timestamp] AS ApproxSampleAgeMS,
       x.rec.value('(/Record/SchedulerMonitorEvent/SystemHealth/ProcessUtilization)[1]',
                   'int') AS SQLProcessCPUPercent,
       x.rec.value('(/Record/SchedulerMonitorEvent/SystemHealth/SystemIdle)[1]',
                   'int') AS SystemIdlePercent
FROM sys.dm_os_ring_buffers AS rb
CROSS JOIN sys.dm_os_sys_info AS info
CROSS APPLY (SELECT TRY_CAST(rb.record AS xml) AS rec) AS x
WHERE rb.ring_buffer_type = 'RING_BUFFER_SCHEDULER_MONITOR'
  AND x.rec.exist('/Record/SchedulerMonitorEvent/SystemHealth') = 1
ORDER BY rb.[timestamp] DESC;
```

**How to read:** If the SQL process consumes only moderate CPU but the guest is not idle, another OS process may be using the remainder. If both SQL and the guest are mostly idle while requests suffer scheduling delay, examine scheduler queues, application waits and hypervisor metrics. Don't infer host contention from this DMV alone.

#### SQL Script 03 — Scheduler queues and worker counts

```sql
/* CASE 020 / 03 — Read-only instantaneous snapshot; repeat during
   the event. Runnable count alone has many possible causes. */
SELECT scheduler_id, parent_node_id,
       runnable_tasks_count, current_tasks_count,
       active_workers_count, current_workers_count
FROM sys.dm_os_schedulers
WHERE status = 'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

#### SQL Script 04 — Active SQL requests by CPU and elapsed time

```sql
/* CASE 020 / 04 — Read-only. Cumulative request CPU is not CPU%.
   Compare workload and wait type to rule out expensive SQL plans. */
SELECT TOP (25) session_id, status,
       cpu_time AS CPU_MS,
       total_elapsed_time AS Elapsed_MS,
       logical_reads,
       wait_type, blocking_session_id, dop
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

#### SQL Script 05 — NUMA and scheduler placement

```sql
/* CASE 020 / 05 — Read-only; hardware/soft-NUMA mapping.
   No automatic tuning conclusion follows from a single result. */
SELECT node_id, memory_node_id,
       online_scheduler_count, active_worker_count,
       processor_group
FROM sys.dm_os_nodes
WHERE node_state_desc = 'ONLINE'
ORDER BY node_id;
```

### 5. Step 3 — Correlate SQL Server with guest and hypervisor telemetry

Request a shared dashboard at **the same time resolution and time zone** for: SQL process CPU, guest processor utilization and queue length, SQL runnable queues, query CPU and waits, host CPU scheduling delay if exposed by the hypervisor, VM throttling/credit metrics where relevant, and concurrent application requests.

#### What to collect outside SQL Server

| Hosting platform | Useful evidence | Important caveat |
|---|---|---|
| VMware | CPU Ready, Co-Stop, host oversubscription | Interpret using vendor-specific units and VM scheduling context |
| Linux VM | CPU steal time, load, guest CPU | Steal is not a universal direct indicator on every platform |
| Hyper-V | Host logical-processor load, VM CPU demand and hypervisor performance | Exact counters and meanings vary by Hyper-V version |
| Azure B-series VM | CPU Credits Remaining, CPU Credits Consumed, Percentage CPU | Only applicable to burstable sizes; depleted credits can throttle sustained CPU |
| Other Azure VM sizes | Guest CPU, Azure Monitor platform metrics, VM SKU limits, support diagnostics | Azure Monitor may not expose direct CPU Ready Time to the tenant |

**Critical interpretation:** A high SQL runnable-task count can also arise from *genuinely high SQL CPU demand*, a bad execution plan, excessive parallelism, or other competition inside the guest. You must rule those out before blaming a noisy neighbor.

#### Example hypothesis matrix

| Observation | Most useful next check | Candidate cause |
|---|---|---|
| SQL CPU high, SQL top-query CPU high | Query Store plans and reads | Query inefficiency |
| Guest CPU high, SQL CPU moderate | Other OS processes/agents | Non-SQL guest process |
| B-series credits depleted, CPU performance drops | Azure credit timeline and sustained demand | Burstable throttling |
| Vendor ready/steal high, SQL workloads queue | Host cluster, oversubscription, VM scheduling | Host contention |
| CPU healthy, `PAGEIOLATCH_*` high | Storage latency | I/O bottleneck, not CPU |
| CPU moderate, `THREADPOOL` high | Active worker counts and blocking | Worker exhaustion |

### 6. Step 4 — Reproduce under known load

Replay the same workload at a measured concurrency level on an equivalent VM size. Keep database size, SQL settings, query mix and VM demand stable. Test at multiple times or placement configurations if permitted. If burstable, compare performance when CPU credits are healthy and when sustained CPU demand reaches the credit limit. **Do not deliberately exhaust production CPU credits for a demonstration.**

#### Script 06 — Query Store CPU by historical time interval

```sql
/* CASE 020 / 06 — Read-only, run in affected database.
   Demonstrates whether the SQL workload itself became more CPU-expensive.
   Query Store runtime CPU is in microseconds. */
SELECT i.start_time AS IntervalStartUTC,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
         / NULLIF(SUM(rs.count_executions),0) / 1000.0
         AS decimal(18,2)) AS AvgQueryCPU_MS
FROM sys.query_store_runtime_stats AS rs
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE rs.execution_type = 0
  AND i.start_time >= DATEADD(DAY,-2,SYSUTCDATETIME())
GROUP BY i.start_time
ORDER BY i.start_time DESC;
```

**Note:** An all-query average can change when the mix of statements changes. For rigorous comparisons, keep the *same query_id/plan and parameter shapes* where possible.

### 7. Step 5 — Safe mitigation and lasting correction

**Immediate mitigation:** If the infrastructure team confirms scheduling/throttling, consider reducing a noncritical concurrent batch, changing VM size or moving the workload to an approved host pool. For a burstable Azure VM serving sustained database traffic, evaluate a non-burstable, properly sized SKU if business and budget support it. VM resize can require a restart, planned downtime and connection interruption. Do not presume a dedicated host or larger vCPU count is the best first answer.

**Permanent solution:** Right-size vCPU and memory using a sustained workload baseline; check SQL MAXDOP/soft-NUMA interaction; avoid oversubscribed host configurations where possible; review SQL/OS power plans where supported; and still tune top SQL CPU consumers to reduce baseline demand. Review disk IOPS, storage throughput, network, licensing and monthly cloud cost to avoid moving one bottleneck into another resource.

#### Controlled action card

- **Operator/approver:** DBA lead plus cloud/virtualization owner and application owner.
- **Proposed action:** For example, move an eligible Azure workload from a credit-constrained burstable size to a suitable general-purpose VM size.
- **Expected side effects:** VM restart or temporary application reconnection, price/region/availability differences.
- **Preconditions:** Backups, failover plan, availability design and workload baseline verified.
- **Rollback trigger:** Worse p95/throughput, incompatible dependencies, unacceptable costs or new bottlenecks.
- **Rollback action:** Restore the approved previous VM/SKU/placement if supported, with a planned service window.

### 8. Step 6 — Verify and close

| Metric | Incident (fictional) | Post-change (fictional) |
|---|---:|---:|
| App p95 | 2.9 s | 320 ms |
| SQL per-query CPU | 42 ms | 41 ms |
| Runnable scheduler queues | Elevated | Near baseline |
| Host scheduling delay / throttle | Elevated | No longer sustained |
| Business throughput/min | 1,100 | 1,520 |
| Monthly infrastructure cost | Baseline | Within approved budget |

An unchanged CPU per query coupled with much better end-to-end latency and improved scheduling telemetry would support an infrastructure scheduling explanation. Confirm using actual guest and host evidence, not the SQL ring-buffer sample alone. Run at peak concurrency, check OLTP writes and reports, and document expected cloud spend.

### 9. Pause & Inspect — DBA lab

Compare the same representative workload on two authorized nonproduction VM configurations. Collect SQL request CPU, guest CPU, scheduler queues, workload p95 and host scheduling metrics where available. Explain why adding vCPUs may *fail* to help a storage-bound query, and why SQL process CPU% alone doesn't measure host contention.

### 10. Emergency DBA quick-fix card

**Symptom:** Slow SQL on VM, SQL process CPU doesn't explain elapsed time.  
**Collect:** SQL ring-buffer approximation, runnable queues, top queries, guest OS and hypervisor metrics.  
**Isolate:** Query demand versus guest process versus host scheduling versus burst-credit limit.  
**Mitigate:** Authorized workload rate limit, host placement or VM sizing change.  
**Correct:** Right-size and optimize with VM/NUMA/SQL evidence and cost review.  
**Verify:** Equivalent demand, latency, host scheduling data, SQL CPU per query, throughput and cost.

> **DBA field note:** Sixteen vCPUs on paper do not promise sixteen processors available whenever your query rings the bell. Measure actual scheduling before blaming SQL Server—or the hardware vendor.

*No separate Microsoft Learn references section. Some host metrics and remediation choices require virtualization team/vendor access; SQL DMVs alone cannot establish a hypervisor diagnosis.*
