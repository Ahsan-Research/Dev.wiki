



# Part V — Memory, Spills and tempdb {#part-05}

*Protect query workspace memory, spills and tempdb resources.*

## Case 041 — RESOURCE_SEMAPHORE Waits Make Queries Stall {#case-041}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance (use platform-compatible evidence collection).  
**Observed symptom:** Interactive reporting sessions spend most of their elapsed time queued for query execution memory, even though the host is not necessarily short of physical RAM.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

At 09:12 the sales portal opens normally, but the export button spins for nearly a minute. Several reporting analysts report the same thing. The DBA's dashboard shows CPU at 34%, not 95%, which prompts an optimistic suggestion from the support desk: “Maybe SQL Server needs to work harder.” The DBA asks them to look at what the requests are waiting for. Six requests are suspended on `RESOURCE_SEMAPHORE`. A large end-of-quarter report began at 09:08 and holds a sizable execution grant while other hash-heavy reports are asking for more.

A database developer argues that the server has 128 GB of RAM, so another report should fit. This is the trap. SQL Server does not hand every query unlimited workspace memory. It allocates budgeted execution grants to protect concurrency. The production team has not yet proved whether the expensive report legitimately requires that memory, received an inflated grant because of a bad estimate, or has a query plan using far too many rows. In the fictional incident, its requested memory is 6.8 GB, peak used is 900 MB, and its start time coincides with growing grant queues. Those facts make the report a strong candidate; they do not justify terminating it without the report owner's approval.

The team first preserves the request and plan evidence, confirms that the reporting queue is the business bottleneck, and contacts the report owner about pacing exports. When an approved temporary rate limit reduces concurrent large grants, portal latency improves. The permanent work focuses on estimation accuracy and reducing intermediate rows, not on guessing a higher `max server memory` value. The closing test repeats the real customer workload while recording `Memory Grants Pending`, effective throughput, p95 and returned totals.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Checkout p95 | Checkout p95 260 ms | Checkout p95 8.1 s | Checkout p95 290 ms |
| Pending-grant p95 | Pending-grant p95 <1 s | Pending-grant p95 34 s | Pending-grant p95 0.3 s |
| Orders/min | Orders/min 1,100 | Orders/min 640 | Orders/min 1,085 |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

A query memory grant is workspace memory allocated for operations such as Sort and Hash Match. It is different from data already cached in the buffer pool and from the operating system's available RAM. A query can have a relatively small memory footprint outside this workspace, yet queue for a grant because SQL Server's grant budget is committed to other requests. Conversely, `RESOURCE_SEMAPHORE_QUERY_COMPILE` concerns compilation memory and must not be conflated with `RESOURCE_SEMAPHORE` execution waits.

Picture a production kitchen with four oversized ovens. The restaurant may have ample floor space, but only a certain number of trays fit in the ovens simultaneously. Customers wait for an oven slot; hiring another waiter does not solve the oven queue. In the SQL Server version of the story, your first objective is to identify waiters, grantees, and how much memory the grantees actually use. An excessively high estimate can produce a grant far beyond peak use; an actual large aggregation may genuinely need that memory. Both appear as a large grant in the DMV, and their fixes differ.

A grant reported in kilobytes is not a server CPU measurement. Read requested, granted, used and maximum-used values in the same time window. A null grant time can identify a waiting request. Sample repeatedly, since quick-running requests can enter and leave between captures. When the symptom occurs in Azure SQL Database, remain inside the supported per-database scope and combine DMV evidence with service-tier memory and worker limits.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 041:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Interactive reporting sessions spend most of their elapsed time queued for query execution memory, even though the host is not necessarily short of physical RAM. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `ALL` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 041; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 03 — Find relevant cumulative server waits

**Purpose:** Never infer the current bottleneck from the lifetime totals.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server / VM / MI instance scope.
   CUMULATIVE since start or last explicit reset: compare two samples. */
SELECT wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE','PAGEIOLATCH_SH',
                    'PAGELATCH_UP','PAGELATCH_EX','WRITELOG')
ORDER BY wait_time_ms DESC;
```

**How to read it:** Never infer the current bottleneck from the lifetime totals. Take two snapshots and compute changes over the incident interval; for Azure SQL Database prefer its database-scoped wait view.

#### SQL Script 04 — Azure SQL Database-scoped wait evidence

**Purpose:** These are database-scoped cumulative counters, not current wait rates.  
**Platform:** Azure SQL Database; verify role and permissions  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Run in the affected Azure SQL Database.
   This view is DB scoped, not a view of sibling databases. */
SELECT wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_db_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE','PAGEIOLATCH_SH',
                    'PAGELATCH_UP','PAGELATCH_EX','WRITELOG')
ORDER BY wait_time_ms DESC;
```

**How to read it:** These are database-scoped cumulative counters, not current wait rates. Take a second snapshot or use existing monitoring history to establish a real incident delta.

#### SQL Script 05 — Collect memory grant pressure counters

**Purpose:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Instance-wide for SQL Server/VM/MI; Azure SQL DB
   counter visibility may be database-filtered or not exposed. */
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:Memory Manager%'
  AND counter_name IN ('Memory Grants Pending',
                       'Memory Grants Outstanding',
                       'Target Server Memory (KB)',
                       'Total Server Memory (KB)');
```

**How to read it:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident. Collect time-series samples and align with request load.

#### SQL Script 06 — Inspect resource semaphore headroom

**Purpose:** A nonzero waiter_count alongside pending grants points toward workspace-memory queueing.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Resource semaphore budget in KB, sampled in flight.
   Exact permissions and rows differ by engine/service. */
SELECT resource_semaphore_id, target_memory_kb,
       max_target_memory_kb, total_memory_kb, available_memory_kb,
       granted_memory_kb, used_memory_kb, grantee_count, waiter_count
FROM sys.dm_exec_query_resource_semaphores;
```

**How to read it:** A nonzero waiter_count alongside pending grants points toward workspace-memory queueing. Separate this from compile semaphore waits and unrelated OS physical memory pressure.

#### SQL Script 07 — Inspect pending and granted workspace memory

**Purpose:** One large requested grant is not proof of memory pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; required permission varies by build and service.
   Requested/granted/used values are KB. NULL grant_time can mean waiting. */
SELECT TOP (30) session_id, request_id, request_time, grant_time,
       requested_memory_kb, required_memory_kb, granted_memory_kb,
       used_memory_kb, max_used_memory_kb, wait_time_ms,
       queue_id, wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
         requested_memory_kb DESC;
```

**How to read it:** One large requested grant is not proof of memory pressure. Look for actual queueing, concurrent granted work, and used versus granted memory. A DMV snapshot may miss short-lived grants.

#### SQL Script 08 — Inspect cached plans for large memory grants

**Purpose:** Inspect MemoryGrantInfo, cardinality estimates, Sort and Hash Match warnings.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Potentially expensive plan XML retrieval.
   Collect a few active sessions; restrict IDs in real production. */
SELECT TOP (5) mg.session_id, mg.requested_memory_kb,
       mg.granted_memory_kb, mg.max_used_memory_kb,
       qp.query_plan
FROM sys.dm_exec_query_memory_grants AS mg
OUTER APPLY sys.dm_exec_query_plan(mg.plan_handle) AS qp
ORDER BY mg.requested_memory_kb DESC;
```

**How to read it:** Inspect MemoryGrantInfo, cardinality estimates, Sort and Hash Match warnings. Stored/cached plan XML is not necessarily the last actual execution plan; use a representative *actual* plan in staging for row counts and spills.

#### SQL Script 09 — Identify running SQL text only when authorized

**Purpose:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL text may contain customer data or secrets.
   Limit collection to approved sessions and redact before export. */
SELECT TOP (10) r.session_id, r.wait_type,
       r.total_elapsed_time AS elapsed_ms,
       LEFT(t.text,1000) AS sample_sql_text
FROM sys.dm_exec_requests r
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch. Use statement offsets or Query Store when exact text is necessary.

#### SQL Script 10 — Locate engine memory consumers

**Purpose:** A large buffer-pool or cache allocation can be expected.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Memory clerks are engine consumers, not OS process lists. */
SELECT TOP (20) type,
       SUM(pages_kb) / 1024.0 AS pages_mb,
       SUM(virtual_memory_committed_kb) / 1024.0 AS virtual_committed_mb
FROM sys.dm_os_memory_clerks
GROUP BY type ORDER BY pages_mb DESC;
```

**How to read it:** A large buffer-pool or cache allocation can be expected. Compare composition over time, memory targets, process status and external pressure before calling a clerk a leak.

#### SQL Script 11 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 12 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 13 — Candidate query-scoped memory grant cap, disabled

**Purpose:** A small memory grant can improve concurrency for one oversized query only if it does not create severe spills.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — test in staging first, never blindly cap grants.
   Syntax/eligibility must be validated against the target engine. */
/*
SELECT ...
FROM dbo.LabSalesOrders
WHERE ...
OPTION (MAX_GRANT_PERCENT = 5);
*/
/* A too-small grant can force tempdb spills; remove the hint to rollback. */
```

**How to read it:** A small memory grant can improve concurrency for one oversized query only if it does not create severe spills. Prefer correcting estimates and query shape before applying a grant ceiling.

#### SQL Script 14 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| session_id | requested_memory_kb | granted_memory_kb | max_used_memory_kb | wait_time_ms |
| --- | --- | --- | --- | --- |
| 88 | 7,131,316 | 7,131,316 | 921,600 | NULL |
| 102 | 786,432 | NULL | NULL | 34,000 |
| 103 | 786,432 | NULL | NULL | 29,500 |

**DBA interpretation:** Session 88 already holds an unusually large workspace grant but has not used most of it. Sessions 102 and 103 still lack grants and have non-null wait times. The next question is whether session 88 has a bad row estimate, whether its report really needs the grant for other parameters, and whether the queue correlates with end-user latency. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_041_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Many pending grants plus `RESOURCE_SEMAPHORE` deltas | Grant queue or oversized concurrent grants | Correlate active grantees and `Memory Grants Pending` |
| Large requested versus very small maximum used | Potential overgrant or estimation problem | Inspect estimates, predicates and actual plan |
| High physical memory pressure with no grant queue | OS or memory clerk pressure | Investigate Case 044 before resizing |
| A single query creates massive intermediate rows | True high grant requirement | Reduce rows before Sort/Hash and test batch design |

#### Worked diagnostic reasoning (illustrative, not verified)

In the worked example, request 88 holds an unusually large grant while requests 102–107 wait. The incident diagnosis is not “the server needs more RAM”; it is “the combination of the report plan and its concurrency consumes the available query execution grant budget.” The actual plan is then checked for a Sort over an overly broad reporting set and a join estimated at several million rows but producing tens of thousands. The upper bound of the grant is not an error by itself. The exaggerated rows and unused memory are evidence favoring an overgrant hypothesis.

The DBA replays the report with representative parameter values. A narrower date filter and an early grouped intermediate set reduce the memory requirement without changing totals. If the changed query still demands substantial memory, workload governance may be needed as well. Time spent queueing is part of elapsed time, but reducing queueing only counts as a success if the report results remain correct and the export completes within its business deadline.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Start with a business-approved reduction in concurrent exports or temporarily move nonurgent analytics away from peak checkout hours. The change owner should record exact endpoints, cap, start/stop time, lost reporting capacity, the escalation contact and rollback trigger. Stop reducing concurrency if accepted exports miss their deadline or the backlog grows without bound. Avoid global grant caps, service restarts, cache clearing and killing unfamiliar sessions. A `MAX_GRANT_PERCENT` query hint can be evaluated in staging only after checking spill risk; smaller does not always mean better.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Fix the expensive query's cardinality and row volume: make date predicates selective, validate join keys, remove unnecessary wide columns before hash/sort operators, and maintain the specific statistics whose estimates were misleading. Benchmark the plan for both small and large parameters. Introduce an application queue for large exports when the business needs them to coexist with OLTP traffic. If resource capacity truly remains short after efficient plans and sensible concurrency, right-size memory with a server/VM or Azure tier-specific plan. Preserve the previous query and queue settings for rollback.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Use a matched 30-minute checkout/report load: track pending grant time series, granted/used ratios, requested query count, p95 checkout latency, report completion distribution, read and write throughput, CPU, and per-report result checksums. In the fictional improvement, pending-grant p95 falls from 34 seconds to 300 milliseconds; the final proof is stable business throughput and correct exports, not the disappearance of one wait type.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Checkout p95 | Checkout p95 260 ms | Checkout p95 8.1 s | Checkout p95 290 ms |
| Pending-grant p95 | Pending-grant p95 <1 s | Pending-grant p95 34 s | Pending-grant p95 0.3 s |
| Orders/min | Orders/min 1,100 | Orders/min 640 | Orders/min 1,085 |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

