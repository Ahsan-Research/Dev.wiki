



# Part VI — Storage, Log Files and I/O Bottlenecks {#part-06}

*Trace data and log I/O constraints from symptoms to the storage layer.*

## Case 051 — PAGEIOLATCH Waits Indicate Slow Reads {#case-051}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Order history reads take seconds while the request is suspended on PAGEIOLATCH_SH.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 08:42 the customer service supervisor reports that the order-history page needs eleven seconds for a familiar customer. The DBA sees CPU at 31%, and a developer points to a seek in the query plan: “We have an index. How can storage be the problem?” In the sample incident `PAGEIOLATCH_SH` waits have risen alongside an abrupt increase in physical read duration. The first temptation is to upgrade the disks, but the DBA asks what reads the query suddenly needs. A month-end report was deployed with a wide date predicate that now touches substantially more pages. At the same time, the VM storage volume is reaching its IOPS ceiling. Two issues may reinforce one another: the query issues unnecessary physical reads and the storage path completes each read more slowly.

The DBA checks an affected session's current wait and `wait_resource`, then samples file-level reads twice around the same 30-second period rather than trusting a restart-to-date average. The affected data file rises from illustrative 4 ms/read to 38 ms/read at comparable read sizes; the query's logical reads rise from 4,200 to 96,000. These measurements require separate remedies: reduce read demand and ensure a sufficiently responsive storage service. Only after staging verifies a narrower access path and infrastructure resolves the confirmed IOPS ceiling does the incident satisfy its application p95 target. This is a fictional incident, not evidence from a real SQL Server.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Read latency | 4 ms/read | 38 ms/read | 5 ms/read |
| Logical reads/execution | 4,200 | 96,000 | 4,900 |
| Application p95 | 320 ms | 11.2 s | 410 ms |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A librarian can look up one title quickly if the file cabinet is indexed, but a narrow aisle still slows the trip when every librarian requests dozens of file boxes at once. Slow physical reads and unnecessary read volume can coexist.

**Concept 1 —** `PAGEIOLATCH_SH/EX/UP` waits involve an in-flight data/index page I/O. They are not the same as `PAGELATCH_*`, which protects a page already in memory.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** A single high wait total over uptime is not an incident: calculate wait deltas and file latency deltas over identical windows.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** High physical read latency can be a capacity/host issue, while high logical reads without slow physical I/O suggests poor access path or a legitimately large report.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Read-ahead and parallel requests can make total wait time larger than wall-clock time; do not convert summed waits directly into an endpoint latency.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Is the wait PAGEIOLATCH or PAGELATCH?
2. Which DBID:fileID does wait_resource refer to?
3. Did the query begin reading more pages or did time per I/O increase?
4. Does the application call cross a cold cache, failover or a storage tier limit?

#### A case-specific mental model

The symptom in this case is **order history reads take seconds while the request is suspended on pageiolatch_sh**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 051: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 051: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 051: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 051: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Capture active I/O page waits

**Why this exists:** A DBID:fileID hint helps locate the relevant file, but not the query cause by itself.  
**Platform:** ALL  
**Permission:** Appropriate performance-state permission  
**Safety:** Read-only

```sql
/* READ ONLY: record wait_resource as DBID:FILEID:PAGEID when available. */
SELECT r.session_id,r.wait_type,r.wait_time,r.wait_resource,
       r.reads,r.logical_reads,r.total_elapsed_time
FROM sys.dm_exec_requests r
WHERE r.wait_type LIKE 'PAGEIOLATCH%';
```

**Pause & Inspect:** A DBID:fileID hint helps locate the relevant file, but not the query cause by itself. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Compare historical I/O related waits

**Why this exists:** Differentiate in-flight physical I/O from buffer-page latch contention.  
**Platform:** SQL/VM/MI; use database-appropriate waits in Azure DB  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Baseline against a second capture; no DBCC clear. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE 'PAGEIOLATCH%' OR wait_type LIKE 'PAGELATCH%'
ORDER BY wait_time_ms DESC;
```

**Pause & Inspect:** Differentiate in-flight physical I/O from buffer-page latch contention. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Inspect the target query logical and physical reads

**Why this exists:** The Messages tab separates logical/physical/read-ahead reads.  
**Platform:** Staging, illustrative dbo.SalesOrders  
**Permission:** SELECT  
**Safety:** Read-only potentially expensive

```sql
/* STAGING ONLY: adjust schema, dates and index; keep test workload bounded. */
SET STATISTICS IO,TIME ON;
SELECT OrderID,OrderDate,TotalAmount
FROM dbo.SalesOrders
WHERE CustomerID = 4207 AND OrderDate >= '2026-10-01'
  AND OrderDate < '2026-11-01';
SET STATISTICS IO,TIME OFF;
```

**Pause & Inspect:** The Messages tab separates logical/physical/read-ahead reads. Results remain the authoritative correctness check. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Find missing selectivity in index definitions

**Why this exists:** Avoid assuming an index is suitable merely because one filter column appears somewhere in it.  
**Platform:** ALL  
**Permission:** Metadata visibility  
**Safety:** Read-only

```sql
/* READ ONLY: leading key and include positions. */
SELECT i.name,c.name AS column_name,ic.key_ordinal,ic.is_included_column
FROM sys.indexes i JOIN sys.index_columns ic
  ON i.object_id=ic.object_id AND i.index_id=ic.index_id
JOIN sys.columns c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=OBJECT_ID(N'dbo.SalesOrders')
ORDER BY i.index_id,ic.key_ordinal,ic.index_column_id;
```

**Pause & Inspect:** Avoid assuming an index is suitable merely because one filter column appears somewhere in it. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Inspect index size and partition row counts

**Why this exists:** Explains whether reading a million rows might be legitimate for the request.  
**Platform:** ALL  
**Permission:** VIEW DATABASE STATE or tier equivalent  
**Safety:** Read-only

```sql
/* READ ONLY: row_count is an approximation from partition metadata. */
SELECT OBJECT_NAME(object_id) AS table_name,index_id,
       SUM(row_count) AS row_count,
       SUM(used_page_count)*8/1024.0 AS used_MB
FROM sys.dm_db_partition_stats
WHERE object_id=OBJECT_ID(N'dbo.SalesOrders')
GROUP BY object_id,index_id;
```

**Pause & Inspect:** Explains whether reading a million rows might be legitimate for the request. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Review Azure SQL Database resource saturation

**Why this exists:** A 100% data-I/O percentage suggests resource limits; it does not identify which query reads too much.  
**Platform:** Azure SQL Database only  
**Permission:** VIEW DATABASE STATE/VIEW DATABASE PERFORMANCE STATE as applicable  
**Safety:** Read-only

```sql
/* READ ONLY. Last ~hour, database-scoped resource observations. */
SELECT TOP (30) end_time,avg_cpu_percent,avg_data_io_percent,
       avg_log_write_percent,avg_memory_usage_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

**Pause & Inspect:** A 100% data-I/O percentage suggests resource limits; it does not identify which query reads too much. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Inspect the current database file placements

**Why this exists:** Compare file ID with the observed wait_resource and I/O delta.  
**Platform:** ALL  
**Permission:** Database metadata visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. Physical file locations may be abstracted on managed services. */
SELECT file_id,name,type_desc,physical_name,
       size*8.0/1024 AS current_MB
FROM sys.database_files;
```

**Pause & Inspect:** Compare file ID with the observed wait_resource and I/O delta. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Inspect the captured plan without executing a heavy replay

**Why this exists:** Look for scan, lookup, parallelism and estimated row counts; plan XML alone is not an actual runtime trace.  
**Platform:** ALL with Query Store  
**Permission:** Query Store reader  
**Safety:** Read-only XML retrieval

```sql
/* READ ONLY: replace 123 with observed Query Store plan_id. */
DECLARE @PlanId bigint=123;
SELECT p.plan_id,TRY_CONVERT(xml,p.query_plan) AS plan_xml
FROM sys.query_store_plan p WHERE p.plan_id=@PlanId;
```

**Pause & Inspect:** Look for scan, lookup, parallelism and estimated row counts; plan XML alone is not an actual runtime trace. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| PAGEIOLATCH delta rises and read ms/I/O rises | Investigate disk/VM queue, throttling, data-file placement, and filter drivers; coordinate with infrastructure. |
| PAGEIOLATCH grows but read ms/I/O stays near baseline | Count physical I/O requests and inspect the query plan, row estimates, and read amplification. |
| PAGELATCH dominates without disk read delay | Do not buy storage: inspect in-memory latch contention and compare Case 037/048. |
| SQL elapsed low but API p95 high | Investigate result transfer, client delays and connection handling (Case 055). |

#### Diagnostic decision tree — evidence before action

```text
START: Order history reads take seconds while the request is suspended on PAGEIOLATCH_SH.
  IF PAGEIOLATCH delta rises and read ms/I/O rises
    -> Investigate disk/VM queue, throttling, data-file placement, and filter drivers; coordinate with infrastructure.
  ELSE IF PAGEIOLATCH grows but read ms/I/O stays near baseline
    -> Count physical I/O requests and inspect the query plan, row estimates, and read amplification.
  ELSE IF PAGELATCH dominates without disk read delay
    -> Do not buy storage: inspect in-memory latch contention and compare Case 037/048.
  ELSE IF SQL elapsed low but API p95 high
    -> Investigate result transfer, client delays and connection handling (Case 055).
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.wait_type | PAGEIOLATCH_SH | Read of an in-flight page; compare read latency |
| file interval read latency | 38 ms/I/O | Check file-level I/O and query read volume |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 08:42 the customer service supervisor reports that the order-history page needs eleven seconds for a familiar customer. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Read latency | 4 ms/read | 38 ms/read | 5 ms/read |
| Logical reads/execution | 4,200 | 96,000 | 4,900 |
| Application p95 | 320 ms | 11.2 s | 410 ms |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **PAGEIOLATCH physical read latency logical reads storage queue**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Business-approved delay/throttle of the new report; avoid wiping cache, which increases cold reads. |
| Permanent | Rewrite the filter, test a selective index or preaggregation; separately correct a proven storage throughput ceiling. |
| Regression | Validate both the order lookup and write/maintenance throughput; a new covering index is not free. |
| Rollback | Disable a new report path, restore prior SQL/index under an approved change, or revert infrastructure changes when monitored limits worsen. |

**Immediate:** Business-approved delay/throttle of the new report; avoid wiping cache, which increases cold reads. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Rewrite the filter, test a selective index or preaggregation; separately correct a proven storage throughput ceiling. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Validate both the order lookup and write/maintenance throughput; a new covering index is not free. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Disable a new report path, restore prior SQL/index under an approved change, or revert infrastructure changes when monitored limits worsen. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 051** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: on a staging copy with production-like indexing, capture two 30-second file-stat snapshots, compare a selective search with a broad scan, and repeat in both warm and cold-but-natural cache conditions. Do not run `DBCC DROPCLEANBUFFERS` on production or advertise one staged latency as a disk benchmark. Record read volume, physical reads, page latch versus I/O latch waits, result parity and p95 under concurrent traffic.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Is the wait PAGEIOLATCH or PAGELATCH? What result would falsify the working hypothesis?
2. Which DBID:fileID does wait_resource refer to? What result would falsify the working hypothesis?
3. Did the query begin reading more pages or did time per I/O increase? What result would falsify the working hypothesis?
4. Does the application call cross a cold cache, failover or a storage tier limit? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **PAGEIOLATCH Waits Indicate Slow Reads**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** `PAGEIOLATCH_SH` means a page read is outstanding, not proof that the disk hardware alone is defective.
- **Field note 2:** Some Azure SQL performance restrictions are service-tier I/O limits rather than a disk the tenant can replace.
- **Field note 3:** Review Case 021 for scans and Case 082 for Azure SQL data I/O saturation.

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 052 — WRITELOG Waits Delay Every Commit {#case-052}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Checkout and small UPDATE transactions take seconds to commit despite acceptable query CPU.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 11:06 an online retail system reports that payment authorization succeeds but orders remain in “processing” for several seconds. The support lead asks whether the UPDATE statement has become complex. The DBA discovers that the statement itself modifies one small row, while sessions spend most of their tail latency on `WRITELOG`. A hurried engineer proposes changing the database to SIMPLE recovery, assuming that fewer backups mean faster commits. The DBA refuses: recovery model selection does not remove the requirement to durably write transaction-log records at commit.

The team obtains two 20-second samples of transaction-log file writes. The fictitious log file's write latency increases from 2.1 to 32 milliseconds while log flush volume remains approximately unchanged. A storage maintenance task had moved the log workload onto a throttled shared volume. However, the DBA also checks whether the application recently switched from committing 500 rows per transaction to committing each row individually; that would increase the number of flushes even on healthy storage. In the sample narrative, storage latency is proven to be dominant and moving the workload back under an approved infrastructure change restores commit p95 without changing recovery objectives.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Log write interval | 2.1 ms/write | 32 ms/write | 2.6 ms/write |
| Commit p95 | 75 ms | 3.4 s | 91 ms |
| Orders/minute | 1,250 | 720 | 1,230 |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A courier can prepare receipts quickly, but the transaction cannot be called complete until the official ledger entry is filed. The delay can be the ledger device or the number of tiny entries sent for filing.

**Concept 1 —** A transaction commit commonly needs a durable log flush. `WRITELOG` measures waiting for that log flush, not waiting for a data-file page.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Log write **latency per I/O** and number of log flushes per business transaction answer different questions.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** Synchronous availability groups can add `HADR_SYNC_COMMIT` on top of local log flush; investigate both independently.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Changing recovery models or disabling backups does not eliminate SQL Server durability obligations.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Is the log file the slow file, or are data-file writes the dominant delay?
2. Did writes/second or wait per write change?
3. Did the app change transaction/commit granularity?
4. Is synchronous replica acknowledgment adding another distinct wait?

#### A case-specific mental model

The symptom in this case is **checkout and small update transactions take seconds to commit despite acceptable query cpu**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 052: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 052: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 052: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 052: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Measure log files separately from data files

**Why this exists:** The interval delta is more useful than the lifetime average.  
**Platform:** ALL  
**Permission:** Database performance DMV  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Capture twice and subtract; type=1 identifies LOG. */
SELECT f.name,f.type_desc, v.num_of_writes,v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(12,2)) AS lifetime_ms_per_write
FROM sys.database_files f
JOIN sys.dm_io_virtual_file_stats(DB_ID(),NULL) v ON v.file_id=f.file_id
WHERE f.type=1;
```

**Pause & Inspect:** The interval delta is more useful than the lifetime average. Log latency does not explain data read waits. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Identify current write-log requests

**Why this exists:** Separates local flush latency from synchronous availability acknowledgement when exposed.  
**Platform:** ALL  
**Permission:** Appropriate performance-state permission  
**Safety:** Read-only snapshot

```sql
/* READ ONLY. Capture repeatedly during app commit burst. */
SELECT session_id,request_id,command,wait_type,wait_time,
       total_elapsed_time,writes,blocking_session_id
FROM sys.dm_exec_requests
WHERE wait_type IN ('WRITELOG','HADR_SYNC_COMMIT');
```

**Pause & Inspect:** Separates local flush latency from synchronous availability acknowledgement when exposed. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Compare log space and active usage

**Why this exists:** High utilization may be associated with long transactions or log reuse delays, not intrinsically slow storage.  
**Platform:** ALL where available  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Values describe this database log, not overall disk free. */
SELECT total_log_size_in_bytes/1048576.0 AS total_log_MB,
       used_log_space_in_bytes/1048576.0 AS used_log_MB,
       used_log_space_in_percent
FROM sys.dm_db_log_space_usage;
```

