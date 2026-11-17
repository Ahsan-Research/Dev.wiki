


# Part IX — Azure SQL Database, Managed Instance and Azure VMs {#part-09}

*Diagnose service-tier limits, Managed Instance and Azure VM constraints.*

## Case 081 — Azure SQL Database CPU Reaches Its Compute Limit {#case-081}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `VH` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** A sustained 95–100% compute-percent ceiling arrives during checkout traffic even though the SQL queries used to finish comfortably within the application SLA.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

At 09:08 UTC, the incident room sees a wall of 100% CPU in Azure Monitor for an Azure SQL Database. A developer announces that the SQL VM needs more processors; the DBA points out there is no customer-managed VM behind this database. The on-call analyst notices a release added a JSON projection to the order endpoint. It runs 14 times per checkout. The service tier is a vCore provisioned database. Raising compute could restore headroom, but first they need to distinguish excessive execution frequency, a bad plan, compilation activity and a genuine peak that simply outgrew the tier.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| API p95 | 260 ms | 4.8 s | 340 ms |
| Database avg CPU percent | 43% | 99% | 57% |
| Logical reads per checkout | 8,200 | 57,000 | 9,400 |
| Completed checkouts/minute | 870 | 510 | 830 |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

In Azure SQL Database `avg_cpu_percent` measures demand relative to the configured compute limit, not the CPU utilization of an operating system you administer. A short plateau at 100% can be a healthy burst; a sustained plateau accompanied by growing request latency, worker queues or errors is a capacity or efficiency problem. DTU and vCore models differ, and serverless also has minimum/maximum vCore and warm-up behavior. For the incident record capture the exact edition, service objective, max vCores where applicable, recent scaling, query mix and whether the observed CPU percentage is database-level or pool-level.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** A steady 100% CPU number is not a verdict. Ask whether the application is still completing its intended business volume; a well utilized database can perform well, whereas an almost idle database can be broken by blocking or upstream failure. For every CPU chart, show checkouts per minute, retries, error codes and p95. A scale action that hides a query regression until the next promotion is technical debt with a new invoice.

**Field note 2.** When discussing top SQL statements, distinguish cost per execution from executions per business operation. A statement consuming five milliseconds but executed fifty times per order is a different correction from a single expensive statement taking 250 milliseconds. Query Store runtime aggregation also matters: one mean across mixed parameter distributions may hide a heavy tenant. Keep one untouched control endpoint to test whether a fix helps only the offending path.

**Field note 3.** Azure SQL Database percentage utilization is tied to the tier and can change when the tier changes. A graph that falls from 95% to 50% immediately after scaling does not prove SQL CPU work halved; the denominator increased. Record vCores/DTUs alongside the metric. Compare database worker pressure, application throughput and weighted Query Store execution CPU before declaring success.

**Field note 4.** Do not recommend a server-wide MAXDOP tweak because one report is hot. Inspect plan choice and workload importance. Query Store hints, database-scoped settings or code changes should be trialed with the appropriate engine compatibility, permissions and rollback plan. Azure portal scaling can alter costs and availability; the incident commander needs approval and a time-bound rollback decision.

**Field note 5.** Close this case only when a representative peak replay holds the required capacity margin. Include query count per checkout, p95 and p99 latency, timeouts, CPU-percent distribution and cost per thousand orders. The infrastructure chart is one acceptance criterion; the product owner cares whether customers can place orders without duplicate charges or hidden retries.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** SQL CPU percentage and a separate workload numerator. **Primary current hypothesis:** The JSON formatting path and excessive calls are candidate sources of CPU demand; a truly larger customer peak is a competing explanation. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Find top Query Store reads to complement CPU

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 10 — FIND TOP QUERY STORE READS TO COMPLEMENT CPU */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) p.query_id,p.plan_id, SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
           NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS WeightedReads
FROM sys.query_store_plan AS p JOIN sys.query_store_runtime_stats AS rs
 ON rs.plan_id=p.plan_id GROUP BY p.query_id,p.plan_id
ORDER BY WeightedReads DESC;
```

**Interpretation:** High CPU with sharply rising reads per business transaction is often an execution/workload issue, not just a capacity shortage. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Check active connection concurrency

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 11 — CHECK ACTIVE CONNECTION CONCURRENCY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT s.status, COUNT(*) AS Sessions
FROM sys.dm_exec_sessions AS s WHERE s.is_user_process=1
GROUP BY s.status ORDER BY Sessions DESC;
```

**Interpretation:** Compare request concurrency to the application pool, not merely number of open connections. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Compute recent resource maxima and averages

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 081 / SCRIPT 12 — COMPUTE RECENT RESOURCE MAXIMA AND AVERAGES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT MIN(end_time) AS FirstUTC,MAX(end_time) AS LastUTC,
       MAX(avg_cpu_percent) AS PeakCPU,AVG(avg_cpu_percent) AS MeanCPU,
       MAX(max_worker_percent) AS PeakWorkerPercent,
       MAX(avg_data_io_percent) AS PeakDataIO
FROM sys.dm_db_resource_stats;
```

**Interpretation:** A peak at 100% should be evaluated with duration, p95 and business throughput; an isolated spike is not an automatic scale trigger. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether sql cpu percentage and a separate workload numerator looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| The workload suddenly calls a previously cheap query more often | Correlate API trace call counts and `count_executions` in Query Store; compare reads per business transaction, not only per SQL call. | An unreviewed production change based on one symptom || A plan or parameter distribution changed | Compare Query Store plans, runtime intervals, row estimates, compilations and logical reads for the same query ID. | An unreviewed production change based on one symptom || A concurrent operation monopolizes compute | Look for analytical or maintenance jobs in active requests and Query Store; match timestamps and resource-percent history. | An unreviewed production change based on one symptom || The legitimate business peak exceeds the current tier | Replay representative workloads at several approved compute sizes, measuring p95, throughput, error rate and spend. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — The workload suddenly calls a previously cheap query more often.** Correlate API trace call counts and `count_executions` in Query Store; compare reads per business transaction, not only per SQL call. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — A plan or parameter distribution changed.** Compare Query Store plans, runtime intervals, row estimates, compilations and logical reads for the same query ID. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — A concurrent operation monopolizes compute.** Look for analytical or maintenance jobs in active requests and Query Store; match timestamps and resource-percent history. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — The legitimate business peak exceeds the current tier.** Replay representative workloads at several approved compute sizes, measuring p95, throughput, error rate and spend. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare api p95 with database avg cpu percent. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: The JSON formatting path and excessive calls are candidate sources of CPU demand; a truly larger customer peak is a competing explanation. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Rate-limit the confirmed new code path while preserving order correctness and queue durability.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Improve query shape and per-order call count; capacity scaling requires finance approval and rollback.

Stop the accidental N+1 query path or revert the responsible application release first if proven; separately trial a right-sized tier. A scale-up is an incident mitigation, not proof that the SQL access pattern was appropriate. Fix the query plan, reduce calls, test connection concurrency, and retain capacity headroom for known bursts.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **top query store cpu milliseconds per checkout** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| API p95 | 260 ms | 4.8 s | 340 ms | Application + DBA/Cloud team |
| Database avg CPU percent | 43% | 99% | 57% | Application + DBA/Cloud team |
| Logical reads per checkout | 8,200 | 57,000 | 9,400 | Application + DBA/Cloud team |
| Completed checkouts/minute | 870 | 510 | 830 | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Sustained CPU above 80–90% for several intervals AND rising p95 or failed requests; tune the threshold using baseline variability and alert costs. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

In a disposable Azure SQL Database with Query Store enabled, run a bounded query from a test application at 1, 5 and 20 clients. Record `avg_cpu_percent`, Query Store CPU per execution, completed requests and end-to-end p95. Repeat after removing redundant application calls. Avoid a deliberately unbounded stress test on a shared pool.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** If CPU utilization drops after traffic disappears but business throughput also drops, did the incident improve or did the customers simply go away?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | A sustained 95–100% compute-percent ceiling arrives during checkout traffic even though the SQL queries used to finish comfortably within the application SLA. |
| First check | SQL CPU percentage and a separate workload numerator |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Rate-limit the confirmed new code path while preserving order correctness and queue durability. |
| Lasting fix to test | Improve query shape and per-order call count; capacity scaling requires finance approval and rollback. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 082 — Azure SQL Database Data I/O Reaches 100 Percent {#case-082}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `VH` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** The database reports 100% data I/O utilization and reports stall while CPU remains moderate.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

A product-search dashboard responds in 18 seconds after a catalog import. Azure Monitor shows data IO percentage pinned at 100, but CPU varies between 30 and 55%. The developer asks for an index rebuild, assuming that fragmented pages must be the culprit. The DBA spots a release change: the search predicate now wraps the indexed product key in a function, and the plan reads far more pages. Before resizing the database, the team checks whether the data IO limit is genuinely constraining throughput or whether the query simply requests an unnecessary volume of pages.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Search p95 | 420 ms | 18.4 s | 560 ms |
| Avg data IO percent | 31% | 100% | 44% |
| Reads per search | 3,600 | 480,000 | 5,100 |
| CPU percent | 37% | 43% | 39% |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

`avg_data_io_percent` is a percentage of the applicable data-I/O limit for the database, not a raw disk-latency millisecond measurement. A ceiling can be reached with many small reads, large throughput, or a changed plan. Hyperscale uses a different storage architecture; interpret data-I/O and page-server-related signals for that tier instead of treating every database as General Purpose remote storage. High I/O volume with low per-operation latency may be an inefficient query, while a storage cap can produce queueing even if the query shape is reasonable.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** The phrase 'data IO is 100%' can sound as if the storage array is physically broken. In Azure SQL Database the ratio is against the service tier's data-I/O resource cap. A query that requests hundreds of thousands of data pages can use the cap with acceptable individual I/O response times. Conversely, a small number of slow I/Os may be caused by a different problem. Examine I/O demand, resource saturation, query shape and user-visible waits together.

**Field note 2.** The fastest way to make an index worse is to add one without investigating write cost. A missing index recommendation is not a signed production change request. Identify the exact predicate, column types, join cardinalities and necessary output columns; test an index in staging and capture index size and write amplification. If the app returns 1,000,000 rows to render 20 items, reducing projection and pagination can beat a wider index.

**Field note 3.** Check the storage architecture before citing an expected latency threshold. Azure SQL Database service tiers are not interchangeable. General Purpose, Business Critical and Hyperscale take different data paths, and Hyperscale data IO interpretation deserves explicit attention. SQL Server VM disk tuning advice belongs to Case 089, not to this managed-database incident. Keep your diagnosis inside the controls you actually have.

**Field note 4.** A data IO ceiling is particularly instructive during migrations. The database may have maintained the same row count but acquired more historical rows in the queried range, or a parameter type may trigger an implicit conversion. Compare equivalent parameter values and plan versions across periods. Identify whether read volume per request, request count or tier capacity changed; often more than one did.

**Field note 5.** The lasting fix should be robust to growing data and changed parameter distributions. Test the new access path for both selective and nonselective queries, and separately verify imports, updates, deletes and lock behavior. A 90% read reduction in a single dashboard is not a sufficient win if the new index doubles nightly import time.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Read-volume evidence and service data I/O cap. **Primary current hypothesis:** A non-SARGable product predicate is a plausible read amplifier, but a genuine broad report could also justify many pages. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Rank Query Store logical-read outliers

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 10 — RANK QUERY STORE LOGICAL-READ OUTLIERS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) p.query_id,p.plan_id, SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS LogicalReadsPerRun
FROM sys.query_store_plan p JOIN sys.query_store_runtime_stats rs ON p.plan_id=rs.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY LogicalReadsPerRun DESC;
```

**Interpretation:** A read-heavy plan is a plausible I/O generator. Confirm actual rows read and current plan before any index intervention. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect indexes and usage for the affected database

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 11 — INSPECT INDEXES AND USAGE FOR THE AFFECTED DATABASE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (35) OBJECT_SCHEMA_NAME(i.object_id) AS SchemaName,
       OBJECT_NAME(i.object_id) AS TableName, i.name AS IndexName,
       COALESCE(us.user_seeks,0) AS Seeks, COALESCE(us.user_scans,0) AS Scans
FROM sys.indexes i LEFT JOIN sys.dm_db_index_usage_stats us
 ON us.database_id=DB_ID() AND us.object_id=i.object_id AND us.index_id=i.index_id
WHERE i.object_id > 100 AND i.index_id > 0 ORDER BY Scans DESC;
```

**Interpretation:** Usage stats reset and do not measure scan cost; investigate a specific plan rather than deleting or creating indexes from these counts. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Separate CPU from data I/O resource ceilings

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 082 / SCRIPT 12 — SEPARATE CPU FROM DATA I/O RESOURCE CEILINGS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT MAX(avg_cpu_percent) AS MaxCPU,MAX(avg_data_io_percent) AS MaxDataIO,
       MAX(avg_log_write_percent) AS MaxLogWrite
FROM sys.dm_db_resource_stats WHERE end_time>DATEADD(minute,-30,SYSUTCDATETIME());
```

