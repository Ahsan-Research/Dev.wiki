 Part III — Execution Plans, Statistics and Index Design {#part-03}

*Work from plan evidence through cardinality estimates and index design.*

## Case 021 — A Query Scans Millions of Rows Instead of Seeking {#case-021}


> **The emergency DBA question:** Does the optimizer need to scan, or have we made efficient access impossible?

**Observed symptom:** An OLTP search returns fewer than 100 orders while the plan reads millions of rows.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

It's 10:12 AM, and the order-support team calls: “Searching for one customer's orders now takes eight seconds. We only return 30 records. Why does the database read so much?”
The DBA opens the actual execution plan and sees a Clustered Index Scan over a large Orders table. The natural reaction is to demand an Index Seek. But a senior DBA knows that a scan can sometimes be the cheapest plan; forcing a seek blindly might replace a single efficient scan with thousands of random key lookups.
Today, we'll distinguish a necessary scan from one that wastes work, and we'll prove whether any change improves the *whole* workload.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Orders table | 24 million rows |
| Rows returned | 30 |
| Logical reads (suspected query) | 162,000 pages |
| Application p95 | 8.1 seconds |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

**SARGability** means expressing a predicate so the optimizer can navigate an index's key range. **Actual Rows Read** represents rows processed by an access operator, while **Actual Rows** represents rows flowing out. A large gap can reveal a residual filter, but do not confuse the gap with an entire-plan cost measurement.

A scan may be rational when many rows match, a covering ordered index is absent, or a seek would trigger expensive lookups. First compare selective and broad search values, not merely operator icons.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Log the exact statement, parameter types, table size, customer ID, returned row count, app p95 and Query Store ID. Ask when the scan became expensive: data growth, deployment, index drop, statistics change, or new customer mix? Capture an actual plan in staging for a **rare** customer and a **very active** customer.

**First question to the developer:** “Can you show me the exact RPC, with parameter declarations, that the application sent?”

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Rank cached SQL by reads, then use the exact query ID in Query Store and inspect existing index key order. In the actual plan, record Actual Rows Read, Actual Rows, the residual `Predicate`, the `Seek Predicate` if present, and whether a scan is doing partition elimination. Read the index inventory **before** proposing a new index.

**Illustrative result:** 24 million rows available, an ordered clustered scan, 2.4 million rows read and 30 rows returned. That imbalance deserves investigation; it does not prove which proposed index will win.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Find expensive cached statements without scanning all plan XML

```sql
/* Read-only. This is cumulative information since each plan entered cache,
   not a true historical window; plan eviction/restarts reset it.
   Restrict to the affected database with text as needed. */
SELECT TOP (15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
           NULLIF(qs.execution_count,0) AS decimal(18,1)) AS ReadPagesPerExec,
       qs.last_execution_time,
       LEFT(SUBSTRING(t.text,
            (qs.statement_start_offset/2)+1,
            ((CASE WHEN qs.statement_end_offset=-1
                    THEN DATALENGTH(t.text)
                   ELSE qs.statement_end_offset END
              - qs.statement_start_offset)/2)+1),1000) AS StatementSample
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_logical_reads DESC;
```

#### SQL Script 03 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 04 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 05 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

In an approved staging copy, compare a rare CustomerID, a high-volume CustomerID, and the current query shape. If the filter wraps the key in a function or uses an incompatible type, correct that first. Compare a plan with a selective seek, a plan with a seek-plus-lookup, and a scan. Judge CPU, logical reads, elapsed time, and returned rows.

**Evidence for an avoidable scan:** very selective predicate, mismatch between filter and leading index keys, or a residual expression; the rewritten test returns identical rows with lower reads. **Evidence against:** broad predicates and lookup costs make the scan faster.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — Controlled A/B: predicate rewrite against staged Orders data

```sql
/* STAGING ONLY. Assumed dbo.Orders(OrderID bigint, CustomerID int,
   OrderDate datetime2, TotalAmount decimal). Use same typed parameter. */
DECLARE @CustomerId int=101;
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
-- Original example: expression may impair index access.
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE CONVERT(varchar(20),CustomerID)=CONVERT(varchar(20),@CustomerId);
-- Candidate: direct type-aligned equality; validate exact result equivalence.
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE CustomerID=@CustomerId;
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

If the offender is a nonessential report at peak load, obtain approval to move it off the peak window or constrain an explicitly optional filter. Preserve the user's requested results; don't silently narrow business data. A Query Store plan may be forced only if a genuinely known-good alternative is tested against both rare and common values. Plan forcing is a change, not a read-only diagnosis.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Prefer a SARGable, correctly typed predicate. If measurement shows a missing access path, test a composite index whose leading keys match equality filters and whose remaining keys support ordering; add only necessary INCLUDE columns. A different index may be justified for broad analytical queries. Validate storage, write logging, INSERT/UPDATE latency, and overlapping indexes. Do not force `FORCESEEK` as a general cure.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Candidate selective index — disabled until staging confirms benefit

```sql
/* CHANGE EXAMPLE ONLY. Check existing indexes and approve maintenance window.
CREATE INDEX IX_Orders_Customer_Date
ON dbo.Orders(CustomerID,OrderDate DESC)
INCLUDE (TotalAmount);
-- Rollback ONLY after review:
-- DROP INDEX IX_Orders_Customer_Date ON dbo.Orders;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Compare weighted Query Store CPU/reads per execution and application p95 at equivalent load. Validate same row values, counts, duplicate multiplicities and sort order; measure selective and broad parameter cases. A final plan may legitimately scan for a broad query. Assign next-week monitoring and an index rollback trigger if writes regress.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Shared read-only metadata and Query Store views are generally available across the target SQL families with database-/instance-scoped visibility. On Azure SQL Database do not assume instance-global data; use the affected database and Azure metrics for resource pressure.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** An OLTP search returns fewer than 100 orders while the plan reads millions of rows.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- A scan is not automatically wrong.
- Do not trust missing-index DMV suggestions without complete workload analysis.
- Do not mistake scan-row counts for returned-row counts.

### 11. Hands-on lab for the reader

Seed an uneven `Orders` sample in staging, test CustomerID with 3 versus 500,000 matching orders, compare plan choices, and then add one candidate index. Record baseline writes before and after.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM
---



When **a query scans millions of rows instead of seeking**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 022 — Key Lookups Dominate an Execution Plan {#case-022}


> **The emergency DBA question:** Is a promising seek secretly causing thousands of extra row fetches?

**Observed symptom:** An Index Seek is followed by thousands of Key Lookup executions.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

A developer proudly tells the DBA: “We fixed the plan. It says Index Seek now.” The application, unfortunately, still takes seven seconds to open the customer-order screen.
Zoom into the plan: a Nested Loops operator invokes a Key Lookup 85,000 times. SQL Server found matching keys quickly but keeps revisiting the clustered index for columns missing from the nonclustered index. The seek was only half the journey.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Rows returned | 85,000 |
| Key Lookup executions | 85,000 |
| Logical reads | 190,000 pages |
| Endpoint p95 | 7.0 seconds |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

A **nonclustered index** can provide the search path without containing all projected columns. A **Key Lookup** fetches missing data from the clustered index; a heap uses **RID Lookup** instead. A few lookups are often cheaper than creating or scanning a wider index. Thousands of lookups can dominate CPU, reads and storage latency.

The goal is not to eliminate every lookup. The goal is to reduce repeated work **where the read benefit exceeds index width and write costs**.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Collect the statement, SELECT list, filter values, actual output row count, app p95, number of users, existing indexes and any new SELECT columns. Confirm whether the table has a clustered index before searching specifically for Key Lookup. Record last known healthy workload and code release.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Use the plan cache or Query Store to locate the query, obtain a *controlled actual execution plan*, and inspect the Nested Loops → Key Lookup subtree. Check actual executions, output columns supplied by the lookup, row estimates, and spill/parallelism context. Inventory existing INCLUDE columns before creating another index.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Find expensive cached statements without scanning all plan XML

```sql
/* Read-only. This is cumulative information since each plan entered cache,
   not a true historical window; plan eviction/restarts reset it.
   Restrict to the affected database with text as needed. */
SELECT TOP (15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
           NULLIF(qs.execution_count,0) AS decimal(18,1)) AS ReadPagesPerExec,
       qs.last_execution_time,
       LEFT(SUBSTRING(t.text,
            (qs.statement_start_offset/2)+1,
            ((CASE WHEN qs.statement_end_offset=-1
                    THEN DATALENGTH(t.text)
                   ELSE qs.statement_end_offset END
              - qs.statement_start_offset)/2)+1),1000) AS StatementSample
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_logical_reads DESC;
```

#### SQL Script 03 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 04 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 05 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 06 — Index access observations since last counter reset

```sql
/* Read-only; usage counters reset after restart, failover, detach or
   platform-specific reset. Low usage is NOT proof an index is removable. */
SELECT i.name, i.index_id,
       us.user_seeks,us.user_scans,us.user_lookups,
       us.user_updates
FROM sys.indexes AS i
LEFT JOIN sys.dm_db_index_usage_stats AS us
 ON us.database_id=DB_ID() AND us.object_id=i.object_id
 AND us.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
ORDER BY i.index_id;
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Test a narrow customer and a high-volume customer. Count lookup executions and compare logical reads, CPU and duration. Determine whether a missing output column triggered the lookup or whether bad estimates caused the optimizer to use the wrong plan for large parameters.

**Counterexample:** Five lookups and 12 logical reads are often perfectly fine. Replacing them with a wide covering index can make every insert and update more expensive.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 07 — STAGING: reproduce the lookup-heavy query with reads and timing

```sql
/* Assumed Orders table; run on representative staging data only. */
DECLARE @CustomerId int=101;
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT OrderID,OrderDate,OrderStatus,TotalAmount
FROM dbo.Orders WHERE CustomerID=@CustomerId
ORDER BY OrderDate DESC,OrderID DESC;
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
/* With actual execution plan enabled, note Key Lookup actual executions
   and each looked-up column; this SQL output does not give lookup counts. */
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

Where approved, temporarily limit an optional high-volume report or remove unnecessary projected columns in the application. A short-lived known-good plan is possible only after reproducing the affected parameter classes and preparing an unforce path. Never force a plan from a tiny customer onto a large customer without testing.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

First reduce the SELECT projection to what the endpoint really needs. If the query still performs expensive repeat lookups, benchmark the smallest covering nonclustered index; put filter/sort columns in the key and use INCLUDE for payload columns only. Check index overlap and storage before deployment. If the issue is wrong row estimates, address statistics or parameter sensitivity instead.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 08 — Candidate covering index and exact reversal (disabled)

```sql
/* Example assumes keys: CustomerID, OrderDate, OrderID.
   Do not create blindly: validate existing indexes, sort keys and table size.
CREATE INDEX IX_Orders_CustomerDate_Cover
ON dbo.Orders(CustomerID,OrderDate DESC,OrderID DESC)
INCLUDE (OrderStatus,TotalAmount);
-- Rollback (separate approved change):
-- DROP INDEX IX_Orders_CustomerDate_Cover ON dbo.Orders;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Capture before/after key lookup execution count, logical reads, p95, CPU, row correctness, and INSERT/UPDATE/DELETE overhead. A solution that improves the 85,000-row customer but harms write throughput or narrow customers may need further refinement.

#### SQL Script 09 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Use a current database for Query Store and object metadata on Azure SQL Database. Instance-level usage assumptions do not apply there. Exact index DDL and online/resumable capabilities vary by edition/platform.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** An Index Seek is followed by thousands of Key Lookup executions.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- Key Lookups only exist on clustered tables; heaps use RID Lookups.
- A seek with thousands of lookups may lose to an appropriate scan.
- Adding INCLUDE columns increases index maintenance and storage.

### 11. Hands-on lab for the reader

Create a narrow nonclustered index in staging, run one customer with 5 orders and another with 100,000. Capture actual lookup counts and test a covering variant plus write overhead.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **key lookups dominate an execution plan**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 023 — Implicit Conversion Prevents Index Usage {#case-023}


> **The emergency DBA question:** Which side of the comparison is converted—and does that actually damage the access path?

**Observed symptom:** A customer-code lookup becomes a scan after the application driver changes parameter types.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

At 1:40 PM, the customer service team reports that customer-code searches have become painfully slow after a driver upgrade. The SQL text looks identical. The table has a perfectly good index on `CustomerCode`.
The DBA inspects the application's RPC and finds it sends `nvarchar(4000)` for a column defined as `varchar(25)`. SQL Server has to reconcile the type mismatch. Depending on collation, conversion direction and query plan, the optimizer may lose an efficient seek—or may still seek correctly. We need to measure, not guess.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Customers table | 12 million rows |
| Column type | varchar(25) |
| Application parameter | nvarchar(4000) |
| Search p95 | 3.8 seconds |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

**Implicit conversion** is automatic coercion between data types. Type precedence influences which side is converted, but SQL Server sometimes preserves seekability through a conversion. Collation, lengths, precision, and scale can all matter. An `nvarchar` parameter compared to a `varchar` column can behave differently under SQL versus Windows collations.

A `CONVERT_IMPLICIT` anywhere in a plan is not enough to prove a performance problem. Look for `PlanAffectingConvert`, its position, estimated versus actual rows, and measured cost.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Record the exact RPC statement and parameter declaration from the app, not just copied SQL text. Capture column type, length, collation, affected users, driver/ORM release, plans and Query Store ID. Preserve customer codes with leading zeros and non-ASCII data in the test corpus.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Inspect schema metadata, query plan warnings and query parameter definitions. Avoid scanning every plan XML on a busy production instance. Instead use the known query ID to retrieve its small set of plans and compare the former and current plan. If necessary, deploy a narrowly scoped Extended Events session through approved change control.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Inspect CustomerCode type, length and collation

```sql
/* READ ONLY. Replace target table and column. */
SELECT c.name AS ColumnName, t.name AS DataType,
       c.max_length,c.precision,c.scale,c.collation_name,
       c.is_nullable
FROM sys.columns AS c
JOIN sys.types AS t ON t.user_type_id=c.user_type_id
WHERE c.object_id=OBJECT_ID(N'dbo.Customers')
  AND c.name=N'CustomerCode';
```

#### SQL Script 03 — Find expensive cached statements without scanning all plan XML

```sql
/* Read-only. This is cumulative information since each plan entered cache,
   not a true historical window; plan eviction/restarts reset it.
   Restrict to the affected database with text as needed. */
SELECT TOP (15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
           NULLIF(qs.execution_count,0) AS decimal(18,1)) AS ReadPagesPerExec,
       qs.last_execution_time,
       LEFT(SUBSTRING(t.text,
            (qs.statement_start_offset/2)+1,
            ((CASE WHEN qs.statement_end_offset=-1
                    THEN DATALENGTH(t.text)
                   ELSE qs.statement_end_offset END
              - qs.statement_start_offset)/2)+1),1000) AS StatementSample
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_logical_reads DESC;
```

#### SQL Script 04 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 05 — Inspect ONLY the chosen Query Store plans for conversion text

```sql
/* READ ONLY. Replace known query_id. Text search is a clue; examine XML
   nodes and operator predicates manually for conversion significance. */
DECLARE @QueryId bigint=1234;
SELECT p.plan_id,p.is_forced_plan,
       CASE WHEN p.query_plan LIKE N'%CONVERT_IMPLICIT%'
            THEN 1 ELSE 0 END AS ContainsImplicitConversion,
       CASE WHEN p.query_plan LIKE N'%PlanAffectingConvert%'
            THEN 1 ELSE 0 END AS ContainsPlanAffectingWarning
FROM sys.query_store_plan AS p
WHERE p.query_id=@QueryId;
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

In staging execute the *same* statement with an `nvarchar(4000)` parameter and the matching `varchar(25)` parameter. Capture actual plan, reads, CPU and returned values. Determine whether the indexed column is converted, the parameter is converted, or the optimizer still performs an efficient seek. Repeat under the database's real collation.

If both variants seek with the same reads, don't blame conversion alone; investigate selectivity or other plan causes.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — STAGING: reproduce mismatched versus matching RPC types

```sql
/* Assumes dbo.Customers(CustomerCode varchar(25), CustomerName ...).
   Verify actual schema and collation. Same value and same SQL text. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
EXEC sys.sp_executesql
 N'SELECT CustomerCode FROM dbo.Customers WHERE CustomerCode=@Code;',
 N'@Code nvarchar(4000)', @Code=N'0000012345';
EXEC sys.sp_executesql
 N'SELECT CustomerCode FROM dbo.Customers WHERE CustomerCode=@Code;',
 N'@Code varchar(25)', @Code='0000012345';
SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

Revert an offending driver binding in a controlled hotfix or temporarily disable a newly introduced high-frequency query path. Do not change every database collation or type just to mask one application's binding defect. Specify operator, change ticket and rollback to the prior driver or call-path behavior.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Use strongly typed parameters matching the schema exactly, including Unicode intent, varchar/nvarchar length, numeric precision/scale and temporal type. For genuine schema-type mistakes, plan a phased compatible migration. Preserve leading zeros, NULLs and text/collation semantics. Validate app driver binding as well as a T-SQL reproduction.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Optional conversion-specific XE collection: deliberately disabled

```sql
/* DO NOT RUN without a limited scope, target file path, approval and
   an assessed overhead budget. Event availability varies by build.
CREATE EVENT SESSION [Case023_Conversions] ON SERVER
ADD EVENT sqlserver.plan_affecting_convert
ADD TARGET package0.event_file(SET filename=N'C:\XE\Case023.xel');
-- ALTER EVENT SESSION [Case023_Conversions] ON SERVER STATE=START;
-- Stop/drop only with change approval and retention agreement.
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Use representative strings, Unicode, leading-zero codes, NULL values, and both selective and broad predicates. Compare converted operator, logical reads, CPU, plan cache reuse and p95. Prove that all business values remain equal—especially before approving a varchar/nvarchar schema change.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

The database-scoped metadata/Query Store checks work across SQL platforms with permissions. Server-scoped Extended Events use different targeting/configuration on Azure SQL Database: use a platform-compatible database-scoped session rather than copying the example server session.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** A customer-code lookup becomes a scan after the application driver changes parameter types.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- Implicit conversion warnings are clues, not verdicts.
- The `varchar` versus `nvarchar` seek behavior is collation-sensitive.
- Avoid truncating long or Unicode input when changing driver types.

### 11. Hands-on lab for the reader

Run two typed RPC declarations against identical values in a staging copy. Compare actual plan and logical reads under both SQL and Windows collations only in isolated test databases, not by altering production collation.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **implicit conversion prevents index usage**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 024 — Outdated Statistics Produce Bad Row Estimates {#case-024}


> **The emergency DBA question:** Are old statistics the cause—or are skew and correlated predicates fooling the estimator?

**Observed symptom:** SQL Server estimates 120 matching rows but processes hundreds of thousands.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

A weekly customer promotion starts. Queries that once returned in 200 milliseconds now take six seconds. A developer recommends adding more indexes, but the DBA notices that the plan expects 120 matching orders and actually processes 240,000.
The optimizer is choosing its strategy based on incomplete information. The question becomes: did the underlying data change, did statistics become stale, or is an accurate histogram still unable to represent the real correlation?

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Estimated rows | 120 |
| Actual rows | 240,000 |
| Query p95 | 6.3 sec |
| Recent bulk load | ~1.5 million rows |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

SQL Server statistics describe value distributions and help the optimizer estimate cardinality. Statistics have a histogram over the first key column and density information that may not model all multi-column correlations. The modification counter is not a direct indicator of “percent out of date”; the business effect depends on table size, distribution and the relevant query.

Bad estimates can cause unsuitable join order, Nested Loops with far too many lookups, memory under-grants and spills. A refresh can help—but it can also change plans, so isolate the impact first.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Record workload timeline and the table's recent bulk load, row counts, plans, stats last_updated, row samples, runtime parameters and compatibility level. Find out whether automatic and asynchronous statistics updates are configured. Capture row estimate errors at the specific operator where execution diverges.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Run targeted `sys.dm_db_stats_properties` checks for the affected table, inspect Query Store plan changes, and review the histogram for the *relevant statistics object only*. Obtain an actual plan under safe staging load and compare per-operator estimates and actuals—not only the overall plan's cost percentage.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 03 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 04 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 05 — Review database automatic statistics settings

```sql
/* READ ONLY. Different settings have different version/platform behavior. */
SELECT name,compatibility_level,
       is_auto_create_stats_on,
       is_auto_update_stats_on,
       is_auto_update_stats_async_on
FROM sys.databases
WHERE database_id=DB_ID();
```

#### SQL Script 06 — Focused histogram for a known statistics object (read-only)

```sql
/* Replace name with a VERIFIED statistic or index statistic on dbo.Orders.
   Execute only for the relevant object, not every statistic in production.
   DBCC SHOW_STATISTICS provides histogram values for the leading stats key. */
DBCC SHOW_STATISTICS (N'dbo.Orders', N'IX_Orders_CustomerID')
WITH HISTOGRAM;
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Compare common and rare parameter values, histogram boundary values and statistics sampling. In staging test one narrowly targeted stats refresh; compare plan shapes, CPU/reads and estimates before and after. If statistics are already recent, inspect column correlation, out-of-range values, parameter sensitivity, data skew or CE model differences instead.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

If an approved good plan exists, consider temporary Query Store plan forcing while the cause is investigated, with an explicit unforce path. Alternatively reschedule a noncritical job temporarily. Avoid `UPDATE STATISTICS` over an entire large database during an incident without capacity, log/CPU and regression assessment.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

When evidence supports it, update the specific statistics object with a justified sample rate or FULLSCAN in a controlled maintenance window. Where skew/correlation justifies them, consider filtered or multi-column statistics; verify whether the leading histogram column matches the critical predicate. `NORECOMPUTE` is usually a risky exception rather than a default fix. Persisted sample percentage and incremental stats are conditional feature choices, not blanket defaults.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Controlled statistics correction — deliberately disabled

```sql
/* STAGING FIRST. May recompile plans, use significant CPU/I/O and change
   production performance. Choose sample rate only after inspecting data.
UPDATE STATISTICS dbo.Orders IX_Orders_CustomerID WITH FULLSCAN;
-- Alternative: targeted sampled update if validated.
-- UPDATE STATISTICS dbo.Orders IX_Orders_CustomerID WITH SAMPLE 30 PERCENT;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Record measured estimated/actual row ratio, CPU, logical reads, plan IDs, memory spills and p95 across representative values. Verify that an apparent improvement for one skewed parameter does not cause regressions for others; monitor subsequent statistics updates and query-plan behavior.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

SQL Server and Azure SQL support database-scoped statistics diagnostics. On Azure SQL Database SQL Agent job history may be unavailable; correlate with the actual Azure job/orchestration system. Use permitted DBCC and DMVs under database-level visibility.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** SQL Server estimates 120 matching rows but processes hundreds of thousands.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- Modification_counter is not a standalone freshness score.
- Histograms describe primarily the leading statistics key.
- Statistics refresh can worsen some parameter-specific plans.

### 11. Hands-on lab for the reader

In staging, create a skewed table, collect a baseline plan, modify the distribution, observe estimator behavior, then test only the relevant stats refresh and check all parameter classes.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **outdated statistics produce bad row estimates**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 025 — Parameter-Sensitive Plans Cause Unstable Runtime {#case-025}


> **The emergency DBA question:** Is the cached plan fit for one customer but disastrous for another?

**Observed symptom:** The same parameterized procedure alternates between 50 ms and 15 seconds.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

At 11:03 AM, a developer runs `GetCustomerOrders` for a small customer: 42 milliseconds. For a national partner with hundreds of thousands of orders, the same procedure takes fifteen seconds. Restarting the test in a different order sometimes changes which customer is slow.
That last observation is a telltale clue. The query's compiled plan may be excellent for one parameter distribution and poor for another. But we must compare plans and row counts before calling it parameter sensitivity.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Small customer | 20 orders |
| Large customer | 450,000 orders |
| Best execution | 42 ms |
| Worst execution | 15 sec |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

A **parameter-sensitive plan** arises when one reusable plan cannot efficiently serve widely different cardinalities. Compiled and runtime parameter values matter. SQL Server 2022 with compatibility level 160 introduced PSP optimization for eligible equality predicates; SQL Server 2025 at level 170 extends eligibility, including certain DML operations. **OPPO** at compatibility level 170 targets a separate *optional-predicate* pattern, not all parameter-sensitive statements.

Never solve parameter sensitivity simply by disabling parameter sniffing everywhere. A single generic plan can be worse than a specific or multiple-plan strategy.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Capture the procedure's exact text and typed parameter declaration; record one tiny, one ordinary and one very large customer. Log query_id, Query Store plan IDs, compatibility level, PSP scoped setting, the time each plan first appeared, and end-to-end p95. Check whether the app changed its parameter lengths/types or procedure call frequency.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Compare Query Store plans and parameters, statistics on the skewed column, and actual plans for representative values. On supported versions inspect `sys.query_store_query_variant` to connect parent, dispatcher and variants; dispatcher plans themselves do not contribute runtime stats like child variants. Check whether the feature is active **and engaged for this query**.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 03 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 04 — Show PSP dispatcher and variant relationships when supported

```sql
/* READ ONLY. SQL Server 2022+ / supported Azure engines.
   If the catalog view is absent on your build, skip this script. */
IF OBJECT_ID(N'sys.query_store_query_variant') IS NOT NULL
BEGIN
    EXEC sys.sp_executesql N'
      SELECT TOP (30) qv.parent_query_id,
             qv.dispatcher_plan_id,
             qv.query_variant_query_id
      FROM sys.query_store_query_variant AS qv
      ORDER BY qv.parent_query_id DESC;';
END
ELSE PRINT N'No query_store_query_variant view: inspect normal Query Store plans.';
```

#### SQL Script 05 — Inspect optimizer-level feature configuration

```sql
/* READ ONLY. Absence of a row on older builds is normal. */
SELECT name,value,value_for_secondary
FROM sys.database_scoped_configurations
WHERE name IN (N'PARAMETER_SENSITIVE_PLAN_OPTIMIZATION',
               N'OPTIONAL_PARAMETER_OPTIMIZATION',
               N'PARAMETER_SNIFFING')
ORDER BY name;
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Execute identical strongly typed RPC calls in staging for small, middle and large values. Compare plan operator choice, estimated/actual rows, CPU, logical reads, grants and spills. Test repeated execution orders to see whether a single cached plan is inappropriately reused. Distinguish a genuine skew problem from blocking, I/O, parameter type mismatches and data changes.

**Evidence against PSP as root cause:** the same plan and same parameters perform differently only when storage stalls; then go back to waits and I/O.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — STAGING: compare representative typed parameter executions

```sql
/* Assumes dbo.Orders has CustomerID int and OrderID bigint.
   Actual plans and reads should be captured in controlled staging. */
DECLARE @SmallCustomer int=101, @LargeCustomer int=9999;
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
EXEC sys.sp_executesql
 N'SELECT OrderID FROM dbo.Orders WHERE CustomerID=@p;',
 N'@p int',@p=@SmallCustomer;
EXEC sys.sp_executesql
 N'SELECT OrderID FROM dbo.Orders WHERE CustomerID=@p;',
 N'@p int',@p=@LargeCustomer;
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
/* Run in both orders in separate controlled sessions; do NOT clear
   shared production caches to force a particular compile. */
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

For a critical query under incident command, a verified known-good forced plan may stabilize *one* workload profile, but it might make other parameters worse. Consider safe rate control or a query-specific temporary mitigation rather than global parameter sniffing changes. Record approval, risk to large/small customers, and a monitoring/unforce plan.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Where supported, evaluate PSP behavior under the appropriate compatibility level (never upgrade production compatibility just to “try it”). Else test targeted query rewrite, a narrow index, improved statistics, intentional query branching by size class or `OPTION (RECOMPILE)` on a proven low-frequency statement. Compare compilation CPU and stability; `OPTIMIZE FOR UNKNOWN` is a trade-off, not a universal cure.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Optional targeted workaround — comments only

```sql
/* Staging A/B only: targeted recompile may help skewed parameters
   but raises compilation cost. Do not apply to high-frequency calls blindly.
SELECT OrderID FROM dbo.Orders WHERE CustomerID=@p OPTION (RECOMPILE);

-- Query Store plan forcing would need the VERIFIED parent/variant query_id
-- and plan_id, representative parameter testing, operator approval,
-- plus sp_query_store_unforce_plan rollback. Do not run from a template.
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Validate p50/p95/p99 by customer size category, execution counts, plan or variant IDs, CPU/read distributions, memory grants and business results. Check that both small and huge customers improve or meet separate SLAs. Remove temporary forcing once the lasting correction is proven.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

On SQL Server 2022+ and supported Azure SQL offerings, verify compatibility >=160 and actual feature engagement. SQL Server 2025 enhancements depend on 170. Older versions use ordinary plan comparisons and targeted rewrites; catalog metadata requires feature/build support.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** The same parameterized procedure alternates between 50 ms and 15 seconds.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- PSP (compatibility 160+) and OPPO (170) address different predicate patterns.
- For PSP, Query Store variants may carry runtime metrics under distinct query IDs.
- Global sniffing-off settings risk regressions.

### 11. Hands-on lab for the reader

Generate a small/large customer distribution in staging. Execute calls in both orders and compare actual plans, Query Store variants if supported, results and CPU per class.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **parameter-sensitive plans cause unstable runtime**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 026 — Cardinality Estimation Gets a Skewed Join Wrong {#case-026}


> **The emergency DBA question:** Is the join wrong, the estimate wrong, or the data genuinely much larger?

**Observed symptom:** A selective customer-region join unexpectedly explodes into millions of rows or spills.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

A reporting team complains that a regional profitability report takes 40 seconds for one region and under a second for another. The query joins Orders and Customers. In the slow plan, SQL Server expected 500 joined rows but actually processed 1.8 million.
The developer says, “The optimizer picked the wrong join.” The DBA's response is to check what information the optimizer had—and whether the query accidentally introduced a many-to-many match.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Estimated join rows | 500 |
| Actual join rows | 1.8 million |
| Slow region p95 | 40 seconds |
| Healthy region p95 | 0.9 sec |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

The cardinality estimator predicts how many rows flow between plan operators. Those estimates guide join type, order and memory grants. A **Nested Loops** join may be ideal for a handful of rows, while a **Hash Match** may be better for broad sets. Neither is intrinsically correct or incorrect.

Statistics on individual columns may miss correlations such as “nearly all orders in region West belong to a small cluster of large customers.” Incorrect join cardinality can also arise from duplicated dimension rows or missing semantic constraints—problems that a statistics update cannot repair.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Capture full join predicates, expected business relationship (one-to-many versus many-to-many), region/tenant parameter values, filtered data sizes, uniqueness guarantees, plan IDs, and baseline. Confirm schema keys and foreign keys actually encode the application's assumptions.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Use index/statistics metadata and actual plans. At each join input/output, compare estimated and actual rows; note CE model/compatibility, spills, chosen join operator and possible residual predicates. Inspect the relevant histogram and multi-column stats. Avoid treating one large Estimate/Actual difference as proof that a specific CE model is defective.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 03 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 04 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 05 — Inspect key constraints and relational assumptions

```sql
/* READ ONLY. Confirm whether each dimension key is unique. */
SELECT kc.name, kc.type_desc,
       OBJECT_SCHEMA_NAME(kc.parent_object_id) AS SchemaName,
       OBJECT_NAME(kc.parent_object_id) AS TableName
FROM sys.key_constraints AS kc
WHERE kc.parent_object_id IN
 (OBJECT_ID(N'dbo.Customers'), OBJECT_ID(N'dbo.Orders'));
SELECT fk.name,
       OBJECT_NAME(fk.parent_object_id) AS ChildTable,
       OBJECT_NAME(fk.referenced_object_id) AS ParentTable,
       fk.is_disabled, fk.is_not_trusted
FROM sys.foreign_keys AS fk
WHERE fk.parent_object_id=OBJECT_ID(N'dbo.Orders');
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Run typical and highly skewed region parameters under equivalent staging data. Count actual joined rows independently and test for duplicate dimension keys. If actual output is genuinely 1.8 million, performance targets must account for that volume. If the join is unintentionally many-to-many, fix data integrity or join semantics instead of hinting Hash Join.

Test one change at a time: updated stats, a multicolumn statistic or a semantically valid query rewrite, then compare spills, reads, CPU and plan choice.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — STAGING: independent count to detect many-to-many surprises

```sql
/* Sample tables/columns: adapt to real data model.
   Run on staging; can process a large join. */
DECLARE @RegionCode varchar(10)='WEST';
SELECT COUNT_BIG(*) AS JoinedRows,
       COUNT_BIG(DISTINCT o.OrderID) AS UniqueOrders
FROM dbo.Orders AS o
JOIN dbo.Customers AS c ON o.CustomerID=c.CustomerID
WHERE c.RegionCode=@RegionCode;
/* If joined rows exceed unique orders, inspect whether Customers has
   duplicate business keys or whether the join is legitimately many-to-many. */
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

Avoid disruptive join hints or database-wide CE switches during triage. If a known-good query variant exists and is robust across region values, a narrowly scoped temporary workaround may be possible with change control. Document the affected report, approved scheduling/traffic mitigation and rollback.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Preserve the intended join relationships; add or repair uniqueness/FK metadata only if business semantics and existing data justify it. Where correlation is material, test multicolumn or filtered statistics (understanding histogram limits), an appropriate index or query decomposition. Treat legacy-CE/force-join hints as last-resort controlled experiments.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Targeted statistics experiment — disabled DDL

```sql
/* STAGING FIRST: multicolumn statistics add density information; the
   histogram remains on the FIRST column. Verify type, table and columns.
CREATE STATISTICS ST_Customers_RegionCustomer
ON dbo.Customers(RegionCode,CustomerID);
-- Rollback: DROP STATISTICS dbo.Customers.ST_Customers_RegionCustomer;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Compare actual versus estimated row counts *per join*, time/reads, spill warnings, memory grants, p95 for both typical and skewed regions, and row-level report correctness. Monitor writes if new indexes or constraints are added, and record any accepted skew-specific plan behavior.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Query Store, statistics and actual execution plans are broadly supported; exact database compatibility/CE behavior differs across SQL Server and Azure SQL. Do not apply server-wide trace flags or CE changes as universal solutions.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** A selective customer-region join unexpectedly explodes into millions of rows or spills.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- A “bad join” may be correct for a large result set.
- Multi-column stats do not create a full multidimensional histogram.
- Do not add false UNIQUE/FK constraints just to influence the optimizer.

### 11. Hands-on lab for the reader

Build skewed Customers/Orders data, include a deliberately duplicated dimension key as a separate exercise, compare estimated/actual join counts, then test one valid schema/statistics correction.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **cardinality estimation gets a skewed join wrong**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 027 — A Missing Covering Index Causes Excessive Reads {#case-027}


> **The emergency DBA question:** Can a carefully sized covering index save reads without slowing the checkout system?

**Observed symptom:** An otherwise selective order search performs repeated lookups for payload columns.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

A shipping dashboard searches the most recent orders for one customer. The plan begins with a quick Index Seek—then makes thousands of trips to fetch Status and TotalAmount from the clustered index. An engineer suggests adding those columns to the index.
The DBA asks the question that often saves production: “How much will we pay on every order insert or update to save those lookups?”

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Rows returned | 12,000 |
| Logical reads | 96,000 pages |
| Current p95 | 4.8 sec |
| Daily order writes | ~2 million |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

A **covering index** contains all data the query needs so SQL Server need not fetch additional columns elsewhere. Search and sort columns generally belong in the index **key**; non-search payload columns may be **INCLUDE** columns. Coverage is query-specific: selecting another large field can make the index fat, increasing storage and write costs.

Before adding anything, inspect indexes that already overlap. The minimum responsible fix may be removing `SELECT *`.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Capture exact SELECT columns, filters, ORDER BY, parameter cardinality, row-count growth, current write throughput, plan, storage footprint and index definitions. Confirm whether performance is slow for all customers or only those with many orders.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Locate top logical-read statements, inspect the actual plan's Key/RID Lookup and Output List, inventory current indexes, and measure baseline `STATISTICS IO/TIME` on staging. Collect index usage metadata and write latency. Avoid interpreting a missing-index recommendation as an approved CREATE INDEX script.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 03 — Find expensive cached statements without scanning all plan XML

```sql
/* Read-only. This is cumulative information since each plan entered cache,
   not a true historical window; plan eviction/restarts reset it.
   Restrict to the affected database with text as needed. */
SELECT TOP (15) qs.query_hash, qs.execution_count,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,1)) AS TotalCPUms,
       CAST(qs.total_logical_reads*1.0/
           NULLIF(qs.execution_count,0) AS decimal(18,1)) AS ReadPagesPerExec,
       qs.last_execution_time,
       LEFT(SUBSTRING(t.text,
            (qs.statement_start_offset/2)+1,
            ((CASE WHEN qs.statement_end_offset=-1
                    THEN DATALENGTH(t.text)
                   ELSE qs.statement_end_offset END
              - qs.statement_start_offset)/2)+1),1000) AS StatementSample
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS t
ORDER BY qs.total_logical_reads DESC;
```

#### SQL Script 04 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 05 — Index usage: reads and updates (counters reset)

```sql
/* READ ONLY. Zero seeks since a restart does NOT mean unused.
   Always review rare reporting windows and constraint semantics. */
