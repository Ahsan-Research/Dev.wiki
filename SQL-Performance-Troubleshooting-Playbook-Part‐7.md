

# Part VII — Query Store, Extended Events and Wait Forensics {#part-07}

*Build reliable incident evidence with Query Store, Extended Events and waits.*

## Case 061 — Query Store Stops Capturing Important Evidence {#case-061}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** Recent queries and plans disappear from Query Store reports although application traffic is still running.  
**Primary starting evidence:** sys.database_query_store_options actual state, read-only reason, used quota, capture mode, and recent interval counts  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 09:18 the support manager asks why the database performance dashboard went blank just as checkout latency rose. The application certainly did not stop executing SQL: API gateways are logging successful and timed-out calls, and active session snapshots show queries running. The Query Store report, however, appears to stop at 08:43. Someone suggests restarting the SQL service to “wake up the monitor.” A senior DBA recognizes the distinction between missing workload and missing evidence. After the team verifies the correct database and its UTC clock, the Query Store desired state reads READ_WRITE while the actual state reads READ_ONLY. Its storage quota is nearly full. Retention cleanup was disabled during an earlier incident, and the workload now generates many different statement variants. The case is not about making Query Store faster at collecting data; it is about making sure the evidence recorder has enough room and a sustainable capture policy.
The DBA explicitly avoids clearing Query Store. The older plans are valuable for comparing the current regression with last week. Instead, they identify storage quota, cleanup policy, capture mode and query diversity, gain approval for a bounded capacity-policy adjustment, and monitor fresh runtime intervals appearing after the change. A Query Store that returns to READ_WRITE does not magically reconstruct a missing hour; the team attaches app traces and approved XE captures for that period, clearly marking the gap.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Query Store state | READ_WRITE | READ_ONLY | READ_WRITE |
| Stored quota use | 68% | 99.7% | 76% |
| Fresh runtime intervals | Yes | No | Yes |
| Checkout p95 | 260 ms | 3.2 s | 270 ms |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Query Store retains query texts, plans, aggregated runtime statistics and optionally wait categories inside each database. Its desired configuration is not necessarily its actual state. When capacity or other conditions prevent writes, the historical rows remain queryable even though newer observations stop arriving. Automatic cleanup and a reasonable MAX_STORAGE_SIZE_MB limit help avoid recurrent quota exhaustion. AUTO capture may deliberately ignore infrequent inexpensive statements; that is a different mechanism from Query Store being READ_ONLY. Do not conflate persisted plan inventory with proof of continuous monitoring.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** The diagnostic fork is straightforward: if actual state is READ_ONLY, investigate the reason bitmask and storage quota before changing capture mode. If actual state is READ_WRITE but one query is absent, switch to Case 063. If a query exists but its waits are absent, check WAIT_STATS_CAPTURE_MODE. Never interpret current_storage_size_mb as free filesystem capacity; both storage quota and database file capacity matter. Compare Query Store growth rate with data-retention policy and the number of distinct query texts after any deployment or ORM upgrade. A temporary increase in quota is a measured bridge, not a permanent substitute for controlling unnecessary query diversity.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 061, capture the immediate evidence target: **sys.database_query_store_options actual state, read-only reason, used quota, capture mode, and recent interval counts**. The working symptom is **recent queries and plans disappear from query store reports although application traffic is still running**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 02. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Count captured plans and queries over recent hours

**Purpose:** Check that the recorder is capturing current intervals, not merely displaying historic rows. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 03. */
/* Query Store inventory over the last four UTC hours. READ ONLY. */
DECLARE @StartUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT COUNT(DISTINCT q.query_id) AS CapturedQueries,
       COUNT(DISTINCT p.plan_id) AS CapturedPlans,
       MIN(i.start_time) AS EarliestInterval,
       MAX(i.end_time) AS LatestInterval
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE i.start_time >= @StartUTC;
```

**Interpretation:** An absence of fresh intervals might reflect no executions, Query Store state, filtered capture, delayed persistence, or permissions. Correlate with independent application requests before declaring an outage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Inspect Query Store query context and compile counts

**Purpose:** Context settings and module identity can create separate query entries for superficially identical statements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 04. */
/* READ ONLY. Query rows are scoped to this database. */
SELECT TOP (30) query_id,query_text_id,object_id,
       context_settings_id,count_compiles,
       last_compile_start_time,last_execution_time,
       avg_compile_duration
FROM sys.query_store_query
ORDER BY last_execution_time DESC;
```

**Interpretation:** An empty set does not prove an operation did not run; Query Store policies, timing, recompilation, scope and statement form affect visibility. Compile duration units are microseconds. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 05. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Find a query by text, preserving query IDs and plan context

**Purpose:** Search for the exact statement in the correct database, instead of trusting a query hash in a different plan cache. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 06. */
/* Use a NON-SENSITIVE, distinctive SQL fragment. READ ONLY. */
DECLARE @Fragment nvarchar(100)=N'OrderHistory';
SELECT TOP (30) q.query_id, q.query_text_id,
       q.object_id, q.context_settings_id, q.last_execution_time,
       LEFT(t.query_sql_text,400) AS SqlFragment
FROM sys.query_store_query_text AS t
JOIN sys.query_store_query AS q ON q.query_text_id=t.query_text_id
WHERE t.query_sql_text LIKE N'%'+@Fragment+N'%'
ORDER BY q.last_execution_time DESC;
```

**Interpretation:** Multiple query_ids for visually similar text are possible because module and context settings differ. Do not publish raw SQL text containing sensitive literal values. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Confirm database Query Store wait collection option

**Purpose:** Query Store query-level waits can be absent because capture is off even when the Query Store itself records plans. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 07. */
/* READ ONLY. Query Store wait statistics collection policy. */
SELECT desired_state_desc,actual_state_desc,
       wait_stats_capture_mode_desc,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Plan/runtime data and wait telemetry have different capture controls. Verify the exact wait capture mode; there is no retrospective recovery for intervals not collected. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 08. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 09. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Change-controlled Query Store policy example (disabled)

**Purpose:** Shows the shape of a reversible correction while preventing accidental production changes. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 10. */
/* CHANGE-CONTROL ONLY: NEVER EXECUTE AS PART OF DIAGNOSIS.
   Replace database name; capture old settings and confirm disk headroom.
   This example is intentionally commented out.
ALTER DATABASE [YourDatabase]
 SET QUERY_STORE (MAX_STORAGE_SIZE_MB=2048,
                  SIZE_BASED_CLEANUP_MODE=AUTO,
                  OPERATION_MODE=READ_WRITE);
-- ROLLBACK: restore the recorded MAX_STORAGE_SIZE_MB and state.
*/
SELECT N'No configuration has been changed' AS SafetyCheck;
```

**Interpretation:** A quota increase does not recreate evidence that was never captured. Do not CLEAR Query Store just to restore READ_WRITE: clearing destroys historical evidence and may remove plan-forcing state. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Inspect Query Store storage usage and freshness

**Purpose:** An approaching storage cap warns that important future incident evidence may not be written. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 11. */
/* READ ONLY. Size is database-internal Query Store usage, not drive free space. */
SELECT actual_state_desc,desired_state_desc,
       current_storage_size_mb,max_storage_size_mb,
       CAST(current_storage_size_mb*100.0/
            NULLIF(max_storage_size_mb,0) AS decimal(6,2)) AS PctQuotaUsed,
       readonly_reason,flush_interval_seconds
FROM sys.database_query_store_options;
```

**Interpretation:** Compare growth per day and cleanup state. A higher quota must still fit the SQL database storage service tier and business retention budget. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Report interval-level execution counts for one query

**Purpose:** Align plan performance with the incident rather than mixing weeks of healthy and bad measurements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 061 — Script 12. */
/* Aggregate Query Store data, including in-memory/current interval rows. */
DECLARE @QueryID bigint=42;
SELECT i.start_time,i.end_time,p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_duration*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgCPU_ms
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE p.query_id=@QueryID AND i.start_time>DATEADD(day,-2,SYSUTCDATETIME())
GROUP BY i.start_time,i.end_time,p.plan_id
ORDER BY i.start_time DESC;
```

**Interpretation:** Changes in the number of requests or parameter mix are material. Use `execution_type` when separately quantifying client-aborted and exception-aborted queries. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Quota/cleanup failure | actual_state READ_ONLY; quota reached; size cleanup disabled | Increase quota or re-enable supported cleanup after checking free space |
| Intentional capture policy | actual_state READ_WRITE; mode AUTO or CUSTOM; short query missing | Review policy and capture targeted evidence without flooding store |
| Wrong database or time window | Application routed to another database, UTC/offset mismatch | Align correlation ID, database identity and time windows |
| Store ERROR or other read-only reason | ERROR state, reason bits or write blockage | Follow documented recovery after preserving evidence; avoid reflexive clearing |

**1. Quota/cleanup failure.** If the test shows *actual_state read_only; quota reached; size cleanup disabled*, prioritize *increase quota or re-enable supported cleanup after checking free space*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Intentional capture policy.** If the test shows *actual_state read_write; mode auto or custom; short query missing*, prioritize *review policy and capture targeted evidence without flooding store*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Wrong database or time window.** If the test shows *application routed to another database, utc/offset mismatch*, prioritize *align correlation id, database identity and time windows*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Store ERROR or other read-only reason.** If the test shows *error state, reason bits or write blockage*, prioritize *follow documented recovery after preserving evidence; avoid reflexive clearing*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Assign an incident commander and a database owner. Preserve a snapshot of store configuration and representative historical plans before any changes. If the primary issue is quota, calculate a bounded increase in MAX_STORAGE_SIZE_MB that fits database capacity and future growth; combine it with supported size-based cleanup. Record old settings, resource headroom, approval and rollback. If quota cannot be increased safely, collect alternative approved traces and application telemetry while the team reduces ad hoc text proliferation. Never enable indiscriminate ALL capture on a high-frequency tenant database without a test; the forensic tool must not become the new incident.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 061; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Adopt a capacity-and-retention budget: Query Store utilization percent, query/plan growth per day, interval freshness, capture mode and cleanup state are operational metrics. Parameterize unnecessary literal variants in application SQL. In staging replay, verify that the policy retains the critical query families while limiting excessive plan churn. Test both busy hour and quiet period because AUTO capture policies are based on query activity. Document when a support engineer should switch from Query Store to application tracing, XE, or live DMVs.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

Create a nonproduction database with Query Store enabled, record its quota and capture mode, then execute two parameterized statement families and a burst of unique ad hoc statements at safe volume. Observe query-text growth and current storage size. Do not deliberately fill the production database or issue CLEAR. For an instructor-controlled sandbox only, adjust an appropriate small quota while following an explicit rollback worksheet. Verify actual_state_desc and interval freshness after returning to the approved baseline.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Recent queries and plans disappear from Query Store reports although application traffic is still running.