**Interpretation:** If data IO alone reaches its ceiling, prioritize I/O-generating statements and service-tier data-read limits. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether read-volume evidence and service data i/o cap looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| A predicate or join lost SARGability | Compare index seek predicates, actual rows read, reads per execution and parameter types before creating indexes. | An unreviewed production change based on one symptom || A reporting job raises background I/O | Align query executions and data IO percent with job or ETL start times; inspect data changes. | An unreviewed production change based on one symptom || The service tier caps otherwise necessary reads | Stage an approved tier comparison with the same request mix, and measure data IO percent, p95 and cost. | An unreviewed production change based on one symptom || The storage engine is suffering a different wait | Pair `sys.dm_db_wait_stats` deltas with live requests and the real execution plan; do not use one counter as a diagnosis. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — A predicate or join lost SARGability.** Compare index seek predicates, actual rows read, reads per execution and parameter types before creating indexes. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — A reporting job raises background I/O.** Align query executions and data IO percent with job or ETL start times; inspect data changes. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — The service tier caps otherwise necessary reads.** Stage an approved tier comparison with the same request mix, and measure data IO percent, p95 and cost. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — The storage engine is suffering a different wait.** Pair `sys.dm_db_wait_stats` deltas with live requests and the real execution plan; do not use one counter as a diagnosis. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare search p95 with avg data io percent. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: A non-SARGable product predicate is a plausible read amplifier, but a genuine broad report could also justify many pages. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Defer nonessential scans or report refreshes while preserving checkout query priority.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Use selective predicates, projection, appropriate indexing, or an approved tier architecture.

Reduce the underlying reads with SARGable predicates, selective projection, correct indexes and reporting boundaries. If data access is already efficient, plan tier or architecture scaling. Preserve write load checks: a new covering index may improve search and hurt product imports.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **logical reads per search and data io percent** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Search p95 | 420 ms | 18.4 s | 560 ms | Application + DBA/Cloud team |
| Avg data IO percent | 31% | 100% | 44% | Application + DBA/Cloud team |
| Reads per search | 3,600 | 480,000 | 5,100 | Application + DBA/Cloud team |
| CPU percent | 37% | 43% | 39% | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Treat repeated data IO percent above 85% coupled with read-latency or timeout growth as a candidate alert; differentiate General Purpose from Hyperscale. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

Create a test table with enough rows to make plan choice visible; compare a typed, SARGable range predicate with a non-SARGable expression. Use `SET STATISTICS IO` only in the disposable test session; compare logical reads, Query Store runtime and the service-tier Data IO percent during repeated controlled requests.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | The database reports 100% data I/O utilization and reports stall while CPU remains moderate. |
| First check | Read-volume evidence and service data I/O cap |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Defer nonessential scans or report refreshes while preserving checkout query priority. |
| Lasting fix to test | Use selective predicates, projection, appropriate indexing, or an approved tier architecture. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 083 — Azure SQL Log Write Percent Stays Saturated {#case-083}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** Transactional inserts and updates run slowly while average log write percent stays near its tier ceiling.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

The payment ingestion service is healthy until a batch importer starts inserting audit events one row per transaction. The database reports log write percent near 100 while CPU and data IO are well below their ceilings. Application developers suggest disabling transaction logging for a few minutes. The DBA rejects that shortcut: transaction durability is a business requirement. Instead, they examine transaction count, log bytes per business event, commit frequency, expensive indexes and background bulk work, while checking for `WRITELOG` or other log-related waits.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Payment API p95 | 190 ms | 3.5 s | 280 ms |
| Avg log write percent | 29% | 99% | 48% |
| Durable commits/sec | 220 | 1,900 | 340 |
| Payment events/minute | 6,100 | 5,900 | 6,080 |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

`avg_log_write_percent` measures the log-write rate against the service-tier limit. It does not mean that 99% of the log file is occupied: `sys.dm_db_log_space_usage` reports log *space* instead. Frequent commits, large modifications, index maintenance, and bulk changes can drive log write throughput. `WRITELOG` may rise when transactions wait for their log flush; a percent ceiling and a wait name need timing correlation. Recovery and durability rules still apply on managed services.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** There are two different 'log is full' conversations: one about occupied transaction-log *space*, and one about log-write *throughput*. Azure SQL's `avg_log_write_percent` answers the second. Showing someone a 12% log-space figure does not contradict 99% log-write throughput. One is capacity occupied at a moment; the other is the workload rate compared with an allowed rate. Label units on every chart.

**Field note 2.** Microtransactions often turn log storage into a commit-latency bottleneck. Batching can amortize coordination and network overhead, but large batches can also hold locks longer, increase rollback cost and produce larger bursts. A principled test uses several batch sizes and compares events successfully committed per minute and p95 latency, not merely the fastest bulk INSERT in SSMS.

**Field note 3.** Index count can be a hidden contributor. Every update to indexed columns may generate multiple log records for nonclustered index maintenance. Removing an index requires evidence from read workload and maintenance, plus an approved rollback path. The customer may value a 10 ms payment update over a rarely used report, but the decision belongs to the workload owner and should be explicit.

**Field note 4.** Synchronous application commits have strict correctness rules. Never replace fully durable transactions with a setting that silently weakens durability merely to make a percent graph green. Ensure retries are idempotent: if a client times out after commit, repeating the same payment insert can duplicate work unless the application has a durable idempotency key and appropriate constraints.

**Field note 5.** The closure report needs commits, log-write percent, WRITELOG timing, lock waits, errors, duplicate detection and downstream processing. Compare equivalent actual business volume. If the log cap no longer appears simply because the importer ran half as many events, the intervention has shifted the problem rather than resolved it.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Rate limit versus occupied log space. **Primary current hypothesis:** One-row commits are plausible, yet a bulk import or indexes can produce an identical rate ceiling. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Inspect log occupied space, not throughput

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 10 — INSPECT LOG OCCUPIED SPACE, NOT THROUGHPUT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT total_log_size_in_bytes/1048576.0 AS TotalLogMB,
       used_log_space_in_bytes/1048576.0 AS UsedLogMB,
       used_log_space_in_percent AS UsedLogPercent
FROM sys.dm_db_log_space_usage;
```

**Interpretation:** This reports log file capacity utilization; do not mistake it for avg_log_write_percent rate. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Identify high-write Query Store plans

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 11 — IDENTIFY HIGH-WRITE QUERY STORE PLANS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) p.query_id,p.plan_id, SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_logical_io_writes*rs.count_executions)/
           NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS LogicalWritesPerRun
FROM sys.query_store_plan p JOIN sys.query_store_runtime_stats rs ON p.plan_id=rs.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY LogicalWritesPerRun DESC;
```

**Interpretation:** Logical writes are a candidate workload signal, not transaction-log bytes flushed. Confirm committed work rate and log write percent before attribution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Compare database log rate with worker and CPU pressure

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 083 / SCRIPT 12 — COMPARE DATABASE LOG RATE WITH WORKER AND CPU PRESSURE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) end_time,avg_log_write_percent,avg_cpu_percent,
       avg_data_io_percent,max_worker_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

**Interpretation:** Prove log write ceiling aligns with incident and throughput drop, rather than assuming every WRITELOG wait is the bottleneck. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether rate limit versus occupied log space looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| Application commit frequency exploded | Compare transactions per minute and business events per minute; look for one-row-per-commit regressions. | An unreviewed production change based on one symptom || The importer logs too many index changes | Review index count, row width and write patterns; quantify tradeoffs before removing indexes. | An unreviewed production change based on one symptom || A legitimate batch reaches the tier limit | Measure log write utilization versus batch throughput; assess scheduling, chunking and a larger tier. | An unreviewed production change based on one symptom || Transaction log space is mistaken for throughput | Run the separate space-usage DMV and note that one percent is capacity and the other is rate. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — Application commit frequency exploded.** Compare transactions per minute and business events per minute; look for one-row-per-commit regressions. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — The importer logs too many index changes.** Review index count, row width and write patterns; quantify tradeoffs before removing indexes. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — A legitimate batch reaches the tier limit.** Measure log write utilization versus batch throughput; assess scheduling, chunking and a larger tier. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — Transaction log space is mistaken for throughput.** Run the separate space-usage DMV and note that one percent is capacity and the other is rate. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare payment api p95 with avg log write percent. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: One-row commits are plausible, yet a bulk import or indexes can produce an identical rate ceiling. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Reschedule noncritical import portions and apply bounded admission control; preserve transactional semantics.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Batch only where correct and tune write amplification; validate idempotent retries.

Batch logically related work in bounded transactions where semantics permit; use prepared statements, avoid redundant updates, schedule major maintenance outside peak windows and evaluate compute/service-tier capacity. Never disable durability or shrink a log merely to quiet a log-write-rate alert.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **business events/sec, commits/sec and log write percent** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Payment API p95 | 190 ms | 3.5 s | 280 ms | Application + DBA/Cloud team |
| Avg log write percent | 29% | 99% | 48% | Application + DBA/Cloud team |
| Durable commits/sec | 220 | 1,900 | 340 | Application + DBA/Cloud team |
| Payment events/minute | 6,100 | 5,900 | 6,080 | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Alert on a sustained log write percent of 85–95% with rising commit latency or transaction errors; log-space percentage is tracked separately. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