SELECT i.name, i.index_id, i.is_primary_key,i.is_unique_constraint,
       us.user_seeks,us.user_scans,us.user_lookups,us.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats us
 ON us.database_id=DB_ID() AND us.object_id=i.object_id
 AND us.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
ORDER BY i.index_id;
```

#### SQL Script 06 — Index space estimate from current metadata

```sql
/* READ ONLY. Shows allocated pages; index size ≠ business benefit. */
SELECT i.name, SUM(p.row_count) AS ApproxRows,
       CAST(SUM(p.reserved_page_count)*8.0/1024 AS decimal(18,1))
          AS ReservedMB
FROM sys.indexes AS i
JOIN sys.dm_db_partition_stats AS p
 ON p.object_id=i.object_id AND p.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
GROUP BY i.name ORDER BY ReservedMB DESC;
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Compare an existing narrow index, a possible wider key, and a covering index. Determine if reads arise from lookups, a poor leading key, estimates or a nonselective search. A new index may be ignored if the optimizer finds it more expensive than a scan, especially for large parameter values.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 07 — STAGING: measure read-heavy report before and after

```sql
/* Assumes dbo.Orders(CustomerID,OrderDate,OrderID,OrderStatus,TotalAmount).
   Run before and after a staged index change with identical parameters. */
DECLARE @CustomerId int=101;
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT OrderID,OrderDate,OrderStatus,TotalAmount
FROM dbo.Orders
WHERE CustomerID=@CustomerId
ORDER BY OrderDate DESC,OrderID DESC;
SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

A verified application change that removes unnecessary large projected fields may be a low-risk short-term improvement. If this is an optional report, reschedule or rate-limit only with owner approval. Avoid unscheduled index creation against a high-write production table; it can consume resources and block other operations.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Create the *smallest measured* covering index in staging; avoid repeated key columns and consider clustered-key implicit inclusion. INCLUDE only indispensable output columns. Check filtered-index eligibility if a fixed status filter exists. Estimate storage/logging and maintenance; rehearse a reversible CREATE/DROP change window.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 08 — Candidate minimal covering index — disabled change

```sql
/* Change review required; do not create without baseline.
CREATE NONCLUSTERED INDEX IX_Orders_CustomerDate_Covering
ON dbo.Orders(CustomerID,OrderDate DESC,OrderID DESC)
INCLUDE(OrderStatus,TotalAmount);
-- ROLLBACK only with approval:
-- DROP INDEX IX_Orders_CustomerDate_Covering ON dbo.Orders;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Measure lookup count, reads, CPU, p95 and result parity for rare and heavy customers. Also measure INSERT/UPDATE/DELETE throughput, log generation, page splits and storage. If the write penalty is greater than acceptable, keep the narrow index or rewrite the query instead.

#### SQL Script 09 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Database-scoped metadata works in Azure SQL Database, Managed Instance and on-prem SQL Server; online/resumable index creation and DDL throttling options must be checked by edition and current platform. No DDL is enabled in this book.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** An otherwise selective order search performs repeated lookups for payload columns.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- A covering index adds write/log/storage cost.
- A clustered index key is implicitly part of nonclustered indexes.
- Missing-index suggestions omit trade-offs and can recommend overlapping indexes.

### 11. Hands-on lab for the reader

On production-scale staging data, compare selective and broad searches before/after a covering index, then run the same insert/update replay with and without the index.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **a missing covering index causes excessive reads**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 028 — Too Many Indexes Make Inserts and Updates Slow {#case-028}


> **The emergency DBA question:** Are indexes created for reports imposing a hidden tax on every transaction?

**Observed symptom:** Order inserts and status updates slow as nonclustered indexes accumulate.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

The checkout system has a new problem: order writes now take 900 milliseconds instead of 80. The DBA inspects the Orders table and finds thirty-two nonclustered indexes. Many were added after previous performance incidents and never reviewed as a group.
A developer suggests “dropping unused indexes.” That's tempting and dangerous: a monthly compliance report might depend on an index that hasn't had a seek this week, and some indexes enforce uniqueness. The DBA must find *actual measured redundancy*, not guess.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Nonclustered indexes | 32 |
| Insert p95 | 900 ms |
| Previous insert p95 | 80 ms |
| Monthly report dependency | Unknown |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

Each additional B-tree index may need updates when relevant indexed keys, INCLUDE columns or row membership change. More indexes can mean more log records, writes, page splits, lock/latch work and maintenance. But a read-heavy system may still justify many carefully designed indexes.

**Index usage counters reset** at restart/failover and some platform events. Zero user_seeks since the last reset is not proof that an index is unnecessary. Primary key and UNIQUE constraints, filtered predicates, monthly jobs, and foreign-key supporting access paths need special review.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Confirm write p95, rows/sec, log-write latency, index count, recent index deployment, update patterns, maintenance duration, and table growth. Ask application and report owners for workload coverage including quarterly and month-end jobs. Record the last reset time of index usage statistics where possible.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Inventory keys, INCLUDE, filter predicates, uniqueness and constraints. Compare user reads/updates since reset, then index operational insert/update/delete counters and page latch waits. Gather query-level reads for read consumers and transaction log metrics from the right platform. Capture the exact index definitions before contemplating a change.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Inventory actual index keys and INCLUDE columns

```sql
/* Read-only. Replace the table name for the local schema.
   Key order, included columns, predicates and constraints all matter. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT i.index_id, i.name, i.type_desc, i.is_unique,
       i.is_primary_key, i.is_unique_constraint,
       i.has_filter, i.filter_definition,
       c.name AS ColumnName, ic.key_ordinal,
       ic.is_included_column, ic.is_descending_key
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
  ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
  ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal,ic.index_column_id;
```

#### SQL Script 03 — Index read/write counters with reset caveat

```sql
/* READ ONLY. Counter values are cumulative since last reset.
   They do not reveal month-end report needs by themselves. */