**Pause & Inspect:** High utilization may be associated with long transactions or log reuse delays, not intrinsically slow storage. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Check log reuse reason

**Why this exists:** If ACTIVE_TRANSACTION or AVAILABILITY_REPLICA appears, investigate separately from log file latency.  
**Platform:** ALL  
**Permission:** Metadata visibility  
**Safety:** Read-only

```sql
/* READ ONLY: the reuse wait reason is not a throughput meter. */
SELECT name,recovery_model_desc,log_reuse_wait_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** If ACTIVE_TRANSACTION or AVAILABILITY_REPLICA appears, investigate separately from log file latency. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Sample log flush counters cautiously

**Why this exists:** Correlate delta flush counts with completed business transactions and log file write latency.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. cntr_value may be cumulative: sample twice, do not
   interpret a single row with a /sec name as current rate. */
SELECT object_name,counter_name,instance_name,cntr_value,cntr_type
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Log Flushes/sec','Log Bytes Flushed/sec',
                       'Log Flush Waits/sec','Log Flush Wait Time');
```

**Pause & Inspect:** Correlate delta flush counts with completed business transactions and log file write latency. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Inspect current database log properties

**Why this exists:** VLF count and truncation state are useful controls, but do not prove a WRITELOG incident.  
**Platform:** SQL 2017+/VM/MI, available builds  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Check function availability and current database. */
SELECT database_id,total_vlf_count,active_vlf_count,
       total_log_size_mb,active_log_size_mb,log_truncation_holdup_reason
FROM sys.dm_db_log_stats(DB_ID());
```

**Pause & Inspect:** VLF count and truncation state are useful controls, but do not prove a WRITELOG incident. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Identify log-heavy SQL from Query Store

**Why this exists:** High logging volume is a clue for transaction design, but not automatically a log-flush latency cause.  
**Platform:** ALL, Query Store enabled  
**Permission:** Query Store reader  
**Safety:** Read-only aggregation

```sql
/* READ ONLY: Query Store avg_log_bytes_used is per execution in bytes.
   Modify time window and evaluate representative executions. */
