

# Part IV — Blocking, Deadlocks and Concurrency {#part-04}

*Investigate blocking, deadlocks, isolation and concurrency behavior.*

## Case 031 — A Blocking Chain Freezes an Entire Application {#case-031}

**Observed symptom:** An order-processing service stops responding while many requests wait behind one session.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 09:17, customer support has the worst kind of status update: “Everything is spinning. No errors, no receipts, just spinning.” The dashboard shows forty-eight checkout requests still running. CPU is only 14 percent. The development team immediately proposes adding indexes, then proposes a restart. Both ideas are premature.

“Can we kill the longest-running query?” the incident manager asks. “Not yet,” says the DBA. “Long-running is not the same as responsible. One query might be the victim, another may be an intermediate blocker, and the session that started this could be sleeping.” The team captures a single UTC timestamp across application tracing and SQL requests. Several waiting requests have `LCK_M_S`; another has `LCK_M_X`. Each points toward a session, and the pointers seem to converge.

The DBA traces sessions 82 and 84 to session 67, but session 67 is absent from `sys.dm_exec_requests`. In the teaching scenario, session 67 is a pooled application connection that finished a statement and left the transaction open during an external fraud-check call. Its locks remain. The application engineer recognizes the code path: transaction first, network call second, commit last. “We’ve been paying for that design for months,” she says. “Today it finally sent us the invoice.”

An index might reduce the number of rows touched, but it would not fix the external service call inside the transaction. The DBA records the evidence, contacts the service owner, and prepares a reversible mitigation rather than executing a blind `KILL`. The rest of the chapter shows how to prove the chain, not merely guess at it.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

A **blocking chain** is a series of requests in which one request cannot obtain a lock because another transaction owns an incompatible lock. A root or **head blocker** is not necessarily executing a request at the moment you look. An **intermediate blocker** is both waiting on one resource and blocking another request on a different resource. SQL Server's deadlock detector does not normally end an ordinary one-direction chain; a deadlock has a **cycle** in the wait-for graph.

The `blocking_session_id` in `sys.dm_exec_requests` is useful but is a live point-in-time property. Special negative values have documented meanings and are not session identifiers that a DBA may terminate. Lock waits and PAGE latch waits are different phenomena. A `LCK_M_S` wait means a lock must be granted; it does not tell us the SQL statement that first acquired the conflicting lock.

**Mental model:** Picture a single-lane bridge. Vehicle B is stopped by A, and C stops behind B. Honking at C does not move A; identifying the first vehicle and why it cannot leave does.

A transaction's **begin time**, last application statement, and resource ownership need to be correlated. A sleeping SPID can still own a lock. An open transaction count by itself does not identify which lock is held. As a disciplined investigator, align the database snapshot with application trace IDs and reconcile object/key scope before making a business-impacting decision.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Record current blocked-request count and the oldest pending checkout. | Save UTC time, workload and business symptom before any change. |
| Capture | Capture request/waiting-task IDs and open transactions; include sleeping sessions. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Follow positive blocking SPIDs to an actual head blocker; distinguish deadlocks. | A wait-type name alone does not prove cause. |
| Prove | Match an incompatible granted lock and waiter on the same resource, then app trace. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | With owner approval, pause the offending batch or finish the abandoned transaction. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not KILL the longest-running request, enable NOLOCK, or reset SQL Server. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Which session started the transaction, which order keys are blocked, and did an application HTTP call take place between `BEGIN TRAN` and `COMMIT`? Record when connection pooling reused the connection and whether timeouts increased retries.

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** On Azure SQL Database use database-scoped metadata/permissions. RCSI can remove some reader/writer blocking but not writer/writer conflicts or schema locks; optimized locking changes lock shape on supported databases.

**Handoff packet 1 — scope:** `031 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Find sleeping sessions that could be head blockers

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. A sleeping head blocker is not shown in
   sys.dm_exec_requests. Restrict to sessions with open transactions.
   Check s.last_request_end_time against a real UTC incident clock. */
SELECT TOP (40) s.session_id, s.status, s.open_transaction_count,
       s.last_request_start_time, s.last_request_end_time,
       s.program_name, s.host_name, s.login_name
FROM sys.dm_exec_sessions AS s
WHERE s.is_user_process=1 AND s.open_transaction_count>0
ORDER BY s.last_request_end_time ASC;
```

**How to read the result:** Check the sleeping owner and transaction age. Last-request metadata may be stale; a sleeping session is not necessarily a blocker.


#### SQL Script 07 — Trace positive session IDs toward the root blocker

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Build a bounded CURRENT blocking chain.
   Negative IDs are excluded from the recursion; a cycle is avoided
   by limiting recursion and by not treating this as deadlock XML. */
;WITH edges AS (
 SELECT r.session_id, r.blocking_session_id
 FROM sys.dm_exec_requests AS r WHERE r.blocking_session_id > 0
), chain AS (
 SELECT e.session_id AS leaf_id,e.blocking_session_id AS blocker_id,0 AS depth
 FROM edges AS e
 UNION ALL
 SELECT c.leaf_id,e.blocking_session_id,c.depth+1
 FROM chain AS c JOIN edges AS e ON e.session_id=c.blocker_id
 WHERE c.depth < 16 AND e.blocking_session_id>0
)
SELECT TOP (100) leaf_id,blocker_id,depth
FROM chain ORDER BY leaf_id,depth OPTION(MAXRECURSION 20);
```

**How to read the result:** For each waiting leaf follow the chain to the last positive blocker; confirm the root in the sessions DMV, even if no active request exists.


#### SQL Script 08 — Show lock waiter / grant relationships for the database

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. Lock resources require careful matching:
   database ID, type and associated entity; key hashes may differ.
   Do not claim same table means same exact resource. */
SELECT TOP (70) request_session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID()
  AND request_status IN ('GRANT','WAIT','CONVERT')
ORDER BY resource_associated_entity_id,request_session_id;
```

**How to read the result:** Look for WAIT/CONVERT paired with incompatible GRANT on the matching resource. Workloads change while you sample.


#### SQL Script 09 — Capture a bounded SQL statement sample for active waiters

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. Restrict text to TOP 15 and only display
   permitted text. SQL text may contain personal/customer data. */
SELECT TOP (15) r.session_id,r.wait_type,r.blocking_session_id,
       LEFT(st.text,800) AS sanitized_text_review_required
FROM sys.dm_exec_requests AS r
OUTER APPLY sys.dm_exec_sql_text(r.sql_handle) AS st
WHERE r.wait_type LIKE N'LCK_M%'
ORDER BY r.wait_time DESC;
```

**How to read the result:** Match the statement to an application trace. Do not assume the blocker last executed the same command as the waiter.


#### SQL Script 10 — Measure number and age of currently blocked requests

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. COUNT is instantaneous; repeated captures
   with UTC timestamps are needed for a duration trend. */
SELECT SYSUTCDATETIME() AS capture_utc,
       COUNT_BIG(*) AS blocked_requests,
       MAX(total_elapsed_time) AS max_elapsed_ms,
       SUM(CASE WHEN wait_type LIKE N'LCK_M%' THEN 1 ELSE 0 END) AS lock_waiters
FROM sys.dm_exec_requests
WHERE blocking_session_id>0;
```

**How to read the result:** Separate the count of requests blocked now from historical application p95. Sample at low frequency during the incident.


#### What the evidence would look like (fictional example only)

| Field | ILLUSTRATIVE ONLY |
|---|---|
| 09:21 lock waiters | 48 |
| Positive chain | 84 → 82 → 67 |
| Session 67 | sleeping; open transaction; app `OrderProcessingService` |
| Oldest transaction | 235 seconds |
| Confirmed from fictional app trace | Fraud-check HTTP request was inside transaction |

The **fictional** app trace is the deciding evidence. A real diagnosis needs matching resource ownership and actual timestamps.

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

First test whether the proposed head blocker truly owns the incompatible lock. A request showing `blocking_session_id=67` is a pointer; validate the same lock resource and transaction. Next ask what session 67 is doing: completed a batch and sleeping, or legitimately processing an external call? Finally reconstruct the call order from the application trace. If the SQL client returned control while the transaction was open, it can remain a blocker even with low SQL CPU.

In a staging replay isolate one order key. Start transaction A and update it without committing; session B should wait on an incompatible operation, while observer C records locks. End A explicitly and confirm B proceeds. Repeat with a shorter transaction and verify not only latency but that the order status is committed exactly once. A deadlock graph with a cycle would shift the diagnosis to Case 032.

#### Decision matrix: test competing explanations

| Hypothesis | Supporting evidence | Evidence that weakens it | Next controlled test |
|---|---|---|---|
| Sleeping open head blocker | Incompatible GRANT and WAIT resource; long transaction age | No lock conflict for blocking key | Reproduce open transaction with same key in staging |
| Schema modification | `Sch-M` granted, many `Sch-S` waits | No schema-lock wait/resource | Inspect approved deployment DDL window |
| Inefficient scan holding locks broadly | High reads, large lock footprint, poor predicate | One exact row affected, short transaction | Rewrite predicate / index in staged replay |
| Genuine deadlock | Actual XE deadlock cycle and 1205 victim | One-direction wait chain without cycle | Inspect XML, not DMV snapshot |
| Nonlock I/O/latch | PAGEIOLATCH/PAGELATCH rather than lock wait | Clear incompatible LCK_M wait | Shift to storage/latch diagnostics |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

In the teaching incident the application owner confirms no legitimate business work remains for the abandoned session, and the team first attempts safe application-side cancellation/rollback from the owning context. If it cannot reach that context, incident command assesses the transaction's uncommitted changes, rollback time and downstream side effects before authorizing a targeted administrative termination. No `KILL` command is executed by this chapter.

A safer interim action may be pausing the specific fraud-check transaction path or limiting admission to the affected queue, provided checkout semantics and replay guarantees are preserved. Record queued work, timestamps and the catch-up plan so resolving SQL blocking does not silently lose orders.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Transaction structure is the durable fix: calculate inputs before `BEGIN TRAN`; perform a bounded, indexed update; write the outbox/event in the same short transaction if required; commit; only then perform the external network action via an idempotent consumer. Use `SET XACT_ABORT ON` where the application's semantics support it, and explicit `TRY/CATCH` handling with `XACT_STATE()`.

Illustrative *review-only* pseudocode, not executable production SQL:

```sql
/* CHANGE PROPOSAL ONLY: assumed dbo.Orders and dbo.Outbox. */
/*
SET XACT_ABORT ON;
BEGIN TRY
    BEGIN TRAN;
    UPDATE dbo.Orders SET Status=@NewStatus
     WHERE OrderID=@OrderID AND Status=@OldStatus;
    -- Assert @@ROWCOUNT and business invariant here.
    INSERT dbo.Outbox (OrderID,EventType) VALUES (@OrderID,N'StatusChanged');
    COMMIT;
END TRY
BEGIN CATCH
    IF XACT_STATE()<>0 ROLLBACK;
    THROW;
END CATCH;
-- Network delivery is AFTER commit, idempotent/retryable.
*/
```

An RCSI change can help some readers but it cannot end a writer/writer conflict, and it changes statement consistency and version-store load. Treat it as a separate reviewed project.

#### Production implementation / rollback approach

Roll out the shorter transaction behind a feature flag. Exercise retry, process crash, client cancel, failover and duplicate outbox delivery. Compare row counts and event IDs; any mismatch is an immediate rollback trigger. Keep the prior application build available, and validate after disabling the flag that the pool has no leaked transactions.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

For the fictional example, blocked requests fall toward zero when the owner finishes the transaction; this is **not** measured production success. In a real incident measure the longest blocked age and blocked requests *per minute*, p95/p99 checkout, transactions/minute, and error/duplicate-order counts. Set an initial alert on a positive blocking chain persisting beyond the observed healthy norm (e.g., 30 seconds for an OLTP endpoint), then calibrate by workload.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** Session 67 is sleeping and has an open transaction; session 84 is waiting on 82. Which session should the DBA kill? **Discussion:** Neither automatically. Trace 84→82→67 and establish whether 67 owns the incompatible resource. Contact its owner, distinguish needed work from abandoned work, and assess rollback cost before requesting any termination.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** A new dashboard query is slow, but it has `PAGEIOLATCH_SH` and `blocking_session_id=0`. Is it part of the lock chain? **Answer:** Not from this evidence; its wait is related to physical page I/O. Capture file and logical-read data, and do not force it into the blocking narrative.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Lab setup (execute manually only after uncommenting in a disposable DB):**

```sql
/* LAB ONLY — SESSION SETUP (isolated, never production)
CREATE TABLE dbo.LabOrders(OrderID int PRIMARY KEY, Status varchar(20));
INSERT dbo.LabOrders VALUES(1,'New');
*/
```

**Session A — owner:**
```sql
/* LAB ONLY — keep window open until Session B starts.
BEGIN TRAN;
UPDATE dbo.LabOrders SET Status='Pending' WHERE OrderID=1;
SELECT @@SPID AS OwnerSPID, @@TRANCOUNT AS OpenTranCount;
-- DO NOT COMMIT YET. Finally run: ROLLBACK;
*/
```

**Session B — waiter:**
```sql
/* LAB ONLY — may block under locking READ COMMITTED.
-- Under RCSI, instead issue a conflicting UPDATE to demonstrate writer/writer.
SELECT Status FROM dbo.LabOrders WITH (READCOMMITTEDLOCK) WHERE OrderID=1;
*/
```

**Observer C:** use SQL Scripts 02, 04, 05 and 07 while Session B waits. Finally `ROLLBACK` in A, verify B completes, and remove the disposable table after both connections finish. The `READCOMMITTEDLOCK` hint forces locking read for this particular lab even if RCSI is enabled; it is **not** a production tuning recommendation.

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