In a test Azure SQL Database, compare 500 tiny one-row commits with carefully sized batches. Use safe synthetic test rows, measure completed durable operations, end-to-end p95, log write percent, error rate and rollback cost. Do not assume larger transactions always win.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | Transactional inserts and updates run slowly while average log write percent stays near its tier ceiling. |
| First check | Rate limit versus occupied log space |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Reschedule noncritical import portions and apply bounded admission control; preserve transactional semantics. |
| Lasting fix to test | Batch only where correct and tune write amplification; validate idempotent retries. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 084 — DTU or vCore Sizing Does Not Match Workload {#case-084}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** A database repeatedly saturates one resource while the chosen purchasing model or compute size remains poorly aligned with its workload.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

Finance sees a high Azure SQL invoice and asks the DBA to cut the database tier in half. The customer portal is calm most afternoons but handles sharp payroll and month-end bursts. CPU never exceeds 55%, yet data IO percent hits 100% and p95 balloons during the batch window. A cost-only sizing recommendation would break the SLA. The architect refuses to equate DTUs with vCores directly and builds a resource envelope from CPU, data IO, log writes, workers, memory, peak timing and resilience requirements.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Month-end job p95 | 2.4 s | 17 s | 3.1 s |
| Peak CPU percent | 42% | 55% | 58% |
| Peak data IO percent | 45% | 100% | 65% |
| Monthly cost index | 100 | 100 | 112 |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

DTU bundles compute, memory and I/O capacity; vCore purchasing exposes clearer compute sizing and service-tier choices. Neither lets a DBA infer price-performance from CPU alone. GP, Business Critical and Hyperscale have different architectural characteristics; choosing the smallest tier that passes a normal Tuesday may fail the month-end load. For serverless, minimum/maximum vCores and pause behavior matter. Record changing SKU values because scaling can invalidate naive historical comparisons.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** Sizing from average CPU is a classic cloud mistake. Some databases idle most of the day and have a non-negotiable fifteen-minute peak; others serve a steady interactive workload where a smaller tier could work. The same 35% daily CPU average can hide very different risks. Create a weekday, weekend, month-end and failover-specific resource envelope, and explain the operational cost of missing its p95 or RTO.

**Field note 2.** DTU and vCore are purchasing models, not simple units with a fixed conversion formula. A legacy DTU database may be constrained by data IO even at low CPU. A vCore database may be constrained by log rate or workers. A tier comparison that measures only query duration in an empty staging database is not representative. Replay workload mix and concurrency at the critical business interval.

**Field note 3.** Cloud spend matters, but the right objective is cost per successful transaction under an SLO. Include compute, storage, backup retention where relevant, network effects and operational complexity, using current billing data rather than textbook rates. A service-level reduction that saves a small amount while generating timeouts can be a net loss. Conversely, a targeted query correction may let you safely downsize without sacrificing performance.

**Field note 4.** Scale events complicate before/after percentages because both the denominator and possible background behavior change. Store exact service-objective intervals with performance telemetry. A decrease in resource percentage immediately after scaling is expected even if the SQL call still performs the same number of logical reads. Demand comparable measured work, not an attractive dashboard color.

**Field note 5.** Use an explicit rollback clock. If a trial tier produces high error rates or p99 regressions, the operator needs authority and tested steps to revert. In the report, show performance by parameter class, normal and peak concurrency, 14-day trend and pricing scenario, then state which risks are accepted. This turns a capacity guess into an engineering decision.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Capacity envelope across all resource dimensions. **Primary current hypothesis:** Month-end data IO ceiling could coexist with an oversized CPU tier; there is no single all-purpose size. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Summarize recent multidimensional utilization

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 10 — SUMMARIZE RECENT MULTIDIMENSIONAL UTILIZATION */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT MAX(avg_cpu_percent) AS PeakCPU,MAX(avg_data_io_percent) AS PeakDataIO,
       MAX(avg_log_write_percent) AS PeakLogWrite,MAX(max_worker_percent) AS PeakWorkers,
       AVG(avg_cpu_percent) AS AvgCPU
FROM sys.dm_db_resource_stats;
```

**Interpretation:** Single averages conceal peak load and limits on the other resource dimensions. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect current database storage footprint

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 11 — INSPECT CURRENT DATABASE STORAGE FOOTPRINT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SUM(CAST(size AS bigint))*8.0/1024 AS AllocatedFileMB
FROM sys.database_files WHERE type_desc=N'ROWS';
```

**Interpretation:** Storage size and provisioned compute are separate cost/capacity dimensions; not every tier allows the same maximum storage. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Inspect peak slot frequency across the short window

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 084 / SCRIPT 12 — INSPECT PEAK SLOT FREQUENCY ACROSS THE SHORT WINDOW */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT COUNT(*) AS Samples,
       SUM(CASE WHEN avg_cpu_percent >= 85 THEN 1 ELSE 0 END) AS CpuHighSlots,
       SUM(CASE WHEN avg_data_io_percent >= 85 THEN 1 ELSE 0 END) AS DataIOHighSlots,
       SUM(CASE WHEN avg_log_write_percent >= 85 THEN 1 ELSE 0 END) AS LogHighSlots
FROM sys.dm_db_resource_stats;
```

**Interpretation:** Slot counts help identify sustained ceilings. Use master history to capture month-end and night/weekend peaks. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether capacity envelope across all resource dimensions looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| The tier is oversized for the real peak | Use 14-day master history and seasonality evidence; confirm peak periods not present in short DMV retention. | An unreviewed production change based on one symptom || The current tier is I/O-bound rather than CPU-bound | Plot resource maxima during matching windows and examine Query Store per-query read behavior. | An unreviewed production change based on one symptom || A service model mismatch creates avoidable spend | Stage a vCore/DTU or tier trial using realistic concurrency and failure scenarios, with commercial cost data. | An unreviewed production change based on one symptom || An inefficient workload inflates required capacity | Tune query shape and batching first; compare cost only after performance is stabilized. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — The tier is oversized for the real peak.** Use 14-day master history and seasonality evidence; confirm peak periods not present in short DMV retention. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — The current tier is I/O-bound rather than CPU-bound.** Plot resource maxima during matching windows and examine Query Store per-query read behavior. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — A service model mismatch creates avoidable spend.** Stage a vCore/DTU or tier trial using realistic concurrency and failure scenarios, with commercial cost data. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — An inefficient workload inflates required capacity.** Tune query shape and batching first; compare cost only after performance is stabilized. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare month-end job p95 with peak cpu percent. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: Month-end data IO ceiling could coexist with an oversized CPU tier; there is no single all-purpose size. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Temporarily increase approved capacity if the current peak threatens the SLA and budget allows.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Choose a model and tier based on repeatable peak/load testing, not an average percent.

Agree on workload SLOs, peak headroom and cost guardrails; run a tier-selection experiment rather than guessing. Prefer a configuration that survives peak periods and failovers, and document the scaling rollback path. Treat subscription price changes as an approval item, not a SQL-only optimization.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **slo pass rate and total cost per business transaction** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Month-end job p95 | 2.4 s | 17 s | 3.1 s | Application + DBA/Cloud team |
| Peak CPU percent | 42% | 55% | 58% | Application + DBA/Cloud team |
| Peak data IO percent | 45% | 100% | 65% | Application + DBA/Cloud team |
| Monthly cost index | 100 | 100 | 112 | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Resource-percent alerts should be tied to SLO breaches; include 14-day capacity trend and a scheduled month-end forecast. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

Replay anonymized peak request mix in a nonproduction database at two candidate service objectives. Capture resource-percent history, p95/p99, workers, retries and price per representative business transaction. Explain why average utilization alone is a weak purchase criterion.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | A database repeatedly saturates one resource while the chosen purchasing model or compute size remains poorly aligned with its workload. |
| First check | Capacity envelope across all resource dimensions |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Temporarily increase approved capacity if the current peak threatens the SLA and budget allows. |
| Lasting fix to test | Choose a model and tier based on repeatable peak/load testing, not an average percent. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 085 — Azure SQL Serverless Resume Adds Connection Delay {#case-085}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** The first application request after inactivity receives a transient connection failure or long delay while later calls are fast.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

An internal HR app is used a few times each morning. The first employee opens it at 08:30 and sees an unavailable-database error. A retry thirty seconds later succeeds, and the next hundred clicks are fast. The team proposes an index rebuild. The DBA checks the service objective and finds a General Purpose serverless database configured to auto-pause during quiet periods. The first login resumes the database; the client lacks suitable transient-fault retry logic. The root cause is lifecycle behavior and application resilience, not an index.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| First login after idle | <1 s | 38 s / transient error | <2 s with approved policy |
| Warm SQL command | 90 ms | 94 ms | 90 ms |
| Error 40613 count/day | 0 | 7 | 0 after retries |
| Idle compute bill index | 100 | 62 | 62 |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

Serverless auto-pause is not a universal Azure SQL feature. General Purpose serverless supports it, and Hyperscale support may have preview restrictions and evolving behavior. A paused database cannot answer a T-SQL diagnostic query: the connection itself resumes it. Evidence therefore comes from Azure metrics/activity, service settings, application connection traces and controlled first-connection timing. Error 40613 can be expected during resume; clients should use bounded, jittered transient retry logic without blindly replaying non-idempotent writes.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** The defining observation is that the first connection experiences the delay, not every query. Put a stopwatch around connection establishment, successful login and the first SQL command separately. A SQL query executed after the database resumes cannot measure the preceding pause because SQL was not running then. Application traces and Azure state history are primary evidence, with SQL views providing context once connected.

**Field note 2.** Transient failures are part of cloud design, but retrying without bounds can amplify them. Use exponential backoff with jitter, a finite timeout budget and visibility into attempt count. Safe retry depends on where failure occurred. Retrying a failed login is different from blindly replaying a financial write whose commit result is ambiguous. Ensure write operations have durable deduplication semantics before automatic replay.

**Field note 3.** Auto-pause can save money for idle workloads but conflicts with instant first-user response times. The architecture review should ask how many first users are affected, how frequently the database pauses, whether sessions linger and prevent pauses, and whether the service objective allows the chosen behavior. Do not turn on keep-alive traffic and describe it as free: it deliberately consumes compute and changes the cost equation.

**Field note 4.** A cold cache is a distinct secondary effect. After resume, a large report might compile or read more pages on its first execution. Capture the warm and cold SQL command timing after successful connection, and compare it with the connection resume time. A long first command with no connection failure suggests a different branch than a first failed login followed by a healthy command.

**Field note 5.** In the production review, name the first-request SLO and the intended serverless policy. Record auto-pause delay, min/max vCores, connection retry budget and the customer-facing status message. Test a real idle-to-active cycle; re-running the query twice while the database is already warm does not validate the fix.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Connection resume versus SQL command time. **Primary current hypothesis:** Database auto-resume is plausible only if a supported serverless configuration actually paused. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Confirm post-connect SQL-side timestamp

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 10 — CONFIRM POST-CONNECT SQL-SIDE TIMESTAMP */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* This runs only AFTER a client has connected; it cannot inspect a paused database. */
SELECT SYSUTCDATETIME() AS SuccessfulSqlUTC, DB_NAME() AS DatabaseName,
       @@SPID AS SessionId, CAST(1 AS int) AS Probe;
```

**Interpretation:** The application must record its connection-start timestamp separately. Subtracting SQL clocks cannot reveal network, retry or resume delay. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect serverless database objective after resume

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 11 — INSPECT SERVERLESS DATABASE OBJECTIVE AFTER RESUME */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT edition,service_objective,elastic_pool_name
FROM sys.database_service_objectives WHERE database_id=DB_ID();
```

**Interpretation:** Use Azure control-plane settings to confirm serverless min/max vCores and auto-pause delay; this DMV does not expose the full pause history. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Inspect successful connection sessions

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 085 / SCRIPT 12 — INSPECT SUCCESSFUL CONNECTION SESSIONS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT login_name,program_name,host_name,login_time,
       status FROM sys.dm_exec_sessions
WHERE session_id=@@SPID;
```

**Interpretation:** Record a successfully established session. A failed first login is necessarily captured outside this successful SQL session. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether connection resume versus sql command time looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| The database was actually paused | Check configured auto-pause delay, Azure state timeline and first-connection timestamps; do not infer state from a slow query. | An unreviewed production change based on one symptom || Connection pooling or DNS caused the delay | Compare warm connection timings, client acquisition spans and TLS/authentication failures. | An unreviewed production change based on one symptom || A cold plan or buffer cache caused post-resume SQL delay | Measure SQL execution after successful connection; separate from connection establishment. | An unreviewed production change based on one symptom || The cost-saving policy conflicts with first-user SLO | Compare always-on provisioned compute or disabled pause against monthly cost and target p95. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — The database was actually paused.** Check configured auto-pause delay, Azure state timeline and first-connection timestamps; do not infer state from a slow query. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — Connection pooling or DNS caused the delay.** Compare warm connection timings, client acquisition spans and TLS/authentication failures. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — A cold plan or buffer cache caused post-resume SQL delay.** Measure SQL execution after successful connection; separate from connection establishment. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — The cost-saving policy conflicts with first-user SLO.** Compare always-on provisioned compute or disabled pause against monthly cost and target p95. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare first login after idle with warm sql command. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: Database auto-resume is plausible only if a supported serverless configuration actually paused. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Use finite client retries and a readiness response; avoid retry storms.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Choose pause policy and resilience behavior that satisfy first-user SLO and cost.

Implement bounded transient retries and user-facing readiness behavior. For stringent interactive SLOs, evaluate disabling auto-pause or moving to provisioned compute after a cost and SLA review. Avoid periodic synthetic keep-alive queries merely to hide the design trade-off unless they are an explicitly costed and supported choice.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **first successful connection time and transient error count** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| First login after idle | <1 s | 38 s / transient error | <2 s with approved policy | Application + DBA/Cloud team |
| Warm SQL command | 90 ms | 94 ms | 90 ms | Application + DBA/Cloud team |
| Error 40613 count/day | 0 | 7 | 0 after retries | Application + DBA/Cloud team |
| Idle compute bill index | 100 | 62 | 62 | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Track first-connection errors and time-to-readiness, not only average SQL duration; set an alert on failed resume sequences exceeding the application retry budget. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

Use a test General Purpose serverless database with a short approved idle period. Observe configured pause state in Azure, attempt one connection from a retry-aware test client, log any 40613, then compare the first successful SQL query with a warm query. Never create an accidental retry storm.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | The first application request after inactivity receives a transient connection failure or long delay while later calls are fast. |
| First check | Connection resume versus SQL command time |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Use finite client retries and a readiness response; avoid retry storms. |
| Lasting fix to test | Choose pause policy and resilience behavior that satisfy first-user SLO and cost. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 086 — One Elastic Pool Database Affects Other Databases {#case-086}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `DB` — Azure SQL Database only (managed PaaS); database and logical-server scopes differ  
**Observed symptom:** Several tenant databases slow simultaneously when one database consumes a disproportionate share of their elastic pool.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

At midday, tenant Blue starts an unplanned 40-million-row report. Tenant Green and tenant Gold complain even though their own query plans have not changed. Their database-level CPU percentages remain moderate, but the pool-level CPU and data IO charts reach their limits. The DBA explains that database resource usage and pool resource pressure are different denominators. The team needs a pool-wide view, individual database stats, a blast-radius assessment and options for isolating noisy workloads.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Pool CPU percent | 46% | 100% | 58% |
| Blue report p95 | 1.8 s | 35 s | 2.9 s |
| Green checkout p95 | 210 ms | 2.5 s | 260 ms |
| Green local CPU percent | 39% | 46% | 40% |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

An Azure SQL Database elastic pool shares purchased resources among its member databases while allowing configured per-database minima and maxima. Pool-wide metrics come from `sys.dm_elastic_pool_resource_stats` or Azure Monitor; `sys.dm_db_resource_stats` describes the current database relative to its own limits. Pool saturation can arise from one noisy neighbor, synchronized maintenance across tenants or a pool too small for correlated peaks. Compare the same UTC intervals before attributing blame.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** A pool is a shared capacity envelope, not a guarantee that every tenant has an isolated processor or I/O subsystem. A tenant may be inside its own configured maximum while the pool as a whole is out of headroom. Conversely, a tenant may hit its per-database cap even when the pool has spare capacity. Those are different interventions. Always graph the pool and tenant percentages with their respective denominators labeled.

**Field note 2.** The accusation of a noisy neighbor can be politically sensitive, even when all tenants belong to the same company. Avoid naming a tenant solely because it had the most active sessions. Show aligned time series of resource consumption, query calls, job schedules and SLO impact. One synchronized nightly report in every tenant can look like a single culprit if data is incomplete.

**Field note 3.** Fairness can be pursued through scheduling, per-database maximum configuration, workload throttling and pool placement. Each changes performance and cost. A lower tenant cap may preserve checkout SLA for other tenants but make that tenant's legitimate reports unacceptable. A separate pool offers stronger isolation but adds cost and operational monitoring. Document the tradeoff and business priority.

**Field note 4.** Pool scaling can relieve a crisis, but it may hide a pathological application query. Capture Query Store baselines inside the offending database, and compare it with a control tenant that still uses the old deployment. If the query performs vastly more logical reads after the release, isolate that regression before treating the pool as universally undersized.

**Field note 5.** A successful fix should preserve outcomes across *all* tenant classes. Report worst affected tenant p95, errors, pool CPU/data IO/log peaks, per-database headroom and total cost. Verify the pool during simultaneous jobs, not just a quiet five-minute window.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Pool denominator versus per-database denominator. **Primary current hypothesis:** Tenant Blue may be noisy, but simultaneous tenant jobs could explain the same pool graph. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `DB`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[DB]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record engine and database context

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 01 — RECORD ENGINE AND DATABASE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('EngineEdition') AS EngineEdition,
       SERVERPROPERTY('ProductVersion') AS ProductVersion;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation:** Confirm you are connected to the intended Azure SQL Database, not the logical server master. EngineEdition alone does not identify a purchasing model. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Read database service objective and elastic-pool placement

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 02 — READ DATABASE SERVICE OBJECTIVE AND ELASTIC-POOL PLACEMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT database_id, edition, service_objective, elastic_pool_name
FROM sys.database_service_objectives WHERE database_id = DB_ID();
```

**Interpretation:** Record the service objective, pool membership, and any recent scale operation; resource percentages are relative to this capacity. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Sample 15-second database resource history

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 03 — SAMPLE 15-SECOND DATABASE RESOURCE HISTORY */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (40) end_time, avg_cpu_percent,
       avg_data_io_percent, avg_log_write_percent,
       max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Each record summarizes a short period and the view retains roughly the most recent hour. Do not call these percentages operating-system CPU or disk latency. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read longer resource history from virtual master

**Scope:** `DB`; Virtual master database. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 04 — READ LONGER RESOURCE HISTORY FROM VIRTUAL MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO THE LOGICAL SERVER'S master DATABASE FIRST. */
DECLARE @TargetDatabase sysname = N'REPLACE_WITH_DATABASE_NAME';
SELECT TOP (80) start_time, end_time, database_name, sku,
       avg_cpu_percent, avg_data_io_percent, avg_log_write_percent
FROM sys.resource_stats
WHERE database_name = @TargetDatabase
ORDER BY end_time DESC;
```

**Interpretation:** This is a separate database connection to virtual master. Longer history may be aggregated and delayed; note any SKU changes across the interval. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect database-scoped cumulative waits

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 05 — INSPECT DATABASE-SCOPED CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_db_wait_stats
WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals are cumulative, not live rates. Compare two observations or use request waits during the incident. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect current database requests

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 06 — INSPECT CURRENT DATABASE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id, status, command, wait_type,
       wait_time, blocking_session_id, cpu_time,
       total_elapsed_time, logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE database_id = DB_ID() AND session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Compare CPU time to elapsed time and identify blocked or queued work; absence of rows does not prove a prior incident never occurred. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Find expensive Query Store statements

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 07 — FIND EXPENSIVE QUERY STORE STATEMENTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Run in the affected USER DATABASE; Query Store must be enabled. */
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs,
       CAST(SUM(rs.avg_duration * rs.count_executions) /
           NULLIF(SUM(rs.count_executions), 0) / 1000.0 AS decimal(18,1)) AS WeightedDurationMs
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY q.query_id, p.plan_id
ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Query Store times are microseconds, so this example converts to milliseconds. Group intervals correctly rather than assuming each runtime row is one execution. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Review Query Store operating state

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 08 — REVIEW QUERY STORE OPERATING STATE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT desired_state_desc, actual_state_desc, readonly_reason,
       current_storage_size_mb, max_storage_size_mb, query_capture_mode_desc
FROM sys.database_query_store_options;
```

**Interpretation:** Capture policy and read-only state can hide or exclude statements. A zero-row query in Query Store does not clear the application. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Inspect Query Store wait-category totals

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 09 — INSPECT QUERY STORE WAIT-CATEGORY TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) ws.plan_id, ws.wait_category_desc,
       SUM(ws.total_query_wait_time_ms) AS TotalWaitMs
FROM sys.query_store_wait_stats AS ws
GROUP BY ws.plan_id, ws.wait_category_desc
ORDER BY TotalWaitMs DESC;
```

**Interpretation:** Query Store wait information is per query plan and interval; it does not directly equal a server-wide wait snapshot. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Read pool-wide recent utilization from user database

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 10 — READ POOL-WIDE RECENT UTILIZATION FROM USER DATABASE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* Only works while current database is a member of an elastic pool. */
SELECT TOP (40) end_time,avg_cpu_percent,avg_data_io_percent,
       avg_log_write_percent,max_worker_percent,max_session_percent
FROM sys.dm_elastic_pool_resource_stats ORDER BY end_time DESC;
```

**Interpretation:** These percentages have the pool as denominator; compare them with per-database stats across the same UTC window. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect pool membership

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 11 — INSPECT POOL MEMBERSHIP */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME() AS CurrentDatabase,elastic_pool_name,
       service_objective FROM sys.database_service_objectives
WHERE database_id=DB_ID();
```

**Interpretation:** A non-pooled database cannot use the pool DMV as evidence. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Inspect the current database versus the pool ceiling

**Scope:** `DB`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 086 / SCRIPT 12 — INSPECT THE CURRENT DATABASE VERSUS THE POOL CEILING */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) end_time,avg_cpu_percent,avg_data_io_percent,
       max_worker_percent FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation:** Database and pool percentages can differ; request per-database resource traces for each suspected noisy tenant. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether pool denominator versus per-database denominator looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| One database drives the pool ceiling | Compare pool utilization with per-database resource curves and client traces; do not name a culprit from anecdotes. | An unreviewed production change based on one symptom || All tenants run the same scheduled job together | Inspect orchestration timing and simultaneous QStore regressions across representative databases. | An unreviewed production change based on one symptom || Per-database cap—not pool cap—is restrictive | Review pool per-database max configurations alongside pool-wide headroom. | An unreviewed production change based on one symptom || The pool needs an isolation or cost redesign | Stage changes to pool size, per-db constraints, scheduling and placement; measure cross-tenant impact. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — One database drives the pool ceiling.** Compare pool utilization with per-database resource curves and client traces; do not name a culprit from anecdotes. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — All tenants run the same scheduled job together.** Inspect orchestration timing and simultaneous QStore regressions across representative databases. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — Per-database cap—not pool cap—is restrictive.** Review pool per-database max configurations alongside pool-wide headroom. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — The pool needs an isolation or cost redesign.** Stage changes to pool size, per-db constraints, scheduling and placement; measure cross-tenant impact. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare pool cpu percent with blue report p95. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: Tenant Blue may be noisy, but simultaneous tenant jobs could explain the same pool graph. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Throttle the confirmed high-impact report and protect essential tenant service.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Introduce workload fairness, scheduling, pool size or placement changes after tests.

Throttle or schedule the confirmed noisy workload, fix high-read statements, enforce tenant fairness where service controls allow, and evaluate moving critical tenants to a separate pool or single database. Scaling the entire pool can be a reasonable temporary mitigation but does not fix unbounded tenant behavior.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **pool saturation and worst tenant p95** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Pool CPU percent | 46% | 100% | 58% | Application + DBA/Cloud team |
| Blue report p95 | 1.8 s | 35 s | 2.9 s | Application + DBA/Cloud team |
| Green checkout p95 | 210 ms | 2.5 s | 260 ms | Application + DBA/Cloud team |
| Green local CPU percent | 39% | 46% | 40% | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Alert when pool saturation persists and multiple tenants show SLO degradation; maintain separate per-database and pool-level dashboards. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

In a disposable elastic pool with three small test databases, generate bounded read load from one database and record its database resource stats alongside the pool DMV and the other tenants’ p95. Try staggering load instead of immediately increasing pool capacity.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | Several tenant databases slow simultaneously when one database consumes a disproportionate share of their elastic pool. |
| First check | Pool denominator versus per-database denominator |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Throttle the confirmed high-impact report and protect essential tenant service. |
| Lasting fix to test | Introduce workload fairness, scheduling, pool size or placement changes after tests. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 087 — Managed Instance General Purpose Storage Is Latency Bound {#case-087}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `MI` — Azure SQL Managed Instance only; management rights and telemetry differ from Azure SQL Database  
**Observed symptom:** On Azure SQL Managed Instance General Purpose, queries accumulate physical-read waits while compute remains healthy.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

An ERP reporting query becomes six times slower following a data-growth surge. The managed instance is in General Purpose. CPU sits around 45% and sessions accumulate PAGEIOLATCH waits. Operations wants to add RAM; Finance argues for a cheaper disk. The DBA measures per-file virtual I/O latency, total reads per execution, active queries and MI service-tier limits. They discover the report has become a large random-read workload on GP storage. The team evaluates both query redesign and an approved storage/tier change instead of assuming the only fix is bigger hardware.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Report p95 | 2.8 s | 18.0 s | 3.2 s |
| Physical read latency | 9 ms | 41 ms | 12 ms |
| Report logical reads | 48,000 | 410,000 | 62,000 |
| MI CPU percent | 40% | 47% | 45% |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

Managed Instance General Purpose uses a different storage architecture from Business Critical, and Next-gen General Purpose can have different I/O capabilities from legacy GP. Tenant DBAs do not manage the underlying Azure disk caching or VM shape the way they do on a SQL Server VM. `sys.dm_io_virtual_file_stats` returns cumulative I/O timing; sample deltas or compare known periods rather than treating a lifetime average as today’s latency. `sys.server_resource_stats` in MI reports recent and historical instance resource consumption but is not the Azure SQL Database DMV.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** General Purpose Managed Instance separates compute and storage differently from Business Critical, but not all General Purpose generations have identical limits or behavior. Version and tier details matter. The phrase 'remote storage is slow' is too broad to be a root cause; measure per-file latency during the actual incident and quantify how many pages the affected plan needs. Poor SQL and a real tier cap can coexist.

**Field note 2.** A common trap is reading lifetime averages from `sys.dm_io_virtual_file_stats` and calling them current performance. Capture two samples of read counts and read-stall milliseconds at a documented interval. Divide delta stall by delta reads only when there were reads, and compare with the matching workload. A 40 ms historical figure after two weeks says little about what happened at 09:45 UTC today.

**Field note 3.** I/O pressure can be a downstream symptom of cardinality mistakes. A plan that expected 500 orders but fetched 5 million can produce high PAGEIOLATCH waits on an otherwise healthy storage path. Investigate the plan’s actual rows read, statistics, join strategy and logical-read distribution before asking infrastructure to migrate the instance to a more expensive tier.

**Field note 4.** Managed Instance does not give a tenant the Azure VM host-caching controls described in VM storage advice. Avoid recommending manual disk striping or moving data files onto a hand-picked managed disk. The supported levers include query and indexing work, tier/hardware-generation selection, and application/reporting scheduling. Coordinate changes with availability, maintenance and storage-size limits.

**Field note 5.** The lasting test measures latency, physical reads, logical reads, p95, CPU, transaction throughput and the chosen tier’s cost. Test workload mix including writes; some tier transitions alter architecture and cost significantly. Keep a documented rollback decision even when the change sounds like a simple scale operation.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** MI file I/O latency versus unnecessary reads. **Primary current hypothesis:** General Purpose storage latency and query read inflation can both contribute to elapsed time. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `MI`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[MI]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Capture Managed Instance environment

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 01 — CAPTURE MANAGED INSTANCE ENVIRONMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, @@SERVERNAME AS ServerName,
       DB_NAME() AS CurrentDatabase, SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
```

**Interpretation:** Confirm the intended Managed Instance, database, vCore configuration and service tier before comparing workloads. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Inspect historical MI resource utilization from master

**Scope:** `MI`; Managed Instance master. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 02 — INSPECT HISTORICAL MI RESOURCE UTILIZATION FROM MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO master ON THIS MANAGED INSTANCE. */
SELECT TOP (60) start_time, end_time, sku, virtual_core_count,
       avg_cpu_percent, io_request, io_bytes_read, io_bytes_written
FROM sys.server_resource_stats ORDER BY end_time DESC;
```

**Interpretation:** MI-specific telemetry; this is not Azure SQL Database sys.dm_db_resource_stats. Rows are historical and may arrive with delay. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Inspect instance active requests

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 03 — INSPECT INSTANCE ACTIVE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (35) session_id, database_id, status, command,
       wait_type, wait_time, blocking_session_id,
       cpu_time, total_elapsed_time, reads, writes, logical_reads
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Look at current waits and request counts rather than concluding that average instance CPU alone explains the event. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read instance cumulative wait patterns

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 04 — READ INSTANCE CUMULATIVE WAIT PATTERNS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_os_wait_stats WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals span SQL Server uptime; sample deltas under comparable workload before drawing conclusions. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect per-file I/O totals for current database

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 05 — INSPECT PER-FILE I/O TOTALS FOR CURRENT DATABASE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(v.database_id) AS DatabaseName, f.name AS LogicalFile,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_read_ms * 1.0 / NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL) AS v
JOIN sys.database_files AS f ON f.file_id=v.file_id;
```

**Interpretation:** Lifetime file averages are not incident interval latency. Delta snapshots are needed for a trustworthy current estimate. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect database file layout

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 06 — INSPECT DATABASE FILE LAYOUT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size / 128.0 AS decimal(18,1)) AS SizeMB,
       growth, is_percent_growth
FROM sys.database_files;
```

**Interpretation:** On Managed Instance the physical path is service-managed; this query is for file identities and sizing, not a disk-migration instruction. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Identify Query Store CPU-intensive plans

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 07 — IDENTIFY QUERY STORE CPU-INTENSIVE PLANS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) p.query_id, p.plan_id, SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions),0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Run in the affected user database. Query Store state, retention and capture policy determine the available history. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Inspect active user sessions

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 08 — INSPECT ACTIVE USER SESSIONS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT status, is_user_process, COUNT(*) AS SessionCount
FROM sys.dm_exec_sessions GROUP BY status,is_user_process
ORDER BY SessionCount DESC;
```

**Interpretation:** A sleeping session is not necessarily consuming a worker. Capture connection-pool context and recent login growth. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Measure scheduler worker and queue pressure

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 09 — MEASURE SCHEDULER WORKER AND QUEUE PRESSURE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT scheduler_id, status, current_tasks_count,
       runnable_tasks_count, work_queue_count,
       current_workers_count, active_workers_count
FROM sys.dm_os_schedulers WHERE status = N'VISIBLE ONLINE'
ORDER BY (runnable_tasks_count + work_queue_count) DESC;
```

