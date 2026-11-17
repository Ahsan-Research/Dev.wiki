



# Part VIII — Always On, Hybrid Connectivity and Availability {#part-08}

*Investigate data movement, failover and hybrid application paths.*

## Case 071 — HADR_SYNC_COMMIT Slows User Transactions {#case-071}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Checkout COMMIT latency rises despite ordinary query CPU and acceptable local log flush duration.  
**Primary starting evidence:** Request-level HADR_SYNC_COMMIT wait deltas, synchronous replica health, network RTT, secondary hardening time.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

At 10:18 AM the order service begins taking six seconds to confirm payments. The developers show a simple UPDATE that used to complete in under 90 milliseconds. CPU is 34 percent. Logical reads have not increased. A DBA catches an active checkout request waiting on HADR_SYNC_COMMIT. Someone suggests rebuilding the order index; the senior DBA asks how an index rebuild would make a remote secondary acknowledge a hardened log block any faster. The team finds the secondary log volume is taking much longer to complete writes after a storage policy change. The transport RTT is also elevated, but the distinguishing evidence is the sudden secondary log-write latency. Nobody switches synchronization to asynchronous during the incident without a business-level data-loss decision.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Checkout SQL p95 | 90 ms | 5,800 ms | 110 ms |
| HADR_SYNC_COMMIT delta | 22 ms/s | 4,500 ms/s | 35 ms/s |
| Secondary log write p95 | 3 ms | 65 ms | 4 ms |
| Completed orders/min | 1,050 | 630 | 1,030 |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

Synchronous commit is a durability agreement, not a promise that the secondary redo thread has already replayed every change. A synchronous primary must receive the required remote harden acknowledgment before it treats that transaction commit as complete. The path includes generating and locally hardening log records, shipping them, remote hardening, and communicating the acknowledgment. The observed HADR_SYNC_COMMIT time can include transport and secondary response delays; it does not by itself isolate a network fault. Redo can lag after hardening without extending the normal synchronous commit boundary in the same way.

**Think of it this way:** A cashier waits for a second office to acknowledge that the signed receipt has reached its fireproof safe. The second office can file the paper later; filing is redo, safe receipt acknowledgment is hardening. If the courier is slow or the safe clerk is delayed, the cashier waits even if the store is not busy.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Acknowledgment-path exercise.** Draw five boxes for local log flush, capture/send, remote receive, remote harden, and acknowledgment back to the primary. Put a UTC timestamp on each boundary using supported XE, PerfMon, application and infrastructure telemetry. Do not place secondary redo between harden and the normal synchronous commit acknowledgment: redo is a different stage. When multiple synchronous secondaries exist, establish which replica is holding the critical path. Two replicas can report healthy at a coarse interval while one experiences intermittent log I/O stalls.

An important practical trap is to inspect only the primary data-drive latency. Synchronous commit can be delayed by the remote secondary log drive even if the data-drive read performance looks fine. The query plan and local CPU might be completely ordinary. Conversely, slow primary WRITELOG means the local durable step is already delayed; assigning every commit delay to HADR_SYNC_COMMIT would be another false conclusion. Measure each contributor before recommending expensive changes.

When executives ask why not simply use asynchronous commit, show the durability contract in human terms. With asynchronous-commit, a committed local transaction may not yet be hardened remotely if disaster strikes. That can be acceptable for some remote DR copies and unacceptable for other business operations. Include the failover playbook and current RPO in the approval record. A latency improvement without the recovery-risk line item is not a complete engineering recommendation.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Checkout COMMIT latency rises despite ordinary query CPU and acceptable local log flush duration**. The first evidence to request is **Request-level HADR_SYNC_COMMIT wait deltas, synchronous replica health, network RTT, secondary hardening time**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 02 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 03 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 04 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Inspect cumulative Always On and log waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 05 — INSPECT CUMULATIVE ALWAYS ON AND LOG WAITS */
/* Since last SQL startup or counter reset: NOT a live per-second rate. */
SELECT wait_type, waiting_tasks_count, wait_time_ms, signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('HADR_SYNC_COMMIT','WRITELOG',
                    'HADR_DATABASE_FLOW_CONTROL',
                    'HADR_TRANSPORT_FLOW_CONTROL','REDO_SYNC')
ORDER BY wait_time_ms DESC;
```

**Interpretation.** Compare matching 30- or 60-second deltas. Large lifetime totals without incident-window alignment cannot prove current latency. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 06 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Discover AG performance counters without guessing instance names

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 07 — DISCOVER AG PERFORMANCE COUNTERS WITHOUT GUESSING INSTANCE NAMES */
/* Discover relevant counter paths; interpretation requires counter type. */
SELECT TOP (80) object_name,counter_name,instance_name,cntr_type,cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%Availability Replica%'
   OR object_name LIKE '%Database Replica%'
ORDER BY object_name,counter_name,instance_name;
```

**Interpretation.** Use Performance Monitor or two timestamped samples for rate-type counters. An unqualified cntr_value labelled /sec is not necessarily an instantaneous rate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Compare queue movement across a bounded interval

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY + 10s wait. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 08 — COMPARE QUEUE MOVEMENT ACROSS A BOUNDED INTERVAL */
/* Run on primary. Capture two points WITHOUT resetting DMV counters. */
DECLARE @a TABLE(replica_id uniqueidentifier,group_database_id uniqueidentifier,
                 send_kb bigint,redo_kb bigint);
INSERT @a SELECT replica_id,group_database_id,
                 log_send_queue_size,redo_queue_size
FROM sys.dm_hadr_database_replica_states;
WAITFOR DELAY '00:00:10';
SELECT s.replica_id,s.group_database_id,
       a.send_kb AS SendAtStartKB,s.log_send_queue_size AS SendNowKB,
       s.log_send_queue_size-a.send_kb AS SendDeltaKB,
       a.redo_kb AS RedoAtStartKB,s.redo_queue_size AS RedoNowKB,
       s.redo_queue_size-a.redo_kb AS RedoDeltaKB
FROM sys.dm_hadr_database_replica_states AS s
JOIN @a AS a ON a.replica_id=s.replica_id
 AND a.group_database_id=s.group_database_id;
```

**Interpretation.** These are changes in queue inventory, not bytes/sec send or redo throughput. Verify no failover or replica restart occurred between samples. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Inspect database transaction log generation

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 09 — INSPECT DATABASE TRANSACTION LOG GENERATION */
/* SQL Server/VM/MI. Single-point PerfMon rate counters need a delta. */
SELECT object_name, counter_name, instance_name, cntr_type, cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Log Bytes Flushed/sec', 'Log Flushes/sec',
                       'Log Flush Wait Time')
ORDER BY object_name,instance_name,counter_name;
```

**Interpretation.** Compare the same counter, instance and counter type at two timestamps. Rising generation without rising transport can produce a send queue. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 10 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 11 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 071 / SCRIPT 12 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| HADR_SYNC_COMMIT rises; secondary log file writes rise | Remote hardening is plausible. Compare secondary file-I/O deltas and storage-provider latency. |
| HADR_SYNC_COMMIT rises; network RTT/jitter rises | Transport/acknowledgment path is plausible; compare route and packet-loss windows. |
| Only WRITELOG rises on primary | Diagnose local log flush rather than assuming synchronous AG overhead; see Case 052. |
| Redo queue rises but commit response stays healthy | Separate replay/reader freshness from hardening; see Case 072. |

#### How the evidence resolves our fictional incident