SELECT i.index_id,i.name,i.is_unique,i.is_primary_key,
       i.is_unique_constraint,i.has_filter,i.filter_definition,
       us.user_seeks,us.user_scans,us.user_lookups,us.user_updates,
       us.last_user_seek,us.last_user_scan,us.last_user_update
FROM sys.indexes AS i
LEFT JOIN sys.dm_db_index_usage_stats AS us
 ON us.database_id=DB_ID() AND us.object_id=i.object_id
 AND us.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
ORDER BY us.user_updates DESC,i.index_id;
```

#### SQL Script 04 — Per-index operational activity (read only)

```sql
/* Index operation counts are cumulative since engine reset and may have
   partition-specific rows. Values must be interpreted as DELTAS between
   snapshots when measuring incident rates. */
SELECT i.name, i.index_id,
       SUM(os.leaf_insert_count) AS LeafInserts,
       SUM(os.leaf_update_count) AS LeafUpdates,
       SUM(os.leaf_delete_count) AS LeafDeletes,
       SUM(os.leaf_allocation_count) AS LeafAllocations,
       SUM(os.page_latch_wait_count) AS PageLatchWaits
FROM sys.indexes AS i
JOIN sys.dm_db_index_operational_stats(
        DB_ID(),OBJECT_ID(N'dbo.Orders'),NULL,NULL) AS os
 ON os.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