**Interpretation:** Queueing requires interpretation alongside request concurrency, CPU, waits and the exact Managed Instance tier. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Compute currently accumulated file read averages

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 10 — COMPUTE CURRENTLY ACCUMULATED FILE READ AVERAGES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT f.name, v.num_of_reads,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs,
       CAST(v.num_of_bytes_read/1048576.0 AS decimal(18,1)) AS BytesReadMB
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id;
```

**Interpretation:** Lifetime average is a clue, not a current latency number. Two samples of count and stall are required. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect active page read waits

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 11 — INSPECT ACTIVE PAGE READ WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT session_id,wait_type,wait_time,reads,logical_reads,total_elapsed_time
FROM sys.dm_exec_requests WHERE wait_type LIKE N'PAGEIOLATCH%'
ORDER BY wait_time DESC;
```

**Interpretation:** PAGEIOLATCH indicates physical page access waiting; investigate query read volume and resource/storage signals together. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Inspect historical MI read bytes by tier

**Scope:** `MI`; Managed Instance master. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 087 / SCRIPT 12 — INSPECT HISTORICAL MI READ BYTES BY TIER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO master ON MANAGED INSTANCE FIRST. */
SELECT TOP (30) end_time,sku,virtual_core_count,
       io_request,io_bytes_read,io_bytes_written