SELECT TOP (15) p.query_id,p.plan_id,
 SUM(rs.count_executions) AS executions,
 CAST(SUM(rs.avg_log_bytes_used*rs.count_executions)/
      NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_log_bytes
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
GROUP BY p.query_id,p.plan_id
ORDER BY SUM(rs.avg_log_bytes_used*rs.count_executions) DESC;
```

**Pause & Inspect:** High logging volume is a clue for transaction design, but not automatically a log-flush latency cause. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Inspect Azure SQL Database log resource pressure

**Why this exists:** If percent saturates, consider service limits separately from log write latency and statement volume.  
**Platform:** Azure SQL Database only  
**Permission:** Database performance monitoring  
**Safety:** Read-only

```sql
/* READ ONLY: resource percent is service-tier usage, not ms/flush. */
SELECT TOP (20) end_time,avg_log_write_percent,
       avg_cpu_percent,avg_data_io_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

**Pause & Inspect:** If percent saturates, consider service limits separately from log write latency and statement volume. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| WRITELOG high and file log write delta high | Coordinate log storage latency, IOPS limits, filter drivers and competing jobs. |
| Many tiny commits, log write delta still low | Evaluate application batching without changing atomicity guarantees. |
| HADR_SYNC_COMMIT dominates | Diagnose replica commit path; do not assume local log is the only factor. |
| WRITELOG flat but clients slow | Look for lock waits, app result delivery or connection path. |

#### Diagnostic decision tree — evidence before action

```text
START: Checkout and small UPDATE transactions take seconds to commit despite acceptable query CPU.
  IF WRITELOG high and file log write delta high
    -> Coordinate log storage latency, IOPS limits, filter drivers and competing jobs.
  ELSE IF Many tiny commits, log write delta still low
    -> Evaluate application batching without changing atomicity guarantees.
  ELSE IF HADR_SYNC_COMMIT dominates
    -> Diagnose replica commit path; do not assume local log is the only factor.
  ELSE IF WRITELOG flat but clients slow
    -> Look for lock waits, app result delivery or connection path.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.wait_type | WRITELOG | The transaction is waiting on a log flush |
| log interval write latency | 32 ms/write | Test storage contention and flush frequency |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 11:06 an online retail system reports that payment authorization succeeds but orders remain in “processing” for several seconds. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Log write interval | 2.1 ms/write | 32 ms/write | 2.6 ms/write |
| Commit p95 | 75 ms | 3.4 s | 91 ms |
| Orders/minute | 1,250 | 720 | 1,230 |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **WRITELOG transaction commit flush log file latency**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Pause approved I/O-heavy noncritical tasks and investigate confirmed storage throttling; retain transactions and recovery policy. |
| Permanent | Correct log storage performance; optimize transaction design and commit frequency without changing data correctness. |
| Regression | Verify crash recovery/backups, transaction atomicity, replica health and 99th-percentile commit under load. |
| Rollback | Restore prior storage QoS or application batch behavior under a documented change ticket. |

**Immediate:** Pause approved I/O-heavy noncritical tasks and investigate confirmed storage throttling; retain transactions and recovery policy. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Correct log storage performance; optimize transaction design and commit frequency without changing data correctness. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Verify crash recovery/backups, transaction atomicity, replica health and 99th-percentile commit under load. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore prior storage QoS or application batch behavior under a documented change ticket. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 052** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: replay a 1,000-row staging update as one explicitly controlled transaction and as 1,000 small transactions; measure log flush count/latency and end-to-end commit results. Use a throwaway table; rollback test data or recreate the lab database. Do not use delayed durability as an automatic fix: loss-on-crash semantics require a separate explicit business approval.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Is the log file the slow file, or are data-file writes the dominant delay? What result would falsify the working hypothesis?
2. Did writes/second or wait per write change? What result would falsify the working hypothesis?
3. Did the app change transaction/commit granularity? What result would falsify the working hypothesis?
4. Is synchronous replica acknowledgment adding another distinct wait? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **WRITELOG Waits Delay Every Commit**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Keep write-ahead logging and recovery objectives unchanged until owners explicitly approve a different durability policy.
- **Field note 2:** Do not infer storage latency from cumulative `WRITELOG` wait ms without a matching interval.
- **Field note 3:** Related Cases: 053 (large transaction), 071 (synchronous AG), 083 (Azure SQL log write limits).

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 053 — Large Transactions Saturate Log Throughput {#case-053}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** A nightly data correction increases log bandwidth, commit delays and log-space pressure.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

The order-management team launches an approved data correction at 01:00 to update six million legacy addresses. At 01:18 ordinary checkout becomes sluggish. `WRITELOG` rises and log utilization climbs, despite steady incoming orders. The developer insists the script is “just one UPDATE.” The DBA notices the problem in that sentence: a single giant transaction holds locks and produces log records until it completes, while a long rollback could be just as painful as the update. The planned migration had been tested with 50,000 rows, not six million.

The team does not kill the session blindly. They determine the active transaction's log bytes used, the log file's capacity, the log reuse wait reason and availability-replica send backlog. After business authorization, they pause the next migration wave and let the current operation finish where safe. They then rewrite the migration as restartable key-range batches, with idempotent checkpoints and explicit correctness checks. This illustrative resolution restores the interactive SLA without claiming that all large transactions are bad: certain operations require atomicity, and breaking them changes semantics unless the business transaction is redefined.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Log bytes/s | 22 MB/s | 245 MB/s | 58 MB/s |
| Checkout p95 | 210 ms | 5.6 s | 260 ms |
| Replica backlog | 1.2 GB | 9.5 GB | 1.4 GB |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A moving company can use one enormous truck, but if a single journey blocks the loading dock for hours, smaller controlled shipments may improve throughput—provided the shipment is allowed to arrive in parts.

**Concept 1 —** Large DML transactions generate log records for updates and index maintenance and can retain log space until log truncation conditions are met.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** A batch size is a business/atomicity decision, not merely a performance knob; each committed batch becomes independently durable.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** `database_transaction_log_bytes_used` identifies log generated by a transaction, whereas file write latency measures how the storage handles it.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** On availability replicas, high log generation can also increase send/redo queues; measure both before declaring mitigation safe.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Which transaction and statement is generating log bytes?
2. Is the log file throughput-limited or running out of reusable space?
3. Does the operation hold long-lived locks or pressure replicas?
4. Can the business tolerate partial committed progress between batches?

#### A case-specific mental model

The symptom in this case is **a nightly data correction increases log bandwidth, commit delays and log-space pressure**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 053: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 053: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 053: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 053: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Identify active log-intensive transactions

**Why this exists:** Find the oldest and largest transactions.  
**Platform:** SQL/VM/MI; Azure DB scope/permissions differ  
**Permission:** Performance state and transaction DMVs  
**Safety:** Read-only snapshot

```sql
/* READ ONLY: transaction-log bytes are not disk free bytes. */
SELECT TOP (20) dt.database_id,at.transaction_id,at.name,
 dt.database_transaction_log_bytes_used,
 dt.database_transaction_log_bytes_reserved,
 at.transaction_begin_time
FROM sys.dm_tran_database_transactions dt
JOIN sys.dm_tran_active_transactions at ON at.transaction_id=dt.transaction_id
WHERE dt.database_id=DB_ID()
ORDER BY dt.database_transaction_log_bytes_used DESC;
```

**Pause & Inspect:** Find the oldest and largest transactions. A high byte count does not prove which SQL statement started them. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Associate transaction owners with sessions

**Why this exists:** Sleeping sessions can retain open transactions after their last request completed.  
**Platform:** SQL/VM/MI; Azure database visibility varies  
**Permission:** Transaction/session performance state  
**Safety:** Read-only

```sql
/* READ ONLY: session transaction owners and states. */
SELECT st.session_id,st.transaction_id,s.status,s.program_name,
       s.open_transaction_count,s.last_request_start_time
FROM sys.dm_tran_session_transactions st
JOIN sys.dm_exec_sessions s ON s.session_id=st.session_id
ORDER BY s.open_transaction_count DESC;
```

**Pause & Inspect:** Sleeping sessions can retain open transactions after their last request completed. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Check transaction-log capacity and active usage

**Why this exists:** Pair with log reuse reason and growth history before planning disk or batch changes.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY: current DB log space and pressure. */
SELECT total_log_size_in_bytes/1048576.0 AS total_MB,
       used_log_space_in_bytes/1048576.0 AS used_MB,
       used_log_space_in_percent
FROM sys.dm_db_log_space_usage;
```

**Pause & Inspect:** Pair with log reuse reason and growth history before planning disk or batch changes. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Find the log truncation constraint

**Why this exists:** The reason is current metadata, not a guarantee that a backup will immediately solve log pressure.  
**Platform:** ALL  
**Permission:** Database metadata  
**Safety:** Read-only metadata

```sql
/* READ ONLY. Causes such as ACTIVE_TRANSACTION must be investigated. */
SELECT name,recovery_model_desc,log_reuse_wait_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** The reason is current metadata, not a guarantee that a backup will immediately solve log pressure. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Inspect SQL Server AG send and redo queues

**Why this exists:** Large transaction logging can add HA lag; an empty result means no visible matching replica state.  
**Platform:** SQL/VM/MI only when availability groups exist  
**Permission:** Availability performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Requires AG feature and replica visibility.
   Do not run on Azure SQL Database as if it exposed customer AG topology. */
SELECT database_id,replica_id,log_send_queue_size,redo_queue_size,
       log_send_rate,redo_rate,is_local
FROM sys.dm_hadr_database_replica_states
WHERE is_local=1;
```

**Pause & Inspect:** Large transaction logging can add HA lag; an empty result means no visible matching replica state. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Sample current user transactions before mitigation

**Why this exists:** Record the operation's current phase; cancellation can trigger lengthy rollback.  
**Platform:** ALL with appropriate visibility  
**Permission:** Request/session performance state  
**Safety:** Read-only

```sql
/* READ ONLY: pin the live request before asking the owner to pause. */
SELECT r.session_id,r.command,r.status,r.cpu_time,r.writes,
       r.total_elapsed_time,r.wait_type,s.program_name
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON s.session_id=r.session_id
WHERE s.is_user_process=1 AND r.session_id<>@@SPID;
```

**Pause & Inspect:** Record the operation's current phase; cancellation can trigger lengthy rollback. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Demonstrate restartable batch concept

**Why this exists:** An idempotent predicate and checkpoint support retries; they do not guarantee unchanged business semantics.  
**Platform:** STAGING ONLY illustrative schema  
**Permission:** Owner-approved staging  
**Safety:** Disabled DML template

```sql
/* PRODUCTION-CHANGING SAMPLE -- DISABLED.
   Define business invariants and checkpoint/retry semantics before enabling.
DECLARE @BatchSize int=1000;
BEGIN TRAN;
;WITH batch AS (
 SELECT TOP (@BatchSize) ID FROM dbo.MigrationLab
 WHERE NeedsCorrection=1 ORDER BY ID
)
UPDATE t SET NeedsCorrection=0
FROM dbo.MigrationLab t JOIN batch b ON b.ID=t.ID;
COMMIT TRAN;
-- Only after verifying rows and logging a durable checkpoint.
*/
```

**Pause & Inspect:** An idempotent predicate and checkpoint support retries; they do not guarantee unchanged business semantics. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Verify data rows per batch with a read-only control

**Why this exists:** Do not claim completion until key ranges, totals, exceptions and dependent systems agree.  
**Platform:** STAGING sample schema  
**Permission:** SELECT  
**Safety:** Read-only SELECT

```sql
/* READ ONLY: replace with a production-appropriate business invariant. */
SELECT COUNT_BIG(*) AS total_rows,
 SUM(CASE WHEN NeedsCorrection=1 THEN 1 ELSE 0 END) AS remaining,
 MIN(ID) AS min_key,MAX(ID) AS max_key
FROM dbo.MigrationLab;
```

**Pause & Inspect:** Do not claim completion until key ranges, totals, exceptions and dependent systems agree. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| Active transaction log bytes and log generation rate surge | Identify the exact migration batch and its ownership; evaluate pacing and restartability. |
| Log reuse wait points to long transaction | Check oldest active transaction and transaction lifecycle. |
| Log write latency elevated with normal generation | Treat storage latency as a separate WRITELOG incident (Case 052). |
| Replica queues grow with large transaction | Coordinate with HA team; avoid an unapproved change to availability mode. |

#### Diagnostic decision tree — evidence before action

```text
START: A nightly data correction increases log bandwidth, commit delays and log-space pressure.
  IF Active transaction log bytes and log generation rate surge
    -> Identify the exact migration batch and its ownership; evaluate pacing and restartability.
  ELSE IF Log reuse wait points to long transaction
    -> Check oldest active transaction and transaction lifecycle.
  ELSE IF Log write latency elevated with normal generation
    -> Treat storage latency as a separate WRITELOG incident (Case 052).
  ELSE IF Replica queues grow with large transaction
    -> Coordinate with HA team; avoid an unapproved change to availability mode.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| database_transaction_log_bytes_used | 2.6 GB | Identify owner of the large transaction |
| used_log_space_in_percent | 88% | Check reuse and growth constraints |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

The order-management team launches an approved data correction at 01:00 to update six million legacy addresses. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Log bytes/s | 22 MB/s | 245 MB/s | 58 MB/s |
| Checkout p95 | 210 ms | 5.6 s | 260 ms |
| Replica backlog | 1.2 GB | 9.5 GB | 1.4 GB |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **large transaction log bytes throughput batching atomicity**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Pause only the next approved migration wave; do not abruptly kill a large open transaction. |
| Permanent | Create idempotent key-range batches with checkpoint tables and count/hash validation where required. |
| Regression | Verify rows updated exactly once, no partial business invariants, replication/backup health and write throughput. |
| Rollback | Restore from an approved business-specific compensating action or tested restore path; batches once committed cannot be undone by a single SQL ROLLBACK. |

**Immediate:** Pause only the next approved migration wave; do not abruptly kill a large open transaction. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Create idempotent key-range batches with checkpoint tables and count/hash validation where required. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Verify rows updated exactly once, no partial business invariants, replication/backup health and write throughput. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore from an approved business-specific compensating action or tested restore path; batches once committed cannot be undone by a single SQL ROLLBACK. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 053** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: a throwaway `dbo.MigrationLab` table with 100,000 rows; compare one transaction with 100 batches of 1,000 while capturing `sys.dm_tran_database_transactions` and log-file write deltas. Add a deliberate failure after batch 37 and prove restartability by business key. Verify count, sum and row-version correctness. Stop before testing with a production database.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Which transaction and statement is generating log bytes? What result would falsify the working hypothesis?
2. Is the log file throughput-limited or running out of reusable space? What result would falsify the working hypothesis?
3. Does the operation hold long-lived locks or pressure replicas? What result would falsify the working hypothesis?
4. Can the business tolerate partial committed progress between batches? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **Large Transactions Saturate Log Throughput**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Batching can increase total log bytes even while reducing peak contention; measure the actual business SLA.
- **Field note 2:** Do not recommend `DBCC SHRINKFILE` as the primary response to high log use.
- **Field note 3:** A log backup may permit reuse in FULL recovery but cannot force an active transaction to release its log records.

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 054 — IO_COMPLETION Waits Persist During Data Operations {#case-054}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure VMs, and Azure SQL Managed Instance; do not assume Azure SQL Database exposes the same server/host controls.  
**Observed symptom:** Long database operations accrue IO_COMPLETION waits but the cause is not obvious from one wait counter.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 04:16 a warehouse ETL procedure starts timing out while building a reconciliation staging table. SQL CPU is moderate, and operators have already ruled out an ordinary blocking chain. The top wait since startup is `IO_COMPLETION`. Someone suggests purchasing faster data disks. The DBA asks a more specific question: “What I/O operation is being completed, on which database file, and did our query spill intermediate results into tempdb?”

The staging query contains a wide sort and several joins. A new data feed increased rows processed by roughly eightfold. The sample actual execution plan shows a Sort warning and internal object allocations in tempdb. The DBA compares `IO_COMPLETION` against `PAGEIOLATCH` and log waits during a controlled replay, then samples tempdb file reads and writes. In the fictional case, tempdb I/O rises sharply and operations are waiting on reads of intermediate worktables. The sort itself has a major estimate problem; after updating a targeted statistic and narrowing the intermediate rowset in staging, the query reduces tempdb I/O. The performance improvement is accepted only after the daily reconciliation totals match and the peak ETL concurrency test passes.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| ETL runtime | 18 min | 87 min | 21 min |
| Internal tempdb allocation | 8 GB | 92 GB | 11 GB |
| P95 OLTP | 190 ms | 1.4 s | 230 ms |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A factory may wait for a delivery truck, for a document retrieved from archives, or for a package to be stored. They are all I/O-like delays, but choosing the right fix requires knowing *which* operation.

**Concept 1 —** `IO_COMPLETION` can involve I/O outside ordinary data-page reads, including worktables/spools and log reads; it is not a universal “bad disks” verdict.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Distinguish `PAGEIOLATCH_*` page reads, `WRITELOG` commit flushes, `ASYNC_IO_COMPLETION` backup/bulk operations and `IO_COMPLETION` before tuning.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** Tempdb intermediate objects may be caused by spills, spools or large sort/hash workspaces, and require plan-level evidence.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Do not map wait durations one-to-one to storage request times or infer a bottleneck from lifetime wait totals.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Which operation and query produced IO_COMPLETION?
2. Are tempdb internal objects growing?
3. Do actual plans contain sort/hash spill warnings?
4. Is the same I/O pattern present when the database workload is healthy?

#### A case-specific mental model

The symptom in this case is **long database operations accrue io_completion waits but the cause is not obvious from one wait counter**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 054: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 054: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 054: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 054: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Capture current I/O-related request waits

**Why this exists:** A single snapshot is incomplete; sample around the affected job.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Filter to the incident-related wait families. */
SELECT session_id,command,wait_type,wait_time,total_elapsed_time,
       reads,writes,logical_reads
FROM sys.dm_exec_requests
WHERE wait_type IN ('IO_COMPLETION','ASYNC_IO_COMPLETION',
                    'PAGEIOLATCH_SH','WRITELOG','BACKUPIO');
```

**Pause & Inspect:** A single snapshot is incomplete; sample around the affected job. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Check tempdb task-space consumption

**Why this exists:** Rising internal allocation is a clue for spill/worktable activity, not proof which plan operator caused it.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Scope is tempdb task allocations; task counters can reset
   as tasks finish. Do not treat as long-term historical growth. */
SELECT TOP (25) session_id,request_id,exec_context_id,
       internal_objects_alloc_page_count,
       internal_objects_dealloc_page_count,
       user_objects_alloc_page_count
FROM sys.dm_db_task_space_usage
ORDER BY internal_objects_alloc_page_count DESC;
```

**Pause & Inspect:** Rising internal allocation is a clue for spill/worktable activity, not proof which plan operator caused it. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Inspect tempdb session-space usage

**Why this exists:** Short-lived task allocations may not be captured by a snapshot.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Tempdb page counts are 8 KB pages. */
SELECT TOP (20) session_id,
 internal_objects_alloc_page_count*8.0/1024 AS allocated_internal_MB,
 internal_objects_dealloc_page_count*8.0/1024 AS deallocated_internal_MB
FROM sys.dm_db_session_space_usage
ORDER BY internal_objects_alloc_page_count DESC;
```

**Pause & Inspect:** Short-lived task allocations may not be captured by a snapshot. Use XE or plan warnings selectively if necessary. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Inspect tempdb I/O by file

**Why this exists:** Identify which tempdb files are doing work before changing disk allocation.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY: tempdb I/O cumulative since startup; use interval deltas. */
SELECT f.name,f.type_desc, v.num_of_reads,v.io_stall_read_ms,
       v.num_of_writes,v.io_stall_write_ms
FROM tempdb.sys.database_files f
JOIN sys.dm_io_virtual_file_stats(DB_ID('tempdb'),NULL) v
 ON v.file_id=f.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** Identify which tempdb files are doing work before changing disk allocation. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Read stored Query Store plan XML for sort/hash warnings

**Why this exists:** Cached plan XML might show warnings/features but actual spill size may require an actual runtime plan or focused XE.  
**Platform:** SQL/VM/MI with Query Store  
**Permission:** Query Store read permission  
**Safety:** Read-only

```sql
/* READ ONLY: plan_id is an example, not a live plan selection. */
DECLARE @PlanId bigint=9001;
SELECT plan_id,TRY_CONVERT(xml,query_plan) AS estimated_plan_xml
FROM sys.query_store_plan WHERE plan_id=@PlanId;
```

**Pause & Inspect:** Cached plan XML might show warnings/features but actual spill size may require an actual runtime plan or focused XE. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Examine tempdb free/allocated file space

**Why this exists:** Low free space may be a symptom of worktables or version store; never shrink tempdb midincident as first action.  
**Platform:** SQL/VM/MI  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Run in tempdb; file sizes are 8 KB pages. */
USE tempdb;
SELECT name,type_desc,size*8.0/1024 AS allocated_MB
FROM sys.database_files;
SELECT SUM(unallocated_extent_page_count)*8.0/1024 AS free_MB,
       SUM(internal_object_reserved_page_count)*8.0/1024 AS internal_reserved_MB
FROM sys.dm_db_file_space_usage;
```

**Pause & Inspect:** Low free space may be a symptom of worktables or version store; never shrink tempdb midincident as first action. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Inspect relevant waits over two timestamps

**Why this exists:** Use same interval as file I/O and application latency before choosing a diagnosis.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Run once now and again in 30 s, then subtract. */
SELECT wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('IO_COMPLETION','ASYNC_IO_COMPLETION',
 'BACKUPIO','PAGEIOLATCH_SH','WRITELOG');
```

**Pause & Inspect:** Use same interval as file I/O and application latency before choosing a diagnosis. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Measure staged ETL statement cost

**Why this exists:** Compare plan grants, tempdb spills, results and downstream reconciliation, not only SQL elapsed time.  
**Platform:** Staging test dataset only  
**Permission:** SELECT  
**Safety:** Read-only but can consume CPU/I/O

```sql
/* STAGING ONLY; adapt objects to the lab schema. */
SET STATISTICS IO,TIME ON;
SELECT CustomerID,SUM(LineTotal) AS Revenue
FROM dbo.StagingOrderLines
GROUP BY CustomerID
ORDER BY Revenue DESC;
SET STATISTICS IO,TIME OFF;
```

**Pause & Inspect:** Compare plan grants, tempdb spills, results and downstream reconciliation, not only SQL elapsed time. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| IO_COMPLETION + tempdb internal allocations rise | Inspect sort/hash/spool warnings and tempdb file latency before tuning storage. |
| IO_COMPLETION + log recovery activities | Investigate log reads/recovery path; do not rewrite unrelated joins. |
| ASYNC_IO_COMPLETION/BACKUPIO coincide with backup | Inspect backup window and device throughput; see Case 059. |
| No query correlation and guest storage latency high | Engage infrastructure for a per-file and OS queue-depth review. |

#### Diagnostic decision tree — evidence before action

```text
START: Long database operations accrue IO_COMPLETION waits but the cause is not obvious from one wait counter.
  IF IO_COMPLETION + tempdb internal allocations rise
    -> Inspect sort/hash/spool warnings and tempdb file latency before tuning storage.
  ELSE IF IO_COMPLETION + log recovery activities
    -> Investigate log reads/recovery path; do not rewrite unrelated joins.
  ELSE IF ASYNC_IO_COMPLETION/BACKUPIO coincide with backup
    -> Inspect backup window and device throughput; see Case 059.
  ELSE IF No query correlation and guest storage latency high
    -> Engage infrastructure for a per-file and OS queue-depth review.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.wait_type | IO_COMPLETION | Determine which non-buffer I/O is involved |
| tempdb internal allocation | 92 GB | Inspect actual plan spills and tempdb storage |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 04:16 a warehouse ETL procedure starts timing out while building a reconciliation staging table. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| ETL runtime | 18 min | 87 min | 21 min |
| Internal tempdb allocation | 8 GB | 92 GB | 11 GB |
| P95 OLTP | 190 ms | 1.4 s | 230 ms |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **IO_COMPLETION tempdb internal object worktable spill**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Pace approved ETL partitions, keep business reconciliation deadlines explicit. |
| Permanent | Reduce intermediate rows, remove unnecessary wide sorts, correct estimation; expand tempdb I/O capability only if measured demand still exceeds it. |
| Regression | Verify ETL totals, spill volume, tempdb space, WAL/replicas and competing OLTP latency. |
| Rollback | Restore prior query or ETL schedule and revert approved file changes if error rates/space pressure increase. |

**Immediate:** Pace approved ETL partitions, keep business reconciliation deadlines explicit. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Reduce intermediate rows, remove unnecessary wide sorts, correct estimation; expand tempdb I/O capability only if measured demand still exceeds it. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Verify ETL totals, spill volume, tempdb space, WAL/replicas and competing OLTP latency. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore prior query or ETL schedule and revert approved file changes if error rates/space pressure increase. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 054** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: create representative staging tables; intentionally sort a wide intermediate rowset in a test workload, capture `sys.dm_db_task_space_usage` and actual plan warnings, then reduce row width or provide a suitable ordered access path. Compare SQL tempdb allocation counters, end-to-end ETL duration and exact aggregate parity. Do not force undersized query grants merely to create a warning on a production workload.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Which operation and query produced IO_COMPLETION? What result would falsify the working hypothesis?
2. Are tempdb internal objects growing? What result would falsify the working hypothesis?
3. Do actual plans contain sort/hash spill warnings? What result would falsify the working hypothesis?
4. Is the same I/O pattern present when the database workload is healthy? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **IO_COMPLETION Waits Persist During Data Operations**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** `IO_COMPLETION` has several causes: prove which I/O was awaited.
- **Field note 2:** In Azure SQL Database use managed-service scoped equivalents rather than guest/instance-only diagnostics.
- **Field note 3:** Compare Cases 042/043 for spills, and 059 for backup competition.

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 055 — ASYNC_NETWORK_IO Waits Slow Result Delivery {#case-055}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Database CPU is low yet a reporting SELECT remains open while a client fetches rows slowly.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 14:05 a CRM export is shown as a long-running SQL request. The DBA initially expects an expensive join, but the SQL-side row production looks fast and the request spends significant time on `ASYNC_NETWORK_IO`. The export tool requests every column for approximately 1.8 million customer records, then serializes and compresses rows in a single application thread. A developer sees the word “NETWORK” and opens a ticket to replace the switch. The DBA instead requests a full timeline: when did SQL begin sending rows, when did the application read them, and where did the client spend CPU time?

The application trace shows long pauses between fetch calls while a PDF generator transforms each row; link retransmissions remain normal. SQL Server is waiting because the consumer cannot drain the result stream. While the connection remains active, some transactions may retain locks longer than expected. The team tests server-side filtering, streaming rows into the final file without per-row blocking, and moving a report to an asynchronous export with clear pagination and ordering. The fictional result reduces the row count from 1.8 million to 48,000, improves end-to-end p95 from 72 seconds to six seconds and reduces concurrent open readers. In a different environment, packet loss or a slow network link could create the same wait, so the diagnosis is evidence-based, not based on the wait label alone.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Rows transmitted | 48,000 | 1,800,000 | 48,000 |
| Export p95 | 6.0 s | 72 s | 6.4 s |
| Network retransmits | Normal | Normal | Normal |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

SQL Server is a restaurant kitchen with prepared plates. If the waiter carries one plate at a time and spends a minute speaking with each guest, the kitchen cannot clear the serving counter, even though cooking is fast.

**Concept 1 —** `ASYNC_NETWORK_IO` commonly means SQL Server is ready to send more data but is waiting for the client to consume prior output; the network itself may be healthy.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Returning too many rows, inefficient application serialization, slow destination storage and network transport problems are distinct causes.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** An SSMS timing alone is not comparable unless the same rows are consumed and the same application work is performed.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** A long-lived result set can retain transactional locks/isolation resources in some access patterns; check the actual transaction lifecycle.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. How many rows and bytes cross the connection?
2. Does SQL finish producing rows well before the HTTP response completes?
3. Is application CPU/GC/serialization a bottleneck?
4. Do retransmits or regional network hops actually rise?

#### A case-specific mental model

The symptom in this case is **database cpu is low yet a reporting select remains open while a client fetches rows slowly**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 055: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 055: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 055: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 055: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Find connections with network wait

**Why this exists:** `row_count` is for the request, not bytes sent; correlate with client instrumentation.  
**Platform:** ALL  
**Permission:** Performance-state permission  
**Safety:** Read-only

```sql
/* READ ONLY; a single in-flight wait is not an end-to-end diagnosis. */
SELECT r.session_id,r.wait_type,r.wait_time,r.total_elapsed_time,
       r.cpu_time,r.row_count,s.program_name
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON s.session_id=r.session_id
WHERE r.wait_type='ASYNC_NETWORK_IO';
```

**Pause & Inspect:** `row_count` is for the request, not bytes sent; correlate with client instrumentation. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Inspect transport and packet counters

**Why this exists:** Packet counts and last I/O times help orient application traces; host names may be sensitive and should be redacted.  
**Platform:** SQL/VM/MI; DB scope where supported  
**Permission:** Session/connection performance permission  
**Safety:** Read-only

```sql
/* READ ONLY. Counters are connection history, not a live bandwidth meter. */
SELECT c.session_id,c.net_transport,c.protocol_type,c.net_packet_size,
 c.num_reads,c.num_writes,c.last_read,c.last_write,
 s.program_name,s.host_name
FROM sys.dm_exec_connections c
JOIN sys.dm_exec_sessions s ON s.session_id=c.session_id
WHERE s.is_user_process=1;
```

**Pause & Inspect:** Packet counts and last I/O times help orient application traces; host names may be sensitive and should be redacted. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — List large-result queries from Query Store

**Why this exists:** High returned rows and high ASYNC_NETWORK_IO are complementary clues, not necessarily a network defect.  
**Platform:** ALL, Query Store enabled  
**Permission:** Query Store viewer  
**Safety:** Read-only

```sql
/* READ ONLY. avg_rowcount is query result-row estimate per execution. */
SELECT TOP (20) p.query_id,p.plan_id,
 SUM(rs.count_executions) AS executions,
 CAST(SUM(rs.avg_rowcount*rs.count_executions)/
      NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_rows
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats rs ON rs.plan_id=p.plan_id
GROUP BY p.query_id,p.plan_id
ORDER BY avg_rows DESC;
```

**Pause & Inspect:** High returned rows and high ASYNC_NETWORK_IO are complementary clues, not necessarily a network defect. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Compare current wait and blocking state

**Why this exists:** If the reader holds locks, investigate transaction duration and isolation; do not kill unidentified sessions.  
**Platform:** ALL  
**Permission:** Performance-state permission  
**Safety:** Read-only

```sql
/* READ ONLY. A slowly consumed result may prolong other resources. */
SELECT r.session_id,r.status,r.wait_type,r.blocking_session_id,
       s.open_transaction_count,s.last_request_start_time
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON s.session_id=r.session_id
WHERE r.wait_type='ASYNC_NETWORK_IO' OR r.blocking_session_id<>0;
```

**Pause & Inspect:** If the reader holds locks, investigate transaction duration and isolation; do not kill unidentified sessions. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Inspect candidate result-set columns

**Why this exists:** Identify unnecessary LOB, JSON, XML or binary columns in SELECT * exports.  
**Platform:** ALL  
**Permission:** Schema metadata visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. This is metadata, not permission to export all columns. */
SELECT c.column_id,c.name,t.name AS data_type,c.max_length
FROM sys.columns c JOIN sys.types t ON c.user_type_id=t.user_type_id
WHERE c.object_id=OBJECT_ID(N'dbo.CustomerExport')
ORDER BY c.column_id;
```

**Pause & Inspect:** Identify unnecessary LOB, JSON, XML or binary columns in SELECT * exports. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Demonstrate narrow ordered result projection

**Why this exists:** Client must persist next key only after a successful page.  
**Platform:** Staging sample schema  
**Permission:** SELECT  
**Safety:** Read-only potentially expensive

```sql
/* STAGING ONLY. Deterministic order enables safe paging/streaming. */
DECLARE @LastId bigint=0;
SELECT TOP (1000) CustomerID,DisplayName,LastOrderDate
FROM dbo.CustomerExport
WHERE CustomerID>@LastId AND IsActive=1
ORDER BY CustomerID;
```

**Pause & Inspect:** Client must persist next key only after a successful page. This is not arbitrary random-page navigation. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Inspect Azure database resource counters

**Why this exists:** Healthy database resource percentages do not prove the client network path healthy.  
**Platform:** Azure SQL Database only  
**Permission:** Database monitoring rights  
**Safety:** Read-only

```sql
/* READ ONLY. Distinguish database CPU limit from client fetch delay. */
SELECT TOP (15) end_time,avg_cpu_percent,avg_data_io_percent,
       avg_memory_usage_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

**Pause & Inspect:** Healthy database resource percentages do not prove the client network path healthy. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Compare batch and query wait totals

**Why this exists:** Measure concurrent app requests and network instrumentation over identical intervals.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Must use two samples; no counter resets. */
SELECT wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('ASYNC_NETWORK_IO','LCK_M_S','LCK_M_X');
```

**Pause & Inspect:** Measure concurrent app requests and network instrumentation over identical intervals. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| ASYNC_NETWORK_IO + client fetch gaps + normal network | Fix client consumption/streaming or shrink result set. |
| ASYNC_NETWORK_IO + high retransmits/latency | Investigate NIC, firewall, network path and geography. |
| SQL execution itself has high CPU/reads | Tune query first; do not label the whole delay a client issue. |
| Many open transactions while streaming | Review transaction boundaries and cancellation cleanup. |

#### Diagnostic decision tree — evidence before action

```text
START: Database CPU is low yet a reporting SELECT remains open while a client fetches rows slowly.
  IF ASYNC_NETWORK_IO + client fetch gaps + normal network
    -> Fix client consumption/streaming or shrink result set.
  ELSE IF ASYNC_NETWORK_IO + high retransmits/latency
    -> Investigate NIC, firewall, network path and geography.
  ELSE IF SQL execution itself has high CPU/reads
    -> Tune query first; do not label the whole delay a client issue.
  ELSE IF Many open transactions while streaming
    -> Review transaction boundaries and cancellation cleanup.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.wait_type | ASYNC_NETWORK_IO | SQL is waiting on client result consumption |
| request row_count | 1,800,000 | Inspect application fetch and export behavior |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 14:05 a CRM export is shown as a long-running SQL request. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Rows transmitted | 48,000 | 1,800,000 | 48,000 |
| Export p95 | 6.0 s | 72 s | 6.4 s |
| Network retransmits | Normal | Normal | Normal |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **ASYNC_NETWORK_IO client fetch serialization streaming**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | With business approval, limit concurrent exports or narrow requested columns/rows; do not truncate required customer data silently. |
| Permanent | Use explicit projection, server-side filters/aggregates and a streaming/batched client with backpressure and cancellation support. |
| Regression | Validate exact exported IDs, ordering, row counts, charset/decimal values and permissions; measure both SQL and application p95. |
| Rollback | Restore previous export endpoint behind a feature flag if correctness or completeness fails. |

**Immediate:** With business approval, limit concurrent exports or narrow requested columns/rows; do not truncate required customer data silently. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Use explicit projection, server-side filters/aggregates and a streaming/batched client with backpressure and cancellation support. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Validate exact exported IDs, ordering, row counts, charset/decimal values and permissions; measure both SQL and application p95. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore previous export endpoint behind a feature flag if correctness or completeness fails. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 055** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: build a sample client that fetches 100,000 rows quickly and another that pauses 10 ms after each fetch. In a nonproduction DB, compare `ASYNC_NETWORK_IO` waiting, open request duration and row counts. Add a version that selects only needed columns and uses batched streaming. Confirm that rows are identical, sorted by a deterministic key, and export time is measured end-to-end.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. How many rows and bytes cross the connection? What result would falsify the working hypothesis?
2. Does SQL finish producing rows well before the HTTP response completes? What result would falsify the working hypothesis?
3. Is application CPU/GC/serialization a bottleneck? What result would falsify the working hypothesis?
4. Do retransmits or regional network hops actually rise? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **ASYNC_NETWORK_IO Waits Slow Result Delivery**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Never conclude a network fault just from the name `ASYNC_NETWORK_IO`.
- **Field note 2:** Do not blindly increase network packet size or set `NOLOCK` as a universal fix.
- **Field note 3:** Related Cases 003 (SSMS vs app) and 079 (hybrid network latency).

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 056 — File Autogrowth Pauses Production Queries {#case-056}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** VH (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Short application stalls correlate with unexpected data or log file growth events.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 10:23 checkout pauses for 14 seconds. CPU and ordinary logical reads are stable. The DBA finds a file-size growth event on the main database log at exactly 10:23, after a release began writing a new audit record for every order. The log was configured to grow in tiny increments, repeatedly allocating space during the busiest interval. The team initially wants to disable autogrowth; the DBA explains that fixed size without adequate capacity can turn a temporary pause into a failed transaction or a full disk.

The incident record identifies file ID, data versus log, growth increment, free disk, current used space, recent sustained growth trend and service-tier ceiling. SQL Server 2022+ may apply instant file initialization to eligible log growth of up to 64 MB, while larger growth does not get that benefit; data-file initialization has separate rules. Rather than adopting “64 MB fixes everything,” the DBA schedules measured proactive growth under change control, sizes fixed growth based on monitored workload and keeps free-space alerts. The fictional before/after shows growth events during the peak fall from 18 to zero while order p95 stabilizes. The fix is not merely increasing file size; it is aligning capacity planning, log reuse and workload retention policies.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Peak-hour growth events | 0 | 18 | 0 |
| Order p95 | 220 ms | 14 s | 240 ms |
| Free disk headroom | 28% | 6% | 24% |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A delivery truck cannot cross the road if construction crews repeatedly expand the road one meter at a time. Build adequate capacity before rush hour, but keep a safe fallback plan for future growth.

**Concept 1 —** Autogrowth allocates new file space and may pause work needing the new space; it is not a disk capacity planning strategy.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Data-file and log-file initialization have different behavior. Eligible SQL Server 2022+ log autogrowth up to 64 MB may use IFI; larger log growth still needs traditional initialization.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** Percent-based growth scales with file size and can make individual growth events unexpectedly large.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Azure SQL Database file growth and quota management differ from self-managed SQL Server; do not prescribe VM filesystem commands in PaaS.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Which file grew and when relative to app latency?
2. Was the growth data or log, fixed MB or percentage?
3. What volume, quota, backup/reuse and free-space headroom existed?
4. Did a new workload cause sustained data/log generation?

#### A case-specific mental model

The symptom in this case is **short application stalls correlate with unexpected data or log file growth events**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 056: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 056: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 056: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 056: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Inspect current files and growth settings

**Why this exists:** Treat max_size -1 and service-tier quotas as separate restrictions; never convert percent to MB as if fixed.  
**Platform:** ALL  
**Permission:** Metadata visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. growth is percent when is_percent_growth=1;
   otherwise units are 8 KB pages. */
SELECT name,file_id,type_desc,size*8.0/1024 AS size_MB,
       max_size,growth,is_percent_growth,
       CASE WHEN is_percent_growth=1 THEN CONCAT(growth,'%')
            ELSE CONCAT(CAST(growth*8.0/1024 AS decimal(18,1)),' MB') END AS growth_setting
FROM sys.database_files;
```

**Pause & Inspect:** Treat max_size -1 and service-tier quotas as separate restrictions; never convert percent to MB as if fixed. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Check used transaction-log space

**Why this exists:** A high used percentage does not reveal why log space cannot be reused.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Correlate with log reuse, backups and active transactions. */
SELECT total_log_size_in_bytes/1048576.0 AS total_MB,
       used_log_space_in_bytes/1048576.0 AS used_MB,
       used_log_space_in_percent
FROM sys.dm_db_log_space_usage;
```

**Pause & Inspect:** A high used percentage does not reveal why log space cannot be reused. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Check the log reuse wait

**Why this exists:** Pre-growing cannot overcome a business process that never releases log space indefinitely.  
**Platform:** ALL  
**Permission:** Database metadata  
**Safety:** Read-only metadata

```sql
/* READ ONLY. ACTIVE_TRANSACTION and other reasons need separate fixes. */
SELECT name,log_reuse_wait_desc,recovery_model_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** Pre-growing cannot overcome a business process that never releases log space indefinitely. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Locate file I/O before and after growth

**Why this exists:** Watch both total bytes transferred and per-I/O latency; file growth could coincide with an I/O-heavy task.  
**Platform:** ALL where permitted  
**Permission:** Database performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY: capture before and after at a matching UTC window. */
SELECT f.name,f.type_desc,v.num_of_reads,v.num_of_writes,
       v.io_stall_read_ms,v.io_stall_write_ms
FROM sys.database_files f
JOIN sys.dm_io_virtual_file_stats(DB_ID(),NULL) v ON f.file_id=v.file_id;
```

**Pause & Inspect:** Watch both total bytes transferred and per-I/O latency; file growth could coincide with an I/O-heavy task. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Review current request stalls

**Why this exists:** Correlate the event log or Extended Events timeline; DMV polling alone can miss short growth pauses.  
**Platform:** ALL  
**Permission:** Performance state  
**Safety:** Read-only snapshot

```sql
/* READ ONLY: waiting requests during a growth event may be short-lived. */
SELECT session_id,command,wait_type,wait_time,total_elapsed_time
FROM sys.dm_exec_requests
WHERE session_id<>@@SPID
ORDER BY total_elapsed_time DESC;
```

**Pause & Inspect:** Correlate the event log or Extended Events timeline; DMV polling alone can miss short growth pauses. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Review database engine warnings

**Why this exists:** Error-log strings may not include every fast growth event; supplement with existing telemetry.  
**Platform:** SQL/VM/MI where accessible  
**Permission:** Elevated error-log read permission  
**Safety:** Read-only administrative procedure

```sql
/* READ ONLY; instance-specific access/format. Avoid on Azure SQL DB. */
EXEC sys.xp_readerrorlog 0,1,N'Autogrow';
```

**Pause & Inspect:** Error-log strings may not include every fast growth event; supplement with existing telemetry. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Document approved proactive growth without executing it

**Why this exists:** The chosen size and growth are examples only; never assume they are appropriate for an arbitrary volume.  
**Platform:** SQL/VM/MI; Azure managed behavior differs  
**Permission:** Change-controlled ALTER DATABASE  
**Safety:** Disabled DDL

```sql
/* PRODUCTION-CHANGING EXAMPLE -- DISABLED.
   Calculate size from observed demand, free space and backups first.
ALTER DATABASE [YourDatabase]
 MODIFY FILE (NAME=N'YourLogicalDataFile', SIZE=20480MB, FILEGROWTH=512MB);
*/
```

**Pause & Inspect:** The chosen size and growth are examples only; never assume they are appropriate for an arbitrary volume. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Track approximate data pages by partition

**Why this exists:** Include indexes, LOB growth, future batches, tempdb and log separately in forecasting.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Data usage is not a complete file-free-space forecast. */
SELECT SUM(used_page_count)*8.0/1024 AS used_MB,
       SUM(reserved_page_count)*8.0/1024 AS reserved_MB
FROM sys.dm_db_partition_stats;
```

**Pause & Inspect:** Include indexes, LOB growth, future batches, tempdb and log separately in forecasting. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| Growth events align precisely with pauses | Evaluate measured pre-sizing and growth increment, with disk/quota headroom. |
| File is full or near quota without growth | Capacity incident, error 9002 or database resource cap; escalate immediately. |
| Repeated log growth despite backups | Find log reuse wait, long transactions, replication/AG retention. |
| No growth event matches slowdown | Investigate I/O waits/CPU/locks; do not change file settings blindly. |

#### Diagnostic decision tree — evidence before action

```text
START: Short application stalls correlate with unexpected data or log file growth events.
  IF Growth events align precisely with pauses
    -> Evaluate measured pre-sizing and growth increment, with disk/quota headroom.
  ELSE IF File is full or near quota without growth
    -> Capacity incident, error 9002 or database resource cap; escalate immediately.
  ELSE IF Repeated log growth despite backups
    -> Find log reuse wait, long transactions, replication/AG retention.
  ELSE IF No growth event matches slowdown
    -> Investigate I/O waits/CPU/locks; do not change file settings blindly.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| file growth events in window | 18 | Match event times with application stalls |
| file is_percent_growth | 1 | Interpret growth as a percent, not fixed MB |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 10:23 checkout pauses for 14 seconds. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Peak-hour growth events | 0 | 18 | 0 |
| Order p95 | 220 ms | 14 s | 240 ms |
| Free disk headroom | 28% | 6% | 24% |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **file autogrow data log instant file initialization**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | With approval, provide available headroom/pre-grow the affected file during a low-impact window; retain autogrowth safeguard. |
| Permanent | Forecast working set and log peaks, set deliberate fixed growth and quota alerts, correct unnecessary logging or log reuse delays. |
| Regression | Check backup/restore, storage free space, app p95 and file growth during replay; compare data/log separately. |
| Rollback | Restore old growth policy or smaller target only if feasible and approved; shrinking pre-grown files is generally not an automatic rollback. |

**Immediate:** With approval, provide available headroom/pre-grow the affected file during a low-impact window; retain autogrowth safeguard. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Forecast working set and log peaks, set deliberate fixed growth and quota alerts, correct unnecessary logging or log reuse delays. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Check backup/restore, storage free space, app p95 and file growth during replay; compare data/log separately. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore old growth policy or smaller target only if feasible and approved; shrinking pre-grown files is generally not an automatic rollback. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 056** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: inspect file-growth metadata in a staging copy; drive a controlled insert load against a deliberately small lab file, record growth timing and work latency, then pre-grow to the measured needed capacity in a separate run. Use a disposable database, not tempdb or production files. Validate log reuse state and compare elapsed and operational space cost. Do not call `DBCC SHRINKFILE` between every test on production.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Which file grew and when relative to app latency? What result would falsify the working hypothesis?
2. Was the growth data or log, fixed MB or percentage? What result would falsify the working hypothesis?
3. What volume, quota, backup/reuse and free-space headroom existed? What result would falsify the working hypothesis?
4. Did a new workload cause sustained data/log generation? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **File Autogrowth Pauses Production Queries**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Do not turn off autogrowth until a supported capacity strategy is in place.
- **Field note 2:** A long growth can appear in wait patterns but needs file event correlation.
- **Field note 3:** Related Cases 049 (tempdb log growth) and 060 (shrink/regrow cycle).

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 057 — Too Many Virtual Log Files Slow Recovery {#case-057}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure VMs, and Azure SQL Managed Instance; do not assume Azure SQL Database exposes the same server/host controls.  
**Observed symptom:** Failover and restore times increase in a database whose log is divided into excessive VLFs.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 06:10 a planned failover test overruns the recovery time objective. The primary database had been growing its transaction log in very small increments for years. After the failover, the secondary spends unexpectedly long in recovery. An engineer sees `LOGMGR`-related work and blames replication. The DBA documents the log layout rather than relying on a vague claim: `sys.dm_db_log_info` reports more than 18,000 virtual log files, many small, on the 1.2 TB database in this fictional example.

The team carefully separates VLF count from recovery workload, active transaction rollback and storage latency. A large VLF count can worsen startup/restore/recovery activity, but it is not the only explanation. The DBA cannot perform an emergency shrink-and-regrow as though it were a harmless cleanup: shrinking a log can fail when active VLFs sit near its end; shrinking also changes recovery/backup and capacity characteristics. The team schedules a supported log layout remediation in a recovery-tested maintenance plan, right-sizes growth increments and validates a real test restore and failover. In the sample, failover recovery declines from 18 minutes to four minutes under a comparable log-replay workload.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Failover recovery | 4 min | 18 min | 4.2 min |
| VLF count | 650 | 18,400 | 740 |
| Application availability | within RTO | RTO missed | within RTO |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A filing cabinet with thousands of tiny unlabeled dividers is slower to catalog than a sensible set of sections, even when the documents themselves are identical. Reducing dividers is useful only if the document inventory and retrieval process are also understood.

**Concept 1 —** A transaction-log file is divided into virtual log files (VLFs); creation/layout depends on growth history and SQL Server version.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** An excessive count can increase log-related recovery, startup and restore overhead. There is no universal count that alone proves a failure.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** `sys.dm_db_log_info` and `sys.dm_db_log_stats` expose topology and summary; use version/permission checks.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** A large number of VLFs is distinct from a full transaction log, active-truncation issues and slow log flush storage.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. How many VLFs and how are their sizes distributed?
2. Did the actual failover consume time in analysis/redo/undo or storage?
3. Can the log be reused, and are backups/AGs healthy?
4. What data-loss, restore and recovery-time objectives govern remediation?

#### A case-specific mental model

The symptom in this case is **failover and restore times increase in a database whose log is divided into excessive vlfs**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 057: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 057: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 057: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 057: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Summarize VLF count and active log footprint

**Why this exists:** Large VLF count is a clue; correlate with recovery stopwatch and log-read latency.  
**Platform:** SQL 2017+/VM/MI supported builds  
**Permission:** Server performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Confirm version/function in your target environment. */
SELECT database_id,recovery_model,total_vlf_count,active_vlf_count,
       total_log_size_mb,active_log_size_mb
FROM sys.dm_db_log_stats(DB_ID());
```

**Pause & Inspect:** Large VLF count is a clue; correlate with recovery stopwatch and log-read latency. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — List VLF distribution by physical file

**Why this exists:** Check whether thousands of tiny VLFs arose from repeated small increments.  
**Platform:** SQL 2016 SP2+/VM/MI; verify build  
**Permission:** Performance-state permission  
**Safety:** Read-only

```sql
/* READ ONLY. vlf_size_mb, vlf_active and vlf_sequence_number
   enable a distribution profile for the target database. */
SELECT file_id,vlf_size_mb,vlf_active,vlf_sequence_number
FROM sys.dm_db_log_info(DB_ID())
ORDER BY file_id,vlf_begin_offset;
```

**Pause & Inspect:** Check whether thousands of tiny VLFs arose from repeated small increments. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Group VLF counts by size

**Why this exists:** Distribution can suggest growth history; it does not prove a particular restart time.  
**Platform:** Supported SQL/VM/MI  
**Permission:** Performance-state permission  
**Safety:** Read-only

```sql
/* READ ONLY; group rounded VLF sizes to see the layout. */
SELECT CAST(vlf_size_mb AS decimal(12,1)) AS VLF_MB,
 COUNT(*) AS VLF_count,SUM(CASE WHEN vlf_active=1 THEN 1 ELSE 0 END) AS active_count
FROM sys.dm_db_log_info(DB_ID())
GROUP BY CAST(vlf_size_mb AS decimal(12,1))
ORDER BY VLF_MB;
```

**Pause & Inspect:** Distribution can suggest growth history; it does not prove a particular restart time. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Inspect log file growth policy

**Why this exists:** Repeated small increases often produce large VLF counts; use measured log sizing.  
**Platform:** SQL/VM/MI  
**Permission:** Metadata visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. Growth units 8KB pages unless percent. */
SELECT file_id,name,size*8.0/1024 AS size_MB,
 growth,is_percent_growth
FROM sys.database_files WHERE type=1;
```

**Pause & Inspect:** Repeated small increases often produce large VLF counts; use measured log sizing. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Check log reuse constraints

**Why this exists:** If a truncation blocker persists, file layout changes may be irrelevant or dangerous.  
**Platform:** SQL/VM/MI  
**Permission:** Metadata visibility  
**Safety:** Read-only

```sql
/* READ ONLY. Active log status matters before any sizing work. */
SELECT name,recovery_model_desc,log_reuse_wait_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** If a truncation blocker persists, file layout changes may be irrelevant or dangerous. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Inspect history of last backup/log backups

**Why this exists:** A successful backup record does not replace a tested restore and recovery-time measurement.  
**Platform:** SQL/VM/MI with msdb access  
**Permission:** msdb read permission  
**Safety:** Read-only

```sql
/* READ ONLY. Backup history can be pruned; not proof of recovery. */
SELECT TOP (20) database_name,type,backup_start_date,backup_finish_date,
       backup_size/1048576.0 AS backup_MB
FROM msdb.dbo.backupset
WHERE database_name=DB_NAME()
ORDER BY backup_finish_date DESC;
```

**Pause & Inspect:** A successful backup record does not replace a tested restore and recovery-time measurement. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Measure log file write/read lifetime metrics

**Why this exists:** Recovery can also be constrained by log read latency and redo work, not only VLF topology.  
**Platform:** SQL/VM/MI  
**Permission:** Performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Capture two samples to isolate recovery interval. */
SELECT v.file_id,v.num_of_reads,v.io_stall_read_ms,
       v.num_of_writes,v.io_stall_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id WHERE f.type=1;
```

**Pause & Inspect:** Recovery can also be constrained by log read latency and redo work, not only VLF topology. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Illustrate a future growth policy without changing files

**Why this exists:** A fixed increment should be selected from actual workload/recovery requirements, not copied blindly.  
**Platform:** SQL/VM/MI  
**Permission:** Change-controlled ALTER DATABASE  
**Safety:** Disabled DDL example

```sql
/* PRODUCTION-CHANGING EXAMPLE -- DISABLED.
   Set size/growth based on measured peak log use and free disk space.
ALTER DATABASE [YourDatabase]
 MODIFY FILE (NAME=N'YourLogLogicalName', FILEGROWTH=512MB);
*/
```

**Pause & Inspect:** A fixed increment should be selected from actual workload/recovery requirements, not copied blindly. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| VLF count very high and recovery work dominates | Plan layout remediation and growth policy; verify with a controlled recovery test. |
| VLF count moderate but storage latency poor | Investigate log I/O throughput (Case 052), not shrink surgery. |
| Log truncation waits on active transaction | Address transaction lifecycle (Case 053). |
| Recovery is slow because of large redo/undo backlog | Investigate transaction volume and AG/backup topology separately. |

#### Diagnostic decision tree — evidence before action

```text
START: Failover and restore times increase in a database whose log is divided into excessive VLFs.
  IF VLF count very high and recovery work dominates
    -> Plan layout remediation and growth policy; verify with a controlled recovery test.
  ELSE IF VLF count moderate but storage latency poor
    -> Investigate log I/O throughput (Case 052), not shrink surgery.
  ELSE IF Log truncation waits on active transaction
    -> Address transaction lifecycle (Case 053).
  ELSE IF Recovery is slow because of large redo/undo backlog
    -> Investigate transaction volume and AG/backup topology separately.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| log_stats.total_vlf_count | 18,400 | Investigate size distribution and recovery timing |
| failover recovery | 18 minutes | Compare analysis/redo/undo and storage |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 06:10 a planned failover test overruns the recovery time objective. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Failover recovery | 4 min | 18 min | 4.2 min |
| VLF count | 650 | 18,400 | 740 |
| Application availability | within RTO | RTO missed | within RTO |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **VLF log recovery restore failover sizing**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Extend maintenance communication and preserve recoverability; do not run ad-hoc shrink during failover. |
| Permanent | Use supported controlled log sizing/layout strategy, correct tiny growth settings, validate backups and recovery. |
| Regression | Test recovery on a restore-equivalent database; inspect VLF distribution, duration, log usage and HA lag. |
| Rollback | Restore the prior maintenance runbook and use tested backup/restore recovery plan if file manipulation fails; log layout cannot be simply undone with a SQL ROLLBACK. |

**Immediate:** Extend maintenance communication and preserve recoverability; do not run ad-hoc shrink during failover. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Use supported controlled log sizing/layout strategy, correct tiny growth settings, validate backups and recovery. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Test recovery on a restore-equivalent database; inspect VLF distribution, duration, log usage and HA lag. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore the prior maintenance runbook and use tested backup/restore recovery plan if file manipulation fails; log layout cannot be simply undone with a SQL ROLLBACK. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 057** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: use a small disposable database and compare two log growth policies. Enumerate VLFs after repeated small growth versus controlled larger growth, then perform a test restore and measure relevant phases; avoid drawing strong conclusions from tiny lab files. Confirm log backup/recovery model behavior. Production log shrink/regrow operations must not be part of this lab.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. How many VLFs and how are their sizes distributed? What result would falsify the working hypothesis?
2. Did the actual failover consume time in analysis/redo/undo or storage? What result would falsify the working hypothesis?
3. Can the log be reused, and are backups/AGs healthy? What result would falsify the working hypothesis?
4. What data-loss, restore and recovery-time objectives govern remediation? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **Too Many Virtual Log Files Slow Recovery**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Not every database with >100 VLFs needs emergency action; use recovery evidence and size distribution.
- **Field note 2:** Avoid changing recovery model merely to reduce VLF count.
- **Field note 3:** Related Cases 049 and 056 address growth frequency, Case 071 deals with synchronous commit latency.

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 058 — Index Maintenance Competes with OLTP Work {#case-058}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Customer checkout slows while a nightly index rebuild runs during peak business activity.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

At 09:03 the application team reports that inventory updates are waiting and checkout p95 jumped above four seconds. The DBA sees a scheduled `ALTER INDEX ... REBUILD` running after yesterday's maintenance job was delayed by an infrastructure outage. A developer says that rebuilding fragmented indexes must improve performance. But maintenance is an active workload: it consumes CPU, I/O, log bandwidth and possibly tempdb or memory, and may need locks depending on operation and edition.

The DBA first identifies which index, operation and request is active. The business owner approves a controlled pause of upcoming maintenance steps, but the DBA avoids blindly cancelling a long online or offline rebuild without estimating rollback and lock consequences. The team checks fragmentation **and page density**, usage, scan volume, service-tier limits and the actual query benefit. It turns out that the plan rebuilt nearly every index each night, including small tables, seldom-used indexes and structures with no measurable fragmentation benefit. The durable correction is a targeted maintenance policy, fewer redundant indexes, appropriate online/resumable options *where supported*, and a window that does not compete with checkout. Under comparable load the fictional result improves p95 from 4.2 seconds to 270 ms, with index maintenance still meeting its recovery/change objectives.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Checkout p95 | 240 ms | 4.2 s | 270 ms |
| Log throughput | 19 MB/s | 165 MB/s | 22 MB/s |
| Peak maintenance overlap | None | 38 min | None |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

Resurfacing every road in a city each morning might make roads smooth, but doing it during rush hour could ruin the commute. Maintenance has to improve useful service, not merely leave a green job history.

**Concept 1 —** Index maintenance trades resource consumption for future query benefits; fragmentation percentage alone is not sufficient to justify every rebuild.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Small structures, low scan traffic, and low page density can require different decisions. Measure total workload effect, not just fragmentation.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** Online/resumable index operations are edition, operation, tier and version dependent and may still need short locks or resources.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Reorganize, rebuild and statistics updates differ in resource profile and statistics behavior; do not claim interchangeable effects.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Which index maintenance task coincides with the incident?
2. How much CPU/log/data I/O/tempdb/locking does it consume?
3. Does the target index serve frequently executed queries?
4. Would a narrower policy preserve the actual query SLA with less write overhead?

#### A case-specific mental model

The symptom in this case is **customer checkout slows while a nightly index rebuild runs during peak business activity**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 058: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 058: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 058: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 058: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Find active index maintenance requests

**Why this exists:** `percent_complete` may be unsupported for a particular operation; a 0 value does not prove no progress.  
**Platform:** ALL where permitted  
**Permission:** Performance-state permission  
**Safety:** Read-only snapshot

```sql
/* READ ONLY: view currently executing maintenance commands. */
SELECT session_id,command,status,percent_complete,
       wait_type,blocking_session_id,total_elapsed_time,
       cpu_time,reads,writes
FROM sys.dm_exec_requests
WHERE command LIKE '%INDEX%' OR command LIKE '%ALTER%';
```

**Pause & Inspect:** `percent_complete` may be unsupported for a particular operation; a 0 value does not prove no progress. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Find affected indexes and approximate size

**Why this exists:** Very small indexes rarely justify expensive indiscriminate maintenance.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Index sizes in pages; scan results with index usage. */
SELECT OBJECT_SCHEMA_NAME(p.object_id) AS schema_name,
       OBJECT_NAME(p.object_id) AS table_name,i.name,
       SUM(p.used_page_count)*8.0/1024 AS used_MB
FROM sys.dm_db_partition_stats p
JOIN sys.indexes i ON i.object_id=p.object_id AND i.index_id=p.index_id
WHERE p.index_id>0
GROUP BY p.object_id,i.name
ORDER BY used_MB DESC;
```

**Pause & Inspect:** Very small indexes rarely justify expensive indiscriminate maintenance. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Inspect targeted index physical properties

**Why this exists:** `avg_page_space_used_in_percent` can be unavailable/NULL by mode or structure; don't optimize a single percentage.  
**Platform:** Staging/approved window; ALL  
**Permission:** VIEW DATABASE STATE/performance scope  
**Safety:** Read-only but may consume significant I/O

```sql
/* CONTROLLED ONLY. LIMITED mode reduces detail/overhead; still reads metadata/pages.
   Supply the exact table rather than scanning the entire DB. */
SELECT object_id,index_id,partition_number,page_count,
       avg_fragmentation_in_percent,avg_page_space_used_in_percent
FROM sys.dm_db_index_physical_stats
 (DB_ID(),OBJECT_ID(N'dbo.SalesOrders'),NULL,NULL,'SAMPLED');
```

**Pause & Inspect:** `avg_page_space_used_in_percent` can be unavailable/NULL by mode or structure; don't optimize a single percentage. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Inspect index workload usage

**Why this exists:** High user_updates reflects work maintenance, not a count of individual modified rows.  
**Platform:** SQL/VM/MI; limited scope in DB  
**Permission:** Performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Counters reset on engine restart, database detach and other events. */
SELECT OBJECT_NAME(u.object_id) AS table_name,i.name,
       u.user_seeks,u.user_scans,u.user_lookups,u.user_updates
FROM sys.dm_db_index_usage_stats u
JOIN sys.indexes i ON i.object_id=u.object_id AND i.index_id=u.index_id
WHERE u.database_id=DB_ID() AND u.object_id=OBJECT_ID(N'dbo.SalesOrders');
```

**Pause & Inspect:** High user_updates reflects work maintenance, not a count of individual modified rows. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Check database file write deltas while maintenance runs

**Why this exists:** Large written bytes may make WAL or data I/O the shared bottleneck.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Save two captures around the task. */
SELECT f.name,f.type_desc,v.num_of_writes,v.num_of_bytes_written,
       v.io_stall_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON v.file_id=f.file_id;
```

**Pause & Inspect:** Large written bytes may make WAL or data I/O the shared bottleneck. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Inspect OLTP blocking while maintenance overlaps

**Why this exists:** Maintenance can block other work, but a blocker session ID alone does not establish ownership.  
**Platform:** ALL  
**Permission:** Performance-state scope  
**Safety:** Read-only

```sql
/* READ ONLY. Current blocked sessions; cross-check maintenance request. */
SELECT session_id,command,wait_type,blocking_session_id,
       total_elapsed_time
FROM sys.dm_exec_requests
WHERE blocking_session_id<>0 OR wait_type LIKE 'LCK_M%';
```

**Pause & Inspect:** Maintenance can block other work, but a blocker session ID alone does not establish ownership. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Demonstrate a targeted maintenance command, disabled

**Why this exists:** These options are not universally supported; test and decide whether maintenance is needed in the first place.  
**Platform:** SQL/VM/MI where option supported  
**Permission:** Change control plus edition/tier validation  
**Safety:** Disabled DDL

```sql
/* PRODUCTION-CHANGING EXAMPLE -- DISABLED.
   ONLINE/RESUMABLE compatibility varies by operation, version and tier.
ALTER INDEX [IX_SalesOrders_CustomerID]
 ON dbo.SalesOrders
 REBUILD WITH (ONLINE=ON, RESUMABLE=ON, MAXDOP=2);
*/
```

**Pause & Inspect:** These options are not universally supported; test and decide whether maintenance is needed in the first place. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Check Azure resource pressure during index work

**Why this exists:** Rebuild may consume tier-limited CPU/data/log capacity even without traditional blocking.  
**Platform:** Azure SQL Database only  
**Permission:** Database performance permission  
**Safety:** Read-only

```sql
/* READ ONLY. Relate resource percentages to online business throughput. */
SELECT TOP (20) end_time,avg_cpu_percent,avg_data_io_percent,
       avg_log_write_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

**Pause & Inspect:** Rebuild may consume tier-limited CPU/data/log capacity even without traditional blocking. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| Rebuild active and log/data I/O spikes | Reduce overlap, consider paced/resumable options where supported. |
| Lock waits dominate while index operation runs | Check online/offline phase and lock requirements before any cancellation. |
| No meaningful scan/fragmentation benefit | Review whether the index should be rebuilt at all. |
| Maintenance ends but query is still slow | Query-specific regression remains; Query Store and statistics investigation needed. |

#### Diagnostic decision tree — evidence before action

```text
START: Customer checkout slows while a nightly index rebuild runs during peak business activity.
  IF Rebuild active and log/data I/O spikes
    -> Reduce overlap, consider paced/resumable options where supported.
  ELSE IF Lock waits dominate while index operation runs
    -> Check online/offline phase and lock requirements before any cancellation.
  ELSE IF No meaningful scan/fragmentation benefit
    -> Review whether the index should be rebuilt at all.
  ELSE IF Maintenance ends but query is still slow
    -> Query-specific regression remains; Query Store and statistics investigation needed.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.command | ALTER INDEX | Identify exact maintenance operation and phase |
| log write throughput | 165 MB/s | Test competition with OLTP |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

At 09:03 the application team reports that inventory updates are waiting and checkout p95 jumped above four seconds. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Checkout p95 | 240 ms | 4.2 s | 270 ms |
| Log throughput | 19 MB/s | 165 MB/s | 22 MB/s |
| Peak maintenance overlap | None | 38 min | None |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **index maintenance rebuild reorganize OLTP blocking log**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Move later maintenance steps after business approval; avoid killing unidentified or expensive-to-roll-back operations. |
| Permanent | Use targeted index selection based on size, workload and physical metrics, with supported online/resumable capabilities and scheduling. |
| Regression | Measure insert/update cost, log generation, replica queues, Query Store plans, app p95 and maintenance SLA. |
| Rollback | Restore previous schedule/configuration only if approved; an index rebuild cannot be undone by a simple SQL ROLLBACK once committed. |

**Immediate:** Move later maintenance steps after business approval; avoid killing unidentified or expensive-to-roll-back operations. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Use targeted index selection based on size, workload and physical metrics, with supported online/resumable capabilities and scheduling. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Measure insert/update cost, log generation, replica queues, Query Store plans, app p95 and maintenance SLA. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore previous schedule/configuration only if approved; an index rebuild cannot be undone by a simple SQL ROLLBACK once committed. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 058** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: on a staging copy, measure an OLTP update workload while a targeted large index rebuild runs and while it does not. Capture log file write deltas, lock waits, Query Store CPU, application p95 and any replica-lag analogue. Compare a limited index targeting strategy to blanket rebuild. Never repeat this concurrency test during business-critical production hours.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Which index maintenance task coincides with the incident? What result would falsify the working hypothesis?
2. How much CPU/log/data I/O/tempdb/locking does it consume? What result would falsify the working hypothesis?
3. Does the target index serve frequently executed queries? What result would falsify the working hypothesis?
4. Would a narrower policy preserve the actual query SLA with less write overhead? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **Index Maintenance Competes with OLTP Work**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** A rebuild can affect availability even with ONLINE=ON or RESUMABLE=ON; verify feature support.
- **Field note 2:** Fragmentation metrics are not performance outcomes. Query Store, application p95 and writes matter.
- **Field note 3:** Related Cases 017 (statistics update regression) and 027/028 (index trade-offs).

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 059 — Backups Consume the I/O Bandwidth Needed by Queries {#case-059}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `SQL,VM,MI` — SQL Server on-premises, SQL Server on Azure VMs, and Azure SQL Managed Instance; do not assume Azure SQL Database exposes the same server/host controls.  
**Observed symptom:** Backup windows overlap query peaks and overwhelm the storage path, increasing read latency.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

The BI team reports that every Monday at 01:20 the data warehouse slows. The database is otherwise healthy, and the backup job has always reported success. The storage administrator says the full backup requires its current throughput to meet the backup window. The DBA overlays the query p95 graph with the start/finish of the full backup: the worst query intervals coincide with the period of highest read throughput. Data file read latency doubles and backup media shares the same underlying physical device queue in this fictional environment.

The team does not disable backups to make dashboards faster. They compare database reads, backup device throughput, backup compression CPU, requested buffer memory, competing maintenance tasks and business restore objectives. They reschedule the affected report refresh and adjust the backup destination/parallelism under a tested infrastructure plan, then run a real restore test. The example results show query p95 returning from 8.4 seconds to 440 ms while backup success, duration and recovery objectives remain acceptable. The lesson is not that backups are “bad I/O”; they are a necessary workload that must be planned as deliberately as OLTP traffic.

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Dashboard p95 | 390 ms | 8.4 s | 440 ms |
| Backup completion | 67 min | 65 min | 70 min |
| Restore validation | Pass | Not recently tested | Pass |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

A hospital's laboratory may require nightly shipments of large equipment. The trucks are necessary, but sending them through the ambulance entrance during emergencies is bad resource scheduling.

**Concept 1 —** Backups consume source reads and destination writes, and compression/encryption can add CPU. The impact depends on storage design and schedules.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Backup buffer options can increase memory usage; arbitrary `BUFFERCOUNT` and `MAXTRANSFERSIZE` tuning can cause memory pressure.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** SQL Server native backup operation differs from Azure SQL Database automatic PaaS backups; the latter is outside this case platform scope.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** The business needs tested recoverability, not just a backup job completion timestamp.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. Does backup runtime actually align with SQL/APP degradation?
2. Which source and destination storage paths compete?
3. Is the read I/O volume increased or latency per read increased?
4. Can backup schedule/device placement change without violating RPO/RTO?

#### A case-specific mental model

The symptom in this case is **backup windows overlap query peaks and overwhelm the storage path, increasing read latency**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 059: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 059: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 059: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 059: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Find current backup requests

**Why this exists:** Match UTC start/finish to the application degradation, not only to a job's schedule.  
**Platform:** SQL/VM/MI  
**Permission:** Performance-state permission  
**Safety:** Read-only snapshot

```sql
/* READ ONLY. Some backup types may not expose percent_complete uniformly. */
SELECT session_id,command,status,percent_complete,
       start_time,total_elapsed_time,wait_type,reads,writes
FROM sys.dm_exec_requests
WHERE command LIKE 'BACKUP%';
```

**Pause & Inspect:** Match UTC start/finish to the application degradation, not only to a job's schedule. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Inspect backup history for this database

**Why this exists:** History can be pruned and is not proof of recoverability; restoration must be tested.  
**Platform:** SQL/VM/MI with msdb read permission  
**Permission:** msdb backup history permission  
**Safety:** Read-only

```sql
/* READ ONLY. type D=full, I=differential, L=log. */
SELECT TOP (30) database_name,type,backup_start_date,
 backup_finish_date,backup_size/1048576.0 AS backup_MB,
 compressed_backup_size/1048576.0 AS compressed_MB
FROM msdb.dbo.backupset
WHERE database_name=DB_NAME()
ORDER BY backup_finish_date DESC;
```

**Pause & Inspect:** History can be pruned and is not proof of recoverability; restoration must be tested. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Find backup target devices (sanitize paths)

**Why this exists:** Place source and target paths in the actual storage topology; logical drive letters can share hardware.  
**Platform:** SQL/VM/MI with msdb permission  
**Permission:** Sensitive metadata: redact  
**Safety:** Read-only

```sql
/* READ ONLY. DO NOT publish physical_device_name unredacted. */
SELECT TOP (20) bs.backup_start_date,bs.type,bmf.device_type,
       bmf.physical_device_name
FROM msdb.dbo.backupset bs
JOIN msdb.dbo.backupmediafamily bmf ON bs.media_set_id=bmf.media_set_id
WHERE bs.database_name=DB_NAME()
ORDER BY bs.backup_start_date DESC;
```

**Pause & Inspect:** Place source and target paths in the actual storage topology; logical drive letters can share hardware. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Sample backup-related server waits

**Why this exists:** Wait family is a clue, not a proof that backup is the only consumer.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Compare deltas over equal windows. */
SELECT wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('BACKUPIO','ASYNC_IO_COMPLETION',
 'IO_COMPLETION','PAGEIOLATCH_SH','WRITELOG');
```

**Pause & Inspect:** Wait family is a clue, not a proof that backup is the only consumer. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Observe source database I/O

**Why this exists:** File read throughput vs latency separates unavoidable backup activity from underprovisioned storage.  
**Platform:** SQL/VM/MI  
**Permission:** Server performance state  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Sample twice around backup and query spike. */
SELECT f.name,f.type_desc,v.num_of_reads,v.num_of_bytes_read,
       v.io_stall_read_ms,v.num_of_writes,v.io_stall_write_ms
FROM sys.database_files f
JOIN sys.dm_io_virtual_file_stats(DB_ID(),NULL) v ON v.file_id=f.file_id;
```

**Pause & Inspect:** File read throughput vs latency separates unavoidable backup activity from underprovisioned storage. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Review backup compression configuration

**Why this exists:** Backup options can differ by job; inspect actual job commands and msdb metadata.  
**Platform:** SQL/VM/MI  
**Permission:** VIEW SERVER STATE/config visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. Instance default is not proof of per-backup settings. */
SELECT name,value_in_use
FROM sys.configurations
WHERE name IN ('backup compression default','backup checksum default');
```

**Pause & Inspect:** Backup options can differ by job; inspect actual job commands and msdb metadata. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Show safe example BACKUP syntax as disabled change

**Why this exists:** Never treat a backup to a sample path as executed, nor assume a checksum replaces restore validation.  
**Platform:** SQL/VM/MI  
**Permission:** Approved backup operator  
**Safety:** Disabled backup operation

```sql
/* STATE-CHANGING / I/O-INTENSIVE SAMPLE -- DISABLED.
   Do not replace production backup plan with this example.
BACKUP DATABASE [YourLabDatabase]
 TO DISK = N'X:\isolated_backup_target\lab.bak'
 WITH COPY_ONLY, COMPRESSION, CHECKSUM, STATS=10;
*/
```

**Pause & Inspect:** Never treat a backup to a sample path as executed, nor assume a checksum replaces restore validation. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Assess concurrent SQL request latency

**Why this exists:** Tie the I/O profile to real app requests, not merely to idle background work.  
**Platform:** SQL/VM/MI  
**Permission:** Performance state  
**Safety:** Read-only snapshot

```sql
/* READ ONLY. Compare backup start and app/query request impact. */
SELECT TOP (30) session_id,command,wait_type,cpu_time,
 total_elapsed_time,reads,writes
FROM sys.dm_exec_requests WHERE session_id<>@@SPID
ORDER BY total_elapsed_time DESC;
```

**Pause & Inspect:** Tie the I/O profile to real app requests, not merely to idle background work. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| Backup and query reads overlap on shared I/O queue | Coordinate schedule, QoS or backup target layout without removing recovery coverage. |
| Backup compression maxes CPU but disk latency normal | Investigate CPU compression cost, not storage purchase. |
| No backup correlation in timeline | Look for other jobs, log writes, autogrowth and plan regression. |
| Backup completes quickly but restore fails | Treat as recovery incident: fix backup/restore validity first. |

#### Diagnostic decision tree — evidence before action

```text
START: Backup windows overlap query peaks and overwhelm the storage path, increasing read latency.
  IF Backup and query reads overlap on shared I/O queue
    -> Coordinate schedule, QoS or backup target layout without removing recovery coverage.
  ELSE IF Backup compression maxes CPU but disk latency normal
    -> Investigate CPU compression cost, not storage purchase.
  ELSE IF No backup correlation in timeline
    -> Look for other jobs, log writes, autogrowth and plan regression.
  ELSE IF Backup completes quickly but restore fails
    -> Treat as recovery incident: fix backup/restore validity first.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| request.command | BACKUP DATABASE | Match active backup to app p95 timeline |
| file interval read latency | 31 ms/read | Investigate shared source/destination contention |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

The BI team reports that every Monday at 01:20 the data warehouse slows. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Dashboard p95 | 390 ms | 8.4 s | 440 ms |
| Backup completion | 67 min | 65 min | 70 min |
| Restore validation | Pass | Not recently tested | Pass |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **backup read I/O bandwidth compression restore**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | Under incident command, defer nonessential reports or move a *future* approved backup schedule only while protecting RPO. |
| Permanent | Separate backup destination contention, capacity plan, adjust parallel streams conservatively, and test full + log restore performance. |
| Regression | Verify backup RPO/RTO, consistency, restore chain, CPU, data-file I/O and application p95 under peak. |
| Rollback | Restore previous approved schedule/backup options if backup integrity, completion window or service-level targets regress. |

**Immediate:** Under incident command, defer nonessential reports or move a *future* approved backup schedule only while protecting RPO. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Separate backup destination contention, capacity plan, adjust parallel streams conservatively, and test full + log restore performance. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Verify backup RPO/RTO, consistency, restore chain, CPU, data-file I/O and application p95 under peak. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Restore previous approved schedule/backup options if backup integrity, completion window or service-level targets regress. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 059** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: on a disposable lab database with realistic file size and independent backup storage, compare a representative SELECT workload with and without `BACKUP DATABASE ... TO DISK` running under operator supervision. Collect per-file read latencies, physical IOPS, query p95 and backup completion. Perform a real restore test. Do not run test backups to the production data volume or remove backup schedules.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. Does backup runtime actually align with SQL/APP degradation? What result would falsify the working hypothesis?
2. Which source and destination storage paths compete? What result would falsify the working hypothesis?
3. Is the read I/O volume increased or latency per read increased? What result would falsify the working hypothesis?
4. Can backup schedule/device placement change without violating RPO/RTO? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **Backups Consume the I/O Bandwidth Needed by Queries**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Backup compression can improve I/O throughput while increasing CPU; compare the constrained resource.
- **Field note 2:** Do not disable backups to reduce I/O without a recovery-approved alternative.
- **Field note 3:** Related Cases: 051 reads, 054 asynchronous I/O, and 058 maintenance interference.

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.


---

## Case 060 — Frequent File Shrinks Trigger Repeat Performance Problems {#case-060}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VI — Storage, Log Files and I/O Bottlenecks  
**Author:** Ahsan Kabir  
**Reader-demand estimate:** H (qualitative editorial estimate)  
**Applies to:** `ALL` — SQL Server on-premises, SQL Server on Azure VMs, Azure SQL Database and Azure SQL Managed Instance; version/tier-specific diagnostics apply.  
**Observed symptom:** Database files repeatedly shrink overnight and regrow during business hours, hurting query latency.  
**First evidence:** Incident timing, a matching healthy baseline, live requests, cumulative-counter deltas, file or client telemetry, and execution plans as appropriate.

> **Training and production safety:** Every incident, company, timeline and metric in this chapter is **fictional**. The SQL has **not** been executed against a live server. Adapt identifiers and permissions to your build and tier. A read-only query can still consume substantial resources. Commands that change production state are deliberately placed inside block comments; obtain approved change control before using any variation. Never publish raw customer SQL, credentials, file paths, host names or row values.

### 1. A production incident worth investigating

Every night at 02:00 a scheduled job shrinks database data files “to save storage.” Every morning around 09:00, as new orders arrive, the same files grow again. Support sees short bursts of latency, and the storage dashboard shows a sawtooth capacity pattern. A consultant recommends more RAM; the DBA notices repeated file growth and that some heavily scanned B-tree indexes have worse physical page order after shrink. The diagnosis is not based on fragmentation percentage alone. The DBA correlates shrink job history, growth events, logical reads, workload scans and end-to-end p95.

The on-call team discovers that a legacy job runs `DBCC SHRINKDATABASE` every night. It has no explicit business reason beyond returning a modest amount of temporarily free space. The DBA obtains approval to disable the scheduled shrink while leaving existing file allocation available for reuse. The team forecasts the actual working set, fixes the small file growth settings and creates quota/free-space alerts. On the subsequent peak load, the fictional environment avoids repeated regrowth and its reporting p95 returns from 3.8 seconds to 330 ms. The DBA also investigates whether removing shrink changes backup size expectations, free volume headroom and Azure SQL Database allocated versus used space billing. The lasting fix is capacity governance, not “never reclaim space under any circumstances.”

#### Illustrative incident scoreboard

| Metric | Healthy reference | During incident | After controlled correction |
|---|---|---|---|
| Allocated data | 500 GB | 310→500 GB daily | 500 GB stable |
| Search p95 | 290 ms | 3.8 s | 330 ms |
| Growth events/day | 0 | 25 | 0 |

*The labels in this table summarize the narrative; the detailed like-for-like verification appears later. All values are teaching illustrations, not performance guarantees.*

### 2. The underlying engineering mechanism

Repeatedly flattening and rebuilding a warehouse to save unused floor space makes the property look compact overnight but creates construction delays every morning. Leave room for the predictable operating cycle.

**Concept 1 —** Shrink may move data pages, cause fragmentation and compete for resources; it does not permanently reduce the data needed by the application.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 2 —** Autogrowth after shrink can introduce further pauses, log layout changes and storage fragmentation; together they create a repeatable cycle.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 3 —** A one-time space reclamation after exceptional data deletion can be reasonable with a measured plan; routine automatic shrinking is usually poor policy.

Find a measurable prediction and a possible falsification before changing the system.

**Concept 4 —** Azure SQL Database automatically manages some transaction-log aspects but does not automatically shrink data files; use tier-appropriate file-space guidance.

Find a measurable prediction and a possible falsification before changing the system.

#### Four questions the senior DBA asks before touching production

1. What scheduled command shrinks the files and what business objective does it meet?
2. Does used space return to the former size each day?
3. Are growth events and application latency aligned?
4. Are read plans, page density and physical I/O actually worse after shrink?

#### A case-specific mental model

The symptom in this case is **database files repeatedly shrink overnight and regrow during business hours, hurting query latency**. Prove the direction of causality by comparing work per request, time per I/O, concurrency and client completion time. A wait type names a subsystem; it rarely proves what overloaded it.

Do not tune an unrelated subsystem just to suppress an alert. Predict whether the correction will reduce **work per request**, **time per I/O**, **concurrency pressure** or **client elapsed time**, then test that prediction.

### 3. First-response emergency quick-fix card

| When you see... | First safe response | Do **not** assume... |
|---|---|---|
| User-visible regression | Record UTC start, affected operation and unaffected control | Every slow call has the same root cause |
| Relevant wait rising | Capture a **delta** over a short interval | Lifetime waits locate today's offender |
| One file or job implicated | Link it to active request, query, timeline and host/tier | A file ID identifies the guilty SQL text |
| Proposal to change storage or SQL | Require owner, test, rollback and live monitoring | More capacity always improves query efficiency |
| Metric returns to baseline | Repeat at comparable business concurrency | Quiet-period success is incident closure |


### 4. Stage 1 — Confirm and scope the incident

Record the first bad UTC timestamp, last healthy period, affected endpoints, app p95/p99, errors, throughput, concurrency, SQL build/compatibility, cloud tier, backup/maintenance windows and deployment history. Compare the affected endpoint with one unaffected control at similar traffic. Do not mistake a high resource counter for a business incident without matching impact.

Determine *where* extra time occurs: SQL execution, disk I/O, log flush, worker/lock waits, result consumption or maintenance. Compare timestamp-aligned metrics from the app, Query Store, SQL DMVs and OS/Azure monitors. If the baseline is unavailable, mark it `NOT COLLECTED`; don't fabricate one. Protect customer SQL, credentials and file paths.

**Handoff packet 1:** UTC scope; build and service tier; affected users and business transaction; app p95/errors; comparator; recent changes; owner, operator and rollback approver.

### 5. Stage 2 — Collect evidence before explaining it

Start with a snapshot of requests and history, then obtain two short-interval samples for cumulative waits and I/O. Identify the relevant query, database file, operation or client. An `ALL` case does not grant instance-level DMV support on Azure SQL Database. Test expensive probes in staging or an approved diagnostic window.
#### SQL Script 01 — Establish the evidence timestamp and engine context

**Why this exists:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences.  
**Platform:** ALL; run within the affected database  
**Permission:** Database metadata; some SERVERPROPERTY values may be restricted  
**Safety:** Read-only metadata

```sql
/* Case 060: SCRIPT 01 | READ ONLY. Capture UTC and platform before comparing histories.
   Edition does NOT identify Azure service-tier ceilings; document those separately. */
SELECT SYSUTCDATETIME() AS CapturedUTC, DB_NAME() AS DatabaseName,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, recovery_model_desc, is_query_store_on
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** A comparison is invalid if it crosses different builds, database compatibility levels, workload windows or service tiers without accounting for those differences. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 02 — Inspect live requests and individual waits

**Why this exists:** Find a currently affected request, not merely a long-lived session.  
**Platform:** ALL; Azure SQL Database returns permitted database-scoped visibility  
**Permission:** VIEW SERVER PERFORMANCE STATE or database-appropriate permission depending on version/tier  
**Safety:** Read-only snapshot

```sql
/* Case 060: SCRIPT 02 | READ ONLY. Active request state is point-in-time.
   CPU/elapsed/wait time are ms; logical_reads counts 8 KB pages. */
SELECT TOP (30) r.session_id, r.request_id, r.status,
       r.cpu_time AS cpu_ms, r.total_elapsed_time AS elapsed_ms,
       r.logical_reads, r.reads, r.writes,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.wait_resource, r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**Pause & Inspect:** Find a currently affected request, not merely a long-lived session. A waiting query often accumulates elapsed time with low CPU; completed requests disappear from this view. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 03 — Compare captured Query Store runtime intervals

**Why this exists:** Look for changing plan IDs or CPU/reads per execution at similar business volume.  
**Platform:** ALL, when Query Store is enabled and contains the incident period  
**Permission:** VIEW DATABASE PERFORMANCE STATE or appropriate database permission  
**Safety:** Read-only historical aggregation

```sql
/* Case 060: SCRIPT 03 | READ ONLY. Query Store times are microseconds.
   Weighted CPU/duration per execution; change UTC window before running. */
DECLARE @FromUTC datetimeoffset = DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
  SUM(rs.count_executions) AS executions,
  CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
  CAST(SUM(rs.avg_duration*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms,
  CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,0)) AS avg_logical_reads
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id=rs.plan_id
JOIN sys.query_store_query q ON q.query_id=p.query_id
WHERE i.end_time > @FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY SUM(rs.avg_duration*rs.count_executions) DESC;
```

**Pause & Inspect:** Look for changing plan IDs or CPU/reads per execution at similar business volume. Query Store captures aggregated intervals and cannot by itself prove which parameter caused a slow execution. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 04 — Measure database file-level I/O and separate read from write latency

**Why this exists:** A high read latency does not automatically implicate log writes, and vice versa.  
**Platform:** ALL where permitted; scope to the current database  
**Permission:** Performance-state DMV permission  
**Safety:** Read-only cumulative snapshot

```sql
/* Case 060: SCRIPT 04 | READ ONLY; execute in affected database.
   Lifetime averages hide spikes: save two results and compare DELTAS. */
SELECT DB_NAME(v.database_id) AS database_name, f.file_id, f.name,
       f.type_desc, v.num_of_reads, v.io_stall_read_ms,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0)
            AS decimal(14,2)) AS lifetime_read_ms,
       v.num_of_writes, v.io_stall_write_ms,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0)
            AS decimal(14,2)) AS lifetime_write_ms