GROUP BY i.name,i.index_id
ORDER BY LeafUpdates DESC;
```

#### SQL Script 05 — Index footprint by reserved pages

```sql
/* READ ONLY. The size can help quantify the cost of index sprawl. */
SELECT i.name,i.is_primary_key,i.is_unique_constraint,
 CAST(SUM(p.reserved_page_count)*8.0/1024 AS decimal(18,1)) AS ReservedMB
FROM sys.indexes i
JOIN sys.dm_db_partition_stats p
 ON p.object_id=i.object_id AND p.index_id=i.index_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
GROUP BY i.name,i.is_primary_key,i.is_unique_constraint
ORDER BY ReservedMB DESC;
```

#### SQL Script 06 — Constraint safety: never treat these as disposable indexes

```sql
/* READ ONLY. Unique/PK constraints may depend on physical indexes. */
SELECT kc.name,kc.type_desc,i.name AS BackingIndex
FROM sys.key_constraints AS kc
JOIN sys.indexes AS i ON i.object_id=kc.parent_object_id
 AND i.index_id=kc.unique_index_id
WHERE kc.parent_object_id=OBJECT_ID(N'dbo.Orders');
```

#### SQL Script 07 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Build a candidate overlap matrix: same leading keys? same filter? same sort order? same INCLUDE coverage? Does one support rare customer-service lookups? Distinguish a truly redundant index from an index with a different uniqueness or filtered subset. Replay the write workload in staging with and without a candidate. Attribute improvement to fewer index writes only if SQL and log evidence support it.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

Do not DROP an index in response to one high-write graph. If an index build/rebuild is concurrently running, coordinate a pause only if safe and approved. For a validated redundant index, prepare the exact CREATE INDEX restoration script and maintenance/lock risk assessment before a scheduled removal. Keep the candidate index in place until the dependency review is complete.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Consolidate overlapping indexes incrementally. Preserve PK/UNIQUE semantics, critical joins, selective filtered indexes and rare reporting queries. Prioritize one change per maintenance window with a prewritten rollback index definition. For high-write tables consider narrower INCLUDE payload and stable key design; avoid replacing every narrow index with one giant index.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 08 — Controlled staged removal and exact restoration — disabled

```sql
/* CHANGE EXAMPLE: only after dependency inventory, scripts and approval.
   Replace names/definitions with THE ACTUAL cataloged candidate.
DROP INDEX IX_Orders_ExampleRedundant ON dbo.Orders;

-- Rollback must use the complete original definition, including:
-- keys, DESC/ASC, INCLUDEs, filters, uniqueness, compression,
-- partition placement, options, and any platform-required syntax.
-- CREATE INDEX ... [ACTUAL SAVED DEFINITION];
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Compare equivalent INSERT/UPDATE/DELETE loads, transaction-log bytes, WRITELOG waits, CPU, lock waits, business p95 and read-query performance after each change. Observe full peak and reporting cycles before permanent retirement. Restore the old index if a critical read query regresses, using approved DDL and monitoring.

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

On Azure SQL Database, index-usage DMV data is database-scoped; instance and SQL Agent assumptions differ. Per-index operational stats availability/permissions depend on service tier and engine version. Azure resource metrics provide complementary log/IO evidence.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** Order inserts and status updates slow as nonclustered indexes accumulate.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- Never infer uselessness from zero seeks after a reset.
- Do not drop a uniqueness-enforcing or constraint-backed index.
- Removing one index can improve writes but regress rare critical reads.

### 11. Hands-on lab for the reader

Create two overlapping nonclustered indexes on a staging Orders table, measure an approved insert/update replay plus monthly read query; remove one in staging and check both workloads.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **too many indexes make inserts and updates slow**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 029 — The Optimizer Refuses to Use a Filtered Index {#case-029}


> **The emergency DBA question:** Can the query prove it only needs rows that belong to the filtered index?

**Observed symptom:** A small filtered index exists for Pending orders, but the application scans a much larger structure.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

The fulfillment team has a special index for `OrderStatus = 'Pending'`. Only 2% of orders are pending, and the index is tiny. Yet the dashboard query uses a large scan.
A developer asks, “Why won't SQL Server use the perfect index?” The DBA examines the statement: `WHERE OrderStatus = @Status`. The plan may be reused for `Shipped`, `Cancelled`, and `Pending`. The optimizer must choose a plan that's correct for *all possible parameter values* unless it can prove otherwise.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Pending orders | 2% of table |
| Filtered index | Exists |
| Application predicate | OrderStatus = @Status |
| Current p95 | 5.7 sec |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

A **filtered index** covers only rows matching its filter definition. For SQL Server to use it safely, the query must logically imply the filter. A generic parameterized predicate may not guarantee that `@Status = 'Pending'` on every reuse. Even when eligible, the optimizer can choose another plan due to cost, stale filtered statistics, missing projected columns or a broader result requirement.

Index creation and optimizer use also require the right session SET options. The result is subtle: “index exists” is not the same as “index is eligible,” and “eligible” isn't “guaranteed to win.”

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Capture the exact filter definition, query text/RPC parameter definitions, actual compiled/runtime values, session SET options, database compatibility, row selectivity, and the plan's seek/residual predicates. Ask whether the endpoint is *only* Pending or supports many statuses.

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Inspect `sys.indexes.filter_definition`, index keys/INCLUDE and filtered statistics. Compare the literal predicate `OrderStatus='Pending'` with the parameterized predicate sent by the app. Review `DBCC USEROPTIONS` in the actual application session—SSMS settings may differ. Check conversion and whether the filtered index supplies required output columns.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Read the actual filtered index definition and columns

```sql
/* READ ONLY. Replace table name for the tested schema. */
SELECT i.name,i.has_filter,i.filter_definition,
       c.name AS ColumnName,ic.key_ordinal,ic.is_included_column