The worst incident response is to “fix” the person at the end of the queue. The useful DBA skill is finding the transaction that owns the resource and explaining why it stays open. Blocking is normal; **unbounded blocking during peak business traffic** is the incident. Optimize the transaction, not the panic.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 032 — Deadlock Victim Error 1205 Interrupts Transactions {#case-032}

**Observed symptom:** A transaction is rolled back by error 1205 while other database work continues.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 11:06 the payment team has a strange report: the payment service is healthy, CPU is reasonable, yet a fraction of order confirmations fail with SQL error 1205. The on-call developer calls it “random blocking.” The DBA asks for the deadlock graph instead of a screenshot of yesterday's CPU chart.

“I see two procedures touching the same two tables,” the DBA says. “One updates inventory then order status. The other touches the order then inventory.” The developer replies, “They are both doing valid work!” That is precisely the problem. Two correct operations can acquire incompatible locks in opposite order, creating a cycle that the engine cannot resolve by waiting. SQL Server selects a deadlock victim, rolls back that victim's transaction, and allows the other side to continue.

The billing engineer suggests adding an automatic retry loop around the failed SQL statement. “Around the **whole business transaction**,” the DBA corrects, “and only if it is safe to retry. We don't want to charge the same card twice because a database deadlock appeared.”

The team retrieves the XML deadlock report, labels the victim process, process list, and resource owners/waiters, and reconstructs a two-node cycle. They also discover a service retry that reran only the final UPDATE but not its preceding validation. The illustrative corrective plan standardizes object order, narrows indexes and transactions, and adds bounded transaction-level retries keyed by an idempotency token. A line of code may prevent 1205 today, but only a transaction design prevents it from becoming a data-integrity bug tomorrow.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

**Blocking** is a directed wait: A waits for B. A **deadlock** is a directed cycle: A waits for B while B waits for A (or a longer cycle). SQL Server chooses a victim based on deadlock priority and rollback cost; the chosen victim is not necessarily the developer at fault. Error **1205** means the victim transaction was rolled back and can be retried only with business-side safeguards.

A **deadlock XML graph** contains `victim-list`, `process-list`, and `resource-list`. Inspect each owner-list and waiter-list mode, object/index, isolation level, host and input buffer. Different deadlocks include update-order, conversion, key-range and parallel-exchange patterns. Not all deadlocks can be fixed by “add an index.”

**Mental model:** Two people each hold one of two keys and refuse to release it until the other key is delivered. A queue eventually moves; a cycle cannot until one person gives up a key.

A whole-transaction retry uses a new transaction boundary after 1205. Exponential backoff plus jitter avoids synchronized retry storms. Ensure business idempotency for payments, inventory and external calls; never assume retried SQL is side-effect free.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Capture exact UTC 1205 errors, workload and app retry behavior. | Save UTC time, workload and business symptom before any change. |
| Capture | Retrieve deadlock XML from the appropriate XE scope; retain victim/process/resource lists. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Draw owner→waiter cycle and identify lock order, indexes and predicates. | A wait-type name alone does not prove cause. |
| Prove | Reproduce opposite update order in a disposable staging database. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Pause an offending new batch or deploy bounded idempotent whole-transaction retry. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not blindly retry a payment, force DEADLOCK_PRIORITY or assume victim is guilty. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** What is the idempotency key? Which two procedures and objects participate? Are retries applied to the complete transaction, and can a remote payment have occurred before rollback?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Boxed SQL Server and supported MI have default system_health captures of `xml_deadlock_report`; Azure SQL Database has no built-in server-level system_health and uses database-scoped `database_xml_deadlock_report` with a configured database XE session.

**Handoff packet 1 — scope:** `032 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Read deadlock XML from system_health (SQL Server / MI)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. SQL Server / supported Managed Instance only.
   Requires permission to view server XE session targets.
   Ring buffer is bounded and may evict older events. */
;WITH raw AS (
 SELECT CAST(t.target_data AS xml) AS target_data
 FROM sys.dm_xe_session_targets AS t
 JOIN sys.dm_xe_sessions AS s ON s.address=t.event_session_address
 WHERE s.name=N'system_health' AND t.target_name=N'ring_buffer'
)
SELECT TOP (20) e.n.value('@timestamp','datetime2') AS event_time_utc,
       e.n.query('.') AS deadlock_event
FROM raw CROSS APPLY raw.target_data.nodes(
 N'RingBufferTarget/event[@name="xml_deadlock_report"]') AS e(n)
ORDER BY event_time_utc DESC;
```

**How to read the result:** Use the returned XML rather than raw SQL errors to locate owners/waiters. If the ring buffer has rolled over, use the approved event_file retention process.


#### SQL Script 07 — Inspect existing database XE targets (Azure SQL Database)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Azure SQL Database / database-scoped XE.
   This checks only existing sessions; it does not CREATE one.
   A target may be event_file in Azure Storage instead of ring_buffer. */
SELECT s.name AS session_name, t.target_name,
       TRY_CAST(t.target_data AS xml) AS target_xml
FROM sys.dm_xe_database_sessions AS s
JOIN sys.dm_xe_database_session_targets AS t
  ON s.address=t.event_session_address
WHERE s.name LIKE N'%deadlock%' OR t.target_name=N'ring_buffer';
```

**How to read the result:** If no session captures `database_xml_deadlock_report`, request approved database-scoped XE instrumentation. Do not assume the system_health ring buffer exists in Azure SQL Database.


#### SQL Script 08 — Review recent error events already stored in Query Store (context only)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. Query Store plans do NOT replace a deadlock
   graph. This identifies queries/plans worth matching to app logs. */
SELECT TOP (20) q.query_id, p.plan_id,
       p.last_execution_time, p.is_forced_plan
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON p.query_id=q.query_id
ORDER BY p.last_execution_time DESC;
```

**How to read the result:** Use query IDs to relate execution regressions to timestamps. Query Store does not store the victim→resource cycle; rely on XE for diagnosis.


#### SQL Script 09 — Inspect current lock owners and waiters around reproducer

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. Capture during isolated lab, not after 1205;
   actual deadlock might be over before this DMV sample. */
SELECT TOP (60) request_session_id,resource_type,
       resource_associated_entity_id,request_mode,request_status
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID()
ORDER BY request_session_id,resource_type;
```

**How to read the result:** This may show one direction before resolution, not the full deadlock. Use XML as the definitive historical event.


#### SQL Script 10 — Inventory relevant isolation settings

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Isolation affects locking and key ranges;
   settings here are not prescriptions to disable isolation. */
SELECT name,is_read_committed_snapshot_on,
       snapshot_isolation_state_desc,compatibility_level
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read the result:** Record isolation alongside deadlock XML process attributes. Changing to RCSI does not solve every write/write or key-range deadlock.


#### What the evidence would look like (fictional example only)

| XML element | ILLUSTRATIVE ONLY |
|---|---|
| victim-list | Order confirmation request, transaction A |
| process A | Owns X lock on `Inventory`, waits for `Orders` |
| process B | Owns X lock on `Orders`, waits for `Inventory` |
| app errors | 1205 at 11:06:03 UTC and 11:06:07 UTC |

That cycle explains the failure. It **does not** prove which SQL rewrite is safe for a real payment workflow.

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Sketch a wait-for graph: A owns Inventory and needs Orders; B owns Orders and needs Inventory. The cycle is concrete. Inspect XML resources to see whether these are keys, pages, metadata locks or parallel exchange owners. If the graph contains a different shape, do not force the simple two-table story onto it.

The controlled test uses two connections with explicit opposite UPDATE order. Confirm that one transaction becomes the 1205 victim and is rolled back. Now rewrite the order of operations in both procedures to acquire `Orders` and then `Inventory`. Rerun at equal concurrency while checking all business invariants. `SET DEADLOCK_PRIORITY LOW` can choose which work loses; it is not an actual cure.

#### Decision matrix: test competing explanations

| Candidate | Evidence for | Evidence against | Safe next check |
|---|---|---|---|
| Opposite object order | XML shows two objects with reversed ownership | Same order in all call paths | Map statement order from code and XEvent |
| Conversion deadlock | Both processes convert shared to exclusive locks | No conversion mode in XML | Use exact owner/waiter modes |
| Key-range locking | RangeS-U/RangeI-N ownership in XML | No serializable/range predicate | Inspect unique constraints and isolation |
| Parallel exchange | ExchangeEvent resources in graph | Graph contains only KEY locks | Evaluate parallel plan in staging |
| Missing selective index | Large scan and broad lock footprint | Point seeks already efficient | Compare actual plan and indexes |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

For a burst caused by a new release, incident command may temporarily disable the offending job/endpoint or limit concurrent workers while preserving queue ordering. Application retries are acceptable only if the **entire transaction** is idempotent. Use bounded exponential backoff with jitter and log attempt number and idempotency key. A timeout or deadlock should not result in duplicate card charges, duplicate stock decrements, or two emails announcing one order.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Design every related workflow to acquire objects/keys in one canonical order. Keep the time between first lock and COMMIT short. Add targeted indexes only when the observed plan scans too broadly. Keep business validation and updates in the same atomic transaction, but place remote calls outside it using a reliable outbox or equivalent deduplication strategy.

The following pattern illustrates transaction-level catch/rollback, **not** a complete payment API:

```sql
/* CHANGE DESIGN EXAMPLE — NOT FOR PRODUCTION EXECUTION
SET XACT_ABORT ON;
BEGIN TRY
  BEGIN TRAN;
  UPDATE dbo.Orders SET State='Paid' WHERE OrderID=@OrderID;
  UPDATE dbo.Inventory SET Quantity=Quantity-@Qty
   WHERE ProductID=@ProductID AND Quantity>=@Qty;
  IF @@ROWCOUNT<>1 THROW 51000,'Insufficient stock',1;
  COMMIT;
END TRY
BEGIN CATCH
  IF XACT_STATE()<>0 ROLLBACK;
  THROW; -- App checks 1205 and retries WHOLE idempotent operation
END CATCH;
*/
```

After a deadlock, the client must start a fresh transaction. The statement alone is not the unit of retry. Build an idempotency ledger keyed by the business operation and test exactly-once *business effects*, not just successful SQL return codes.

#### Production implementation / rollback approach

Run the old and new stored-procedure versions in replay with competing parameter shapes and duplicate requests. Track deadlock graphs, p95, retries, stock accuracy, charge idempotency, and rollback. Keep a feature flag for the new object order, but ensure both versions are never active concurrently if their lock order conflicts.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Target deadlocks per 10,000 business transactions and retries per request, not an arbitrary count. Confirm 1205 reports are trending down at equal throughput and that an intentional failure correctly rolls back both tables. Alert on any recurring cycle tied to the same resources while logging full transaction IDs and idempotency keys without customer secrets.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** The XML identifies session A as the victim. Did A cause the deadlock? **Answer:** Not necessarily. Victim selection is an engine resolution choice. Analyze **all** owners, waiters, acquisition order and transaction code to find the contributing design.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** The app retries a payment after 1205 by calling the external payment service again. What needs to change? **Answer:** Use a durable idempotency token and separate database transaction retry from external side effects; never re-charge because one SQL transaction was rolled back.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Setup — an approved disposable DB only:**

```sql
/* LAB ONLY
CREATE TABLE dbo.LabA(ID int PRIMARY KEY, V int NOT NULL);
CREATE TABLE dbo.LabB(ID int PRIMARY KEY, V int NOT NULL);
INSERT dbo.LabA VALUES(1,0);
INSERT dbo.LabB VALUES(1,0);
*/
```

**Session A (start first):**
```sql
/* LAB ONLY — Session A
BEGIN TRAN;
UPDATE dbo.LabA SET V=V+1 WHERE ID=1;
WAITFOR DELAY '00:00:04';
UPDATE dbo.LabB SET V=V+1 WHERE ID=1;
COMMIT;
-- If interrupted and transaction remains open: ROLLBACK;
*/
```

**Session B (start before A's second UPDATE):**
```sql
/* LAB ONLY — Session B
BEGIN TRAN;
UPDATE dbo.LabB SET V=V+1 WHERE ID=1;
WAITFOR DELAY '00:00:04';
UPDATE dbo.LabA SET V=V+1 WHERE ID=1;
COMMIT;
-- Handle 1205 in the client, then explicitly verify @@TRANCOUNT.
-- If any transaction remains open: ROLLBACK;
*/
```

Run observer DMV snapshots while the locks cross. Capture deadlock XML where supported. Afterwards check that exactly one transaction committed and that final `V` values are consistent. Drop disposable tables **only after** both sessions have ended; retries should be separately implemented and tested.

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

A DBA learns not to fear error 1205 itself: the engine protects consistency by sacrificing a transaction. The business risk comes when applications ignore that rollback or repeat non-idempotent side effects. Fix transaction order and contract, then monitor the cycle rather than celebrating an empty CPU graph.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 033 — An Idle Session Holds Locks for Minutes {#case-033}

**Observed symptom:** A sleeping SQL session with an open transaction blocks other work while showing no active query.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 15:42 a support engineer reports that changing a shipping address takes thirty seconds. A DBA queries `sys.dm_exec_requests` and notices several waiting updates, each blocked by session 113. When she searches for active request 113, nothing appears. “It vanished!” the engineer says. “No,” the DBA replies. “It may have finished its statement without finishing its transaction.”

Session 113 appears in `sys.dm_exec_sessions` with `status = sleeping` and one open transaction. Its last request ended minutes earlier. The application name belongs to a shipping-service pool. A quick `KILL` would be tempting, but a session can hold a legitimate open transaction while a process performs other work; the team must trace what owns that transaction and which resource is locked.

In the fictional trace, a code path begins a transaction, updates a shipping row, then awaits a queue acknowledgment. An exception prevents the COMMIT path, but the connection remains checked out. Two customers retry, increasing concurrency and making the original wait even harder to see. The DBA demonstrates the difference between **sleeping** and **inactive work**: the request has ended, but transaction ownership remains until commit, rollback, or connection termination.

The application engineer proposes a `using`/`finally` cleanup and a smaller transaction scope. The DBA agrees only after confirming the business operation can be retried safely. The goal is not just to make session 113 disappear; it is to prevent the next exception from leaving another transaction open.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

Session status and transaction status are different facts. `sleeping` tells you there is no active request; it does not say whether the session has an open transaction or still owns a lock. `open_transaction_count` points to a transaction lifecycle worth investigating, but does not prove blocking. The **grant** side must be associated with an incompatible **wait** on a matching resource.

`last_request_end_time` is the time the last request finished, not necessarily the transaction start. A connection pool can keep connections alive and can confuse attribution if an application does not correctly clean up. `DBCC INPUTBUFFER` or `sys.dm_exec_input_buffer` may show the latest request; neither gives a full historical transaction trace.

**Mental model:** The delivery driver has parked and turned off the engine, but the loading-bay key is still in his pocket. The loading bay remains unavailable even though the driver is idle.

Track session ID, transaction ID, begin time and app request ID together. An abandoned distributed transaction or schema modification can look different; never assume every sleeping session with `open_transaction_count=1` is unsafe.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Identify blocked sessions and root positive SPID. | Save UTC time, workload and business symptom before any change. |
| Capture | Check sleeping head blocker in sessions, active transaction map and lock grants. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Distinguish open idle transaction from a harmless pooled connection. | A wait-type name alone does not prove cause. |
| Prove | Match lock resource and ownership, then confirm trace/timeout lifecycle. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Request owner-led rollback, cancellation or endpoint throttle with approval. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not trust the last input buffer as proof or kill a session based only on sleep status. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** What code path checked out the pooled connection? Did it enter `BeginTransaction`, call external work, then escape without rollback? How long has the transaction been open compared with last_request_end_time?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Azure SQL Database database-scoped session visibility and permissions may hide other databases. A connection pool is client-owned and the database alone does not prove pool reuse semantics.

**Handoff packet 1 — scope:** `033 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Identify sleeping user sessions with outstanding transactions

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. No assumptions about locks from status alone. */
SELECT TOP (50) session_id,status,program_name,host_name,
       open_transaction_count,last_request_start_time,last_request_end_time
FROM sys.dm_exec_sessions
WHERE is_user_process=1 AND status=N'sleeping'
  AND open_transaction_count>0
ORDER BY last_request_end_time;
```

**How to read the result:** Compare last active request end time against transaction begin time from Script 04; both are needed.


#### SQL Script 07 — Tie the session to the active transaction ID

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Identify transaction identity and state. */
SELECT TOP (50) st.session_id,st.transaction_id,
       at.transaction_begin_time,at.transaction_type,
       at.transaction_state,st.is_user_transaction
FROM sys.dm_tran_session_transactions AS st
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id=st.transaction_id
ORDER BY at.transaction_begin_time;
```

**How to read the result:** A transaction older than the healthy request SLA is a candidate, not an automatic failure.


#### SQL Script 08 — Locate blocked requests whose blocker is sleeping

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. The blocker may not exist in requests. */
SELECT TOP (40) r.session_id AS waiting_spid,r.wait_type,
       r.wait_time,r.blocking_session_id AS blocker_spid,
       b.status AS blocker_status,b.open_transaction_count,
       b.program_name AS blocker_app
FROM sys.dm_exec_requests AS r
LEFT JOIN sys.dm_exec_sessions AS b
  ON b.session_id=r.blocking_session_id
WHERE r.blocking_session_id>0
ORDER BY r.wait_time DESC;
```

**How to read the result:** If blocker_status is sleeping with an open transaction, inspect actual lock ownership and app trace before acting.


#### SQL Script 09 — Inspect the most recent input buffer carefully (optional)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY but may expose sensitive application SQL.
   Use an identified authorized SPID, not a wide scan.
   Permissions differ across editions/service tiers. */
DECLARE @TargetSessionID smallint=113; -- Replace with proven blocker
SELECT event_type,parameters,LEFT(event_info,500) AS last_input_sample
FROM sys.dm_exec_input_buffer(@TargetSessionID,NULL);
```

**How to read the result:** Only shows last available input, not the historical BEGIN TRAN statement. Do not paste unredacted customer data.


#### SQL Script 10 — Show locks held by one identified session

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Replace @TargetSessionID after verification. */
DECLARE @TargetSessionID smallint=113;
SELECT TOP (50) resource_database_id,resource_type,
       resource_associated_entity_id,resource_description,
       request_mode,request_status,request_owner_type
FROM sys.dm_tran_locks
WHERE request_session_id=@TargetSessionID
ORDER BY request_status,resource_type;
```

**How to read the result:** A granted incompatible lock matched with a waiting lock establishes the resource relationship; count alone is not sufficient.


#### What the evidence would look like (fictional example only)

| Observation | ILLUSTRATIVE ONLY |
|---|---|
| Session 113 | `sleeping`, 1 open transaction |
| Last request end | 15:37 UTC |
| Transaction begin | 15:34 UTC |
| Blocked operations | 12 shipping updates |
| App correlation | Exception path failed to dispose/rollback transaction |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Prove that the sleeping session is **holding** the incompatible lock, not merely owning an unrelated transaction. Join the transaction ID to its session, then correlate lock rows with the same resource the waiter requests. If a session is idle but holds no conflicting lock, it is not the root of this incident.

The staging test starts a transaction, updates one shipping row, leaves the connection idle, then issues a second update or locking read from another session. The observer should see the sleep/wait relationship. After the owner rolls back, the waiter proceeds. Now introduce a catch/finally block and replay the exception: the session must return to the pool without an open transaction.

#### Decision matrix: test competing explanations

| Candidate | Evidence for | Evidence against | Next check |
|---|---|---|---|
| Abandoned pooled transaction | Sleeping SPID, transaction age, incompatible GRANT, exception trace | Owner says legitimate active unit of work | Confirm app request lifecycle and cleanup |
| Ordinary idle pooled connection | No open transactions and no blocking lock | Transaction and incompatible grant present | Stop treating it as blocker |
| Distributed/orphan transaction | Transaction metadata suggests distributed owner | Ordinary user transaction matched | Escalate to transaction coordinator owner |
| Long-running valid transaction | Active business process with documented SLA | Timeout/exception with no owner work | Agree on explicit completion policy |
| Metadata lock | `Sch-M`/`Sch-S` and DDL activity | Key lock wait only | Correlate with deployment |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

The application owner first attempts an explicit rollback from the component that owns the transaction. If that is impossible, incident command considers a targeted session termination only after checking uncommitted changes, log/rollback impact, effect on queue delivery and user-visible retried requests. The safe fallback may be to temporarily stop admitting new shipping updates until the transaction has been resolved. Record the evidence and plan for draining blocked work.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Shorten the transaction, guarantee disposal and rollback in every error/cancellation path, and avoid waiting for external acknowledgments while SQL locks are held. Test app pool reuse and cancellation at the framework level; SQL Server cannot repair a client that assumes a timeout always means rollback.

```sql
/* CHANGE PATTERN — review only, assumed schema.
SET XACT_ABORT ON;
BEGIN TRY
 BEGIN TRAN;
 UPDATE dbo.Shipping SET AddressText=@Address
 WHERE ShipmentID=@ShipmentID;
 IF @@ROWCOUNT <> 1 THROW 51001,'Shipment missing',1;
 COMMIT;
END TRY
BEGIN CATCH
 IF XACT_STATE()<>0 ROLLBACK;
 THROW;
END CATCH;
*/
```

The application must also dispose the transaction object on all exceptions and cancellation paths. When the caller owns a transaction, stored procedures should not silently commit the caller's transaction. Document that ownership boundary explicitly.

#### Production implementation / rollback approach

Deploy a unit-tested client cleanup change behind a release gate. Inject an exception after the SQL UPDATE and a client cancel during a remote call; verify `open_transaction_count` returns to the healthy state and that the target row never contains a partially committed update. Test pooling under concurrency, not only a single test connection.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Monitor sleeping sessions with old user transactions, count of blocked shipping operations, oldest lock-wait age, timeout errors and delivered shipping confirmations. A prospective alert might be an idle transaction older than the healthy transaction SLO **and** blocking another request, not every sleeping pooled connection.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** The last input buffer shows `SELECT 1`; does that prove `SELECT 1` opened the transaction? **Answer:** No. It is only the most recent input. The transaction may have begun much earlier in a different RPC; inspect transaction and application tracing.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** A sleeping session has an open transaction but no lock conflicts and business work is still active. Should it be killed? **Answer:** No. Establish impact and ownership. A suspicious counter is a reason to investigate, not permission to end business work.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable lab setup:**

```sql
/* LAB ONLY
CREATE TABLE dbo.LabShipping(ShipmentID int PRIMARY KEY, State varchar(20));
INSERT dbo.LabShipping VALUES(1,'Queued');
*/
```

**Session A:**
```sql
/* LAB ONLY
BEGIN TRAN;
UPDATE dbo.LabShipping SET State='Processing' WHERE ShipmentID=1;
SELECT @@SPID AS SessionA,@@TRANCOUNT AS Transactions;
-- Return to client idle without COMMIT; leave this window open.
-- After observation: ROLLBACK;
*/
```

**Session B:**
```sql
/* LAB ONLY — conflict with A. May block.
UPDATE dbo.LabShipping SET State='Complete' WHERE ShipmentID=1;
*/
```

**Observer C:** Capture Scripts 02, 04, 07, 08 and 10, then execute `ROLLBACK` in A, confirm B finished and Session A shows no open transaction. Explicitly delete the disposable tables or drop the lab database in its approved sandbox after all connections end.

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

“Sleeping” describes the session current request state, not whether the transaction holds the door shut. Train teams to distinguish connection lifetime from transaction lifetime. Good connection pooling does not excuse bad transaction ownership.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 034 — Lock Escalation Causes Sudden Blocking {#case-034}

**Observed symptom:** Large updates or reads suddenly acquire broad locks and stall unrelated transactions.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 02:10 the overnight retention job starts its ordinary cleanup of expired alerts. Five minutes later the warehouse API is stalled. The CPU dashboard is not impressive; the customer experience certainly is. “Our cleanup procedure has always updated lots of rows,” the maintenance owner says. “Why would that suddenly matter?”

The DBA sees sessions waiting on object-level locks. An update of an estimated 800,000 rows has been running in one large transaction. The original developer had used a broad `UPDATE` because it was “simpler than ten thousand smaller updates.” The change history shows the retention horizon was widened after a compliance request. A lock escalation is plausible: SQL Server may replace numerous lower-granularity locks with a coarser table lock to conserve resources, but escalation depends on thresholds and memory conditions—not a universal, guaranteed count in every workload.

“Could we disable lock escalation?” asks the release manager. “We could also remove the warehouse doors so trucks never have to wait,” the DBA says. “We should measure the cost of that decision first.” The team collects lock inventory, checks whether a TABLOCK hint was used, and looks for a prior `lock_escalation` Extended Event. The approved mitigation pauses the cleanup job, which is nonessential during customer traffic, and makes room for the order API to recover.

The lasting change is not a hidden trace flag. It is an indexed, restartable, short-batch cleanup with explicit checkpoints and log-growth monitoring. The DBA must test whether the smaller batches cause more overhead and whether all intended rows are eventually processed. An update that stops blocking but skips half the retention work isn't a fix.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

**Lock escalation** is a dynamic change from many fine-grained locks to a coarser granularity, often a table-level lock. SQL Server considers it under lock-count and memory pressure conditions; a table X lock is not proof of an escalation event. A `TABLOCK` hint, bulk operation or schema action may acquire a broad lock by a completely different mechanism. **Lock escalation is not lock partitioning**, and no DBA should promise a fixed row-count trigger independent of engine version and workload.

**Mental model:** A librarian initially reserves a few books for a researcher. Later the researcher reserves the entire reading room to manage a mountain of requests; everyone else must wait—even if they only want one book.

In SQL Server 2025 optimized locking can retain fewer long-lived row/page locks and make escalation less likely where enabled; it does not make every table-level lock impossible. On boxed SQL Server 2025 the setting is off by default and needs ADR. Validate the actual database state and supported MI policy.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Find the affected DML/batch, start time and blocked OLTP path. | Save UTC time, workload and business symptom before any change. |
| Capture | Inspect object-level granted locks, active requests, and captured escalation events if configured. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Separate true escalation from TABLOCK, Sch-M, and long intentional table scans. | A wait-type name alone does not prove cause. |
| Prove | Compare number of touched rows, transaction duration, index access and log demand. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Pause a nonessential cleanup job with owner approval; do not kill unknown work. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Avoid blanket LOCK_ESCALATION=DISABLE, trace flags or NOLOCK as a quick answer. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Which job touches how many rows per transaction? Is its WHERE clause selective? Does its plan scan? Did row count/retention window or SQL compatibility change? What is the impact of pausing retention?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Optimized locking changes acquisition and escalation patterns on supported SQL Server 2025/Azure databases. A TAB lock is not sufficient proof of the lock_escalation event; capture supported XE with approval.

**Handoff packet 1 — scope:** `034 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Look for broad granted and waiting object locks

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY; object locks can arise without escalation. */
SELECT TOP (60) request_session_id,resource_type,
       resource_associated_entity_id,request_mode,request_status
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID() AND resource_type IN ('OBJECT','HOBT')
ORDER BY request_session_id,request_status;
```

**How to read the result:** Compare the object lock to the actual blocked resource and maintenance job. Use XE if needing proof of the escalation event.


#### SQL Script 07 — Estimate index-level lock and leaf modification activity

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Aggregate counters since metadata reset.
   Replace table; NULL object_id means scan all indexes (avoid). */
DECLARE @obj int=OBJECT_ID(N'dbo.Alerts');
SELECT i.name, SUM(os.row_lock_count) AS row_locks_since_reset,
       SUM(os.page_lock_count) AS page_locks_since_reset,
       SUM(os.leaf_update_count) AS leaf_updates_since_reset
FROM sys.dm_db_index_operational_stats(DB_ID(),@obj,NULL,NULL) AS os
JOIN sys.indexes AS i ON i.object_id=os.object_id AND i.index_id=os.index_id
WHERE @obj IS NOT NULL GROUP BY i.name;
```

**How to read the result:** These are cumulative operation counts, not held-lock inventory or an event record. Capture two intervals before estimating a rate.


#### SQL Script 08 — Inspect current transaction footprint and long DML

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. A request age plus DML command is only context. */
SELECT TOP (30) r.session_id,r.command,r.total_elapsed_time,
       r.cpu_time,r.logical_reads,r.writes,r.wait_type,
       r.blocking_session_id
FROM sys.dm_exec_requests AS r
WHERE r.session_id<>@@SPID ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Tie a long batch to application job timing and granted locks. High writes do not by themselves prove escalation.


#### SQL Script 09 — Check if a lock-escalation XE session is already configured (server / MI)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. SQL Server/MI only; not Azure SQL DB.
   Requires applicable server XE metadata permissions. */
SELECT TOP (30) s.name AS session_name,e.name AS event_name
FROM sys.server_event_sessions AS s
JOIN sys.server_event_session_events AS e ON e.event_session_id=s.event_session_id
WHERE e.name LIKE N'%lock_escalation%';
```

**How to read the result:** No row means no configured XE session; it does not mean no escalation happened. A new session requires separate approval.


#### SQL Script 10 — Inspect index keys for the affected cleanup predicate

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Replace target object deliberately. */
DECLARE @obj int=OBJECT_ID(N'dbo.Alerts');
SELECT i.name,ic.key_ordinal,c.name AS column_name,
       ic.is_included_column
FROM sys.indexes AS i
JOIN sys.index_columns AS ic ON ic.object_id=i.object_id AND ic.index_id=i.index_id
JOIN sys.columns AS c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@obj
ORDER BY i.name,ic.key_ordinal;
```

**How to read the result:** Determine whether an index supports the expiration predicate. A new index has write, log and maintenance costs.


#### What the evidence would look like (fictional example only)

| Observation | ILLUSTRATIVE ONLY |
|---|---|
| Job | `RetentionCleanup`, one large UPDATE transaction |
| Intended rows | 800,000 |
| Lock symptom | Broad OBJECT lock, blocked OLTP writes |
| XE evidence in fictional scenario | `lock_escalation` event during same UTC interval |
| Temporary mitigation | Approved pause of maintenance job |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

First reject the easy false positives: deliberate `TABLOCK`, schema modification, a bulk-loading option, or broad lock acquired at the beginning. If XE recorded a matching `lock_escalation` event and the query holds the broad lock during the blocked period, the explanation becomes stronger. Next inspect the plan: a missing selective index can cause the UPDATE to touch many more rows than expected. In staging replay comparable volumes with smaller batches. Count all intended rows before and after; measure log writes, CPU, waits, transaction duration and worker throughput.

#### Decision matrix: test competing explanations

| Explanation | Distinguishing evidence | Next test |
|---|---|---|
| Genuine escalation | XE event and broad lock after many fine-grained locks | Batch-size comparison |
| Intentional TABLOCK | Statement/hint shows TABLOCK | Remove hint only in staged functional test |
| Schema change | `Sch-M` resource and deployment DDL | Correlate with change journal |
| Broad nonselective UPDATE | Plan scans many rows; weak predicate/index | Seekable predicate and filtered batch |
| Version-specific optimized locking | Database option affects lock shape | Version-gated staging replay |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

With maintenance-owner approval, pause new batches and allow the active transaction to complete or be cancelled through its owning job mechanism. Record any unprocessed retention backlog. Avoid terminating a very large update without calculating potential rollback, log growth, replication/AG impact and business correctness.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Prefer a **restartable keyset batch** over an unbounded transaction. This template uses an assumed `dbo.Alerts(AlertID,ExpiresAt,Status)` table and should be developed for your schema:

```sql
/* CHANGE PROPOSAL — COMMENTED; approve, test, and add checkpointing.
DECLARE @BatchSize int=500;
WHILE 1=1
BEGIN
  BEGIN TRAN;
  ;WITH c AS (
    SELECT TOP (@BatchSize) AlertID
    FROM dbo.Alerts
    WHERE ExpiresAt < SYSUTCDATETIME() AND Status='Active'
    ORDER BY AlertID
  )
  UPDATE a SET Status='Expired'
  FROM dbo.Alerts AS a JOIN c ON c.AlertID=a.AlertID;
  DECLARE @changed int=@@ROWCOUNT;
  COMMIT;
  IF @changed=0 BREAK;
  -- Use approved pacing; checkpoint high-water mark if necessary.
END
*/
```

The predicate and index should be evaluated together; a filtered index can help if it matches a stable, selective filter. Use a unique ordering key and test for concurrent inserts/updates that would change the worklist. Batch size is not a universal magic number: it changes log volume, lock hold time, throughput and restart complexity.

#### Production implementation / rollback approach

Start with a lower-priority maintenance window and feature-flagged batch implementation. Keep prior code ready but do not rerun both cleaners concurrently. Verify a deterministic backlog watermark, correct row-state transitions and latency of customer transactions. Abort the rollout if backlog stops converging or write throughput collapses.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Track lock-escalation events per run, rows updated per batch, max transaction duration, log MB/minute, OLTP p95 and retention completeness. Compare at equal row volumes. An event count of zero alone is not proof of success if the cleanup simply stopped running.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** An OBJECT X lock appears in sys.dm_tran_locks. Is escalation proven? **Answer:** No. The lock may be deliberately requested. Verify statement hints, object and event evidence.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** Batch size 500 eliminates blocking but the cleanup never catches up. Is this a success? **Answer:** No. Adjust scheduling, indexes and pacing so backlog convergence and OLTP stability both meet the SLO.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable lab only:** Create `dbo.LabAlerts(AlertID int PRIMARY KEY, ExpiresAt datetime2, Status varchar(12))` and insert up to 100,000 rows with a reviewed numbers generator. Run a long uncommitted UPDATE from A and an unrelated UPDATE from B while observer C captures locks. Then `ROLLBACK` A and rerun with batches. Escalation may **not** occur deterministically and should not be forced by unsafe global settings.

```sql
/* LAB ONLY — sample shape, populate in controlled staging.
CREATE TABLE dbo.LabAlerts(AlertID int PRIMARY KEY, Status varchar(12));
-- Load representative 100K rows only in isolated environment.
-- SESSION A: BEGIN TRAN; UPDATE dbo.LabAlerts SET Status='Old';
-- SESSION B: UPDATE dbo.LabAlerts SET Status='New' WHERE AlertID=1;
-- OBSERVER C: run Scripts 02, 05, 06.
-- SESSION A: ROLLBACK; then clean up lab objects after B exits.
*/
```

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Escalation can make SQL Server protect itself from excessive lock overhead while harming concurrency. Prove the event, then reduce transaction footprint. The fix is not to make the engine forget how to manage locks.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 035 — Readers Block Writers or Writers Block Readers {#case-035}

**Observed symptom:** A reporting SELECT queues behind updates, or a large read prevents writers from progressing.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 10:30, the call-center dashboard shows yesterday's shipping totals but today's customer updates are timing out. “It's a SELECT,” the analyst insists. “SELECT statements can't block transactions.” The DBA stops there: the word `SELECT` says nothing about which isolation level, lock hints, read duration or schema locks are involved.

In the fictional scenario, a report runs under locking READ COMMITTED and performs a nonselective read while another transaction updates the same order set. The report waits on a shared lock; meanwhile a third update request gets caught in the queue. The operations team proposes `WITH (NOLOCK)` on every reporting query. “That can show you an order that never existed in committed business state,” the DBA explains. “We can make a screen faster and the financial numbers less believable at the same time.”

The DBA captures lock modes, current database RCSI setting and whether the application requests SERIALIZABLE, REPEATABLE READ or `READCOMMITTEDLOCK`. Another developer asks if SQL Server 2025 optimized locking automatically fixes it. The DBA replies that read committed snapshot can change reader/writer relationships, but optimized locking and versioning do not remove schema locks or same-row writer conflicts.

The training investigation tests both locking and versioned read behavior in a disposable staging database. It also compares transaction scope and index selectivity. The chosen path must preserve the application's consistency guarantees; this is an isolation-design decision, not a one-line tuning trick.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

Traditional locking READ COMMITTED generally uses shared locks for reads and exclusive locks for writes, allowing conflicts. **RCSI** supplies a statement-level versioned view for ordinary READ COMMITTED reads, often reducing reader/writer blocking. Explicit **SNAPSHOT** supplies a transaction-level view. Stronger isolation and table hints can still retain locks. Writes still need conflict control. Schema stability (`Sch-S`) and modification (`Sch-M`) locks can block one another regardless of ordinary row-versioned reads.

**Mental model:** A paper ledger being edited can be unavailable to another clerk reading the same line. Versioning gives the reader a previous committed copy without asking the writer to stop, but it does not authorize two clerks to overwrite the same balance.

RCSI is a semantic change. A statement that formerly waited to see the latest committed value may now see the most recent committed value as of statement start. Compare integrity, lost-update prevention, uniqueness and cross-statement read consistency before turning it on.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Identify which reader and writer SPIDs are waiting on which lock mode. | Save UTC time, workload and business symptom before any change. |
| Capture | Record database RCSI/SNAPSHOT options, explicit hints and isolation levels. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Separate shared/exclusive row locks from Sch-M/Sch-S or latch waits. | A wait-type name alone does not prove cause. |
| Prove | Reproduce the app read in staging with locking READ COMMITTED versus RCSI. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Shorten approved report transaction or schedule it off peak; preserve correctness. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not apply NOLOCK to financial reporting or flip RCSI without validation. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Which reports and updates overlap, what are lock modes and transaction lengths, and do compliance reports require repeatable reads? Is RCSI already active for Azure SQL Database?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Azure SQL Database usually has RCSI enabled by default. LAQ with optimized locking requires RCSI; versioning does not remove writer/writer or schema-lock conflicts.

**Handoff packet 1 — scope:** `035 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Inspect isolation and versioning configuration

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY; options are database-specific. */
SELECT name,is_read_committed_snapshot_on,
       snapshot_isolation_state_desc,compatibility_level
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read the result:** If RCSI is on, look for explicit locking hints or stronger transaction isolation rather than assuming all reads are versioned.


#### SQL Script 07 — List active sessions and transaction isolation levels

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Isolation level numeric mapping: 1=RU,
   2=RC, 3=RR, 4=Serializable, 5=Snapshot. */
SELECT TOP (60) s.session_id,s.program_name,
       s.transaction_isolation_level,s.open_transaction_count,
       r.wait_type,r.blocking_session_id
FROM sys.dm_exec_sessions AS s
LEFT JOIN sys.dm_exec_requests AS r ON r.session_id=s.session_id
WHERE s.is_user_process=1 ORDER BY s.session_id;
```

**How to read the result:** Check whether the reader explicitly uses locking isolation even if the database defaults to RCSI.


#### SQL Script 08 — Summarize lock modes for current database

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. Group is not a blocking graph. */
SELECT request_mode,request_status,resource_type,
       COUNT_BIG(*) AS lock_requests
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID()
GROUP BY request_mode,request_status,resource_type
ORDER BY lock_requests DESC;
```

**How to read the result:** Look for incompatible shared/exclusive or schema requests on matching resources; raw counts are not incident duration.


#### SQL Script 09 — Measure traditional tempdb version-store usage

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. tempdb version store ONLY; ADR PVS is separate. */
SELECT database_id,reserved_page_count,
       reserved_space_kb/1024.0 AS reserved_mb
FROM sys.dm_tran_version_store_space_usage
WHERE database_id=DB_ID();
```

**How to read the result:** A zero figure does not prove versioning is off; ADR PVS may reside in user database. Use case 039 for full pressure analysis.


#### SQL Script 10 — Review plan-cache statement text for intentional locking hints

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Do NOT scan entire plan cache.
   Select a known plan handle/query ID in real investigation;
   this is a bounded discovery view and may reveal sensitive text. */
SELECT TOP (15) cp.objtype,cp.usecounts,
       LEFT(st.text,500) AS review_and_redact_sql_text
FROM sys.dm_exec_cached_plans AS cp
CROSS APPLY sys.dm_exec_sql_text(cp.plan_handle) AS st
WHERE st.text LIKE '%READCOMMITTEDLOCK%'
   OR st.text LIKE '%HOLDLOCK%'
ORDER BY cp.usecounts DESC;
```

**How to read the result:** Hints are candidates. Confirm the exact executed statement/parameters and code ownership before any rewrite.


#### What the evidence would look like (fictional example only)

| Reading | ILLUSTRATIVE ONLY |
|---|---|
| Report isolation | Locking READ COMMITTED, RCSI OFF in test database |
| Waits | `LCK_M_S` behind uncommitted order update |
| Writers | `LCK_M_X` queues on same order keys |
| Candidate test | RCSI + indexed report predicate, under same application workload |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Separate reader blocked by writer (shared lock requested) from writer blocked by reader (exclusive lock requested). Examine the exact lock resources, isolation level and transaction boundaries. A long report may also hold `Sch-S`; enabling RCSI does not help if schema modification is the true blocker. In staging, test data reconciliation for reports both before/after RCSI and at multiple query times. Test write conflicts and version-store storage. Do not conflate RCSI statement-consistent reads with a snapshot of an entire multi-statement report.

#### Decision matrix: test competing explanations

| Mechanism | Evidence | Next action |
|---|---|---|
| Writer blocks reader | Reader waits `LCK_M_S`, writer holds X | Shorten writer, evaluate versioning |
| Reader blocks writer | Writer waits X, reader holds S due to isolation/hint | Shorten reader, remove unnecessary locking only with business approval |
| Sch-M / Sch-S conflict | Schema locks, DDL activity | Coordinate schema change window |
| Versioned reader still waits | `READCOMMITTEDLOCK`, SERIALIZABLE or writer/writer | Inspect statement hints and isolation |
| Latch/I/O symptom | `PAGELATCH` or `PAGEIOLATCH` | Different troubleshooting branch |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

If the read is noncritical, defer its peak window or limit report concurrency while retaining its existing isolation and correctness. If the writer transaction is overlong, coordinate finishing its current business unit and route new requests to a bounded path. Any database-wide RCSI switch is a separately approved change, not an unreviewed incident toggle.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

The permanent options are complementary: index the reader to minimize its footprint, keep writers short, avoid unnecessary `UPDLOCK`/`HOLDLOCK`/`READCOMMITTEDLOCK`, and **evaluate** RCSI/SNAPSHOT with requirements from finance and inventory owners. Do not use `NOLOCK` to obtain speed by accepting dirty/duplicate/missing reads.

```sql
/* CHANGE PROPOSAL ONLY — may require connection draining and version capacity.
-- Validate in a disposable DB with matching workload and approval.
ALTER DATABASE [DisposableLabDB] SET READ_COMMITTED_SNAPSHOT ON;
-- Rollback plan is a separately approved ALTER DATABASE ... OFF,
-- not an automatic instant switch under customer traffic.
*/
```

Under RCSI, a long-lived explicit SNAPSHOT transaction can still retain versions. Train developers to use the correct isolation granularity for multi-statement reconciliation and lock-protected modifications where required. Include a correctness matrix for ledger sum, inventory availability and concurrent updates.

#### Production implementation / rollback approach

Replay under RCSI ON and OFF in isolated databases, testing high-traffic customers, deletes, range reads, schema deployment, and cross-statement reports. Verify that versions are retained within the planned capacity and that retry behavior does not cause lost writes. Rollout with database connection management and rollback approvals.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Compare reader p95/p99, writer success and wait distributions, version-store generation and cleanup, deadlocks/4090-series conflicts if relevant, and exact report totals. A dramatic read-latency improvement with changed invoice totals fails verification.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** Can an RCSI query still be blocked by a table schema change? **Answer:** Yes. Row versioning avoids many data read locks, but schema stability/modification locks remain relevant.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** A financial report reads two tables in two separate statements. Does RCSI guarantee both statements reflect one instant? **Answer:** No. RCSI is statement-level; evaluate SNAPSHOT or another consistency strategy with validation.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable lab only** — create a tiny `dbo.LabLedger(ID, Amount)` table. In Session A begin a transaction and update the row. In B issue a `SELECT` under locking READ COMMITTED; observer C captures shared-lock wait. End A with rollback. Repeat after an approved RCSI ON change in a fresh disposable database, and then demonstrate a conflicting UPDATE still waits.

```sql
/* LAB ONLY
CREATE TABLE dbo.LabLedger(ID int PRIMARY KEY,Amount int NOT NULL);
INSERT dbo.LabLedger VALUES(1,100);
-- SESSION A: BEGIN TRAN; UPDATE dbo.LabLedger SET Amount=101 WHERE ID=1;
-- SESSION B: SELECT Amount FROM dbo.LabLedger WHERE ID=1;
-- OBSERVER C: Scripts 02 and 08.
-- SESSION A: ROLLBACK; -- REQUIRED!
-- On a fresh disposable database test RCSI ON only after review.
*/
```

Do not enable/disable RCSI against a shared lab with active users. Record which version of the row each mode reads and confirm no inconsistent ledger results.

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Not every read needs to block, and not every read may tolerate being versioned. Isolation is a contractual guarantee with the business. The quickest fix that changes the contract without review is often the most expensive fix later.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 036 — Serializable Transactions Create a Hotspot {#case-036}

**Observed symptom:** Concurrent voucher or inventory operations queue on key-range locks surrounding a popular key.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 12:05 a promotional voucher launch begins. The application server adds workers, yet successful redemptions per second decline. “We need faster hardware,” says the campaign owner. The DBA notices a different pattern: transactions using SERIALIZABLE isolation appear in a lock queue around the same narrow voucher range. The CPU is not the problem; waiting for range ownership is.

The code checks whether a voucher was redeemed and, if not, inserts a redemption record. SERIALIZABLE was chosen to prevent two users from redeeming the same voucher. That is a valid concern. But the transaction also performs expensive eligibility checks and remote authorization before commit, so a key-range lock can stay held while unrelated attempts wait. The index on voucher ID is not ideal for the complete predicate, increasing the range being protected.

The developer proposes switching to READ COMMITTED “so nobody waits.” The DBA asks one question: “What stops two concurrent requests from both observing no redemption and inserting duplicates?” Silence. The solution must preserve the invariant, not merely improve benchmark throughput.

In the teaching case, the team tests an enforced unique key on `(VoucherID, CustomerID)`, a short atomic insert transaction, and idempotent retry behavior. They compare wait types and correctness under controlled concurrency. Sometimes SERIALIZABLE remains the right choice; other times a unique constraint and suitable atomic operation can safely remove the large range-lock window. The database is a concurrency-control system, not just a speed contest.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

SERIALIZABLE is the strongest standard transaction isolation: it prevents changes that would make rows appear/disappear from the results of a predicate within a transaction. In SQL Server, key-range locks can protect *gaps* in indexes as well as existing keys. A range lock is not necessarily an engine defect; it may enforce a precisely required invariant. The cost becomes severe when a hot key or broad, unindexed range is protected for too long.

**Mental model:** The ticket desk reserves not only an occupied seat but also a group of potential seats while finalizing a booking. The reservation prevents duplicates, but holding it through a long phone call means everyone else stands in line.

A UNIQUE constraint is an independent data-integrity guarantee. Unlike a SELECT-then-INSERT without proper serialization, it prevents duplicates even if callers race. A unique index plus appropriate error handling may simplify some workloads, but complex multi-row invariants can still require SERIALIZABLE or another carefully designed atomic strategy.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Capture hot voucher/range and affected insert/select transactions. | Save UTC time, workload and business symptom before any change. |
| Capture | Inspect isolation levels and RangeS-/RangeI- locks with transaction age. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Confirm whether a business uniqueness or cross-row rule requires serialization. | A wait-type name alone does not prove cause. |
| Prove | Stage race with and without targeted unique key, index, and short transaction. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Queue/limit voucher attempts per key under approval while preserving fairness. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not weaken isolation until tests prove zero duplicate or oversell outcomes. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Which voucher IDs are hottest? Does the app perform remote calls inside SERIALIZABLE? Which unique constraints exist, and can the business tolerate any duplicate redemption?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** RCSI defaults do not override explicit SERIALIZABLE. Optimized locking does not eliminate the rules necessary for serializable transactions, nor does it remove genuine conflicting writes.

**Handoff packet 1 — scope:** `036 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Find serializable sessions with open work

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. Isolation 4=SERIALIZABLE for session.
   A session setting is not proof its current query uses a range lock. */
SELECT TOP (40) s.session_id,s.program_name,
       s.transaction_isolation_level,s.open_transaction_count,
       r.wait_type,r.wait_time,r.blocking_session_id
FROM sys.dm_exec_sessions AS s
LEFT JOIN sys.dm_exec_requests AS r ON r.session_id=s.session_id
WHERE s.is_user_process=1 AND s.transaction_isolation_level=4;
```

**How to read the result:** Inspect transaction scope and hot keys with app logs. Do not infer lock resources from isolation level alone.


#### SQL Script 07 — Find current key-range lock requests

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Common mode names include RangeS-S,
   RangeS-U, RangeI-N and RangeX-X; match exact resource. */
SELECT TOP (80) request_session_id,resource_type,
       resource_associated_entity_id,resource_description,
       request_mode,request_status
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID() AND request_mode LIKE 'Range%'
ORDER BY request_session_id,request_status;
```

**How to read the result:** Range locks can protect gaps. Compare owner/waiter IDs and the index supporting the range.


#### SQL Script 08 — Inspect unique indexes for voucher protection

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. Replace application table name. */
DECLARE @obj int=OBJECT_ID(N'dbo.VoucherRedemptions');
SELECT i.name,i.is_unique,i.is_primary_key,
       ic.key_ordinal,c.name AS column_name
FROM sys.indexes AS i
JOIN sys.index_columns AS ic ON ic.object_id=i.object_id AND ic.index_id=i.index_id
JOIN sys.columns AS c ON c.object_id=i.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@obj AND ic.key_ordinal>0
ORDER BY i.name,ic.key_ordinal;
```

**How to read the result:** A uniqueness constraint on the actual business key may offer a simpler integrity enforcement path; do not substitute a nonunique index.


#### SQL Script 09 — Check current waits and transaction ages for range-lock holders

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY; historical diagnosis needs XE/app timeline. */
SELECT TOP (60) r.session_id,r.wait_type,r.wait_resource,
       r.blocking_session_id,r.total_elapsed_time,
       s.open_transaction_count
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE r.wait_type LIKE N'LCK_M%' OR s.transaction_isolation_level=4
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Correlate wait with a known voucher key, not just a busy transaction in another module.


#### SQL Script 10 — Review selective predicate-supporting indexes

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY; evaluate index ordering against query filter. */
DECLARE @obj int=OBJECT_ID(N'dbo.VoucherRedemptions');
SELECT i.name,ic.key_ordinal,c.name AS key_column,i.is_unique
FROM sys.indexes AS i
JOIN sys.index_columns AS ic ON i.object_id=ic.object_id AND i.index_id=ic.index_id
JOIN sys.columns AS c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@obj AND ic.key_ordinal>0
ORDER BY i.name,ic.key_ordinal;
```

**How to read the result:** A precise leading key can reduce the range scanned and protected, but actual locks also depend on the plan and transaction isolation.


#### What the evidence would look like (fictional example only)

| Observation | ILLUSTRATIVE ONLY |
|---|---|
| Hot voucher | `WELCOME26` |
| Isolation | SERIALIZABLE with 3-second external call inside transaction |
| Wait modes | `RangeS-U` / insertion conflicts on same hot range |
| Initial success | Fewer completed attempts despite 4× workers |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Prove the lock is a **key-range** resource associated with the voucher predicate. Check whether duplicates would be possible under a weaker isolation mode. Compare indexed exact-key lookup, unique constraint, and atomic INSERT with expected duplicate-key handling. Run 20–100 concurrent attempts in isolated staging and verify the count of successful redemptions; the invariant is more important than p95. If a unique constraint already exists, investigate whether the serializable read is redundant or whether it protects a broader cross-table business rule.

#### Decision matrix: test competing explanations

| Diagnosis | Evidence | Correct direction |
|---|---|---|
| Legitimate invariant protected by serializable | Gap locks align with uniqueness/existence check | Keep correctness; shorten transaction |
| Missing unique constraint | Two sessions can both pass a weak existence check | Add unique constraint after deduplication and staging proof |
| Broad predicate/index mismatch | Range covers far more keys than requested | Rework predicate/key order |
| Remote call inside transaction | Trace shows long wait after first lock | Move external work outside transaction |
| Different bottleneck | PAGEIOLATCH/PAGELATCH, not range locks | Follow relevant diagnosis |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

During the promotion, throttle attempts for the same voucher key or serialize them at a queue boundary, preserving request order and idempotent status checks. Do not remove the unique business check to boost throughput. Inform the campaign owner about temporary lower admission rates and the plan to drain queued requests.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

For a simple one-redemption-per-user rule, a unique key on `(VoucherID,CustomerID)` is often the cornerstone. Avoid a separate long SERIALIZABLE SELECT followed by a remote authorization; prefer an atomic write and an idempotency key. Duplicate-key exceptions must mean “already redeemed” for the correct business identifier, not a generic success for unrelated errors.

```sql
/* REVIEW-ONLY DDL — requires duplicate cleanup and migration plan.
CREATE UNIQUE INDEX UX_VoucherRedemptions_Voucher_Customer
 ON dbo.VoucherRedemptions(VoucherID,CustomerID);
*/
/* PROPOSED TRANSACTION PATTERN — also review external calls:
BEGIN TRY
  BEGIN TRAN;
  INSERT dbo.VoucherRedemptions(VoucherID,CustomerID,CreatedUTC)
  VALUES(@VoucherID,@CustomerID,SYSUTCDATETIME());
  COMMIT;
END TRY
BEGIN CATCH
  IF XACT_STATE()<>0 ROLLBACK;
  THROW; -- Client classifies duplicate key only where appropriate.
END CATCH;
*/
```

If the invariant spans customer limits, inventory totals or multiple voucher rows, the unique constraint alone is insufficient. Design the correct serialized or conditional atomic operation instead.

#### Production implementation / rollback approach

Pre-check duplicates, add the unique index only after migration and approval, deploy idempotency/retry application code, and run concurrency races with identical and different keys. Rollback must account for the new constraint and any already-accepted redemptions; never drop the constraint as an automatic response to a timeout.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Compare attempts/sec, successful redemptions, p95 wait, range-lock durations and duplicate/redemption invariant failures. Require exactly one successful redemption per `(VoucherID,CustomerID)` across failure and retry paths. Monitor hot keys separately from aggregate throughput.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** Does changing SERIALIZABLE to READ COMMITTED remove the correctness requirement? **Answer:** No. It removes a protection mechanism; uniqueness/race safety must still be enforced somewhere.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** Two sessions both see that no voucher row exists, then insert. What prevents two successes? **Answer:** A correctly scoped unique constraint or another proven atomic serialization mechanism—not a hopeful application `IF`.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Lab-only disposable setup and two sessions:**

```sql
/* LAB ONLY
CREATE TABLE dbo.LabVoucher(VoucherID int,CustomerID int,
   CONSTRAINT UX_LabVoucher UNIQUE(VoucherID,CustomerID));
-- SESSION A: SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
--            BEGIN TRAN;
--            SELECT * FROM dbo.LabVoucher WHERE VoucherID=1 AND CustomerID=7;
--            -- hold open briefly while B tries same predicate
-- SESSION B: BEGIN TRAN;
--            INSERT dbo.LabVoucher VALUES(1,7);
--            COMMIT;
-- OBSERVER C: Scripts 02, 07, 09.
-- SESSION A: ROLLBACK; reset isolation in A and confirm zero duplicates.
*/
```

A unique index ensures no duplicate successful insert. Depending on the exact query and isolation, B may wait or receive a duplicate-key error. Test with both sessions in opposite order and after forced cancellation. Never use this experiment on business voucher tables.

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Serializable is expensive because it protects a promise. Sometimes the promise can be enforced more efficiently with a unique constraint and an atomic operation, but proof comes from concurrency tests, not from a lower wait count.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 037 — Last-Page Insert Contention Slows High-Volume Inserts {#case-037}

**Observed symptom:** Concurrent inserts wait on PAGELATCH_EX even when physical storage latency is healthy.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 08:55 the telemetry service increases its ingestion workers from eight to thirty-two. Instead of gaining throughput, the insert rate stops growing, queue depth increases, and the average worker spends more time waiting. “Disk is fast,” says the storage team. “Maybe we need another faster SSD.” The DBA examines the wait type: `PAGELATCH_EX`, not `PAGEIOLATCH_EX`.

A large `dbo.EventLog` rowstore clustered index begins with an increasing identity key. New inserts target the right-hand edge of its B-tree; many concurrent threads compete for the same in-memory leaf page. The DB engine correctly serializes page modifications, but the queue can become a bottleneck. The DBA notices `PAGELATCH_EX` resource descriptions repeatedly point at pages associated with the same index. Index operational statistics show elevated page-latch wait counts and time, but these counters are cumulative and need a time-window delta before anyone can call them an incident rate.

“Can we switch to random GUIDs?” asks a developer. “Maybe,” replies the DBA, “but you'll trade right-edge pressure for other costs: larger keys, fragmentation, page splits, and more expensive joins. Let's test the supported smaller change first.” They plan an approved test of `OPTIMIZE_FOR_SEQUENTIAL_KEY` with insert concurrency and business throughput held comparable.

The fictional result is deliberately not guaranteed. The engine's flow control can change wait profiles, and smaller write batches or different clustered key design may still be required. The lesson is that a latch is a short in-memory synchronization primitive, not a transaction lock. Adding storage IOPS won't necessarily make the end of a B-tree less crowded.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

`PAGELATCH_EX` is contention over a page already in memory. `PAGEIOLATCH_EX` is associated with waiting on a page I/O operation; they lead to different diagnostics. A sequential leading index key repeatedly targets the rightmost index leaf page. High concurrency can create a **last-page insert** latch convoy even if disk metrics look healthy. SQL Server 2019+ exposes `OPTIMIZE_FOR_SEQUENTIAL_KEY` on supported rowstore indexes; enabling it may improve throughput through flow control, but there is no universal speedup guarantee.

**Mental model:** Imagine thirty cashiers all trying to write on the same final page of a paper ledger. Faster pens will not help much; one page can only be edited by one person at a time.

An identity key does not necessarily prove last-page contention; the exact index/page must be mapped. Other sequential indexes also contribute. `OPTIMIZE_FOR_SEQUENTIAL_KEY` is **not** the same feature as SQL Server 2025 optimized transaction locking.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Compare insert throughput and concurrency before/after the worker increase. | Save UTC time, workload and business symptom before any change. |
| Capture | Inspect PAGELATCH_EX waiters and resource descriptions, not just storage latency. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Map hot page to B-tree and index; inspect index operational wait deltas. | A wait-type name alone does not prove cause. |
| Prove | Compare low/high concurrency with one candidate index option in staging. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Temporarily rate-limit ingestion workers/queue per approved data-lag budget. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not confuse latch with lock, add CPUs blindly, or promise GUID randomization helps. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** What is the leading key of the clustered and nonclustered indexes, which index pages are hot, and how did throughput change when workers increased? Is the database on a service tier supporting the index option?

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** OPTIMIZE_FOR_SEQUENTIAL_KEY is available beginning SQL Server 2019 and in supported Azure SQL editions; feature availability and metadata columns must be version-gated. `PAGELATCH_EX` is not `PAGEIOLATCH_EX` and does not establish an I/O device failure.

**Handoff packet 1 — scope:** `037 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Find current PAGELATCH_EX waits

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. Resource description may contain db:file:page.
   Page mapping differs by engine; do not infer exact index from page number alone. */
SELECT TOP (50) session_id,wait_type,wait_duration_ms,
       blocking_session_id,resource_description
FROM sys.dm_os_waiting_tasks
WHERE wait_type IN ('PAGELATCH_EX','PAGELATCH_UP','PAGELATCH_SH')
ORDER BY wait_duration_ms DESC;
```

**How to read the result:** Repeated contention on a narrow set of pages during insert spikes supports the last-page hypothesis, but validate index mapping.


#### SQL Script 07 — Compare memory latch waits with I/O latch waits

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. These are cumulative wait counters.
   Take baseline and second sample; subtract counters; no CLEAR. */
SELECT wait_type,waiting_tasks_count,wait_time_ms,
       signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('PAGELATCH_EX','PAGELATCH_UP','PAGEIOLATCH_EX','PAGEIOLATCH_SH')
ORDER BY wait_time_ms DESC;
```

**How to read the result:** A growing PAGELATCH_EX delta plus high insert concurrency points toward in-memory synchronization; a PAGEIOLATCH pattern requires storage examination.


#### SQL Script 08 — Measure index-specific latch waits and inserts

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. Replace dbo.EventLog with actual table.
   Cumulative since corresponding metadata object loaded; two samples required. */
DECLARE @obj int=OBJECT_ID(N'dbo.EventLog');
SELECT i.name,os.index_id,
       SUM(os.leaf_insert_count) AS leaf_inserts,
       SUM(os.page_latch_wait_count) AS page_latch_waits,
       SUM(os.page_latch_wait_in_ms) AS page_latch_ms,
       SUM(os.page_io_latch_wait_count) AS io_latch_waits
FROM sys.dm_db_index_operational_stats(DB_ID(),@obj,NULL,NULL) AS os
JOIN sys.indexes AS i ON i.object_id=os.object_id AND i.index_id=os.index_id
WHERE @obj IS NOT NULL GROUP BY i.name,os.index_id;
```

**How to read the result:** Focus on the index with page-latch wait growth relative to inserts. Do not treat cumulative counts as the incident rate.


#### SQL Script 09 — Inspect leading index keys and index types

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. Sequential key must be LEADING key. */
DECLARE @obj int=OBJECT_ID(N'dbo.EventLog');
SELECT i.name,i.type_desc,ic.key_ordinal,c.name AS column_name,
       c.is_identity
FROM sys.indexes AS i
JOIN sys.index_columns AS ic ON ic.object_id=i.object_id AND ic.index_id=i.index_id
JOIN sys.columns AS c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@obj AND ic.key_ordinal>0
ORDER BY i.name,ic.key_ordinal;
```

**How to read the result:** An identity leading key is plausible, not conclusive. Correlate with hot page and insert counts.


#### SQL Script 10 — Version-gated sequential-key configuration inventory

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. sys.indexes column exists on supported versions. */
IF COL_LENGTH('sys.indexes','optimize_for_sequential_key') IS NOT NULL
  EXEC(N'SELECT name,type_desc,optimize_for_sequential_key
          FROM sys.indexes WHERE object_id=OBJECT_ID(N''dbo.EventLog'');');
ELSE
  SELECT N'Option metadata unavailable on this version' AS notice;
```

**How to read the result:** Treat unsupported metadata as a capability gate. Never run ALTER INDEX without controlled load test and rollback.


#### What the evidence would look like (fictional example only)

| Observed in fictional test | Value |
|---|---|
| Ingestion workers | 8 → 32 |
| Inserts/sec | 21,000 → 20,500 |
| Wait trend | PAGELATCH_EX rises |
| Hot resource | Repeated right-edge index page |
| Disk read latency | Healthy; not implicated |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Do not conclude “identity causes high CPU.” First show insert throughput stops scaling with workers, waiting tasks repeatedly reference the same B-tree page, and index-level `page_latch_wait_in_ms` increases during the incident window. Exclude tempdb allocation contention (`PFS`, `GAM`, `SGAM` pages) and IO latches by page and wait type. In staging compare 8, 16, 32, 64 writers with identical row sizes, logging, indexes and client batching. Change only one index option at a time. Watch for `BTREE_INSERT_FLOW_CONTROL` after enabling sequential key optimization; its presence can represent deliberate throttling and must be assessed against throughput.

#### Decision matrix: test competing explanations

| Symptom | Supports | Next safe move |
|---|---|---|
| PAGELATCH_EX on one target B-tree page | Last-page insert contention | Test sequential-key option |
| PAGELATCH on tempdb PFS/GAM | Allocation contention | tempdb-specific review |
| PAGEIOLATCH and slow file reads | Storage wait | File/IO diagnostics |
| High WRITELOG | Log flush bottleneck | Log/transaction batching |
| No scaling but waits not page latches | Application/client bottleneck | Trace connection and queue |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

An approved ingestion limit reduces the number of competing workers while a durable queue retains accepted events. Document maximal acceptable lag, backpressure, replay/idempotency and the decision owner. Never drop incoming events simply to make SQL CPU/waits look better.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Test `OPTIMIZE_FOR_SEQUENTIAL_KEY` on the **specific** affected index. Because the effect depends on high concurrency, a single-session benchmark is inadequate. Consider smaller transactions, application-side batching, or alternate key clustering only when a measured gain offsets page splits, read performance, fragmentation and write amplification.

```sql
/* CHANGE PROPOSAL — OFF BY DEFAULT, test only on supported engines.
ALTER INDEX PK_EventLog ON dbo.EventLog
  SET (OPTIMIZE_FOR_SEQUENTIAL_KEY = ON);
-- Approved rollback: ALTER INDEX PK_EventLog ON dbo.EventLog
--   SET (OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF);
*/
```

Do not confuse a latch option for a transaction isolation change. It improves scheduling of concurrent inserts into a sequential B-tree in supported cases; it does not prevent application deadlocks or fix an expensive per-row trigger.

#### Production implementation / rollback approach

Use a canary ingestion partition or staging replica with equivalent workers and events. Compare throughput versus concurrency, wait deltas per 1,000 inserts, p95 insert latency, log MB/sec and downstream query speed. Keep rollback SQL in change control and verify data counts before and after the switch.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Plot inserts/sec against writer count, plus page-latch wait ms/1,000 inserts and p95/p99 ingestion. Validate distinct event IDs and no gaps/duplicates in event processing; record any counter changes due to new flow-control waits.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** Is PAGELATCH_EX evidence the SSD is too slow? **Answer:** No. It is contention for an in-memory page latch; differentiate from PAGEIOLATCH before recommending storage.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** With sequential-key optimization ON, `BTREE_INSERT_FLOW_CONTROL` grows and inserts/sec rises 25%. Is the new wait automatically bad? **Answer:** No. Compare completed throughput, CPU, latency and fairness; a deliberate flow-control wait can accompany an overall improvement.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Approved disposable staging only:** Create an identity-clustered `dbo.LabEvents` with small payload, then use a workload runner to drive 8/16/32 concurrent inserts. Do not run high-concurrency generators on shared SQL instances. Observer samples Scripts 06–10 at fixed intervals. Retest the specific index with the sequential-key option ON and OFF where supported; always drop lab data after owner approval.

```sql
/* LAB ONLY
CREATE TABLE dbo.LabEvents(EventID bigint IDENTITY PRIMARY KEY CLUSTERED,
 EventUTC datetime2 NOT NULL DEFAULT SYSUTCDATETIME(), Payload char(100));
-- WORKERS: INSERT dbo.LabEvents(Payload) VALUES(REPLICATE('x',100));
-- OBSERVER: Scripts 06–10, plus recorded client throughput/p95.
-- SWITCH: ALTER INDEX PK_LabEvents ON dbo.LabEvents
--     SET (OPTIMIZE_FOR_SEQUENTIAL_KEY=ON); -- index name must be confirmed
-- REVERT: same ALTER ... OFF. Dispose lab database after testing.
*/
```

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Page latches are a scalability problem when throughput plateaus and queues grow. Prove the page and index, test the supported option at real concurrency, and judge the result by insert throughput and correctness—not merely whether a wait name disappeared.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 038 — Application Timeouts Leave Transactions Open {#case-038}

**Observed symptom:** A timed-out application command stops responding to the client but leaves the SQL transaction open and blockers behind.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 16:07 the checkout API begins returning HTTP 504 errors. The application team raises the SQL command timeout from 30 to 90 seconds, and for a few minutes the alarm looks quieter. Then unrelated order updates start blocking. “But the client timed out,” says the developer. “Surely SQL Server rolled everything back?” The DBA says, “Show me the transaction state.”

In the illustrative app, a caller begins an explicit SQL transaction, updates an order, then waits on a long remote service call. The client sends an attention to cancel the SQL request after its timeout, but the surrounding transaction remains open in the connection. Whether rollback occurs depends on provider behavior, `XACT_ABORT`, error handling and connection disposal. An attention does **not** universally guarantee the entire transaction was rolled back. A connection pool can make the remaining state difficult to associate with the original HTTP request.

The incident manager wants to terminate every sleeping connection with an open transaction. The DBA declines. They correlate the app timeout timestamp, server attention event (where an approved XE session exists), session transaction begin time, locks and waiting customers. A timeout does not prove a leaked transaction any more than a sleeping session does.

The owner confirms a faulty cancellation branch: the request stopped waiting, but the transaction object escaped without a guaranteed rollback. The repair must cover exception paths, cancellation, retry and pool reuse. Extending the client timeout merely stretches the time users stare at a spinner. This chapter shows how to verify the actual transaction lifecycle instead of relying on folklore.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

A SQL **command timeout** is generally enforced by the client library and may send an **attention** event to SQL Server. An attention can cancel a running statement without automatically rolling back a surrounding user transaction. `XACT_STATE()` inside that session reports whether a transaction is committable, uncommittable or absent; it cannot be queried for another SPID from outside that session. `SET XACT_ABORT ON` can change error/rollback behavior but provider-specific cancellation paths must be tested.

**Mental model:** Hanging up on a call does not guarantee the paperwork you started at the counter is cancelled. Someone must establish who owns the unfinished transaction and close it correctly.

HTTP request cancellation, SQL command timeout, connection close, retry and rollback are separate events. A `BEGIN TRAN` on a connection is not owned by the HTTP request unless the application enforces that ownership in its code.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Align HTTP 504/SQL timeout timestamps in UTC and find affected client/connection. | Save UTC time, workload and business symptom before any change. |
| Capture | Correlate attention event (if captured), session, transaction begin time and lock grants. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Determine whether the request ended but an open transaction remains. | A wait-type name alone does not prove cause. |
| Prove | Reproduce timeout with provider, XACT_ABORT and pool semantics in staging. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Coordinate owner-led transaction cleanup and rate-limit offending endpoint. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not extend timeouts as the only fix or assume attention guarantees rollback. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Record the SQL provider/runtime, command timeout, HTTP timeout, cancellation token, XACT_ABORT and TRY/CATCH behavior, connection pool size, and whether the app reuses the transaction-owning connection after cancellation.

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Server-scoped XE attention event/session permissions vary. For Azure SQL Database, use database-scoped XE and never assume server system_health access. Provider-specific cancellation is tested outside SQL.

**Handoff packet 1 — scope:** `038 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Identify old open transactions linked to inactive requests

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. Snapshot of suspicious sessions, not verdict. */
SELECT TOP (40) s.session_id,s.status,s.program_name,
       s.open_transaction_count,s.last_request_end_time,
       at.transaction_begin_time
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st ON st.session_id=s.session_id
JOIN sys.dm_tran_active_transactions AS at ON at.transaction_id=st.transaction_id
WHERE s.is_user_process=1
ORDER BY at.transaction_begin_time;
```

**How to read the result:** Correlate with real client timeout and trace IDs. A valid transaction may also be long-lived.


#### SQL Script 07 — Relate waiters to suspected timed-out sessions

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Show current blockers and their app names. */
SELECT TOP (40) r.session_id AS waiter,r.wait_type,r.wait_time,
       r.blocking_session_id AS blocker,s.status AS blocker_state,
       s.open_transaction_count,s.program_name
FROM sys.dm_exec_requests AS r
LEFT JOIN sys.dm_exec_sessions AS s ON s.session_id=r.blocking_session_id
WHERE r.blocking_session_id>0 ORDER BY r.wait_time DESC;
```

**How to read the result:** The timeout session must be shown to own the incompatible resource; this query alone is only a first map.


#### SQL Script 08 — Inventory active XE sessions for attention events (server / MI)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. SQL Server/MI; Azure DB uses database sessions.
   An existing session may capture attention events without a new change. */
SELECT s.name AS session_name,e.name AS event_name
FROM sys.server_event_sessions AS s
JOIN sys.server_event_session_events AS e ON e.event_session_id=s.event_session_id
WHERE e.name IN ('attention','error_reported','rpc_completed');
```

**How to read the result:** If no attention capture exists, request low-overhead instrumentation under approval; historical attention cannot be recovered from a new session.


#### SQL Script 09 — Check currently running applications by name and wait

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. Identify application cohorts, not an entire history. */
SELECT TOP (50) s.program_name,r.session_id,r.status,
       r.wait_type,r.blocking_session_id,r.total_elapsed_time
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1 ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Compare with HTTP correlation IDs. A client app name can be reused by many independent requests.


#### SQL Script 10 — Check database isolation and ADR configuration

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Versioning affects read behavior but does not
   close a leaked writer transaction. */
SELECT name,is_read_committed_snapshot_on,
       snapshot_isolation_state_desc
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read the result:** A versioned read can avoid some blocking while an abandoned write transaction still prevents conflicting writes.


#### What the evidence would look like (fictional example only)

| Item | ILLUSTRATIVE ONLY |
|---|---|
| API error | 504 at 16:07:31 UTC |
| SQL command timeout | 30 seconds |
| Trace | attention near 16:07:31 UTC |
| Owner session | Sleeping, one open transaction, conflicting X lock |
| Confirmed fictional defect | Missing rollback in app cancellation branch |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Align clocks: request start, SQL RPC start/attention, timeout, last SQL request end, transaction begin, blocking age. Do not invent an attention event if your XE was not configured. Reproduce the specific provider timeout in staging with and without a surrounding explicit transaction. Query `@@TRANCOUNT` and `XACT_STATE()` from the **owning connection** immediately after cancellation when possible. Test exception vs attention, connection close vs reuse, and `XACT_ABORT` modes. Validate that the same order update is not committed twice by a retry path.

#### Decision matrix: test competing explanations

| Explanation | Evidence | Next test |
|---|---|---|
| Timeout leaves transaction open | Attention + matching session, begin time and incompatible lock | Reproduce provider cancellation |
| Full transaction was rolled back | No open transaction/lock after attention | Inspect alternate blocker |
| Client retry storm | New concurrent calls after timeout | Rate-limit and idempotency test |
| Legitimate long transaction | App trace confirms active business unit | Review scope and SLA |
| Network failure | No matching SQL attention; socket errors | Network/provider telemetry |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

The owner of the transaction coordinates explicit cleanup. During the incident temporarily limit the leaky endpoint parallelism or pause a nonessential retry job, preserving a durable queue. Administrative session termination remains last resort after an uncommitted-business-effects and rollback-time assessment.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Treat the SQL transaction as a scoped resource that must be closed in **every** normal, exceptional and cancellation path. Application code must dispose the connection and transaction and should not retry a non-idempotent operation without a durable business operation ID. Keep SQL transactions short and avoid network calls between BEGIN and COMMIT.

```sql
/* CHANGE PATTERN — REVIEW ONLY; actual client provider controls timeout.
SET XACT_ABORT ON;
BEGIN TRY
    BEGIN TRAN;
    UPDATE dbo.Orders SET State=@State WHERE OrderID=@OrderID;
    IF @@ROWCOUNT<>1 THROW 52000,'Order unavailable',1;
    COMMIT;
END TRY
BEGIN CATCH
    IF XACT_STATE()<>0 ROLLBACK;
    THROW;
END CATCH;
*/
```

`XACT_ABORT ON` improves many error paths but is not a universal replacement for correct client-side transaction disposal. The transaction owner must own rollback as well as commit; nested stored procedures should not silently end caller-owned transactions. Bounded retries should re-check business status and preserve idempotency.

#### Production implementation / rollback approach

Add cancellation-injection integration tests for the exact SQL driver. Confirm behavior on client timeout, network disconnect, app crash, and connection reuse. Deploy behind a feature flag with rollback of client code and a live metric for aged transactions; include a dedicated post-deployment cleanup review of stuck sessions.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Track number of timeouts, aged open user transactions associated with timeouts, blocking age, duplicate orders, p95 checkout, connection-pool exhaustion and successful retries. A fix that only increases timeout from 30 to 90 seconds does not pass.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** An app timeout caused an attention event. Did SQL Server automatically roll back every open user transaction? **Answer:** Not universally. Check the specific transaction and provider path.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** The API retries the entire checkout after a 504 without a business idempotency key. What could happen? **Answer:** Duplicate order/payment effects. Design token-based reconciliation before enabling retries.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable three-session timeout lab:** Create a one-row `dbo.LabOrders` table. Session A starts explicit transaction and modifies row. A client integration test issues a command that is cancelled by a short provider timeout; observer C records any retained transaction while session B tries a conflicting update. Then force cleanup in the owning session and verify exact results. **Do not mimic a cancellation by manually KILLing a production session.**

```sql
/* LAB ONLY
CREATE TABLE dbo.LabOrders(ID int PRIMARY KEY,State varchar(15));
INSERT dbo.LabOrders VALUES(1,'New');
-- SESSION A: BEGIN TRAN; UPDATE dbo.LabOrders SET State='Pending' WHERE ID=1;
-- CLIENT TEST: trigger actual provider timeout; observe session behavior.
-- SESSION B: UPDATE dbo.LabOrders SET State='Done' WHERE ID=1;
-- OBSERVER C: Scripts 02–07.
-- SESSION A: IF @@TRANCOUNT>0 ROLLBACK;
-- Cleanup only after all sessions have stopped.
*/
```

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Increasing a timeout may hide a symptom while letting a transaction hold locks for longer. The DBA job is to correlate cancellation, transaction ownership and blocking—and get the application to close what it opens.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 039 — Snapshot Isolation Causes Version Store Pressure {#case-039}

**Observed symptom:** Long-running version-dependent transactions retain row versions and increase tempdb or persistent version store pressure.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 06:20 the storage alert starts at a strange place: available database space is shrinking even though the application is not inserting much new business data. The reporting team says it is only reading. The DBA notices the large report began shortly before the version-store growth. “How can a SELECT fill storage?” asks the report owner.

The answer involves time. Under SNAPSHOT isolation, an active transaction may need old versions of rows while other transactions continue updating them. SQL Server must retain the versions necessary to support those readers until they no longer need them; cleanup depends on more than the clock. In an ADR-enabled database, relevant versions can be stored in the **persistent version store** in the user database. On configurations using the traditional version store, versions can consume `tempdb`. One tempdb-only query does not tell the full story.

The fictional workload holds an explicit SNAPSHOT transaction open during a twenty-minute analytics export. Order processing keeps making updates, causing version records to accumulate. A new online index operation also occurs around that time, so the DBA cannot blame the report before checking the other version producers and the PVS cleaner state. “Should we shrink tempdb?” the operator asks. “Not before we know which store is growing and what is preventing cleanup,” replies the DBA.

The team gathers a timestamped trend of both version-store locations, identifies the oldest version-dependent transaction, and correlates it with the application. The proposed long-term change uses bounded, better-indexed reports with explicit transaction ownership. The report must still provide the same consistent business result after any change; sacrificing accuracy to save storage would be a particularly expensive kind of success.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

**Row versioning** stores older row images to support readers under RCSI/SNAPSHOT and other engine features. A long-lived snapshot can establish a low-water mark that prevents cleanup of some versions while writers keep generating them. The **traditional version store** uses tempdb, whereas databases with **accelerated database recovery (ADR)** use a **persistent version store (PVS)** in the database for relevant versions. SQL Server 2025 may also support ADR in tempdb with a separate PVS for tempdb modifications. These storage paths must be diagnosed separately.

**Mental model:** A newspaper archive keeps yesterday editions so an auditor can finish a point-in-time audit. As long as the auditor keeps the old edition open, the archive cannot simply shred every related old copy—even while new editions keep arriving.

Snapshot transaction age is not exactly the same as its row-version sequence age. A transaction gets an XSN when it first needs versioning; `sys.dm_tran_active_snapshot_database_transactions` includes version generators and readers. Do not equate every row with `is_snapshot=0` to an absence of version use. PVS cleaner lag, readable secondaries, online indexing and aborted transactions can affect cleanup.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Confirm which database/file is growing and distinguish tempdb from user database PVS. | Save UTC time, workload and business symptom before any change. |
| Capture | Capture database ADR/SNAPSHOT/RCSI settings and both version-store measures. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Identify oldest version-dependent transaction and version generators. | A wait-type name alone does not prove cause. |
| Prove | Correlate reader lifetime, writer update volume and PVS cleaner/online-index activity. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Coordinate completion of a known long report and capacity headroom; preserve report semantics. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Never shrink/restart blindly, clear tempdb or disable snapshot isolation during incident. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** What database uses ADR, what storage tier is near capacity, which snapshot transactions have long lifetime, and is the growth actually tempdb, PVS, an online index build, or transaction log? Record updates/sec and report size.

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** Azure SQL Database has ADR enabled; its PVS is not measured completely by tempdb version-store queries. Supported SQL Server 2025 tempdb ADR introduces a separate PVS for tempdb. Managed Instance tier/update policy and DMV permissions must be confirmed.

**Handoff packet 1 — scope:** `039 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Capture versioning options and ADR support

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. ADR column exists from SQL Server 2019 onward.
   Conditional dynamic SQL avoids compiling an unavailable column. */
SELECT name,is_read_committed_snapshot_on,
       snapshot_isolation_state_desc
FROM sys.databases WHERE database_id=DB_ID();
IF COL_LENGTH('sys.databases','is_accelerated_database_recovery_on') IS NOT NULL
 EXEC(N'SELECT name,is_accelerated_database_recovery_on
        FROM sys.databases WHERE database_id=DB_ID();');
```

**How to read the result:** Record the actual configuration. A database with ADR enabled needs PVS investigation, not tempdb-only extrapolation.


#### SQL Script 07 — Measure traditional tempdb version-store pages for the database

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY, aggregated. This is only the version store
   in tempdb, not ADR PVS in user databases. */
SELECT database_id,reserved_page_count,
       CAST(reserved_space_kb/1024.0 AS decimal(18,1)) AS tempdb_version_mb
FROM sys.dm_tran_version_store_space_usage
WHERE database_id=DB_ID();
```

**How to read the result:** A small or empty result does not exclude PVS pressure. Compare two snapshots and normalized rates.


#### SQL Script 08 — Measure ADR persistent version store (version-gated)

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. SQL Server 2019+ and supported Azure SQL.
   PVS size excludes some in-row versions; monitor file-space too. */
IF OBJECT_ID(N'sys.dm_tran_persistent_version_store_stats') IS NOT NULL
 EXEC(N'SELECT database_id,
          persistent_version_store_size_kb/1024.0 AS pvs_mb,
          online_index_version_store_size_kb/1024.0 AS index_version_mb,
          oldest_active_transaction_id,oldest_aborted_transaction_id
        FROM sys.dm_tran_persistent_version_store_stats
        WHERE database_id=DB_ID();');
ELSE SELECT N'PVS DMV unavailable on this version' AS notice;
```

**How to read the result:** If PVS grows, distinguish active-reader retention, aborted-transaction cleanup lag and online index rebuild versioning.


#### SQL Script 09 — Inspect long version-dependent transactions and XSNs

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY; includes readers and version generators.
   elapsed_time_seconds starts when an XSN is assigned, not necessarily BEGIN TRAN. */
SELECT TOP (40) session_id,transaction_id,transaction_sequence_num,
       is_snapshot,first_snapshot_sequence_num,
       elapsed_time_seconds,max_version_chain_traversed
FROM sys.dm_tran_active_snapshot_database_transactions
ORDER BY elapsed_time_seconds DESC;
```

**How to read the result:** Confirm the longest snapshot reader through app traces and session metadata. Some transactions generate versions without using SNAPSHOT reads.


#### SQL Script 10 — Inspect user database file allocation for ADR PVS capacity

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. File allocated sizes are NOT free-space figures;
   supplement with Azure Monitor/OS and platform file-space metrics. */
SELECT file_id,name,type_desc,
       CAST(size*8.0/1024 AS decimal(18,1)) AS allocated_mb,
       max_size,growth,is_percent_growth
FROM sys.database_files ORDER BY file_id;
```

**How to read the result:** Capacity decisions require free/used space, maximum tier size and growth, not allocated size alone. Compare with cloud telemetry.


#### What the evidence would look like (fictional example only)

| Measurement | ILLUSTRATIVE ONLY |
|---|---|
| Report | 20-minute explicit SNAPSHOT export |
| Concurrent writes | ~12,000 updates/minute |
| Store | ADR persistent version store in affected user DB |
| Correlation | Old reader plus growing versions; cleanup later catches up |
| Alternative inspected | Online index version-store contribution |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

Start by proving which storage path is growing, not by naming the report. Capture `sys.dm_tran_version_store_space_usage` for traditional tempdb versions and `sys.dm_tran_persistent_version_store_stats` when ADR is supported. Check an XSN/transaction age trend, writer update rate and PVS cleanup. If a reader starts at 06:02 and PVS growth starts at 06:20, a large update or online index rebuild might still be the stronger producer; correlate actual events. In staging finish or cancel the specific reader through its owner and observe whether cleanup catches up **asynchronously**, not instantly.

#### Decision matrix: test competing explanations

| Cause hypothesis | Positive signal | Different explanation / next test |
|---|---|---|
| Old snapshot pins versions | Long active snapshot + growing versions | Finish test reader and trend cleanup |
| ADR PVS cleaner backlog | PVS stays high after reader ends | Inspect aborted transactions and cleaner metrics |
| Online index operation | Online-index version-store metric rises | Correlate index operation window |
| tempdb unrelated growth | Temp objects/sorts grow; version counter flat | Task/file allocation analysis |
| Transaction log growth | Log used space grows; version stores flat | Log/recovery/replication investigation |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

Coordinate shortening or controlled cancellation of the **identified** report transaction, preserving its business output or marking an incomplete export invalid. On cloud tiers, increase storage headroom through approved scale/capacity action if necessary. Do not shrink the store or disable isolation as emergency shortcuts. Record when cleanup is expected to converge and whose dashboard tracks it.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

Design reports so they avoid unnecessarily long open SNAPSHOT transactions: stage consistent output in bounded, indexed passes where the business semantics allow it; explicitly complete transactions before slow network export; avoid leaving readers active through client think time. A point-in-time financial report may still require one SNAPSHOT transaction; then capacity planning and scheduled execution are part of the correct solution.

```sql
/* TRAINING DESIGN ONLY — snapshot requires database option enabled.
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRAN;
-- Compute a bounded consistent report result into an approved staging
-- representation inside this transaction; avoid external HTTP work.
SELECT OrderID, Amount FROM dbo.Orders
 WHERE OrderDate >= @StartUTC AND OrderDate < @EndUTC;
COMMIT;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Stream/export committed staged data outside the transaction.
*/
```

A SELECT of a large result is not cost-free. Test logical reads, snapshot correctness, version generation and reader duration. The decision to stage results itself may require secure storage, encryption and retention controls.

#### Production implementation / rollback approach

Replay with the same long report + update workload in an ADR-enabled staging DB and a non-ADR comparison where supported. Measure both stores, file utilization, committed update throughput and report reconciliation totals. Keep the prior report path behind a feature flag, but ensure no partially exported report is presented as complete.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Chart PVS MB, traditional tempdb version MB, oldest active XSN age, cleanup trend, writer throughput and available storage on one time axis. Confirm the report returns the same business totals and that storage growth stops/declines after the required retention window. Calibrate alerts to free-space headroom and growth rate (e.g., projected time-to-capacity), not fixed PVS GB alone.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** Traditional tempdb version-store MB is near zero but the user DB file keeps growing. Does that rule out versioning? **Answer:** No; ADR PVS may be in the user database. Check the relevant persistent-version-store metrics.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** The reader finishes, but PVS does not shrink instantly. Did the fix fail? **Answer:** Not necessarily. Cleanup is asynchronous; check long-lived versions, aborted transactions, cleaner progress and a suitable observation interval.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable DB lab only:** Enable ALLOW_SNAPSHOT_ISOLATION only in your isolated test database; populate `dbo.LabAccounts` and begin a SNAPSHOT transaction in A. After A performs its first versioned SELECT, keep it open. Run repeated UPDATEs in B while observer C samples Scripts 07–09 and file-space. Commit/rollback A, then observe **asynchronous** cleanup. Never perform this exercise on a production data/log volume.

```sql
/* LAB ONLY — approved disposable database
ALTER DATABASE [DisposableVersionLab] SET ALLOW_SNAPSHOT_ISOLATION ON;
CREATE TABLE dbo.LabAccounts(ID int PRIMARY KEY, Balance int NOT NULL);
INSERT dbo.LabAccounts VALUES(1,100);
-- A: SET TRANSACTION ISOLATION LEVEL SNAPSHOT; BEGIN TRAN;
-- A: SELECT Balance FROM dbo.LabAccounts WHERE ID=1; -- establish snapshot
-- B: UPDATE dbo.LabAccounts SET Balance=Balance+1 WHERE ID=1; -- repeated
-- C: sample Scripts 07,08,09 and storage metrics.
-- A: COMMIT; reset isolation in A. Clean database after all sessions end.
*/
```

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Versioning solves some read/write conflicts by keeping history. History has a storage cost, and long-running readers can keep it alive. Troubleshoot the store location and cleanup boundary rather than blaming every growing file on tempdb.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---


---

## Case 040 — Hot-Row Updates Still Serialize Under Optimized Locking {#case-040}

**Observed symptom:** The same inventory/counter row remains a write hotspot despite enabled optimized locking.  

> **Evidence disclaimer:** This is a fictional **training incident** with explicitly illustrative figures. No access to a reader's production SQL instance or incident data is implied. All schema names such as `dbo.Lab...` and application names are training constructs; all DDL/DML and isolation changes are disabled unless inside clearly labeled, nonproduction-only commented lab instructions.

### 1. The production call: a DBA story

At 18:02 a flash sale sends thousands of requests toward one remaining-stock row. The engineering team recently enabled SQL Server 2025 optimized locking in a staging build, and someone assumes lock waits must be a configuration bug. “We enabled the feature,” the developer says. “Why are two buyers still waiting for the same product?” The DBA smiles: “Because two buyers cannot both be the first person to decrement the same physical value without a rule deciding who goes first.”

Optimized locking uses transaction ID (TID) locking and, under suitable RCSI conditions, lock after qualification (LAQ). These mechanisms can reduce lock memory and avoid some unnecessary conflicting locks when different rows are modified. They cannot make two simultaneous operations on a single logical row independent. For the same stock row, conflicting writes still need serializable correctness of the update. The developer's expected throughput was based on tests where each worker updated a different product; the flash sale concentrated all workers on one key.

The DBA checks the exact database setting first because SQL Server 2025 on-premises has optimized locking off by default and requires ADR, whereas supported Azure SQL Database and modern Managed Instance update policies have different enabled states. They inspect `XACT`/TID lock shape where supported and correlate wait resources to the hot product. They also rule out a `PAGELATCH_EX` insert bottleneck—last-page latch contention is a different case.

The corrective proposal is a short, atomic conditional stock decrement with predictable outcome and bounded retries. The team also evaluates queued requests and, for some counter use cases, sharded increments. They refuse to shard a limited inventory balance without a rigorous reservation and reconciliation protocol. The objective is not to eliminate the lock that protects the last unit. It is to minimize how long the logical conflict lasts and maintain “never oversell” under peak load.

#### Incident timeline — **ILLUSTRATIVE ONLY**

| Relative moment | Illustrative scene | What to record in a real incident |
|---|---|---|
| T–30 min | Business transaction completion normal | Healthy p95/p99, throughput, retry rate and concurrency |
| T0 | Application alert appears | Exact UTC timestamp, alert signal and triggering app release/job |
| T+5 min | DBA captures bounded DMV samples | Request IDs, waits, transaction ownership and affected object |
| T+12 min | Owner confirms a plausible cause | Evidence **for and against** hypothesis; approval status |
| T+25 min | Controlled, reversible change in fictional example | Real change ID or `NOT COLLECTED`; no fabricated resolution |
| T+45 min | Monitoring period and business validation | Application success, waits, throughput and data correctness |


### 2. Fundamentals — what SQL Server is actually doing

**Optimized locking** in SQL Server 2025 and supported Azure offerings reduces lock footprint using TID locks. **Lock after qualification (LAQ)** works with RCSI for qualifying rows using committed versions when supported. This improves many workloads that modify different rows, but a competing UPDATE for the **same row** must still coordinate. `XACT` lock resources can become visible in diagnostics; older engines and unsupported MI policies have different lock shapes. `PAGELATCH_EX` is an in-memory page synchronization wait and is not the same as writer/writer lock conflict.

**Mental model:** A supermarket can improve shelf restocking so different aisles do not interfere. But two customers cannot both purchase the last unit of a single item without an atomic inventory decision.

An atomic conditional `UPDATE ... WHERE Quantity >= @n` plus the affected-row count can enforce the nonnegative inventory constraint for a single-row stock model. Handling delivery, payment, reservations and retry duplicates requires additional idempotent business design. Sharded counters improve additive telemetry, but sharding scarce inventory is not automatically safe.

### 3. One-page Emergency DBA Quick-Fix Card

| Step | Action | Interpretation / safety gate |
|---|---|---|
| Identify | Capture version/build, Azure MI policy, ADR/RCSI and `is_optimized_locking_on`. | Save UTC time, workload and business symptom before any change. |
| Capture | Map active `LCK_M_%`/`XACT` resources and hot key distribution. | Read-only, bounded DMV sample; view only permitted database/session context. |
| Classify | Prove writer/writer waits on same key; exclude page-latch and deadlock cycles. | A wait-type name alone does not prove cause. |
| Prove | Stage same-key versus different-key update workload with exact stock invariants. | Inspect incompatible locks/resources, owned transactions or a staging comparison. |
| Contain | Queue/rate-limit hot item writes within approved admission budget. | Named owner, explicit approval, reversible action and trigger to back out. |
| Never do | Do not disable optimized locking, add NOLOCK or weaken inventory correctness. | No blind KILL, NOLOCK, broad isolation change or restart. |

### 4. Stage 1 executed — Confirm & Scope

Ask the application and operations team for the **complete business operation**, not only a slow query. A visible blocked SPID can be the last domino rather than the first. Start with a comparable healthy period and document what changed.

**First-ten-minutes intake checklist**

- [ ] **Clock:** UTC start/end, first alert and last known healthy interval; do not compare local and UTC times without conversion.
- [ ] **Scope:** affected database, application, endpoint, business operation, tenant and geographic region; identify unaffected controls.
- [ ] **Severity:** user impact, p50/p95/p99, timeouts, deadlocks, retries, throughput and dollar/customer risk.
- [ ] **Environment:** SQL product/build/CU, VM or Azure service tier, compatibility level, isolation settings, ADR and optimized-locking availability.
- [ ] **Workload:** number of concurrent requests, active sessions, transaction age, job schedules, data volumes and parameter distribution.
- [ ] **Changes:** application release/ORM updates, statistics/index/DDL changes, patches, failover, connection-pool or retry policy changes.
- [ ] **Owner:** application engineer, DBA, infrastructure contact, incident commander, change approver and rollback owner.
- [ ] **Evidence quality:** capture real plans or sanitized telemetry with time window and permissions; label unavailable fields `NOT COLLECTED`.


**Questions unique to this case:** Which product/order key dominates updates? What is the per-key p95, whether negative stock/duplicate sales ever occurred, and whether LAQ is active? Identify connection pooling, retry and idempotency rules.

#### Platform capability and permissions gate

| Platform | Collection / configuration caveat |
|---|---|
| SQL Server on premises, hybrid, or Azure VM | Engine DMVs and instance-level Extended Events are available subject to product version, security policy and permissions. SQL Server 2022+ commonly uses `VIEW SERVER PERFORMANCE STATE` for relevant performance DMVs; verify the specific object. |
| Azure SQL Managed Instance | SQL Server-style DMVs exist but permissions, update policies and availability of optimized locking differ; confirm MI update policy, build and database settings. `system_health` is available where documented. |
| Azure SQL Database | Use database-scoped visibility and supported database-scoped Extended Events; do not assume all other databases or the server's `system_health` session are visible. RCSI and optimized-locking defaults can differ from boxed SQL Server. Some features require tier-specific permission. |

> **Feature gate:** `ALL` means the *performance scenario* applies across the platforms; it does **not** mean every query, switch or monitoring permission is identical. In particular, SQL Server 2025 optimized locking is off by default and requires ADR; supported Azure SQL Database and modern MI policies have different defaults. Test actual database configuration rather than relying on version names alone.


**Specific platform warning:** SQL Server 2025 optimized locking is OFF by default and requires ADR. Azure SQL Database has it enabled, and only supported MI update policies do; LAQ requires RCSI. Do not assume every XACT lock format exists on older versions.

**Handoff packet 1 — scope:** `040 / UTC start / affected service + tenant / incident vs baseline SLO / product+build+tier / isolation+ADR+optimized locking / exact statement or operation / owner / NOT COLLECTED fields`. This is an **authoring handoff**, not a claim that a live incident was observed.

### 5. Stage 2 executed — Collect Evidence

Before the custom investigation, capture these small, read-only snapshots. Run against the **affected database**; for catalog/instance monitoring verify permission. Query Store/XE history is useful if it already exists, but current DMVs do not reconstruct a time window retroactively.


#### SQL Script 01 — Identify the engine, database options and collection time

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 01 — READ ONLY; execute in the affected database.
   No assumptions about engine edition, database compatibility or Azure tier.
   All timestamps in the incident journal should be UTC. */
SELECT SYSUTCDATETIME() AS capture_utc, DB_NAME() AS database_name,
       CONVERT(nvarchar(100), SERVERPROPERTY('ProductVersion')) AS product_version,
       CONVERT(nvarchar(100), SERVERPROPERTY('Edition')) AS edition,
       CONVERT(int, SERVERPROPERTY('EngineEdition')) AS engine_edition;
SELECT d.name, d.compatibility_level, d.is_read_committed_snapshot_on,
       d.snapshot_isolation_state_desc
FROM sys.databases AS d WHERE d.database_id = DB_ID();
/* Version gate for SQL Server 2025 / supported Azure engines:
   On older engines do not reference unavailable columns in static SQL. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
    EXEC(N'SELECT name, is_optimized_locking_on,
                  is_accelerated_database_recovery_on
           FROM sys.databases WHERE database_id = DB_ID();');
```

**How to read the result:** A missing optimized-locking column is a version gate, not evidence the engine is broken. Record the configuration with the capture timestamp.


#### SQL Script 02 — See active requests, wait type and blocker identifiers

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 02 — READ ONLY. Requires suitable server-level performance
   visibility on boxed SQL Server/MI; Azure SQL Database returns only
   sessions visible inside its database and permissions vary by tier.
   Query is a SNAPSHOT, not a history of prior blockers. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       r.session_id, s.program_name, s.host_name, r.status,
       r.database_id, r.command, r.blocking_session_id,
       r.wait_type, r.wait_time AS current_wait_ms,
       r.total_elapsed_time AS elapsed_ms,
       r.cpu_time AS cpu_ms, r.wait_resource
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id = r.session_id
WHERE s.is_user_process = 1 AND r.session_id <> @@SPID
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Sort by elapsed time, but focus on the wait type and blocking resource; active requests do not include idle head blockers.


#### SQL Script 03 — Capture currently waiting tasks without assuming every wait is a lock

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 03 — READ ONLY, bounded sample; permission and visibility vary.
   Negative blocker IDs represent special conditions, not user sessions.
   PAGELATCH_* != PAGEIOLATCH_* != LCK_M_*; classify first. */
SELECT TOP (60) SYSUTCDATETIME() AS capture_utc,
       wt.session_id, wt.wait_type, wt.wait_duration_ms,
       wt.blocking_session_id, wt.resource_description
FROM sys.dm_os_waiting_tasks AS wt
WHERE wt.session_id > 50
ORDER BY wt.wait_duration_ms DESC;
```

**How to read the result:** Check whether waits are transaction locks, latches, I/O, or other sources. A negative blocking ID does not identify a user SPID.


#### SQL Script 04 — Find open transactions even when the owning request is sleeping

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 04 — READ ONLY; captures session transaction age.
   A session's latest SQL text does not prove what opened its transaction.
   Uncommitted transactions may be valid business work; investigate owner. */
SELECT TOP (40) SYSUTCDATETIME() AS capture_utc,
       s.session_id, s.status, s.program_name, s.host_name,
       s.open_transaction_count, at.transaction_id,
       at.transaction_begin_time, at.transaction_state,
       DATEDIFF(SECOND, at.transaction_begin_time, GETDATE()) AS age_seconds
FROM sys.dm_exec_sessions AS s
JOIN sys.dm_tran_session_transactions AS st
  ON st.session_id = s.session_id
JOIN sys.dm_tran_active_transactions AS at
  ON at.transaction_id = st.transaction_id
WHERE s.is_user_process = 1
ORDER BY at.transaction_begin_time ASC;
```

**How to read the result:** The transaction begin time gives age; ownership and impact still require matching session, locks and application trace.


#### SQL Script 05 — Inspect granted and waiting locks for an affected database

**Purpose and platform gate:** Current database; engine and DMV permissions must be confirmed.  
**Safety / permissions:** Read-only metadata/DMV snapshot. High-frequency polling can add overhead; capture sparingly.

```sql
/* SQL 05 — READ ONLY, bounded result. Do not treat a single row
   as an entire blocking graph. Match resource identity and owners.
   Lock rows can change while the snapshot is running. */
SELECT TOP (100) SYSUTCDATETIME() AS capture_utc,
       request_session_id AS session_id, resource_type,
       resource_associated_entity_id, resource_description,
       request_mode, request_status, request_owner_type
FROM sys.dm_tran_locks
WHERE resource_database_id = DB_ID()
ORDER BY request_session_id, resource_type, request_status;
```

**How to read the result:** A granted lock is not automatically harmful. Connect it to incompatible waiters and the same lock resource before declaring a blocker.


#### SQL Script 06 — Check optimized-locking / ADR state without invalid old-version columns

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 06 — READ ONLY. Version gate is required for sys.databases.
   Azure MI update policy and engine edition should also be recorded. */
IF COL_LENGTH('sys.databases','is_optimized_locking_on') IS NOT NULL
 EXEC(N'SELECT name,is_optimized_locking_on,
                is_accelerated_database_recovery_on,is_read_committed_snapshot_on
         FROM sys.databases WHERE database_id=DB_ID();');
ELSE SELECT N'Optimized-locking metadata unavailable' AS notice;
```

**How to read the result:** Feature availability and settings must be confirmed, not inferred from performance charts.


#### SQL Script 07 — Inspect hot writer requests and wait resources

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 07 — READ ONLY. Current requests do not reconstruct a history. */
SELECT TOP (50) r.session_id,r.wait_type,r.wait_resource,
       r.blocking_session_id,r.total_elapsed_time,r.cpu_time,
       s.program_name
FROM sys.dm_exec_requests AS r
JOIN sys.dm_exec_sessions AS s ON s.session_id=r.session_id
WHERE s.is_user_process=1 AND (r.wait_type LIKE N'LCK_M%' OR r.blocking_session_id>0)
ORDER BY r.total_elapsed_time DESC;
```

**How to read the result:** Check whether many updates use the same logical product key and lock resource; app traces provide the business key.


#### SQL Script 08 — Look for transaction-ID lock resources on supporting engines

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 08 — READ ONLY. XACT resource type may be absent on old builds.
   The absence of XACT rows is not proof the feature is disabled. */
SELECT TOP (60) request_session_id,resource_type,
       resource_description,request_mode,request_status
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID() AND resource_type IN ('XACT','KEY','RID')
ORDER BY request_session_id,request_status;
```

**How to read the result:** Compare the request mode and owner with the actual writer wait. TID locks change resource appearance, not business exclusivity.


#### SQL Script 09 — Compare waiting tasks for lock versus latch bottlenecks

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 09 — READ ONLY. PAGELATCH and LCK_M are distinct. */
SELECT TOP (50) session_id,wait_type,wait_duration_ms,
       blocking_session_id,resource_description
FROM sys.dm_os_waiting_tasks
WHERE wait_type LIKE N'LCK_M%' OR wait_type LIKE N'PAGELATCH%'
ORDER BY wait_duration_ms DESC;
```

**How to read the result:** Many writer locks associated with one hot row are a different problem from many page latches at the right edge of an index.


#### SQL Script 10 — Review index uniqueness and leading key for hot inventory row

**Purpose and platform gate:** Use in the affected database; product version and exact DMV support must be checked.  
**Safety / permissions:** Read-only; sensitive SQL text should be masked before sharing.

```sql
/* SQL 10 — READ ONLY. Replace dbo.Inventory with actual object. */
DECLARE @obj int=OBJECT_ID(N'dbo.Inventory');
SELECT i.name,i.is_unique,i.type_desc,ic.key_ordinal,
       c.name AS column_name
FROM sys.indexes AS i
JOIN sys.index_columns AS ic ON ic.object_id=i.object_id AND ic.index_id=i.index_id
JOIN sys.columns AS c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@obj AND ic.key_ordinal>0
ORDER BY i.name,ic.key_ordinal;
```

**How to read the result:** A unique seek on ProductID makes updates narrow. An index cannot make two updates to the same logical value independent.


#### What the evidence would look like (fictional example only)

| Item | ILLUSTRATIVE ONLY |
|---|---|
| Workload | 80% of inventory writes target one product |
| Database | Supported optimized locking enabled, ADR ON, RCSI ON |
| Waits | LCK_M/XACT-related writer contention |
| Different-key control | Higher throughput than same-key writes |
| Business invariant | Quantity never negative; fulfilled units never exceed stock |

**Handoff packet 2 — evidence:** Use the actual `capture_utc`, session/transaction IDs, blockers, lock/latch resource, query and plan IDs, sanitized app traces, waits from two time points, and **NOT COLLECTED** for every missing field. The fictional example above never substitutes for a real DMV result.

### 6. Stage 3 executed — Isolate the root cause

First verify the database truly uses optimized locking; do not assume SQL Server 2025 alone means ON. Then collect per-key throughput and waiting-resource data. Replay identical write volume against **one hot key** and **many distributed keys**. If the same-key test serializes but different-key test scales, the conflict is logical, not simply a failure to enable the feature. Compare `LCK_M_%`/XACT evidence with `PAGELATCH_%`; a page latch can coexist but requires a different treatment. Also check retry/deadlock rates, transaction length and network calls inside the update transaction.

#### Decision matrix: test competing explanations

| Observed condition | Interpretation | Next safe action |
|---|---|---|
| Same-key writes queue; distributed writes scale | Legitimate hot-row serialization | Short atomic update and queue/admission control |
| Many XACT locks when optimized locking ON | Expected alternate lock shape | Map owner and hot key; not a defect alone |
| PAGELATCH_EX at index right edge | Last-page insert latch | Case 037 diagnostics |
| SQL 2025 on-prem option OFF | Feature not activated; still require business-case test | Verify ADR and change approvals |
| Negative stock or lost increments | Correctness regression | Abort rollout and reconcile immediately |

**How to reject a hypothesis:** If the suspected resource does not coincide with the affected sessions, or the problem reproduces equally after removing the proposed bottleneck in representative staging, do not retain the diagnosis just because the wait name looked familiar. Capture the isolation mode, parameter values, app call sequence and data distribution while comparing alternatives.

**Handoff packet 3 — cause:** `observed predicate/transaction pattern; evidence for; evidence against; reproducer and result correctness; confidence (confirmed / probable / unconfirmed); next safe action`. With no live evidence supplied for this book, confidence remains **unconfirmed in production**.

### 7. Stage 4 executed — Contain the incident safely

With sales ownership, cap concurrent requests per hot product while preserving FIFO/idempotency and customer fairness. A durable queue can prevent a pile-up but may increase user-visible latency. Do not weaken isolation, disable constraints or reserve the same inventory twice to attain an attractive benchmark.

#### Mandatory incident-command change record

| Field | What the incident commander records |
|---|---|
| Scope | Specific endpoint, job, tenant, key or database affected; number of waiting users |
| Operator | Named application/DBA/infrastructure owner and second approver |
| Intended containment | Smallest reversible pause, queue/rate limit or transaction correction |
| Business side effects | Throughput reduction, late processing, retries, queued jobs, user-visible delays |
| Preconditions | Screenshot/snapshot, safe business state, no double processing, health check |
| Rollback trigger | Error rate rises, business invariant fails, p95 worsens, no benefit in agreed window |
| Post-action | Record UTC outcome, reason, evidence and owner for permanent repair |

**Stop condition:** Without a confirmed owner and an evidence-backed explanation, do not terminate an unfamiliar transaction, disable constraints, change database isolation globally, or restart SQL Server. A rollback itself can be expensive and must be planned.

### 8. Stage 5 executed — Make the lasting correction

For a simple single-row stock account, use an atomic **conditional UPDATE**, check row count and return the new quantity in one statement. This prevents oversell even under contention when all writers follow this rule; it does not eliminate the fact that write operations to that row must be coordinated.

```sql
/* CHANGE DESIGN — REVIEW ONLY; replace assumed dbo.Inventory schema.
DECLARE @ProductID int = 42, @Quantity int = 1;
DECLARE @new TABLE(ProductID int, Remaining int);
UPDATE dbo.Inventory
   SET Quantity = Quantity - @Quantity
   OUTPUT inserted.ProductID, inserted.Quantity
   INTO @new(ProductID,Remaining)
 WHERE ProductID=@ProductID AND Quantity>=@Quantity;
IF @@ROWCOUNT<>1
  THROW 52001,'Out of stock or product missing',1;
SELECT * FROM @new;
*/
```

Use a durable idempotency key per order so a client retry does not decrement stock twice. If performance still fails the SLA, evaluate reservations, inventory pools or escrow allocations with explicit cross-shard conservation and reconciliation rules. Sharded additive click counters are much easier to reason about than sharded scarce inventory.

#### Production implementation / rollback approach

Canary the atomic update with a representative hot-key distribution, different-key control, error injection and duplicate-request retries. Keep a tested rollback feature flag, but retain protection against oversell. Do not automatically change optimized-locking database options during customer peak.

**Handoff packet 5 — implementation:** `change ID; schema and version assumptions; staged baseline; optimized change; parameter/isolation matrix; correctness proof; write/read costs; rollback script/feature flag; change owner`. Neither a lower wait count nor an attractive execution plan replaces this record.

### 9. Stage 6 executed — Verify & Close

Compare hot-product p95/p99, completed write throughput, XACT/lock wait time, retries, 1205/optimistic update errors and quantity conservation. Assert `starting inventory = fulfilled + reserved + remaining` under the intended business model. Require zero negative stock and zero duplicate consumption by idempotency key.

#### Real incident verification worksheet (fill with measured data)

| Metric, consistent interval / load | Healthy baseline | Incident | After change | Owner / evidence |
|---|---|---|---|---|
| Application p50 / p95 / p99 (ms) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App APM |
| Business transactions per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App telemetry |
| SQL error / retry rate | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | App + SQL logs |
| Relevant lock/latch waits per minute | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | DMV/XE deltas |
| Longest affected request or transaction age | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | SQL + traces |
| CPU / storage / log or version overhead | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Platform monitoring |
| Correctness invariant and reconciliation | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | Business owner |

Do not call the case resolved because a single metric dropped. Repeat the comparison at equal concurrency, query mix and data distribution (and near the original peak). Record any tradeoff: higher CPU, version store, log, storage, contention, or retries. Use a rollback gate agreed with the change approver—for example, p95 > 1.5× healthy baseline for two comparable 5-minute windows, a rising error rate, or **any business correctness failure**. These are illustrative starting thresholds; calibrate them to the actual service-level objectives.


**Handoff packet 6 — closure:** `real pre/post telemetry, same load and sampling window, business data reconciliation, regression checks, alert owner, revisit date, confidence`. For this manuscript, the real measurements remain `NOT COLLECTED`.

### 10. Pause & Inspect — instructor discussion

**Question:** If optimized locking holds fewer row locks, can two transactions safely decrement the same final unit simultaneously? **Answer:** They still need an atomic coordination rule. Fewer retained locks does not eliminate logical conflicts.

### 11. Micro-Challenge — make the DBA decide

**Exercise:** Four workers decrement Quantity=2 and three report success. What failed? **Answer:** The stock invariant or idempotency semantics. Stop rollout and find the unprotected read-modify-write path; performance improvement is irrelevant until corrected.

### 12. Hands-on DBA lab — **DISPOSABLE NONPRODUCTION DATABASE ONLY**

**Safety contract:** Run the following in a local disposable instance or approved isolated test database, never production or a shared environment. All setup and workload SQL is deliberately placed inside comments. Copy only after creating a disposable database, reviewing permissions and setting an end time. If a client is interrupted, issue ROLLBACK from the **owning session**; disconnecting or killing a session is not a substitute for a planned cleanup. Repeat with multiple connections only if your lab supports it.

**Disposable multiconnection lab:** Create inventory with row 42 (Qty 100), then coordinate concurrent workers to call an atomic conditional UPDATE. Compare same-row against unique different-row IDs at the same concurrency. Check sum of successful decrements and final Qty. Record database option state; only in an approved SQL Server 2025 staging environment evaluate option ON/OFF with ADR prerequisite and appropriate no-other-connections constraint. All configuration SQL remains disabled.

```sql
/* LAB ONLY
CREATE TABLE dbo.LabInventory(ProductID int PRIMARY KEY,Quantity int NOT NULL);
INSERT dbo.LabInventory VALUES(42,100);
-- WORKER: UPDATE dbo.LabInventory SET Quantity=Quantity-1
--         WHERE ProductID=42 AND Quantity>=1;
-- OBSERVER: Scripts 06–10 and client throughput/p95.
-- VALIDATE: final Quantity = 100 - successful decrements; never <0.
-- Optional feature test in disposable SQL Server 2025 DB only:
-- ALTER DATABASE [DisposableLockLab] SET OPTIMIZED_LOCKING = ON;
-- Revert only under approved schema/configuration change plan.
*/
```

#### Lab worksheet

| Evidence | Capture / expected exercise |
|---|---|
| Session A connection and transaction | `@@SPID`, `@@TRANCOUNT`, UTC start, resource touched |
| Session B request and wait | Actual wait / blocker / duration; record `NOT OBSERVED` if concurrency not reproduced |
| Observer evidence | Bounded snapshots from Scripts 02–05 and the unique scripts above |
| Cleanup | Owning session `ROLLBACK`, zero expected open lab transactions, no data leakage |
| Correctness | Count, sums, unique constraints or transaction invariants exactly as specified |
| Performance | At least two comparable runs; do not promise a specific percentage improvement |

### 13. Senior DBA Field Notes & Final Takeaway

Optimized locking is a concurrency improvement, not permission to violate conservation of money or inventory. When every worker wants the same row, the application needs a bounded atomic decision; the database must still protect the last unit.

#### Three field mistakes worth avoiding

1. **Treating a symptom like a verdict.** A wait name or operator is a clue; pair it with the resource owner, workload context, timeline, and a counterexample.
2. **Applying a global switch during a narrow incident.** First use a reversible application/batch or query-scoped mitigation with an accountable owner.
3. **Celebrating before checking the ledger.** A faster system that lost an order, oversold a product, or changed isolation guarantees has not been fixed.

#### Incident closure checklist

- [ ] The affected application owner approved customer/business-state reconciliation.
- [ ] Captured snapshots, Query Store/XE evidence (where supported) and incident UTC timeline are preserved under retention policy.
- [ ] Root-cause claim has direct evidence or is explicitly marked **unconfirmed**.
- [ ] Change/rollback IDs, operator, approvals, expected side effects and monitoring window are documented.
- [ ] Test coverage includes peak concurrency, read/write throughput and timeout/retry behavior.
- [ ] Monitoring owner and calibrated thresholds are recorded; any remaining risk is assigned.
- [ ] Production-changing lab examples were **not** executed on a live system.

**Final instructor reminder:** Do not ask the engine to solve an application transaction-design problem by disabling safeguards. Follow the evidence from symptom to resource to owner to safe action—and verify business correctness afterwards.


---

*Chapter written for professional training. It is not a record of a live production diagnosis, and its scripts require platform/permission review and controlled testing before use.*


---