FROM sys.dm_io_virtual_file_stats(DB_ID(),NULL) v
JOIN sys.database_files f ON f.file_id=v.file_id
ORDER BY f.file_id;
```

**Pause & Inspect:** A high read latency does not automatically implicate log writes, and vice versa. Cumulative figures must be sampled twice to isolate the incident interval. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 05 — Check AUTO_SHRINK database settings

**Why this exists:** AUTO_SHRINK is one mechanism; inspect scheduled jobs and deployment scripts too.  
**Platform:** ALL where permitted  
**Permission:** Database metadata  
**Safety:** Read-only metadata

```sql
/* READ ONLY. A job can still run manual shrink with auto_shrink OFF. */
SELECT name,is_auto_shrink_on,state_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**Pause & Inspect:** AUTO_SHRINK is one mechanism; inspect scheduled jobs and deployment scripts too. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 06 — Compare file size and growth policy

**Why this exists:** Size and growth pattern alone do not prove that the same data pages are being reused efficiently.  
**Platform:** ALL  
**Permission:** Metadata visibility  
**Safety:** Read-only metadata

```sql
/* READ ONLY. growth is 8 KB pages or percent. */
SELECT file_id,name,type_desc,size*8.0/1024 AS allocated_MB,
       growth,is_percent_growth
FROM sys.database_files;
```