FROM sys.indexes AS i
LEFT JOIN sys.index_columns AS ic
 ON ic.object_id=i.object_id AND ic.index_id=i.index_id
LEFT JOIN sys.columns AS c
 ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=OBJECT_ID(N'dbo.Orders')
ORDER BY i.index_id,ic.is_included_column,ic.key_ordinal;
```

#### SQL Script 03 — Review statistics age and modification counters

```sql
/* Read-only. Modification counter relates to the statistics leading column;
   last_updated may be NULL for unmaterialized/empty statistics.
   A large counter ALONE does not prove that stats caused a regression. */
DECLARE @ObjectId int = OBJECT_ID(N'dbo.Orders');
SELECT s.name AS StatisticsName, s.auto_created, s.user_created,
       sp.last_updated, sp.rows, sp.rows_sampled,
       sp.modification_counter,
       sp.persisted_sample_percent
FROM sys.stats AS s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) AS sp
WHERE s.object_id=@ObjectId
ORDER BY sp.modification_counter DESC;
```

**Read this before running:** Column persisted_sample_percent and some properties are version-dependent; adapt for older supported SQL Server versions.

#### SQL Script 04 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### SQL Script 05 — Inspect SET options in the real execution context

```sql
/* READ ONLY. Run ON THE SAME TYPE OF CONNECTION as the app.
   DBCC USEROPTIONS here describes this session, not all sessions. */