FROM sys.server_resource_stats ORDER BY end_time DESC;
```

**Interpretation:** Interpret historical IO in the context of the deployed MI service tier; do not infer a data-disk SKU under tenant control. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether mi file i/o latency versus unnecessary reads looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| Poor plans generate unnecessary physical reads | Compare logical reads, Query Store plan differences, effective predicates and data-growth distribution. | An unreviewed production change based on one symptom || The service-tier storage path is constrained | Pair per-file I/O delta latency with MI resource history and Azure Monitor during matching intervals. | An unreviewed production change based on one symptom || Read-intensive reports interfere with OLTP | Assess timing and workload isolation, then offload or schedule reporting where supported. | An unreviewed production change based on one symptom || A tier or hardware generation change is justified | Benchmark tested GP/Next-gen GP/BC alternatives for availability, cost and write durability constraints. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — Poor plans generate unnecessary physical reads.** Compare logical reads, Query Store plan differences, effective predicates and data-growth distribution. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — The service-tier storage path is constrained.** Pair per-file I/O delta latency with MI resource history and Azure Monitor during matching intervals. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — Read-intensive reports interfere with OLTP.** Assess timing and workload isolation, then offload or schedule reporting where supported. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — A tier or hardware generation change is justified.** Benchmark tested GP/Next-gen GP/BC alternatives for availability, cost and write durability constraints. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare report p95 with physical read latency. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: General Purpose storage latency and query read inflation can both contribute to elapsed time. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Defer optional reporting and protect OLTP while investigating and preserving evidence.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Reduce read work and assess correct tier/hardware generation for the demand.

Reduce read volume first, then consider service-tier or hardware-generation changes where workload requirements justify them. Do not propose VM disk caching or manual log-disk striping on Managed Instance: those are not tenant-controlled IaaS settings.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **file read-stall deltas and report logical reads** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Report p95 | 2.8 s | 18.0 s | 3.2 s | Application + DBA/Cloud team |
| Physical read latency | 9 ms | 41 ms | 12 ms | Application + DBA/Cloud team |
| Report logical reads | 48,000 | 410,000 | 62,000 | Application + DBA/Cloud team |
| MI CPU percent | 40% | 47% | 45% | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Trend per-file delta read latency and PAGEIOLATCH waits together with report SLA and service-tier throughput utilization; avoid a single universal millisecond threshold. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

On a nonproduction Managed Instance, measure per-file read deltas over fixed intervals while executing the same bounded report with and without a selective index. Compare logical reads, file latency and p95. Inspect the correct `sys.server_resource_stats` history from master.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | On Azure SQL Managed Instance General Purpose, queries accumulate physical-read waits while compute remains healthy. |
| First check | MI file I/O latency versus unnecessary reads |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Defer optional reporting and protect OLTP while investigating and preserving evidence. |
| Lasting fix to test | Reduce read work and assess correct tier/hardware generation for the demand. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 088 — Managed Instance Reaches Worker or Session Limits {#case-088}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `MI` — Azure SQL Managed Instance only; management rights and telemetry differ from Azure SQL Database  
**Observed symptom:** Application logins or queries fail intermittently when worker or session capacity is exhausted even though average CPU is not fully utilized.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

A company hosts several applications on one Managed Instance. A new analytics deployment raises parallel query concurrency at the same moment that idle application pools expand. Some users encounter connection failures and others wait on thread scheduling. CPU looks only moderately busy. The DBA separates connected sessions from active requests and worker usage, identifies a burst of DOP-heavy reports, and checks current MI tier-specific limits rather than applying Azure SQL Database worker-percent DMVs that are not supported on MI.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Login error rate | 0.1% | 9.2% | 0.2% |
| Connected sessions | 2,400 | 17,800 | 3,100 |
| Active parallel reports | 18 | 360 | 36 |
| Checkout p95 | 280 ms | 5.1 s | 350 ms |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

A session is a connection context; an active request may use multiple workers, especially with parallel plans. Sleeping sessions consume connection capacity but not necessarily active workers. Managed Instance publishes limits that vary with service tier, vCores and current product generation. `sys.dm_os_schedulers` and request/session DMVs help identify queued tasks and worker pressure; do not confuse high connection count with worker starvation without correlation. External connection-pool and retry behavior may amplify the incident.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** Workers and sessions are not synonyms. A web pool may hold thousands of sleeping connections without using thousands of active workers; one parallel report may use multiple workers behind a single application request. A query waiting on a root blocker can also retain or demand workers. Enumerate connected sessions, active requests, queued work and parallel query load before calling the condition worker starvation.

**Field note 2.** The client may react to a connection failure by opening even more connections. That positive feedback loop makes a marginal capacity condition much worse. Inspect retry settings, pool maximum sizes and login cadence. Bounded exponential backoff, connection reuse and cancellation handling are often more important than raising the configured connection pool to an impressive number.

**Field note 3.** Application teams sometimes equate 'connection pool exhausted' with 'SQL Managed Instance max sessions reached.' The pool is an application-side resource; SQL Server sessions are server-side. Measure both. A pool wait can occur when the SQL service still has headroom, while worker starvation can occur at modest connection counts if queries use large DOP or waiting chains.

**Field note 4.** Never treat mass session termination as routine mitigation. Every terminated transaction may roll back work and create additional I/O and locking; retry storms can follow. Identify the responsible generator, throttle at the application tier, stop an approved noncritical batch if safe, and preserve sample evidence for post-incident analysis.

**Field note 5.** Use the current Managed Instance limit tables for the chosen hardware generation and vCore count. A diagram or number copied from an older course can be wrong after a service change. Acceptance depends on successful logins, stable queues, throughput and error budget under realistic burst concurrency.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** Active workers versus connected sessions. **Primary current hypothesis:** High sleeping sessions and DOP-heavy reports are independent causes requiring separate evidence. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `MI`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[MI]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Capture Managed Instance environment

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 01 — CAPTURE MANAGED INSTANCE ENVIRONMENT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, @@SERVERNAME AS ServerName,
       DB_NAME() AS CurrentDatabase, SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
```

**Interpretation:** Confirm the intended Managed Instance, database, vCore configuration and service tier before comparing workloads. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Inspect historical MI resource utilization from master

**Scope:** `MI`; Managed Instance master. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 02 — INSPECT HISTORICAL MI RESOURCE UTILIZATION FROM MASTER */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO master ON THIS MANAGED INSTANCE. */
SELECT TOP (60) start_time, end_time, sku, virtual_core_count,
       avg_cpu_percent, io_request, io_bytes_read, io_bytes_written
FROM sys.server_resource_stats ORDER BY end_time DESC;
```

**Interpretation:** MI-specific telemetry; this is not Azure SQL Database sys.dm_db_resource_stats. Rows are historical and may arrive with delay. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Inspect instance active requests

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 03 — INSPECT INSTANCE ACTIVE REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (35) session_id, database_id, status, command,
       wait_type, wait_time, blocking_session_id,
       cpu_time, total_elapsed_time, reads, writes, logical_reads
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Look at current waits and request counts rather than concluding that average instance CPU alone explains the event. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Read instance cumulative wait patterns

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 04 — READ INSTANCE CUMULATIVE WAIT PATTERNS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_os_wait_stats WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These totals span SQL Server uptime; sample deltas under comparable workload before drawing conclusions. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect per-file I/O totals for current database

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 05 — INSPECT PER-FILE I/O TOTALS FOR CURRENT DATABASE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(v.database_id) AS DatabaseName, f.name AS LogicalFile,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_read_ms * 1.0 / NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs
FROM sys.dm_io_virtual_file_stats(DB_ID(), NULL) AS v
JOIN sys.database_files AS f ON f.file_id=v.file_id;
```

**Interpretation:** Lifetime file averages are not incident interval latency. Delta snapshots are needed for a trustworthy current estimate. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect database file layout

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 06 — INSPECT DATABASE FILE LAYOUT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size / 128.0 AS decimal(18,1)) AS SizeMB,
       growth, is_percent_growth
FROM sys.database_files;
```

**Interpretation:** On Managed Instance the physical path is service-managed; this query is for file identities and sizing, not a disk-migration instruction. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Identify Query Store CPU-intensive plans

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 07 — IDENTIFY QUERY STORE CPU-INTENSIVE PLANS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) p.query_id, p.plan_id, SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions) /
           NULLIF(SUM(rs.count_executions),0) / 1000.0 AS decimal(18,1)) AS WeightedCpuMs
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id = p.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY WeightedCpuMs DESC;
```

**Interpretation:** Run in the affected user database. Query Store state, retention and capture policy determine the available history. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Inspect active user sessions

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 08 — INSPECT ACTIVE USER SESSIONS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT status, is_user_process, COUNT(*) AS SessionCount
FROM sys.dm_exec_sessions GROUP BY status,is_user_process
ORDER BY SessionCount DESC;
```

**Interpretation:** A sleeping session is not necessarily consuming a worker. Capture connection-pool context and recent login growth. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Measure scheduler worker and queue pressure

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 09 — MEASURE SCHEDULER WORKER AND QUEUE PRESSURE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT scheduler_id, status, current_tasks_count,
       runnable_tasks_count, work_queue_count,
       current_workers_count, active_workers_count
FROM sys.dm_os_schedulers WHERE status = N'VISIBLE ONLINE'
ORDER BY (runnable_tasks_count + work_queue_count) DESC;
```

**Interpretation:** Queueing requires interpretation alongside request concurrency, CPU, waits and the exact Managed Instance tier. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Count sessions by status and database

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 10 — COUNT SESSIONS BY STATUS AND DATABASE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(database_id) AS DatabaseName,status,COUNT(*) AS SessionCount
FROM sys.dm_exec_sessions WHERE is_user_process=1
GROUP BY database_id,status ORDER BY SessionCount DESC;
```

**Interpretation:** A large sleeping count indicates possible pool over-allocation but is not proof of worker exhaustion. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Count active requests by wait and blocking

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 11 — COUNT ACTIVE REQUESTS BY WAIT AND BLOCKING */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT wait_type,COUNT(*) AS Requests,
       SUM(CASE WHEN blocking_session_id<>0 THEN 1 ELSE 0 END) AS BlockedRequests
FROM sys.dm_exec_requests WHERE session_id<>@@SPID
GROUP BY wait_type ORDER BY Requests DESC;
```