**Pause & Inspect:** Size and growth pattern alone do not prove that the same data pages are being reused efficiently. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 07 — Inspect used vs allocated database pages

**Why this exists:** This metadata excludes some allocation categories; avoid claiming it is exact total used space.  
**Platform:** ALL  
**Permission:** Database performance state  
**Safety:** Read-only

```sql
/* READ ONLY. Compare partition usage with file metadata. */
SELECT SUM(used_page_count)*8.0/1024 AS index_used_MB,
       SUM(reserved_page_count)*8.0/1024 AS index_reserved_MB
FROM sys.dm_db_partition_stats;
```

**Pause & Inspect:** This metadata excludes some allocation categories; avoid claiming it is exact total used space. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 08 — Check SQL Agent job history for shrink operations

**Why this exists:** Catches direct SQL Agent steps, not application or external automation running shrink.  
**Platform:** SQL/VM/MI with Agent/msdb; managed differences  
**Permission:** msdb job metadata read permission  
**Safety:** Read-only

```sql
/* READ ONLY. Job text is sensitive; do not publish without redaction. */
SELECT j.name AS job_name,s.step_id,s.step_name,s.command
FROM msdb.dbo.sysjobs j
JOIN msdb.dbo.sysjobsteps s ON j.job_id=s.job_id
WHERE s.command LIKE '%SHRINK%';
```