**First evidence:** sys.database_query_store_options actual state, read-only reason, used quota, capture mode, and recent interval counts.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Quota/cleanup failure, Intentional capture policy, Wrong database or time window, Store ERROR or other read-only reason. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 062 — A Forced Plan Becomes Worse as Data Changes {#case-062}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** A previously helpful forced plan now creates high CPU, reads, spills or timeout rates as rows and parameter distributions change.  
**Primary starting evidence:** sys.query_store_plan is_forced_plan, failure reason, plans by query_id, runtime by time interval and representative parameters  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

It is 10:06 on a Monday. The Order History endpoint that was saved by an emergency plan force two months ago is slow again. A developer argues that the fix cannot be a plan regression because the old “good plan” is still marked forced. The DBA asks a more useful question: good for which parameters and data distribution? The customer table has tripled in size since the original incident, and enterprise customers now generate orders a hundred times more often than small customers. A nested-loops plan with repeated key lookups was excellent for a customer with twelve orders. The same plan may be ruinous when a customer has 900,000.
The DBA links query_id to plan_id and reviews Query Store runtime statistics within comparable time windows. Small-customer requests are still fast; large-customer calls produce far more reads. The plan is indeed forced, but that status does not mean every execution is efficient. Instead of immediately unforcing in production, the team captures the original state, tests small and large parameter classes in staging, and develops a better indexed or query-shaped solution. During containment, an approved, narrow application routing policy keeps the worst parameter class away from peak checkout while a safe plan strategy is tested. The post-change comparison measures the entire traffic mix, not the fastest demo query.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Large customer CPU/exec | 40 ms | 2,600 ms | 95 ms |
| Large customer logical reads | 2,900 | 170,000 | 4,100 |
| Small customer p95 | 90 ms | 100 ms | 95 ms |
| Combined API p95 | 260 ms | 4.1 sec | 300 ms |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Query Store plan forcing directs the optimizer toward a recorded plan shape at compilation time. It is an operational mitigation, not a guarantee of stable runtime across all parameter values forever. Table cardinality, distribution, statistics, schema, and memory needs change. A forced plan can fail to apply, too; failure counters and reason text distinguish a force request from a successful, healthy execution. Even if force is active, parameter sensitivity can make one shape unsuitable for all tenants. SQL Server's parameter-sensitive optimizations may require removing the forcing constraint as part of the final tested architecture.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Group executions into representative parameter classes: small, medium, large tenants and selective versus broad date ranges. Query Store aggregated averages alone can hide an expensive outlier. If only large tenants regress, isolate cardinality and lookup cost; if every tenant regresses at the same time, inspect recent platform changes and plan forcing failures. Compare plan alternatives with identical data, parameter types and session settings. Do not unforce based solely on a “higher average duration” chart if concurrency and workload composition changed simultaneously.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 062, capture the immediate evidence target: **sys.query_store_plan is_forced_plan, failure reason, plans by query_id, runtime by time interval and representative parameters**. The working symptom is **a previously helpful forced plan now creates high cpu, reads, spills or timeout rates as rows and parameter distributions change**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 02. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Review plan forcing state and failures

**Purpose:** Plan forcing is a mitigation, not a promise that the optimizer can continue applying a historical plan. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 03. */
/* Catalog inspection only. READ ONLY. */
SELECT TOP (40) p.query_id,p.plan_id,p.is_forced_plan,
       p.force_failure_count,p.last_force_failure_reason_desc,
       p.is_parallel_plan,p.last_execution_time
FROM sys.query_store_plan AS p
WHERE p.is_forced_plan=1 OR p.force_failure_count>0
ORDER BY p.last_execution_time DESC;
```

**Interpretation:** A forced plan can compile with a different shape or fail entirely. Check force_failure_count and reason, then verify runtime with representative small and large parameter values. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Find a query by text, preserving query IDs and plan context

**Purpose:** Search for the exact statement in the correct database, instead of trusting a query hash in a different plan cache. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 04. */
/* Use a NON-SENSITIVE, distinctive SQL fragment. READ ONLY. */
DECLARE @Fragment nvarchar(100)=N'OrderHistory';
SELECT TOP (30) q.query_id, q.query_text_id,
       q.object_id, q.context_settings_id, q.last_execution_time,
       LEFT(t.query_sql_text,400) AS SqlFragment
FROM sys.query_store_query_text AS t
JOIN sys.query_store_query AS q ON q.query_text_id=t.query_text_id
WHERE t.query_sql_text LIKE N'%'+@Fragment+N'%'
ORDER BY q.last_execution_time DESC;
```

**Interpretation:** Multiple query_ids for visually similar text are possible because module and context settings differ. Do not publish raw SQL text containing sensitive literal values. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Compare one query across plans and representative windows

**Purpose:** Compare weighted averages by plan ID rather than averaging averages without execution counts. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 05. */
/* Set @QueryID from earlier evidence. SQL times in microseconds. */
DECLARE @QueryID bigint=42;
SELECT p.plan_id,p.is_forced_plan,p.is_parallel_plan,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS CPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS Duration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS Reads
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
WHERE p.query_id=@QueryID AND r.execution_type=0
GROUP BY p.plan_id,p.is_forced_plan,p.is_parallel_plan
ORDER BY Executions DESC;
```

**Interpretation:** The query has no time filter: use it only for exploratory context. For incident proof join runtime_stats_interval and filter a matched window. Parameter distributions and result size can invalidate simple plan comparisons. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 06. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 07. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Check Query Store hints without applying changes

**Purpose:** A query-scoped hint can silently become incompatible with new schema, other hints or workload changes. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 08. */
/* Requires Query Store hints support (SQL Server 2022+ / eligible Azure). */
SELECT query_id,query_hint_text,
       query_hint_failure_count,last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_hint_failure_count DESC;
```

**Interpretation:** Absence of rows means no Query Store hints in this database; it does not prove there are no OPTION() hints in SQL text or plan guides. On older SQL Server versions, skip this view. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 09. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Documented force/unforce workflow (disabled)

**Purpose:** A previous plan can offer temporary recovery only when representative parameter classes are tested. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 10. */
/* USE ONLY AFTER APPROVED STAGING TESTS.
DECLARE @QueryID bigint=42, @GoodPlanID bigint=100;
EXEC sys.sp_query_store_force_plan
     @query_id=@QueryID,@plan_id=@GoodPlanID;
-- ROLLBACK:
EXEC sys.sp_query_store_unforce_plan
     @query_id=@QueryID,@plan_id=@GoodPlanID;
*/
SELECT N'Plan forcing intentionally disabled' AS SafetyCheck;
```

**Interpretation:** Record who approved it, the exact query_id/plan_id, previous forcing state, and rollback decision point. Verify failure counters and runtime after forcing. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Count captured plans and queries over recent hours

**Purpose:** Check that the recorder is capturing current intervals, not merely displaying historic rows. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 11. */
/* Query Store inventory over the last four UTC hours. READ ONLY. */
DECLARE @StartUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT COUNT(DISTINCT q.query_id) AS CapturedQueries,
       COUNT(DISTINCT p.plan_id) AS CapturedPlans,
       MIN(i.start_time) AS EarliestInterval,
       MAX(i.end_time) AS LatestInterval
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE i.start_time >= @StartUTC;
```

**Interpretation:** An absence of fresh intervals might reflect no executions, Query Store state, filtered capture, delayed persistence, or permissions. Correlate with independent application requests before declaring an outage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 062 — Script 12. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Forced plan outlives data distribution | Same forced plan, large-tenant reads and CPU rise | Test indexes, predicate change, PSP-sensitive strategy |
| Forcing fails | force_failure_count rises; last_force_failure_reason_desc | Resolve incompatible object/index or hint; no blind repetition |
| Application result shape changed | Returned rows or columns grow without plan change | Reduce request payload or add pagination |
| Storage or concurrency incident | All plans suffer similar I/O or lock waits | Investigate platform bottleneck before plan changes |

**1. Forced plan outlives data distribution.** If the test shows *same forced plan, large-tenant reads and cpu rise*, prioritize *test indexes, predicate change, psp-sensitive strategy*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Forcing fails.** If the test shows *force_failure_count rises; last_force_failure_reason_desc*, prioritize *resolve incompatible object/index or hint; no blind repetition*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Application result shape changed.** If the test shows *returned rows or columns grow without plan change*, prioritize *reduce request payload or add pagination*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Storage or concurrency incident.** If the test shows *all plans suffer similar i/o or lock waits*, prioritize *investigate platform bottleneck before plan changes*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Treat an existing forced plan as production configuration. Record query_id, plan_id, owner, date of original force, current failure counters and rollback. Coordinate with the application team to throttle or schedule the heavy request class if business-approved. A different good plan may be forceable only after a representative A/B benchmark. Do not force a randomly selected plan_id from a different query_id; do not apply global cache clearing. If unforcing is authorized, monitor SQL CPU, p95, large-tenant correctness and regressions immediately.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 062; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Fix the query's access pattern and statistics, not just its plan metadata. Test whether a more selective index, a smaller projection, stable pagination or parameter-sensitive engine behavior can serve both small and large request shapes. Remove emergency force only after the alternative passes workload replay; record the date and owner in a forced-plan inventory. Add periodic review for forced plans after substantial data growth, index changes, schema deployments and service-tier changes.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

In an isolated lab, use an orders table with strongly skewed CustomerID distribution. Capture at least two plans under controlled parameters, then compare the same statement across tiny and huge customers. Record CPU, logical reads, plan XML and result counts. If Query Store is available, demonstrate force/unforce only under lab change control, retaining exact IDs and cleanup steps. Show why the minimum average latency for one parameter is not the minimum p95 for all parameters.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** A previously helpful forced plan now creates high CPU, reads, spills or timeout rates as rows and parameter distributions change.

**First evidence:** sys.query_store_plan is_forced_plan, failure reason, plans by query_id, runtime by time interval and representative parameters.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Forced plan outlives data distribution, Forcing fails, Application result shape changed, Storage or concurrency incident. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 063 — A Critical Query Is Missing from Query Store {#case-063}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** The most important timed-out API call has no matching Query Store row even though the database service is healthy.  
**Primary starting evidence:** Confirm database scope and query text/context, capture mode AUTO/CUSTOM/NONE, activity frequency, application command shape and Query Store freshness  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 14:20 the support team reports a sporadic one-second payment-validation query taking twelve seconds on the merchant app. Query Store works for other statements, but searching for the offending SQL text yields nothing. An engineer concludes that SQL Server never received the command. That is a dangerous leap. The application trace includes the target database name, a correlation ID and a stored procedure call. The DBA finds that the command is short-lived, invoked infrequently, and may be filtered by Query Store's AUTO policy; the apparent “same SQL” copied from the app may differ by context settings or SQL module identity. Another team is also searching the read replica's database context instead of the primary where the statement executed.
The team checks Query Store actual state and policy, searches by a distinctive sanitized fragment, then inspects query context and modules. They establish that some calls were indeed captured under a different query_id, while another short one-off statement was excluded by capture heuristics. A scoped XE session and application timings fill the diagnostic gap. They do not switch the entire database to ALL merely to hunt one seldom-run query: that could create needless Query Store churn for thousands of unrelated statements.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Query Store actual state | READ_WRITE | READ_WRITE | READ_WRITE |
| Capture mode | AUTO | AUTO | AUTO |
| Target query_id visible | Yes in lab | No | Yes by targeted test |
| Investigative coverage | Complete | Gap | XE + app trace |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Query Store stores query entries at database scope. Query identity depends on the text and context, which includes module and plan-affecting settings; similar queries can appear under distinct IDs. Capture policy also matters. AUTO intentionally avoids some infrequent or inexpensive statements. NONE stops accepting new capture, whereas READ_ONLY state suspends writes even when a capture policy would otherwise accept the query. Query Store persistence is asynchronous, so a query that just executed may not immediately be visible in every report. Encrypted objects and permission restrictions can further constrain inspection.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Start with an exact operation identity: endpoint, correlation ID, database, application_name, host and UTC. Query Store is not a packet sniffer; an absent row cannot prove an absent execution. Compare module ObjectID and context_settings_id, then test a known controlled statement executed in the same database and session. If Query Store is healthy and other statements appear, concentrate on filters, context and execution timing. A broad change to ALL capture is not a substitute for understanding the recorder's selectivity.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 063, capture the immediate evidence target: **Confirm database scope and query text/context, capture mode AUTO/CUSTOM/NONE, activity frequency, application command shape and Query Store freshness**. The working symptom is **the most important timed-out api call has no matching query store row even though the database service is healthy**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 02. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Find a query by text, preserving query IDs and plan context

**Purpose:** Search for the exact statement in the correct database, instead of trusting a query hash in a different plan cache. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 03. */
/* Use a NON-SENSITIVE, distinctive SQL fragment. READ ONLY. */
DECLARE @Fragment nvarchar(100)=N'OrderHistory';
SELECT TOP (30) q.query_id, q.query_text_id,
       q.object_id, q.context_settings_id, q.last_execution_time,
       LEFT(t.query_sql_text,400) AS SqlFragment
FROM sys.query_store_query_text AS t
JOIN sys.query_store_query AS q ON q.query_text_id=t.query_text_id
WHERE t.query_sql_text LIKE N'%'+@Fragment+N'%'
ORDER BY q.last_execution_time DESC;
```

**Interpretation:** Multiple query_ids for visually similar text are possible because module and context settings differ. Do not publish raw SQL text containing sensitive literal values. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Inspect Query Store query context and compile counts

**Purpose:** Context settings and module identity can create separate query entries for superficially identical statements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 04. */
/* READ ONLY. Query rows are scoped to this database. */
SELECT TOP (30) query_id,query_text_id,object_id,
       context_settings_id,count_compiles,
       last_compile_start_time,last_execution_time,
       avg_compile_duration
FROM sys.query_store_query
ORDER BY last_execution_time DESC;
```

**Interpretation:** An empty set does not prove an operation did not run; Query Store policies, timing, recompilation, scope and statement form affect visibility. Compile duration units are microseconds. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Count captured plans and queries over recent hours

**Purpose:** Check that the recorder is capturing current intervals, not merely displaying historic rows. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 05. */
/* Query Store inventory over the last four UTC hours. READ ONLY. */
DECLARE @StartUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT COUNT(DISTINCT q.query_id) AS CapturedQueries,
       COUNT(DISTINCT p.plan_id) AS CapturedPlans,
       MIN(i.start_time) AS EarliestInterval,
       MAX(i.end_time) AS LatestInterval
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE i.start_time >= @StartUTC;
```

**Interpretation:** An absence of fresh intervals might reflect no executions, Query Store state, filtered capture, delayed persistence, or permissions. Correlate with independent application requests before declaring an outage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 06. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Confirm database Query Store wait collection option

**Purpose:** Query Store query-level waits can be absent because capture is off even when the Query Store itself records plans. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 07. */
/* READ ONLY. Query Store wait statistics collection policy. */
SELECT desired_state_desc,actual_state_desc,
       wait_stats_capture_mode_desc,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Plan/runtime data and wait telemetry have different capture controls. Verify the exact wait capture mode; there is no retrospective recovery for intervals not collected. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 08. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Inspect Azure SQL Database database-scoped XE sessions

**Purpose:** Azure SQL Database XE sessions are database scoped and use ON DATABASE when created. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 09. */
/* AZURE SQL DATABASE ONLY: database-scoped XE catalog. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.database_event_sessions AS s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.predicate
FROM sys.database_event_session_events AS e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Do not paste ON SERVER session DDL into Azure SQL Database. Check target path and credentials for the event_file target if using Azure blob storage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Create a narrow XE sample only after approval (disabled)

**Purpose:** The safe operational response is a targeted session with clear duration and owner, not an always-on unrestricted trace. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 10. */
/* DISABLED. SQL Server / VM / MI syntax only; use approved local .xel path.
CREATE EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER
ADD EVENT sqlserver.rpc_completed
 (ACTION(sqlserver.database_id,sqlserver.session_id)
  WHERE (duration >= 1000000)) -- microseconds: 1 second
ADD TARGET package0.event_file
 (SET filename=N'D:\XE\DBA_Sample_SlowRPC.xel',
      max_file_size=50,max_rollover_files=4)
WITH (MAX_MEMORY=4 MB,EVENT_RETENTION_MODE=ALLOW_SINGLE_EVENT_LOSS,
      MAX_DISPATCH_LATENCY=5 SECONDS);
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=START;
-- ROLLBACK / CAPTURE END:
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=STOP;
DROP EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER;
*/
SELECT N'No event session created' AS SafetyCheck;
```

**Interpretation:** Even a predicate threshold can omit needed fast calls; choose parameters based on the investigation. Review SQL Server version, file ACLs, rotation capacity and capture window. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 11. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Report interval-level execution counts for one query

**Purpose:** Align plan performance with the incident rather than mixing weeks of healthy and bad measurements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 063 — Script 12. */
/* Aggregate Query Store data, including in-memory/current interval rows. */
DECLARE @QueryID bigint=42;
SELECT i.start_time,i.end_time,p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_duration*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgCPU_ms
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE p.query_id=@QueryID AND i.start_time>DATEADD(day,-2,SYSUTCDATETIME())
GROUP BY i.start_time,i.end_time,p.plan_id
ORDER BY i.start_time DESC;
```

**Interpretation:** Changes in the number of requests or parameter mix are material. Use `execution_type` when separately quantifying client-aborted and exception-aborted queries. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Capture policy filtered statement | AUTO/CUSTOM; rare cheap statement absent while others present | Targeted XE/app trace; evaluate policy under staging load |
| Wrong context or SQL text | Different database, proc, SET options, parameterized text | Search query_id/context_settings_id and module identity |
| Store cannot write | READ_ONLY or ERROR; no recent intervals | Correct store health first (Case 061) |
| Instrumentation latency | Recent execution not yet flushed | Wait an approved interval; query live/request app logs |

**1. Capture policy filtered statement.** If the test shows *auto/custom; rare cheap statement absent while others present*, prioritize *targeted xe/app trace; evaluate policy under staging load*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Wrong context or SQL text.** If the test shows *different database, proc, set options, parameterized text*, prioritize *search query_id/context_settings_id and module identity*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Store cannot write.** If the test shows *read_only or error; no recent intervals*, prioritize *correct store health first (case 061)*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Instrumentation latency.** If the test shows *recent execution not yet flushed*, prioritize *wait an approved interval; query live/request app logs*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Use sanitized application tracing and a time-limited filtered XE capture on the affected endpoint or stored procedure when available. Record duration, event thresholds, target path, security and shutdown time. Avoid enabling statement text capture for all user sessions indiscriminately: high-volume text logging can increase risk and overhead. If the missing query is business critical, implement a deliberate observability contract for that operation, not a permanent database-wide diagnostic tax.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 063; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Create an evidence matrix mapping business endpoints to expected Query Store query_ids, Query Store capture policy, application request IDs and approved fallback telemetry. Review capture policy after major application or ORM changes. Add a health signal for Query Store state and recent interval freshness. Ensure troubleshooting documentation explains that query_store_query_text can hold different rows for superficially similar statements, and Query Store may not contain every event in the application timeline.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

Execute a known parameterized SELECT against a small lab table; capture the current Query Store options and look for the statement by a unique comment-free fragment. Repeat under a stored procedure and with a different plan-affecting session setting. Compare query_id/context_settings_id and allow time for persistence. In a separate controlled sandbox, compare AUTO and ALL capture effects using low-frequency statements; revert every setting at the end.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** The most important timed-out API call has no matching Query Store row even though the database service is healthy.

**First evidence:** Confirm database scope and query text/context, capture mode AUTO/CUSTOM/NONE, activity frequency, application command shape and Query Store freshness.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Capture policy filtered statement, Wrong context or SQL text, Store cannot write, Instrumentation latency. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 064 — Query-Level Wait Patterns Change After a Release {#case-064}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** The application release looks fine on CPU, but Query Store shows an abrupt shift from CPU waits to locks or I/O waits.  
**Primary starting evidence:** Query Store wait categories joined to plan_id and interval, aligned with deployment timestamp, runtime, throughput and application p95  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 11:12 a new service release is marked successful. At 11:25 checkout p95 rises from 300 milliseconds to four seconds, although SQL CPU stays near 45%. The release manager asks whether the VM needs a reboot. The DBA opens Query Store and notices that the same query family has begun spending far more time in the Lock wait category. A developer suspects a bad index, but logical reads are almost unchanged. The release added a fraud-check HTTP call inside a database transaction. Transactions now hold locks while the application waits for the network response.
The DBA overlays the release timestamp with Query Store runtime intervals and wait-category totals. A lock increase for plan 718 appears after deployment; other reporting queries keep their historic I/O signature. A live request snapshot identifies sessions blocking order updates, and application traces confirm that the transaction boundary expanded. A short-term approved rollback removes the network call from the critical transaction; the lasting correction moves external I/O outside the transaction, preserves ordering and retries correctly, and adds transaction-duration monitoring.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Checkout p95 | 300 ms | 4,100 ms | 330 ms |
| Lock waits per hour | 0.4 min | 89 min | 0.9 min |
| Query CPU/execution | 18 ms | 21 ms | 20 ms |
| Completed orders/min | 1,100 | 660 | 1,080 |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Query Store wait statistics are aggregated by plan, time interval, execution type and wait category. One category combines several individual wait types, so a Lock category is strong direction but not a complete lock graph. The same plan can exhibit different waits when concurrency changes. Query Store does not record waits spent during compilation, and aggregated waits can exceed a request's wall-clock elapsed time under parallelism and concurrency. A release timestamp is a useful correlation point; causal proof comes from transaction traces, competing hypotheses and controlled rollback tests.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Never rank a release by largest lifetime wait type. Group wait-category totals within the same Query Store intervals, then divide or normalize by comparable execution counts. Check whether a new plan_id appeared; even without one, the transaction and concurrency environment can change. If Query Store shows Lock category growth, validate through sys.dm_exec_requests during the event and optionally a narrow blocking XE capture. A release with stable SQL text but longer transaction scope can shift waiting behavior dramatically.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 064, capture the immediate evidence target: **Query Store wait categories joined to plan_id and interval, aligned with deployment timestamp, runtime, throughput and application p95**. The working symptom is **the application release looks fine on cpu, but query store shows an abrupt shift from cpu waits to locks or i/o waits**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 02. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Confirm database Query Store wait collection option

**Purpose:** Query Store query-level waits can be absent because capture is off even when the Query Store itself records plans. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 03. */
/* READ ONLY. Query Store wait statistics collection policy. */
SELECT desired_state_desc,actual_state_desc,
       wait_stats_capture_mode_desc,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Plan/runtime data and wait telemetry have different capture controls. Verify the exact wait capture mode; there is no retrospective recovery for intervals not collected. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 04. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 05. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Compare one query across plans and representative windows

**Purpose:** Compare weighted averages by plan ID rather than averaging averages without execution counts. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 06. */
/* Set @QueryID from earlier evidence. SQL times in microseconds. */
DECLARE @QueryID bigint=42;
SELECT p.plan_id,p.is_forced_plan,p.is_parallel_plan,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS CPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS Duration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS Reads
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
WHERE p.query_id=@QueryID AND r.execution_type=0
GROUP BY p.plan_id,p.is_forced_plan,p.is_parallel_plan
ORDER BY Executions DESC;
```

**Interpretation:** The query has no time filter: use it only for exploratory context. For incident proof join runtime_stats_interval and filter a matched window. Parameter distributions and result size can invalidate simple plan comparisons. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 07. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 064 — Script 08. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Find a query by text, preserving query IDs and plan context

**Purpose:** Search for the exact statement in the correct database, instead of trusting a query hash in a different plan cache. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 09. */
/* Use a NON-SENSITIVE, distinctive SQL fragment. READ ONLY. */
DECLARE @Fragment nvarchar(100)=N'OrderHistory';
SELECT TOP (30) q.query_id, q.query_text_id,
       q.object_id, q.context_settings_id, q.last_execution_time,
       LEFT(t.query_sql_text,400) AS SqlFragment
FROM sys.query_store_query_text AS t
JOIN sys.query_store_query AS q ON q.query_text_id=t.query_text_id
WHERE t.query_sql_text LIKE N'%'+@Fragment+N'%'
ORDER BY q.last_execution_time DESC;
```

**Interpretation:** Multiple query_ids for visually similar text are possible because module and context settings differ. Do not publish raw SQL text containing sensitive literal values. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 10. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 11. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Count captured plans and queries over recent hours

**Purpose:** Check that the recorder is capturing current intervals, not merely displaying historic rows. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 064 — Script 12. */
/* Query Store inventory over the last four UTC hours. READ ONLY. */
DECLARE @StartUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT COUNT(DISTINCT q.query_id) AS CapturedQueries,
       COUNT(DISTINCT p.plan_id) AS CapturedPlans,
       MIN(i.start_time) AS EarliestInterval,
       MAX(i.end_time) AS LatestInterval
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE i.start_time >= @StartUTC;
```

**Interpretation:** An absence of fresh intervals might reflect no executions, Query Store state, filtered capture, delayed persistence, or permissions. Correlate with independent application requests before declaring an outage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Longer transaction lock ownership | Lock category up; SQL reads stable; active blockers | Move external call outside transaction; bound lock duration |
| Storage latency after release | Buffer IO category up; file latency up | Investigate file/host/tier and scan demand |
| More CPU demand per request | CPU category and runnable queues up | Compare plans, row processing and per-exec CPU |
| Different traffic mix | Different query_ids/parameters and concurrency | Compare like-for-like cohorts rather than totals |

**1. Longer transaction lock ownership.** If the test shows *lock category up; sql reads stable; active blockers*, prioritize *move external call outside transaction; bound lock duration*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Storage latency after release.** If the test shows *buffer io category up; file latency up*, prioritize *investigate file/host/tier and scan demand*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. More CPU demand per request.** If the test shows *cpu category and runnable queues up*, prioritize *compare plans, row processing and per-exec cpu*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Different traffic mix.** If the test shows *different query_ids/parameters and concurrency*, prioritize *compare like-for-like cohorts rather than totals*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

If the release is a plausible trigger and safe rollback is available, use incident command to roll back the affected application path after preserving evidence. Do not KILL an unknown blocker or change isolation level globally to hide the regression. Record the exact feature flag or deployment rollback, user impact, transaction behavior and verification checkpoints. If the release cannot be rolled back, apply a documented temporary throttle on the offending path while developers correct the transaction boundary.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 064; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Instrument transaction duration and external calls in the application. Review lock acquisition order, index selectivity, row counts and SQL plans with both old and new code. Add a deployment gate comparing Query Store wait mix, execution CPU/reads, app p95 and transaction latency at representative concurrency. If a plan was forced, review whether it remained appropriate after the release. Return policy settings to their original values after diagnostic capture.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

Create a small orders-table lab with two sessions. In session A start a transaction, update a row and wait before committing; in session B run a conflicting update and capture its wait. Query Query Store wait categories after flushing/interval progression and compare with the live LCK_M_ wait. Remove the artificial delay and rerun. Do not run a blocking lab against production; close both sessions and roll back uncommitted changes.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** The application release looks fine on CPU, but Query Store shows an abrupt shift from CPU waits to locks or I/O waits.

**First evidence:** Query Store wait categories joined to plan_id and interval, aligned with deployment timestamp, runtime, throughput and application p95.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Longer transaction lock ownership, Storage latency after release, More CPU demand per request, Different traffic mix. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 065 — Extended Events Collection Adds Too Much Overhead {#case-065}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure Virtual Machines, and Azure SQL Managed Instance. Not a directly configurable Azure SQL Database instance-level runbook.  
**Observed symptom:** High CPU, file I/O and request latency begin after an overly broad Extended Events session is enabled.  
**Primary starting evidence:** Configured and running XE sessions, predicates, targets, event volume and drop counters correlated with deployment and request p95  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 15:03 a production engineer enables a broad event session to capture every SQL statement, including execution plans and statement text, into a small rolling file target. Twenty minutes later app p95 doubles. The engineer concludes that the disk suddenly failed. The DBA sees that XE bytes generated climbed sharply, storage writes are active and the session captures millions of events each hour. Its event_file target has limited rollover capacity; no useful event sampling limit or narrow predicate was applied. A forensic tool created to investigate a small handful of slow requests is now competing with the application itself.
The DBA does not disable all XE infrastructure or touch the built-in system_health session. They inventory configured sessions, determine which session was introduced by the change, inspect active target and drop counters, then compare matched five-minute load windows. With the change owner, they stop only the unapproved high-volume diagnostic session while preserving its existing data; p95 and I/O normalize under similar traffic. A replacement session captures only slow RPC completions for the affected database and a short approved window, with explicit file limits and a shutdown reminder.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Diagnostic XE generated | 0.3 MB/min | 1,900 MB/min | 2 MB/min |
| Application p95 | 270 ms | 1,480 ms | 290 ms |
| XE event loss | 0 | Increasing | 0 |
| SQL CPU | 43% | 82% | 46% |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Extended Events sessions attach events, optional actions, predicates and targets. Capturing every statement or actual plan may produce an event volume large enough to increase CPU, memory, storage and administrative overhead. Event_file is useful for persistence but needs a file/Blob path, retention and access control; ring_buffer is convenient but bounded and lossy when overwhelmed. Event loss counters measure observability gaps, not the full performance cost. A session can impose overhead without dropping a single event. Server-scoped XE is used here; Azure SQL Database uses database-scoped XE and is out of this case's main scope.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Start with timing and a change record. An XE session present in the catalog is not necessarily running; inventory sys.server_event_sessions and sys.dm_xe_sessions separately. Compare rate deltas for total_bytes_generated and dropped_event_count across an identical interval. If a session captures statement text, check security and data retention; do not email raw XEL files without removing sensitive data. An unusual MAX_DISPATCH_LATENCY or NO_EVENT_LOSS retention choice may worsen a saturated event pipeline; select targets and event retention policy deliberately.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `SQL,VM,MI`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 065, capture the immediate evidence target: **Configured and running XE sessions, predicates, targets, event volume and drop counters correlated with deployment and request p95**. The working symptom is **high cpu, file i/o and request latency begin after an overly broad extended events session is enabled**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 02. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Inspect XE session runtime health and event loss

**Purpose:** A configured session may be stopped, overloaded, dropping events, or generating excessive trace bytes. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 03. */
/* SQL Server / VM / MI; capture TWO snapshots to compute rates.
   Some DMV columns require recent engine versions. READ ONLY. */
SELECT name,create_time,total_buffer_size,
       dropped_event_count,dropped_buffer_count,
       pending_buffers,total_regular_buffers,
       total_bytes_generated
FROM sys.dm_xe_sessions ORDER BY dropped_event_count DESC;
```

**Interpretation:** Counters accumulate since XE session start; compare deltas and timestamps. Absence of dropped events does not prove low overhead, and dropped events cannot be recovered afterward. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Correlate captured event volume and event drops

**Purpose:** Overhead can be present even without event loss; event loss makes forensic conclusions incomplete. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 04. */
/* Compare on two timestamps; sys.dm_xe_sessions are cumulative. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC,name,
       dropped_event_count,dropped_buffer_count,
       total_bytes_generated,pending_buffers
FROM sys.dm_xe_sessions
WHERE name NOT IN (N'system_health');
```

**Interpretation:** For a session creating a large event stream, compare XE bytes generated, CPU, latency and event rates during equivalent load. Keep payload sensitive information protected. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Check XE event-file and ring-buffer targets

**Purpose:** The selected target determines whether data survives a restart, rollover, and extended incident. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 05. */
/* SQL Server/VM/MI active server XE target metadata. READ ONLY. */
SELECT xs.name AS SessionName,t.target_name,
       CAST(t.target_data AS xml) AS TargetData
FROM sys.dm_xe_sessions xs
JOIN sys.dm_xe_session_targets t
 ON t.event_session_address=xs.address
WHERE xs.name NOT LIKE 'telemetry%';
```

**Interpretation:** Ring buffers overwrite older material and XML may be truncated. Event files require rotation/storage planning, access permissions and file paths that differ on MI. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — List XE event metadata for targeted design

**Purpose:** Feature availability and event names differ by SQL platform and engine version. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 06. */
/* SQL Server / MI scope; confirm event availability by build. READ ONLY. */
SELECT p.name AS PackageName,o.name AS EventName,
       o.description
FROM sys.dm_xe_objects o
JOIN sys.dm_xe_packages p ON p.guid=o.package_guid
WHERE o.object_type='event'
  AND o.name IN ('xml_deadlock_report',
                 'database_xml_deadlock_report',
                 'sql_statement_completed',
                 'rpc_completed',
                 'wait_info')
ORDER BY EventName;
```

**Interpretation:** A named event missing from the current build is not evidence that the underlying incident never occurs. Avoid copying unsupported names between server- and database-scoped examples. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 07. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 065 — Script 08. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 09. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Create a narrow XE sample only after approval (disabled)

**Purpose:** The safe operational response is a targeted session with clear duration and owner, not an always-on unrestricted trace. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 10. */
/* DISABLED. SQL Server / VM / MI syntax only; use approved local .xel path.
CREATE EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER
ADD EVENT sqlserver.rpc_completed
 (ACTION(sqlserver.database_id,sqlserver.session_id)
  WHERE (duration >= 1000000)) -- microseconds: 1 second
ADD TARGET package0.event_file
 (SET filename=N'D:\XE\DBA_Sample_SlowRPC.xel',
      max_file_size=50,max_rollover_files=4)
WITH (MAX_MEMORY=4 MB,EVENT_RETENTION_MODE=ALLOW_SINGLE_EVENT_LOSS,
      MAX_DISPATCH_LATENCY=5 SECONDS);
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=START;
-- ROLLBACK / CAPTURE END:
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=STOP;
DROP EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER;
*/
SELECT N'No event session created' AS SafetyCheck;
```

**Interpretation:** Even a predicate threshold can omit needed fast calls; choose parameters based on the investigation. Review SQL Server version, file ACLs, rotation capacity and capture window. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 11. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Review configured server XE targets and rotation policy

**Purpose:** Configured target fields reveal whether file rollover and memory limits are suitable for the incident duration. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 065 — Script 12. */
/* SQL Server / Azure VM / MI, CONFIGURED targets only. READ ONLY. */
SELECT s.name AS SessionName,t.name AS TargetType,
       f.name AS SettingName,f.value AS SettingValue
FROM sys.server_event_sessions s
JOIN sys.server_event_session_targets t
 ON t.event_session_id=s.event_session_id
LEFT JOIN sys.server_event_session_fields f
 ON f.event_session_id=t.event_session_id
 AND f.object_id=t.target_id
ORDER BY s.name,t.name,f.name;
```

**Interpretation:** DMVs report configured policy, not necessarily what is running; compare with sys.dm_xe_sessions. Some XE session-field column support can vary; inspect metadata if the query requires adaptation. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| New broad XE collection | Session started at impact; high event bytes/sec and p95 | Stop or narrow only affected session under approval |
| Normal application load increase | Requests/sec grows in parallel; XE volume is incidental | Recalculate per-request cost under matched load |
| Disk saturation independent of XE | File write latency rises before XE start | Infrastructure investigation before XE blame |
| XE target loss/truncation | dropped_event_count grows or ring buffer overwritten | Reduce payload, improve targets, avoid false completeness claims |

**1. New broad XE collection.** If the test shows *session started at impact; high event bytes/sec and p95*, prioritize *stop or narrow only affected session under approval*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Normal application load increase.** If the test shows *requests/sec grows in parallel; xe volume is incidental*, prioritize *recalculate per-request cost under matched load*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Disk saturation independent of XE.** If the test shows *file write latency rises before xe start*, prioritize *infrastructure investigation before xe blame*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. XE target loss/truncation.** If the test shows *dropped_event_count grows or ring buffer overwritten*, prioritize *reduce payload, improve targets, avoid false completeness claims*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Coordinate a one-session stop with the session owner and incident lead, preserving the capture file and timestamps. Do not stop system_health or all XE sessions; other teams may rely on them for security or deadlock capture. A session stop has low application risk relative to a database restart but can remove important diagnostics, so record the tradeoff. Establish objective rollback trigger: if symptoms do not improve at comparable throughput, restart the approved narrow capture or pursue alternative causes.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 065; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Require an XE design review with captured event type, event predicate, actions, target size, rollover, data classification, planned duration, owner and closure automation. Measure event generation rate and overhead on staging with representative volume. Prefer a narrowly filtered event_file for durable incident evidence and reserve ring_buffer for short-lived, small captures. Define storage budget and test parsing with sys.fn_xe_file_target_read_file. Include a post-incident review of event loss and whether the resulting evidence actually answered the original question.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

In a dedicated test instance, create a tiny filtered RPC-completed XE session and compare a controlled batch against baseline, capture event count and runtime, then stop it. Next test a broader filter briefly at a safe rate. Inspect target and drop counters. Do not enable actual execution plan capture for all statements on production; the lab should demonstrate why a smaller dataset can make a large collection overhead appear harmless. Clean up event files and terminate the demo session.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** High CPU, file I/O and request latency begin after an overly broad Extended Events session is enabled.

**First evidence:** Configured and running XE sessions, predicates, targets, event volume and drop counters correlated with deployment and request p95.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish New broad XE collection, Normal application load increase, Disk saturation independent of XE, XE target loss/truncation. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 066 — Deadlock Graphs Are Missing During an Incident {#case-066}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `VH` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** Error 1205 is reported by the application, but responders cannot find a corresponding deadlock graph.  
**Primary starting evidence:** System_health availability on SQL Server/MI, database-scoped deadlock capture on Azure SQL Database, XEL retention and event timestamps  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 08:47 a payment service returns error 1205, and retries briefly raise checkout latency. The on-call team opens Activity Monitor after the call and sees no blockers. One engineer concludes the app has invented the deadlock. Another asks for a trace flag. The DBA recognizes two errors in the discussion: a resolved deadlock no longer appears as a live blocking chain, and the absence of a graph in a chosen viewer is not evidence that the engine never detected a cycle. They first confirm the platform and exact event time, then search the correct capture location.
On a SQL Server VM, the system_health session normally captures xml_deadlock_report, but its ring buffer retains only a bounded recent history. A long-running capture file had rolled over. In Azure SQL Database, there is no instance-wide system_health session visible to the tenant; a database-scoped session must capture database_xml_deadlock_report. The incident responder was querying the wrong DMV family and event name. The team verifies whether a surviving event file contains the graph, gathers app error timing and transaction IDs, and configures a narrow future capture with retention sized to the incident frequency. They do not fabricate a deadlock cycle when the XML is irretrievably gone.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Error 1205 occurrences | 0 | 27 | 0 |
| Graphs retained from incident | N/A | 0 of 27 | 100% in test |
| Retry p95 | 300 ms | 5.2 sec | 340 ms |
| Capture target | Healthy | Rolled over | Sized and monitored |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

A true SQL Server deadlock is a cycle among resources and waiting tasks, resolved when the engine selects a victim, commonly surfaced as error 1205. A deadlock graph includes victim-list, process-list and resource-list; those establish the order and resource identity needed for a correction. SQL Server and Azure SQL Managed Instance ship with an instance-level system_health Extended Events session. Azure SQL Database uses database-scoped XE and the database_xml_deadlock_report event. Ring buffers and event_file targets differ in retention, and lost files cannot be recreated retrospectively. Neither a live request DMV nor a high lifetime LCK wait is a substitute for a deadlock graph.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** First ask for the application error number and UTC timestamp. The graph may be in the persisted event_file even if the ring buffer has overwritten it. On SQL Server/MI inspect system_health without modifying it. On Azure SQL Database verify database-scoped session configuration and use database_xml_deadlock_report; do not copy ON SERVER DDL. If the capture target was not running, explicitly document the evidence gap. A fix to deadlock capture improves future diagnosis but does not itself prevent deadlocks: the application still needs transaction ordering, index and retry analysis.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 066, capture the immediate evidence target: **System_health availability on SQL Server/MI, database-scoped deadlock capture on Azure SQL Database, XEL retention and event timestamps**. The working symptom is **error 1205 is reported by the application, but responders cannot find a corresponding deadlock graph**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 02. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Read existing system_health deadlock graphs on SQL Server/MI

**Purpose:** The deadlock graph exposes a cycle and victim choice that a post-event blocking snapshot usually cannot reproduce. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 03. */
/* SQL Server, Azure VM, Azure SQL Managed Instance. READ ONLY.
   Ring buffer may have rolled over; prefer persisted event_file for history. */
;WITH TargetXml AS
(
 SELECT TRY_CAST(t.target_data AS xml) AS x
 FROM sys.dm_xe_sessions AS s
 JOIN sys.dm_xe_session_targets AS t
  ON t.event_session_address=s.address
 WHERE s.name=N'system_health' AND t.target_name=N'ring_buffer'
)
SELECT n.e.value('@timestamp','datetime2') AS EventUTC,
       n.e.query('(data/value/deadlock)[1]') AS DeadlockGraph
FROM TargetXml AS a
CROSS APPLY a.x.nodes('/RingBufferTarget/event[@name="xml_deadlock_report"]') AS n(e)
ORDER BY EventUTC DESC;
```

**Interpretation:** If there are no events, first check system_health state, rollover and timestamps. Never infer that zero captured graphs means zero deadlocks. Mask query text/objects before sharing. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Check XE event-file and ring-buffer targets

**Purpose:** The selected target determines whether data survives a restart, rollover, and extended incident. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 04. */
/* SQL Server/VM/MI active server XE target metadata. READ ONLY. */
SELECT xs.name AS SessionName,t.target_name,
       CAST(t.target_data AS xml) AS TargetData
FROM sys.dm_xe_sessions xs
JOIN sys.dm_xe_session_targets t
 ON t.event_session_address=xs.address
WHERE xs.name NOT LIKE 'telemetry%';
```

**Interpretation:** Ring buffers overwrite older material and XML may be truncated. Event files require rotation/storage planning, access permissions and file paths that differ on MI. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Inspect XE session runtime health and event loss

**Purpose:** A configured session may be stopped, overloaded, dropping events, or generating excessive trace bytes. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 05. */
/* SQL Server / VM / MI; capture TWO snapshots to compute rates.
   Some DMV columns require recent engine versions. READ ONLY. */
SELECT name,create_time,total_buffer_size,
       dropped_event_count,dropped_buffer_count,
       pending_buffers,total_regular_buffers,
       total_bytes_generated
FROM sys.dm_xe_sessions ORDER BY dropped_event_count DESC;
```

**Interpretation:** Counters accumulate since XE session start; compare deltas and timestamps. Absence of dropped events does not prove low overhead, and dropped events cannot be recovered afterward. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Inspect Azure SQL Database database-scoped XE sessions

**Purpose:** Azure SQL Database XE sessions are database scoped and use ON DATABASE when created. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 06. */
/* AZURE SQL DATABASE ONLY: database-scoped XE catalog. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.database_event_sessions AS s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.predicate
FROM sys.database_event_session_events AS e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Do not paste ON SERVER session DDL into Azure SQL Database. Check target path and credentials for the event_file target if using Azure blob storage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Inspect database-scoped XE deadlock capture in Azure SQL Database

**Purpose:** Azure SQL Database does not have the SQL Server built-in server system_health session. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 07. */
/* Azure SQL Database; use a database-scoped session.
   This checks configuration and runtime only. READ ONLY. */
SELECT s.name AS SessionName,e.name AS EventName
FROM sys.database_event_sessions s
JOIN sys.database_event_session_events e
 ON e.event_session_id=s.event_session_id
WHERE e.name=N'database_xml_deadlock_report';
SELECT name,create_time,dropped_event_count
FROM sys.dm_xe_database_sessions;
```

**Interpretation:** If the correct database-scoped event is not configured, old graphs are not recoverable from a session that never existed. Configure a controlled capture with event_file to Azure blob or ring buffer, subject to permissions. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — List XE event metadata for targeted design

**Purpose:** Feature availability and event names differ by SQL platform and engine version. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 08. */
/* SQL Server / MI scope; confirm event availability by build. READ ONLY. */
SELECT p.name AS PackageName,o.name AS EventName,
       o.description
FROM sys.dm_xe_objects o
JOIN sys.dm_xe_packages p ON p.guid=o.package_guid
WHERE o.object_type='event'
  AND o.name IN ('xml_deadlock_report',
                 'database_xml_deadlock_report',
                 'sql_statement_completed',
                 'rpc_completed',
                 'wait_info')
ORDER BY EventName;
```

**Interpretation:** A named event missing from the current build is not evidence that the underlying incident never occurs. Avoid copying unsupported names between server- and database-scoped examples. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Azure database-scoped deadlock session example (disabled)

**Purpose:** Shows separate Azure SQL Database syntax while keeping production untouched. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 09. */
/* AZURE SQL DATABASE - DISABLED CONFIGURATION EXAMPLE.
   Ring-buffer capacity is short-term; event_file to Blob is preferred
   for retention. Review permissions and session naming.
CREATE EVENT SESSION [DBA_Deadlock_Review] ON DATABASE
ADD EVENT sqlserver.database_xml_deadlock_report
ADD TARGET package0.ring_buffer (SET max_memory=1024)
WITH (MAX_MEMORY=2 MB,MAX_DISPATCH_LATENCY=5 SECONDS);
ALTER EVENT SESSION [DBA_Deadlock_Review] ON DATABASE STATE=START;
-- ROLLBACK:
ALTER EVENT SESSION [DBA_Deadlock_Review] ON DATABASE STATE=STOP;
DROP EVENT SESSION [DBA_Deadlock_Review] ON DATABASE;
*/
SELECT N'No XE database session created' AS SafetyCheck;
```

**Interpretation:** A ring buffer can overwrite older graph XML. For incident retention configure Azure Blob event_file, access controls and rollover under change control. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 10. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Inspect the system_health session state without modifying it

**Purpose:** If the default forensic session is not running, a ring-buffer lookup will understandably return nothing. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 11. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.create_time,s.dropped_event_count,
       t.target_name
FROM sys.dm_xe_sessions s
LEFT JOIN sys.dm_xe_session_targets t
 ON s.address=t.event_session_address
WHERE s.name=N'system_health';
```

**Interpretation:** Do not stop, alter, or delete system_health as part of a routine investigation. A running session still may not retain old events after target rollover. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Create a narrow XE sample only after approval (disabled)

**Purpose:** The safe operational response is a targeted session with clear duration and owner, not an always-on unrestricted trace. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 066 — Script 12. */
/* DISABLED. SQL Server / VM / MI syntax only; use approved local .xel path.
CREATE EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER
ADD EVENT sqlserver.rpc_completed
 (ACTION(sqlserver.database_id,sqlserver.session_id)
  WHERE (duration >= 1000000)) -- microseconds: 1 second
ADD TARGET package0.event_file
 (SET filename=N'D:\XE\DBA_Sample_SlowRPC.xel',
      max_file_size=50,max_rollover_files=4)
WITH (MAX_MEMORY=4 MB,EVENT_RETENTION_MODE=ALLOW_SINGLE_EVENT_LOSS,
      MAX_DISPATCH_LATENCY=5 SECONDS);
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=START;
-- ROLLBACK / CAPTURE END:
ALTER EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER STATE=STOP;
DROP EVENT SESSION [DBA_Sample_SlowRPC] ON SERVER;
*/
SELECT N'No event session created' AS SafetyCheck;
```

**Interpretation:** Even a predicate threshold can omit needed fast calls; choose parameters based on the investigation. Review SQL Server version, file ACLs, rotation capacity and capture window. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Graph overwritten by ring buffer | system_health running; event_file rollover or ring buffer emptied | Increase approved event-file retention for future |
| Wrong platform/session | Azure SQL Database queried for ON SERVER system_health | Use database-scoped event and databases XE DMVs |
| No capture session active | No appropriate event/session at incident time | Create future scoped capture; retain app error evidence |
| Not a deadlock | App reports timeout/blocking without error 1205 | Investigate blocking separately; do not invent XML |

**1. Graph overwritten by ring buffer.** If the test shows *system_health running; event_file rollover or ring buffer emptied*, prioritize *increase approved event-file retention for future*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Wrong platform/session.** If the test shows *azure sql database queried for on server system_health*, prioritize *use database-scoped event and databases xe dmvs*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. No capture session active.** If the test shows *no appropriate event/session at incident time*, prioritize *create future scoped capture; retain app error evidence*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Not a deadlock.** If the test shows *app reports timeout/blocking without error 1205*, prioritize *investigate blocking separately; do not invent xml*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Do not enable a server-wide trace with unbounded statement text on the emergency path. Preserve existing XEL data and application request IDs. If deadlocks are currently recurring, use controlled retry with backoff and business-safe idempotency while engineers analyze transaction order; do not treat retries as a permanent solution. Establish a narrow, time-bounded capture session with approved retention and a stop/rollback plan. Protect sensitive statements and tenant identifiers before exporting graphs.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 066; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Build a platform-aware deadlock collection runbook that specifies default evidence source, event name, access permissions, XEL storage, retention duration, rollover alarm and sample parser. Add a periodic test that proves a controlled nonproduction deadlock appears in the intended target. The permanent operational fix for the application may be consistent table access order, shorter transactions and appropriate indexes; the permanent observability fix is reliable graph retention. Monitor both error 1205 frequency and successful graph capture coverage.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

In a staging database, create two rows in two tables and open two SSMS sessions. Have session A update row X and then wait before requesting row Y; session B update Y and then request X. Inspect the resulting 1205 and deadlock graph in the correct event target. Always roll back or close both sessions. For Azure SQL Database use only a database-scoped XE session in a dedicated lab database. Verify cleanup, retention, captured graph XML and no lingering transactions.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Error 1205 is reported by the application, but responders cannot find a corresponding deadlock graph.

**First evidence:** System_health availability on SQL Server/MI, database-scoped deadlock capture on Azure SQL Database, XEL retention and event timestamps.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Graph overwritten by ring buffer, Wrong platform/session, No capture session active, Not a deadlock. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 067 — Lifetime Wait Stats Point to the Wrong Bottleneck {#case-067}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure Virtual Machines, and Azure SQL Managed Instance. Not a directly configurable Azure SQL Database instance-level runbook.  
**Observed symptom:** A wait-stat dashboard highlights high cumulative PAGEIOLATCH or CXPACKET values even though the current incident is caused by transaction blocking.  
**Primary starting evidence:** Two non-destructive sys.dm_os_wait_stats snapshots over a defined period, active waits, server start time and application timeline  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At noon a DBA sees PAGEIOLATCH_SH at the top of the server wait-stat dashboard and requests faster SSDs. The application is currently timing out, but an engineer who checked the storage telemetry sees healthy physical read latency. The missing clue is that the dashboard displays totals since the SQL Server last started 96 days ago. The largest read waits came from a quarterly reporting job three weeks earlier; the present incident began fifteen minutes ago. A short differential snapshot tells a different story: LCK_M_X and LCK_M_S surged, while PAGEIOLATCH barely changed.
The DBA identifies a sleeping session with an open transaction in the active-request snapshot and confirms its lock ownership. After the application team safely completes that transaction, p95 returns to baseline without replacing storage or restarting SQL Server. A new monitoring view calculates interval wait deltas normalized by request count, labels SQL restart resets, and excludes idle categories from the top-line incident chart. The main lesson is not that PAGEIOLATCH was wrong; it was correct historical data asked to answer the wrong timeframe.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Top lifetime wait | PAGEIOLATCH | PAGEIOLATCH | Historical only |
| Top incident delta | LCK_M_X | LCK_M_X | No large abnormal delta |
| Order API p95 | 240 ms | 8.7 sec | 265 ms |
| Read latency | 5 ms | 5 ms | 5 ms |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

sys.dm_os_wait_stats exposes cumulative wait counts and durations. They reset at engine startup and can also be cleared intentionally (which incident responders should not do). A long uptime blends many workloads and maintenance windows. Wait duration is cumulative across tasks and can exceed wall-clock time. Signal wait time is a subset of wait time representing runnable delay after the resource becomes available; it is not a separate amount to add. A useful incident diagnosis compares a defined time window, active requests and app performance, not a ranking of raw uptime totals.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Measure two snapshots over a representative 10–30 second window, and repeat if the symptom is intermittent. The DMVs in this chapter are server scoped; Azure SQL Database limits this visibility and should use per-database resource metrics and Query Store wait categories instead. Confirm whether the server restarted or counters were manually cleared between samples. Inspect actual requests, blocking session IDs, scheduler queues and Query Store query-level waits; a dashboard full of idle waits or harmless CXCONSUMER may distort prioritization.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `SQL,VM,MI`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 067, capture the immediate evidence target: **Two non-destructive sys.dm_os_wait_stats snapshots over a defined period, active waits, server start time and application timeline**. The working symptom is **a wait-stat dashboard highlights high cumulative pageiolatch or cxpacket values even though the current incident is caused by transaction blocking**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 067 — Script 02. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 03. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 04. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Check current SQL request CPU relative to duration

**Purpose:** Separate compute-bound statements from sessions whose elapsed time is mostly waiting. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 05. */
/* READ ONLY. cpu_time is ms of worker time, not percent CPU. */
SELECT TOP (30) session_id,request_id,
       cpu_time AS request_cpu_ms,
       total_elapsed_time AS elapsed_ms,
       logical_reads,wait_type,
       degree_of_parallelism
FROM sys.dm_exec_requests
WHERE session_id<>@@SPID
ORDER BY cpu_time DESC;
```

**Interpretation:** CPU time can exceed elapsed under parallel execution. degree_of_parallelism availability depends on version; omit that column if unsupported. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 06. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 07. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 08. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Inspect XE session runtime health and event loss

**Purpose:** A configured session may be stopped, overloaded, dropping events, or generating excessive trace bytes. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 09. */
/* SQL Server / VM / MI; capture TWO snapshots to compute rates.
   Some DMV columns require recent engine versions. READ ONLY. */
SELECT name,create_time,total_buffer_size,
       dropped_event_count,dropped_buffer_count,
       pending_buffers,total_regular_buffers,
       total_bytes_generated
FROM sys.dm_xe_sessions ORDER BY dropped_event_count DESC;
```

**Interpretation:** Counters accumulate since XE session start; compare deltas and timestamps. Absence of dropped events does not prove low overhead, and dropped events cannot be recovered afterward. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Inspect Resource Governor workload group execution counters

**Purpose:** Runtime queue pressure can identify which group is constrained. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 10. */
/* Server SQL/VM/MI. READ ONLY. Cumulative counters; take deltas. */
SELECT g.group_id,g.name,
       g.total_request_count,
       g.total_queued_request_count,
       g.active_request_count,g.queued_request_count,
       g.total_cpu_usage_ms
FROM sys.dm_resource_governor_workload_groups g
ORDER BY g.queued_request_count DESC;
```

**Interpretation:** Counters reset on restart or reconfiguration; measure change over aligned intervals. Do not infer that every queued request is due to CPU when a memory grant or group concurrency policy may be limiting it. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Report interval-level execution counts for one query

**Purpose:** Align plan performance with the incident rather than mixing weeks of healthy and bad measurements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 11. */
/* Aggregate Query Store data, including in-memory/current interval rows. */
DECLARE @QueryID bigint=42;
SELECT i.start_time,i.end_time,p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_duration*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgCPU_ms
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE p.query_id=@QueryID AND i.start_time>DATEADD(day,-2,SYSUTCDATETIME())
GROUP BY i.start_time,i.end_time,p.plan_id
ORDER BY i.start_time DESC;
```

**Interpretation:** Changes in the number of requests or parameter mix are material. Use `execution_type` when separately quantifying client-aborted and exception-aborted queries. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 067 — Script 12. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Stale lifetime ranking | Huge total wait; near-zero current delta | Use interval snapshots and matching app metrics |
| Current lock blocking | LCK_M_* delta plus blocking_session_id | Identify root blocker and transaction owner |
| Actual new I/O slowdown | PAGEIOLATCH delta and file latency increase | Storage/read-demand investigation |
| Counter reset | Negative/short deltas or SQL restart | Start new interval and mark discontinuity |

**1. Stale lifetime ranking.** If the test shows *huge total wait; near-zero current delta*, prioritize *use interval snapshots and matching app metrics*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Current lock blocking.** If the test shows *lck_m_* delta plus blocking_session_id*, prioritize *identify root blocker and transaction owner*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Actual new I/O slowdown.** If the test shows *pageiolatch delta and file latency increase*, prioritize *storage/read-demand investigation*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. Counter reset.** If the test shows *negative/short deltas or sql restart*, prioritize *start new interval and mark discontinuity*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Do not reset wait stats as a troubleshooting step. Export the initial snapshot with UTC, server startup time and query request metrics. Once the current bottleneck is proved, act on that root cause only—for example, coordinate with an application owner on an open transaction. Do not add CPU, storage or change MAXDOP merely because of one high lifetime value. If a live blocking problem threatens SLAs, use an approved application-side containment procedure rather than terminating an unidentified session.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 067; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Build wait monitoring on time-window deltas, not single cumulative snapshots. Label wait type, total versus signal wait, sample duration, server start, request volume and workload shape. Maintain a maintained list of wait categories that merit context, rather than deleting every benign wait from raw evidence. Cross-check Query Store by plan where available; global waits alone cannot identify which statement created them. Add a validation test after every monitoring release to ensure that a server restart does not produce false negative rates.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

Take two sys.dm_os_wait_stats snapshots on a nonproduction SQL instance with a 10-second interval. Run a controlled blocking scenario between samples; inspect the resulting LCK_M_* delta. Compare with the lifetime top waits and confirm they differ. Restart is not necessary and must not be done for the lab. Observe signal_wait_time_ms and explain why it must not be added to total wait time. Save the experiment as two UTC-stamped reports.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** A wait-stat dashboard highlights high cumulative PAGEIOLATCH or CXPACKET values even though the current incident is caused by transaction blocking.

**First evidence:** Two non-destructive sys.dm_os_wait_stats snapshots over a defined period, active waits, server start time and application timeline.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Stale lifetime ranking, Current lock blocking, Actual new I/O slowdown, Counter reset. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 068 — CXPACKET and CXCONSUMER Are Misinterpreted {#case-068}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `ALL` — SQL Server on-premises; SQL Server on Azure Virtual Machines; Azure SQL Database; Azure SQL Managed Instance; hybrid applications when relevant.  
**Observed symptom:** A monitoring chart reports large parallelism wait totals and engineers propose a global MAXDOP 1 change without measuring throughput.  
**Primary starting evidence:** Actual plans and DOP, Query Store wait categories, active request CPU, concurrency, scheduler and throughput under realistic parallel workloads  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 13:35 a reporting dashboard shows CXPACKET and CXCONSUMER as two of the largest wait types. The operations manager asks whether parallelism should be disabled. The reporting query is processing a billion-row fact table with a healthy parallel plan, and its p95 is improving during batch windows. A new OLTP search query, however, became parallel unnecessarily after a release and is now running hundreds of times concurrently. Its CPU and worker usage increased, creating pressure for checkout traffic. Both plans can contribute parallelism waits, but the correct response for each is different.
The DBA records DOP, query CPU per execution, elapsed time, runnable queues and application throughput. A staging experiment with query-scoped MAXDOP values shows the large analytic report runs slower at DOP 1 but the small search query becomes more efficient at a lower DOP. The team tunes its predicates and estimates, then applies a narrowly scoped setting only if needed. Server-wide MAXDOP 1 would have harmed the working report and obscured the original bad query plan.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| OLTP search CPU/execution | 20 ms | 110 ms | 24 ms |
| OLTP search p95 | 130 ms | 900 ms | 145 ms |
| Analytics report duration | 12 sec | 12 sec | 12 sec |
| CPU utilization | 43% | 94% | 49% |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Parallel plans use multiple workers and exchange operators to distribute work. CXPACKET, CXCONSUMER and newer coordination waits can appear as part of normal work, not only as an indication of bad configuration. Parallelism can reduce elapsed time while increasing total CPU consumed by workers. High wait totals may arise from many executions and synchronization, and workload-level throughput matters more than one plan's wait count. Cost threshold for parallelism is an optimizer estimated cost gate, not elapsed seconds, and Azure SQL Database does not expose every instance-level setting available in SQL Server.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Use query-specific evidence. Compare actual execution plans and worker distribution where available, total CPU and wall-clock, plus number of concurrent requests and worker utilization. A query can have high parallelism waits yet be the fastest valid strategy for a broad analytic query. A small OLTP query might go parallel because cardinality estimates or cost threshold are misleading; fix the estimates or index first. Avoid treating CXCONSUMER as a directly actionable bottleneck without additional evidence.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `ALL`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 068, capture the immediate evidence target: **Actual plans and DOP, Query Store wait categories, active request CPU, concurrency, scheduler and throughput under realistic parallel workloads**. The working symptom is **a monitoring chart reports large parallelism wait totals and engineers propose a global maxdop 1 change without measuring throughput**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 02. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 03. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 04. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — Compare one query across plans and representative windows

**Purpose:** Compare weighted averages by plan ID rather than averaging averages without execution counts. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 05. */
/* Set @QueryID from earlier evidence. SQL times in microseconds. */
DECLARE @QueryID bigint=42;
SELECT p.plan_id,p.is_forced_plan,p.is_parallel_plan,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS CPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS Duration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS Reads
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
WHERE p.query_id=@QueryID AND r.execution_type=0
GROUP BY p.plan_id,p.is_forced_plan,p.is_parallel_plan
ORDER BY Executions DESC;
```

**Interpretation:** The query has no time filter: use it only for exploratory context. For incident proof join runtime_stats_interval and filter a matched window. Parameter distributions and result size can invalidate simple plan comparisons. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 06. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Check current SQL request CPU relative to duration

**Purpose:** Separate compute-bound statements from sessions whose elapsed time is mostly waiting. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 07. */
/* READ ONLY. cpu_time is ms of worker time, not percent CPU. */
SELECT TOP (30) session_id,request_id,
       cpu_time AS request_cpu_ms,
       total_elapsed_time AS elapsed_ms,
       logical_reads,wait_type,
       degree_of_parallelism
FROM sys.dm_exec_requests
WHERE session_id<>@@SPID
ORDER BY cpu_time DESC;
```

**Interpretation:** CPU time can exceed elapsed under parallel execution. degree_of_parallelism availability depends on version; omit that column if unsupported. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 08. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 068 — Script 09. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Check Query Store hints without applying changes

**Purpose:** A query-scoped hint can silently become incompatible with new schema, other hints or workload changes. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 10. */
/* Requires Query Store hints support (SQL Server 2022+ / eligible Azure). */
SELECT query_id,query_hint_text,
       query_hint_failure_count,last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_hint_failure_count DESC;
```

**Interpretation:** Absence of rows means no Query Store hints in this database; it does not prove there are no OPTION() hints in SQL text or plan guides. On older SQL Server versions, skip this view. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Inspect Resource Governor configured pools and workload groups

**Purpose:** A configured cap or group concurrency restriction may cause intentional throttling even when host CPU is idle. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 11. */
/* SQL Server (supported editions) and Azure SQL MI. READ ONLY. */
SELECT g.group_id,g.name AS GroupName,p.name AS PoolName,
       g.request_max_memory_grant_percent,
       g.group_max_requests,g.importance,
       p.min_cpu_percent,p.max_cpu_percent
FROM sys.resource_governor_workload_groups g
JOIN sys.resource_governor_resource_pools p
  ON p.pool_id=g.pool_id
ORDER BY PoolName,GroupName;
```

**Interpretation:** Configured values must be linked to actual classified sessions and runtime waits. For Managed Instance changes, execute the supported configuration workflow from master on primary. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Count captured plans and queries over recent hours

**Purpose:** Check that the recorder is capturing current intervals, not merely displaying historic rows. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 068 — Script 12. */
/* Query Store inventory over the last four UTC hours. READ ONLY. */
DECLARE @StartUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT COUNT(DISTINCT q.query_id) AS CapturedQueries,
       COUNT(DISTINCT p.plan_id) AS CapturedPlans,
       MIN(i.start_time) AS EarliestInterval,
       MAX(i.end_time) AS LatestInterval
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE i.start_time >= @StartUTC;
```

**Interpretation:** An absence of fresh intervals might reflect no executions, Query Store state, filtered capture, delayed persistence, or permissions. Correlate with independent application requests before declaring an outage. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Healthy large analytical parallelism | DOP >1; lower elapsed without OLTP impact | Keep parallelism; monitor resource budgets |
| Excess OLTP parallelism | Many small calls; high aggregate CPU and worker demand | Tune plan and consider query-scoped MAXDOP |
| Skewed parallel branches | One thread handles much more work; plan skew and spills | Fix estimates, distribution or join operator |
| External CPU limitation | High runnable queues with host/VM bottleneck | Investigate host limits and service tier |

**1. Healthy large analytical parallelism.** If the test shows *dop >1; lower elapsed without oltp impact*, prioritize *keep parallelism; monitor resource budgets*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Excess OLTP parallelism.** If the test shows *many small calls; high aggregate cpu and worker demand*, prioritize *tune plan and consider query-scoped maxdop*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Skewed parallel branches.** If the test shows *one thread handles much more work; plan skew and spills*, prioritize *fix estimates, distribution or join operator*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. External CPU limitation.** If the test shows *high runnable queues with host/vm bottleneck*, prioritize *investigate host limits and service tier*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

If a confirmed runaway parallel report is harming OLTP, reduce its approved concurrency or schedule it away from peak hours. On supported platforms, test query-scoped MAXDOP as a temporary mitigation. Avoid blanket MAXDOP 1 or global cost-threshold changes during an active incident unless there is broad workload evidence and a rollback plan. The change owner must verify that parallel reports, ETL and maintenance do not suffer unacceptable regression.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 068; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Use representative mixed-workload benchmarks to right-size query and instance policies. Optimize poorly selective joins, expensive sorts and memory grants, and assess per-query DOP where supported. Confirm CPU capacity, worker headroom, actual p95 and throughput. Include both small OLTP calls and long analytical workloads in the acceptance test, because the setting that makes one class happy may punish the other.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

On a nonproduction workload with a moderate analytics table, run a tested aggregation with default DOP, MAXDOP 1, 2 and 4. Capture CPU, duration, waits, logical reads and elapsed throughput with concurrent requests. Change DOP via per-query OPTION(MAXDOP n) only in the lab. Verify that a lower elapsed time can coincide with a larger cumulative CPU total; do not compare plans using wait totals alone.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** A monitoring chart reports large parallelism wait totals and engineers propose a global MAXDOP 1 change without measuring throughput.

**First evidence:** Actual plans and DOP, Query Store wait categories, active request CPU, concurrency, scheduler and throughput under realistic parallel workloads.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Healthy large analytical parallelism, Excess OLTP parallelism, Skewed parallel branches, External CPU limitation. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 069 — SOS_SCHEDULER_YIELD Is Misdiagnosed as I/O {#case-069}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure Virtual Machines, and Azure SQL Managed Instance. Not a directly configurable Azure SQL Database instance-level runbook.  
**Observed symptom:** SOS_SCHEDULER_YIELD is high, but the initial incident response treats it as a disk latency alert.  
**Primary starting evidence:** Runnable scheduler queues, SQL process CPU, per-query CPU and logical reads, and actual I/O latency telemetry  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 09:55 an order-processing system slows sharply. The monitoring chart highlights SOS_SCHEDULER_YIELD, and an engineer reads the word “yield” as a disk retry or deferred file access. The team prepares to move the database files. The senior DBA checks the scheduling model instead: SQL workers periodically yield after consuming their execution quantum, and may be waiting for scheduler time. In the same period SQL process CPU is high, runnable queues have grown, and Query Store shows that a newly deployed search is reading far more pages per call. Actual storage I/O latency has not changed.
A staging replay confirms that a broad LIKE predicate now forces expensive repeated scans. Correcting the access path lowers worker CPU per execution and clears runnable queues while user throughput increases. The dashboard's alert logic is rewritten to distinguish CPU-scheduler waits from PAGEIOLATCH_SH and IO_COMPLETION. The disk team is pleased that nobody ordered an expensive storage migration to solve a CPU problem.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| SQL process CPU | 40% | 96% | 47% |
| Runnable queues | 0–1 | 12–18 | 0–2 |
| Order query CPU | 16 ms | 150 ms | 19 ms |
| Physical read latency | 5 ms | 5 ms | 5 ms |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

SOS_SCHEDULER_YIELD is a cooperative scheduling signal associated with workers yielding CPU execution. It is not a physical read-wait type. Elevated occurrences can be normal for CPU-intensive scans, but sustained queue growth under load can indicate CPU pressure, per-query inefficiency, worker contention or VM scheduling limitations. A wait type alone does not tell whether the engine, operating system or hypervisor is responsible for runnable delay; correlate SQL process CPU, host counters and scheduler samples. SQL worker CPU is different from end-to-end elapsed time and from I/O completion time.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** The first decisive split is CPU execution versus storage waiting. If SOS_SCHEDULER_YIELD increases while CPU, runnable tasks and logical reads rise, look for inefficient or overly frequent queries. If SQL process CPU is moderate but runnable queues are prolonged, check host scheduling delays and configured core/edition limits. If PAGEIOLATCH or WRITELOG rises with file latency, that is separate I/O evidence. Do not use a single snapshot to declare CPU saturation: sample across multiple points and align them with application p95 and throughput.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `SQL,VM,MI`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 069, capture the immediate evidence target: **Runnable scheduler queues, SQL process CPU, per-query CPU and logical reads, and actual I/O latency telemetry**. The working symptom is **sos_scheduler_yield is high, but the initial incident response treats it as a disk latency alert**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Check current SQL request CPU relative to duration

**Purpose:** Separate compute-bound statements from sessions whose elapsed time is mostly waiting. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 02. */
/* READ ONLY. cpu_time is ms of worker time, not percent CPU. */
SELECT TOP (30) session_id,request_id,
       cpu_time AS request_cpu_ms,
       total_elapsed_time AS elapsed_ms,
       logical_reads,wait_type,
       degree_of_parallelism
FROM sys.dm_exec_requests
WHERE session_id<>@@SPID
ORDER BY cpu_time DESC;
```

**Interpretation:** CPU time can exceed elapsed under parallel execution. degree_of_parallelism availability depends on version; omit that column if unsupported. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Sample visible schedulers and runnable queues

**Purpose:** Runnable queues indicate workers waiting to execute on CPU, not storage I/O latency by themselves. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 03. */
/* SQL Server / Azure VM / MI when permitted. READ ONLY. */
SELECT scheduler_id,status,current_tasks_count,
 runnable_tasks_count,active_workers_count,
 current_workers_count
FROM sys.dm_os_schedulers
WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** One snapshot is weak; collect a short series correlated with CPU, spinlocks, DOP and workload demand. Managed services can restrict visibility. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 069 — Script 04. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 05. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 06. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 07. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Compare one query across plans and representative windows

**Purpose:** Compare weighted averages by plan ID rather than averaging averages without execution counts. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 08. */
/* Set @QueryID from earlier evidence. SQL times in microseconds. */
DECLARE @QueryID bigint=42;
SELECT p.plan_id,p.is_forced_plan,p.is_parallel_plan,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS CPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS Duration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS Reads
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
WHERE p.query_id=@QueryID AND r.execution_type=0
GROUP BY p.plan_id,p.is_forced_plan,p.is_parallel_plan
ORDER BY Executions DESC;
```

**Interpretation:** The query has no time filter: use it only for exploratory context. For incident proof join runtime_stats_interval and filter a matched window. Parameter distributions and result size can invalidate simple plan comparisons. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Inventory configured server-scoped Extended Events sessions

**Purpose:** Find what the team actually configured before creating yet another tracing session. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 09. */
/* SQL Server / Azure VM / MI only. READ ONLY. */
SELECT s.name,s.event_retention_mode_desc,
       s.max_memory,s.max_dispatch_latency,
       s.track_causality
FROM sys.server_event_sessions s
ORDER BY s.name;
SELECT e.event_session_id,e.name AS EventName,e.package,
       e.predicate
FROM sys.server_event_session_events e
ORDER BY e.event_session_id,e.name;
```

**Interpretation:** Server-scoped sessions and DMVs are not used in Azure SQL Database. An event predicate that captures every completed statement can be more costly than a tightly scoped collection. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Inspect Resource Governor configured pools and workload groups

**Purpose:** A configured cap or group concurrency restriction may cause intentional throttling even when host CPU is idle. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 10. */
/* SQL Server (supported editions) and Azure SQL MI. READ ONLY. */
SELECT g.group_id,g.name AS GroupName,p.name AS PoolName,
       g.request_max_memory_grant_percent,
       g.group_max_requests,g.importance,
       p.min_cpu_percent,p.max_cpu_percent
FROM sys.resource_governor_workload_groups g
JOIN sys.resource_governor_resource_pools p
  ON p.pool_id=g.pool_id
ORDER BY PoolName,GroupName;
```

**Interpretation:** Configured values must be linked to actual classified sessions and runtime waits. For Managed Instance changes, execute the supported configuration workflow from master on primary. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 11. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Review resource pool runtime usage and governance

**Purpose:** Pool runtime state differentiates group pressure from whole-instance saturation. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 069 — Script 12. */
/* SQL Server supported editions / Azure SQL Managed Instance. READ ONLY. */
SELECT p.pool_id,p.name,
       p.total_cpu_usage_ms,
       p.used_memgrant_kb,p.target_memory_kb,
       p.active_memgrant_count,p.out_of_memory_count
FROM sys.dm_resource_governor_resource_pools p
ORDER BY p.total_cpu_usage_ms DESC;
```

**Interpretation:** A resource pool can be busy while physical host CPU shows headroom. Measure delta counters and confirm the actual workload assignment. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Expensive CPU scans | Query CPU/reads rise, scheduler runnable grows | Tune predicates/index and request frequency |
| Legitimate high compute load | Business volume up, healthy per-request cost | Capacity planning or approved scheduling |
| VM scheduling or CPU limits | SQL CPU moderate but runnable backlog; host ready/steal evidence | Infrastructure investigation |
| True storage issue elsewhere | PAGEIOLATCH and file latency rise separately | Treat IO as independent evidence, not SOS yield |

**1. Expensive CPU scans.** If the test shows *query cpu/reads rise, scheduler runnable grows*, prioritize *tune predicates/index and request frequency*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Legitimate high compute load.** If the test shows *business volume up, healthy per-request cost*, prioritize *capacity planning or approved scheduling*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. VM scheduling or CPU limits.** If the test shows *sql cpu moderate but runnable backlog; host ready/steal evidence*, prioritize *infrastructure investigation*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. True storage issue elsewhere.** If the test shows *pageiolatch and file latency rise separately*, prioritize *treat io as independent evidence, not sos yield*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Reduce an approved runaway query or batch's concurrency while its plan is investigated. Keep critical OLTP paths available. If an application retry loop amplifies SQL calls, bound retries and validate idempotency. Never recommend clearing the buffer pool, rebuilding all indexes or moving data files just because of SOS_SCHEDULER_YIELD. Any global MAXDOP change requires mixed-workload testing and a rollback decision. Record whether the CPU demand is owned by SQL Server or another process.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 069; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Eliminate unnecessary row processing, enforce sensible query shapes, correct stale or misleading estimates and address application N+1 calls. Build monitoring on CPU per request, throughput, runnable tasks and host metrics. Establish a performance test that reproduces the same business workload and checks that I/O wait classes do not worsen after the fix. If the hardware limit is confirmed, size capacity against the measured demand with honest cost and availability trade-offs.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

In a lab, run a CPU-heavy deterministic calculation or wide scan on a sufficiently sized test table while sampling sys.dm_os_schedulers. Measure actual CPU and SOS yield deltas, then compare with a separate controlled read-intensive query. No system cache clearing is needed. Demonstrate that the scheduler signal and the I/O wait signal differ, and ensure the test ends before it affects other users.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** SOS_SCHEDULER_YIELD is high, but the initial incident response treats it as a disk latency alert.

**First evidence:** Runnable scheduler queues, SQL process CPU, per-query CPU and logical reads, and actual I/O latency telemetry.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Expensive CPU scans, Legitimate high compute load, VM scheduling or CPU limits, True storage issue elsewhere. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

---


---

## Case 070 — Resource Governor Limits an Otherwise Healthy Workload {#case-070}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VII — Query Store, Extended Events and Wait Forensics  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** `E` (qualitative editorial classification)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure Virtual Machines, and Azure SQL Managed Instance. Not a directly configurable Azure SQL Database instance-level runbook.  
**Observed symptom:** A report is slow or queued even though host CPU and memory have headroom because the connection is classified into a constrained workload group.  
**Primary starting evidence:** Resource Governor pool/group policy, runtime queues, session group_id, classification function and query waits  
**Publication status:** Professional technical training draft; SQL not executed against a live SQL Server.

> **The field rule:** A performance observation is a clue, not a conviction. Timestamp it, compare the right baseline, follow the next discriminating test, and change only what the evidence supports. Keep SQL execution and business-user experience visible together.

### 1. Instructor's incident narrative — start with a user complaint

At 16:20 a reporting team complains that a nightly risk report takes twenty minutes even though SQL Server CPU stays below 40%. The DBA finds the query plan reasonably efficient, and the storage path is healthy. At first, this looks like a misleading performance alarm. Then a colleague notices that the new application connection string sets an application name used by the Resource Governor classifier. Those connections are routed into a low-priority reporting group intended for a different service. Its GROUP_MAX_REQUESTS and CPU policy were designed for light ad hoc dashboards, not the risk batch.
The DBA compares resource-pool policy, runtime queue counters and the active sessions' group_id. They run a representative staging workload in the intended group and show that throttling, not SQL plan regression, explains the delay. The incident commander approves a temporary application scheduling workaround. The permanent correction is to fix classification and documented quotas, not to disable all resource governance. New pooled connections are validated because changes in classification generally apply when sessions connect, and an untested classifier alteration could move other workloads unexpectedly.

The story is intentionally fictional. In a real incident, use sanitized Query Store, XE and application evidence. Record the business operation, failure and incident owner; “SQL Server is slow” is too vague for a reliable diagnosis.

#### Incident scoreboard — illustrative only

| Measure | Healthy baseline | Incident | Illustrative validated state |
|---|---|---|---|
| Host CPU | 35% | 38% | 40% |
| Reporting group queued | 0 | 28 | 0 |
| Risk report elapsed | 3.5 min | 21 min | 4.0 min |
| Other OLTP p95 | 240 ms | 245 ms | 245 ms |

**Instructor's challenge:** Which figures represent user experience, and which are database signals? Better internal counters alone do not prove customer recovery.

### 2. Basic concepts — understand the subsystem before changing it

Resource Governor can regulate CPU, query memory grants, concurrent requests and other resources for workloads in supported SQL Server editions and Azure SQL Managed Instance. Configuration is defined by resource pools, workload groups and, optionally, a classifier function. A query's plan and CPU per execution may be acceptable while the request spends time queued or receives a limited share of the server. Azure SQL Database has its own service-tier resource governance; tenants cannot apply this same server Resource Governor configuration there. SQL Server 2025 expands edition support for Resource Governor compared with earlier releases; validate build and SKU before following configuration examples.

Three practical distinctions matter. First, a **request** is not the same as a **session**; a pooled session may be idle while an expensive request has already completed. Second, a **sample** is not the same as a **rate**: sys.dm_os_wait_stats, event counters and several workload-group DMVs accumulate values, so two timestamped snapshots are necessary to calculate meaningful incident-period change. Third, a **plan** is not the same as a **finished business transaction**; a SQL statement may complete before the application finishes result processing or commits a larger workflow.

**Case-specific engineering test:** Do not assume that a low system CPU percentage proves extra capacity is available to a constrained workload. Map the actual group_id of the application's sessions to configured and runtime groups. Review both pool and group settings, not only MAX_CPU_PERCENT. Some values are ceilings or soft limits dependent on competing workload demand. Compare queued request counts, total request rate, memory grant size, worker usage and query plan costs. A classifier function can select a group from connection metadata; existing pooled sessions may require reconnect to take effect after policy changes.

If a symptom appears only after a release, treat the release timestamp as a lead. Some regressions stem from a changed SQL statement, transaction boundary, capture policy or configuration. Others reflect an unrelated rise in concurrency or a service-tier resource limit at roughly the same time. Correlation becomes causation only when the measured mechanism explains the lost time and a controlled test changes the predicted metric without introducing an unacceptable regression elsewhere.

#### Safety and platform translation

This chapter uses the user's exact platform classification `SQL,VM,MI`. It does **not** mean that every DMV, XE event or ALTER statement is available on all platforms. Server-level XE, Resource Governor and instance wait statistics require SQL Server/VM/MI support and permissions. Azure SQL Database commonly needs database-scoped Query Store and XE equivalents, Azure Monitor, and service-tier telemetry. SQL Server 2022+ performance-state permissions differ from older VIEW SERVER STATE/VIEW DATABASE STATE permissions. Check the current database build, access policy and edition before executing any diagnostic example.

The default response is observation before mutation. Do not clear Query Store or wait stats, restart SQL Server, delete XE targets, terminate an unknown session, or reconfigure global settings as a first diagnostic move. Production-changing snippets later in this chapter are deliberately **disabled inside comments**. A high-read diagnostic SELECT can also harm a busy server; limit time windows, row counts, plan XML and tracing payloads.

### 3. Stage 1 — Confirm and scope

**Goal:** Agree on what went wrong and who owns it before searching for a favorite wait type. Record UTC start and end, the last healthy matched interval, database, SQL version/compatibility, service tier, affected operation, affected tenants, concurrency, normal request count, p50/p95/p99, error rate, and any deployment or policy change. Collect an unaffected operation as a control when possible. Do not use an unrelated quiet-hour baseline for a peak-hour incident.

For Case 070, capture the immediate evidence target: **Resource Governor pool/group policy, runtime queues, session group_id, classification function and query waits**. The working symptom is **a report is slow or queued even though host cpu and memory have headroom because the connection is classified into a constrained workload group**. Ask the development team for a correlation ID and query text/procedure name, and ask infrastructure or Azure operations for time-aligned CPU, I/O and tier metrics. Do not presume that a missing row in one catalog means the event never happened.

**What you must know before Stage 2:** Who can approve a change, which telemetry is permitted, whether statement text contains personal data, what qualifies as customer recovery, and which monitoring source continues to function if the main collector is unavailable.

**Handoff packet 1:** Incident UTC; users/operations; baseline versus incident; environment; recent changes; current hypotheses; redaction policy; incident commander; approval and rollback owner.

### 4. Stage 2 — Collect evidence with commented SQL

Run the diagnostic sequence below in order, **but only the statements compatible with your platform and permissions**. All scripts illustrate a forensic technique; many use example IDs or placeholder names which must be replaced with actual identifiers before execution. Some two-snapshot scripts create/drop a local temporary table and wait briefly; this is limited diagnostic state, not a change to user tables. The scripts that modify configuration remain disabled by design.

Correlate each output with a UTC timestamp and an external application signal. A Query Store chart can be correct about history but omit a new query; an XE session can be active yet drop events; a plan may be forced but become inefficient for a different parameter population; a large server-wide wait total can say nothing about the current endpoint. Resolve these ambiguities before writing a root-cause statement.

#### SQL Script 01 — Establish time, database, build, and compatibility

**Purpose:** A baseline taken from the wrong database, version, or time window is not a baseline. **Platform:** `ALL`; use only where supported. **Permissions:** Appropriate metadata/performance-state permissions; see opening permission matrix; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 01. */
/* CONTEXT: record UTC and environment. READ ONLY. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Record UTC, build, current database, edition, and compatibility. On managed services, add service tier from Azure Monitor; server edition alone does not identify the tier. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 02 — Inspect Resource Governor configured pools and workload groups

**Purpose:** A configured cap or group concurrency restriction may cause intentional throttling even when host CPU is idle. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 02. */
/* SQL Server (supported editions) and Azure SQL MI. READ ONLY. */
SELECT g.group_id,g.name AS GroupName,p.name AS PoolName,
       g.request_max_memory_grant_percent,
       g.group_max_requests,g.importance,
       p.min_cpu_percent,p.max_cpu_percent
FROM sys.resource_governor_workload_groups g
JOIN sys.resource_governor_resource_pools p
  ON p.pool_id=g.pool_id
ORDER BY PoolName,GroupName;
```

**Interpretation:** Configured values must be linked to actual classified sessions and runtime waits. For Managed Instance changes, execute the supported configuration workflow from master on primary. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 03 — Inspect Resource Governor workload group execution counters

**Purpose:** Runtime queue pressure can identify which group is constrained. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 03. */
/* Server SQL/VM/MI. READ ONLY. Cumulative counters; take deltas. */
SELECT g.group_id,g.name,
       g.total_request_count,
       g.total_queued_request_count,
       g.active_request_count,g.queued_request_count,
       g.total_cpu_usage_ms
FROM sys.dm_resource_governor_workload_groups g
ORDER BY g.queued_request_count DESC;
```

**Interpretation:** Counters reset on restart or reconfiguration; measure change over aligned intervals. Do not infer that every queued request is due to CPU when a memory grant or group concurrency policy may be limiting it. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 04 — Join current connections with workload-group assignments

**Purpose:** Determine whether the reported application is actually classified into the group being blamed. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 04. */
/* SQL Server / VM / MI. READ ONLY. */
SELECT s.group_id,g.name AS GroupName,
       COUNT(*) AS Connections,
       SUM(CASE WHEN s.status=N'running' THEN 1 ELSE 0 END) AS RunningConnections
FROM sys.dm_exec_sessions s
LEFT JOIN sys.resource_governor_workload_groups g
 ON g.group_id=s.group_id
WHERE s.is_user_process=1
GROUP BY s.group_id,g.name
ORDER BY Connections DESC;
```

**Interpretation:** A change to the classifier generally affects new connections; existing pooled connections can remain assigned to their old workload groups until reconnect. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 05 — See what current requests wait for

**Purpose:** An active snapshot can expose lock, CPU, I/O and worker-delay signatures. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 05. */
/* Instance visibility varies by service and permission. READ ONLY. */
SELECT TOP (35) r.session_id,r.request_id,r.status,
 r.cpu_time AS cpu_ms,r.total_elapsed_time AS elapsed_ms,
 r.wait_type,r.wait_time AS wait_ms,r.blocking_session_id,
 r.logical_reads,r.reads,r.writes
FROM sys.dm_exec_requests r
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation:** Completed statements disappear immediately. A zero blocking_session_id does not rule out resource waits. Capture during symptoms and use Query Store/XE for history. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 06 — Summarize Query Store waits by plan and time interval

**Purpose:** Query-level wait categories connect a plan to a waiting subsystem more directly than instance-wide counters. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 06. */
/* Query Store wait categories are AGGREGATED, not individual wait types.
   Query Store wait data available on SQL Server 2017+ where enabled. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (35) p.query_id,w.plan_id,i.start_time,
       w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS TotalWait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_plan p ON p.plan_id=w.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time>=@StartUTC AND w.execution_type=0
GROUP BY p.query_id,w.plan_id,i.start_time,w.wait_category_desc
ORDER BY TotalWait_ms DESC;
```

**Interpretation:** The view can contain multiple rows per interval/category (flushed and in-memory); SUM them before comparing. Wait time summed across executions and tasks is not wall-clock latency. This view does not capture compilation waits. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 07 — Rank Query Store statements by recent total CPU and duration

**Purpose:** For each statement compare resource demand and execution frequency using a defined time window. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 07. */
/* Query Store CPU and runtime measures are in MICROSECONDS. READ ONLY. */
DECLARE @StartUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/1000.0 AS decimal(18,1)) AS TotalCPU_ms,
       CAST(SUM(r.avg_duration*r.count_executions)/
            NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_logical_io_reads*r.count_executions)/
            NULLIF(SUM(r.count_executions),0) AS decimal(18,0)) AS AvgLogicalReads
FROM sys.query_store_runtime_stats AS r
JOIN sys.query_store_runtime_stats_interval AS i
 ON r.runtime_stats_interval_id=i.runtime_stats_interval_id
JOIN sys.query_store_plan AS p ON p.plan_id=r.plan_id
JOIN sys.query_store_query AS q ON q.query_id=p.query_id
WHERE i.start_time>=@StartUTC AND r.execution_type=0
GROUP BY q.query_id,p.plan_id ORDER BY TotalCPU_ms DESC;
```

**Interpretation:** Rows from the current interval may exist both in-memory and persisted; aggregate by query/plan/interval rather than treating duplicate interval rows as duplicate workload. Compare the same workload mix and duration. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 08 — Measure wait statistics over an interval without clearing counters

**Purpose:** A lifetime total since SQL Server startup frequently tells you more about last month than about today. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** SESSION-LOCAL #temp table and 10-second WAITFOR; no permanent data change.

```sql
/* Case 070 — Script 08. */
/* SQL Server / VM / MI. Cumulative wait counters; sample twice.
   WAITFOR is a 10-second pause in THIS diagnostic session. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
INTO #BeforeWait
FROM sys.dm_os_wait_stats;
WAITFOR DELAY '00:00:10';
SELECT TOP (20) a.wait_type,
 a.waiting_tasks_count-b.waiting_tasks_count AS delta_tasks,
 a.wait_time_ms-b.wait_time_ms AS delta_wait_ms,
 a.signal_wait_time_ms-b.signal_wait_time_ms AS delta_signal_ms
FROM sys.dm_os_wait_stats a
JOIN #BeforeWait b ON b.wait_type=a.wait_type
WHERE a.wait_time_ms>=b.wait_time_ms
  AND a.wait_type NOT LIKE 'SLEEP%'
ORDER BY delta_wait_ms DESC;
DROP TABLE #BeforeWait;
```

**Interpretation:** This script creates and drops one temporary diagnostic table, so it is minimally invasive but not strictly read-only; it does not change user data. Confirm the service did not restart between samples and compare actual business workload. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 09 — Change-controlled group policy and rollback (disabled)

**Purpose:** Provides a bounded change example without silently changing instance policy. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 09. */
/* DISABLED — ONLY run after edition/tier validation and signed change.
   Record existing configured limits before touching them.
USE master;
ALTER WORKLOAD GROUP [ReportingGroup]
 WITH (GROUP_MAX_REQUESTS=40);
ALTER RESOURCE GOVERNOR RECONFIGURE;
-- ROLLBACK: restore exact prior GROUP_MAX_REQUESTS value:
ALTER WORKLOAD GROUP [ReportingGroup]
 WITH (GROUP_MAX_REQUESTS=0);
ALTER RESOURCE GOVERNOR RECONFIGURE;
*/
SELECT N'No Resource Governor settings changed' AS SafetyCheck;
```

**Interpretation:** 0 means unlimited for GROUP_MAX_REQUESTS in relevant configurations; do not assume it was the prior setting. Roll back to recorded original, and test new connections because classification may be connection-lifetime scoped. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 10 — Review resource pool runtime usage and governance

**Purpose:** Pool runtime state differentiates group pressure from whole-instance saturation. **Platform:** `ALL`; use only where supported. **Permissions:** Server performance-state access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 10. */
/* SQL Server supported editions / Azure SQL Managed Instance. READ ONLY. */
SELECT p.pool_id,p.name,
       p.total_cpu_usage_ms,
       p.used_memgrant_kb,p.target_memory_kb,
       p.active_memgrant_count,p.out_of_memory_count
FROM sys.dm_resource_governor_resource_pools p
ORDER BY p.total_cpu_usage_ms DESC;
```

**Interpretation:** A resource pool can be busy while physical host CPU shows headroom. Measure delta counters and confirm the actual workload assignment. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 11 — Report interval-level execution counts for one query

**Purpose:** Align plan performance with the incident rather than mixing weeks of healthy and bad measurements. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 11. */
/* Aggregate Query Store data, including in-memory/current interval rows. */
DECLARE @QueryID bigint=42;
SELECT i.start_time,i.end_time,p.plan_id,
       SUM(r.count_executions) AS Executions,
       CAST(SUM(r.avg_duration*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgDuration_ms,
       CAST(SUM(r.avg_cpu_time*r.count_executions)/
        NULLIF(SUM(r.count_executions),0)/1000.0 AS decimal(18,2)) AS AvgCPU_ms
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats r ON r.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=r.runtime_stats_interval_id
WHERE p.query_id=@QueryID AND i.start_time>DATEADD(day,-2,SYSUTCDATETIME())
GROUP BY i.start_time,i.end_time,p.plan_id
ORDER BY i.start_time DESC;
```

**Interpretation:** Changes in the number of requests or parameter mix are material. Use `execution_type` when separately quantifying client-aborted and exception-aborted queries. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.

#### SQL Script 12 — Check effective Query Store state and capture policy

**Purpose:** The desired state and actual state can diverge; a READ_ONLY Query Store can preserve old plans but stop collecting new runtime evidence. **Platform:** `ALL`; use only where supported. **Permissions:** Database performance-state / metadata access; exact grants vary by build. **Safety:** READ ONLY.

```sql
/* Case 070 — Script 12. */
/* Query Store options belong to the CURRENT DATABASE. READ ONLY. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc, size_based_cleanup_mode_desc,
       stale_query_threshold_days, interval_length_minutes,
       max_plans_per_query
FROM sys.database_query_store_options;
```

**Interpretation:** READ_WRITE is the normal desired collection state. For READ_ONLY, interpret readonly_reason as a bitmask, not as a simple boolean. Confirm edition/version before assuming optional fields exist. Record UTC; a missing result may reflect timing, capture or permission limits—not proof of health.


**Handoff packet 2:** Raw *redacted* DMV/Query Store/XE outputs with capture time; active versus historical distinction; sample duration; plan/query/session identifiers; execution counts; suspected mechanism; missing evidence and why it is missing.

### 5. Stage 3 — Isolate the root cause, not just a correlated counter

The investigation has four competing paths. Work through them systematically rather than editing an instance setting when the first indicator appears.

| Competing explanation | Decisive observation to seek | Next safe step |
|---|---|---|
| Wrong group classification | Session group_id maps to unintended capped group | Correct classifier/connection identity under controlled change |
| Intentional low resource cap | Group queues rise at stable host headroom | Revisit pool/group sizing with workload SLOs |
| Memory grant queue unrelated to RG | RESOURCE_SEMAPHORE and grant waits dominate | Investigate oversized grants and pool memory |
| True query regression | CPU or reads per execution climb under same group | Tune SQL, not governor policy |

**1. Wrong group classification.** If the test shows *session group_id maps to unintended capped group*, prioritize *correct classifier/connection identity under controlled change*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**2. Intentional low resource cap.** If the test shows *group queues rise at stable host headroom*, prioritize *revisit pool/group sizing with workload slos*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**3. Memory grant queue unrelated to RG.** If the test shows *resource_semaphore and grant waits dominate*, prioritize *investigate oversized grants and pool memory*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.


**4. True query regression.** If the test shows *cpu or reads per execution climb under same group*, prioritize *tune sql, not governor policy*. Do not extrapolate from the signal to every affected user: check the operating conditions and the original business request.



**Root-cause test design.** State an explicit prediction in advance: after the proposed correction the affected business endpoint should meet its p95 target **under comparable concurrency**, while the database metric tied to the mechanism should improve. Record parameter values, returned row count, query text hash, session SET options, plan IDs, database compatibility level, and cloud compute/storage tier. A test that changes all those things at once is not an interpretable experiment. Run both the winning and at least one losing hypothesis through the available evidence.

**How to handle contradictions.** A chart may show high wait time but a plan might be healthy; a Query Store aggregate may be missing a rare query; XE may contain no event because its target rolled over; a forced plan may be technically applied but slow under skew. Mark the observation as unresolved and seek a second independent source. Do not fill missing telemetry with a fabricated number. Report certainty explicitly as confirmed, likely, or unproven.

**Handoff packet 3:** Confirmed mechanism with evidence; alternative diagnoses eliminated or not yet tested; supporting SQL/query IDs and UTC window; staging experiment; expected benefit; known uncertainty.

### 6. Stage 4 — Mitigate safely during the incident

Contact workload owners and the DBA governance authority. If the report must run immediately, an application-side schedule or concurrency change may be safer than modifying instance configuration. Do not disable Resource Governor without verifying what it protects. Any approved group policy adjustment needs captured prior values, the number of affected sessions, an operational owner and clear rollback trigger. On MI, perform supported configuration operations in master on the primary; on older on-prem editions check licensing and feature availability.

#### Change-control worksheet

| Field | Required entry |
|---|---|
| Incident and service | Case 070; actual service and UTC incident identifier |
| Operator and approver | Separate named roles under local authorization |
| Action scope | Exact database, query ID, XE session, pool/group or application path |
| Expected mechanism | Which measured resource/counter should change, and why |
| Customer side effects | Retention gaps, plan stability, throughput, report delay or visibility trade-offs |
| Rollback | Exact prior setting/state and command or application rollback procedure |
| Abort threshold | SLA errors, p95 degradation or unexpected interference with unrelated workloads |
| Review point | Recheck at representative concurrency and immediately after deployment |

If the requested mitigation is not reversible, or if the team cannot prove ownership of the target, select a lower-risk containment or escalate. Avoid a universal “restart SQL Server” remedy because restarting loses transient evidence, disrupts users and can convert a narrow incident into a broad one. The mitigation is temporary; it must have an expiry and a named owner.

**Handoff packet 4:** Approval; exact action; before-state export; predicted and observed side effects; continuous monitoring; rollback trigger; expiry.

### 7. Stage 5 — Apply the lasting correction

Document classification rules and treat connection-string application names as managed interfaces, not informal labels. Maintain performance SLAs and capacity budgets for each workload group; monitor queue duration and total request counts alongside host CPU and p95. In staging, replay both reporting and OLTP loads to demonstrate that improving one group does not starve another. Review Resource Governor policy after new services are onboarded, SQL Server upgrades or connection pooling changes.

The durable improvement should address the mechanism shown by the evidence, not simply silence the dashboard. For example, if the problem is a collection gap, fix the lifecycle and fallback monitoring; if it is a forced plan, fix query shape or plan strategy; if it is a resource cap, correct the workload's policy and classification. Protect unrelated workloads. Test read and write paths, important parameter classes, error-handling behavior, concurrency and storage/CPU cost. An optimization that reduces SQL elapsed time but introduces duplicate business updates, incorrect results or a higher error rate is a failed optimization.

Follow a staged rollout: validate syntax and supported features in an isolated copy; replay a representative mixture of fast and slow transactions; compare p95 and throughput at the same arrival rate; then use limited production exposure with a rollback trigger. Preserve the original configuration and record operator approvals. Avoid automatic promotion of an AI-suggested index, MAXDOP change, XE configuration or hint without a measurable acceptance test.

**Handoff packet 5:** Code/configuration diff; feature/version/permission checks; approved test result; read/write regression matrix; reversible deployment plan; monitoring owner.

### 8. Stage 6 — Verify, close and prevent recurrence

The example scoreboard at the beginning is not evidence of success. In a real incident, repeat the affected business operation with the original parameters where permitted, plus representative small, medium and large populations. Compare the same time of day and arrival rate; where that is impossible, state the mismatch. Measure user-visible p95/p99 and errors, completed business operations per minute, database CPU and reads per execution, cumulative-counter deltas, query-level wait categories, XE loss where relevant, and cloud cost. Protect privacy when storing traces and query text.

#### Verification gate

| Gate | Pass criterion | If it fails |
|---|---|---|
| Incident-specific signal | The measured primary mechanism changed as predicted | Return to isolation; do not claim root cause |
| Query correctness | Same intended rows, updates, isolation and error semantics | Roll back the functional change |
| Application latency | p95/p99 and timeout rates reach an agreed target | Continue end-to-end tracing |
| Throughput and fairness | Healthy completed work, no starvation of another tenant | Adjust policy or revert |
| Durability | Remains healthy through one representative busy interval | Keep incident under observation |
| Evidence continuity | Monitoring can capture the next recurrence | Repair collection/retention before closure |

A closure report must state **what was measured**, **what was not captured**, **what change was made**, **who approved it**, **what business outcome improved**, and **how the change will be reversed if it regresses**. Attach the pre/post performance table with time zones, concurrency and error rates. Define alert thresholds from the actual baseline and business SLO, not from an invented universal number. Suggested review cadence: immediately after change, next busy interval, and after the next relevant maintenance or deployment cycle.

**Handoff packet 6:** Before/after performance evidence; functionality checks; unresolved risks; alert owner; next review date; remediation record.

### 9. Stage 7 — Instructor-led DBA lab and editorial acceptance

On a dedicated lab instance with Resource Governor support, inspect the default pools and groups first. Under change approval, create a small lab group and classifier to route a named test connection, then measure its group_id and runtime queue metrics. Reconnect to see classification changes. Remove all test objects and restore original classifier and group policy. Do not create classifier functions on production or hardcode a real business login into a demo.

#### Pause & Inspect — five reasoning prompts

1. Which exact SQL request and business operation is represented by the collected metric? Does it match the user's complaint?
2. Which counter is cumulative, which is instantaneous, and which represents an aggregated interval? How would you compare them correctly?
3. Does your platform support the selected DMV and XE scope? What is the Azure SQL Database alternative if not?
4. What contrary observation would invalidate your leading hypothesis and send you down a different branch?
5. Which change is temporary containment and which is the lasting correction? Who owns the rollback, and what is its trigger?

#### Micro-Challenge — write the incident commander update

In no more than eight sentences, explain the symptom without blaming SQL Server generically. State the current evidence, uncertainty, business impact, next safe diagnostic step, permitted mitigation, and the condition for closure. Your update should be understandable to a development lead and a cloud/infra engineer. Avoid exaggerating a correlation as proof.

#### Lab acceptance checklist

- [ ] All testing performed against a dedicated nonproduction database or approved isolated workload.
- [ ] Incident timing, timezone, service tier, compatibility level, and permissions documented.
- [ ] At least two independent evidence sources examined and their gaps stated.
- [ ] Cumulative counters converted to deltas where appropriate; Query Store time units verified.
- [ ] Competing hypotheses tested and a falsifying result recorded.
- [ ] Safety classification, approver, rollback and side effects attached to any changed setting.
- [ ] Correct result sets, transactional semantics and business throughput verified after tuning.
- [ ] Sample XEL/query text contains no unredacted production-sensitive values.

### 10. One-page emergency DBA quick-fix card

**Symptom:** A report is slow or queued even though host CPU and memory have headroom because the connection is classified into a constrained workload group.

**First evidence:** Resource Governor pool/group policy, runtime queues, session group_id, classification function and query waits.

**Do first:** Confirm affected business transaction, exact UTC window and matching healthy workload. Inspect only permitted Query Store, XE and DMV evidence. Preserve the current configuration and any surviving trace files. Do not restart, clear a store or reset wait stats to make a dashboard look healthy.

**Decision:** Distinguish Wrong group classification, Intentional low resource cap, Memory grant queue unrelated to RG, True query regression. A result that conflicts with the favorite diagnosis is a reason to collect more evidence, not a reason to discard the result.

**Contain:** One approved targeted reversible change with monitoring and owner. Keep unrelated tenants/services and the application data-correctness contract protected.

**Fix:** Address the demonstrated execution, telemetry or governance mechanism. Design the correction for current data volume and representative concurrency rather than one lucky test run.

**Verify:** Query-level metrics and application p95/p99; functional correctness; throughput; no unexpected write regression; no missing forensic evidence. Close only after a representative busy period and document a regression alert.

**Related chapters:** Case 005 (post-deployment regression), Case 014 (plan cache), Case 025 (parameter-sensitive plans), Case 031 (blocking chains), Case 032 (deadlocks), and the adjacent Part VII cases provide further decision paths.

**Senior DBA's closing lesson:** The healthiest monitoring system is not the one with the smallest waits or the prettiest graph. It is the one that leads a responder from a business complaint to a reproducible, evidence-backed correction without creating a second incident.