SELECT @@SPID AS SessionId, @@OPTIONS AS OptionsBitmap,
       APP_NAME() AS ApplicationName;
DBCC USEROPTIONS WITH NO_INFOMSGS;
/* Filtered index creation and usage require prescribed SET options.
   Compare settings to supported CREATE INDEX requirements. */
```

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Test with representative Pending and Shipped values. Use actual plans and reads for a literal Pending query, a typed parameterized query and (in staging) a branch that contains a fixed Pending predicate. If the generic parameter plan can't prove eligibility, a separate dedicated Pending SQL path may make sense. If the literal query still scans, check selectivity, statistics, SET options and index coverage before rewriting.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — STAGING: compare literal and parameterized predicates

```sql
/* Assumes OrderStatus varchar(20) and Orders table columns. */
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT OrderID,CustomerID
FROM dbo.Orders WHERE OrderStatus='Pending';
EXEC sys.sp_executesql
 N'SELECT OrderID,CustomerID FROM dbo.Orders
   WHERE OrderStatus=@Status;',
 N'@Status varchar(20)',@Status='Pending';
SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
/* Inspect actual plans; do NOT assume the parameterized plan is eligible
   just because the observed value happens to be Pending. */
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

If the Pending endpoint is overloaded, temporarily limit a nonessential report or use a tested fallback query path without altering business results. Do not add `INDEX(...)` hints blindly; the forced filtered index may be invalid for other parameter values. All schema/settings changes require staging tests, owner approval and rollback.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

For a dedicated Pending workflow, use a query whose predicate actually implies the filtered index; branch safely for other statuses. Align parameter types and required SET options. Where the index is incomplete, test necessary INCLUDE columns, filtered stats, or a wider nonfiltered alternative. Ensure NULL/status semantics and parameter reuse are preserved.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Candidate separate Pending path with logical safety

```sql
/* STAGING EXAMPLE. This IF branches before separate SQL statements.
   It is not a guarantee of plan choice; no forced index is used. */
DECLARE @Status varchar(20)='Pending';
IF @Status='Pending'
BEGIN
    SELECT OrderID,CustomerID
    FROM dbo.Orders WHERE OrderStatus='Pending';
END
ELSE
BEGIN
    SELECT OrderID,CustomerID
    FROM dbo.Orders WHERE OrderStatus=@Status;
END;
/* Real application must retain other predicates, ORDER BY, NULL rules,
   security/tenant filters, and parameter types in both branches. */
```

#### SQL Script 08 — Candidate filtered index (disabled DDL)