**Pause & Inspect:** Catches direct SQL Agent steps, not application or external automation running shrink. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 09 — Locate ongoing shrink requests

**Why this exists:** Use event/job history to prove repeated timing, not this snapshot alone.  
**Platform:** ALL where permitted  
**Permission:** Performance-state permission  
**Safety:** Read-only snapshot

```sql
/* READ ONLY. A transient shrink may finish before this snapshot. */
SELECT session_id,command,status,percent_complete,
 total_elapsed_time,wait_type,reads,writes
FROM sys.dm_exec_requests
WHERE command LIKE '%SHRINK%';
```

**Pause & Inspect:** Use event/job history to prove repeated timing, not this snapshot alone. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 10 — Review index physical condition after changes

**Why this exists:** Fragmentation alone is not proof of application slowdown; examine actual query scans and read counts.  
**Platform:** Staging or controlled diagnostic only  
**Permission:** Database performance permission  
**Safety:** Read-only potentially expensive

```sql
/* STAGING OR APPROVED WINDOW. Target one table, not every index. */
SELECT index_id,page_count,avg_fragmentation_in_percent,
       avg_page_space_used_in_percent
FROM sys.dm_db_index_physical_stats
(DB_ID(),OBJECT_ID(N'dbo.SalesOrders'),NULL,NULL,'SAMPLED');
```