Create a staging dataset with two large grouped reports and concurrent lookup traffic. Record initial max pending grants and total wait duration. Run one report alone, then several at once; compare memory grant snapshots and actual plans. Change only the report query shape or an application concurrency cap, then repeat the workload. Inspect whether a smaller memory grant increases spills. Challenge: What would you conclude if grant pending disappears but report execution time doubles and orders per minute decline?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** A memory grant queue is a shared-resource problem, so the best fix is often a combination of SQL shape and concurrency control. **False shortcut:** A server can show free OS RAM and still have an execution-grant bottleneck; a virtual machine can show physical pressure and yet have no waiting grant. **Cross-case route:** Case 046 follows a single oversized request; Case 047 follows memory grant feedback; Case 042/043 explain what happens when the grant is too small.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 042 — Sort Spills Flood tempdb {#case-042}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance (use platform-compatible evidence collection).  
**Observed symptom:** Large sorts spill intermediate rows to tempdb, driving internal-object growth and slow reporting.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

The finance team wants a daily report sorted by customer, amount and transaction date. Yesterday it took 14 seconds. Today, with a larger date range and a new `ORDER BY`, it takes two minutes, while tempdb writes climb sharply. “We need faster disks,” says the application owner. The DBA opens the actual plan and notices a Sort operator with a spill warning. The output has only 80,000 rows, but the Sort processes millions before a final filter is applied.

The report's business logic is valid, but the optimizer's estimate for the rows entering Sort is far lower than the actual count. The query received a small workspace grant, so Sort partitions its input into runs that must be stored and merged through tempdb. Storage latency may compound the problem, but replacing a disk without addressing avoidable sorting would simply buy a faster way to do unnecessary work.

The DBA runs a controlled replay in staging to compare the original query with an equivalent query that filters earlier and uses an ordered index where beneficial. The test preserves the precise ordering, including a unique tie-breaker, and checks row counts and grand totals. One alternative removes a redundant `DISTINCT` introduced during a release. The team does not blindly force a bigger grant; that could relieve spills while starving concurrent OLTP queries. The incident concludes only after sort warnings, tempdb workfile activity, p95 latency and report correctness have been compared under similar loads.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Report | Report 14 s | Report 121 s | Report 19 s |
| Sort spill | Sort spill 0 MB | Sort spill 4.8 GB | Sort spill 40 MB |
| Checkout p95 | Checkout p95 250 ms | Checkout p95 1.3 s | Checkout p95 265 ms |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

A Sort operator can work entirely in the query's memory grant when enough workspace is available. If the working set exceeds that budget, the operator may write runs to tempdb and merge them later. This is a spill. A sort spill is not the same as a high percentage of tempdb disk capacity, and neither proves a hardware defect. It is a statement-level execution behavior with possible storage consequences.

A useful analogy is a school that sorts exam papers on desks. If the papers fit on the desks, staff can sort them in one pass. If they don't fit, piles go to storage and staff repeatedly retrieve and merge them. Giving the school a bigger storage room helps capacity but does not remove the sorting work. Reducing papers, using an existing filing order or adding appropriate tables can matter more.

Sort spills may follow misleading cardinality estimates, row width, parameter-sensitive range selection, unnecessary `DISTINCT`, window functions or an `ORDER BY` that no suitable index can satisfy. Query Store and plan cache may help locate expensive queries, but operator-level proof comes from an **actual execution plan**, captured spill event or suitable runtime warnings. Some spill counters count pages across operators and cannot, alone, certify that the Sort caused every page.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 042:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Large sorts spill intermediate rows to tempdb, driving internal-object growth and slow reporting. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `ALL` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 042; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 03 — Rank plans by reported spill pages

**Purpose:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. total_spills available on supported engine builds
   (SQL Server 2016 SP2/2017 CU3+, newer versions and Azure). */
SELECT TOP (20) query_hash, execution_count, total_spills,
       last_spills, total_spills*1.0/NULLIF(execution_count,0) AS pages_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
WHERE total_spills > 0 ORDER BY total_spills DESC;
```

**How to read it:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible. Use actual plan warnings and, when required, filtered Extended Events.

#### SQL Script 04 — Inspect pending and granted workspace memory

**Purpose:** One large requested grant is not proof of memory pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; required permission varies by build and service.
   Requested/granted/used values are KB. NULL grant_time can mean waiting. */
SELECT TOP (30) session_id, request_id, request_time, grant_time,
       requested_memory_kb, required_memory_kb, granted_memory_kb,
       used_memory_kb, max_used_memory_kb, wait_time_ms,
       queue_id, wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
         requested_memory_kb DESC;
```

**How to read it:** One large requested grant is not proof of memory pressure. Look for actual queueing, concurrent granted work, and used versus granted memory. A DMV snapshot may miss short-lived grants.

#### SQL Script 05 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 06 — Find active sessions allocating tempdb pages

**Purpose:** Net allocations may fall after a task finishes; take repeat samples during the incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Current tasks, database_id 2 = tempdb.
   Allocation - deallocation is a sampled net measure. */
SELECT TOP (20) session_id, request_id,
       SUM(internal_objects_alloc_page_count -
           internal_objects_dealloc_page_count)/128.0 AS net_internal_mb,
       SUM(user_objects_alloc_page_count -
           user_objects_dealloc_page_count)/128.0 AS net_user_mb
FROM sys.dm_db_task_space_usage WHERE database_id=2
GROUP BY session_id, request_id
ORDER BY net_internal_mb DESC;
```

**How to read it:** Net allocations may fall after a task finishes; take repeat samples during the incident. A larger tempdb footprint might be a normal report materialization, not necessarily a spill.

#### SQL Script 07 — Compare tempdb session allocations

**Purpose:** Interpret session totals alongside active task data; a session may reuse temp structures and counters do not identify one operator or its exact spill cause.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; includes allocations by completed tasks for active sessions. */
SELECT TOP (20) session_id,
  (internal_objects_alloc_page_count-internal_objects_dealloc_page_count)/128.0 AS internal_net_mb,
  (user_objects_alloc_page_count-user_objects_dealloc_page_count)/128.0 AS user_net_mb
FROM sys.dm_db_session_space_usage WHERE database_id=2
ORDER BY internal_net_mb DESC;
```

**How to read it:** Interpret session totals alongside active task data; a session may reuse temp structures and counters do not identify one operator or its exact spill cause.

#### SQL Script 08 — Verify available Extended Events rather than assuming names

**Purpose:** Before drafting an XE session, confirm event availability and capture only the needed query/database.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Engine builds differ. This lists available event names;
   no event session is created by this query. */
SELECT name, description
FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('sort_warning','hash_warning',
               'hash_spill_details','sort_spill_details',
               'memory_grant_updated_by_feedback',
               'memory_grant_feedback_loop_disabled',
               'database_file_size_change')
ORDER BY name;
```

**How to read it:** Before drafting an XE session, confirm event availability and capture only the needed query/database. Unfiltered high-volume tracing may distort the workload and expose sensitive SQL text.

#### SQL Script 09 — Illustrative controlled sort test

**Purpose:** Compare actual Sort properties, the number of input rows, memory grant and tempdb workfiles.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* LAB ONLY; staging with a representative, indexed sample table.
   No schema is created here; do not run against production by default. */
DECLARE @StartDate datetime2(0)='2026-10-01',
        @EndDate datetime2(0)='2026-11-01';
SET STATISTICS IO ON; SET STATISTICS TIME ON;
/*
SELECT OrderID, CustomerID, TotalAmount
FROM dbo.LabSalesOrders
WHERE OrderDate >= @StartDate AND OrderDate < @EndDate
ORDER BY CustomerID, TotalAmount DESC, OrderID;
*/
SET STATISTICS TIME OFF; SET STATISTICS IO OFF;
```

**How to read it:** Compare actual Sort properties, the number of input rows, memory grant and tempdb workfiles. An ORDER BY can be business-critical; an index rewrite must preserve the identical ordering and tie-breaker.

#### SQL Script 10 — Inspect relevant statistics metadata

**Purpose:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; execute in the database containing the target table.
   Replace schema/table and statistic names with actual identifiers. */
SELECT s.name AS stats_name, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter
FROM sys.stats AS s
CROSS APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY sp.last_updated DESC;
```

**How to read it:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices. A recent statistics timestamp alone does not prove appropriate histogram quality.

#### SQL Script 11 — Inspect candidate indexes before a new one

**Purpose:** An index that helps one report may slow writes and other maintenance.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Do not create an index from a hint alone.
   Replace dbo.LabSalesOrders with the actual table name. */
SELECT i.name, i.type_desc, ic.key_ordinal,
       ic.is_included_column, c.name AS column_name
FROM sys.indexes i
JOIN sys.index_columns ic
  ON i.object_id=ic.object_id AND i.index_id=ic.index_id
JOIN sys.columns c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal;
```

**How to read it:** An index that helps one report may slow writes and other maintenance. Evaluate composite key order, filtering, covering, storage and update overhead under realistic concurrency.

#### SQL Script 12 — Measured candidate covering index, disabled

**Purpose:** An index may avoid a sort or lower input reads, but can increase log generation, memory pressure during builds and maintenance.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — STAGING ONLY UNTIL APPROVED.
   Not an instruction to create this index on your system. */
/*
CREATE INDEX IX_LabSalesOrders_DateCustomer
  ON dbo.LabSalesOrders(OrderDate,CustomerID)
  INCLUDE (TotalAmount);
*/
/* Rollback plan: DROP INDEX only if created by approved change and
   no other workload depends on it. Benchmark INSERT/UPDATE/DELETE. */
```

**How to read it:** An index may avoid a sort or lower input reads, but can increase log generation, memory pressure during builds and maintenance. Always compare write amplification and backup/storage costs.

#### SQL Script 13 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| Query hash (illustrative) | Executions | last_spills (pages) | Internal tempdb MB | Actual plan Sort warning |
| --- | --- | --- | --- | --- |
| 0x0A42 | 25 | 480,000 | 4,800 | Yes |
| 0xB104 | 60 | 0 | 12 | No |

**DBA interpretation:** The high spill-page count identifies a statement to inspect, not by itself the operator. The actual Sort warning and workfile growth make sorting the stronger explanation. Confirm whether the number of rows fed to Sort increased and whether a narrow, ordered access path would be cheaper. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_042_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Actual Sort warning plus tempdb internal allocations | Strong sort-spill case | Inspect requested vs used grant and rows entering Sort |
| High `total_spills` without a Sort warning | Could be Hash Match or other operation | Find operator-level warning and query text |
| Sort operator uses memory, zero spill | Sort may still be expensive CPU work | Measure rows, width and necessity |
| Tempdb full without sort warnings | Version store, user objects or logging | Separate consumers using tempdb space DMVs |

#### Worked diagnostic reasoning (illustrative, not verified)

The actual Sort expects 12,000 input rows but handles 2.6 million. A warning shows spilled data and extra passes. The report's `ORDER BY` itself is required, but an outer `DISTINCT` produces a second sort on unnecessarily wide columns. The DBA establishes two independent causes: extra input rows and a plan undergrant. The corrective experiment removes the redundant duplicate-elimination step only after proving its redundancy, and applies a selective date filter before the expensive join.

The first replay lowers internal tempdb allocation and CPU but retains the exact report ordering. The remaining sort may still be legitimate for the business requirement; elimination is not the goal, efficient execution is. If the plan continues spilling, the DBA checks statistics and memory grant feedback before considering a measured index or grant hint.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Temporarily reduce the report's allowed date range only with product-owner approval; a shortened date range changes semantics and must not be silently applied to customer reports. A safer option is to queue nonurgent exports or reduce their concurrency. Save original job frequency and limits for rollback. Do not shrink tempdb in the middle of a spill storm or clear caches to suppress warning messages.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Optimize from inside out: reduce the input cardinality, project only necessary columns before sorting, remove proven redundant distinctness, align useful indexes with filtering and ordering, and refresh targeted statistics where estimates are wrong. Validate whether the optimizer can use ordered access at acceptable lookup/write cost. A wider covering index is not free: it increases insertion cost and storage. Re-run under large/small parameter values to check feedback behavior. A memory grant cap should not be introduced simply to make a plan look tidy.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Record spill events or actual plan warnings per execution, tempdb internal MB allocated, file write stalls, CPU, elapsed, report p95, output row count, sort order and tie-breaking behavior. Include concurrent checkout performance so that a new grant or index is not counted as success while OLTP degrades. An illustrative report drops from 121 seconds to 19 seconds, but that is not a guaranteed improvement.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Report | Report 14 s | Report 121 s | Report 19 s |
| Sort spill | Sort spill 0 MB | Sort spill 4.8 GB | Sort spill 40 MB |
| Checkout p95 | Checkout p95 250 ms | Checkout p95 1.3 s | Checkout p95 265 ms |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

Create a staging `LabSalesOrders` table with skewed customers and amounts. Execute the report with a narrow then broad month range and capture actual plans. Inspect Sort properties, grant and tempdb writes. Compare an early-filter version and a version with a supporting index (DDL only with test approval). Verify ORDER BY stability using a unique OrderID tie-breaker. Challenge: Can a faster query that returns the same rows in a different order be considered correct for a paginated report?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** Sort spill size depends on row count *and* row width. A query returning only a few thousand wide JSON records can be expensive. **False shortcut:** Increasing the grant to eliminate spills can make `RESOURCE_SEMAPHORE` queues worse. **Cross-case route:** Case 043 covers hash spills; Case 046 covers oversized grants; Case 030 covers columnstore analytics.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 043 — Hash Join Spills Cause Sudden Slowdowns {#case-043}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance (use platform-compatible evidence collection).  
**Observed symptom:** A join that previously stayed in memory begins partitioning and spilling to tempdb, stretching analytics from seconds to minutes.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

A regional revenue job completes in 26 seconds most mornings. On the first day of a promotion, it takes over four minutes, and tempdb internal allocations jump. The developer spots a Hash Match join and announces that hash joins are “bad.” The DBA responds: “Hash joins are often the right tool for a large aggregation. We need to find out why this one needed to visit tempdb.”

The large fact table contains orders. The smaller build side is supposed to be a filtered customer dimension, but a new query version joins the full dimension before applying the region condition. A cardinality estimate that expected 60,000 build rows receives 1.8 million. The hash table no longer fits in the expected workspace, causing hash spill partitions and extra I/O. The business team also launched concurrent reports, so memory availability is more constrained. No single clue settles how much each factor contributed.

The DBA captures actual plans and join statistics, then tests an equivalent query with early filtering and an appropriate join predicate. The optimized plan is allowed to remain a Hash Match because it is fast and accurate. A forced nested-loops join would be attractive only in a tiny test dataset; on the full fact table it can be considerably worse. The successful replay reduces spilled pages, physical tempdb I/O and report p95 without inflating grant queues for other requests.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Revenue report | Revenue report 26 s | Revenue report 252 s | Revenue report 32 s |
| Internal workfiles | Internal workfiles 100 MB | Internal workfiles 7.2 GB | Internal workfiles 220 MB |
| Spill warning absent | Spill warning absent | Spill warning present | Spill warning absent |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

A hash join often builds an in-memory hash table from one input and probes it with another. When the build/probe working set cannot be managed within the granted workspace, SQL Server can partition the work to disk, introducing additional tempdb operations. A hash spill is not the same thing as a slow key lookup or an I/O wait caused by fetching base-table pages. Each has a different plan location and set of measurements.

Imagine using a small desk to match invoices to customer files. A few folders fit; a warehouse's worth does not. Splitting every folder into numbered boxes and repeatedly bringing boxes to the desk slows the matching operation. The correct repair might be to bring only the relevant folders or use a better key, not to outlaw matching.

Build-side row estimates and row width matter. Missing join predicates, implicit conversions, duplicate keys, skewed statistics, and parameter-sensitive ranges can affect cardinality or hash size. Actual plan warnings are more reliable for identifying the specific spilling operator than aggregate spill pages alone. Extended Events can add evidence, but verify event availability on the target build and capture selectively.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 043:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** A join that previously stayed in memory begins partitioning and spilling to tempdb, stretching analytics from seconds to minutes. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `ALL` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 043; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 03 — Rank plans by reported spill pages

**Purpose:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. total_spills available on supported engine builds
   (SQL Server 2016 SP2/2017 CU3+, newer versions and Azure). */
SELECT TOP (20) query_hash, execution_count, total_spills,
       last_spills, total_spills*1.0/NULLIF(execution_count,0) AS pages_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
WHERE total_spills > 0 ORDER BY total_spills DESC;
```

**How to read it:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible. Use actual plan warnings and, when required, filtered Extended Events.

#### SQL Script 04 — Inspect pending and granted workspace memory

**Purpose:** One large requested grant is not proof of memory pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; required permission varies by build and service.
   Requested/granted/used values are KB. NULL grant_time can mean waiting. */
SELECT TOP (30) session_id, request_id, request_time, grant_time,
       requested_memory_kb, required_memory_kb, granted_memory_kb,
       used_memory_kb, max_used_memory_kb, wait_time_ms,
       queue_id, wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
         requested_memory_kb DESC;
```

**How to read it:** One large requested grant is not proof of memory pressure. Look for actual queueing, concurrent granted work, and used versus granted memory. A DMV snapshot may miss short-lived grants.

#### SQL Script 05 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 06 — Find active sessions allocating tempdb pages

**Purpose:** Net allocations may fall after a task finishes; take repeat samples during the incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Current tasks, database_id 2 = tempdb.
   Allocation - deallocation is a sampled net measure. */
SELECT TOP (20) session_id, request_id,
       SUM(internal_objects_alloc_page_count -
           internal_objects_dealloc_page_count)/128.0 AS net_internal_mb,
       SUM(user_objects_alloc_page_count -
           user_objects_dealloc_page_count)/128.0 AS net_user_mb
FROM sys.dm_db_task_space_usage WHERE database_id=2
GROUP BY session_id, request_id
ORDER BY net_internal_mb DESC;
```

**How to read it:** Net allocations may fall after a task finishes; take repeat samples during the incident. A larger tempdb footprint might be a normal report materialization, not necessarily a spill.

#### SQL Script 07 — Verify available Extended Events rather than assuming names

**Purpose:** Before drafting an XE session, confirm event availability and capture only the needed query/database.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Engine builds differ. This lists available event names;
   no event session is created by this query. */
SELECT name, description
FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('sort_warning','hash_warning',
               'hash_spill_details','sort_spill_details',
               'memory_grant_updated_by_feedback',
               'memory_grant_feedback_loop_disabled',
               'database_file_size_change')
ORDER BY name;
```

**How to read it:** Before drafting an XE session, confirm event availability and capture only the needed query/database. Unfiltered high-volume tracing may distort the workload and expose sensitive SQL text.

#### SQL Script 08 — Illustrative controlled hash-join test

**Purpose:** Hash joins are often excellent for large inputs.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* LAB ONLY; adapt sample schemas to staging data.
   Query remains commented until representative schema is confirmed. */
/*
SELECT c.RegionID, SUM(o.TotalAmount) AS TotalSales
FROM dbo.LabSalesOrders AS o
JOIN dbo.LabCustomers AS c ON c.CustomerID=o.CustomerID
WHERE o.OrderDate >= @StartDate AND o.OrderDate < @EndDate
GROUP BY c.RegionID;
*/
/* Compare actual plan: Hash Match spill warnings, build-side estimate,
   memory grant, join order, and equality versus residual predicates. */
```

**How to read it:** Hash joins are often excellent for large inputs. The objective is to eliminate unnecessary spilling or excess rows, not to force a nested-loops join universally.

#### SQL Script 09 — Inspect relevant statistics metadata

**Purpose:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; execute in the database containing the target table.
   Replace schema/table and statistic names with actual identifiers. */
SELECT s.name AS stats_name, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter
FROM sys.stats AS s
CROSS APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY sp.last_updated DESC;
```

**How to read it:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices. A recent statistics timestamp alone does not prove appropriate histogram quality.

#### SQL Script 10 — Inspect candidate indexes before a new one

**Purpose:** An index that helps one report may slow writes and other maintenance.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Do not create an index from a hint alone.
   Replace dbo.LabSalesOrders with the actual table name. */
SELECT i.name, i.type_desc, ic.key_ordinal,
       ic.is_included_column, c.name AS column_name
FROM sys.indexes i
JOIN sys.index_columns ic
  ON i.object_id=ic.object_id AND i.index_id=ic.index_id
JOIN sys.columns c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal;
```

**How to read it:** An index that helps one report may slow writes and other maintenance. Evaluate composite key order, filtering, covering, storage and update overhead under realistic concurrency.

#### SQL Script 11 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 12 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| Plan | Estimated build rows | Actual build rows | Spilled pages | Report elapsed |
| --- | --- | --- | --- | --- |
| Original | 60,000 | 1,800,000 | 620,000 | 252 s |
| Rewritten | 180,000 | 190,000 | 8,000 | 32 s |

**DBA interpretation:** A huge build-side estimate/actual mismatch plausibly caused insufficient hash workspace and partitioning. The rewritten plan remains a Hash Match; that is not a defect. Result-set parity and concurrent report throughput decide whether the rewrite is acceptable. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_043_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Hash Match warning plus large internal workfiles | Hash spill plausible | Examine build input, estimated versus actual rows |
| Huge join output without spill warning | Join explosion, not necessarily spill | Check uniqueness and join keys |
| Grant much greater than used, no spill | Overgrant instead | Follow Case 046 |
| Many `RESOURCE_SEMAPHORE` waiters | Concurrency/grant competition | Investigate Case 041 as contributing cause |

#### Worked diagnostic reasoning (illustrative, not verified)

The build side has a selective region predicate outside a subquery that the current plan fails to push to the early stage. The join also receives a wrong row estimate after marketing changed tenant distribution. The DBA proves that a staged rewrite keeps the region filter logically equivalent, does not discard legitimate customers, and reduces rows arriving at the hash operator. Updating targeted stats alone helps some parameter values but not all, so the chosen solution combines corrected query shape with appropriate statistics.

A hash algorithm remains acceptable. In a controlled run, the revised plan still uses Hash Match, but it does so without substantial disk partitioning. We therefore diagnose **excess work and spill**, not “hash join existence.”

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Schedule the analytics job outside the busiest export window or rate-limit only the identified report path after owner approval. Record freshness and billing consequences, how queued jobs will be resumed, and what conditions require restoring the prior schedule. Do not globally force `LOOP JOIN` or disable parallelism based on one expensive plan.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Correct join predicates, trim the build-side dataset, validate uniqueness, reduce projected wide columns and address skewed estimates. Consider a supporting filtered/ordered index only after a replay proves read savings outweigh write cost. Review statistics, parameter ranges, and memory grant feedback across several executions. For a truly massive analytical join, batch-mode and columnstore choices may be more appropriate than row-mode plan hints; see Case 030.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Record build/probe actual versus estimated rows, hash spill warnings, spilled pages, tempdb internal allocations, report CPU and elapsed, and result-set parity by region. Compare other reports and checkout under concurrent load; improvement for one hash operator is insufficient if memory queues or writes regress. Illustrative p95 moves from 252 seconds to 32 seconds with unchanged revenue totals.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Revenue report | Revenue report 26 s | Revenue report 252 s | Revenue report 32 s |
| Internal workfiles | Internal workfiles 100 MB | Internal workfiles 7.2 GB | Internal workfiles 220 MB |
| Spill warning absent | Spill warning absent | Spill warning present | Spill warning absent |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

In a nonproduction clone, make customer region distribution skewed and execute an order-to-customer join for a sparse region and a dominant region. Capture both actual plans. Check the Hash Match build input and workfile warnings. Try a logically equivalent early filter and compare outputs with `EXCEPT` in both directions. Challenge: If replacing Hash Match with Nested Loops removes spill warnings but triples logical reads, what metric decides the winner?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** `total_spills` is a pointer to an investigation, not a verdict on a specific operator. **False shortcut:** Hash joins are not inherently bad, and removing them with hints can hide estimation defects. **Cross-case route:** Case 026 examines skewed joins; Case 042 focuses on Sort spills; Case 047 focuses on feedback instability.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 044 — The Operating System Pressures SQL Server Memory {#case-044}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `SQL,VM` — SQL Server on-premises or on Azure Virtual Machines; OS/host observations require appropriate access.  
**Observed symptom:** Host RAM becomes scarce or SQL Server working set is trimmed while database load is relatively stable.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

A SQL Server VM has been steady for months. At 14:05, page life expectancy drops, physical read activity increases, and users see intermittent pauses. CPU is not extreme, but the application looks sluggish. Operations reports that Windows installed a new antivirus component and a monitoring collector was upgraded earlier that morning. The VM has 64 GB RAM, and someone proposes increasing SQL Server's max memory to 60 GB “so it keeps more cache.”

The DBA asks how much memory the operating system and other processes need. The SQL process has recorded a low-physical-memory notification. Host telemetry shows free RAM falling and hard faults growing when the new collector is active. SQL Server's buffer cache is reacting to pressure, not necessarily leaking. Giving SQL more memory could deprive the OS further and make the entire VM less stable. The DBA coordinates with operations to capture the collector's memory footprint and paging behavior, and tests its effect in a controlled window.

In the teaching incident, the collector is rolled back under the infrastructure team's procedure, and the DBA revisits a previously too-large `max server memory` cap to restore OS headroom. The change is not blindly copied to other servers: the reserve depends on RAM, backup/agent workloads, linked-server components, SQL features and any container or hypervisor constraints. The fix is validated with host-wide free RAM, SQL process memory alerts, read latency, application p95 and memory consumption of the affected agent.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Host available | Host available 11 GB | Host available 0.3 GB | Host available 9 GB |
| App p95 | App p95 340 ms | App p95 3.2 s | App p95 350 ms |
| SQL low-memory flag | SQL low-memory flag 0 | SQL low-memory flag 1 | SQL low-memory flag 0 |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

SQL Server caches data on purpose. High memory utilization is often healthy: unused RAM cannot accelerate disk reads. The problem is not “SQL Server uses lots of RAM”; it is that available memory falls below what the OS and its other services require, forcing paging or memory trimming and disrupting database cache behavior. SQL Server itself can also run low on internal memory, and these cases need separate evidence.

`max server memory` primarily governs engine allocations but does not cap absolutely every allocation made by `sqlservr.exe` or associated out-of-process services. This is why a Task Manager process total may exceed the configured limit. A memory pressure notification from SQL Server is a signal, not proof that SQL was the cause. You need host metrics, process-level allocation, working-set trimming, paging, and the timing of other services' changes.

A practical analogy is a shared apartment. SQL Server occupies most of the rooms to store useful books. That's fine until another tenant starts a large renovation and uses the hallway; the occupants begin constantly shuffling boxes. Evicting books to free the hallway has a cost even if the library itself is functioning normally. Allocating even more rooms to the library will not restore the hallway.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 044:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Host RAM becomes scarce or SQL Server working set is trimmed while database load is relatively stable. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 044; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Check SQL Server process memory pressure flags

**Purpose:** Low-memory flags are useful evidence at collection time.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL process-level signal, not host-wide root cause. */
SELECT physical_memory_in_use_kb / 1024.0 AS sql_physical_mb,
       locked_page_allocations_kb / 1024.0 AS locked_pages_mb,
       process_physical_memory_low, process_virtual_memory_low,
       memory_utilization_percentage
FROM sys.dm_os_process_memory;
```

**How to read it:** Low-memory flags are useful evidence at collection time. A low flag does not tell you which outside process, virtual machine policy or service tier caused the pressure.

#### SQL Script 03 — Inspect OS-visible physical memory pressure

**Purpose:** The OS memory available counter is a point-in-time measurement.  
**Platform:** SQL Server on premises or a VM; not a substitute for host OS metrics in PaaS  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; SQL Server / VM, where host/OS view is exposed.
   Pair with OS monitoring, paging and container/VM limits. */
SELECT total_physical_memory_kb / 1024.0 AS total_ram_mb,
       available_physical_memory_kb / 1024.0 AS available_ram_mb,
       system_memory_state_desc
FROM sys.dm_os_sys_memory;
```

**How to read it:** The OS memory available counter is a point-in-time measurement. Determine whether other services, a VM cap, ballooning, or SQL itself changed before modifying max server memory.

#### SQL Script 04 — Read max/min server memory settings

**Purpose:** `max server memory` covers most engine allocations, not every byte in the SQL Server process.  
**Platform:** SQL Server/VM/MI where server configuration view is available  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Not a recommendation to change configuration. */
SELECT name, value, value_in_use
FROM sys.configurations
WHERE name IN ('max server memory (MB)', 'min server memory (MB)');
```

**How to read it:** `max server memory` covers most engine allocations, not every byte in the SQL Server process. A correct value leaves headroom for OS and non-buffer-pool consumers; never apply a universal percentage without an inventory.

#### SQL Script 05 — Locate engine memory consumers

**Purpose:** A large buffer-pool or cache allocation can be expected.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Memory clerks are engine consumers, not OS process lists. */
SELECT TOP (20) type,
       SUM(pages_kb) / 1024.0 AS pages_mb,
       SUM(virtual_memory_committed_kb) / 1024.0 AS virtual_committed_mb
FROM sys.dm_os_memory_clerks
GROUP BY type ORDER BY pages_mb DESC;
```

**How to read it:** A large buffer-pool or cache allocation can be expected. Compare composition over time, memory targets, process status and external pressure before calling a clerk a leak.

#### SQL Script 06 — Collect memory grant pressure counters

**Purpose:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Instance-wide for SQL Server/VM/MI; Azure SQL DB
   counter visibility may be database-filtered or not exposed. */
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:Memory Manager%'
  AND counter_name IN ('Memory Grants Pending',
                       'Memory Grants Outstanding',
                       'Target Server Memory (KB)',
                       'Total Server Memory (KB)');
```

**How to read it:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident. Collect time-series samples and align with request load.

#### SQL Script 07 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 08 — Find relevant cumulative server waits

**Purpose:** Never infer the current bottleneck from the lifetime totals.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server / VM / MI instance scope.
   CUMULATIVE since start or last explicit reset: compare two samples. */
SELECT wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE','PAGEIOLATCH_SH',
                    'PAGELATCH_UP','PAGELATCH_EX','WRITELOG')
ORDER BY wait_time_ms DESC;
```

**How to read it:** Never infer the current bottleneck from the lifetime totals. Take two snapshots and compute changes over the incident interval; for Azure SQL Database prefer its database-scoped wait view.

#### SQL Script 09 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 10 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 11 — Approved-only max-server-memory example

**Purpose:** Increasing memory may help only when evidence shows constrained SQL memory and OS headroom.  
**Platform:** SQL Server/VM; server-level change, not Azure SQL Database  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — NEVER RUN WITHOUT OS reserve and approval.
   Replace 24576 with a measured value for a specific host. */
/*
EXEC sys.sp_configure N'show advanced options', 1;
RECONFIGURE;
EXEC sys.sp_configure N'max server memory (MB)', 24576;
RECONFIGURE;
*/
/* Rollback: restore the captured previous value_in_use, not a guess. */
```

**How to read it:** Increasing memory may help only when evidence shows constrained SQL memory and OS headroom. If an external application consumes RAM, granting SQL more memory can worsen paging.

#### SQL Script 12 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| Metric | Healthy snapshot | Incident snapshot | Interpretation |
| --- | --- | --- | --- |
| OS available memory | 11 GB | 0.3 GB | Host headroom lost |
| SQL process low-memory flag | 0 | 1 | SQL notified of pressure |
| Other collector resident RAM | 2.5 GB | 16.5 GB | Correlated external growth |

**DBA interpretation:** This three-source correlation supports OS-level pressure from the collector, not a SQL memory leak. It remains a provisional diagnosis until rollback or an isolated OS-level test demonstrates that headroom and application response recover together. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_044_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Host available RAM drops; SQL process low-memory flag rises | External/OS pressure credible | Identify OS process and paging source |
| SQL process high memory but host has headroom | Could be normal data caching | Compare with configured target and memory clerks |
| `RESOURCE_SEMAPHORE` queues with OS RAM available | Execution grant budget pressure | Follow Case 041 |
| Virtual machine ballooning or resource cap | Infrastructure constraint | Collect hypervisor metrics and coordinate capacity |

#### Worked diagnostic reasoning (illustrative, not verified)

The infrastructure engineer finds the new collector holding 14 GB above its previous working set, and the SQL low-memory notification aligns with its launch. The DBA rules out an unusual increase in user sessions, identifies SQL buffer-cache churn and compares the same reporting endpoints from before the rollout. The diagnostic statement is therefore: **host-level memory headroom was reduced by an external workload**. The DBAs still check whether SQL's configured memory target was overly aggressive for that VM. Two contributing conditions can coexist: a new memory consumer and an insufficient OS reserve.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Work with the OS/VM owner to reduce or roll back the proven external memory consumer, or schedule its heavy work outside business peaks. Document process identity, approved memory limit, job owner, stop/start commands handled by operations, effect on security monitoring, and the rollback condition. Never unilaterally disable antivirus or enterprise monitoring. Do not restart SQL Server merely to make Task Manager show lower memory usage.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Establish a sustainable memory budget for SQL Server and all other host consumers: OS kernel, agents, backups, SSIS/SSRS (if colocated), full-text, CLR/external scripts and virtualization reservations where applicable. Adjust max server memory only with a measured target and rollback. Assess Lock Pages in Memory only after proving working-set trimming and ensuring a safe memory cap; LPIM can worsen OS starvation if misused. In Azure VMs, check configured RAM, host policy and memory-optimized VM sizing rather than treating the platform like Azure SQL Database.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Repeat peak-hour transaction mix and background tasks after the change. Measure host RAM available, paging rate, SQL memory pressure flags, SQL target/total memory, physical reads, application p95, backup time and agent health. The illustrative recovery returns application p95 from 3.2 s to 340 ms. It does not assert that page life expectancy must equal a fixed threshold across instances.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Host available | Host available 11 GB | Host available 0.3 GB | Host available 9 GB |
| App p95 | App p95 340 ms | App p95 3.2 s | App p95 350 ms |
| SQL low-memory flag | SQL low-memory flag 0 | SQL low-memory flag 1 | SQL low-memory flag 0 |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

Use a staging VM (never intentionally exhaust production RAM). Capture OS available memory, process low-memory flags and memory clerks. Run a controlled non-SQL memory workload with strict RAM/time limits, then stop it and observe SQL behavior. Test a measured max-memory cap with the OS owner. Challenge: If `sys.dm_os_memory_clerks` reports a large buffer pool but SQL never receives a low-memory notification and the host is healthy, what evidence is still missing before declaring a leak?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** High Task Manager memory for SQL Server is often a sign that caching works. **False shortcut:** Enabling Lock Pages in Memory or raising max server memory without an OS reserve is dangerous. **Cross-case route:** Case 020 covers VM CPU scheduling; Case 045 covers cache composition; Case 041 covers query grant queues.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 045 — Plan Cache Bloat Wastes SQL Server Memory {#case-045}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, on Azure Virtual Machines and Azure SQL Managed Instance. Azure SQL Database is outside this case’s stated platform scope.  
**Observed symptom:** Large SQL plan-cache footprint crowds useful memory or causes recurring compilation even though no single application statement is extremely slow.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

A DBA examines a 96-GB SQL Server instance after frequent physical reads and notices the cache-store footprint grew noticeably after several services were deployed. The support engineer remembers Case 014 and confidently declares an ad hoc SQL flood. The DBA checks. There are many single-use Adhoc plans, but there are also thousands of generated stored-procedure plans created by a multi-tenant deployment. Worse, the instance hosts several separate applications, so clearing the entire plan cache would punish healthy systems to address one suspect.

The incident team traces two distinct populations: an ORM producing one-off literal query strings, and a deployment process creating effectively duplicate module definitions across many tenant schemas. Compilation rates spike at deployment time, but during the afternoon the greater symptom is reduced useful caching. The DBA samples cache distribution and SQL memory clerks, then correlates it with host RAM pressure and Query Store. A high plan cache total by itself is not a memory leak; SQL Server can reclaim cache as needed.

After approved application throttling, developers parameterize the most repetitive statements and consolidate a subset of unnecessary generated SQL modules. The team tests tenant-specific parameter skew so parameterization does not replace cache bloat with one disastrous reused plan. They evaluate `optimize for ad hoc workloads` as a controlled instance-level option only where it helps the measured pattern. No blanket free-procedure-cache command is part of the fix.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Single-use cache | Single-use cache 1.0 GB | Single-use cache 9.4 GB | Single-use cache 1.2 GB |
| Compile rate | Compile rate 80/s | Compile rate 520/s | Compile rate 95/s |
| App p95 | App p95 190 ms | App p95 1.5 s | App p95 215 ms |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

The plan cache stores compiled execution plans and supporting structures so the optimizer can avoid repeating expensive compilation. Every cached plan consumes memory. That is a sensible trade when plans are reused; it is less attractive when most plans execute once and never return. But the cache is managed dynamically, and a large cache footprint does not mean it is unbounded, unreclaimable, or inherently unhealthy.

`CACHESTORE_SQLCP` and `CACHESTORE_OBJCP` represent different cache populations. `sys.dm_exec_cached_plans` shows plan type, size and use count; memory-clerk views offer a wider engine allocation picture. Cached SQL text can contain sensitive parameter literals, so diagnostic exports must be redacted. Ad hoc single-use plans are one cause; generated modules, cache-key differences and other engine caches can also consume significant memory.

Think of a workshop storing templates. Frequently used templates save hours of setup. One-off templates that fill every cabinet may waste space. But throwing away all templates creates a rush to rebuild them the next morning. A cache-clearing “fix” can increase compilation CPU and p95 latency right after the cache is emptied.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 045:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Large SQL plan-cache footprint crowds useful memory or causes recurring compilation even though no single application statement is extremely slow. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM,MI` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 045; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Locate engine memory consumers

**Purpose:** A large buffer-pool or cache allocation can be expected.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Memory clerks are engine consumers, not OS process lists. */
SELECT TOP (20) type,
       SUM(pages_kb) / 1024.0 AS pages_mb,
       SUM(virtual_memory_committed_kb) / 1024.0 AS virtual_committed_mb
FROM sys.dm_os_memory_clerks
GROUP BY type ORDER BY pages_mb DESC;
```

**How to read it:** A large buffer-pool or cache allocation can be expected. Compare composition over time, memory targets, process status and external pressure before calling a clerk a leak.

#### SQL Script 03 — Describe cache use and single-use ad hoc plans

**Purpose:** Single-use count is a clue, not an automatic diagnosis.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Server-wide plan-cache metadata where permitted.
   Do not export full unredacted SQL text into support tickets. */
SELECT objtype, cacheobjtype,
       COUNT_BIG(*) AS plans,
       SUM(CAST(size_in_bytes AS bigint)) / 1048576.0 AS cached_mb,
       SUM(CASE WHEN usecounts = 1 THEN 1 ELSE 0 END) AS single_use
FROM sys.dm_exec_cached_plans
GROUP BY objtype, cacheobjtype
ORDER BY cached_mb DESC;
```

**How to read it:** Single-use count is a clue, not an automatic diagnosis. Compare memory footprint, compilation CPU, query shapes and reuse before enabling instance-wide options or clearing caches.

#### SQL Script 04 — Measure single-use ad hoc plan share

**Purpose:** The single-use cache share should be evaluated against useful reusable plans and buffer pool pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. One cache snapshot; compare under similar workload. */
SELECT COUNT_BIG(*) AS single_use_adhoc_plans,
       SUM(CAST(size_in_bytes AS bigint))/1048576.0 AS cache_mb
FROM sys.dm_exec_cached_plans
WHERE objtype='Adhoc' AND usecounts=1;
```

**How to read it:** The single-use cache share should be evaluated against useful reusable plans and buffer pool pressure. The plan cache is elastic; a large total without symptoms can be perfectly acceptable.

#### SQL Script 05 — Strongly typed parameterization example

**Purpose:** Parameterization can increase reuse and reduce literalized plan proliferation.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* EXAMPLE ONLY: requires the illustrative dbo.LabSalesOrders table.
   The invocation is COMMENTED OUT to prevent accidental production load.
   Correct parameter types must match the source schema. */
/*
DECLARE @Stmt nvarchar(max)=N'
 SELECT OrderID, TotalAmount
 FROM dbo.LabSalesOrders WHERE CustomerID=@CustomerID';
DECLARE @CustomerID int=123;
EXEC sys.sp_executesql @Stmt,
     N'@CustomerID int', @CustomerID=@CustomerID;
*/
```

**How to read it:** Parameterization can increase reuse and reduce literalized plan proliferation. Validate skewed tenants, option settings, SQL injection safety, cache key and statement-result parity before a production release.

#### SQL Script 06 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 07 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 08 — Check SQL Server process memory pressure flags

**Purpose:** Low-memory flags are useful evidence at collection time.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL process-level signal, not host-wide root cause. */
SELECT physical_memory_in_use_kb / 1024.0 AS sql_physical_mb,
       locked_page_allocations_kb / 1024.0 AS locked_pages_mb,
       process_physical_memory_low, process_virtual_memory_low,
       memory_utilization_percentage
FROM sys.dm_os_process_memory;
```

**How to read it:** Low-memory flags are useful evidence at collection time. A low flag does not tell you which outside process, virtual machine policy or service tier caused the pressure.

#### SQL Script 09 — Inspect OS-visible physical memory pressure

**Purpose:** The OS memory available counter is a point-in-time measurement.  
**Platform:** SQL Server on premises or a VM; not a substitute for host OS metrics in PaaS  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; SQL Server / VM, where host/OS view is exposed.
   Pair with OS monitoring, paging and container/VM limits. */
SELECT total_physical_memory_kb / 1024.0 AS total_ram_mb,
       available_physical_memory_kb / 1024.0 AS available_ram_mb,
       system_memory_state_desc
FROM sys.dm_os_sys_memory;
```

**How to read it:** The OS memory available counter is a point-in-time measurement. Determine whether other services, a VM cap, ballooning, or SQL itself changed before modifying max server memory.

#### SQL Script 10 — Collect memory grant pressure counters

**Purpose:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Instance-wide for SQL Server/VM/MI; Azure SQL DB
   counter visibility may be database-filtered or not exposed. */
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:Memory Manager%'
  AND counter_name IN ('Memory Grants Pending',
                       'Memory Grants Outstanding',
                       'Target Server Memory (KB)',
                       'Total Server Memory (KB)');
```

**How to read it:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident. Collect time-series samples and align with request load.

#### SQL Script 11 — Identify running SQL text only when authorized

**Purpose:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL text may contain customer data or secrets.
   Limit collection to approved sessions and redact before export. */
SELECT TOP (10) r.session_id, r.wait_type,
       r.total_elapsed_time AS elapsed_ms,
       LEFT(t.text,1000) AS sample_sql_text
FROM sys.dm_exec_requests r
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch. Use statement offsets or Query Store when exact text is necessary.

#### SQL Script 12 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| Cache category | Plan count | Single-use plans | Cached size |
| --- | --- | --- | --- |
| Adhoc | 1,450,000 | 1,330,000 | 9.4 GB |
| Prepared | 16,000 | 1,200 | 0.9 GB |
| Proc | 28,000 | 4,700 | 2.2 GB |

**DBA interpretation:** A high Adhoc single-use footprint is material, but a large Proc cache also deserves investigation. The cache may be reclaimable; therefore establish whether churn, compilation CPU, memory pressure and business latency track cache growth before introducing a global setting. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_045_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Many single-use Adhoc plans with meaningful MB footprint | Literalized SQL likely | Compare sanitized query patterns and ORM behavior |
| High object-plan cache across tenant schemas | Generated module proliferation | Count modules and deployment configuration |
| Cache large but memory/headroom and throughput healthy | Possibly normal caching | Do not intervene based on size alone |
| High compilation rate without cache growth | Compile behavior problem | Investigate Case 018 as well |

#### Worked diagnostic reasoning (illustrative, not verified)

The instance shows a rising single-use plan share but no sustained `RESOURCE_SEMAPHORE` queue. Host memory headroom is modest and a new module-generation job produces a second identifiable spike. The correct conclusion is nuanced: the application creates avoidable plan variants, which increases memory use and compilation work; it is not proven that every plan-cache megabyte directly caused the slow read. The DBA demonstrates that normalizing literals into typed parameters increases plan reuse and reduces cache growth in a representative test. The new shared plan is then tested across high- and low-cardinality tenant parameter values.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Temporarily reduce the affected report/query-generator rate and pause nonessential schema-generation jobs with the owning teams' approval. Capture memory footprint before the change, and define rollback if requests queue longer or business workflows miss deadlines. Do not run `DBCC FREEPROCCACHE` or restart services merely to make the plan-cache MB chart drop. If testing an instance-level cache policy, document impact on all databases and rollback, and arrange a window.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Use `sp_executesql` with correctly typed parameters in the application path, not string concatenation of values. Review ORM generated text normalization, SET options, object qualification, database context, security implications and tenant skew. Evaluate `optimize for ad hoc workloads` as an instance-wide mitigation only on compatible hosted SQL Server/MI versions; it primarily changes how first-use ad hoc plans are cached and does not retroactively clean every prior plan. Reject a fix if improved reuse creates a severe parameter-sensitive plan regression. Review stored module generation as a separate architecture issue.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Compare plan cache footprint and its single-use share at matching load/uptime, SQL compilations per second via sampled deltas, Query Store CPU and duration, OS headroom, p95 and write throughput. Confirm application statement semantics and parameter types. The fictional single-use footprint falls from 9.4 GB to 1.2 GB over a representative window; no real instance was measured. Do not claim that a one-time cache size decrease proves permanent correction.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Single-use cache | Single-use cache 1.0 GB | Single-use cache 9.4 GB | Single-use cache 1.2 GB |
| Compile rate | Compile rate 80/s | Compile rate 520/s | Compile rate 95/s |
| App p95 | App p95 190 ms | App p95 1.5 s | App p95 215 ms |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

In a staging SQL instance, execute a parameterized read repeatedly using identical query text and typed parameters. Execute a second safe workload consisting of differently literalized queries. Compare `sys.dm_exec_cached_plans` by type and usecount without exporting raw customer values. Test a skewed parameter to see whether a reusable plan is always beneficial. Challenge: How would you distinguish high cache occupancy that helps performance from high cache churn that hurts it?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** Cache-space consumption, compilation CPU and memory pressure are three measurements, not synonyms. **False shortcut:** Clearing cache destroys evidence and may create a compile storm. **Cross-case route:** Case 014 isolates ad hoc literal flooding; Case 018 analyzes recompiles; Case 044 analyzes OS pressure.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 046 — One Query Requests an Enormous Memory Grant {#case-046}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance (use platform-compatible evidence collection).  
**Observed symptom:** An individual analytic request asks for a disproportionate fraction of execution memory and reduces throughput for unrelated users.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

At 08:55 an executive dashboard begins a quarterly export. CPU is only moderately high, but order-entry latency starts climbing. The monitoring screen shows one session with a requested grant of 18 GB and a granted amount of 12 GB. Its peak used memory in a prior run was barely 1.2 GB. The developer says, “We can cap it at 1 GB and call it fixed.” The DBA is not convinced. Memory requested is partly a planning estimate; peak needed varies with parameter choices, row size and concurrency. A cap that is safe for a one-week report can produce a catastrophic spill for a two-year report.

The query performs an aggregation and wide sort after joining invoices to transaction details. An old predicate prevents selective index access and the plan estimates millions more intermediate rows than the final output. Two other concurrent exports are queued on grants. In this teaching example, the DBA captures a representative plan for a narrow range and a broad range, confirming wildly different memory requirements. The business is willing to move the very large export to a scheduled queue as an immediate mitigation; interactive invoicing remains time-critical.

The permanent correction filters and aggregates earlier, narrows the intermediate row, and adjusts the report query/plan design. A query-scoped `MAX_GRANT_PERCENT` is used only in controlled staging trials and discarded when it creates spill warnings. The correct end state is not “every grant is tiny.” It is that each workload obtains a sensible amount of memory and the estate finishes useful business work promptly.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Checkout p95 | Checkout p95 260 ms | Checkout p95 4.9 s | Checkout p95 280 ms |
| Request grant | Request grant 1.5 GB | Request grant 18 GB | Request grant 2.2 GB |
| Grant queue | Grant queue <1 s | Grant queue 19 s | Grant queue 0.4 s |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

A compiled plan estimates how much workspace memory its memory-consuming operators need. The engine may request a grant before running the plan; a request that is grossly oversized can reserve workspace that other concurrent queries would otherwise use. `requested_memory_kb`, `granted_memory_kb`, `used_memory_kb` and `max_used_memory_kb` let the DBA compare intention with actual consumption. However, maximum used is sampled and varies with workload; a single snapshot can understate a different parameter's needs.

An illustration: a meeting organizer reserves a 500-seat hall for an event with 30 people. Other events cannot use the reserved space, even if the organizer needs only a small room. The answer may be to choose the right room, but an equally bad mistake is forcing a 20-person room on an event that sometimes attracts 400 guests. Parameter distribution determines whether a small grant is safely repeatable.

A large requested grant is not the same as a memory leak; it also does not guarantee `RESOURCE_SEMAPHORE` waits. Determine whether it is granted, queued, reused, wasted, or required. An optimizer can overestimate input cardinalities, wide rows, distinctness or sorting work. A final result with 10 rows may still require sorting millions of intermediate rows. Reducing that intermediate work often improves both grant sizing and CPU.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 046:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** An individual analytic request asks for a disproportionate fraction of execution memory and reduces throughput for unrelated users. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `ALL` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 046; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Inspect pending and granted workspace memory

**Purpose:** One large requested grant is not proof of memory pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; required permission varies by build and service.
   Requested/granted/used values are KB. NULL grant_time can mean waiting. */
SELECT TOP (30) session_id, request_id, request_time, grant_time,
       requested_memory_kb, required_memory_kb, granted_memory_kb,
       used_memory_kb, max_used_memory_kb, wait_time_ms,
       queue_id, wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
         requested_memory_kb DESC;
```

**How to read it:** One large requested grant is not proof of memory pressure. Look for actual queueing, concurrent granted work, and used versus granted memory. A DMV snapshot may miss short-lived grants.

#### SQL Script 03 — Inspect cached plans for large memory grants

**Purpose:** Inspect MemoryGrantInfo, cardinality estimates, Sort and Hash Match warnings.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Potentially expensive plan XML retrieval.
   Collect a few active sessions; restrict IDs in real production. */
SELECT TOP (5) mg.session_id, mg.requested_memory_kb,
       mg.granted_memory_kb, mg.max_used_memory_kb,
       qp.query_plan
FROM sys.dm_exec_query_memory_grants AS mg
OUTER APPLY sys.dm_exec_query_plan(mg.plan_handle) AS qp
ORDER BY mg.requested_memory_kb DESC;
```

**How to read it:** Inspect MemoryGrantInfo, cardinality estimates, Sort and Hash Match warnings. Stored/cached plan XML is not necessarily the last actual execution plan; use a representative *actual* plan in staging for row counts and spills.

#### SQL Script 04 — Inspect resource semaphore headroom

**Purpose:** A nonzero waiter_count alongside pending grants points toward workspace-memory queueing.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Resource semaphore budget in KB, sampled in flight.
   Exact permissions and rows differ by engine/service. */
SELECT resource_semaphore_id, target_memory_kb,
       max_target_memory_kb, total_memory_kb, available_memory_kb,
       granted_memory_kb, used_memory_kb, grantee_count, waiter_count
FROM sys.dm_exec_query_resource_semaphores;
```

**How to read it:** A nonzero waiter_count alongside pending grants points toward workspace-memory queueing. Separate this from compile semaphore waits and unrelated OS physical memory pressure.

#### SQL Script 05 — Collect memory grant pressure counters

**Purpose:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Instance-wide for SQL Server/VM/MI; Azure SQL DB
   counter visibility may be database-filtered or not exposed. */
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:Memory Manager%'
  AND counter_name IN ('Memory Grants Pending',
                       'Memory Grants Outstanding',
                       'Target Server Memory (KB)',
                       'Total Server Memory (KB)');
```

**How to read it:** Pending grants indicate contention for query workspace memory, but a single zero reading does not rule out a transient incident. Collect time-series samples and align with request load.

#### SQL Script 06 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 07 — Identify running SQL text only when authorized

**Purpose:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL text may contain customer data or secrets.
   Limit collection to approved sessions and redact before export. */
SELECT TOP (10) r.session_id, r.wait_type,
       r.total_elapsed_time AS elapsed_ms,
       LEFT(t.text,1000) AS sample_sql_text
FROM sys.dm_exec_requests r
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id<>@@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** Confirm the expensive request and parameter distribution; a truncated SQL string can omit the statement within a multi-statement batch. Use statement offsets or Query Store when exact text is necessary.

#### SQL Script 08 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 09 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 10 — Inspect relevant statistics metadata

**Purpose:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; execute in the database containing the target table.
   Replace schema/table and statistic names with actual identifiers. */
SELECT s.name AS stats_name, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter
FROM sys.stats AS s
CROSS APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY sp.last_updated DESC;
```

**How to read it:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices. A recent statistics timestamp alone does not prove appropriate histogram quality.

#### SQL Script 11 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 12 — Rank plans by reported spill pages

**Purpose:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. total_spills available on supported engine builds
   (SQL Server 2016 SP2/2017 CU3+, newer versions and Azure). */
SELECT TOP (20) query_hash, execution_count, total_spills,
       last_spills, total_spills*1.0/NULLIF(execution_count,0) AS pages_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
WHERE total_spills > 0 ORDER BY total_spills DESC;
```

**How to read it:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible. Use actual plan warnings and, when required, filtered Extended Events.

#### SQL Script 13 — Candidate query-scoped memory grant cap, disabled

**Purpose:** A small memory grant can improve concurrency for one oversized query only if it does not create severe spills.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — test in staging first, never blindly cap grants.
   Syntax/eligibility must be validated against the target engine. */
/*
SELECT ...
FROM dbo.LabSalesOrders
WHERE ...
OPTION (MAX_GRANT_PERCENT = 5);
*/
/* A too-small grant can force tempdb spills; remove the hint to rollback. */
```

**How to read it:** A small memory grant can improve concurrency for one oversized query only if it does not create severe spills. Prefer correcting estimates and query shape before applying a grant ceiling.

#### SQL Script 14 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| session_id | Requested MB | Granted MB | Peak used MB | Grant wait |
| --- | --- | --- | --- | --- |
| 77 | 18,432 | 12,288 | 1,180 | No |
| 82 | 1,024 | NULL | NULL | Yes |
| 85 | 1,024 | NULL | NULL | Yes |

**DBA interpretation:** The oversized request appears to crowd other concurrent grant consumers, but one narrow-range peak-use reading cannot justify a fixed low cap for every report. Compare broad and narrow parameter executions plus actual Sort/Hash operator requirements. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_046_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Huge grant; peak used tiny across matched executions | Likely overestimation/overgrant | Inspect actual row counts and memory-heavy operators |
| Huge grant and high peak use | Likely genuinely large operation | Plan partitioning, incremental aggregation and scheduling |
| Large grant, concurrency unaffected | No demonstrated system incident | Avoid premature tuning based only on MB |
| Lower grant triggers spill warnings | Unsafe cap | Remove hint and fix query estimates |

#### Worked diagnostic reasoning (illustrative, not verified)

The report's join is estimated to produce 24 million rows, but an early tenant/date filter actually yields only 580,000. The final output is 1,200 groups; its small size is not the explanation, since it follows expensive intermediate aggregation. The DBA identifies a misplaced filter and multiple unnecessary wide columns in a staging plan. For a 30-day report, a smaller grant is safe. For the annual report, the same limit causes tempdb spills. The root cause is a poor query shape and cardinality estimate, made user-visible by concurrent execution.

The teaching diagnosis emphasizes **range-specific memory demand**. A report's maximum grant is a symptom of the plan and parameters, not a universal target to clamp. The DBA evaluates whether separate report modes are justified by genuine business cardinality differences.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Move approved noncritical exports to a capacity-managed queue, with maximum concurrency and cancellation rules. Document what users will see, expected report delays, who owns the queue and exact criteria for reverting the throttle. A query-level grant cap may be a temporary last resort only after tests show no unacceptable spills for representative parameters. Never cap all queries or change `max server memory` in response to one offending request without broader evidence.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Refactor the report so predicates reduce rows before wide joins; return only required columns; consider partial aggregation or a suitable filtered index after read/write benchmarking. Correct the statistics and parameter types that led to exaggerated estimates. If the report legitimately requires large grants, schedule or split it rather than requiring the OLTP estate to absorb unlimited concurrency. Remove temporary query hints and confirm stability under both small and large inputs.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Compare requested/granted/max-used memory distributions, grant queue time, tempdb spills, CPU, query p95, OLTP p95 and completed exports per hour. Verify invoice totals and tenant boundaries after SQL changes; large grants are often attached to complex aggregations where a join rewrite can accidentally duplicate totals. Illustrative checkout p95 returns from 4.9 seconds to 280 ms without reducing large export accuracy.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Checkout p95 | Checkout p95 260 ms | Checkout p95 4.9 s | Checkout p95 280 ms |
| Request grant | Request grant 1.5 GB | Request grant 18 GB | Request grant 2.2 GB |
| Grant queue | Grant queue <1 s | Grant queue 19 s | Grant queue 0.4 s |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

Using staging data with small and dominant customers, run the same report for 7-day and 365-day ranges. Capture actual plans and memory grants across repeated executions. Test a query rewrite that filters before aggregation and a separate experiment with a memory cap, both under controlled concurrent load. Check for spills and checksum outputs. Challenge: Why is a 1-GB cap not safe merely because the last execution used 900 MB?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** The maximum-used-to-granted ratio must be measured across the workload, not one lucky request. **False shortcut:** A small result set does not imply low intermediate memory demand. **Cross-case route:** Case 041 describes grant queues and Case 047 describes unstable feedback.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 047 — Memory Grant Feedback Does Not Stabilize Performance {#case-047}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** E (qualitative editorial estimate)  
**Applies to:** `SQL,VM,DB,MI` — SQL Server on-premises, SQL Server on Azure Virtual Machines, Azure SQL Database, Azure SQL Managed Instance.  
**Observed symptom:** Repeated executions alternate between overgrant and spills despite memory grant feedback being enabled.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

The regional sales report produces confusing performance graphs. A small-region execution is fast but reserves far more memory than it needs. A large-region execution then spills to tempdb. Later runs repeat the pattern, sometimes faster and sometimes much worse. A developer assumes memory grant feedback is broken because `sys.database_scoped_configurations` says the relevant settings are ON. The DBA asks a better question: “Is one reusable plan trying to serve radically different row counts, and does the current engine support persistent percentile feedback?”

The team verifies SQL Server build, database compatibility, Query Store READ_WRITE state, and the recorded grant-feedback status. The original SQL Server 2019 test estate has plan-cache-only row-mode feedback. Another environment uses SQL Server 2022 with Query Store and percentile/persistence behavior; its results are steadier. That comparison is interesting but not a guarantee that feedback solves every parameter-sensitive report. Some plans are frequently recompiled; such executions do not benefit from ordinary cached-plan feedback. One report uses a deliberately added `OPTION (RECOMPILE)` that prevents reuse, making the discussion about feedback on that plan moot.

The diagnosis focuses on actual execution rows and parameter distribution. The permanent solution separates truly different report shapes or corrects row estimates, while keeping feedback enabled where it helps. The team tests selected changes across a repeatable sequence of small, medium, large and small parameters, instead of comparing only the second execution with the first.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Small/large p95 | Small/large p95 0.4/3 s | Small/large p95 1/29 s | Small/large p95 0.5/4 s |
| Grant stable per cohort | Grant stable per cohort | Grant oscillating | Grant stable per cohort |
| Repeated spill low | Repeated spill low | Spill 2.1 GB | Spill 80 MB |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

Memory grant feedback learns from prior executions and adjusts subsequent workspace grants when a cached plan is reused. SQL Server 2017 introduced batch-mode feedback (compatibility level 140+), SQL Server 2019 added row-mode feedback (level 150+), and SQL Server 2022 introduced persistence and a percentile algorithm through Query Store at level 140+ when Query Store is READ_WRITE. Azure SQL Database and Managed Instance have their own support and update-policy details. A database configuration value of ON is a prerequisite, not proof that one query was successfully adjusted.

Imagine using the last restaurant guest count to set tomorrow's dining-room capacity. Yesterday's dinner had ten guests; tonight's conference has 400. If attendance alternates between tiny and huge, a last-result rule constantly overreacts. Percentile feedback considers a history of executions to reduce such oscillation, but it still cannot make every possible query parameter distribution optimal.

Feedback can stop adjusting when requirements oscillate, and it can be lost after plan cache eviction on older engines. Persistence requires Query Store READ_WRITE and supported engine behavior. A plan with `OPTION (RECOMPILE)` is not a normal candidate for cached-plan feedback. The right remedy could be changing the query, using parameter-sensitive plans, splitting report modes or correcting statistics—not disabling feedback for an entire database because one statement behaves badly.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 047:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Repeated executions alternate between overgrant and spills despite memory grant feedback being enabled. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM,DB,MI` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 047; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Check memory grant feedback feature settings

**Purpose:** Feedback persistence and percentile behavior require the right engine version and Query Store state; the Query Store being ON does not always mean READ_WRITE.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected user database. Some settings exist only
   on newer engines/compatibility levels. */
SELECT name, value, value_for_secondary
FROM sys.database_scoped_configurations
WHERE name LIKE '%MEMORY_GRANT%'
ORDER BY name;
SELECT actual_state_desc, desired_state_desc,
       readonly_reason
FROM sys.database_query_store_options;
```

**How to read it:** Feedback persistence and percentile behavior require the right engine version and Query Store state; the Query Store being ON does not always mean READ_WRITE. Check compatibility and plan behavior before making changes.

#### SQL Script 03 — Inspect persistent Query Store plan feedback

**Purpose:** The view is only available on supported versions and an empty result is not by itself evidence of a defect.  
**Platform:** SQL Server 2022+ and supported Azure SQL services; feature gate mandatory  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL Server 2022+ / supported Azure services.
   Requires Query Store and suitable database performance state permission. */
SELECT TOP (50) plan_id, feature_desc, state_desc,
       last_updated_time, feedback_data
FROM sys.query_store_plan_feedback
WHERE feature_desc='Memory Grant Feedback'
ORDER BY last_updated_time DESC;
```

**How to read it:** The view is only available on supported versions and an empty result is not by itself evidence of a defect. Review individual query plans, compatibility, Query Store state, and prior executions.

#### SQL Script 04 — Verify available Extended Events rather than assuming names

**Purpose:** Before drafting an XE session, confirm event availability and capture only the needed query/database.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Engine builds differ. This lists available event names;
   no event session is created by this query. */
SELECT name, description
FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('sort_warning','hash_warning',
               'hash_spill_details','sort_spill_details',
               'memory_grant_updated_by_feedback',
               'memory_grant_feedback_loop_disabled',
               'database_file_size_change')
ORDER BY name;
```

**How to read it:** Before drafting an XE session, confirm event availability and capture only the needed query/database. Unfiltered high-volume tracing may distort the workload and expose sensitive SQL text.

#### SQL Script 05 — Controlled parameter-variation test statement

**Purpose:** Test repeated S–L–S–L parameter order under the same cached statement text.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* LAB ONLY. Commented because example schema may not exist.
   Reuse the same parameterized statement for small and large tenants. */
/*
DECLARE @Stmt nvarchar(max)=N'
 SELECT CustomerID, SUM(TotalAmount) AS NetSales
 FROM dbo.LabSalesOrders WHERE CustomerID=@CustomerID
 GROUP BY CustomerID ORDER BY NetSales DESC';
EXEC sys.sp_executesql @Stmt, N'@CustomerID int', @CustomerID=12;
EXEC sys.sp_executesql @Stmt, N'@CustomerID int', @CustomerID=98765;
*/
```

**How to read it:** Test repeated S–L–S–L parameter order under the same cached statement text. Compare actual memory grant feedback properties and row distributions; two isolated executions are insufficient to claim stability.

#### SQL Script 06 — Inspect pending and granted workspace memory

**Purpose:** One large requested grant is not proof of memory pressure.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; required permission varies by build and service.
   Requested/granted/used values are KB. NULL grant_time can mean waiting. */
SELECT TOP (30) session_id, request_id, request_time, grant_time,
       requested_memory_kb, required_memory_kb, granted_memory_kb,
       used_memory_kb, max_used_memory_kb, wait_time_ms,
       queue_id, wait_order
FROM sys.dm_exec_query_memory_grants
ORDER BY CASE WHEN grant_time IS NULL THEN 0 ELSE 1 END,
         requested_memory_kb DESC;
```

**How to read it:** One large requested grant is not proof of memory pressure. Look for actual queueing, concurrent granted work, and used versus granted memory. A DMV snapshot may miss short-lived grants.

#### SQL Script 07 — Query Store weighted duration and CPU by interval

**Purpose:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone.  
**Platform:** All platforms with Query Store enabled; database scoped  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, affected database. Query Store must be enabled and
   capture the statement. Runtime avg_* units are microseconds. */
SELECT TOP (25) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       SUM(rs.avg_cpu_time*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_cpu_ms,
       SUM(rs.avg_duration*rs.count_executions)/
         NULLIF(SUM(rs.count_executions),0)/1000.0 AS weighted_elapsed_ms
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-4,SYSUTCDATETIME())
GROUP BY q.query_id,p.plan_id
ORDER BY weighted_cpu_ms DESC;
```

**How to read it:** The example uses UTC for a quick recent-window filter; Query Store interval times are datetimeoffset and must be aligned with the estate time zone. Query Store may coalesce intervals; inspect individual interval records for spikes.

#### SQL Script 08 — Find high-read, high-CPU cached statements

**Purpose:** Plan-cache rows disappear when plans are evicted.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Plan-cache aggregate, not a historical incident log.
   Worker time is microseconds; divide by 1,000 for ms. */
SELECT TOP (20) query_hash, execution_count,
       total_worker_time/1000.0 AS total_cpu_ms,
       total_logical_reads,
       total_logical_reads*1.0/NULLIF(execution_count,0) AS reads_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;
```

**How to read it:** Plan-cache rows disappear when plans are evicted. Confirm the time window with Query Store and application monitoring, and do not confuse cumulative worker time with wall-clock elapsed time.

#### SQL Script 09 — Rank plans by reported spill pages

**Purpose:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. total_spills available on supported engine builds
   (SQL Server 2016 SP2/2017 CU3+, newer versions and Azure). */
SELECT TOP (20) query_hash, execution_count, total_spills,
       last_spills, total_spills*1.0/NULLIF(execution_count,0) AS pages_per_execution,
       last_execution_time
FROM sys.dm_exec_query_stats
WHERE total_spills > 0 ORDER BY total_spills DESC;
```

**How to read it:** This identifies statements that spilled, but the aggregate alone cannot identify whether a sort, hash join or another operator was responsible. Use actual plan warnings and, when required, filtered Extended Events.

#### SQL Script 10 — Inspect relevant statistics metadata

**Purpose:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; execute in the database containing the target table.
   Replace schema/table and statistic names with actual identifiers. */
SELECT s.name AS stats_name, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter
FROM sys.stats AS s
CROSS APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=OBJECT_ID(N'dbo.LabSalesOrders')
ORDER BY sp.last_updated DESC;
```

**How to read it:** Unrepresentative statistics can misestimate Sort/Hash input cardinality, creating poor grant choices. A recent statistics timestamp alone does not prove appropriate histogram quality.

#### SQL Script 11 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### SQL Script 12 — Candidate query-level feedback experiment, disabled

**Purpose:** Use a query-scoped hint only to isolate a feedback problem.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* LAB/CHANGE TEMPLATE — supported builds only.
   Do not disable memory grant feedback globally without evidence. */
/*
SELECT ...
FROM dbo.LabSalesOrders
WHERE ...
OPTION (USE HINT('DISABLE_ROW_MODE_MEMORY_GRANT_FEEDBACK'));
*/
/* Roll back by removing the hint; test batch mode separately. */
```

**How to read it:** Use a query-scoped hint only to isolate a feedback problem. If parameter distribution is the true problem, stable query-specific plans or selective rewrites may work better than suppressing feedback.

#### Example diagnostic output — fictional training data

| Plan ID | Feature | Feedback state | Parameter group | Observed grant |
| --- | --- | --- | --- | --- |
| 701 | Memory Grant Feedback | FEEDBACK_VALID | Small | 70 MB |
| 701 | Memory Grant Feedback | FEEDBACK_INVALID | Large | oscillating |
| 705 | Memory Grant Feedback | FEEDBACK_VALID | Mixed | steady-ish |

**DBA interpretation:** The states are illustrative catalog values. The parameter cohorts and memory-use descriptions would be joined from a separate staged execution log: Query Store feedback rows do not capture per-execution parameter values. Interpret each plan and its exact feedback state on the target engine. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_047_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Plan feedback reports adjusting or stable | Learning occurs | Test parameter variation and wait consequences |
| Feedback loop disabled event | Oscillating demand likely | Investigate parameter sensitivity and plan choice |
| Query Store READ_ONLY or OFF | Persistence unavailable | Repair Query Store state before judging persistence |
| Repeated `OPTION (RECOMPILE)` | Plan reuse absent | Evaluate whether recompilation is intentional |
| Small and large executions need opposite grants | Parameter-sensitive workload | Consider separate plan shapes/workload segmentation |

#### Worked diagnostic reasoning (illustrative, not verified)

A sequence of small, large, small, large reports produces alternating requirements in the fictional staging data. In the older environment, the same plan repeatedly adjusts and eventually ceases useful feedback. In the newer environment, percentile feedback reduces the worst oscillation when Query Store is READ_WRITE, but the report still processes more rows than it needs for some regions. There is no contradiction: a feedback feature can compensate for imperfect estimates without curing poor query shape.

The DBA confirms the actual plan's `MemoryGrantInfo` and feedback status, filters Extended Events to the relevant statement, then checks `sys.query_store_plan_feedback` only on supported 2022+/Azure targets. A missing feedback row can mean the plan was ineligible, the feature had no recommendation, or data was not persisted. It does not prove a software defect.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Temporarily schedule the large-region exports away from peak hours and limit only the known problematic call path if approvals allow. Record report freshness, owner, and rollback if sales reports miss their SLA. Do not flip multiple database-scoped feedback settings during production without an A/B baseline. A query-level disable hint is a test tool when a specific feedback behavior is proven harmful, not the default answer.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

First fix avoidable row-estimate errors, inappropriate parameter typing, wide intermediate projections and unnecessary sort/hash work. Where distinct parameter populations genuinely need different plans, test supported parameter-sensitive optimization or separate query shapes. On supported SQL Server 2022+/Azure systems, ensure Query Store is READ_WRITE for persistence and percentile behavior, and confirm the database compatibility gate. Retain a version-specific decision: older servers may benefit from a stable known-good plan or query rewrite but cannot rely on persistence.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Run a controlled execution matrix: S → L → S → L, repeat multiple times, then vary concurrency. Measure requested, granted and maximum-used memory, spills, Query Store feedback status, p95 per parameter group, and aggregate throughput. Include plan cache eviction as a nonproduction-only test; never clear production cache to verify persistence. Correct totals for all report parameter sets are mandatory.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Small/large p95 | Small/large p95 0.4/3 s | Small/large p95 1/29 s | Small/large p95 0.5/4 s |
| Grant stable per cohort | Grant stable per cohort | Grant oscillating | Grant stable per cohort |
| Repeated spill low | Repeated spill low | Spill 2.1 GB | Spill 80 MB |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

In a SQL Server 2022+ staging database with Query Store READ_WRITE, execute the same parameterized report across small and large tenants. Save every execution's actual plan and memory grant warning. Inspect Query Store feedback rows where supported. Repeat with a separate statement using `OPTION (RECOMPILE)` and explain why expectations differ. Challenge: If feedback is stable for small tenants but large-tenant p95 still violates the SLA, does the problem require a larger grant or a different plan?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** Do not write “feedback ON therefore performance stable” in an incident report. **False shortcut:** Clearing caches can erase the very behavior you're trying to study. **Cross-case route:** Case 025 addresses parameter-sensitive plans, Case 046 oversized grants, and Case 042/043 actual spill causes.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 048 — tempdb Allocation Latches Limit Throughput {#case-048}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, on Azure Virtual Machines and Azure SQL Managed Instance. Azure SQL Database is outside this case’s stated platform scope.  
**Observed symptom:** Under concurrency, temporary-object allocation causes repeated in-memory latches on tempdb PFS/GAM/SGAM pages.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

The checkout service receives a seasonal surge. Every request creates a small temporary work table, inserts a few rows, then drops the table. At low concurrency, each request finishes in milliseconds. At 750 concurrent requests, throughput stops increasing even though the storage disks are relatively quiet. A dashboard shows `PAGELATCH_UP` and `PAGELATCH_EX` waits on database ID 2. The infrastructure engineer says the tempdb volume needs higher IOPS. The DBA checks the wait name carefully: `PAGELATCH`, not `PAGEIOLATCH`.

The waiting resource points to allocation-map pages. All tempdb data files are concentrated on one file, and its growth settings are inconsistent with the intended design. SQL Server must serialize updates to shared allocation structures when creating and dropping temporary objects. Faster storage may do almost nothing if the latch is an in-memory coordination point.

The DBA identifies the hottest request pattern, compares tempdb file layout against recommendations, and tests balanced additional files plus application temp-object reuse in staging. The team does not instantly add one file per CPU or modify tempdb while other critical maintenance runs. After approval and a staged rollout, a measured multi-file layout and more efficient temporary object lifetime improve peak throughput. The root cause remains specific to allocation-map contention, not every temporary table or every PAGELATCH wait.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Orders/min | Orders/min 11,800 | Orders/min 6,800 | Orders/min 11,500 |
| PAGELATCH waits low | PAGELATCH waits low | PAGELATCH waits high | PAGELATCH waits low |
| p95 | p95 190 ms | p95 2.4 s | p95 240 ms |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

An allocation bitmap page tracks which tempdb extents/pages are available or assigned. SQL Server needs brief in-memory latches to update structures such as PFS, GAM and SGAM. At extremely high concurrent allocation rates, many workers compete for those short latches. A latch is an internal in-memory synchronization primitive, unlike transaction locks protecting user rows; `PAGELATCH` does not imply slow disk reads.

Imagine a massive warehouse where one clerk assigns storage shelves. Even if the forklifts are fast, 400 workers queue to request a shelf assignment. Adding forklifts cannot remove the line at the clerk's desk. Distributing allocations among properly configured data files gives workers more allocation points, but an excessive file count adds management cost and may not help beyond measured need.

The exact page type matters. A tempdb wait on a PFS page suggests allocation-map activity; a tempdb wait on a system-table page suggests metadata contention and points toward Case 050. On newer supported builds, `sys.dm_db_page_info` helps classify a page. On older versions, use documented resource-page patterns and engine-specific diagnostics. In Azure SQL Database file layout is service-managed, so copying an on-prem file-creation recipe is inappropriate; this case's listed applicability is SQL/VM/MI.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 048:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Under concurrency, temporary-object allocation causes repeated in-memory latches on tempdb PFS/GAM/SGAM pages. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM,MI` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 048; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 03 — Locate active tempdb PAGELATCH waiters

**Purpose:** Tempdb PAGELATCH waits indicate an in-memory latch, not slow storage PAGEIOLATCH.  
**Platform:** SQL Server/VM/MI; Azure SQL Database requires supported database-scoped alternatives  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, server-side scope and permissions required.
   database_id 2 denotes tempdb; waits are a point-in-time sample. */
SELECT TOP (40) wt.session_id, wt.wait_type,
       wt.wait_duration_ms, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.wait_type LIKE 'PAGELATCH[_]%'
  AND wt.resource_description LIKE '2:%'
ORDER BY wt.wait_duration_ms DESC;
```

**How to read it:** Tempdb PAGELATCH waits indicate an in-memory latch, not slow storage PAGEIOLATCH. Classify the target page (allocation bitmap versus metadata system table) before choosing a correction.

#### SQL Script 04 — Classify tempdb page resources on supported builds

**Purpose:** PFS/GAM/SGAM allocation-map pages differ from tempdb catalog pages.  
**Platform:** SQL Server 2019+ SQL Server/VM/MI where function is supported  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL Server 2019+ sys.dm_db_page_info.
   Sample illustration: replace page coordinates from actual wait.
   NOT a claim page 1:1 is your bottleneck. */
SELECT database_id, file_id, page_id, page_type_desc,
       object_id, index_id
FROM sys.dm_db_page_info(2,1,1,'LIMITED');
```

**How to read it:** PFS/GAM/SGAM allocation-map pages differ from tempdb catalog pages. Verify the **actual** wait resource, file and page; metadata latches require a different investigation from allocation latches.

#### SQL Script 05 — Inspect tempdb file sizes and growth policy

**Purpose:** Capture file count, balance, allocated size, autogrowth units and available storage.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. sys.master_files is server/instance-scoped.
   growth is 8-KB pages unless is_percent_growth=1. */
SELECT name, type_desc, size*8.0/1024 AS size_mb,
       growth, is_percent_growth, max_size,
       physical_name
FROM sys.master_files WHERE database_id=2
ORDER BY type_desc, file_id;
```

**How to read it:** Capture file count, balance, allocated size, autogrowth units and available storage. `size_mb` represents current allocated file size, not currently used pages.

#### SQL Script 06 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 07 — Find active sessions allocating tempdb pages

**Purpose:** Net allocations may fall after a task finishes; take repeat samples during the incident.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Current tasks, database_id 2 = tempdb.
   Allocation - deallocation is a sampled net measure. */
SELECT TOP (20) session_id, request_id,
       SUM(internal_objects_alloc_page_count -
           internal_objects_dealloc_page_count)/128.0 AS net_internal_mb,
       SUM(user_objects_alloc_page_count -
           user_objects_dealloc_page_count)/128.0 AS net_user_mb
FROM sys.dm_db_task_space_usage WHERE database_id=2
GROUP BY session_id, request_id
ORDER BY net_internal_mb DESC;
```

**How to read it:** Net allocations may fall after a task finishes; take repeat samples during the incident. A larger tempdb footprint might be a normal report materialization, not necessarily a spill.

#### SQL Script 08 — Representative app activity by session

**Purpose:** The number of connections alone does not show allocation contention.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; server visibility required for other sessions.
   Inspect approved application identity before requesting throttling. */
SELECT TOP (30) s.program_name, s.host_name,
       COUNT(*) AS sessions, SUM(s.open_transaction_count) AS open_transactions
FROM sys.dm_exec_sessions AS s
WHERE s.is_user_process=1
GROUP BY s.program_name,s.host_name
ORDER BY sessions DESC;
```

**How to read it:** The number of connections alone does not show allocation contention. Combine session identity with top SQL statements, #temp creation counts, and latch sampling during peak load.

#### SQL Script 09 — Compare tempdb file I/O and stalls

**Purpose:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions.  
**Platform:** SQL Server/VM/MI; PaaS I/O visibility and storage policy differ  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server/VM/MI. Counters cumulative since SQL start;
   take two timed samples for latency and throughput rates. */
SELECT mf.name, mf.type_desc, vfs.num_of_reads, vfs.num_of_writes,
       vfs.io_stall_read_ms, vfs.io_stall_write_ms,
       vfs.num_of_bytes_read, vfs.num_of_bytes_written
FROM sys.dm_io_virtual_file_stats(2,NULL) AS vfs
JOIN sys.master_files AS mf
  ON mf.database_id=vfs.database_id AND mf.file_id=vfs.file_id
ORDER BY mf.file_id;
```

**How to read it:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions. A fast storage subsystem cannot solve a latch hotspot; a larger file cannot solve a wasteful sort.

#### SQL Script 10 — Find relevant cumulative server waits

**Purpose:** Never infer the current bottleneck from the lifetime totals.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server / VM / MI instance scope.
   CUMULATIVE since start or last explicit reset: compare two samples. */
SELECT wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE','PAGEIOLATCH_SH',
                    'PAGELATCH_UP','PAGELATCH_EX','WRITELOG')
ORDER BY wait_time_ms DESC;
```

**How to read it:** Never infer the current bottleneck from the lifetime totals. Take two snapshots and compute changes over the incident interval; for Azure SQL Database prefer its database-scoped wait view.

#### SQL Script 11 — Controlled tempdb multiple-data-file template

**Purpose:** Multiple equally sized tempdb data files can help allocation-map hotspots; choose a balanced initial count and monitor rather than adding an unlimited number of files.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — INTENTIONALLY COMMENTED OUT.
   SQL Server/VM/MI only where file management is supported.
   Use actual file paths, equal sizes/growth, storage capacity and approvals. */
/*
ALTER DATABASE tempdb ADD FILE
 (NAME=N'tempdev2', FILENAME=N'<approved_path>/tempdev2.ndf',
  SIZE=1024MB, FILEGROWTH=256MB);
*/
/* Rollback removing a file requires draining and operational planning;
   merely reverting SQL text does not remove the file. */
```

**How to read it:** Multiple equally sized tempdb data files can help allocation-map hotspots; choose a balanced initial count and monitor rather than adding an unlimited number of files.

#### SQL Script 12 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| session_id | wait_type | resource_description | Classified page | Context |
| --- | --- | --- | --- | --- |
| 155 | PAGELATCH_UP | 2:1:1 | PFS | allocation |
| 172 | PAGELATCH_EX | 2:2:3 | SGAM | allocation |
| 181 | PAGEIOLATCH_SH | 2:1:45002 | ordinary data I/O | different bottleneck |

**DBA interpretation:** The first two resource strings refer to allocation-map pages in tempdb; the third is a different I/O wait type and should not be combined with the PAGELATCH diagnosis. Confirm page classification on the actual build and correlate with temporary object allocation rates. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_048_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| `PAGELATCH_%` wait on tempdb PFS/GAM/SGAM | Allocation contention probable | Classify page and measure allocation churn |
| `PAGEIOLATCH_%` wait | Storage/read path, not allocation latch | Investigate Case 051 |
| Tempdb system-table pages hot | Metadata contention | Follow Case 050 |
| Large tempdb writes with no allocation latches | Spills, logging or storage | Investigate Cases 042,043,049 |

#### Worked diagnostic reasoning (illustrative, not verified)

Repeated short tasks show `2:file:page` waits on allocation-map page types, and the task allocation counters rise in lockstep with checkout concurrency. There is no comparable spike in file I/O stall deltas. The current instance has only one large tempdb data file; because the allocation hot spot is a PFS page, balanced additional files are a plausible lever. The DBA also finds the application creates a brand-new #temp table in an inner loop rather than reusing a table across a batch. This is a workload-level contributor.

The investigation does not assume that an eight-file layout is optimal simply because a machine has eight or more logical CPUs. The team tests an initial balanced layout with a modest count and scales based on wait/throughput evidence.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Reduce the peak-time frequency of one verified temporary-object-heavy endpoint or batch only with owner approval. Record rate limit, expected business delay, restore procedure and alarm thresholds. Do not restart SQL Server or change isolation level to address allocation latches. If an approved tempdb file layout change is required, coordinate storage capacity, paths, file growth, backup/restart implications and an operational rollback.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Use a supported, balanced tempdb data-file design: equally sized files with consistent growth, sufficient preallocated capacity and validated storage headroom. Change the application to reuse temp structures or avoid unnecessary create/drop cycles when semantically safe. Compare plans to ensure a rewrite has not simply moved work into expensive table variables. On SQL Server/VM, file management is in the operator's control; on Managed Instance use only documented supported file-management options for that service. Retest every configuration under measured concurrency.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Compare interval PAGELATCH waits, number of waiting sessions, checkout throughput, CPU, file I/O latencies, tempdb free space, app p95 and log growth. Verify data correctness and temporary-object cleanup. Fictional throughput increases from 6,800 to 11,500 orders per minute while p95 falls below 500 ms; such numbers are illustrations, not expected results for a given file count.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Orders/min | Orders/min 11,800 | Orders/min 6,800 | Orders/min 11,500 |
| PAGELATCH waits low | PAGELATCH waits low | PAGELATCH waits high | PAGELATCH waits low |
| p95 | p95 190 ms | p95 2.4 s | p95 240 ms |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

On a nonproduction SQL Server instance, run many concurrent short batches creating/dropping a tiny #temp table; keep iteration counts and worker limits bounded. Capture tempdb PAGELATCH resources, file layout and throughput. Test an approved multi-file layout and an application batching rewrite separately. Challenge: If adding tempdb files lowers PAGELATCH waits but causes extra disk stalls and no p95 improvement, what does the evidence say about the fix?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** `PAGELATCH` is an in-memory bottleneck; `PAGEIOLATCH` is typically waiting for data-page I/O. **False shortcut:** Do not equate every tempdb PAGELATCH with allocation-map contention. **Cross-case route:** Case 050 is metadata contention; Case 037 is last-page insert contention in a user index.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 049 — tempdb Log Growth Interrupts Batch Processing {#case-049}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, on Azure Virtual Machines and Azure SQL Managed Instance. Azure SQL Database is outside this case’s stated platform scope.  
**Observed symptom:** Batch transactions trigger tempdb log growth or prolonged log reuse constraints, interrupting otherwise steady processing.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

At 01:20 a nightly reconciliation batch begins normally. At 01:31 it pauses for tens of seconds, then resumes, repeating several times. CPU is ordinary and the tempdb data files have adequate free pages. Operations notices the tempdb transaction log growing in chunks on a busy volume. A developer asks whether tempdb should be shrunk after every batch. The DBA answers that shrinking it would only make the next batch repeat the same growth cycles.

The application performs large `SELECT INTO` work, indexes the staging table, then runs a long transaction that updates temporary work rows. The active transaction retains log records while the log file grows in modest percentage-based increments. Growth events align with the latency spikes; the batch owner confirms that it can commit between independent processing units. The team also checks whether the log volume is slow, whether antivirus scanning affects the path, and whether the problem began after a file-size policy changed. A growing log is a symptom; the inefficient transaction boundary and sizing policy are the mechanisms to verify.

A safe mitigation reduces batch concurrency and temporarily increases available log headroom within approved storage limits. The lasting correction divides the reconciliation into correct commit units, pre-sizes tempdb log based on observed peaks, and uses predictable fixed-size growth. The DBA deliberately does not add more tempdb data files as the primary fix: the bottleneck is log growth, not allocation-map latches.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Batch | Batch 14 min | Batch 43 min | Batch 16 min |
| Growth events | Growth events 0 | Growth events 6 | Growth events 0 |
| Reconciliation correct | Reconciliation correct | Repeated stalls | Reconciliation correct |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

tempdb, like other databases, uses a transaction log to support transactional operations and rollback. Even though tempdb is recreated when the Database Engine starts, the current run's transactions still generate and depend on log records. The log cannot simply be discarded while required by active work. If the log file repeatedly reaches its allocated boundary, SQL Server must grow it or fail once its growth limits or storage are exhausted. Growth may pause activity, especially when storage is pressured or growth is frequent.

A restaurant might buy ice in tiny bags all evening instead of stocking enough at opening. Every trip to the shop interrupts service. Preallocating reasonable space avoids repeated trips, but buying a giant freezer does not solve the chef's habit of leaving the freezer door open. SQL Server's equivalent is to size the file appropriately *and* investigate the long transaction or batch design that keeps using the log.

`sys.dm_db_file_space_usage` reports tempdb **data** file allocations; it does not quantify tempdb transaction-log usage. Use `sys.dm_db_log_space_usage` in tempdb context for the log and join transaction DMVs when permissions permit. Distinguish current allocated log size from used log space. Source error logs, file-growth Extended Events or monitoring history establish event times; the present file metadata alone cannot reconstruct a past stall.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 049:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Batch transactions trigger tempdb log growth or prolonged log reuse constraints, interrupting otherwise steady processing. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM,MI` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 049; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Inspect tempdb file sizes and growth policy

**Purpose:** Capture file count, balance, allocated size, autogrowth units and available storage.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. sys.master_files is server/instance-scoped.
   growth is 8-KB pages unless is_percent_growth=1. */
SELECT name, type_desc, size*8.0/1024 AS size_mb,
       growth, is_percent_growth, max_size,
       physical_name
FROM sys.master_files WHERE database_id=2
ORDER BY type_desc, file_id;
```

**How to read it:** Capture file count, balance, allocated size, autogrowth units and available storage. `size_mb` represents current allocated file size, not currently used pages.

#### SQL Script 03 — Inspect tempdb file allocation and autogrowth

**Purpose:** Compare configured size to observed peak use and available storage.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. File size and growth are page units when % growth OFF.
   Autogrowth event history requires pre-existing XE/monitoring. */
SELECT name, type_desc, size/128.0 AS size_mb, growth,
       is_percent_growth, max_size, physical_name
FROM sys.master_files WHERE database_id=2;
SELECT name, type_desc, size/128.0 AS size_mb
FROM tempdb.sys.database_files;
```

**How to read it:** Compare configured size to observed peak use and available storage. Querying metadata now cannot reconstruct every past file-growth event; use existing XE or storage monitor for incident timestamps.

#### SQL Script 04 — Measure tempdb log usage

**Purpose:** Large tempdb log consumption can result from active long transactions or transient batches.  
**Platform:** SQL Server/VM/MI; run with correct tempdb permissions  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in tempdb context for tempdb log metrics.
   Requires appropriate visibility on the instance. */
USE tempdb;
SELECT total_log_size_in_bytes/1048576.0 AS log_total_mb,
       used_log_space_in_bytes/1048576.0 AS log_used_mb,
       used_log_space_in_percent
FROM sys.dm_db_log_space_usage;
/* Change back to the intended database after this script. */
```

**How to read it:** Large tempdb log consumption can result from active long transactions or transient batches. A larger allocated log is not automatically harmful; inspect current usage and growth events before changing it.

#### SQL Script 05 — Find transactions retaining tempdb log records

**Purpose:** Find the transaction owner and business purpose; do not automatically KILL a session.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Requires transaction DMV permissions.
   May expose app/session identifiers; sanitize before sharing. */
SELECT TOP (20) st.session_id, dt.database_transaction_begin_time,
       dt.database_transaction_log_record_count,
       dt.database_transaction_log_bytes_used
FROM sys.dm_tran_database_transactions AS dt
JOIN sys.dm_tran_session_transactions AS st
  ON dt.transaction_id=st.transaction_id
WHERE dt.database_id=2
ORDER BY dt.database_transaction_log_bytes_used DESC;
```

**How to read it:** Find the transaction owner and business purpose; do not automatically KILL a session. Some allocations may not map cleanly to a user session. Coordinate with the application team before terminating work.

#### SQL Script 06 — Compare tempdb file I/O and stalls

**Purpose:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions.  
**Platform:** SQL Server/VM/MI; PaaS I/O visibility and storage policy differ  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server/VM/MI. Counters cumulative since SQL start;
   take two timed samples for latency and throughput rates. */
SELECT mf.name, mf.type_desc, vfs.num_of_reads, vfs.num_of_writes,
       vfs.io_stall_read_ms, vfs.io_stall_write_ms,
       vfs.num_of_bytes_read, vfs.num_of_bytes_written
FROM sys.dm_io_virtual_file_stats(2,NULL) AS vfs
JOIN sys.master_files AS mf
  ON mf.database_id=vfs.database_id AND mf.file_id=vfs.file_id
ORDER BY mf.file_id;
```

**How to read it:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions. A fast storage subsystem cannot solve a latch hotspot; a larger file cannot solve a wasteful sort.

#### SQL Script 07 — Discover file size change XE event

**Purpose:** Only create a targeted Extended Events session after validating target, permissions, filtering and retention.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Event metadata only; it does NOT reconstruct history.
   Existing XE session / Azure telemetry must have been collecting. */
SELECT name, description
FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name='database_file_size_change';
```

**How to read it:** Only create a targeted Extended Events session after validating target, permissions, filtering and retention. SQL Server restarts and file growth can produce similar user-visible pauses but require different evidence.

#### SQL Script 08 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 09 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 10 — Find relevant cumulative server waits

**Purpose:** Never infer the current bottleneck from the lifetime totals.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server / VM / MI instance scope.
   CUMULATIVE since start or last explicit reset: compare two samples. */
SELECT wait_type, waiting_tasks_count, wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE','PAGEIOLATCH_SH',
                    'PAGELATCH_UP','PAGELATCH_EX','WRITELOG')
ORDER BY wait_time_ms DESC;
```

**How to read it:** Never infer the current bottleneck from the lifetime totals. Take two snapshots and compute changes over the incident interval; for Azure SQL Database prefer its database-scoped wait view.

#### SQL Script 11 — Approved-only tempdb growth configuration template

**Purpose:** Pre-sizing reduces growth events but does not fix the transaction that produced excessive logging.  
**Platform:** SQL Server/VM/MI; requires change approval; NOT Azure SQL Database  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* CHANGE TEMPLATE — INTENTIONALLY COMMENTED OUT.
   SQL Server / VM / MI only if supported and change approved.
   Verify actual file name, disk headroom and recovery/rollback plan. */
/*
ALTER DATABASE tempdb MODIFY FILE
  (NAME=N'templog', SIZE=4096MB, FILEGROWTH=512MB);
*/
/* Rollback: restore previous FILEGROWTH. Lowering SIZE may require
   separate controlled shrink and is NOT an automatic rollback. */
```

**How to read it:** Pre-sizing reduces growth events but does not fix the transaction that produced excessive logging. Confirm free space, growth policy and peak workload before changing allocated size.

#### SQL Script 12 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| Time (UTC) | tempdb log used | Allocated size | File growth event | Batch stage |
| --- | --- | --- | --- | --- |
| 01:25 | 1.1 GB | 2 GB | No | Populate stage |
| 01:31 | 2.1 GB | 2.5 GB | Yes | Long transaction |
| 01:39 | 3.3 GB | 4 GB | Yes | Index staging |
| 01:55 | 0.7 GB | 4 GB | No | After commit |

**DBA interpretation:** File growth events coincide with pauses while an active batch uses more tempdb log space than anticipated. However growth-event timing must be established from pre-existing monitoring/XE; neither current log space usage nor current file metadata reconstructs past events by itself. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_049_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Log usage near limit with repeated growth events | Growth-related stalls plausible | Correlate XE events with batch pauses |
| Log usage high and long transaction open | Log retention/transaction design | Inspect owning transaction |
| File allocated large but used low | Size alone not current problem | Review growth history before shrink |
| PAGELATCH on tempdb data pages | Allocation contention not log growth | Follow Case 048 |

#### Worked diagnostic reasoning (illustrative, not verified)

In the fictional evidence, tempdb log grows six times during a 30-minute batch and each growth aligns with a p95 pause. A six-minute transaction appears in the transaction DMV while the workload maintains a large uncommitted staging operation. The DBA does not blame the log disk from timing alone; file I/O stalls and storage saturation are also sampled. The most convincing cause is a mismatch between peak log use, undersized growth policy and unnecessarily large transaction units.

The proposed solution keeps atomicity at the level the business needs. Arbitrarily inserting commits in the middle of a required all-or-nothing transfer would be a correctness defect. The application owner specifies independent reconciliation units and compensating behavior before the DBA endorses batching.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Reduce nonurgent batch concurrency or pause the specific job at a documented checkpoint, with explicit owner and replay/restart plan. If there is storage capacity and approval, pre-size the log to an observed safe peak in a controlled window. Preserve the previous growth setting for rollback; reversing a larger file size is not the same as undoing a growth increment and may require another planned operation. Never blindly shrink the log, clear tempdb, or restart during an uncertain transaction.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Select transaction boundaries around meaningful, independently committable work. Keep batch size and logging footprint predictable and avoid unnecessary intermediate writes and temp-table index churn. Preallocate log capacity based on measured peak and predictable fixed-size growth, preserve adequate storage reserves, and monitor the gap to the next growth event. Validate recovery and rollback for partially completed batches, and test the storage path if file-growth times remain high.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Repeat a comparable reconciliation dataset and calculate per-batch throughput, number and duration of file-growth events, current and peak tempdb log usage, WRITELOG and I/O waits, p95 phase latency, error rate and reconciliation totals. Ensure every record is processed exactly once across restart/resume boundaries. The fictional growth-event count falls from six to zero during the same workload, with a faster batch and unchanged business totals.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Batch | Batch 14 min | Batch 43 min | Batch 16 min |
| Growth events | Growth events 0 | Growth events 6 | Growth events 0 |
| Reconciliation correct | Reconciliation correct | Repeated stalls | Reconciliation correct |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

On staging, create a small but bounded tempdb-heavy batch and observe log usage before and after. Avoid intentionally filling the disk or creating an out-of-control transaction. Compare an owner-approved, pre-sized log with the previous growth policy and separately test smaller atomic transaction units. Capture log use, file-growth events and output checksums. Challenge: Why is pre-sizing insufficient if a transaction holds active log records far longer than the workload's business SLA?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** tempdb's data file allocation metrics and transaction-log metrics answer different questions. **False shortcut:** Shrink-and-regrow loops are not maintenance. **Cross-case route:** Case 056 covers autogrowth more generally; Case 048 covers allocation-map latches; Case 052 covers WRITELOG.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.

---


---

## Case 050 — tempdb Metadata Contention Slows Temporary Table Workloads {#case-050}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** V — Memory, Spills and tempdb  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, on Azure Virtual Machines and Azure SQL Managed Instance. Azure SQL Database is outside this case’s stated platform scope.  
**Observed symptom:** Concurrent creation and destruction of temporary tables creates latch hotspots on tempdb system catalog metadata.  
**First evidence:** Matching baseline, active requests and targeted memory / tempdb observations, coupled with actual plans or host metrics where needed.

> **Safety boundary:** This is an explicitly **fictional training incident**. No DMV output was collected from a real production environment. The scripts are examples with documented permissions and compatibility checks; a read-only query can still consume resources. Potentially disruptive changes are completely commented out and require change management. Never share unredacted query text, customer data, credentials or host identifiers.

### 1. The incident: a production-room conversation

At 10:30 a web application launches a new bulk pricing feature. Each request repeatedly creates and drops temporary tables inside several stored procedures. Under light load, performance is healthy. At 500 concurrent sessions, p95 jumps to five seconds, although the tempdb data files are balanced and the storage device is fast. The DBA sees `PAGELATCH_EX` in tempdb and initially suspects allocation contention. The actual waiting resource, however, belongs to tempdb system metadata. The file count is not the primary problem.

The developer points out that SQL Server 2019 introduced memory-optimized tempdb metadata and asks to enable it immediately. The DBA confirms that the production service is an on-prem SQL Server 2022 instance, where the option is available, but enabling it is instance-wide, has restrictions and requires a restart. That is too large a change for an unverified short-lived alert. The same chapter also covers Managed Instance, where the underlying scenario applies but that memory-optimized metadata feature is not available to the customer. The platform distinction changes the remediation path.

The team first measures temp table creation frequency, examines plan and procedure behavior, and identifies repeated, unnecessary create/drop operations. In staging, an application rewrite reuses a temporary structure across a bounded processing block, reducing metadata operations. The DBA then tests the server-level metadata optimization separately as an optional supported-platform configuration change. Closure requires reduced metadata latches, correct report output, stable CPU and no new memory or operational regression.

#### Incident snapshot — illustrative, not observed


| Indicator | Healthy baseline | During fictional incident | After fictional correction |
| --- | --- | --- | --- |
| Pricing p95 | Pricing p95 380 ms | Pricing p95 5.2 s | Pricing p95 410 ms |
| Metadata waits low | Metadata waits low | Metadata waits high | Metadata waits low |
| Pricing correct | Pricing correct | Pricing correct but slow | Pricing correct |

The values above illustrate the kind of evidence the DBA would need to collect; they are **not** predictions or results of running these examples on a production server. A DBA should not invent the missing baseline after an incident. If a baseline was never collected, write `NOT COLLECTED`, reconstruct only defensible proxy comparisons, and keep the result provisional.

### 2. Fundamentals: understand the mechanism before tuning

Every `CREATE TABLE #...` and `DROP TABLE #...` interacts with tempdb metadata to describe the temporary object. Very high concurrent temporary-object churn can create contention on internal system tables even when there is enough free space and the data-file allocation maps are not the limiting resource. `PAGELATCH` on a tempdb page must be classified before choosing the fix. PFS/GAM/SGAM indicates allocation-map contention (Case 048); specific tempdb system catalog pages suggest metadata contention.

Picture an event venue where 500 people try to register and unregister equipment at one administrative counter. More warehouse aisles may help move equipment, but the paperwork counter remains the choke point. Reducing unnecessary registrations or improving the administration mechanism can be the real answer.

SQL Server 2019+ on premises and in Azure VMs supports an optional memory-optimized tempdb metadata feature; its activation requires a planned restart. Microsoft's current documentation states it is not available in Azure SQL Database or Azure SQL Managed Instance. Even on supported engines it has compatibility and operational considerations. Turning it on does not eliminate every kind of tempdb contention, and an application that creates an unreasonable number of temporary tables may still need refactoring.

#### What the symptom does *not* establish

The alert itself cannot prove its proposed root cause. A SQL Server performance incident commonly contains several overlapping effects: expensive requests increase pressure; queueing raises request elapsed time; retries amplify load; and infrastructure limits make an existing inefficiency visible. Interpret the **named wait or plan operator** together with the actual resource, query execution path, workload concurrency and timing. The correct unit also matters: memory DMV quantities are generally in KB, tempdb pages are 8 KB, many Query Store execution-time figures are in microseconds, and performance-counter rows with “/sec” in their names may require interval deltas rather than a one-time read.

**A production-quality statement of cause has four pieces:** *observed symptom*, *mechanism supported by evidence*, *reproduction or strong time correlation*, and *measured reversal after an isolated change*. If any piece is missing, say “leading hypothesis,” not “confirmed.” This protects the reader from turning a technically plausible guess into a change request.

### 3. One-page emergency DBA quick-fix card


| Step | Action | Guardrail |
| --- | --- | --- |
| 1. Stabilize | Preserve the UTC incident boundary and affected endpoints. | Do not restart or change configuration merely to clear an alert. |
| 2. Identify | Capture the targeted wait/resource and affected request/session. | A historical counter does not locate the current offender. |
| 3. Prove | Compare the actual plan or resource owner with baseline and controls. | Distinguish application symptoms from database and infrastructure causes. |
| 4. Contain | Apply the smallest business-approved reversible intervention. | Record owner, approved duration, customer impact and rollback trigger. |
| 5. Correct | Fix measured query/workload/resource mechanism in staging first. | Review correctness, read AND write regression and permissions. |
| 6. Close | Reproduce the incident-like concurrency and compare p95 and throughput. | Do not declare success because only one wait counter fell. |

### 4. Stage 1 executed — Confirm & Scope

The incident commander first establishes the business problem, not just an unusual DMV row. Compare the same application operation at a healthy time and during the suspected outage. Align the UTC timestamps across API monitoring, Query Store, operating-system or Azure metrics, releases, backups and maintenance. If client-side duration is high but database duration remains normal, investigate the end-to-end request before moving memory or tempdb settings.

**Scope checklist for Case 050:**

- [ ] Record first alert and last known good times in UTC; record local timezone separately.
- [ ] Identify affected business operation, database, tenant, users and regions; record unaffected control endpoints.
- [ ] Record p50/p95/p99 latency, timeouts, retry volume, successful transactions per minute and error codes.
- [ ] Identify SQL Server version/CU, database compatibility level, Azure service tier, permissions and feature switches.
- [ ] Measure current and baseline query concurrency, request rate, batch schedules and parameter distribution.
- [ ] Record recent application, ORM, statistics, index, driver, agent, OS and storage configuration changes.
- [ ] Establish a change approver, application owner, DBA operator, rollback owner and escalation contact.
- [ ] Preserve diagnostic output safely; label unavailable data `NOT COLLECTED` rather than inventing it.

**Case-specific first questions:** Concurrent creation and destruction of temporary tables creates latch hotspots on tempdb system catalog metadata. What exact work path triggers it? Which independent metric should rise if the suspected mechanism is truly responsible? Does the problem occur only under high concurrency, only with one parameter class, or only during a scheduled batch? These distinctions determine which SQL examples to run next.

**Platform gate:** `SQL,VM,MI` indicates where the *scenario* applies, not that every DMV and server configuration command is supported. SQL Server 2022 and later commonly require `VIEW SERVER PERFORMANCE STATE` for server performance DMVs and `VIEW DATABASE PERFORMANCE STATE` for relevant database views; older versions and Azure service tiers have differing rules. Least privilege and an approved diagnostic scope are prerequisites.

**Handoff packet 1:** `Case 050; UTC window; affected users/endpoints; platform/build/tier; baseline and incident p95; concurrency; recent changes; security approval; unknown fields explicitly flagged.`

### 5. Stage 2 executed — Collect Evidence

Work from least disruptive to most targeted. Snapshot DMVs are **current-state** evidence; Query Store, metrics and filtered Extended Events can provide history only when already enabled and retaining that period. Do not create unfiltered tracing as a reflex, and do not assume that a “read-only” replay of a large analytical query is harmless on a busy production server.


#### SQL Script 01 — Capture engine, database and UTC time

**Purpose:** Use this before comparing results across servers or maintenance windows.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Execute in the affected user database.
   Capture with an incident ticket: platform, service tier, UTC time. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read it:** Use this before comparing results across servers or maintenance windows. Product version does not reveal the cloud service tier; record that separately. The current database determines Query Store and optimizer behavior.

#### SQL Script 02 — Locate active tempdb PAGELATCH waiters

**Purpose:** Tempdb PAGELATCH waits indicate an in-memory latch, not slow storage PAGEIOLATCH.  
**Platform:** SQL Server/VM/MI; Azure SQL Database requires supported database-scoped alternatives  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, server-side scope and permissions required.
   database_id 2 denotes tempdb; waits are a point-in-time sample. */
SELECT TOP (40) wt.session_id, wt.wait_type,
       wt.wait_duration_ms, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.wait_type LIKE 'PAGELATCH[_]%'
  AND wt.resource_description LIKE '2:%'
ORDER BY wt.wait_duration_ms DESC;
```

**How to read it:** Tempdb PAGELATCH waits indicate an in-memory latch, not slow storage PAGEIOLATCH. Classify the target page (allocation bitmap versus metadata system table) before choosing a correction.

#### SQL Script 03 — Classify tempdb page resources on supported builds

**Purpose:** PFS/GAM/SGAM allocation-map pages differ from tempdb catalog pages.  
**Platform:** SQL Server 2019+ SQL Server/VM/MI where function is supported  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. SQL Server 2019+ sys.dm_db_page_info.
   Sample illustration: replace page coordinates from actual wait.
   NOT a claim page 1:1 is your bottleneck. */
SELECT database_id, file_id, page_id, page_type_desc,
       object_id, index_id
FROM sys.dm_db_page_info(2,1,1,'LIMITED');
```

**How to read it:** PFS/GAM/SGAM allocation-map pages differ from tempdb catalog pages. Verify the **actual** wait resource, file and page; metadata latches require a different investigation from allocation latches.

#### SQL Script 04 — Check memory-optimized tempdb metadata state

**Purpose:** A value of 1 means metadata optimization is active after required restart.  
**Platform:** SQL Server 2019+ on premises / VM only; not available Azure SQL DB or MI  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; SQL Server 2019+ boxed SQL Server / VM.
   Feature is not available in Azure SQL DB or Managed Instance. */
SELECT SERVERPROPERTY('ProductVersion') AS version,
       SERVERPROPERTY('IsTempdbMetadataMemoryOptimized')
         AS memory_optimized_tempdb_metadata;
```

**How to read it:** A value of 1 means metadata optimization is active after required restart. This feature addresses selected system-table metadata contention, not allocation-map latch contention or every #temp performance issue.

#### SQL Script 05 — Representative app activity by session

**Purpose:** The number of connections alone does not show allocation contention.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; server visibility required for other sessions.
   Inspect approved application identity before requesting throttling. */
SELECT TOP (30) s.program_name, s.host_name,
       COUNT(*) AS sessions, SUM(s.open_transaction_count) AS open_transactions
FROM sys.dm_exec_sessions AS s
WHERE s.is_user_process=1
GROUP BY s.program_name,s.host_name
ORDER BY sessions DESC;
```

**How to read it:** The number of connections alone does not show allocation contention. Combine session identity with top SQL statements, #temp creation counts, and latch sampling during peak load.

#### SQL Script 06 — Identify highly active sessions using tempdb

**Purpose:** Session IDs are ephemeral; correlate UTC sample, application name, SQL request and transaction.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Pair with app endpoint/job and Query Store evidence.
   Captures current net task allocations only. */
SELECT TOP (20) t.session_id, t.request_id,
       SUM(t.internal_objects_alloc_page_count-
           t.internal_objects_dealloc_page_count)/128.0 AS internal_mb,
       SUM(t.user_objects_alloc_page_count-
           t.user_objects_dealloc_page_count)/128.0 AS user_mb
FROM sys.dm_db_task_space_usage AS t
WHERE t.database_id=2
GROUP BY t.session_id,t.request_id
ORDER BY internal_mb DESC;
```

**How to read it:** Session IDs are ephemeral; correlate UTC sample, application name, SQL request and transaction. Aggregate by endpoint and frequency before concluding one stored procedure is responsible.

#### SQL Script 07 — Inspect tempdb file sizes and growth policy

**Purpose:** Capture file count, balance, allocated size, autogrowth units and available storage.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. sys.master_files is server/instance-scoped.
   growth is 8-KB pages unless is_percent_growth=1. */
SELECT name, type_desc, size*8.0/1024 AS size_mb,
       growth, is_percent_growth, max_size,
       physical_name
FROM sys.master_files WHERE database_id=2
ORDER BY type_desc, file_id;
```

**How to read it:** Capture file count, balance, allocated size, autogrowth units and available storage. `size_mb` represents current allocated file size, not currently used pages.

#### SQL Script 08 — Break down tempdb space consumers

**Purpose:** Internal objects include sort/hash workfiles and spools.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY; current tempdb data-file usage only.
   traditional version store only; ADR PVS needs separate investigation. */
SELECT SUM(unallocated_extent_page_count)/128.0 AS free_mb,
       SUM(user_object_reserved_page_count)/128.0 AS user_objects_mb,
       SUM(internal_object_reserved_page_count)/128.0 AS internal_objects_mb,
       SUM(version_store_reserved_page_count)/128.0 AS version_store_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

**How to read it:** Internal objects include sort/hash workfiles and spools. A high total is not proof that one statement spilled; correlate with task usage, actual plans and workload timestamps.

#### SQL Script 09 — See running and waiting requests

**Purpose:** An active snapshot catches only ongoing requests, not already-completed expensive queries.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY. Visibility is permission/platform dependent.
   CPU and elapsed time are cumulative for this request, in ms. */
SELECT TOP (25) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.wait_type, r.wait_time AS current_wait_ms,
       r.blocking_session_id, r.memory_usage
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read it:** An active snapshot catches only ongoing requests, not already-completed expensive queries. A waiting request may use almost no CPU while its elapsed time rises. Interpret it alongside historical telemetry.

#### SQL Script 10 — Compare tempdb file I/O and stalls

**Purpose:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions.  
**Platform:** SQL Server/VM/MI; PaaS I/O visibility and storage policy differ  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY, SQL Server/VM/MI. Counters cumulative since SQL start;
   take two timed samples for latency and throughput rates. */
SELECT mf.name, mf.type_desc, vfs.num_of_reads, vfs.num_of_writes,
       vfs.io_stall_read_ms, vfs.io_stall_write_ms,
       vfs.num_of_bytes_read, vfs.num_of_bytes_written
FROM sys.dm_io_virtual_file_stats(2,NULL) AS vfs
JOIN sys.master_files AS mf
  ON mf.database_id=vfs.database_id AND mf.file_id=vfs.file_id
ORDER BY mf.file_id;
```

**How to read it:** Tempdb size, tempdb throughput and tempdb latency are separate dimensions. A fast storage subsystem cannot solve a latch hotspot; a larger file cannot solve a wasteful sort.

#### SQL Script 11 — Staging-only temp-table reuse pattern

**Purpose:** One temporary table per bounded procedure invocation can avoid repeated metadata operations, but TRUNCATE changes transactional and identity semantics for some designs.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* LAB TEMPLATE, intentionally disabled: the procedure and table
   must be adapted to the real app and tested for transaction parity. */
/*
CREATE TABLE #Work (OrderID bigint NOT NULL PRIMARY KEY);
-- Populate/consume bounded groups without repeated CREATE/DROP.
-- After each group: TRUNCATE TABLE #Work; -- if semantics permit
DROP TABLE #Work;
*/
/* Some caching opportunities depend on module scope and DDL shape. */
```

**How to read it:** One temporary table per bounded procedure invocation can avoid repeated metadata operations, but TRUNCATE changes transactional and identity semantics for some designs. Validate result parity and compilation before adopting.

#### SQL Script 12 — Memory-optimized tempdb metadata option, disabled

**Purpose:** Apply only after confirming metadata-table latch contention.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Change template, entirely commented out — do not execute in production without review.

```sql
/* SQL Server 2019+ ONLY on boxed SQL Server / VM.
   CHANGE TEMPLATE; requires restart and compatibility review.
   NOT supported for Azure SQL Database or Managed Instance. */
/*
ALTER SERVER CONFIGURATION
  SET MEMORY_OPTIMIZED TEMPDB_METADATA = ON;
*/
/* Rollback: OFF, followed by planned restart, with approvals.
   Test compatibility with memory-optimized tempdb metadata restrictions. */
```

**How to read it:** Apply only after confirming metadata-table latch contention. This is instance-wide and entails restart/reliability planning. It does not solve PFS or SGAM allocation contention.

#### SQL Script 13 — Controlled query-level STATISTICS IO/TIME comparison

**Purpose:** Do not enable expensive query replays against peak production.  
**Platform:** SQL Server/VM/MI; Azure SQL Database where DMV visibility permits  
**Permissions:** Metadata or performance DMV access as applicable; verify on the target build and service tier.  
**Safety:** Observational query, subject to scope and workload overhead.

```sql
/* READ ONLY *IF* the SELECT text is read-only.
   TEMPLATE: substitute a sanitized target SELECT in staging.
   Capture Messages, actual plan, rows and client/application timing. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
/*
SELECT ...
FROM dbo.YourTargetTable
WHERE ...;
*/
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

**How to read it:** Do not enable expensive query replays against peak production. Compare the same parameters, result rows, concurrency and cache conditions; record spill warnings, CPU, elapsed time and correctness.

#### Example diagnostic output — fictional training data

| session_id | wait_type | tempdb page class | Temp-object churn | Implication |
| --- | --- | --- | --- | --- |
| 120 | PAGELATCH_EX | System catalog data page | High | Metadata candidate |
| 147 | PAGELATCH_UP | System catalog data page | High | Metadata candidate |
| 188 | PAGELATCH_UP | PFS allocation page | Medium | Different mechanism |

**DBA interpretation:** Two sessions show catalog-page contention while the third waits on a PFS allocation map. They should not be rolled into one “tempdb latch” cause. A supported page-info lookup and a timed correlation with #temp creation are required before any server-level metadata option is considered. The table is synthetic and must not be copied into an incident report as real evidence.

**Handoff packet 2:** Save sanitized outputs as `Case_050_Evidence_UTC`, with columns or screenshots for the relevant request, wait, memory usage, plan and timeline. Record which scripts were not executed and why. Label illustrative examples separately; they are not source evidence.

### 6. Stage 3 executed — Isolate the root cause

**Decision tree: do not skip competing explanations.**


| Evidence branch | Leading interpretation | Next proof test |
| --- | --- | --- |
| Tempdb latch page maps to system metadata | Metadata contention supported | Correlate with #temp creation/drop workload |
| Latch maps to PFS/GAM/SGAM | Allocation-map issue | Follow Case 048 |
| No metadata latches, high tempdb writes | Spills or log traffic | Follow Cases 042,043,049 |
| Server feature unavailable in MI or DB | Platform limitation | Use application/query design, not unsupported toggle |

#### Worked diagnostic reasoning (illustrative, not verified)

The DBA compares waiting task page resources to page-type and object metadata on a supported build, then maps the hottest sessions to a frequently called stored procedure. A code review finds four temporary tables created in a loop, with two holding only scalar state that can be expressed set-wise. The replay shows the metadata-latch rate grows with request concurrency and falls when the redundant operations are removed. The team does not claim every temporary table must be deleted: some temporary materialization improves cardinality and can be important for performance.

The supported on-prem test of memory-optimized tempdb metadata is treated as a separate experiment with a restart plan, operational owner and rollback. For Managed Instance the DBA documents that this knob is unavailable and instead focuses on reducing metadata churn and adjusting workload scheduling.

#### A repeatable proof protocol

First freeze the query semantics: same input parameters and date boundaries, same row-level security context, same result shape and isolation requirements. Then reproduce under a **bounded** and representative set of concurrency levels. Capture plan estimates versus actual rows, relevant waits, memory grants, tempdb allocations, CPU, elapsed time and app response time. Isolate one change at a time; if you change indexing, server memory and job frequency in one run, you cannot attribute the benefit to a specific intervention.

Next look for the counterexample that would disprove your favorite theory. If the presumed bottleneck disappears while the user request stays slow, trace the delay outside the mechanism. If the same wait rises during a healthy period, examine its rate and effect rather than assuming every occurrence is harmful. If a plan becomes faster but business row counts or totals differ, stop and correct semantics before celebrating.

Finally, build a short evidence statement: “For the same workload and parameters, changing **X** changed **Y** and **Z**, while a control workload remained stable; data parity passed.” Until that statement is supported, keep the case in the hypothesis stage.

**Handoff packet 3:** `leading cause; evidence supporting it; falsifying tests; plan/operator/resource owner; competing explanations not yet excluded; staging experiment and stopping condition.`

### 7. Stage 4 executed — Mitigate Safely

Coordinate an approved throttle of the offending bulk-pricing endpoint during peak operations, preserving transaction correctness and customer visibility. Restore the previous rate after the backlog is safely processed. Do not add tempdb files or restart the instance based solely on the `PAGELATCH` name. If the application supports temporary-object caching, investigate whether code shape changes inadvertently defeat it before making engine configuration changes.

#### Incident-command mitigation record

| Required entry | Record before intervention |
|---|---|
| Scope | Exact database, endpoint, job or query; NOT “the entire SQL Server estate” |
| Approval | Named business/application owner and change identifier; or `PENDING` |
| Operator | Named DBA/infra engineer and peer reviewer |
| Evidence | UTC samples, baseline and the mechanism being contained |
| Side effects | Delay, reduced concurrency, storage cost, changed reporting freshness, or restart requirement |
| Duration | Start UTC, planned end, handback owner and communication channel |
| Backout | Exact previous application setting/query/SQL configuration and reversion instructions |
| Trigger | Increased errors, incorrect results, degraded throughput, unacceptable new waits or SLA breach |

**Mitigation is not automatically the permanent fix.** A successful throttle may prove that a concurrency bottleneck is involved, while leaving the inefficient SQL intact. Track incident backlog and customer-visible error rates throughout mitigation. No command that changes server, database or application state is executed by this manuscript.

**Handoff packet 4:** `approved containment change; owner; before/after metrics; customer impact; backout method; observation interval; remaining root-cause work.`

### 8. Stage 5 executed — Apply the Lasting Correction

Prefer lower temporary-object churn through set-based operations, reusable #temp tables within the correct scope, and more efficient procedural boundaries. Preserve cardinality-dependent logic: changing #temp to table variables can worsen estimation or spills. Validate existing indexes on temporary tables and avoid unnecessary DDL inside loops. Only for on-prem/VM SQL Server 2019+ with verified page-type evidence and maintenance approval, test memory-optimized tempdb metadata with a restart and documented compatibility checks. Managed Instance does not expose this feature.

#### Change-quality gates

Before releasing the permanent fix, verify the SQL Server version and Azure service model; validate minimum required permissions; run a source-controlled SQL review; preserve the original plan/query/configuration; and confirm recovery or rollback of transactionally significant work. Measure both the optimized query and representative unaffected workloads. A new index, altered grant, reconfigured tempdb or a changed transaction boundary may improve one chart while increasing write amplification, log volume, worker usage or contention elsewhere.

Test at least three input shapes: small/selective, ordinary/median, and large or highly skewed. Test both warm and cold-ish application operation *without* running global cache-flush commands in production. Ensure the test harness includes realistic client result consumption and a genuine write workload. Where an action is not supported in Azure SQL Database or Managed Instance, replace it with supported application/query design and service metrics rather than trying an instance-level command that cannot succeed.

**Rollback design:** Preserve exact previous settings and SQL definitions; specify ownership and a time/metric trigger; consider cache and plan reuse, restart requirements, disk capacity and data integrity. Reverting a file allocation is not the same as reversing a configuration field. Restore service and re-verify the same business endpoints after rollback.

**Handoff packet 5:** `root-cause fix + source review; supported-platform matrix; staging outcomes small/large/concurrent; write regression; correctness evidence; rollback and owners.`

### 9. Stage 6 executed — Verify & Close

Use matching concurrent pricing requests to compare tempdb metadata-page latch wait deltas, throughput, p95, temporary table creation rate, memory and CPU. Confirm that prices, discount tiers, NULL handling and transaction atomicity remain identical. The illustrative p95 falls from 5.2 seconds to 410 milliseconds under the same concurrency with unchanged pricing totals.

#### Before / incident / after comparison


| Measure | Healthy baseline | Fictional incident | Illustrative after |
| --- | --- | --- | --- |
| Pricing p95 | Pricing p95 380 ms | Pricing p95 5.2 s | Pricing p95 410 ms |
| Metadata waits low | Metadata waits low | Metadata waits high | Metadata waits low |
| Pricing correct | Pricing correct | Pricing correct but slow | Pricing correct |

**Verification is more than “the wait went down.”** Keep the request mix and concurrency comparable, verify end-to-end response (prefer p95 and p99), completed business transactions, error/retry rates, database CPU, logical reads, memory queue or tempdb pressure as applicable, and storage/compute spend for cloud tiers. Include a non-regression control: unaffected checkout and write transactions should be no slower than their accepted tolerance.

Perform correctness checks appropriate to the domain: row counts, sums, missing/duplicate keys, tenant boundaries, transaction rollback behavior, stable ordering and result parity. Repeat after several deployment cycles or plan recompilations when feedback or cached plans are involved. Set a monitoring alert using your *own* healthy distribution (for example a sustained excess over the weekly p95), not the fictional threshold in this book. A critical post-change failure is a reason to revert, not a reason to rationalize a misleading speedup.

**Incident-closure template:** `UTC start/end | affected services | confirmed/likely cause | evidence IDs | mitigation approval | permanent change ID | pre/post p95 and throughput | correctness | read/write regression | rollback readiness | follow-up owner`.

**Handoff packet 6:** `verification dataset; query/plan changes; business parity; p95/p99 and throughput; adverse side effects; monitoring threshold; approved close/reopen criteria.`

### 10. Stage 7 executed — Hands-on professional DBA lab

Create a bounded staging stored procedure that repeatedly creates/drops a small #temp table and run it with a controlled client harness at increasing concurrency. Sample waiting tasks and classify actual page resources. Replace repeated DDL with a semantically equivalent reuse pattern, then compare plan shape and output parity. On eligible on-prem/VM SQL Server, optionally evaluate the metadata feature in a separate maintenance-controlled test, never on a production service. Challenge: How can adding tempdb files fail to help even though all waiting resources have database ID 2?

#### Lab worksheet

| Checkpoint | Student task | Required deliverable |
|---|---|---|
| Before | Record build, platform, compatibility, and one representative query/operation. | Environment sheet with UTC time and owner |
| Baseline | Capture three samples at known concurrency and save sanitized diagnostic output. | Metric table and query/plan identifiers |
| Hypothesis | Make a falsifiable prediction and identify the DMV, actual-plan property or OS counter that would refute it. | Two competing diagnoses |
| Experiment | Change only one staging variable and replay small/median/large parameters. | Plan, spill/grant/latch and app p95 comparison |
| Safety | Design approval, customer-impact note and exact rollback. | Change-control mini-runbook |
| Close | Verify data parity plus read/write and peak-load regression. | “Pass / fail / not measured” conclusion |

**Pause & Inspect:** Before looking at the answer, explain why the most obvious symptom is not enough to establish the root cause. What additional measurement would you demand, and how would you collect it without causing another incident?

**Micro-challenge:** Your first optimization reduces a SQL-side counter by 70% but increases the API's p95 by 30%. Is the fix acceptable? Explain which additional costs, waits, client/network behavior and workload mix you would investigate before deciding.

**Suggested instructor answer:** The fix has not passed end-to-end acceptance. Check that the reduced metric actually represents work on the critical path, align UTC intervals and concurrency, compare request payloads and parameters, and rule out added writes, resource queues, spills, compile cost, client deserialization or retries. If the business objective is unchanged or worse, roll back or continue diagnosis under approval.

### 11. Senior DBA field notes and related cases

**Field note:** The best tempdb tuning begins with identifying the page and the operation, not choosing a favorite tempdb setting. **False shortcut:** Memory-optimized tempdb metadata is neither universally available nor a universal replacement for application-level fixes. **Cross-case route:** Case 048 separates allocation-map contention, Case 016 discusses row-by-row procedural processing, and Case 039 discusses version storage.

**What to say in the incident review:** “We preserved the reported symptom, verified the relevant resource mechanism, compared a controlled before/after workload, tested output correctness and defined the trigger for a safe rollback.” This keeps the story about evidence and customer outcomes, not who happened to suggest the fastest-looking command.

**Production readiness reminder:** Every SQL sample here is instructional. Inspect its exact SQL engine, CU, compatibility level, permission and Azure tier before use. An unmodified query can still be expensive. Proposed DDL/configuration actions are illustrative, disabled and **not** approvals to execute them.