**Interpretation:** One blocking root can retain many waiting requests. Do not scale workers before checking transaction behavior. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Measure schedulers queued work

**Scope:** `MI`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 088 / SCRIPT 12 — MEASURE SCHEDULERS QUEUED WORK */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SUM(work_queue_count) AS WorkQueueTasks,
       SUM(runnable_tasks_count) AS RunnableTasks,
       SUM(current_workers_count) AS CurrentWorkers,
       SUM(active_workers_count) AS ActiveWorkers
FROM sys.dm_os_schedulers WHERE status=N'VISIBLE ONLINE';
```

**Interpretation:** This is an instantaneous snapshot; repeat sparingly during comparable load and check the published instance limits. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether active workers versus connected sessions looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| Connection pools leak or over-allocate sessions | Measure login and logout rates, pool configuration and sleeping-session age; correlate deployment. | An unreviewed production change based on one symptom || Parallel reports consume too many workers | Check active requests, DOP and scheduler work queues; trial query-scoped controls in staging. | An unreviewed production change based on one symptom || Blocking retains workers behind a root transaction | Build a blocking chain snapshot; count waiting tasks and compare CPU to elapsed. | An unreviewed production change based on one symptom || The MI tier is genuinely too small | Assess limit tables for the exact tier/build and a representative load replay before scaling. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — Connection pools leak or over-allocate sessions.** Measure login and logout rates, pool configuration and sleeping-session age; correlate deployment. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — Parallel reports consume too many workers.** Check active requests, DOP and scheduler work queues; trial query-scoped controls in staging. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — Blocking retains workers behind a root transaction.** Build a blocking chain snapshot; count waiting tasks and compare CPU to elapsed. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — The MI tier is genuinely too small.** Assess limit tables for the exact tier/build and a representative load replay before scaling. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare login error rate with connected sessions. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: High sleeping sessions and DOP-heavy reports are independent causes requiring separate evidence. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Rate-limit the runaway report path and reconnect bursts; avoid indiscriminate KILL.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Fix pool sizing, query concurrency and worker demand; evaluate MI service capacity.

Cap and reuse application connections, eliminate leaks, reduce redundant parallel reporting work, address blocking and adopt bounded retries with backoff. Consider sizing the Managed Instance only after demonstrating legitimate concurrency requirements. Never kill broad ranges of sessions as an automatic fix.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **worker queue and successful requests/sec** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Login error rate | 0.1% | 9.2% | 0.2% | Application + DBA/Cloud team |
| Connected sessions | 2,400 | 17,800 | 3,100 | Application + DBA/Cloud team |
| Active parallel reports | 18 | 360 | 36 | Application + DBA/Cloud team |
| Checkout p95 | 280 ms | 5.1 s | 350 ms | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Monitor rising worker queues or connection failures sustained over baseline plus error budgets; check current published limits for the chosen MI vCore/tier. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

In staging, run fixed client pools at 10, 50 and 100 connections with limited parallel reports; sample sessions, requests, work queues and client errors. Compare app throughput at comparable concurrency and confirm that changes do not starve background jobs.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | Application logins or queries fail intermittently when worker or session capacity is exhausted even though average CPU is not fully utilized. |
| First check | Active workers versus connected sessions |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Rate-limit the runaway report path and reconnect bursts; avoid indiscriminate KILL. |
| Lasting fix to test | Fix pool sizing, query concurrency and worker demand; evaluate MI service capacity. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 089 — SQL Server on Azure VM Hits Disk or VM IOPS Limits {#case-089}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `VH` (editorial classification, not measured search-volume data)  
**Applies to:** `VM` — SQL Server installed on an Azure Virtual Machine; coordinate SQL, guest OS, Azure VM and managed-disk telemetry  
**Observed symptom:** Disk latency spikes despite adequate SQL CPU because either a data disk or the VM aggregate I/O cap is exhausted.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

A migrated SQL Server instance runs on an Azure VM with striped Premium SSD disks. During end-of-day ETL, page-read and log-write waits surge while SQL CPU stays at 34%. The disk team says each data disk is below its advertised IOPS maximum. The DBA asks a different question: is the *VM-wide* uncached throughput or IOPS cap lower than the sum of the disks? Azure Monitor shows throttling at the VM boundary. They compare disk-level caps, VM cached/uncached limits, caching settings, guest latency and SQL file I/O before recommending any disk upgrade.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| ETL p95 | 4.5 s | 48 s | 6.2 s |
| SQL file read delta | 12 ms | 67 ms | 15 ms |
| VM uncached IOPS utilization | 42% | 100% | 61% |
| SQL CPU | 37% | 34% | 39% |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

Azure VMs impose IOPS and throughput limits at both individual managed disks and the VM SKU level. Some limits differentiate cached from uncached traffic; a stripe set cannot exceed the VM ceiling. Azure disk bursting and host caching affect results but do not create unlimited sustained capacity. SQL file-stat DMV counters are cumulative from SQL startup; an Azure Monitor disk metric and a SQL wait counter are not directly interchangeable. Disk and VM caps must be compared for the same operation mix, including write durability requirements.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** The disk team's observation that no individual disk is at 100% does not prove unlimited storage headroom. Azure enforces limits at the VM and disk levels, and a logical drive may be built from multiple disks. The smaller cap governs sustained throughput. For uncached traffic, check the SKU’s published VM limit and the disks’ sum; caching changes what traffic is counted against which limit.

**Field note 2.** SQL Server tells you what its files experience, not precisely which Azure resource has reached an external cap. A file may share a host volume with backups or tempdb, and a Storage Spaces stripe maps logical I/O across disks. Inventory physical paths, Windows volume/LUN mapping, Azure disk resources, caching settings and the VM SKU before correlating throttled-operation metrics.

**Field note 3.** Latency and IOPS need joint interpretation. A disk can have many IOPS at low latency or few IOPS at high latency. SQL's cumulative stall counters can look frightening due to last week's batch. Sample interval deltas and compare with Azure Monitor. Calculate bytes per I/O and read/write mix: some workloads hit MB/s first while others hit IOPS first.

**Field note 4.** Treat burst credits and caching as benefits with limitations, not substitutes for sustained provisioning. A five-minute test during which bursting is available can pass while a two-hour overnight ETL cannot. Validate the longest important operational window. For transaction log disks, durability and correct caching settings trump a short-lived synthetic benchmark result.

**Field note 5.** A winning architecture keeps headroom at each layer: database query demand, guest disk queues, storage pools, individual managed disks and the VM cap. Validate cost and licensing, application p95/p99 and batch completion time. Do not claim success after raising disk IOPS if the VM cap remains unchanged.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** VM cap versus each managed disk cap. **Primary current hypothesis:** A disk stripe may be below each disk limit but still above the VM uncached cap. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `VM`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[VM]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record SQL Server and VM-facing engine context

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 01 — RECORD SQL SERVER AND VM-FACING ENGINE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, @@SERVERNAME AS SQLInstance,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition, DB_NAME() AS CurrentDatabase;
```

**Interpretation:** Record the Azure VM SKU and OS disk mapping separately from the Azure portal; T-SQL alone cannot report Azure VM IOPS caps. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Inspect SQL Server OS and scheduler capacities

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 02 — INSPECT SQL SERVER OS AND SCHEDULER CAPACITIES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT cpu_count, scheduler_count, physical_memory_kb,
       sqlserver_start_time FROM sys.dm_os_sys_info;
```

**Interpretation:** These are guest/SQL environment counts, not the Azure VM SKU maximum disk throughput or IOPS specification. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Review current database file IO totals

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 03 — REVIEW CURRENT DATABASE FILE IO TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(v.database_id) AS DatabaseName, f.name, f.type_desc,
       v.num_of_reads, v.num_of_writes, v.io_stall_read_ms,
       v.io_stall_write_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) AS v
JOIN sys.database_files AS f ON f.file_id=v.file_id;
```

**Interpretation:** Cumulative from engine lifetime. Use two short snapshots for current latency and map the file to Azure disks outside T-SQL. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Inspect SQL file placement and growth

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 04 — INSPECT SQL FILE PLACEMENT AND GROWTH */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size/128.0 AS decimal(18,1)) AS SizeMB, growth, is_percent_growth
FROM sys.database_files;
```

**Interpretation:** The OS drive letter may map to a Storage Spaces pool or multiple Azure disks. Validate with the infrastructure owner. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect cumulative waits

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 05 — INSPECT CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_os_wait_stats WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These wait counters do not directly reveal an Azure disk cap or single VM-level bottleneck. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect runnable and work queues

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 06 — INSPECT RUNNABLE AND WORK QUEUES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT scheduler_id, status, runnable_tasks_count, work_queue_count,
       current_workers_count, active_workers_count
FROM sys.dm_os_schedulers WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** CPU scheduler queueing can coexist with slow storage but does not establish I/O contention on its own. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Review active user requests

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 07 — REVIEW ACTIVE USER REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id,database_id,status,command,wait_type,
       wait_time,cpu_time,total_elapsed_time,reads,writes,logical_reads
FROM sys.dm_exec_requests WHERE session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Map active waits to affected user endpoints and SQL files; avoid sampling overhead at peak repeatedly. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Inspect query CPU and reads from Query Store

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 08 — INSPECT QUERY CPU AND READS FROM QUERY STORE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) p.query_id,p.plan_id,
       SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions) /
           NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS WeightedReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY WeightedReads DESC;
```

**Interpretation:** Query Store is database-scoped; a high-read statement can be an I/O generator without storage being intrinsically slow. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Check tempdb file paths without making changes

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 09 — CHECK TEMPDB FILE PATHS WITHOUT MAKING CHANGES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size/128.0 AS decimal(18,1)) AS SizeMB
FROM tempdb.sys.database_files ORDER BY type_desc, name;
```

**Interpretation:** Only the tempdb case should make tempdb placement a leading hypothesis; validate local ephemeral disk availability on this VM SKU. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Calculate SQL data/log file lifetime latency by file

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 10 — CALCULATE SQL DATA/LOG FILE LIFETIME LATENCY BY FILE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(v.database_id) AS DatabaseName, f.name, f.type_desc,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS ReadMs,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,2)) AS WriteMs
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id;
```

**Interpretation:** SQL sees file-level latency, not Azure VM disk or SKU throttle classification; map the physical path to Azure Monitor. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect file read/write volumes as context

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 11 — INSPECT FILE READ/WRITE VOLUMES AS CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT f.name, v.num_of_reads,v.num_of_writes,
       CAST(v.num_of_bytes_read/1048576.0 AS decimal(18,0)) AS ReadMB,
       CAST(v.num_of_bytes_written/1048576.0 AS decimal(18,0)) AS WrittenMB
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id;
```

**Interpretation:** A high I/O byte count alone says nothing about Azure throttling. Correlate with Azure per-disk and per-VM cap graphs. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Check SQL file growth pressure

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 089 / SCRIPT 12 — CHECK SQL FILE GROWTH PRESSURE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name,type_desc,physical_name,
       CAST(size/128.0 AS decimal(18,1)) AS SizeMB, growth,is_percent_growth
FROM sys.database_files ORDER BY type_desc,name;
```

**Interpretation:** If file growth coincides with slowdown, Case 056 applies; an IOPS-cap incident needs additional Azure Monitor evidence. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether vm cap versus each managed disk cap looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| One managed disk reaches its performance cap | Graph disk-level IOPS, MB/s, queue/latency and throttling for the affected LUN. | An unreviewed production change based on one symptom || VM aggregate uncached IOPS is the smaller cap | Compare sum of data/log disk traffic with the exact VM SKU specification and its Azure Monitor usage metrics. | An unreviewed production change based on one symptom || Guest or SQL behavior inflates I/O volume | Measure logical reads, checkpoint/log patterns, tempdb spills and active maintenance. | An unreviewed production change based on one symptom || Caching or bursting masks sustained limits | Compare a short warm benchmark with sustained peak tests; confirm correct read-only/no-cache policy. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — One managed disk reaches its performance cap.** Graph disk-level IOPS, MB/s, queue/latency and throttling for the affected LUN. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — VM aggregate uncached IOPS is the smaller cap.** Compare sum of data/log disk traffic with the exact VM SKU specification and its Azure Monitor usage metrics. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — Guest or SQL behavior inflates I/O volume.** Measure logical reads, checkpoint/log patterns, tempdb spills and active maintenance. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — Caching or bursting masks sustained limits.** Compare a short warm benchmark with sustained peak tests; confirm correct read-only/no-cache policy. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare etl p95 with sql file read delta. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: A disk stripe may be below each disk limit but still above the VM uncached cap. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Throttle lower-priority ETL or backup I/O and preserve write durability.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Right-size VM and storage together, respecting caching guidance and SQL optimization.