**Pause & Inspect:** Fragmentation alone is not proof of application slowdown; examine actual query scans and read counts. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 11 — Inspect growth and I/O symptoms

**Why this exists:** Repeated read/write pressure and growth correlation justify a sizing review.  
**Platform:** ALL  
**Permission:** Database performance permission  
**Safety:** Read-only cumulative

```sql
/* READ ONLY. Capture twice; look for I/O volume/latency changes. */
SELECT f.name,v.num_of_reads,v.num_of_writes,
       v.io_stall_read_ms,v.io_stall_write_ms
FROM sys.database_files f
JOIN sys.dm_io_virtual_file_stats(DB_ID(),NULL) v ON v.file_id=f.file_id;
```

**Pause & Inspect:** Repeated read/write pressure and growth correlation justify a sizing review. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### SQL Script 12 — Disabled maintenance change example

**Why this exists:** This option change does not stop external scripts or manual DBCC SHRINKFILE calls.  
**Platform:** SQL/VM/MI where controlled  
**Permission:** Change-controlled ALTER DATABASE  
**Safety:** Disabled instance/db option change

```sql
/* PRODUCTION-CHANGING EXAMPLE -- DISABLED.
   Approval must also remove shrink jobs, not only the AUTO_SHRINK option.
ALTER DATABASE [YourDatabase] SET AUTO_SHRINK OFF;
*/
```