```sql
/* Create only if absent and justified. Check SET options and privileges.
CREATE NONCLUSTERED INDEX IX_Orders_Pending_Customer
ON dbo.Orders(CustomerID,OrderID)
INCLUDE (OrderStatus)
WHERE OrderStatus='Pending';
-- ROLLBACK after approved review:
-- DROP INDEX IX_Orders_Pending_Customer ON dbo.Orders;
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Verify that `Pending`, `Shipped`, `Cancelled` and NULL cases all return the correct rows. Check actual index access, Query Store reads/CPU, app p95, compile counts, write overhead and any query plans chosen for other statuses. Keep the filter-eligibility assumption documented for future code changes.

#### SQL Script 09 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Filtered rowstore nonclustered indexes work on the target SQL Server and Azure SQL families. `DBCC USEROPTIONS` must be run in a matching app session. Query Store/metadata are database-scoped in Azure SQL Database.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** A small filtered index exists for Pending orders, but the application scans a much larger structure.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- A filtered index cannot safely serve rows outside its filter.
- Plan reuse with a parameter may prevent optimizer proof of filter implication.
- Check SET-option requirements, column conversions, index coverage, and cost.

### 11. Hands-on lab for the reader

In staging, populate 98% Shipped and 2% Pending data, compare literal/parameter query plans, add a stable Pending-specific branch, verify every status and read/write changes.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **the optimizer refuses to use a filtered index**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.


---


---

## Case 030 — Columnstore Analytics Runs Slower Than Expected {#case-030}


> **The emergency DBA question:** Are the rowgroups healthy, is segment elimination working, and is the query in batch mode?

**Observed symptom:** A columnstore sales report scans far more data than expected and spills to tempdb.  
**Evidence status:** This is a fictional instructional incident. No user production DMV output was provided; no real root cause or improvement is claimed. All deployment changes shown are disabled examples.

### 1. The production call — a realistic DBA story

A data warehouse team has invested in clustered columnstore storage for a very large SalesFact table. Everyone expects the monthly report to fly. Instead, month-end processing takes nearly four minutes and has unpredictable I/O spikes.
The DBA sees many small rowgroups, a high share of deleted rows, and a plan with costly joins and spill warnings. “Rebuild the columnstore,” someone says. The senior DBA asks whether a rebuild would really repair *this* query—or just create another expensive maintenance job.

#### Example incident snapshot — **invented for training**

| Observation | Example value |
|---|---|
| Fact table | 450 million rows |
| Report duration | 3.7 minutes |
| Deleted rows in several groups | >25% |
| Spill warnings | Observed |

> **Senior DBA field note:** A symptom is not a diagnosis. We will preserve the evidence first, make one controlled change at a time, and measure the business outcome—not just an optimizer operator or DMV number.

### 2. Basic discussion — understand the mechanism

Columnstore indexes store compressed data by column and organize it into **rowgroups**. Analytics can benefit from reading fewer columns, skipping rowgroup segments whose min/max values fall outside a predicate, and efficient batch-mode processing.

Slow columnstore queries have multiple possible causes: OPEN/CLOSED delta rowgroups, many deletes, low compression, poor segment elimination, row-mode bottlenecks, expensive joins, overlarge grants, spills and ingestion competition. A scan over a columnstore is normal; the issue is wasted work and latency.

#### How to use the scripts

All examples use fictional table names/columns unless explicitly stated as system objects. Replace them with the real schema and parameter types. A `SELECT` can still put load on a large production server; test high-cost comparisons in staging. SQL Server 2022+ commonly requires `VIEW SERVER PERFORMANCE STATE` or `VIEW DATABASE PERFORMANCE STATE` for relevant DMVs, depending on scope, with separate Azure permissions. Capture all timestamps in UTC and do not paste customer data into an external tool.

### 3. Prompt 1 executed — Confirm & Scope

Capture fact-table size, query SQL, selected columns, filtered time ranges, loading pattern, update/delete churn, table/index partitioning, Query Store plans, p95 report runtime and ETL throughput. Establish whether the problem is a selective customer lookup (perhaps better on rowstore) or a broad aggregate (columnstore's strength).

**First-ten-minutes intake checklist**

- [ ] Write incident start/end in UTC and identify the affected business operation and owner.
- [ ] Capture one healthy baseline window and a comparable incident window.
- [ ] Record SQL engine version, edition, database compatibility and deployment/change IDs.
- [ ] Record statement/procedure, database, typed parameters, execution frequency and concurrency.
- [ ] Confirm query ID / hash and the correct platform-specific visibility and permissions.
- [ ] Capture representative result sets and the required read/write correctness criteria.

**Handoff packet for the next step:** incident ID, UTC timestamps, service owner, exact statement/RPC, parameters, deployment/maintenance changes, baseline and SLA, platform and permissions. If unavailable, write **NOT COLLECTED** rather than guessing.

### 4. Prompt 2 executed — Collect Evidence

Use the columnstore physical rowgroup DMV for state, total_rows, deleted_rows, compressed size, trim reasons, and partitions. Inspect a controlled actual plan for Columnstore Index Scan, actual versus estimated rows, batch vs row mode, rowgroup/segment elimination where exposed, hash/sort spills and memory grants. Capture Query Store resource trends but don't infer rowgroup health from duration alone.

#### What the initial evidence can—and cannot—prove

Read each counter in its correct units and time scope. Plan-cache statistics are cumulative since plan insertion; Query Store measurements are historical interval aggregates; a single actual execution plan describes a particular parameter set and compilation environment. Cross-check with application p95, throughput and concurrent load before declaring causality.

#### SQL Script 01 — Capture environment, compatibility and Query Store state

```sql
/* Read-only. Execute in the AFFECTED database.
   Compatibility can change optimizer behavior without an engine upgrade.
   Query Store availability and collection mode matter for historical evidence. */
SELECT SYSUTCDATETIME() AS CapturedUTC,
       DB_NAME() AS DatabaseName,
       CONVERT(nvarchar(30),SERVERPROPERTY('ProductVersion')) AS EngineVersion,
       CONVERT(nvarchar(120),SERVERPROPERTY('Edition')) AS Edition,
       CONVERT(int,SERVERPROPERTY('EngineEdition')) AS EngineEdition,
       d.compatibility_level,
       d.is_query_store_on
FROM sys.databases AS d
WHERE d.database_id = DB_ID();

/* When Query Store is enabled, check whether it is writable. */
IF EXISTS (SELECT 1 FROM sys.databases
           WHERE database_id = DB_ID() AND is_query_store_on = 1)
    SELECT actual_state_desc, desired_state_desc,
           query_capture_mode_desc, readonly_reason
    FROM sys.database_query_store_options;
```

**Read this before running:** Run in the target database. DMV visibility may require VIEW DATABASE PERFORMANCE STATE (SQL Server 2022+) or another applicable permission; Azure SQL Database has database-scoped visibility.

#### SQL Script 02 — Columnstore index and partition inventory

```sql
/* READ ONLY. Check affected fact table. */
SELECT i.object_id,OBJECT_SCHEMA_NAME(i.object_id) AS SchemaName,
       OBJECT_NAME(i.object_id) AS TableName,
       i.index_id,i.name,i.type_desc,
       i.is_disabled,i.has_filter,i.filter_definition
FROM sys.indexes AS i
WHERE i.object_id=OBJECT_ID(N'dbo.SalesFact')
ORDER BY i.index_id;
```

#### SQL Script 03 — Compressed rowgroups: volume, deletes and state

```sql
/* READ ONLY. Physical rowgroups; inspect per partition.
   DeletedRows percentage is meaningful for COMPRESSED groups with rows. */
SELECT rg.partition_number,rg.row_group_id,rg.state_desc,
       rg.total_rows,rg.deleted_rows,
       CAST(100.0*rg.deleted_rows/NULLIF(rg.total_rows,0)
            AS decimal(6,2)) AS DeletedPct,
       CAST(rg.size_in_bytes/1048576.0 AS decimal(18,2)) AS SizeMB,
       rg.trim_reason_desc
FROM sys.dm_db_column_store_row_group_physical_stats AS rg
WHERE rg.object_id=OBJECT_ID(N'dbo.SalesFact')
ORDER BY rg.partition_number,rg.row_group_id;
```

#### SQL Script 04 — Summarize rowgroup health by partition and state

```sql
/* READ ONLY. The threshold for maintenance is WORKLOAD SPECIFIC. */
SELECT partition_number,state_desc,COUNT(*) AS Rowgroups,
       SUM(total_rows) AS PhysicalRows,
       SUM(deleted_rows) AS MarkedDeletedRows,
       CAST(100.0*SUM(deleted_rows)/NULLIF(SUM(total_rows),0)
            AS decimal(6,2)) AS DeletedPct
FROM sys.dm_db_column_store_row_group_physical_stats
WHERE object_id=OBJECT_ID(N'dbo.SalesFact')
GROUP BY partition_number,state_desc
ORDER BY partition_number,state_desc;
```

#### SQL Script 05 — Query Store: compare plan-level CPU, reads and duration

```sql
/* Read-only. Replace 1234 with a VERIFIED query_id from Query Store.
   Query Store runtime values are averages; weight each by execution_count.
   It groups work into intervals and is not a per-execution trace.
   For PSP dispatcher/variant plans, see the variant-specific script. */