Reduce inefficient reads and writes, separate critical I/O classes, choose supported disks and an appropriately sized VM after validating both sets of caps, and plan caching only according to SQL Server storage guidance. Do not enable read/write cache on database data or log disks; storage changes require an approved maintenance path and backup validation.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **vm/disk iops caps with sql file latency** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| ETL p95 | 4.5 s | 48 s | 6.2 s | Application + DBA/Cloud team |
| SQL file read delta | 12 ms | 67 ms | 15 ms | Application + DBA/Cloud team |
| VM uncached IOPS utilization | 42% | 100% | 61% | Application + DBA/Cloud team |
| SQL CPU | 37% | 34% | 39% | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Alert on sustained disk or VM IOPS/MBps percentage near configured limits with SQL file-latency growth and business SLO regression. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

Use a nonproduction Azure VM with predictable storage limits. Collect Windows PerfMon disk counters and Azure Monitor disk/VM metrics while running a bounded, repeatable IO workload. Compare a disk-only change with a VM-size change; demonstrate why the effective throughput is constrained by the lower cap.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | Disk latency spikes despite adequate SQL CPU because either a data disk or the VM aggregate I/O cap is exhausted. |
| First check | VM cap versus each managed disk cap |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Throttle lower-priority ETL or backup I/O and preserve write durability. |
| Lasting fix to test | Right-size VM and storage together, respecting caching guidance and SQL optimization. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.

---


---

## Case 090 — Azure VM tempdb Storage Configuration Causes Slowdowns {#case-090}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** IX — Azure SQL Database, Managed Instance and Azure VMs  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (editorial classification, not measured search-volume data)  
**Applies to:** `VM` — SQL Server installed on an Azure Virtual Machine; coordinate SQL, guest OS, Azure VM and managed-disk telemetry  
**Observed symptom:** Temp-table and spill-heavy workloads slow after VM re-provisioning because tempdb files are placed on a slow or missing path.  
**Publication status:** Professional training manuscript; fictional incident and results; run SQL only after platform verification and change control.

> **Production principle:** An Azure resource percentage is a measurement against a service limit, not an explanation of why users are slow. Capture the baseline, isolate the limiting layer, make a reversible change, and validate the business outcome.

### 1. Instructor's incident — the first phone call

A reporting VM is resized over the weekend. On Monday the reports that use temporary tables are much slower; some sessions see tempdb allocation failures. The DBA checks file paths and finds that tempdb was moved from an appropriate local temporary SSD to a shared managed data disk during a manual rebuild. The team also discovers that its boot automation does not recreate the tempdb directory after the Azure local temporary drive is reset. The fix requires both performance sizing and reliable initialization—fast storage is not helpful when SQL Server cannot start.

The DBA starts with the UTC incident timeline, exact tier or VM SKU, application trace, SQL path and an unaffected control request—not an immediate scale-up. The cloud engineer is engaged when evidence shows an Azure resource boundary.

#### Illustrative incident scoreboard — invented teaching measurements

| Metric | Healthy matched period | Incident | Illustrative post-correction |
|---|---:|---:|---:|
| Report p95 | 5.2 s | 31 s | 6.0 s |
| tempdb average read latency | 5 ms | 52 ms | 7 ms |
| Temp objects/sec | 650 | 660 | 660 |
| Startup failures after reprovision | 0 | 2 | 0 |

All figures are fictional. The post-correction column describes a **hypothetical successful test**, not a fix observed or executed by this assistant. We will use these figures to practice interpreting the signals and decide whether a candidate remedy deserves controlled staging validation.

**Pause & Inspect:** Which scoreboard measure represents the user? Which represents a constrained Azure resource? Could the resource number improve merely because work stopped arriving? A technically accurate closure requires all three answers.

### 2. What the engine and Azure service actually measure

For many Azure VM configurations, Microsoft recommends putting tempdb on the local SSD / temporary disk (often D: on Windows), but available temporary storage differs by VM series and image. This storage is ephemeral; do not place permanent user databases or transaction logs there. Check that an automated startup sequence creates the folder and sets service-account permissions before SQL Server starts. Failover cluster instances, Linux configurations and some VM SKUs require different designs. Balance tempdb size, file count, allocation contention and workload-spill volume before blaming a single disk.

The investigation has three clocks. The first is the **application clock**, which includes connection acquisition, retries, remote calls, row transfer and serialization. The second is the **SQL execution clock**, which includes CPU work and waits inside the database engine. The third is the **resource telemetry clock**, often aggregated into short samples or reported after a delay. These clocks must align to UTC and a comparable request mix. Otherwise a perfectly accurate graph can be correlated with the wrong incident.

#### Five technical field notes

**Field note 1.** tempdb is disposable in the database sense, but SQL Server still needs its files and directories available at startup. Azure temporary disks can be wiped or remapped when a VM is deallocated or reprovisioned. An apparent performance enhancement can become an outage if directory creation and permissions are not automated. Test the boot chain as part of the deployment acceptance procedure.

**Field note 2.** A common Windows Marketplace configuration uses the local temporary SSD for tempdb; 'D:' is conventional, not a guaranteed universal drive assignment across all VM series or images. Inventory the exact SKU, OS, HA topology and available temporary storage. Failover cluster instances may have additional constraints. Never put user databases, system databases other than specifically supported tempdb placement, backups or durable business files on ephemeral storage.

**Field note 3.** Not all tempdb slowdowns are disk problems. PAGELATCH allocation contention, metadata contention, version-store growth, spilling operators and temp-table anti-patterns require different fixes. A high number of tempdb data files may help certain allocation patterns but not a slow disk; randomly adding files can complicate operations. Compare wait types and per-file latency before choosing a storage move.

**Field note 4.** If the incident followed a VM resize, investigate whether tempdb path, file sizes and count changed at the same time. SQL Server error logs reveal startup failures, while the file DMV shows the current path after successful startup. The infrastructure team must verify whether local SSD capacity and throughput changed with the SKU. The DBA must ensure tempdb sizing and startup script remain idempotent.

**Field note 5.** The final validation includes a VM restart and an approved reprovision simulation, not only a fast temp-table benchmark. Confirm directory existence, SQL service startup, tempdb file paths and capacity, agent jobs, application health and disaster recovery behavior. A solution that passes a warm execution but fails after platform maintenance is not production-ready.


### 3. Stage 1 — Confirm and scope

**Leading evidence:** tempdb I/O latency versus latch and metadata contention. **Primary current hypothesis:** Placement drift after resize is plausible, but a new spill-heavy SQL path can look similar. Do not write "root cause confirmed" in the incident channel yet; evidence from only one tier can be misleading. An Azure Monitor chart might demonstrate a limit being reached without explaining which SQL statement or application pattern generated the pressure.

| Intake field | Information the operator must record | Why it changes the investigation |
|---|---|---|
| Time and scope | Incident start UTC, most recent healthy interval, target database/instance and app | Enables a like-for-like comparison and avoids unrelated maintenance windows |
| Product and tier | `VM`, objective/edition, SKU or vCores, any elastic-pool membership | Determines which DMVs, limits and remedies are valid |
| Workload | Endpoint, tenant, concurrency, request rate, representative parameters | Separates a changed plan from a legitimate demand surge |
| Customer effect | p95/p99, timeouts, failed writes, successful business throughput | Prevents false closure based on a single dashboard indicator |
| Changes | Application deployment, data import, index or configuration change, Azure scaling | Builds testable competing hypotheses instead of assigning blame |
| Controls | Unaffected request and healthy baseline period | Guards against a simultaneous platform-wide problem |

**Handoff 1:** UTC scope, tier, owner, healthy control, permissions and release timeline.

### 4. Stage 2 — Collect evidence with safe, commented diagnostics

These scripts are independent diagnostic options. Query Store uses the affected database, while master-scoped history needs its own master connection. Correlate results with Azure Monitor and client traces.

**Pre-execution:** `[VM]` target and permission verified; redact literals; record UTC. Distinguish cumulative DMVs from interval resource stats.


#### SQL Script 01 — Record SQL Server and VM-facing engine context

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 01 — RECORD SQL SERVER AND VM-FACING ENGINE CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT SYSUTCDATETIME() AS CapturedUTC, @@SERVERNAME AS SQLInstance,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition, DB_NAME() AS CurrentDatabase;
```

**Interpretation:** Record the Azure VM SKU and OS disk mapping separately from the Azure portal; T-SQL alone cannot report Azure VM IOPS caps. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 02 — Inspect SQL Server OS and scheduler capacities

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 02 — INSPECT SQL SERVER OS AND SCHEDULER CAPACITIES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT cpu_count, scheduler_count, physical_memory_kb,
       sqlserver_start_time FROM sys.dm_os_sys_info;
```

**Interpretation:** These are guest/SQL environment counts, not the Azure VM SKU maximum disk throughput or IOPS specification. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 03 — Review current database file IO totals

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 03 — REVIEW CURRENT DATABASE FILE IO TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT DB_NAME(v.database_id) AS DatabaseName, f.name, f.type_desc,
       v.num_of_reads, v.num_of_writes, v.io_stall_read_ms,
       v.io_stall_write_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) AS v
JOIN sys.database_files AS f ON f.file_id=v.file_id;
```

**Interpretation:** Cumulative from engine lifetime. Use two short snapshots for current latency and map the file to Azure disks outside T-SQL. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 04 — Inspect SQL file placement and growth

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 04 — INSPECT SQL FILE PLACEMENT AND GROWTH */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size/128.0 AS decimal(18,1)) AS SizeMB, growth, is_percent_growth
FROM sys.database_files;
```

**Interpretation:** The OS drive letter may map to a Storage Spaces pool or multiple Azure disks. Validate with the infrastructure owner. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 05 — Inspect cumulative waits

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 05 — INSPECT CUMULATIVE WAITS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_os_wait_stats WHERE waiting_tasks_count > 0
ORDER BY wait_time_ms DESC;
```

**Interpretation:** These wait counters do not directly reveal an Azure disk cap or single VM-level bottleneck. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 06 — Inspect runnable and work queues

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 06 — INSPECT RUNNABLE AND WORK QUEUES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT scheduler_id, status, runnable_tasks_count, work_queue_count,
       current_workers_count, active_workers_count
FROM sys.dm_os_schedulers WHERE status=N'VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation:** CPU scheduler queueing can coexist with slow storage but does not establish I/O contention on its own. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 07 — Review active user requests

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 07 — REVIEW ACTIVE USER REQUESTS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (30) session_id,database_id,status,command,wait_type,
       wait_time,cpu_time,total_elapsed_time,reads,writes,logical_reads
FROM sys.dm_exec_requests WHERE session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

**Interpretation:** Map active waits to affected user endpoints and SQL files; avoid sampling overhead at peak repeatedly. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 08 — Inspect query CPU and reads from Query Store

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 08 — INSPECT QUERY CPU AND READS FROM QUERY STORE */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (25) p.query_id,p.plan_id,
       SUM(rs.count_executions) AS Runs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions) /
           NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS WeightedReads
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
GROUP BY p.query_id,p.plan_id ORDER BY WeightedReads DESC;
```

**Interpretation:** Query Store is database-scoped; a high-read statement can be an I/O generator without storage being intrinsically slow. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 09 — Check tempdb file paths without making changes

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 09 — CHECK TEMPDB FILE PATHS WITHOUT MAKING CHANGES */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT name, type_desc, physical_name,
       CAST(size/128.0 AS decimal(18,1)) AS SizeMB
FROM tempdb.sys.database_files ORDER BY type_desc, name;
```

**Interpretation:** Only the tempdb case should make tempdb placement a leading hypothesis; validate local ephemeral disk availability on this VM SKU. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 10 — Inspect tempdb space classes from tempdb context

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 10 — INSPECT TEMPDB SPACE CLASSES FROM TEMPDB CONTEXT */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
/* CONNECT TO tempdb BEFORE RUNNING. Read-only. */
SELECT SUM(user_object_reserved_page_count)*8.0/1024 AS UserObjectMB,
       SUM(internal_object_reserved_page_count)*8.0/1024 AS InternalObjectMB,
       SUM(version_store_reserved_page_count)*8.0/1024 AS VersionStoreMB
FROM sys.dm_db_file_space_usage;
```

**Interpretation:** High internal-object space can indicate sort/hash spills or temp-table work; it does not itself prove disk misconfiguration. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 11 — Inspect tempdb file I/O totals

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 11 — INSPECT TEMPDB FILE I/O TOTALS */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT f.name,f.physical_name,v.num_of_reads,v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,2)) AS LifetimeReadMs
FROM sys.dm_io_virtual_file_stats(DB_ID(N'tempdb'),NULL) v
JOIN tempdb.sys.database_files f ON f.file_id=v.file_id;
```

**Interpretation:** Map the tempdb file paths to local/managed Azure storage; lifetime latency needs delta sampling. Record the UTC window; empty results require scope and permission checks.

#### SQL Script 12 — Inspect current tempdb use by session

**Scope:** `VM`; Current target database or specified context. **Safety:** Read-only; verify DMV permissions and identifiers.

```sql
/* CASE 090 / SCRIPT 12 — INSPECT CURRENT TEMPDB USE BY SESSION */
/* Read-only evidence. Record UTC, current database, and elapsed time. */
SELECT TOP (20) session_id,
       (user_objects_alloc_page_count-user_objects_dealloc_page_count)*8.0/1024 AS UserNetMB,
       (internal_objects_alloc_page_count-internal_objects_dealloc_page_count)*8.0/1024 AS InternalNetMB