Observed checkout session 86 shows HADR_SYNC_COMMIT while SQL CPU is 8 ms and elapsed time is 2,740 ms. The primary reports a synchronized, connected secondary; the secondary log volume shows a sharp rise in sampled write latency. The controlled storage repair reduces both secondary write latency and checkout p95. This supports the root-cause hypothesis in the fictional incident; a real case needs its own timestamps.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Coordinate with the secondary storage and availability owners. If an approved noisy workload can be paused on the secondary, do so with an explicit RTO/RPO check; otherwise repair the degraded log-storage service or transport path. Keep an incident commander responsible for preserving the synchronous protection objective.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** If the storage change raises errors or the secondary stops hardening, revert to the previous approved storage policy and follow the HA runbook. Never force failover or relax synchronization silently. Capture before/after queue and wait samples for both replicas.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Remove the proven secondary log-disk bottleneck, review disk caching and throughput design with the infrastructure team, and isolate scheduled heavy writes where possible. Check the AG health, secondary log volume, network route and workload intervals together. Any topology or mode change requires a formal durability trade-off; asynchronous mode could reduce commit latency at the cost of potential data loss.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Checkout SQL p95 | 90 ms | 5,800 ms | 110 ms |
| HADR_SYNC_COMMIT delta | 22 ms/s | 4,500 ms/s | 35 ms/s |
| Secondary log write p95 | 3 ms | 65 ms | 4 ms |
| Completed orders/min | 1,050 | 630 | 1,030 |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** In a nonproduction two-replica synchronous AG, record controlled transaction commits on the primary and collect per-interval HADR_SYNC_COMMIT and secondary log write samples. Introduce only an approved, reversible artificial storage workload on the secondary, then remove it. Explain why a growing redo queue alone does not prove the commit bottleneck.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 071.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Checkout COMMIT latency rises despite ordinary query CPU and acceptable local log flush duration.  
**First evidence:** Request-level HADR_SYNC_COMMIT wait deltas, synchronous replica health, network RTT, secondary hardening time.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Coordinate with the secondary storage and availability owners. If an approved noisy workload can be paused on the secondary, do so with an explicit RTO/RPO check; otherwise repair the degraded log-storage service or transport path. Keep an incident commander responsible for preserving the synchronous protection objective.  
**Permanent direction:** Remove the proven secondary log-disk bottleneck, review disk caching and throughput design with the infrastructure team, and isolate scheduled heavy writes where possible. Check the AG health, secondary log volume, network route and workload intervals together. Any topology or mode change requires a formal durability trade-off; asynchronous mode could reduce commit latency at the cost of potential data loss.  
**Rollback:** If the storage change raises errors or the secondary stops hardening, revert to the previous approved storage policy and follow the HA runbook. Never force failover or relax synchronization silently. Capture before/after queue and wait samples for both replicas.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 052, Case 072, Case 073, Case 076. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 072 — Secondary Replica Redo Queue Keeps Growing {#case-072}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Read-only secondary shows increasingly stale reports, and its redo queue grows while data is already received.  
**Primary starting evidence:** redo_queue_size, redo_rate, hardening/redo timestamps, secondary CPU/I/O, concurrent reporting demand.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

At 1:40 PM, the finance dashboard on a readable secondary shows a customer balance from 20 minutes ago while the primary is current. The database team checks connectivity and finds the AG connected. Incoming log blocks are being hardened, but the redo queue grows during an expensive analytics report. A developer claims the network is dropping packets; the DBA observes that the send queue stays small. That mismatch points downstream of transport, toward replay contention. A particularly intensive index maintenance operation on the secondary is ruled out because a secondary cannot rebuild the AG database in the same manner as a writable primary. The team instead discovers concurrent read queries contending for the secondary’s data I/O and CPU, delaying redo.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Secondary redo queue | 40 MB | 9.2 GB | 55 MB |
| Redo rate | 38 MB/s | 7 MB/s | 41 MB/s |
| Read-only report freshness | < 20 sec | 17 min | < 30 sec |
| Reporting p95 | 0.8 sec | 19 sec | 1.0 sec |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

A secondary AG replica has at least two different duties: harden log records and redo them into data pages. A log record can be safely hardened even while the visible database page on a readable secondary has not been updated. Redo-queue backlog affects freshness and can affect failover recovery time. It must be distinguished from the log-send queue on the primary: the latter means data has not completed transport. Redo throughput may be limited by I/O contention, CPU pressure, long-running read operations, blocking around redo work, or workload bursts, and the reported redo_rate is an average across active redo time rather than an unconditional current bandwidth measure.

**Think of it this way:** A warehouse receives delivery boxes at the loading dock and signs for them immediately. Staff unpack those boxes onto shelves later. A full unpacking queue does not mean trucks stopped arriving; it means shelf placement cannot keep up.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Queue arithmetic and caveat.** A rough queue-drain estimate can be explored as `backlog KB / net drain KB per second`, but this is not a trustworthy RTO/RPO promise unless the queue source, rate definition, workload generation rate, and sampling period are understood. Some DMV rate fields describe recent active processing rather than a continuous interval average. A queue that temporarily rises during an import and returns to baseline may be acceptable; a queue whose slope remains positive is a capacity or service problem until proven otherwise.

Check whether the queue is upstream or downstream of hardening. An unsent log block has different durability implications from a hardened block awaiting redo. Ask for a time-series chart from both replicas with aligned clocks and labels for `log_send_queue_size` and `redo_queue_size`. The same word “lag” often hides two entirely different engineering problems, which is why the chapter keeps them separate.

An availability design needs both a **freshness** objective for readable secondaries and an **RPO/RTO** objective for disaster recovery. The first matters when reports must show recent transactions; the second matters when another site must accept production after a disaster. A mitigation that speeds one metric may worsen the other, so acceptance testing must include both.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Read-only secondary shows increasingly stale reports, and its redo queue grows while data is already received**. The first evidence to request is **redo_queue_size, redo_rate, hardening/redo timestamps, secondary CPU/I/O, concurrent reporting demand**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 02 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 03 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Compare queue movement across a bounded interval

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY + 10s wait. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 04 — COMPARE QUEUE MOVEMENT ACROSS A BOUNDED INTERVAL */
/* Run on primary. Capture two points WITHOUT resetting DMV counters. */
DECLARE @a TABLE(replica_id uniqueidentifier,group_database_id uniqueidentifier,
                 send_kb bigint,redo_kb bigint);
INSERT @a SELECT replica_id,group_database_id,
                 log_send_queue_size,redo_queue_size
FROM sys.dm_hadr_database_replica_states;
WAITFOR DELAY '00:00:10';
SELECT s.replica_id,s.group_database_id,
       a.send_kb AS SendAtStartKB,s.log_send_queue_size AS SendNowKB,
       s.log_send_queue_size-a.send_kb AS SendDeltaKB,
       a.redo_kb AS RedoAtStartKB,s.redo_queue_size AS RedoNowKB,
       s.redo_queue_size-a.redo_kb AS RedoDeltaKB
FROM sys.dm_hadr_database_replica_states AS s
JOIN @a AS a ON a.replica_id=s.replica_id
 AND a.group_database_id=s.group_database_id;
```

**Interpretation.** These are changes in queue inventory, not bytes/sec send or redo throughput. Verify no failover or replica restart occurred between samples. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Look for heavy readers on the secondary

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 05 — LOOK FOR HEAVY READERS ON THE SECONDARY */
/* Run on intended readable secondary while reports are slow. */
SELECT TOP(20) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       s.host_name,s.program_name, r.cpu_time, r.total_elapsed_time,
       r.logical_reads,r.wait_type,r.status
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1 AND r.session_id<>@@SPID
ORDER BY r.logical_reads DESC;
```

**Interpretation.** Compare reports to redo activity and I/O. A report-heavy secondary can be slower than the primary and may compete with redo even if data movement is healthy. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 06 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 07 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Discover AG performance counters without guessing instance names

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 08 — DISCOVER AG PERFORMANCE COUNTERS WITHOUT GUESSING INSTANCE NAMES */
/* Discover relevant counter paths; interpretation requires counter type. */
SELECT TOP (80) object_name,counter_name,instance_name,cntr_type,cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%Availability Replica%'
   OR object_name LIKE '%Database Replica%'
ORDER BY object_name,counter_name,instance_name;
```

**Interpretation.** Use Performance Monitor or two timestamped samples for rate-type counters. An unqualified cntr_value labelled /sec is not necessarily an instantaneous rate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Capture recent cached query CPU and reads

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 09 — CAPTURE RECENT CACHED QUERY CPU AND READS */
/* Requires plan-cache visibility; cumulative while plans remain cached. */
SELECT TOP(15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
            NULLIF(qs.execution_count,0) AS decimal(18,0)) AS AvgLogicalReads,
       qs.last_execution_time
FROM sys.dm_exec_query_stats AS qs
ORDER BY qs.total_worker_time DESC;
```

**Interpretation.** A slow report after routing/failover might be caused by a different cached plan rather than replica transport. Compare equivalent parameters and statistics. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 10 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 11 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 12 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 13 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 072 / SCRIPT 13 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Send queue flat, redo queue rising | Transport is adequate; inspect secondary redo demand, read workload and I/O. |
| Both send and redo queues rise | Diagnose upstream transport and secondary replay separately. |
| Redo rate falls only under reports | Investigate read workload, resource contention and scheduling. |
| Redo queue rises briefly then drains | This may be a healthy burst rather than sustained failure; compare RTO and freshness targets. |

#### How the evidence resolves our fictional incident

Example values show 9.2 GB pending redo while send backlog is 18 MB, the secondary is connected, and the redo rate falls when 120 reports start. After a controlled reduction in report concurrency, the redo queue drains. That is a supported scenario, not evidence that every readable secondary is fixed by throttling reports.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Work with reporting owners to throttle the one proven expensive report path or move noncritical analytics off the constrained secondary. Preserve important read-only access and track whether backlog drains. Do not suspend data movement as a first step; it usually worsens freshness.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Restore report routing and concurrency if approved changes worsen primary performance. Revert storage or scale changes through the infrastructure process. Monitor both send/redo queues and confirm no data movement suspension before closure.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Tune expensive secondary read queries, match secondary compute/storage to combined reporting and redo demand, and adjust report schedules or routing. Validate index strategy on the primary because the same physical design is replayed on replicas. Include failover recovery-time tests and read-freshness SLAs, not only CPU gains.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Secondary redo queue | 40 MB | 9.2 GB | 55 MB |
| Redo rate | 38 MB/s | 7 MB/s | 41 MB/s |
| Read-only report freshness | < 20 sec | 17 min | < 30 sec |
| Reporting p95 | 0.8 sec | 19 sec | 1.0 sec |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** Build a test AG with a readable secondary. Generate a bounded insert workload on the primary while issuing a controlled read-heavy report on the secondary. Record redo queue changes, incoming harden rate, and report p95; stop the load and observe catch-up. Use small synthetic data only and avoid failover in the lab.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 072.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Read-only secondary shows increasingly stale reports, and its redo queue grows while data is already received.  
**First evidence:** redo_queue_size, redo_rate, hardening/redo timestamps, secondary CPU/I/O, concurrent reporting demand.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Work with reporting owners to throttle the one proven expensive report path or move noncritical analytics off the constrained secondary. Preserve important read-only access and track whether backlog drains. Do not suspend data movement as a first step; it usually worsens freshness.  
**Permanent direction:** Tune expensive secondary read queries, match secondary compute/storage to combined reporting and redo demand, and adjust report schedules or routing. Validate index strategy on the primary because the same physical design is replayed on replicas. Include failover recovery-time tests and read-freshness SLAs, not only CPU gains.  
**Rollback:** Restore report routing and concurrency if approved changes worsen primary performance. Revert storage or scale changes through the infrastructure process. Monitor both send/redo queues and confirm no data movement suspension before closure.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 071, Case 073, Case 074, Case 078. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 073 — Availability Group Send Queue Creates Data Lag {#case-073}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Remote secondary reports growing send backlog and threatens the recovery point objective.  
**Primary starting evidence:** Primary log_send_queue_size and rate, new log bytes, connected/flow-control state, remote link telemetry.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

At 6:35 PM, a disaster-recovery dashboard shows that one asynchronous secondary is falling behind after the day’s largest ETL load. The secondary CPU is modest and redo is keeping up with the blocks it receives. The primary send queue, however, has grown to 14 GB, and the effective log-send rate trails the rate at which the ETL generates log. A network engineer notes that the link has high nominal bandwidth. The DBA explains that nominal link speed alone cannot guarantee low RTT or effective AG transport throughput. The team aligns packet-loss and route-change telemetry with AG flow-control counters before deciding whether the root is a transient traffic burst or persistent transport degradation.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Primary send queue | 85 MB | 14.0 GB | 95 MB |
| Log generated rate | 25 MB/s | 88 MB/s | 27 MB/s |
| Effective send rate | 31 MB/s | 17 MB/s | 32 MB/s |
| Estimated RPO risk | < 30 sec | minutes growing | within policy |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

A log-send queue counts log not yet sent from the primary to a particular secondary database-replica pair. It is a different metric from redo backlog. Asynchronous operation does not hold normal commits for remote harden acknowledgment, so a send queue can quietly expand while users keep committing. This can increase potential data loss during a disaster. Effective throughput depends on log generation, capture, transport acknowledgments, flow control, RTT, packet loss, workload bursts and replica health. A single queue measurement is insufficient; watch its slope with matching time windows.

**Think of it this way:** A central office prints signed contracts faster than the courier can ship them to the branch. The branch may have an empty filing desk because the envelopes have not arrived. Adding branch clerks does not clear contracts waiting at headquarters.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Queue arithmetic and caveat.** A rough queue-drain estimate can be explored as `backlog KB / net drain KB per second`, but this is not a trustworthy RTO/RPO promise unless the queue source, rate definition, workload generation rate, and sampling period are understood. Some DMV rate fields describe recent active processing rather than a continuous interval average. A queue that temporarily rises during an import and returns to baseline may be acceptable; a queue whose slope remains positive is a capacity or service problem until proven otherwise.

Check whether the queue is upstream or downstream of hardening. An unsent log block has different durability implications from a hardened block awaiting redo. Ask for a time-series chart from both replicas with aligned clocks and labels for `log_send_queue_size` and `redo_queue_size`. The same word “lag” often hides two entirely different engineering problems, which is why the chapter keeps them separate.

An availability design needs both a **freshness** objective for readable secondaries and an **RPO/RTO** objective for disaster recovery. The first matters when reports must show recent transactions; the second matters when another site must accept production after a disaster. A mitigation that speeds one metric may worsen the other, so acceptance testing must include both.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Remote secondary reports growing send backlog and threatens the recovery point objective**. The first evidence to request is **Primary log_send_queue_size and rate, new log bytes, connected/flow-control state, remote link telemetry**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 02 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 03 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Compare queue movement across a bounded interval

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY + 10s wait. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 04 — COMPARE QUEUE MOVEMENT ACROSS A BOUNDED INTERVAL */
/* Run on primary. Capture two points WITHOUT resetting DMV counters. */
DECLARE @a TABLE(replica_id uniqueidentifier,group_database_id uniqueidentifier,
                 send_kb bigint,redo_kb bigint);
INSERT @a SELECT replica_id,group_database_id,
                 log_send_queue_size,redo_queue_size
FROM sys.dm_hadr_database_replica_states;
WAITFOR DELAY '00:00:10';
SELECT s.replica_id,s.group_database_id,
       a.send_kb AS SendAtStartKB,s.log_send_queue_size AS SendNowKB,
       s.log_send_queue_size-a.send_kb AS SendDeltaKB,
       a.redo_kb AS RedoAtStartKB,s.redo_queue_size AS RedoNowKB,
       s.redo_queue_size-a.redo_kb AS RedoDeltaKB
FROM sys.dm_hadr_database_replica_states AS s
JOIN @a AS a ON a.replica_id=s.replica_id
 AND a.group_database_id=s.group_database_id;
```

**Interpretation.** These are changes in queue inventory, not bytes/sec send or redo throughput. Verify no failover or replica restart occurred between samples. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Discover AG performance counters without guessing instance names

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 05 — DISCOVER AG PERFORMANCE COUNTERS WITHOUT GUESSING INSTANCE NAMES */
/* Discover relevant counter paths; interpretation requires counter type. */
SELECT TOP (80) object_name,counter_name,instance_name,cntr_type,cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%Availability Replica%'
   OR object_name LIKE '%Database Replica%'
ORDER BY object_name,counter_name,instance_name;
```

**Interpretation.** Use Performance Monitor or two timestamped samples for rate-type counters. An unqualified cntr_value labelled /sec is not necessarily an instantaneous rate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Inspect database transaction log generation

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 06 — INSPECT DATABASE TRANSACTION LOG GENERATION */
/* SQL Server/VM/MI. Single-point PerfMon rate counters need a delta. */
SELECT object_name, counter_name, instance_name, cntr_type, cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Log Bytes Flushed/sec', 'Log Flushes/sec',
                       'Log Flush Wait Time')
ORDER BY object_name,instance_name,counter_name;
```

**Interpretation.** Compare the same counter, instance and counter type at two timestamps. Rising generation without rising transport can produce a send queue. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 07 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 08 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Inspect cumulative Always On and log waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 09 — INSPECT CUMULATIVE ALWAYS ON AND LOG WAITS */
/* Since last SQL startup or counter reset: NOT a live per-second rate. */
SELECT wait_type, waiting_tasks_count, wait_time_ms, signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('HADR_SYNC_COMMIT','WRITELOG',
                    'HADR_DATABASE_FLOW_CONTROL',
                    'HADR_TRANSPORT_FLOW_CONTROL','REDO_SYNC')
ORDER BY wait_time_ms DESC;
```

**Interpretation.** Compare matching 30- or 60-second deltas. Large lifetime totals without incident-window alignment cannot prove current latency. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 10 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 11 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 073 / SCRIPT 12 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Send queue growing, redo queue near zero | Check transport/capture; storage redo capacity is unlikely to be primary culprit. |
| Send and redo both growing | More than one stage is overloaded; collect per-replica time series. |
| Generation rate temporarily exceeds send but queue drains later | A managed burst may be acceptable if RPO policy allows it. |
| Connected state flaps, packet loss spikes | Investigate networking, DNS, TLS and HADR transport errors rather than only SQL plan tuning. |

#### How the evidence resolves our fictional incident

The primary shows 14 GB unsent and a sustained 17 MB/s send rate during 88 MB/s of log generation. A route issue explains an abrupt send-rate drop even though the secondary redo rate stays healthy. A controlled link repair returns sustained transport to above generation rate; only then does the queue drain.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Reduce or reschedule a nonessential ETL or index operation that creates extraordinary log, with the data owner approving the delay. Engage the network and HADR teams when evidence points to transport or flow control. Keep the DR owner informed of the current RPO exposure.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** If link changes make transport less reliable, restore the last validated route and retain heightened RPO monitoring. Never force data movement or failover without evaluating data-loss exposure and cluster health.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Address the proven network/flow-control/capture bottleneck and build monitoring that compares generated log rate, effective send rate and queue growth over time. Where normal log generation exceeds realistic transport capacity, adjust DR architecture and recovery objectives rather than relying on recurrent emergency throttling.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Primary send queue | 85 MB | 14.0 GB | 95 MB |
| Log generated rate | 25 MB/s | 88 MB/s | 27 MB/s |
| Effective send rate | 31 MB/s | 17 MB/s | 32 MB/s |
| Estimated RPO risk | < 30 sec | minutes growing | within policy |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** In an approved asynchronous test AG, generate log in short bounded batches while sampling send queue on the primary and redo queue on the secondary. Use network emulation only in an isolated lab and document whether log generation or transport drives the queue slope.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 073.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Remote secondary reports growing send backlog and threatens the recovery point objective.  
**First evidence:** Primary log_send_queue_size and rate, new log bytes, connected/flow-control state, remote link telemetry.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Reduce or reschedule a nonessential ETL or index operation that creates extraordinary log, with the data owner approving the delay. Engage the network and HADR teams when evidence points to transport or flow control. Keep the DR owner informed of the current RPO exposure.  
**Permanent direction:** Address the proven network/flow-control/capture bottleneck and build monitoring that compares generated log rate, effective send rate and queue growth over time. Where normal log generation exceeds realistic transport capacity, adjust DR architecture and recovery objectives rather than relying on recurrent emergency throttling.  
**Rollback:** If link changes make transport less reliable, restore the last validated route and retain heightened RPO monitoring. Never force data movement or failover without evaluating data-loss exposure and cluster health.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 052, Case 053, Case 072, Case 078. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 074 — Read-Only Routing Directs Queries to a Slow Replica {#case-074}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Reports connected with ApplicationIntent=ReadOnly unexpectedly experience high p95 latency or stale results.  
**Primary starting evidence:** Read-only routing priorities, connection string, actual connected server, secondary resource and redo metrics.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

At 9:05 AM a reporting application becomes slow after an availability group role switch. The reports still open successfully, but some pages take 22 seconds and show data a few minutes old. Operations assumes the listener is broken because the application connects through it. The DBA records the actual server name over the application connection and finds the listener is correctly routing read-only sessions to a secondary that is overloaded by month-end finance reporting. It is a routing-quality problem, not a failure to route. The team compares the current primary role, the route priority list, secondary read-intent eligibility, query plans and redo freshness before approving an alternative target.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Reporting p95 | 0.9 sec | 22 sec | 1.1 sec |
| Secondary CPU | 42% | 94% | 48% |
| Redo backlog | 60 MB | 3.1 GB | 85 MB |
| Actual route | ReplicaB | ReplicaC | ReplicaB |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

A listener is a stable name used to find an availability group replica; read-only routing is an application-intent-based rule set. For the routing mechanism to apply, the client normally uses a supported provider, TCP, the AG listener, a database in the group and ApplicationIntent=ReadOnly. Routing lists depend on which replica is currently primary. A client can reach a correctly configured readable secondary that is nevertheless underpowered, stale or using a poor plan. Measuring only whether the connection succeeds misses what the customer experiences.

**Think of it this way:** A hotel concierge sends guests to an approved nearby restaurant based on a priority list. The direction is correct, but the selected restaurant is overcrowded. Fixing the sign does not reduce the waiting time; the routing policy must reflect actual service capacity.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Routing versus execution drill.** Collect the actual server returned by the application *after opening a fresh connection*. Compare it with the configured read-only routing list for whichever replica is currently primary. Then measure the target secondary as an independent server: local CPU, data-file I/O, active report concurrency, plan shape and redo catch-up. Do not assume that the listener makes execution plans or resource limits identical across replicas.

If report queries arrive through the intended route but run slowly, changing DNS or adding retries will not make the report cheap. A query-plan regression on the secondary, larger report parameter values or limited secondary compute can explain the response. The route can be correct and the destination wrong for the current workload. Make that trade-off explicit to product and infrastructure owners.

Re-routing reports back to a writable primary can harm transaction processing. Any emergency route change therefore needs dual acceptance criteria: report p95 must improve **and** order-processing latency, primary CPU and application correctness must remain acceptable. Capture the exact connection string settings rather than assuming a GUI checkbox supplied the right application intent.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Reports connected with ApplicationIntent=ReadOnly unexpectedly experience high p95 latency or stale results**. The first evidence to request is **Read-only routing priorities, connection string, actual connected server, secondary resource and redo metrics**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect read-only routing configuration and priorities

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 02 — INSPECT READ-ONLY ROUTING CONFIGURATION AND PRIORITIES */
/* Metadata on an AG-enabled instance. */
SELECT src.replica_server_name AS PrimaryWhenLocal,
       rl.routing_priority,
       dst.replica_server_name AS RoutedReplica,
       dst.read_only_routing_url,
       dst.secondary_role_allow_connections_desc
FROM sys.availability_read_only_routing_lists AS rl
JOIN sys.availability_replicas AS src ON src.replica_id=rl.replica_id
JOIN sys.availability_replicas AS dst ON dst.replica_id=rl.read_only_replica_id
ORDER BY src.replica_server_name, rl.routing_priority;
```

**Interpretation.** Routing depends on the current primary and client connection attributes. A preferred secondary may be slow even though the route is working as configured. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Identify the replica role actually serving a connection

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 03 — IDENTIFY THE REPLICA ROLE ACTUALLY SERVING A CONNECTION */
/* Run over the exact application/readonly connection, not merely in SSMS. */
SELECT @@SERVERNAME AS ConnectedInstance,
       DB_NAME() AS DatabaseName,
       DATABASEPROPERTYEX(DB_NAME(),'Updateability') AS Updateability;
SELECT ag.name AS AGName, ars.role_desc,
       ar.replica_server_name, ar.secondary_role_allow_connections_desc
FROM sys.dm_hadr_availability_replica_states AS ars
JOIN sys.availability_replicas AS ar ON ar.replica_id=ars.replica_id
JOIN sys.availability_groups AS ag ON ag.group_id=ar.group_id
WHERE ars.is_local=1;
```

**Interpretation.** Compare returned instance with routing intent. Verify application connection string: listener, Initial Catalog, ApplicationIntent and TCP transport. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 04 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 05 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Look for heavy readers on the secondary

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 06 — LOOK FOR HEAVY READERS ON THE SECONDARY */
/* Run on intended readable secondary while reports are slow. */
SELECT TOP(20) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       s.host_name,s.program_name, r.cpu_time, r.total_elapsed_time,
       r.logical_reads,r.wait_type,r.status
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1 AND r.session_id<>@@SPID
ORDER BY r.logical_reads DESC;
```

**Interpretation.** Compare reports to redo activity and I/O. A report-heavy secondary can be slower than the primary and may compete with redo even if data movement is healthy. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 07 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Capture recent cached query CPU and reads

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 08 — CAPTURE RECENT CACHED QUERY CPU AND READS */
/* Requires plan-cache visibility; cumulative while plans remain cached. */
SELECT TOP(15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
            NULLIF(qs.execution_count,0) AS decimal(18,0)) AS AvgLogicalReads,
       qs.last_execution_time
FROM sys.dm_exec_query_stats AS qs
ORDER BY qs.total_worker_time DESC;
```

**Interpretation.** A slow report after routing/failover might be caused by a different cached plan rather than replica transport. Compare equivalent parameters and statistics. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 09 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 10 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 11 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect listener configuration and AG membership

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 074 / SCRIPT 12 — INSPECT LISTENER CONFIGURATION AND AG MEMBERSHIP */
/* Run on AG-enabled instance. */
SELECT ag.name AS AGName, l.dns_name, l.port,
       lip.ip_address, lip.state_desc AS ListenerIPState
FROM sys.availability_group_listeners AS l
JOIN sys.availability_groups AS ag ON ag.group_id=l.group_id
LEFT JOIN sys.availability_group_listener_ip_addresses AS lip
  ON lip.listener_id=l.listener_id
ORDER BY ag.name,l.dns_name,lip.ip_address;
```

**Interpretation.** Listener existence is not proof that client DNS, firewall, TLS, or TCP provider settings are healthy in the application subnet. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Connected server differs from intended destination | Check connection string, listener, role-specific routing lists and provider capabilities. |
| Connected server matches route, high secondary CPU | Fix/report routing capacity, excessive reports or a plan regression. |
| Redo queue grows while report waits | Separate freshness issue from foreground query cost. |
| Only new connections route correctly | Investigate application pools and stale connections retained through role changes. |

#### How the evidence resolves our fictional incident

A report session shows ConnectedServer=ReplicaC, exactly matching the post-failover routing priority. CPU on ReplicaC is 94% and a report’s logical reads jumped after its plan changed. Moving one approved report group to a better-provisioned eligible secondary helps, but the lasting work is to tune that report and define routing capacity expectations.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Temporarily reduce/report-throttle the hot read-only workload, or change routing priority only under approved HA change control with verified endpoint, scale and read-freshness requirements. Do not quietly push analytical traffic onto the write primary.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Restore the previous route if the alternate replica adds unacceptable lag or hurts primary throughput. Keep an explicit rollback script or infrastructure change record; verify that new connections choose the intended replica.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Tune the report query, fix secondary indexing or compute limitations, and maintain role-specific routing lists with capacity headroom. Validate both listener behavior and application pooling after failover; include data freshness, query latency and write-primary headroom in acceptance criteria.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Reporting p95 | 0.9 sec | 22 sec | 1.1 sec |
| Secondary CPU | 42% | 94% | 48% |
| Redo backlog | 60 MB | 3.1 GB | 85 MB |
| Actual route | ReplicaB | ReplicaC | ReplicaB |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** Use a two-secondary test AG with read-only routing configured by an administrator. Connect through the listener with and without read-only intent; record @@SERVERNAME and routing. Create a safe read workload on one secondary and measure whether rerouting changes p95 and redo backlog. Do not alter routing in production for an exercise.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 074.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Reports connected with ApplicationIntent=ReadOnly unexpectedly experience high p95 latency or stale results.  
**First evidence:** Read-only routing priorities, connection string, actual connected server, secondary resource and redo metrics.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Temporarily reduce/report-throttle the hot read-only workload, or change routing priority only under approved HA change control with verified endpoint, scale and read-freshness requirements. Do not quietly push analytical traffic onto the write primary.  
**Permanent direction:** Tune the report query, fix secondary indexing or compute limitations, and maintain role-specific routing lists with capacity headroom. Validate both listener behavior and application pooling after failover; include data freshness, query latency and write-primary headroom in acceptance criteria.  
**Rollback:** Restore the previous route if the alternate replica adds unacceptable lag or hurts primary throughput. Keep an explicit rollback script or infrastructure change record; verify that new connections choose the intended replica.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 072, Case 075, Case 079. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 075 — Failover Causes Long Reconnection Times {#case-075}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Database failover finishes promptly, but application sessions reconnect slowly or time out.  
**Primary starting evidence:** AG listener and IP states, DNS cache and TTL, client-driver connection options, pool retry logs, database recovery time.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

A scheduled HA exercise is judged successful by infrastructure: the secondary becomes primary after 35 seconds. Yet customer sign-ins fail for four minutes. The app has a 15-second connection timeout, uses an older provider, and still maintains a pool of dead connections. The listener has IP addresses in two subnets. The DBA does not assume that the group must have failed to recover; a test connection from the new primary works. It is the client-side reconnection path that exceeds the SLA. The team creates a common UTC timeline for listener state, IP reachability, DNS answers, driver connection attempts and application pool failures.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| AG role transition | < 45 sec | 35 sec | 36 sec |
| Application reconnect p95 | < 60 sec | 4.2 min | 47 sec |
| Connection error rate | < 0.2% | 24% | 0.3% |
| Driver setting | Modern client | Outdated path | Validated TCP listener |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

An availability group listener makes replica changes easier to reach, but it cannot keep an existing TCP session alive across a failover. Connections are broken and must be recreated. After the new primary is ready, the client still must resolve the listener, contact an address, complete TCP and TLS negotiation, authenticate, select a database and rebuild pooled sessions. Supported drivers can optimize multi-subnet listener connections with MultiSubnetFailover=True; older drivers may serially attempt IPs or handle retries poorly. Reconnection delay must be measured independently from SQL database recovery time.

**Think of it this way:** The main office moves to a different building overnight. The company phone number stays the same, but every existing call drops. Staff must redial, and the switchboard may spend too long trying the old address.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Build the failover timeline.** Use five independent timestamps: last successful pre-failover business transaction, AG role transition, first successful listener TCP connection, first successful authenticated database connection, and first successful end-to-end application transaction. The difference between these events prevents a database team from declaring the incident resolved while the app is still failing at the pool or TLS layer. Measure p95 rather than the single fastest client.

Check old and new clients separately. A legacy provider may serially attempt addresses or mishandle network changes; a modern supported TCP driver with appropriate multi-subnet settings can behave differently. Also inspect DNS behavior, certificate names, proxy/firewall paths, and application retry backoff. A retry loop that fires 100 simultaneous new connections can make recovery worse, so use bounded, jittered retries and idempotency awareness.

Do not rehearse failover inside business hours just to reproduce a historical complaint. Build a nonproduction environment that mirrors the relevant network subnets, DNS settings, authentication and client libraries. Once the lab behavior is understood, schedule a witnessed production DR drill and collect the same five timestamps for acceptance.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Database failover finishes promptly, but application sessions reconnect slowly or time out**. The first evidence to request is **AG listener and IP states, DNS cache and TTL, client-driver connection options, pool retry logs, database recovery time**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect listener configuration and AG membership

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 02 — INSPECT LISTENER CONFIGURATION AND AG MEMBERSHIP */
/* Run on AG-enabled instance. */
SELECT ag.name AS AGName, l.dns_name, l.port,
       lip.ip_address, lip.state_desc AS ListenerIPState
FROM sys.availability_group_listeners AS l
JOIN sys.availability_groups AS ag ON ag.group_id=l.group_id
LEFT JOIN sys.availability_group_listener_ip_addresses AS lip
  ON lip.listener_id=l.listener_id
ORDER BY ag.name,l.dns_name,lip.ip_address;
```

**Interpretation.** Listener existence is not proof that client DNS, firewall, TLS, or TCP provider settings are healthy in the application subnet. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 03 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 04 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Identify the replica role actually serving a connection

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 05 — IDENTIFY THE REPLICA ROLE ACTUALLY SERVING A CONNECTION */
/* Run over the exact application/readonly connection, not merely in SSMS. */
SELECT @@SERVERNAME AS ConnectedInstance,
       DB_NAME() AS DatabaseName,
       DATABASEPROPERTYEX(DB_NAME(),'Updateability') AS Updateability;
SELECT ag.name AS AGName, ars.role_desc,
       ar.replica_server_name, ar.secondary_role_allow_connections_desc
FROM sys.dm_hadr_availability_replica_states AS ars
JOIN sys.availability_replicas AS ar ON ar.replica_id=ars.replica_id
JOIN sys.availability_groups AS ag ON ag.group_id=ar.group_id
WHERE ars.is_local=1;
```

**Interpretation.** Compare returned instance with routing intent. Verify application connection string: listener, Initial Catalog, ApplicationIntent and TCP transport. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 06 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Create server-side timing anchor for a tiny probe

**Platform:** `ALL` (version and feature dependent). **Permission:** Permission to connect to the chosen database. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 07 — CREATE SERVER-SIDE TIMING ANCHOR FOR A TINY PROBE */
/* From the intended database session: no user-table reads. */
SELECT SYSUTCDATETIME() AS SQLClockUTC, @@SERVERNAME AS ConnectedServer,
       DB_NAME() AS CurrentDatabase, CAST(1 AS int) AS ProbeValue;
```

**Interpretation.** Measure this from the application with client timestamps for DNS, TCP/TLS, authentication, pool wait and total request. The SQL statement alone cannot report network round-trip time. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Check TCP connections and recent connection patterns

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 08 — CHECK TCP CONNECTIONS AND RECENT CONNECTION PATTERNS */
/* No endpoint-side DNS test is possible purely through this SQL query. */
SELECT c.net_transport,c.encrypt_option,c.auth_scheme,
       COUNT_BIG(*) AS Connections, MIN(c.connect_time) AS OldestConnect
FROM sys.dm_exec_connections AS c
GROUP BY c.net_transport,c.encrypt_option,c.auth_scheme
ORDER BY Connections DESC;
```

**Interpretation.** Measure pool acquisition, DNS, TLS and latency from an approved client telemetry source. SQL DMVs cannot tell you whether an Azure private endpoint DNS zone is correct. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 09 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 10 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 11 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 075 / SCRIPT 12 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| AG online quickly, apps recover late | Prioritize client driver, DNS, pool and reconnect retry evidence. |
| Database stays in recovery for minutes | Investigate redo/undo and failover readiness; the client may be behaving normally. |
| Old clients fail but modern driver works | Test provider/TCP/MultiSubnetFailover and TLS compatibility. |
| New sessions work, pooled sessions fail | Investigate pool invalidation and bounded retry/backoff logic. |

#### How the evidence resolves our fictional incident

The listener and target database are available 36 seconds after a test failover; a modern TCP client reconnects in 47 seconds, while a legacy driver spends more than three minutes on an obsolete listener IP and dead pooled connections. This demonstrates why failover RTO cannot be measured from cluster logs alone.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** During an incident, use the approved application failover runbook: isolate affected connection pools, restart only the specific app component if authorized, and adjust retry behavior after evidence capture. Avoid repeatedly failing over databases to solve a driver issue.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Roll back client-driver or connection-string changes if login failures increase; retain the prior validated driver package and app deployment. Do not change WSFC listener IP registration without coordinating DNS and client compatibility.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Upgrade supported providers, validate listener DNS/IP/TLS, enable appropriate MultiSubnetFailover semantics where supported, use jittered bounded retries for idempotent operations, and define application health checks that distinguish connection acquisition from query execution.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| AG role transition | < 45 sec | 35 sec | 36 sec |
| Application reconnect p95 | < 60 sec | 4.2 min | 47 sec |
| Connection error rate | < 0.2% | 24% | 0.3% |
| Driver setting | Modern client | Outdated path | Validated TCP listener |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** Use a nonproduction two-subnet AG and synthetic client workload. Record timeline of listener IP resolution, SQL role transition, first successful new connection and application p95. Perform only an approved planned failover and repeat with different supported client connection settings.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 075.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Database failover finishes promptly, but application sessions reconnect slowly or time out.  
**First evidence:** AG listener and IP states, DNS cache and TTL, client-driver connection options, pool retry logs, database recovery time.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** During an incident, use the approved application failover runbook: isolate affected connection pools, restart only the specific app component if authorized, and adjust retry behavior after evidence capture. Avoid repeatedly failing over databases to solve a driver issue.  
**Permanent direction:** Upgrade supported providers, validate listener DNS/IP/TLS, enable appropriate MultiSubnetFailover semantics where supported, use jittered bounded retries for idempotent operations, and define application health checks that distinguish connection acquisition from query execution.  
**Rollback:** Roll back client-driver or connection-string changes if login failures increase; retain the prior validated driver package and app deployment. Do not change WSFC listener IP registration without coordinating DNS and client compatibility.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 074, Case 076, Case 079. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 076 — Synchronous Cross-Region Replicas Raise Commit Latency {#case-076}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Cross-region synchronous AG configuration raises transaction commit times during normal traffic.  
**Primary starting evidence:** Region-to-region RTT, remote harden timing, HADR_SYNC_COMMIT deltas, replication mode, RPO/RTO policy.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

A global inventory platform adds a secondary in a distant region and selects synchronous commit because the business wants very strong durability. Immediately, checkout p95 rises from 180 ms to 820 ms even though CPU, logical reads and local disk writes remain stable. The initial suggestion is to buy larger primary CPUs. The DBA asks for a latency budget: a request that waits for a distant acknowledgment cannot outrun the transport path. They discover that adding the remote synchronous partner introduced roughly 95 ms of round-trip network latency before remote hardening and contention are considered. The business must decide whether regional synchronous durability is worth that customer-visible latency or whether a local synchronous replica plus an asynchronous remote DR copy better meets its needs.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Commit p95 | 55 ms | 420 ms | 72 ms |
| Order API p95 | 180 ms | 820 ms | 205 ms |
| Cross-region RTT | not in commit path | 95 ms | async DR path |
| RPO contract | Local synchronous | Remote synchronous | Approved dual-tier |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

In synchronous commit mode, acknowledgement from a configured, healthy synchronous secondary contributes to commit latency. Distance imposes a transport floor, often increased by jitter, packet loss and secondary log-write service time. Aggregate HADR_SYNC_COMMIT waits may also include other synchronous replicas. Replica roles and synchronization states change over time, so an accurate before/after test must record which remote copies were actually in the commit path. Asynchronous replicas avoid holding normal primary commit for remote harden, but introduce potential data loss in a disaster and different failover procedures.

**Think of it this way:** Every credit-card charge requires a wet-ink receipt from a clerk on another continent. No matter how fast the cashier is, each payment waits for an international round trip. The design may be justified, but its cost is architectural rather than a mysterious SQL plan bug.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Acknowledgment-path exercise.** Draw five boxes for local log flush, capture/send, remote receive, remote harden, and acknowledgment back to the primary. Put a UTC timestamp on each boundary using supported XE, PerfMon, application and infrastructure telemetry. Do not place secondary redo between harden and the normal synchronous commit acknowledgment: redo is a different stage. When multiple synchronous secondaries exist, establish which replica is holding the critical path. Two replicas can report healthy at a coarse interval while one experiences intermittent log I/O stalls.

An important practical trap is to inspect only the primary data-drive latency. Synchronous commit can be delayed by the remote secondary log drive even if the data-drive read performance looks fine. The query plan and local CPU might be completely ordinary. Conversely, slow primary WRITELOG means the local durable step is already delayed; assigning every commit delay to HADR_SYNC_COMMIT would be another false conclusion. Measure each contributor before recommending expensive changes.

When executives ask why not simply use asynchronous commit, show the durability contract in human terms. With asynchronous-commit, a committed local transaction may not yet be hardened remotely if disaster strikes. That can be acceptable for some remote DR copies and unacceptable for other business operations. Include the failover playbook and current RPO in the approval record. A latency improvement without the recovery-risk line item is not a complete engineering recommendation.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Cross-region synchronous AG configuration raises transaction commit times during normal traffic**. The first evidence to request is **Region-to-region RTT, remote harden timing, HADR_SYNC_COMMIT deltas, replication mode, RPO/RTO policy**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect Availability Group topology and modes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 02 — INSPECT AVAILABILITY GROUP TOPOLOGY AND MODES */
/* Run on an AG-enabled SQL Server instance. Metadata visibility required. */
SELECT ag.name AS AGName,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.failover_mode_desc,
       ar.secondary_role_allow_connections_desc,
       ars.role_desc, ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ar.group_id = ag.group_id
LEFT JOIN sys.dm_hadr_availability_replica_states AS ars
  ON ars.replica_id = ar.replica_id
ORDER BY ag.name, ar.replica_server_name;
```

**Interpretation.** A configured synchronous replica may not be healthy or connected. Null state rows can reflect the location where you queried; capture the current primary and affected secondary independently. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 03 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Inspect cumulative Always On and log waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 04 — INSPECT CUMULATIVE ALWAYS ON AND LOG WAITS */
/* Since last SQL startup or counter reset: NOT a live per-second rate. */
SELECT wait_type, waiting_tasks_count, wait_time_ms, signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('HADR_SYNC_COMMIT','WRITELOG',
                    'HADR_DATABASE_FLOW_CONTROL',
                    'HADR_TRANSPORT_FLOW_CONTROL','REDO_SYNC')
ORDER BY wait_time_ms DESC;
```

**Interpretation.** Compare matching 30- or 60-second deltas. Large lifetime totals without incident-window alignment cannot prove current latency. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Discover AG performance counters without guessing instance names

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 05 — DISCOVER AG PERFORMANCE COUNTERS WITHOUT GUESSING INSTANCE NAMES */
/* Discover relevant counter paths; interpretation requires counter type. */
SELECT TOP (80) object_name,counter_name,instance_name,cntr_type,cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%Availability Replica%'
   OR object_name LIKE '%Database Replica%'
ORDER BY object_name,counter_name,instance_name;
```

**Interpretation.** Use Performance Monitor or two timestamped samples for rate-type counters. An unqualified cntr_value labelled /sec is not necessarily an instantaneous rate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 06 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Compare queue movement across a bounded interval

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY + 10s wait. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 07 — COMPARE QUEUE MOVEMENT ACROSS A BOUNDED INTERVAL */
/* Run on primary. Capture two points WITHOUT resetting DMV counters. */
DECLARE @a TABLE(replica_id uniqueidentifier,group_database_id uniqueidentifier,
                 send_kb bigint,redo_kb bigint);
INSERT @a SELECT replica_id,group_database_id,
                 log_send_queue_size,redo_queue_size
FROM sys.dm_hadr_database_replica_states;
WAITFOR DELAY '00:00:10';
SELECT s.replica_id,s.group_database_id,
       a.send_kb AS SendAtStartKB,s.log_send_queue_size AS SendNowKB,
       s.log_send_queue_size-a.send_kb AS SendDeltaKB,
       a.redo_kb AS RedoAtStartKB,s.redo_queue_size AS RedoNowKB,
       s.redo_queue_size-a.redo_kb AS RedoDeltaKB
FROM sys.dm_hadr_database_replica_states AS s
JOIN @a AS a ON a.replica_id=s.replica_id
 AND a.group_database_id=s.group_database_id;
```

**Interpretation.** These are changes in queue inventory, not bytes/sec send or redo throughput. Verify no failover or replica restart occurred between samples. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Inspect database transaction log generation

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 08 — INSPECT DATABASE TRANSACTION LOG GENERATION */
/* SQL Server/VM/MI. Single-point PerfMon rate counters need a delta. */
SELECT object_name, counter_name, instance_name, cntr_type, cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Log Bytes Flushed/sec', 'Log Flushes/sec',
                       'Log Flush Wait Time')
ORDER BY object_name,instance_name,counter_name;
```

**Interpretation.** Compare the same counter, instance and counter type at two timestamps. Rising generation without rising transport can produce a send queue. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 09 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 10 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 11 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 076 / SCRIPT 12 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Commit latency increases in proportion to RTT | Cross-region synchronization is a leading architectural factor. |
| RTT steady, secondary log latency spikes | Investigate remote storage; don’t blame geography alone. |
| Multiple synchronous replicas exist | Identify which secondary is delayed and whether policy actually requires it. |
| After async switch primary fast, DR lag grows | The change traded commit latency for possible data loss; verify approved RPO. |

#### How the evidence resolves our fictional incident

A controlled staging switch between supported synchronous and asynchronous cross-region modes lowers commit p95, while recording increased potential DR data loss in asynchronous operation. The team selects a local synchronous replica and remote async DR only after the recovery objectives and application data durability trade-off are signed off.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Throttle unneeded high-log generation or repair a transient remote network/log service problem. Do not unilaterally switch asynchronous: changing the durability model changes potential RPO and possibly the acceptable failover procedure.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Restore the authorized replica mode/topology if tests violate RPO or availability objectives. Never assume that an asynchronous remote copy has zero potential data loss.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Choose topology based on latency budget and written RPO/RTO. Prefer a local synchronous partner for low-latency transactional workflows and consider asynchronous cross-region DR where policy permits; test availability behavior under link failure and catch-up load.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Commit p95 | 55 ms | 420 ms | 72 ms |
| Order API p95 | 180 ms | 820 ms | 205 ms |
| Cross-region RTT | not in commit path | 95 ms | async DR path |
| RPO contract | Local synchronous | Remote synchronous | Approved dual-tier |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** Measure controlled transaction commit latency in a lab AG across a simulated high-RTT link; record primary HADR_SYNC_COMMIT and remote log hardening. Compare modes using synthetic data, explicitly documenting the durability change, not just faster SQL timings.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 076.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Cross-region synchronous AG configuration raises transaction commit times during normal traffic.  
**First evidence:** Region-to-region RTT, remote harden timing, HADR_SYNC_COMMIT deltas, replication mode, RPO/RTO policy.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Throttle unneeded high-log generation or repair a transient remote network/log service problem. Do not unilaterally switch asynchronous: changing the durability model changes potential RPO and possibly the acceptable failover procedure.  
**Permanent direction:** Choose topology based on latency budget and written RPO/RTO. Prefer a local synchronous partner for low-latency transactional workflows and consider asynchronous cross-region DR where policy permits; test availability behavior under link failure and catch-up load.  
**Rollback:** Restore the authorized replica mode/topology if tests violate RPO or availability objectives. Never assume that an asynchronous remote copy has zero potential data loss.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 071, Case 073, Case 075, Case 078. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 077 — Log Shipping Secondary Falls Behind {#case-077}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Log-shipping standby lags despite SQL Agent showing some green jobs.  
**Primary starting evidence:** Last backup/copy/restore UTC times, job outcomes, restore delay, file and LSN continuity.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

At 7:45 AM the disaster-recovery monitoring team reports that yesterday’s sales transactions are missing on the standby. The primary log-backup job is green, so someone declares the pipeline healthy. The DBA checks the secondary and discovers that the copy job last succeeded at 02:15 and the restore job has not restored anything since 02:30. A firewall policy had blocked the backup share, but the alert threshold was too generous. The issue is not that log shipping has fallen behind because the database engine is slow; one stage of the backup–copy–restore chain has stopped. The team documents the latest successful LSN sequence and resumes the failed stage under approved runbook controls.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Last restore age | < 15 min | 5 h 15 min | < 12 min |
| Copy job last success | < 10 min | 02:15 UTC | recent |
| Restore latency | 10 min | 300+ min | 11 min |
| Recovery SLA | met | breached | met |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

Log shipping moves transaction log backups in discrete stages: backup on the primary, copy to the secondary, and restore in LSN order. A healthy backup job cannot prove the copy or restore stages succeeded. Job schedules, deliberate restore delays, network shares, credentials, standby read-only mode, backup chain completeness and restore availability all affect lag. Last-restored latency is a monitor value in minutes, not proof of a continuous live replica or a precise second-by-second RPO.

**Think of it this way:** A courier chain has three handoffs: headquarters packages files, a truck takes them to the branch, and branch staff file them. A green badge at headquarters tells you nothing about whether the truck was delayed or filing has stopped.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Backup chain is not a queue you may reorder casually.** Log backups form an LSN sequence. The restore engine enforces continuity; ad hoc attempts to skip “old” files can break the recovery chain. Preserve the backup directory and take an inventory of first/last LSN values and file names before moving or deleting anything. Files copied to the secondary may remain un-restorable because an earlier file is missing or damaged.

Standby mode may allow readers but requires special handling when a restore begins. Decide whether those users should be disconnected during the restore according to the approved policy. A scheduled restore delay may be intentional so the secondary can recover from an accidental data change before its backup is replayed. Removing the delay just to make a dashboard green could defeat that safeguard.

An alert based only on whether the last job succeeded misses much of the problem. Track the age of the newest primary backup, age of the newest copied backup, age of the last restored log and job-level failure events. The appropriate alert thresholds depend on backup cadence, copy frequency, restore delay and recovery objectives, not a universal ten-minute rule.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Log-shipping standby lags despite SQL Agent showing some green jobs**. The first evidence to request is **Last backup/copy/restore UTC times, job outcomes, restore delay, file and LSN continuity**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect log shipping primary monitor and backup sequence

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** Read access to the relevant msdb log-shipping/Agent metadata. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 02 — INSPECT LOG SHIPPING PRIMARY MONITOR AND BACKUP SEQUENCE */
/* Run on the configured primary/monitor. */
SELECT primary_server, primary_database,
       last_backup_file, last_backup_date_utc,
       backup_threshold
FROM msdb.dbo.log_shipping_monitor_primary;
SELECT TOP (20) database_name, backup_start_date, backup_finish_date,
       first_lsn,last_lsn, backup_size/1048576.0 AS BackupMB
FROM msdb.dbo.backupset
WHERE type='L' AND database_name=N'SalesDB'
ORDER BY backup_finish_date DESC;
```

**Interpretation.** Compare completed backup dates and LSN sequences with the secondary. Job success on one leg does not guarantee a complete restore chain. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect log shipping secondary monitor history

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** Read access to the relevant msdb log-shipping/Agent metadata. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 03 — INSPECT LOG SHIPPING SECONDARY MONITOR HISTORY */
/* Run on secondary or configured monitor; SQL Agent/log shipping required. */
SELECT secondary_server, secondary_database, primary_server,
       primary_database, last_copied_file, last_copied_date_utc,
       last_restored_file, last_restored_date_utc,
       last_restored_latency AS RestoredLatencyMinutes,
       restore_threshold
FROM msdb.dbo.log_shipping_monitor_secondary;
```

**Interpretation.** Check whether the newest backup was copied but not restored. The last restored latency is measured in minutes and is not a continuous real-time RPO estimate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Inspect SQL Agent job state and last outcomes

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** Read access to the relevant msdb log-shipping/Agent metadata. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 04 — INSPECT SQL AGENT JOB STATE AND LAST OUTCOMES */
/* Run on secondary for LS_Copy_* and LS_Restore_*; or primary for LS_Backup_* */
SELECT j.name, j.enabled, h.run_date, h.run_time,
       h.run_duration, h.run_status, h.message
FROM msdb.dbo.sysjobs AS j
OUTER APPLY (
 SELECT TOP (1) run_date,run_time,run_duration,run_status,message
 FROM msdb.dbo.sysjobhistory
 WHERE job_id=j.job_id AND step_id=0
 ORDER BY instance_id DESC
) AS h
WHERE j.name LIKE N'LS[_]%'
ORDER BY j.name;
```

**Interpretation.** A job can be enabled but delayed, or the latest successful run can hide a gap. Decode job time and compare with the incident clock. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Inspect log shipping restore policy and delay

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** Read access to the relevant msdb log-shipping/Agent metadata. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 05 — INSPECT LOG SHIPPING RESTORE POLICY AND DELAY */
/* Run on the configured secondary. */
SELECT secondary_database, restore_delay AS RestoreDelayMinutes,
       restore_all, restore_mode, disconnect_users,
       last_restored_file, last_restored_date
FROM msdb.dbo.log_shipping_secondary_databases;
```

**Interpretation.** A deliberate restore delay for standby reporting can look like lag. Restore mode and user disconnection policy constrain safe mitigation. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Inspect current restore/backup operations

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 06 — INSPECT CURRENT RESTORE/BACKUP OPERATIONS */
/* Run on affected instance while jobs run. */
SELECT session_id, command, percent_complete,
       start_time, estimated_completion_time,
       wait_type, total_elapsed_time
FROM sys.dm_exec_requests
WHERE command LIKE '%RESTORE%' OR command LIKE '%BACKUP%';
```

**Interpretation.** Absence of a row means no matching request is executing at the moment; it does not mean the shipping pipeline has no errors. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 07 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 08 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 09 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 10 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Capture recent cached query CPU and reads

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 11 — CAPTURE RECENT CACHED QUERY CPU AND READS */
/* Requires plan-cache visibility; cumulative while plans remain cached. */
SELECT TOP(15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
            NULLIF(qs.execution_count,0) AS decimal(18,0)) AS AvgLogicalReads,
       qs.last_execution_time
FROM sys.dm_exec_query_stats AS qs
ORDER BY qs.total_worker_time DESC;
```

**Interpretation.** A slow report after routing/failover might be caused by a different cached plan rather than replica transport. Compare equivalent parameters and statistics. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Check TCP connections and recent connection patterns

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 077 / SCRIPT 12 — CHECK TCP CONNECTIONS AND RECENT CONNECTION PATTERNS */
/* No endpoint-side DNS test is possible purely through this SQL query. */
SELECT c.net_transport,c.encrypt_option,c.auth_scheme,
       COUNT_BIG(*) AS Connections, MIN(c.connect_time) AS OldestConnect
FROM sys.dm_exec_connections AS c
GROUP BY c.net_transport,c.encrypt_option,c.auth_scheme
ORDER BY Connections DESC;
```

**Interpretation.** Measure pool acquisition, DNS, TLS and latency from an approved client telemetry source. SQL DMVs cannot tell you whether an Azure private endpoint DNS zone is correct. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Backups new, copies old | Investigate share access, credential, network and LS_Copy job. |
| Copies new, restores old | Investigate LS_Restore job, file access, standby sessions and restore delay. |
| Backup chain gap or broken LSN sequence | Do not force random log restores; rebuild or repair the chain under DR procedure. |
| Restore delay intentionally configured | Compare observed lag to written policy before calling it a defect. |

#### How the evidence resolves our fictional incident

Primary backup history advances every five minutes; secondary monitor last copied file remains from 02:15. That isolates a copy-stage failure. After access is restored, the agent catches up in correct sequence and monitored restore lag returns inside the agreed threshold.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Engage backup/share owners and correct a proven copy or restore job failure. Preserve every log backup and record the LSN range. If a restore is blocked by standby readers, coordinate disconnect policy and maintenance window; never delete an apparent duplicate backup without checking the chain.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Reinstate the last known working job configuration, access path or credential safely, preserving existing backup files. If the chain is broken, follow a documented reseed process rather than inventing a repair during an incident.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Harden share permissions, cross-site monitoring and alert thresholds per stage; store both last success and oldest pending backup time. Add a daily check for backup-chain integrity and recovery drills. Evaluate switching to another HA mechanism if the written RTO/RPO exceeds what periodic shipping can meet.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Last restore age | < 15 min | 5 h 15 min | < 12 min |
| Copy job last success | < 10 min | 02:15 UTC | recent |
| Restore latency | 10 min | 300+ min | 11 min |
| Recovery SLA | met | breached | met |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** In a small nonproduction shipping setup, pause only the copy job under change control and observe primary backup, last copied and last restored timestamps. Resume it and verify the correct LSN order. Repeat with intentional restore delay to illustrate a policy-driven lag.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 077.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Log-shipping standby lags despite SQL Agent showing some green jobs.  
**First evidence:** Last backup/copy/restore UTC times, job outcomes, restore delay, file and LSN continuity.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Engage backup/share owners and correct a proven copy or restore job failure. Preserve every log backup and record the LSN range. If a restore is blocked by standby readers, coordinate disconnect policy and maintenance window; never delete an apparent duplicate backup without checking the chain.  
**Permanent direction:** Harden share permissions, cross-site monitoring and alert thresholds per stage; store both last success and oldest pending backup time. Add a daily check for backup-chain integrity and recovery drills. Evaluate switching to another HA mechanism if the written RTO/RPO exceeds what periodic shipping can meet.  
**Rollback:** Reinstate the last known working job configuration, access path or credential safely, preserving existing backup files. If the chain is broken, follow a documented reseed process rather than inventing a repair during an incident.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 056, Case 057, Case 073, Case 075. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 078 — Distributed Availability Groups Have Unstable Lag {#case-078}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `E` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services  
**Observed symptom:** Cross-cluster distributed AG lag oscillates even though local AGs appear healthy.  
**Primary starting evidence:** Distributed AG role, forwarder and global primary states, per-hop send/redo queues, RTT, flow control, endpoint connectivity.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

A retail organization runs local availability groups in two data centers connected through a distributed AG. The local AGs show green dashboards, yet disaster-recovery replication lag spikes to 25 minutes during nightly imports. One engineer assumes that both local clusters being healthy means the inter-cluster transport must also be healthy. The DBA diagrams the actual path: the global primary sends log to the forwarder (primary of the secondary AG), which then feeds its own local secondaries. A problem on the WAN or forwarding tier can exist even though each local AG passes its health checks. The investigation isolates a forwarder I/O pressure window and transport flow-control bursts, not a general local AG failure.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Cross-cluster lag | < 45 sec | 25 min | < 1 min |
| Distributed send queue | 90 MB | 11 GB | 110 MB |
| Forwarder log latency | 4 ms | 42 ms | 5 ms |
| Local AG health | healthy | healthy | healthy |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

A distributed availability group links two independent availability groups. Its architecture has a global primary and a forwarder: the forwarder is primary within the secondary AG but not the global writable primary until a planned role change. It receives and hardens data from the global primary and forwards changes within its local AG. Lag can develop at WAN transport, global-primary capture, forwarder hardening, forwarder-to-local-secondary delivery or redo. Each stage requires its own timestamp and queue measurement. Distributed AG failover is a complex manual operation with different version and data-loss considerations; normal local AG health does not certify distributed end-to-end RPO.

**Think of it this way:** A chain of warehouses has regional hubs. The first hub can be working and the last delivery office can be staffed, but a truck bottleneck between hubs still delays deliveries everywhere downstream.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Queue arithmetic and caveat.** A rough queue-drain estimate can be explored as `backlog KB / net drain KB per second`, but this is not a trustworthy RTO/RPO promise unless the queue source, rate definition, workload generation rate, and sampling period are understood. Some DMV rate fields describe recent active processing rather than a continuous interval average. A queue that temporarily rises during an import and returns to baseline may be acceptable; a queue whose slope remains positive is a capacity or service problem until proven otherwise.

Check whether the queue is upstream or downstream of hardening. An unsent log block has different durability implications from a hardened block awaiting redo. Ask for a time-series chart from both replicas with aligned clocks and labels for `log_send_queue_size` and `redo_queue_size`. The same word “lag” often hides two entirely different engineering problems, which is why the chapter keeps them separate.

An availability design needs both a **freshness** objective for readable secondaries and an **RPO/RTO** objective for disaster recovery. The first matters when reports must show recent transactions; the second matters when another site must accept production after a disaster. A mitigation that speeds one metric may worsen the other, so acceptance testing must include both.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **Cross-cluster distributed AG lag oscillates even though local AGs appear healthy**. The first evidence to request is **Distributed AG role, forwarder and global primary states, per-hop send/redo queues, RTT, flow control, endpoint connectivity**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Identify distributed and local availability groups

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 02 — IDENTIFY DISTRIBUTED AND LOCAL AVAILABILITY GROUPS */
/* SQL Server 2016+ distributed AG metadata on EACH cluster. */
SELECT ag.name AS AGName, ag.is_distributed,
       ar.replica_server_name, ar.availability_mode_desc,
       ar.endpoint_url
FROM sys.availability_groups AS ag
JOIN sys.availability_replicas AS ar ON ag.group_id=ar.group_id
ORDER BY ag.is_distributed DESC,ag.name,ar.replica_server_name;
```

**Interpretation.** A distributed group spans local AGs and has a forwarder; compare both clusters. This column requires SQL Server 2016+. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Inspect database-level AG transport and redo queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 03 — INSPECT DATABASE-LEVEL AG TRANSPORT AND REDO QUEUES */
/* Prefer running on the current primary; cross-check on affected secondary. */
SELECT drcs.database_name, ar.replica_server_name,
       drs.is_local, drs.synchronization_state_desc,
       drs.is_suspended, drs.suspend_reason_desc,
       drs.log_send_queue_size AS SendQueueKB,
       drs.log_send_rate AS SendRateKBps,
       drs.redo_queue_size AS RedoQueueKB,
       drs.redo_rate AS RedoRateKBps,
       drs.last_commit_time
FROM sys.dm_hadr_database_replica_states AS drs
JOIN sys.availability_replicas AS ar
  ON ar.replica_id = drs.replica_id
JOIN sys.dm_hadr_database_replica_cluster_states AS drcs
  ON drcs.group_database_id = drs.group_database_id
 AND drcs.replica_id = drs.replica_id
ORDER BY drcs.database_name, ar.replica_server_name;
```

**Interpretation.** A large send queue is upstream of remote hardening. A large redo queue is downstream of hardening. These are instantaneous values and can vary; capture time-series rather than diagnosing from one row. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Compare queue movement across a bounded interval

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY + 10s wait. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 04 — COMPARE QUEUE MOVEMENT ACROSS A BOUNDED INTERVAL */
/* Run on primary. Capture two points WITHOUT resetting DMV counters. */
DECLARE @a TABLE(replica_id uniqueidentifier,group_database_id uniqueidentifier,
                 send_kb bigint,redo_kb bigint);
INSERT @a SELECT replica_id,group_database_id,
                 log_send_queue_size,redo_queue_size
FROM sys.dm_hadr_database_replica_states;
WAITFOR DELAY '00:00:10';
SELECT s.replica_id,s.group_database_id,
       a.send_kb AS SendAtStartKB,s.log_send_queue_size AS SendNowKB,
       s.log_send_queue_size-a.send_kb AS SendDeltaKB,
       a.redo_kb AS RedoAtStartKB,s.redo_queue_size AS RedoNowKB,
       s.redo_queue_size-a.redo_kb AS RedoDeltaKB
FROM sys.dm_hadr_database_replica_states AS s
JOIN @a AS a ON a.replica_id=s.replica_id
 AND a.group_database_id=s.group_database_id;
```

**Interpretation.** These are changes in queue inventory, not bytes/sec send or redo throughput. Verify no failover or replica restart occurred between samples. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Discover AG performance counters without guessing instance names

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 05 — DISCOVER AG PERFORMANCE COUNTERS WITHOUT GUESSING INSTANCE NAMES */
/* Discover relevant counter paths; interpretation requires counter type. */
SELECT TOP (80) object_name,counter_name,instance_name,cntr_type,cntr_value
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%Availability Replica%'
   OR object_name LIKE '%Database Replica%'
ORDER BY object_name,counter_name,instance_name;
```

**Interpretation.** Use Performance Monitor or two timestamped samples for rate-type counters. An unqualified cntr_value labelled /sec is not necessarily an instantaneous rate. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Inspect cumulative Always On and log waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 06 — INSPECT CUMULATIVE ALWAYS ON AND LOG WAITS */
/* Since last SQL startup or counter reset: NOT a live per-second rate. */
SELECT wait_type, waiting_tasks_count, wait_time_ms, signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('HADR_SYNC_COMMIT','WRITELOG',
                    'HADR_DATABASE_FLOW_CONTROL',
                    'HADR_TRANSPORT_FLOW_CONTROL','REDO_SYNC')
ORDER BY wait_time_ms DESC;
```

**Interpretation.** Compare matching 30- or 60-second deltas. Large lifetime totals without incident-window alignment cannot prove current latency. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 07 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 08 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Inspect database transaction log generation

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 09 — INSPECT DATABASE TRANSACTION LOG GENERATION */
/* SQL Server/VM/MI. Single-point PerfMon rate counters need a delta. */
SELECT object_name, counter_name, instance_name, cntr_type, cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name IN ('Log Bytes Flushed/sec', 'Log Flushes/sec',
                       'Log Flush Wait Time')
ORDER BY object_name,instance_name,counter_name;
```

**Interpretation.** Compare the same counter, instance and counter type at two timestamps. Rising generation without rising transport can produce a send queue. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Inspect AG database primary role and synchronization state

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 10 — INSPECT AG DATABASE PRIMARY ROLE AND SYNCHRONIZATION STATE */
/* Replace SalesDB with actual database. */
SELECT d.name,d.state_desc,
       sys.fn_hadr_is_primary_replica(d.name) AS IsPrimaryHere
FROM sys.databases AS d
WHERE d.name=N'SalesDB';
```

**Interpretation.** Null or unexpected role information can mean the database is not in an AG or current replica context is wrong; compare with cluster state. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 11 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 078 / SCRIPT 12 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Global primary send queue grows | Inspect WAN transport, flow control and forwarder reception. |
| Forwarder receives/hardens but downstream lags | Inspect its local AG send and redo stages. |
| Lag spikes only during ETL | Compare generation rate with transport/forwarder sustainable throughput. |
| Local clusters healthy but distributed AG lag high | Do not equate local synchronization health with global RPO. |

#### How the evidence resolves our fictional incident

During the fictitious import, the global primary queue rises 11 GB; forwarder log writes slow and an inter-cluster link exhibits jitter. After limiting noncritical batch concurrency and correcting the forwarder storage issue, queue growth stops, then catch-up completes. The case requires independent telemetry from both clusters.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Reduce noncritical log bursts with application owner approval and restore the proven WAN or forwarder service constraint. Preserve both clusters and capture topology; a surprise failover or forced role change is not a valid quick fix.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Undo controlled network/resource changes if lag worsens. Retain a clear last-known-good topology and never execute a distributed AG failover based on one dashboard indicator.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Capacity-plan each hop, document forwarder roles and expected RPO, monitor per-database queues across both AGs, and rehearse the supported manual failover procedure. Treat distributed topology changes and mode changes as DR architecture decisions.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Cross-cluster lag | < 45 sec | 25 min | < 1 min |
| Distributed send queue | 90 MB | 11 GB | 110 MB |
| Forwarder log latency | 4 ms | 42 ms | 5 ms |
| Local AG health | healthy | healthy | healthy |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** In a supported isolated distributed AG lab, draw the global primary, forwarder, and local secondaries. Sample each hop during a bounded ETL workload, then stop the load and measure drain behavior. No failover is needed to learn queue attribution.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 078.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** Cross-cluster distributed AG lag oscillates even though local AGs appear healthy.  
**First evidence:** Distributed AG role, forwarder and global primary states, per-hop send/redo queues, RTT, flow control, endpoint connectivity.  
**Scope:** `SQL,VM,HYB`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Reduce noncritical log bursts with application owner approval and restore the proven WAN or forwarder service constraint. Preserve both clusters and capture topology; a surprise failover or forced role change is not a valid quick fix.  
**Permanent direction:** Capacity-plan each hop, document forwarder roles and expected RPO, monitor per-database queues across both AGs, and rehearse the supported manual failover procedure. Treat distributed topology changes and mode changes as DR architecture decisions.  
**Rollback:** Undo controlled network/resource changes if lag worsens. Retain a clear last-known-good topology and never execute a distributed AG failover based on one dashboard indicator.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 071, Case 072, Case 073, Case 076. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 079 — Hybrid Application-to-Database Latency Is Excessive {#case-079}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `HYB,VM,DB,MI` — hybrid and cross-network deployments using SQL Server or Azure services; SQL Server installed on Azure or another supported virtual machine; Azure SQL Database (PaaS)—not a customer-configurable Windows AG; Azure SQL Managed Instance; managed features, permissions and service tiers differ  
**Observed symptom:** API p95 grows on cross-network database calls while SQL execution duration stays comparatively low.  
**Primary starting evidence:** Application trace spans (DNS, pool, TCP/TLS, SQL, fetch), database request duration, region topology, payload size, network RTT.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

A hybrid application hosted in a corporate data center sends 130 separate SQL calls to a managed database in another region for one checkout page. Each statement is simple and finishes in two milliseconds on the server. Yet the page takes eight seconds. An engineer proposes adding indexes because the API is slow. The DBA uses distributed tracing to separate connection acquisition, SQL execution and network round trips. Network RTT is around 42 milliseconds, and a recent ORM release introduced an N+1 pattern that multiplied the calls. The fix is not a database index; the application needs fewer round trips, controlled projection and appropriate connection reuse.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Checkout endpoint p95 | 450 ms | 8.4 sec | 520 ms |
| SQL round trips/request | 8 | 130 | 9 |
| SQL CPU per call | 2 ms | 2 ms | 2 ms |
| Network RTT | 42 ms | 42 ms | 42 ms |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

When applications and data stores are separated by a network boundary, end-to-end latency is approximately the sum of connection acquisition, DNS/TCP/TLS, authentication, SQL engine execution, row transfer, deserialization, retries and additional service hops. A query finishing quickly inside SQL Server cannot guarantee an application request finishes quickly. Cross-region RTT multiplies the cost of chatty ORM or cursor patterns; payload size, packet loss, pool starvation and DNS/private endpoint misconfiguration add other mechanisms. Azure SQL Database and Managed Instance do not expose the host-level telemetry of a customer-managed SQL Server VM; use Azure Monitor and application traces for those layers.

**Think of it this way:** A customer orders one pencil at a time from a warehouse across town. Each warehouse pick is fast, but the repeated delivery trips dominate the total time. Buying faster warehouse shelves cannot remove the travel.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**End-to-end latency decomposition.** Instrument application spans for DNS lookup, TCP and TLS setup, authentication, connection-pool wait, SQL command send, SQL server processing, row delivery and application serialization. Request IDs and sanitized statements are vital. Add the number of database round trips and returned bytes to the trace. A small per-call RTT can be the largest component when a page causes 100 sequential database interactions.

Do not assume Azure SQL Database exposes the same DMVs or OS metrics as a SQL Server VM. For Azure SQL Database use database-scoped telemetry, Query Store where available, service-tier metrics, Azure Monitor and application tracing. For Managed Instance, collect the managed instance signals permitted by your policy. For a VM, host OS and virtual network telemetry may be accessible. Align all sources to UTC and note metric sampling delays.

If a caching or batching fix is proposed, test business semantics before celebrating latency. Two related reads that used to occur in one transaction may not be equivalent when cached separately. Data residency, failover behavior, expired authentication tokens, TLS identity and retry idempotency must remain correct. A faster checkout that occasionally displays the wrong balance is not a successful optimization.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **API p95 grows on cross-network database calls while SQL execution duration stays comparatively low**. The first evidence to request is **Application trace spans (DNS, pool, TCP/TLS, SQL, fetch), database request duration, region topology, payload size, network RTT**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Create server-side timing anchor for a tiny probe

**Platform:** `ALL` (version and feature dependent). **Permission:** Permission to connect to the chosen database. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 02 — CREATE SERVER-SIDE TIMING ANCHOR FOR A TINY PROBE */
/* From the intended database session: no user-table reads. */
SELECT SYSUTCDATETIME() AS SQLClockUTC, @@SERVERNAME AS ConnectedServer,
       DB_NAME() AS CurrentDatabase, CAST(1 AS int) AS ProbeValue;
```

**Interpretation.** Measure this from the application with client timestamps for DNS, TCP/TLS, authentication, pool wait and total request. The SQL statement alone cannot report network round-trip time. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Review current user requests in this database

**Platform:** `ALL` (version and feature dependent). **Permission:** Appropriate database or server performance-state permission. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 03 — REVIEW CURRENT USER REQUESTS IN THIS DATABASE */
/* Read-only. On Azure SQL DB, visibility is database scoped. */
SELECT TOP(20) r.session_id,r.status,r.wait_type,r.cpu_time,
       r.total_elapsed_time,r.logical_reads,s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.database_id=DB_ID() AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Compare SQL elapsed with client end-to-end timing; a brief database request can coexist with slow network or pool waits. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Check Azure SQL Database service-tier resource percentages

**Platform:** `DB` (version and feature dependent). **Permission:** Azure SQL Database resource DMV access according to tier and role. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 04 — CHECK AZURE SQL DATABASE SERVICE-TIER RESOURCE PERCENTAGES */
/* Azure SQL Database ONLY, in the target user database. READ ONLY. */
SELECT TOP (48) end_time, avg_cpu_percent, avg_data_io_percent,
       avg_log_write_percent, max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats
ORDER BY end_time DESC;
```

**Interpretation.** A percentage at a service-tier limit can explain throttling even when SQL engine query CPU appears modest. Azure SQL Database only. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Inspect database-scoped waits on Azure SQL Database

**Platform:** `DB` (version and feature dependent). **Permission:** Azure SQL Database database-level performance state. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 05 — INSPECT DATABASE-SCOPED WAITS ON AZURE SQL DATABASE */
/* Azure SQL Database ONLY. Cumulative database waits, not live /sec. */
SELECT TOP(20) wait_type,waiting_tasks_count,wait_time_ms
FROM sys.dm_db_wait_stats
ORDER BY wait_time_ms DESC;
```

**Interpretation.** Wait totals are cumulative. Compare two samples and correlate with application traces; do not interpret this as a network latency measurement. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 06 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Check TCP connections and recent connection patterns

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 07 — CHECK TCP CONNECTIONS AND RECENT CONNECTION PATTERNS */
/* No endpoint-side DNS test is possible purely through this SQL query. */
SELECT c.net_transport,c.encrypt_option,c.auth_scheme,
       COUNT_BIG(*) AS Connections, MIN(c.connect_time) AS OldestConnect
FROM sys.dm_exec_connections AS c
GROUP BY c.net_transport,c.encrypt_option,c.auth_scheme
ORDER BY Connections DESC;
```

**Interpretation.** Measure pool acquisition, DNS, TLS and latency from an approved client telemetry source. SQL DMVs cannot tell you whether an Azure private endpoint DNS zone is correct. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Find request waits associated with client data consumption

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 08 — FIND REQUEST WAITS ASSOCIATED WITH CLIENT DATA CONSUMPTION */
/* Read-only. Azure SQL Database requires database-scoped equivalent/rights. */
SELECT TOP(25) r.session_id,r.wait_type,r.wait_time,
       r.cpu_time,r.total_elapsed_time,r.logical_reads,
       s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1
  AND r.wait_type IN ('ASYNC_NETWORK_IO','OLEDB','PREEMPTIVE_COM_GETDATA')
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** ASYNC_NETWORK_IO can mean slow client fetching rather than faulty wiring. Compare row counts and client-read speed before blaming network capacity. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Compare query behavior over recent Query Store intervals

**Platform:** `ALL` (version and feature dependent). **Permission:** VIEW DATABASE PERFORMANCE STATE / VIEW DATABASE STATE as applicable; Query Store enabled. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 09 — COMPARE QUERY BEHAVIOR OVER RECENT QUERY STORE INTERVALS */
/* Run in the affected user database with Query Store enabled. */
DECLARE @FromUTC datetimeoffset=DATEADD(hour,-4,SYSUTCDATETIME());
SELECT TOP (20) q.query_id, p.plan_id,
       SUM(rs.count_executions) AS Executions,
       CAST(SUM(rs.avg_duration*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgDurationMS,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)/
            NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,1)) AS WeightedAvgCpuMS
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id=p.query_id
JOIN sys.query_store_runtime_stats AS rs ON p.plan_id=rs.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
 ON rs.runtime_stats_interval_id=i.runtime_stats_interval_id
WHERE i.end_time>=@FromUTC
GROUP BY q.query_id,p.plan_id
ORDER BY WeightedAvgDurationMS DESC;
```

**Interpretation.** Query Store timings are in microseconds; the script converts to milliseconds. Aggregates may include partial intervals and do not identify the exact application parameter values. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Capture recent cached query CPU and reads

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 10 — CAPTURE RECENT CACHED QUERY CPU AND READS */
/* Requires plan-cache visibility; cumulative while plans remain cached. */
SELECT TOP(15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
            NULLIF(qs.execution_count,0) AS decimal(18,0)) AS AvgLogicalReads,
       qs.last_execution_time
FROM sys.dm_exec_query_stats AS qs
ORDER BY qs.total_worker_time DESC;
```

**Interpretation.** A slow report after routing/failover might be caused by a different cached plan rather than replica transport. Compare equivalent parameters and statistics. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 11 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 12 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 13 — Check data/log file I/O latency with cumulative counters

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 079 / SCRIPT 13 — CHECK DATA/LOG FILE I/O LATENCY WITH CUMULATIVE COUNTERS */
/* Run on the relevant instance/secondary. Counters are cumulative. */
SELECT DB_NAME(v.database_id) AS DatabaseName, mf.type_desc,
       mf.name AS LogicalFile,
       v.num_of_reads, v.num_of_writes,
       CAST(v.io_stall_read_ms*1.0/NULLIF(v.num_of_reads,0) AS decimal(12,1)) AS AvgReadMS,
       CAST(v.io_stall_write_ms*1.0/NULLIF(v.num_of_writes,0) AS decimal(12,1)) AS AvgWriteMS
FROM sys.dm_io_virtual_file_stats(NULL,NULL) AS v
JOIN sys.master_files AS mf
  ON mf.database_id=v.database_id AND mf.file_id=v.file_id
WHERE mf.database_id=DB_ID(N'SalesDB')
ORDER BY mf.type_desc, mf.name;
```

**Interpretation.** Replace SalesDB. A log file with high write latency on the secondary can delay acknowledgment. Delta measurements are better than all-time averages and I/O load must be included. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| SQL duration low, API duration high | Inspect pool wait, network RTT, fetch and serialization stages. |
| Number of calls/page jumps after release | Diagnose N+1 ORM behavior; batch or join results safely. |
| Only cold connections slow | Inspect DNS, TCP/TLS, private endpoint and authentication latency. |
| Large result sets, ASYNC_NETWORK_IO rises | Measure client consumption and projection before tuning query CPU. |

#### How the evidence resolves our fictional incident

A trace shows 130 SQL round trips at approximately 42 ms RTT with low database CPU, explaining much of the eight-second checkout delay. The validated correction reduces round trips without changing order totals or transaction semantics and brings p95 toward the historical baseline.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** With application owner approval, limit redundant nonessential calls, route to a supported closer database endpoint where architecture allows, or temporarily cache safe read-only reference data. Do not cache mutable balances or change consistency guarantees without product and security review.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Revert the app code path if order totals, transaction boundaries or API error rate regress. Keep the previous pool/driver settings and monitor connections as well as throughput.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Refactor N+1 queries into parameterized set-based calls with bounded result size, use supported pool sizing and driver retry policy, align regions where justified, optimize private connectivity, and instrument every request across application and DB boundaries. Validate application semantics, data residency and cost before moving services.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Checkout endpoint p95 | 450 ms | 8.4 sec | 520 ms |
| SQL round trips/request | 8 | 130 | 9 |
| SQL CPU per call | 2 ms | 2 ms | 2 ms |
| Network RTT | 42 ms | 42 ms | 42 ms |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** Instrument a synthetic client that runs one bounded SQL call 100 times sequentially and another version that retrieves the same approved data set in one parameterized set-based call. Measure client elapsed, network RTT, SQL time and row parity. Do not run hundreds of network round trips against production.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 079.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** API p95 grows on cross-network database calls while SQL execution duration stays comparatively low.  
**First evidence:** Application trace spans (DNS, pool, TCP/TLS, SQL, fetch), database request duration, region topology, payload size, network RTT.  
**Scope:** `HYB,VM,DB,MI`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** With application owner approval, limit redundant nonessential calls, route to a supported closer database endpoint where architecture allows, or temporarily cache safe read-only reference data. Do not cache mutable balances or change consistency guarantees without product and security review.  
**Permanent direction:** Refactor N+1 queries into parameterized set-based calls with bounded result size, use supported pool sizing and driver retry policy, align regions where justified, optimize private connectivity, and instrument every request across application and DB boundaries. Validate application semantics, data residency and cost before moving services.  
**Rollback:** Revert the app code path if order totals, transaction boundaries or API error rate regress. Keep the previous pool/driver settings and monitor connections as well as throughput.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 003, Case 055, Case 074, Case 075, Case 080. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.


---

## Case 080 — Linked-Server Queries Stall Across Environments {#case-080}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** VIII — Always On, Hybrid Connectivity and Availability  
**Author:** Ahsan Kabir  
**Demand estimate:** `H` (qualitative editorial classification)  
**Applies to:** `SQL,VM,HYB,MI` — SQL Server on-premises (supported AG/log-shipping deployment and edition); SQL Server installed on Azure or another supported virtual machine; hybrid and cross-network deployments using SQL Server or Azure services; Azure SQL Managed Instance; managed features, permissions and service tiers differ  
**Observed symptom:** A local SQL request waits on a linked-server call while remote data retrieval or provider negotiation stalls.  
**Primary starting evidence:** Local remote-query waits, linked-server provider/configuration, remote query plan, rows transferred, network/TLS and distributed transaction state.  
**Status:** Professional training draft, not a verified production incident. All example values are fictional and SQL syntax must be tested against the target environment.

> **The production rule:** Availability is an end-to-end business property. A green AG status, low CPU, or successful job does not prove that users are recovering, replicas are current, or the agreed RPO is being met.

### 1. Instructor's production incident — where the story begins

A finance settlement job that normally finishes in five minutes now runs for 48 minutes. Its local stored procedure joins a few hundred local settlements to a remote orders table using a four-part name. The local SQL CPU stays low while the request waits on an external provider. The developer proposes raising the linked-server timeout to one hour. The DBA works with the remote owner and finds the remote plan scans 9 million orders and sends an enormous intermediate rowset back across the WAN. The fix is to push the selective filter and aggregation to the remote side, not to wait longer for a fundamentally wasteful data transfer. The team also checks provider version, encryption policy and transaction scope before recommending a replacement data integration design.

The incident commander records the UTC timeline, business impact, a matched healthy baseline and each responsible team. The story and all numbers are fictional teaching examples, not production observations.

#### Illustrative incident scoreboard

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Settlement job duration | 5 min | 48 min | 6 min |
| Rows transferred remotely | 12,000 | 9,000,000 | 14,000 |
| Local CPU | moderate | low | moderate |
| Remote logical reads | 12,000 | 1,900,000 | 18,000 |

The expected outcome is not just a smaller wait statistic. We must preserve result correctness, failover behavior, data durability and business transaction success. A mitigation that improves an internal counter but violates the recovery objective fails the acceptance test.

**Instructor question:** Which row measures the customer experience? Which rows diagnose a subsystem? Which of those would remain true if the application stopped sending requests entirely? Discuss why all three classes of evidence matter.

### 2. Basic concepts and operational intuition

A linked-server query crosses two optimizer and execution environments. SQL Server may push compatible predicates and joins to the remote source, or it may fetch far more rows and join locally. Provider capabilities, collation compatibility, remote statistics availability, authentication, network RTT, resource contention and distributed transaction behavior all influence the plan. OPENQUERY and EXECUTE AT can execute approved pass-through SQL on the remote server, but they require configuration, validation and injection-safe design; they are not automatic replacements for every four-part query. The meaningful metric is end-to-end result correctness and bytes transferred as well as SQL elapsed time.

**Think of it this way:** Instead of asking a branch office to send a summary of invoices for one customer, a clerk requests all invoices in the region and sorts them at headquarters. The network becomes the slowest conveyor belt in the company.

Draw the subsystem boundaries before choosing a tool. AG transport, log shipping, application reconnects and linked-server calls have different mechanisms and cannot share a one-button remedy.

Match request mix, concurrency, tenants, UTC interval, replica and service tier when comparing performance. For managed Azure services, use available database-scoped DMVs, Azure Monitor and client telemetry instead of assuming host/AG visibility.

#### Engineering distinctions to keep in view

**Remote pushdown test.** Compare the execution plan at the caller with the execution plan produced on the remote system. Measure remote rows examined, remote rows returned, bytes transferred, local rows joined and elapsed time. `OPENQUERY` may make remote execution more explicit, but do not blindly paste user text into its pass-through literal. Use a parameterized remote procedure or a safe approved dynamic execution interface when parameters are required.

Linked servers also add identity and transaction boundaries. Confirm who owns the remote service account, what row-level security applies remotely, and whether the local session is inside an active transaction. A distributed transaction can change locking, recovery and rollback behavior. Improving query elapsed time while leaving an unbounded DTC transaction is not an acceptable production outcome.

Consider architecture, not only SQL syntax. Repeated cross-network joins that transfer millions of rows may be better served by a curated local data set, a scheduled ingestion pipeline, change data capture or a maintained service API. Choose only when freshness, privacy, source-of-truth and recovery semantics are documented. A linked server is convenient; it is not a substitute for a data-integration design.

### 3. Stage 1 — Confirm and scope the incident

Record the first bad request, last healthy transaction, endpoint, target replica, recovery contract and build. Include one unaffected control path. Record region/subnet and current replica role where applicable.

For this case, the symptom is **A local SQL request waits on a linked-server call while remote data retrieval or provider negotiation stalls**. The first evidence to request is **Local remote-query waits, linked-server provider/configuration, remote query plan, rows transferred, network/TLS and distributed transaction state**. This is a starting hypothesis rather than a conclusion. Ask the infrastructure owner for a matching UTC period of storage/network/service signals and the product owner for the acceptable loss, freshness and outage limits. Record changes to patching, maintenance, capacity, routing, network policies, drivers and scheduled jobs.

**Minimum intake:** Topology, last failover, SQL build/tier, query volume, server-side versus application latency, errors, recent changes and an approved rollback owner.

**Handoff packet 1:** UTC time boundaries, affected and control operations, evidence sources, data protection objectives, deployment timeline, credentials/permissions scope, and accountable incident owner.

### 4. Stage 2 — Collect evidence with case-specific, commented SQL

Use only the scripts appropriate to the platform and replica. All are read-only or have externally active tests disabled in comments. Even diagnostic SELECTs can consume resources. Redact credentials, addresses and query literals.

**Platform and permission note.** AG DMVs and WSFC listener metadata apply to eligible SQL Server installations/VMs, not automatically to Azure SQL Database. SQL Server 2022+ performance-state permissions may differ from earlier versions. SQL Agent log-shipping metadata exists only where the feature is configured. A linked-server diagnostic requires the provider and remote access to exist. If a script refers to example `SalesDB`, `RemoteReporting`, or a particular AG name, replace it only after reviewing the target environment. Query Store scripts require Query Store enabled in the current database.


#### SQL Script 01 — Record UTC, build, database and edition

**Platform:** `ALL` (version and feature dependent). **Permission:** Normal metadata visibility; no server-wide performance grant required. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 01 — RECORD UTC, BUILD, DATABASE AND EDITION */
/* Context only. Run on the appropriate SQL Server or VM replica. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       @@SERVERNAME AS InstanceName,
       DB_NAME() AS CurrentDatabase,
       SERVERPROPERTY('ProductVersion') AS ProductVersion,
       SERVERPROPERTY('Edition') AS Edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**Interpretation.** Record the exact database and UTC clock. On a managed service, instance names are not a substitute for the database service tier. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 02 — Inspect linked servers and provider options

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** Metadata visibility for configured linked servers; remote access not implied. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 02 — INSPECT LINKED SERVERS AND PROVIDER OPTIONS */
/* Instance/VM/MI where linked-server feature is configured. */
SELECT name,product,provider,data_source,
       is_linked,is_data_access_enabled,is_rpc_out_enabled,
       connect_timeout,query_timeout
FROM sys.servers
WHERE is_linked=1;
```

**Interpretation.** Provider choice, RPC/data access flags and timeouts matter. Do not expose linked-server credentials or sensitive remote identifiers in published output. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 03 — Minimal linked-server availability probe (staging only)

**Platform:** `SQL,VM,MI,HYB` (version and feature dependent). **Permission:** Local and remote provider/connect privilege; remote probe is disabled. **Safety:** READ ONLY placeholder; remote probe commented. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 03 — MINIMAL LINKED-SERVER AVAILABILITY PROBE (STAGING ONLY) */
/* NETWORK-ACTIVE TEST — enable only for a known safe linked server.
EXEC sys.sp_testlinkedserver N'RemoteReporting';
*/
SELECT N'Run sp_testlinkedserver only after permission and remote-team approval' AS Instruction;
```

**Interpretation.** A successful connection probe proves reachability at one instant, not predicate pushdown, row transfer efficiency or remote query quality. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 04 — Compare pass-through with four-part query (staging)

**Platform:** `SQL,VM,MI,HYB` (version and feature dependent). **Permission:** Approved remote SELECT and provider access; staged tests disabled. **Safety:** STAGING / commented test. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 04 — COMPARE PASS-THROUGH WITH FOUR-PART QUERY (STAGING) */
/* EXAMPLE ONLY — run in staging with the remote DBA.
-- Potentially expensive four-part approach:
SELECT TOP (100) OrderID,OrderDate
FROM [RemoteReporting].[SalesDB].[dbo].[SalesOrders]
WHERE CustomerID=1248 ORDER BY OrderDate DESC;

-- Remote execution: filtered result is returned to caller.
SELECT * FROM OPENQUERY([RemoteReporting],
 'SELECT TOP (100) OrderID,OrderDate FROM SalesDB.dbo.SalesOrders
  WHERE CustomerID=1248 ORDER BY OrderDate DESC');
*/
SELECT N'Compare plans and rows transferred before choosing' AS Rule;
```

**Interpretation.** OPENQUERY executes the pass-through text on the remote data source; four-part queries may or may not push work down. Parameterization and permissions must be designed with the remote team. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 05 — Find remote execution waits and offending sessions

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 05 — FIND REMOTE EXECUTION WAITS AND OFFENDING SESSIONS */
/* Inspect active requests while linked call is stalled. */
SELECT TOP(30) r.session_id,r.command,r.status,r.wait_type,
       r.wait_time,r.total_elapsed_time,r.cpu_time,
       s.program_name,s.host_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Correlate session_id with app correlation ID and remote activity. OLEDB or PREEMPTIVE waits suggest an external dependency but do not identify which remote query is slow. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 06 — Detect active transactions before remote calls

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 06 — DETECT ACTIVE TRANSACTIONS BEFORE REMOTE CALLS */
/* Read-only session snapshot on local instance. */
SELECT s.session_id,s.open_transaction_count,s.status,
       s.program_name,r.command,r.wait_type,r.total_elapsed_time
FROM sys.dm_exec_sessions AS s
LEFT JOIN sys.dm_exec_requests AS r ON r.session_id=s.session_id
WHERE s.is_user_process=1 AND s.open_transaction_count>0;
```

**Interpretation.** Do not call a slow linked server inside a long local transaction without examining distributed transaction semantics, remote isolation and rollback risk. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 07 — Inspect current application sessions and network transport

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 07 — INSPECT CURRENT APPLICATION SESSIONS AND NETWORK TRANSPORT */
/* Instance/VM/MI; network address visibility can vary by security policy. */
SELECT TOP(30) s.session_id,s.program_name,s.host_name,s.login_name,
       c.net_transport,c.protocol_type,c.encrypt_option,
       c.connect_time,c.client_net_address,c.num_reads,c.num_writes
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_exec_connections AS c ON c.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY c.connect_time DESC;
```

**Interpretation.** Identify old connections and client program names. A pooled connection does not automatically reconnect after failover unless the driver/application handles broken connections. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 08 — Check TCP connections and recent connection patterns

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 08 — CHECK TCP CONNECTIONS AND RECENT CONNECTION PATTERNS */
/* No endpoint-side DNS test is possible purely through this SQL query. */
SELECT c.net_transport,c.encrypt_option,c.auth_scheme,
       COUNT_BIG(*) AS Connections, MIN(c.connect_time) AS OldestConnect
FROM sys.dm_exec_connections AS c
GROUP BY c.net_transport,c.encrypt_option,c.auth_scheme
ORDER BY Connections DESC;
```

**Interpretation.** Measure pool acquisition, DNS, TLS and latency from an approved client telemetry source. SQL DMVs cannot tell you whether an Azure private endpoint DNS zone is correct. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 09 — Capture recent cached query CPU and reads

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 09 — CAPTURE RECENT CACHED QUERY CPU AND READS */
/* Requires plan-cache visibility; cumulative while plans remain cached. */
SELECT TOP(15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
            NULLIF(qs.execution_count,0) AS decimal(18,0)) AS AvgLogicalReads,
       qs.last_execution_time
FROM sys.dm_exec_query_stats AS qs
ORDER BY qs.total_worker_time DESC;
```

**Interpretation.** A slow report after routing/failover might be caused by a different cached plan rather than replica transport. Compare equivalent parameters and statistics. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 10 — Capture active HADR-related waits

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 10 — CAPTURE ACTIVE HADR-RELATED WAITS */
/* Active request snapshot; wait_type can change between samples. */
SELECT TOP (30) r.session_id, DB_NAME(r.database_id) AS DatabaseName,
       r.status, r.wait_type, r.wait_time AS CurrentWaitMS,
       r.total_elapsed_time AS ElapsedMS, r.cpu_time AS CpuMS,
       r.blocking_session_id, s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.session_id <> @@SPID AND s.is_user_process=1
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** Use a request-level wait to identify an affected session. A normal-looking snapshot does not erase a past spike; sample around a reproducible incident. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 11 — Check visible scheduler queues

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 11 — CHECK VISIBLE SCHEDULER QUEUES */
/* Read-only snapshot on local replica. */
SELECT scheduler_id, current_tasks_count, runnable_tasks_count,
       current_workers_count, active_workers_count,
       pending_disk_io_count
FROM sys.dm_os_schedulers
WHERE status='VISIBLE ONLINE'
ORDER BY runnable_tasks_count DESC;
```

**Interpretation.** Persistent runnable queues can indicate CPU scheduling competition, but short bursts may be normal. Correlate with redo workload and guest/host CPU. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 12 — Create server-side timing anchor for a tiny probe

**Platform:** `ALL` (version and feature dependent). **Permission:** Permission to connect to the chosen database. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 12 — CREATE SERVER-SIDE TIMING ANCHOR FOR A TINY PROBE */
/* From the intended database session: no user-table reads. */
SELECT SYSUTCDATETIME() AS SQLClockUTC, @@SERVERNAME AS ConnectedServer,
       DB_NAME() AS CurrentDatabase, CAST(1 AS int) AS ProbeValue;
```

**Interpretation.** Measure this from the application with client timestamps for DNS, TCP/TLS, authentication, pool wait and total request. The SQL statement alone cannot report network round-trip time. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

#### SQL Script 13 — Find request waits associated with client data consumption

**Platform:** `SQL,VM,HYB` (version and feature dependent). **Permission:** VIEW SERVER PERFORMANCE STATE / VIEW SERVER STATE as applicable. **Safety:** READ ONLY. Example identifiers must be reviewed before execution.

```sql
/* CASE 080 / SCRIPT 13 — FIND REQUEST WAITS ASSOCIATED WITH CLIENT DATA CONSUMPTION */
/* Read-only. Azure SQL Database requires database-scoped equivalent/rights. */
SELECT TOP(25) r.session_id,r.wait_type,r.wait_time,
       r.cpu_time,r.total_elapsed_time,r.logical_reads,
       s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1
  AND r.wait_type IN ('ASYNC_NETWORK_IO','OLEDB','PREEMPTIVE_COM_GETDATA')
ORDER BY r.total_elapsed_time DESC;
```

**Interpretation.** ASYNC_NETWORK_IO can mean slow client fetching rather than faulty wiring. Compare row counts and client-read speed before blaming network capacity. Log UTC and target replica. Empty output may reflect scope, permissions, timing, or absence of the feature.

**Handoff packet 2:** Save outputs with query time, replica, database, permission context, captured identifiers and a short interpretation. Mark anything absent because of permissions or the sampling window; do not record “zero” for a measurement that the platform did not provide.

### 5. Stage 3 — Isolate the proven root cause

Use the decision table to select the next discriminating test. Reproduce with equivalent parameters, driver and concurrency in staging. In production, collect bounded samples; pair a queue or wait with matching application and infrastructure evidence.

| Discriminating evidence | Most useful next action |
|---|---|
| Large remote row transfer, small final result | Consider predicate/aggregation pushdown with an appropriate remote index. |
| Connection probe itself slow or intermittently fails | Investigate DNS, TLS, firewall, provider and authentication. |
| Remote plan efficient but local transaction waits | Inspect DTC/distributed transaction semantics and local blocking. |
| Local wait type OLEDB or PREEMPTIVE present | Correlate with remote telemetry rather than inferring a specific network failure. |

#### How the evidence resolves our fictional incident

The hypothetical remote query returns nine million candidate rows before a local join reduces them to 12,000. In staging a parameter-controlled remote pass-through returns the approved 14,000-row set and the job completes in six minutes. A separate correctness test confirms settlement totals and duplicate handling.

Ask a teammate to challenge the leading hypothesis. Could wrong database context, changed parameters or cumulative counters explain the observation? If unresolved, report the cause as **probable**, not proven.

**Root-cause template:** *During [UTC], [component] lagged [demand] because [evidence-supported mechanism], producing [measured effect]. A controlled comparison improved [business KPI] without violating [RPO/RTO/freshness].*

**Handoff packet 3:** Proven causal chain, competing hypotheses rejected and why, query/replica IDs, evidence timestamps, controlled-test comparison, and a list of failure modes not yet excluded.

### 6. Stage 4 — Mitigate safely during the incident

**First approved containment:** Reduce frequency of the nonessential settlement refresh or process a bounded customer/date window, with financial owner approval. If remote resources are overloaded, coordinate a safe rate limit. Do not blindly raise query timeout or kill an unknown distributed transaction.

Document change scope, operator, approval, expected metric, RPO/RTO impact and rollback trigger. Assign a second observer for data movement and errors. If the predicted metric does not improve, reconsider the hypothesis.

Avoid blind restarts, failovers, sync-mode changes, unidentified `KILL`s, and listener/provider changes. Follow the approved runbook.

**Rollback conditions:** Revert to the approved previous query path if row parity, settlement accuracy, remote workload or distributed transactions regress. Keep the prior provider/timeout configuration available.

#### Incident command decision record

| Required field | Example of a sufficient record |
|---|---|
| Business scope | Specific API, reporting pool, replica and impacted tenant groups |
| Evidence | Timestamped SQL sample + matching application and infrastructure metric |
| Approval | Named operations owner and data-protection approver |
| Change | Single bounded, reversible operation—not multiple speculative changes |
| Expected effect | A predicted improvement in the causal queue, wait or connection stage |
| Stop/rollback | Worsening errors, greater lag, correctness divergence or RPO/RTO breach |
| Closure | Business p95/p99, throughput, error count, and replica health sustained under load |

**Handoff packet 4:** Approval, operator, action start/finish, actual metric response, unintended side effects, rollback status and open risks.

### 7. Stage 5 — Apply lasting correction

Push selective operations remotely where the provider allows, maintain indexes and statistics on the remote source, use parameterized access and explicit type/collation handling, bound result sizes, and consider asynchronous integration/staging for large cross-environment joins. Test security, authentication and transactional consistency.

Test the correction against normal and peak workloads. Check write and read paths, recovery behavior, remote row parity or driver retry semantics as relevant to the case.

**Prevent recurrence.** Alert on case-specific slopes and business effects rather than static lifetime totals. For example, “redo queue grows across three comparable intervals and freshness exceeds SLA” is actionable; “replica lag high” is not. Assign an owner to each threshold.

A lasting fix removes the dependency, not just the timeout. Moving load to an overloaded primary or relaxing durability without approval is not recovery.

**Handoff packet 5:** Approved permanent-change description, dependency and version matrix, change-control record, staging benchmark, read/write regression results, integrity tests, and a fully rehearsed rollback path.

### 8. Stage 6 — Verify, monitor and close

Repeat the same functional operation at matched concurrency, calculating p95 from a sufficient sample. Compare queue slopes over equal intervals and confirm target replica, correctness and recovery policy—not just one successful request.

| Measurement | Healthy comparison | During incident | Illustrative correction |
|---|---:|---:|---:|
| Settlement job duration | 5 min | 48 min | 6 min |
| Rows transferred remotely | 12,000 | 9,000,000 | 14,000 |
| Local CPU | moderate | low | moderate |
| Remote logical reads | 12,000 | 1,900,000 | 18,000 |

The numbers are illustrative. Actual closeout needs a saved before/after dashboard, redacted SQL outputs, change review and service-owner approval. Faster queries with unapproved data-loss exposure do not qualify.

#### Example monitoring design (tune thresholds to actual service behavior)

- **Customer signal:** endpoint p95 and p99 over a defined business-volume window; retain request counts, failure rate, and top correlation IDs.
- **Database signal:** query-level waits/CPU/logical reads or job-stage times relevant to this case; note counter units and collection interval.
- **Availability signal:** observed replica/route role, AG transport and redo queues, or log-shipping backup-copy-restore stages as applicable.
- **Infrastructure signal:** WAN latency/loss, VM/storage IOPS, host CPU, private connectivity or remote provider response.
- **Protection signal:** RPO, RTO and data freshness checked against written service contracts; alert whenever a mitigation changes the protection model.

**Handoff packet 6:** Before/after comparison with equivalent conditions; any residual risk; approval to revert emergency mitigation; new alerts and owners; incident narrative preserved for audit.

### 9. Stage 7 — Instructor-led, nonproduction DBA lab

**Lab goal:** In a nonproduction pair of SQL Servers with a configured linked server, compare a four-part query and a safely constrained OPENQUERY version against synthetic data. Record remote plan, rows transferred, network time and exact aggregate parity. Never run an unrestricted remote-table scan as an incidental lab.

Use synthetic data in a dedicated test environment. Record the script number, target, UTC timestamp, expected and actual output, and application result. Assign a second observer for RPO/RTO during AG or log-shipping exercises.

#### Lab worksheet

| Exercise | Student action | Evidence to retain |
|---|---|---|
| A — Healthy baseline | Run compatible Scripts 01–04 on the correct server | UTC, roles, initial queues or connection details |
| B — Controlled anomaly | Run the approved test workload only in staging | Wait/queue slope, app span, remote resource metric |
| C — Differential diagnosis | Compare at least two hypotheses in the decision table | One falsifying observation per rejected hypothesis |
| D — Corrected design | Test approved query/configuration/app change | Matched before/after CPU, p95, error and throughput |
| E — Recovery check | Revert the test and reconfirm health | Data consistency, lag/freshness, connection recovery |

**Pause & Inspect.** A junior DBA says, “The most prominent DMV value is obviously the cause.” Explain how a queue measurement differs from a wait measurement and from a business SLA. Identify the exact extra evidence you would request before approving a change for Case 080.

**Micro-Challenge.** Create one paragraph proving why an attractive but wrong fix does not match the observed mechanism. Then build a one-page incident report with four timestamps: first bad application request, first bad subsystem signal, mitigation time, and verified recovery. Include the owner who approved the action.

**Instructor debrief.** Predict which metric should change first if the hypothesis is correct. Explain what an unchanged metric would mean, and distinguish a transient queue spike from a sustained RPO/freshness breach.

### 10. One-page emergency DBA quick-fix card

**Symptom:** A local SQL request waits on a linked-server call while remote data retrieval or provider negotiation stalls.  
**First evidence:** Local remote-query waits, linked-server provider/configuration, remote query plan, rows transferred, network/TLS and distributed transaction state.  
**Scope:** `SQL,VM,HYB,MI`; do not assume platform-equivalent DMVs or permissions.  
**Question 1:** Is the affected application request genuinely slower, or did only the monitoring status change?  
**Question 2:** Which exact replica, job stage, remote system, or client connection is responsible?  
**Question 3:** Is the observed value current, sampled, lifetime-accumulated, or a queue inventory?  
**Question 4:** Which independent observation would prove the root-cause hypothesis wrong?  
**Mitigation:** Reduce frequency of the nonessential settlement refresh or process a bounded customer/date window, with financial owner approval. If remote resources are overloaded, coordinate a safe rate limit. Do not blindly raise query timeout or kill an unknown distributed transaction.  
**Permanent direction:** Push selective operations remotely where the provider allows, maintain indexes and statistics on the remote source, use parameterized access and explicit type/collation handling, bound result sizes, and consider asynchronous integration/staging for large cross-environment joins. Test security, authentication and transactional consistency.  
**Rollback:** Revert to the approved previous query path if row parity, settlement accuracy, remote workload or distributed transactions regress. Keep the prior provider/timeout configuration available.  
**Done means:** Service-level p95, throughput and errors normalized **and** RPO/RTO, freshness, correctness and recovery procedures still meet policy.

#### Senior DBA's field notes

- Read the **unit and locality** of every metric. An AG DMV sampled on a secondary and a primary-side queue are not interchangeable. A failed job stage is not a statement of database health.
- A plan change, a driver update or a routing policy can coincide with an incident without causing it. Require a mechanism that predicts a measurable change.
- Production safety is part of the answer: record owner, approval, rollback and business integrity checks before the operator touches data movement or connectivity.
- Repeatability matters more than a heroic one-off result. If the correction cannot survive the next failover, load peak or remote link issue, the root cause remains operationally unresolved.

**Cross-case reading:** Case 003, Case 055, Case 079. Follow these cases when the evidence shifts from this symptom to a related bottleneck.

**Final instructor's reminder:** Do not confuse a fast database response with a successfully completed business transaction. The goal is an available, correct and recoverable system—not a green chart.