DECLARE @QueryId bigint = 1234;
SELECT p.plan_id, p.is_forced_plan,
       SUM(CONVERT(bigint,rs.count_executions)) AS Executions,
       CAST(SUM(rs.avg_cpu_time * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgCPUms,
       CAST(SUM(rs.avg_duration * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0) / 1000.0
          AS decimal(18,2)) AS AvgElapsedMs,
       CAST(SUM(rs.avg_logical_io_reads * rs.count_executions)
          / NULLIF(SUM(rs.count_executions),0)
          AS decimal(18,1)) AS AvgLogicalReadPages
FROM sys.query_store_plan AS p
JOIN sys.query_store_runtime_stats AS rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval AS i
  ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE p.query_id=@QueryId AND rs.execution_type=0
  AND i.start_time >= TODATETIMEOFFSET(
      DATEADD(hour,-24,SYSUTCDATETIME()),'+00:00')
GROUP BY p.plan_id,p.is_forced_plan
ORDER BY AvgCPUms DESC;
```

**Read this before running:** Requires Query Store capture in the affected database; 1234 is illustrative and must be replaced. Query variants may have separate query IDs.

#### How to read the initial results

Look for a pattern connecting the reported latency to *work performed*: operator row counts, repeated I/O, per-execution CPU, changes in plan shape, changed data distribution or an extra network/ETL dependency. If the candidate query is missing from Query Store, check collection/retention, query shape and database context first. Missing data stays **NOT COLLECTED**.

**Handoff packet for the next step:** redacted DMV and Query Store output, affected query_id / plan_id, actual plan observations, row and read counts, evidence gaps. If unavailable, write **NOT COLLECTED** rather than guessing.

### 5. Prompt 3 executed — Isolate Root Cause

Compare narrow versus broad date ranges and limited versus wide projection. For delta-heavy indexes, distinguish ongoing load behavior from poor batch loading. For high deletes, test whether compression/maintenance is worth its cost. If the plan spills after a join, correct estimates, join shape or memory pressure first.

A rebuild may improve unhealthy rowgroups, but it may do nothing for a nonselective predicate or an application requesting unnecessary columns.

#### Hypothesis testing: be willing to disprove your first idea

| Question | Evidence that supports it | Evidence that challenges it |
|---|---|---|
| Was performance work per request higher? | Higher logical reads/CPU under matched parameters | Similar reads/CPU; only application latency increased |
| Was the chosen plan responsible? | Reproducible plan difference, same data and parameters | Same plan runs quickly under equivalent load |
| Is the proposed fix safe for the entire workload? | Both selective and broad tests pass; writes stable | One parameter class or INSERT/UPDATE regresses |

#### SQL Script 06 — STAGING: benchmark analytic query and input projection

```sql
/* Assumes dbo.SalesFact(SaleDate date,Amount decimal,RegionID int).
   Staging only: can scan many compressed segments. Record actual plan,
   batch/row execution mode, segment elimination, memory spills. */
DECLARE @StartDate date='2026-10-01',@EndExclusive date='2026-11-01';
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
SELECT RegionID,SUM(Amount) AS Revenue,COUNT_BIG(*) AS Sales
FROM dbo.SalesFact
WHERE SaleDate>=@StartDate AND SaleDate<@EndExclusive
GROUP BY RegionID;
SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

#### Decision

**Current decision: ROOT CAUSE NOT VERIFIED.** The narrative suggests a credible hypothesis, but there are no actual DMV outputs, actual plans or test results to confirm it. Once measurements are supplied, mark each candidate **confirmed / plausible / ruled out** with an explanation and attach the exact evidence.

**Handoff packet for the next step:** proposed root cause with evidence for and against, ruled-out alternatives, parameter classes, test result, confidence and remaining unknowns. If unavailable, write **NOT COLLECTED** rather than guessing.

### 6. Prompt 4 executed — Mitigate Safely

Avoid an emergency full columnstore rebuild merely because the report is slow. An approved short-term option could be scheduling a costly report away from ingest peaks or serving a business-validated incremental summary. Never silently change financial totals, data freshness or date filters.

| Operational gate | Required action |
|---|---|
| Trigger | Proven severity or repeatable business-impact threshold, not a single scary operator |
| Owner | DBA incident commander and the affected application owner |
| Approval | Production change ticket, blast-radius review and explicit authorization |
| Reversibility | Written rollback command or application revert, tested in staging where possible |
| Stop conditions | Worse p95, write blocking, wrong results, error/timeout increase, or unexpected resource pressure |
| Communication | Notify support, service owner and on-call engineering before and after the action |

**Default action in this manuscript: no production changes executed.** State-changing code is deliberately disabled. A DBA cannot responsibly authorize a change from a fictional sample table.

**Handoff packet for the next step:** approved mitigation, approver, operator, change window, expected side effects, rollback condition, actual execution record (if any). If unavailable, write **NOT COLLECTED** rather than guessing.

### 7. Prompt 5 executed — Apply Lasting Correction

Prefer predicate and column pruning; consider incremental aggregation, better sorted/batched loads, reduced delete churn and a supporting rowstore index for highly selective lookups. When rowgroup diagnostics and testing justify it, schedule targeted `ALTER INDEX ... REORGANIZE` or other supported maintenance. Validate partition alignment, Azure/edition capabilities, resource impact and rollback/data recovery plan.

#### Change-design discussion — minimum correction first

Favor the smallest semantically correct improvement that can be proven in a full-size staging workload. Avoid adding an index, changing compatibility level, forcing a join/plan or rebuilding large structures just because a plan screenshot looks unusual. Capture the existing object definition and explicit rollback before deployment, and use maintenance options supported by the target engine/edition.

#### SQL Script 07 — Targeted rowgroup maintenance — disabled state-changing example

```sql
/* CHANGE EXAMPLE ONLY. Validate support for table/index type and option.
   May consume I/O, CPU, log and delay ETL. Check operational window.
ALTER INDEX CCI_SalesFact ON dbo.SalesFact REORGANIZE;
-- For some builds/requirements COMPRESS_ALL_ROW_GROUPS may be applicable.
-- Not all rebuild/reorganize options are supported on every Azure tier.
-- Have backup/recovery and maintenance stop procedures; REORGANIZE
-- is not generally an instantaneous reversible toggle.
*/
```

#### Required staging regression matrix

| Test class | Test before / after | Acceptance requirement |
|---|---|---|
| Small/selective case | CPU, reads, plan, p95 | No read regression; correct rows |
| Large/common case | CPU, reads, spills, p95 | No catastrophic parameter regression |
| Write workload | INSERT/UPDATE/DELETE latency, log use | Business write SLA still met |
| Concurrent peak | p95/p99, throughput, waits | No resource or blocking regression |
| Semantic edge cases | NULLs, duplicates, sort, locale/time boundaries | Exact required business results |

**Handoff packet for the next step:** final candidate fix, staged result correctness and read/write benchmark, approval, deploy/rollback artifacts, unresolved risks. If unavailable, write **NOT COLLECTED** rather than guessing.

### 8. Prompt 6 executed — Verify & Close

Compare report p95, CPU, elapsed, bytes/read pages where meaningful, spill warnings, rowgroup quality and segment pruning across peak and normal loads. Also validate ingest throughput, update/delete behavior, report totals and data freshness. A faster analytic query that delays ETL or loses recent rows is not acceptable.

#### SQL Script 08 — Staging-only: prove row-set equivalence with EXCEPT both ways

```sql
/* STAGING TEST ONLY. Replace both SELECTs with original/candidate results.
   EXCEPT compares DISTINCT rows; it will NOT detect differences in duplicate
   multiplicities, ordering, or all business-specific NULL semantics.
   For duplicate-sensitive validation use grouped row counts by every column. */
WITH Original AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
), Candidate AS (
    SELECT OrderID, CustomerID FROM dbo.Orders WHERE CustomerID = 101
)
SELECT 'MissingFromCandidate' AS Difference, OrderID, CustomerID
FROM (SELECT * FROM Original EXCEPT SELECT * FROM Candidate) AS D
UNION ALL
SELECT 'ExtraInCandidate', OrderID, CustomerID
FROM (SELECT * FROM Candidate EXCEPT SELECT * FROM Original) AS D;
/* Zero rows is necessary, not always sufficient: test duplicates and sorting. */
```

#### Closure scorecard — fill with MEASURED data, not example numbers

| KPI | Baseline | Incident | After fix | Source / test window |
|---|---|---|---|---|
| Application p95 / p99 latency | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Query CPU per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Logical reads per execution | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Relevant operator/plan evidence | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Business throughput (requests/sec) | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| INSERT/UPDATE/DELETE p95 | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Waits, spills or I/O pressure | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |
| Result correctness and edge cases | NOT COLLECTED | NOT COLLECTED | NOT COLLECTED | — |

#### Final DBA verification checklist

- [ ] The original symptom was reproducible or observable using trustworthy evidence.
- [ ] The confirmed cause is distinguished from competing hypotheses.
- [ ] All production-changing statements were separately approved, not run by default.
- [ ] Results are correct, including NULLs, duplicates, ordering and edge values.
- [ ] At least two representative parameter/data-volume classes were tested.
- [ ] CPU per execution, logical reads, elapsed time and application p95 meet baseline-derived targets.
- [ ] INSERT/UPDATE/DELETE throughput and blocking did not regress unexpectedly.
- [ ] Rollback owner, monitoring window and follow-up alert are documented.

#### Monitoring thresholds and rollback

Set warning/critical thresholds from the same service’s **healthy baseline** and business SLO, rather than using universal percentages. Monitor at the next matched peak and at one full representative reporting/maintenance cycle. Roll back if result correctness fails, write throughput regresses materially, or business latency exceeds the agreed recovery threshold. Record the rollback owner and deadline.

**Closure status: NOT VERIFIED.** This chapter provides the procedure. Only observed before/after results can justify a real incident-closure declaration.

**Handoff packet for the next step:** before/after KPI comparison with captured dates, peak-load p95, throughput, semantic validation, monitoring owner, closure decision. If unavailable, write **NOT COLLECTED** rather than guessing.

### 9. Platform differences — check before running

Columnstore rowgroup physical stats are supported in SQL Server and Azure SQL engines subject to permissions/version. Index maintenance and partition operations differ by edition/service tier; confirm syntax and operational constraints. Database-scoped views avoid instance-global assumptions.

| Platform | First operational consideration |
|---|---|
| On-premises SQL Server | Instance-wide DMVs may be available to authorized DBAs; coordinate with OS/storage teams. |
| SQL Server on Azure VMs | Engine features are close to on-prem; add VM CPU, storage and network metrics. |
| Azure SQL Database | Use database-scoped resource metrics and permitted views; no instance-wide SQL Agent/OS assumptions. |
| Azure SQL Managed Instance | Managed service but instance-like behavior; validate update policy, feature level and DMVs. |
| Hybrid environment | Compare application-to-database latency, query shape, connection routing and cross-network dependencies. |

### 10. DBA war-room decision card

**Symptom:** A columnstore sales report scans far more data than expected and spills to tempdb.  
**Start with:** exact SQL/RPC, Query Store + actual plan, targeted catalog metadata, application baseline.  
**Prove:** the tested diagnosis beats at least one competing explanation.  
**Fix:** smallest validated change; documented rollback and owner.  
**Close:** same workload, same business results, lower work/latency, stable writes.

#### Common mistakes to avoid

- A Columnstore Index Scan is expected for many analytics.
- Rowgroup deleted percentage alone does not justify rebuild during production.
- Evaluate batch mode, segment elimination, query plan and write/ingest costs.

### 11. Hands-on lab for the reader

Create a moderate-size SalesFact staging table, compare wide/narrow projections and date ranges, inspect rowgroups before and after batch load/delete workload, and test a single approved maintenance alternative under ETL concurrency.

**Pause & Inspect:** Which two pieces of evidence would disprove your leading diagnosis?  
**Micro-Challenge:** Prepare a 60-second explanation for the incident manager without using the words “optimizer problem” as a substitute for evidence.  
**Field Notes from the Trenches:** Your first fast query run is not a victory. The fix must work at realistic data volume, under real concurrency, for the difficult customers too.

### 12. Chapter summary — what to remember at 3 AM

When **columnstore analytics runs slower than expected**, do not jump straight to a configuration or index change. Capture the exact statement and compare meaningful evidence. Run read-only diagnostics, test hypotheses on representative data, protect production with an approved mitigation, and verify business p95 and write throughput before closing the incident.

**Production rule:** AI suggests. SQL Server evidence validates. The human DBA governs.  
**Book status:** Authoring draft for technical review and lab validation; it is not a production certification or a measured incident report.