FROM sys.dm_db_session_space_usage
ORDER BY InternalNetMB DESC;
```

**Interpretation:** Session allocations are approximate context and do not prove what disk a spill used. Some active requests need task-level inspection. Record the UTC window; empty results require scope and permission checks.


### 5. Stage 3 — Isolate the root cause, not just the symptom

Before choosing a fix, create an evidence table with a timestamped observation and its strongest alternative explanation. The question is whether tempdb i/o latency versus latch and metadata contention looks unhealthy. It explains extra user time and completed work. Compare application waits, SQL work, the Azure tier and the request rate before declaring success.

#### Differential diagnosis: four competing explanations

| Hypothesis | Discriminating evidence | Avoid this premature action |
|---|---|---|
| tempdb moved onto a throttled shared managed disk | Check `tempdb.sys.database_files` paths, SQL file-level latency and Azure disk usage. | An unreviewed production change based on one symptom || Local temporary drive is absent after reprovision | Verify VM SKU, disk presence, startup automation and SQL Server error log; test deallocate/start in nonproduction. | An unreviewed production change based on one symptom || A spill or temp-table release multiplied I/O | Inspect Query Store, temporary-object usage and execution plans; separate bad SQL from slow tempdb storage. | An unreviewed production change based on one symptom || Allocation latches rather than storage explain the waits | Compare PAGELATCH against PAGEIOLATCH and file latency; see Case 048 for allocation latch analysis. | An unreviewed production change based on one symptom |

#### Investigate one hypothesis at a time

**Path 1 — tempdb moved onto a throttled shared managed disk.** Check `tempdb.sys.database_files` paths, SQL file-level latency and Azure disk usage. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 2 — Local temporary drive is absent after reprovision.** Verify VM SKU, disk presence, startup automation and SQL Server error log; test deallocate/start in nonproduction. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 3 — A spill or temp-table release multiplied I/O.** Inspect Query Store, temporary-object usage and execution plans; separate bad SQL from slow tempdb storage. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Path 4 — Allocation latches rather than storage explain the waits.** Compare PAGELATCH against PAGEIOLATCH and file latency; see Case 048 for allocation latch analysis. Compare healthy, incident and staging observations at matching workload; retain as a hypothesis until tested.

**Instructor worked decision.** In the fictional scoreboard, compare report p95 with tempdb average read latency. This shows an incident and a resource symptom; it does not by itself prove which code path or Azure control caused the resource demand. The working theory for this exercise is: Placement drift after resize is plausible, but a new spill-heavy SQL path can look similar. The correct next artifact is a matched application trace plus the specific SQL/Azure resource samples needed to discriminate the four paths. If unavailable, write "inconclusive" rather than asserting a confident but untested diagnosis.

#### Illustrative evidence transcript — not copied from a server

| Sample marker | Evidence | DBA interpretation |
|---|---|---|
| T-30 min | Healthy control request with expected throughput | Establishes a pre-change reference point |
| T+00 | Deployment, schedule event, scale/pause state or workload burst | Potential trigger; timestamp alone is not causal proof |
| T+05 | Saturation/queue or file-latency signal from this case | Confirms subsystem pressure, not necessarily who generated it |
| T+08 | Query Store or application trace identifies extra work | Narrows the candidate mechanism and its business owner |
| T+15 | Small reversible staging change improves matched-workload p95 | Supports a correction path without claiming live production success |

#### A simple decision path

1. Reproduce the **client symptom** at matched load; capture traces before retention expires.
2. Decide if time is **inside SQL or outside it**; inspect Query Store, waits and client spans.
3. Match the **correct Azure limit** to the requesting workload and service tier.
4. Trial one **reversible correction**, preserve correctness, then test peak throughput and p95.

**Handoff 3:** candidate cause, rejected alternatives, UTC evidence, confidence and approver.


### 6. Stage 4 — Mitigate safely under Incident Command

**Mitigation objective:** restore customer-facing service without making durability, security, data freshness or cost worse. The approved first containment option for this *illustrative* case is: **Stop noncritical spill-heavy work; do not move paths during an unapproved outage.** This is a plan to evaluate, not a command executed against production. It should be selected only when live evidence has confirmed the suspected generator and the business owner accepts temporary service behavior.

| Incident-control field | Required decision |
|---|---|
| Owner | Named DBA/SRE executes diagnostics; application owner controls application throttling; Azure operator controls tier/VM actions |
| Scope | Exact database, instance or VM, affected endpoint, scheduled job and active business window |
| Approval | Incident commander and business owner approve any customer-visible throttle or resource/cost change |
| Expected benefit | Restore p95 and successful work throughput while protecting the dominant business transaction |
| Side effects | Longer queue times, changed report freshness, extra spend, possible scaling transition or reduced optional features |
| Rollback trigger | Error-budget breach, p95/p99 worsening, failed write/correctness check, cost threshold or an unexpected new wait |
| Evidence preservation | Save Query Store, sanitized request IDs, relevant Azure Monitor slices and current configuration before change |

Change one factor at a time. Protect queued durable work; document old/new tier or settings, maintenance/cost approvals and bounded retry behavior.

Do **not** restart the database or VM, clear the entire plan cache, kill arbitrary sessions, shrink files or disable logging merely to make monitoring counters decrease. Those actions can erase evidence, trigger new compilation and I/O bursts, or corrupt a business-level guarantee. If the emergency action itself could alter correctness, require an explicit transactional rollback or compensating procedure.

**Operator checklist:** correct target, known old/new state, approval, UTC checkpoint and explicit rollback trigger.

**Handoff 4:** approved change, old state, rollback trigger and matched post-action telemetry.

### 7. Stage 5 — Apply the lasting correction

**Recommended durable direction:** Place tempdb on supported fast storage with automated startup provisioning and rollback.

Choose the correct, supported tempdb storage path for the VM/HA design, ensure local disk provisioning and folder/ACL creation at startup, size the files deliberately, and rerun representative spill-heavy workloads. Changing tempdb file path requires planned service restart and rollback. No user database or persistent state belongs on the ephemeral disk.

Start with the least risky measured correction. Optimize SQL work or application concurrency before approving PaaS sizing or a VM disk/SKU change. Retain transaction correctness and test at representative peak load.

#### Staging test matrix for a permanent change

| Experiment | Test workload | Acceptance signal | Regression to watch |
|---|---|---|---|
| Baseline replay | Same dataset, request mix and concurrency as incident | Reproduces relative slowdown or limiting pattern | Invalid comparison due to scale or missing tenant |
| Small representative workload | Known easy and difficult parameter shapes | SQL execution and end-to-end p95 improve | Changed result shape or authorization semantics |
| Peak concurrent replay | Normal peak + controlled burst | No resource ceiling lasting beyond normal variance | More timeouts, worker starvation or bad retry waves |
| Read/write mixed replay | OLTP transactions plus scheduled reporting | Correctness, committed throughput and query improvement | Write regression from a new index or long transaction |
| Failover or restart scenario | Where supported and approved | Application reconnects; all required objects recover | Cold-cache or missing tempdb/ephemeral path problems |
| Cost and operational review | Intended tier/VM and actual billing assumptions | Meets budget and SLA simultaneously | Unexpected storage, backup, scaling or licensing charges |

**Change-control boundary:** Only read-only SQL is supplied. Write configuration/index/scale commands in a separately approved ticket with explicit environment identifiers, a tested restore path and a cost/durability check.

**Handoff 5:** correction design, staging result, correctness tests and reviewed rollback.


### 8. Stage 6 — Verify and close the incident

A DBA cannot close the incident simply because an Azure graph became green. A reduction in resource percentage could mean the capacity denominator changed, the expensive report stopped, or the customers failed to connect. Compare **tempdb file path, boot outcome, and p95** with successful work, failures and total end-to-end latency over the same volume and concurrency. Include a repeat at normal and difficult parameter classes, not just one optimistic benchmark.

#### Illustrative before/after acceptance scorecard

| Measurement | Before | During | Hypothetical after | Evidence owner |
|---|---|---|---|---|
| Report p95 | 5.2 s | 31 s | 6.0 s | Application + DBA/Cloud team |
| tempdb average read latency | 5 ms | 52 ms | 7 ms | Application + DBA/Cloud team |
| Temp objects/sec | 650 | 660 | 660 | Application + DBA/Cloud team |
| Startup failures after reprovision | 0 | 2 | 0 | Application + DBA/Cloud team |

These are fictional training results. A release passes only if matched-load p95/p99, throughput, errors, correctness, resource headroom and spend meet the agreed SLO.

**Proposed alert:** Monitor SQL startup failures, tempdb file path drift, local disk capacity, sustained file I/O latency and tempdb allocation errors after VM changes. This is an initial operational hypothesis, not a universal Microsoft threshold. Calibrate from the healthy 14-day baseline, metric sampling cadence, seasonality and false-positive budget. Pair resource alerts with an SLO condition so routine bursts do not become noise.

#### Closure report — editable incident record

- **Incident ID / severity / UTC interval:** `[insert after real incident]`
- **Customer impact and SLO:** `[failed requests, p95/p99, throughput and duration]`
- **Azure target / exact tier or VM SKU:** `[resource ID stored securely in change management]`
- **Hypotheses tested:** `[what was supported and what was rejected]`
- **Evidence package:** `[sanitized Query Store query/plan IDs, relevant DMVs, Azure Monitor and app trace spans]`
- **Confirmed cause:** `[do not populate until independently validated]`
- **Mitigation and approval:** `[operator, approver, ticket, time and side effects]`
- **Lasting correction and rollback:** `[deploy artifact, previous settings, tested revert]`
- **Measured acceptance:** `[matched before/after SQL and application and cost metrics]`
- **Residual risk and follow-up owner:** `[specific next task and monitoring threshold]`

**Handoff 6:** signed SLO outcome, correctness result and monitoring owner.

### 9. Stage 7 — Instructor-led nonproduction DBA lab

In a disposable VM, record tempdb paths and file latencies, run a controlled temporary-table workload, and test a VM restart/reprovision with automation enabled. Confirm the SQL Server service starts, the expected tempdb path exists, and no application data resides on temporary storage.

#### Lab preparation

Use disposable infrastructure, synthetic data, authorized diagnostics and a clear cost/load stop condition. Record the platform, UTC, tier and client concurrency; do not substitute a different product’s DMV.

#### Lab procedure

1. **Intake and baseline.** Assign DBA, developer and cloud roles; capture UTC, tier, control operation, p95 and three hypotheses.
2. **Bounded replay.** Introduce approved synthetic load; collect SQL, Azure and app timings together.
3. **Interpret and change.** Check permissions/retention, then test one reversible correction against the matched baseline.
4. **Rollback and close.** Restore prior state, repeat the control probe and document the synthetic proof, approvals and remaining uncertainty.

**Pause & Inspect:** Which number is the limiting-resource indicator, and which independent measurement proves the user actually benefited?

**Micro-Challenge:** Build aligned UTC charts of the limiting resource, successful throughput and p95, marking the change and tracking errors and cost.

#### Senior instructor's debrief

Ask participants to justify why the selected intervention was safer than three tempting shortcuts. They should mention the source of each measurement, its time interval, the counter's lifetime or sampling window, and whether it belongs to the database, pool, instance, VM or external application. Then have them explain the false-positive trap: a reduction in average latency can arise because expensive requests were dropped, not because users were served more efficiently.

### 10. One-page emergency quick-fix card

| Field | Immediate operator instruction |
|---|---|
| Symptom | Temp-table and spill-heavy workloads slow after VM re-provisioning because tempdb files are placed on a slow or missing path. |
| First check | tempdb I/O latency versus latch and metadata contention |
| Most likely trap | Confusing an Azure service limit with a confirmed SQL root cause |
| Confirm | Compare UTC app p95, successful work, resource sample and specific SQL workload |
| Safe containment to evaluate | Stop noncritical spill-heavy work; do not move paths during an unapproved outage. |
| Lasting fix to test | Place tempdb on supported fast storage with automated startup provisioning and rollback. |
| Rollback | Restore previous code/configuration or approved tier/VM setting; verify durable operations |
| Close when | Correct results + normal p95/p99 + throughput + errors + acceptable spend |

**What not to do:** Never execute the most destructive action available simply because a DMV looks frightening. Never equate a percentage of a limit with disk latency, a count of sessions with workers, or a post-resume SQL timestamp with a paused database's startup delay.


### 11. Final DBA field notes and connected cases

Capacity and inefficient work can fail together. Validate the correction with matched p95/throughput, correctness and platform cost; do not substitute a plausible story for incident evidence.

The book's earlier chapters on execution plans, Query Store, CPU, tempdb, wait analysis and storage provide useful adjacent techniques. When the observed symptom involves data I/O versus log write I/O, do not merge the cases: the evidence and remedy are different. Where an Azure control-plane operation is necessary, request a change ticket with explicit Azure subscription/resource scope; don't pretend the accompanying read-only T-SQL can execute cloud configuration changes.

**Instructor rule:** Prove SQL demand, Azure resource limits, and user outcomes together.