**Pause & Inspect:** This option change does not stop external scripts or manual DBCC SHRINKFILE calls. Save UTC and context; an empty result may reflect timing or permissions, not absence of a historical problem.

#### How to build the evidence packet from the scripts

Scripts 01–02 establish context and live requests, Script 03 adds available Query Store history, and Script 04 connects I/O to named files. Run only supported case-specific scripts. Use `(after - before) / elapsed_seconds` for cumulative-counter rates and `delta_io_stall_ms / delta_io_count` for interval latency. Guard zero denominators and resets after restart.

**Handoff packet 2:** request/session and query ID; affected database file or wait family; initial and final counter values; interval duration; application p95; control endpoint; platform caveats; Query Store plan or a note that the plan was unavailable.

### 6. Stage 3 — Isolate the root cause using competing explanations

A senior troubleshooting chapter should not be a single-path treasure hunt. We need a decision that can be disproved. The following branches are alternatives, not a list of commands to execute in sequence:

| Observable evidence | Next test and interpretation |
|---|---|
| Shrinks then growth repeats daily | Disable the approved shrink schedule, pre-size and forecast normal demand. |
| Permanent data archival reduced use by 70% | Evaluate a one-time targeted reclamation after restore/recovery and performance testing. |
| No regrowth but query remains slow | Look for plan regression, storage, blocking or workload growth separately. |
| Large log after shrink is full of active VLFs | Check log reuse/backup/long transactions, not aggressive repeated shrink. |

#### Diagnostic decision tree — evidence before action

```text
START: Database files repeatedly shrink overnight and regrow during business hours, hurting query latency.
  IF Shrinks then growth repeats daily
    -> Disable the approved shrink schedule, pre-size and forecast normal demand.
  ELSE IF Permanent data archival reduced use by 70%
    -> Evaluate a one-time targeted reclamation after restore/recovery and performance testing.
  ELSE IF No regrowth but query remains slow
    -> Look for plan regression, storage, blocking or workload growth separately.
  ELSE IF Large log after shrink is full of active VLFs
    -> Check log reuse/backup/long transactions, not aggressive repeated shrink.
  ELSE -> Evidence insufficient: preserve current state and collect a safer comparison.
```

#### Illustrative diagnostic output (invented DMV-style observation)

| Observation | Example value | Meaning / next check |
|---|---|---|
| sys.databases.is_auto_shrink_on | 1 | Also inspect Agent or external shrink scripts |
| growth events/day | 25 | Compare shrink/regrowth loop with app latency |

These cells are simulated instructional values, not actual DMV output. Validate field names against the target version and the numbered scripts above.

#### Interpret the fictional before/after evidence carefully

Every night at 02:00 a scheduled job shrinks database data files “to save storage. That is only the opening symptom. A defensible root-cause statement also specifies the **named subsystem**, the **same-window delta**, the **measured workload change or resource restriction**, and the **isolated improvement after changing the suspected factor**. If the controlled test produces no material movement, return to the alternate branches rather than increasing the size of the proposed fix.

**Counterfactual A:** With matching SQL/params/data, isolate the suspected resource or job in staging. If the wait falls but excess reads remain, the cause is incomplete. **Counterfactual B:** Repeat at incident-level concurrency and check p95/p99; a one-user improvement is not production proof. Maintain exact business-result parity.

#### Example diagnostic outcome for the case

| Business or technical measure | Healthy | During incident | After approved correction |
|---|---|---|---|
| Allocated data | 500 GB | 310→500 GB daily | 500 GB stable |
| Search p95 | 290 ms | 3.8 s | 330 ms |
| Growth events/day | 0 | 25 | 0 |

*Illustrative, invented measurements. These are the sort of values to collect, **not** an assertion that a live fix was performed or a universal tuning target.*

**Provisional root-cause formulation:** The scenario is most consistent with a workload/resource mechanism involving **shrink regrow autogrowth fragmentation capacity**. Confirm it only if the requested interval evidence, comparative test and actual system behavior agree; otherwise retain it as a leading hypothesis.

**Handoff packet 3:** chosen hypothesis; competing explanations ruled out or still open; matching time windows; representative parameter set; quantified read/write/wait deltas; result-parity validation plan.


### 7. Stage 4 — Mitigate safely under incident command

Contain the **smallest proved contributor** under change control. Record the business owner, authorized DBA, exact scope, implementation time, side effects, monitor and rollback trigger. Avoid blind restarts, bulk cache clearing and `KILL`; cancelling a transaction can trigger a long rollback. Preserve evidence before altering a report schedule, storage policy, query or backup plan. A successful mitigation should protect business transactions, not merely make one chart green.

### 8. Stage 5 — Apply the lasting correction

On representative staging data, compare plans and result correctness, including SQL reads/CPU, file latency, log bytes, write throughput, concurrency, backup/restore and HA implications. The test should isolate one change at a time. A faster query that harms OLTP, recovery or data accuracy fails. Storage changes require capacity and backup-owner review; application transaction or export changes require agreement on semantics.

### 9. Stage 6 — Verify and close

Repeat incident-like traffic with matching parameters, concurrency, application location and data volume. Compare database wait **rates** and I/O deltas, application p95/p99, business completions/minute, retry/timeouts and storage headroom. For log and backup cases verify recoverability. Assign a baseline-dependent alert and named owner. If the required peak-load retest is missing, document provisional—not confirmed—closure.
#### Case-specific choices: emergency containment versus permanent engineering

| Kind | Action and design guardrail |
|---|---|
| Immediate | With owner approval disable the next scheduled shrink, not the ongoing business database. |
| Permanent | Base file size on normal high-water mark and future demand; reclaim exceptional excess only through an approved maintenance plan. |
| Regression | Measure regrowth, file free space, index read efficiency, backup/restore chain, p95 and storage cost. |
| Rollback | Re-enable prior approved job only with documented justification; reverting a shrink may require reallocation and carries overhead. |

**Immediate:** With owner approval disable the next scheduled shrink, not the ongoing business database. Tie approval and rollback to an observable business and technical threshold.

**Permanent:** Base file size on normal high-water mark and future demand; reclaim exceptional excess only through an approved maintenance plan. Tie approval and rollback to an observable business and technical threshold.

**Regression:** Measure regrowth, file free space, index read efficiency, backup/restore chain, p95 and storage cost. Tie approval and rollback to an observable business and technical threshold.

**Rollback:** Re-enable prior approved job only with documented justification; reverting a shrink may require reallocation and carries overhead. Tie approval and rollback to an observable business and technical threshold.

#### What makes the permanent solution acceptable?

The intervention for **Case 060** must reduce app-visible delay while maintaining throughput, transaction correctness and recovery objectives. Capture before/after plans where available, Query Store intervals, per-file I/O deltas, any log or index-write overhead, test concurrency, actual change ticket and rollback conditions. Infrastructure scaling additionally needs cost and capacity justification.

**Handoff packet 4–6:** approved mitigations and their expiration; staging results; SQL/application regression results; production change ticket; rollback trigger; proof of recovery under incident-like load; monitoring owner.

### 10. Stage 7 — Instructor-led DBA laboratory and publication validation

**Objective.** Lab: restore a staging database, measure query scan reads and file size before/after a one-time controlled shrink *only in that throwaway database*; let a representative ingest batch regrow it and observe event counts and query p95. Then test leaving the space allocated. Compare physical I/O, logical reads, index page density, log reuse and actual business query correctness. Do not run shrink repeatedly against production to collect a graph.

#### Lab safety and setup

Use a disposable restored or synthetic database. Record build, compatibility, Query Store, row counts and storage tier. Never create artificial storage pressure, backup contention or long locks against production. Mark results `LAB` or `SIMULATED`, not `OBSERVED IN PRODUCTION`.

#### Instructor walkthrough

1. **Predict.** Write down which metric should worsen: number of reads, time per read, number of log flushes, time per flush, output rows, maintenance I/O or recovery phase. Explain why that particular quantity matches the case title.
2. **Observe.** Execute the read-only, platform-compatible scripts and capture snapshots with UTC timestamps; where the query can be expensive, constrain the lab workload or use an existing plan.
3. **Challenge the hypothesis.** Select one alternate explanation from the decision table and predict what its data would look like. Obtain a second measurement that could refute your first guess.
4. **Change only one factor.** In the disposable environment, test the case-specific remediation under documented approval. Keep all production-changing sample commands disabled in the book manuscript.
5. **Reconcile.** Compare the business result set, counts, checksums or ledger invariants as appropriate, then repeat under realistic concurrent sessions and a representative row volume.
6. **Explain.** Present a two-minute incident handoff: starting symptom, strongest evidence, competing explanation, safe containment, lasting correction, rollback, and the specific monitoring threshold chosen from the baseline.

#### Pause & Inspect — instructor questions

1. What scheduled command shrinks the files and what business objective does it meet? What result would falsify the working hypothesis?
2. Does used space return to the former size each day? What result would falsify the working hypothesis?
3. Are growth events and application latency aligned? What result would falsify the working hypothesis?
4. Are read plans, page density and physical I/O actually worse after shrink? What result would falsify the working hypothesis?

#### Micro-Challenge

A colleague says, “The wait went down, so the issue is fixed.” Draft a three-sentence response explaining why that observation is incomplete for **Frequent File Shrinks Trigger Repeat Performance Problems**. Name at least one business metric and one counterfactual test. The best response distinguishes technical efficiency from service-level success and recognizes when more capacity or a narrower query merely relocates the bottleneck.

#### Senior DBA field notes from the trenches

- **Field note 1:** Do not use shrink as routine index maintenance.
- **Field note 2:** Allocated space is not the same as used data, and cloud billing/quota effects depend on service tier.
- **Field note 3:** Related Cases 056 (autogrowth) and 057 (VLF count).

#### Examiner's checklist — pass/fail

- [ ] Can explain the difference between the observed symptom and the proved root cause.
- [ ] Identified platform-limited DMVs or features and named a safe alternative.
- [ ] Captured at least two aligned counter samples when dealing with cumulative metrics.
- [ ] Distinguished read work, write work, waiting and client time as relevant.
- [ ] Preserved business semantics, row counts and transaction/recovery obligations.
- [ ] Documented owner, approval, rollback, error threshold and expiry of mitigations.
- [ ] Demonstrated a like-for-like load test and an unaffected control operation.
- [ ] Wrote the quick-fix card in language a 3 AM DBA can act on safely.


#### Production change record and rollback card

| Field | Required evidence |
|---|---|
| UTC incident and deployment window | Timestamp of first symptom, last healthy, intervention, validation |
| Business owner/DBA operator | Approval and who may reverse the change |
| Scope | Exact database, query, application, file or maintenance job |
| Prechange evidence | Wait/file deltas, plan, transaction volume, p95, error rate |
| Change and side effects | What changed, expected impact on writes, replicas, backups, recovery |
| Abort/rollback threshold | Explicit SLA regression, errors, new waits, storage headroom |
| Verification | Matching load and parameters, result parity, SQL and application metrics |
| Monitoring | Metric owner, frequency, severity and next review date |

> **Instructor's closing rule:** Troubleshoot *the mechanism*, not the label of a wait or a dashboard gauge. An apparent I/O bottleneck can be caused by unnecessary I/O, a long transaction, application result consumption or background maintenance. A reliable DBA tells the difference by measuring it and can prove that the correction did not damage another workload.

