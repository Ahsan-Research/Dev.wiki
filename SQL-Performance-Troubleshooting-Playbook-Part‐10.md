



# Part X — SQL Server 2025, Upgrades, Automation and Validation {#part-10}

*Validate intelligent query processing, upgrades and business outcomes.*

## Case 091 — A Compatibility-Level Upgrade Regresses Queries {#case-091}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `VH` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL25,DB,MI` — SQL25: SQL Server 2025 (17.x) only for the stated 2025 feature; DB: Azure SQL Database; MI: Azure SQL Managed Instance  
**Observed symptom:** Three critical procedures regress soon after a controlled database compatibility-level change from 160 to 170.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

At 08:45 UTC, a payments deployment team completes a carefully staged compatibility-level change. The first fifteen minutes appear quiet. At 09:07, the merchant portal p95 moves from 280 ms to 3.8 seconds while authorization traffic remains constant. A query that previously sought a narrow nonclustered index now prefers a large hash-join plan. The application lead suggests undoing every 2025 upgrade in the estate. The DBA asks a more targeted question: did the engine build change, the database compatibility level, the plan, the data distribution, or the shape of the client request? With Query Store history retained before the change, the team can compare the exact statements rather than argue from anecdotes.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Payment API p95 | 280 ms | 3.8 s | 320 ms |
| Query CPU / call | 18 ms | 210 ms | 21 ms |
| Query logical reads | 420 | 71,000 | 580 |
| Successful payments/min | 1,100 | 710 | 1,060 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

An upgraded Database Engine and a changed database compatibility level are separate events. An engine upgrade generally preserves an existing compatibility level, while raising compatibility can enable optimizer behaviors and Intelligent Query Processing features. A different plan is neither inherently bad nor proof of a feature defect. Query Store can retain before/after plans and runtime history, but the comparison must align parameters, execution count, concurrent load and actual results. The goal is to identify the *smallest causal change* and correct the affected query, not to roll back the entire estate reflexively.

**Current platform boundary:** SQL Server 2025 uses compatibility level 170 for the new 2025 optimizer behaviors. Azure SQL Database and eligible Managed Instance update policies expose compatible features under their own release cadence; validate on the actual service. A compatibility-level change is a database-scoped change, not a time machine that undoes an engine upgrade.

**Two deployment clocks:** The SQL engine build can change in one release and database compatibility can change days later. Those timestamps isolate different optimizer behaviors. Preserve the pre-change Query Store history *before* the upgrade; a new database without retained history cannot reconstruct missing plans afterward.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Compatibility-level optimizer behavior changed the plan.** A new plan ID proves a compile resulted in a different plan, not that the new plan caused the application regression. Check the query hash or stable query ID, plan XML, representative parameters, and runtime windows before attributing causality. A correlated application release can introduce an entirely different access pattern.

**Practical check:** Compare matching query IDs, plan XML, compile times and Query Store duration/CPU before and after the level change. Compare against a matched control.

**Field note 2: Parameter distribution changed independently.** A plan can be excellent for a common customer and terrible for a large tenant. Before choosing `sp_query_store_force_plan`, compare small, average and extreme tenants. A forced plan is a containment tool with failure modes when the schema and data change.

**Practical check:** Replay small/medium/large parameter shapes with matched session settings and a fixed data snapshot. Compare against a matched control.

**Field note 3: Statistics or index maintenance altered estimates.** Do not globally switch to legacy cardinality estimation or turn off every IQP feature as the first reaction. Use a bounded staging comparison and targeted Query Store hints only after identifying the specific query. Keep a written record of the exact setting restored during rollback.

**Practical check:** Check `sys.dm_db_stats_properties`, deployment scripts and estimate-to-actual row differences. Compare against a matched control.

**Field note 4: Application or service tier changed simultaneously.** An index rebuild performed during the upgrade may refresh statistics; a recompilation can change plan shape even when compatibility is unchanged. Pair deployment history with stats metadata, plan compile times and the optimizer model shown in actual/estimated plans.

**Practical check:** Compare release audit, connection SET options, driver versions and resource usage on a UTC timeline. Compare against a matched control.

**Field note 5: Compatibility-level optimizer behavior changed the plan.** The success criterion is not “plan 22 returned.” It is a stable user-facing workload: correct authorizations, matched p95/p99, fewer reads and CPU per execution, and no regression for large-tenant or write workloads.

**Practical check:** Compare matching query IDs, plan XML, compile times and Query Store duration/CPU before and after the level change. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

The precise timestamp of the **compatibility-level operation** is essential. Obtain the deployment job transcript, Query Store retention horizon, and the original compatibility level. Did installation of SQL Server 2025 occur earlier? If so, place those dates on separate rows. Compare identical tenant parameter values and a control procedure that did not regress.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Read optimizer-related scoped configurations

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 05 — READ OPTIMIZER-RELATED SCOPED CONFIGURATIONS */
SELECT name,value,value_for_secondary
FROM sys.database_scoped_configurations
WHERE name IN ('PARAMETER_SENSITIVE_PLAN_OPTIMIZATION',
 'OPTIONAL_PARAMETER_OPTIMIZATION','CE_FEEDBACK','DOP_FEEDBACK',
 'LEGACY_CARDINALITY_ESTIMATION');
```

**How to read the output:** Missing settings can reflect an older version. A feature toggle is not proof of the observed plan. 

#### SQL Script 06 — Show Query Store plans before and after a change boundary

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 06 — SHOW QUERY STORE PLANS BEFORE AND AFTER A CHANGE BOUNDARY */
DECLARE @BoundaryUTC datetimeoffset='2026-10-01T09:00:00+00:00'; -- replace
SELECT p.query_id,p.plan_id,
 CASE WHEN i.start_time<@BoundaryUTC THEN 'before' ELSE 'after' END AS period,
 SUM(rs.count_executions) AS executions,
 CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
 NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS mean_ms
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats rs ON rs.plan_id=p.plan_id
JOIN sys.query_store_runtime_stats_interval i
 ON i.runtime_stats_interval_id=rs.runtime_stats_interval_id
WHERE i.start_time BETWEEN DATEADD(hour,-3,@BoundaryUTC)
                       AND DATEADD(hour,3,@BoundaryUTC)
GROUP BY p.query_id,p.plan_id,
 CASE WHEN i.start_time<@BoundaryUTC THEN 'before' ELSE 'after' END
ORDER BY p.query_id,period,mean_ms DESC;
```

**How to read the output:** Change the illustrative UTC boundary. Compare execution counts, parameter mix and concurrent workload too. 

#### SQL Script 07 — List plans with recent compiles and forcing state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 07 — LIST PLANS WITH RECENT COMPILES AND FORCING STATE */
SELECT TOP (40) query_id,plan_id,compatibility_level,
       last_compile_start_time,is_forced_plan,
       force_failure_count,last_force_failure_reason_desc
FROM sys.query_store_plan
ORDER BY last_compile_start_time DESC;
```

**How to read the output:** Plan `compatibility_level` is plan metadata on supported builds; inspect Showplan CE version before making a claim about estimate changes. 

#### SQL Script 08 — Check estimated plan XML for a selected plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 08 — CHECK ESTIMATED PLAN XML FOR A SELECTED PLAN */
DECLARE @PlanId bigint=0; -- replace with verified plan ID
SELECT plan_id,query_plan
FROM sys.query_store_plan WHERE plan_id=@PlanId;
```

**How to read the output:** Compare join order, row estimates, indexes, memory grants and optimizer model. Query Store plan XML is not a runtime actual plan. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Check relevant statistics properties

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 09 — CHECK RELEVANT STATISTICS PROPERTIES */
/* Current database; no UPDATE STATISTICS. */
SELECT TOP (30) OBJECT_SCHEMA_NAME(s.object_id) AS schema_name,
       OBJECT_NAME(s.object_id) AS table_name, s.name AS stats_name,
       p.last_updated, p.rows, p.rows_sampled,p.modification_counter
FROM sys.stats s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) p
WHERE s.object_id>0 AND OBJECTPROPERTY(s.object_id,'IsUserTable')=1
ORDER BY p.modification_counter DESC;
```

**How to read the output:** Check histogram sampling, last update and relevant key rather than applying blanket full scans. 

#### SQL Script 10 — Read plan-level wait changes

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 10 — READ PLAN-LEVEL WAIT CHANGES */
/* Query Store category totals are interval aggregated; focus on chosen plan IDs. */
SELECT TOP (30) w.plan_id, w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS wait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
GROUP BY w.plan_id,w.wait_category_desc
ORDER BY wait_ms DESC;
```

**How to read the output:** Correlate CPU and read changes with waits and application p95. 

#### SQL Script 11 — Read Query Store query hints

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 11 — READ QUERY STORE QUERY HINTS */
/* Query Store hints are database scoped; may not exist on older platforms. */
SELECT TOP (30) query_id, query_hint_text,
       last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_id;
```

**How to read the output:** Legacy hints can mask what compatibility-level change truly did. 

#### SQL Script 12 — Count variant plans by Query Store query and compatibility

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 091 / SCRIPT 12 — COUNT VARIANT PLANS BY QUERY STORE QUERY AND COMPATIBILITY */
SELECT TOP (30) query_id,COUNT(*) AS recorded_plans,
       MIN(compatibility_level) AS oldest_compat,
       MAX(compatibility_level) AS newest_compat
FROM sys.query_store_plan
GROUP BY query_id HAVING COUNT(*)>1
ORDER BY recorded_plans DESC;
```

**How to read the output:** Find a query with both pre- and post-change compiled plans. Not every multiple-plan query is a regression. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| Plan 901 remains fast before 09:00; plan 932 appears afterward | A plan-regression hypothesis becomes plausible, not confirmed |
| Equivalent parameters on plan 932 consume 71,000 logical reads | A changed access method may explain CPU increase |
| Canary forced-plan replay restores old latency, large-tenant checks pass | A narrowly targeted containment candidate has evidence |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Compatibility-level optimizer behavior changed the plan | Compare matching query IDs, plan XML, compile times and Query Store duration/CPU before and after the level change. |
| Parameter distribution changed independently | Replay small/medium/large parameter shapes with matched session settings and a fixed data snapshot. |
| Statistics or index maintenance altered estimates | Check `sys.dm_db_stats_properties`, deployment scripts and estimate-to-actual row differences. |
| Application or service tier changed simultaneously | Compare release audit, connection SET options, driver versions and resource usage on a UTC timeline. |

**Investigation branch 1 — Compatibility-level optimizer behavior changed the plan.** Compare matching query IDs, plan XML, compile times and Query Store duration/CPU before and after the level change. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Parameter distribution changed independently.** Replay small/medium/large parameter shapes with matched session settings and a fixed data snapshot. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Statistics or index maintenance altered estimates.** Check `sys.dm_db_stats_properties`, deployment scripts and estimate-to-actual row differences. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — Application or service tier changed simultaneously.** Compare release audit, connection SET options, driver versions and resource usage on a UTC timeline. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** compatibility-level optimizer behavior changed the plan **→ THEN** Compare matching query IDs, plan XML, compile times and Query Store duration/CPU before and after the level change. The change branch stays closed until that evidence is corroborated.
- **IF** parameter distribution changed independently **→ THEN** Replay small/medium/large parameter shapes with matched session settings and a fixed data snapshot. The change branch stays closed until that evidence is corroborated.
- **IF** statistics or index maintenance altered estimates **→ THEN** Check `sys.dm_db_stats_properties`, deployment scripts and estimate-to-actual row differences. The change branch stays closed until that evidence is corroborated.
- **IF** application or service tier changed simultaneously **→ THEN** Compare release audit, connection SET options, driver versions and resource usage on a UTC timeline. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Temporarily contain only the proven regressed statements: restore a known-good plan through a reviewed Query Store force, apply a query-level compatibility hint where supported and justified, or revert the compatibility level under approval if the problem is broad. Every change needs an explicit query ID, test set and rollback owner.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 091 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- Approved containment options only; DO NOT RUN AS-IS.
-- EXEC sys.sp_query_store_force_plan @query_id = <verified_query_id>, @plan_id = <verified_good_plan_id>;
-- OR, only for approved broad rollback:
-- ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 160;
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Fix predicates, statistics, parameter handling and indexing that caused the plan sensitivity; restore normal 170 behavior and retest all major query classes. Maintain pre-upgrade Query Store retention, a compatibility-canary process and scripted change records.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 091 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Reversal after targeted plan forcing (approval required):
-- EXEC sys.sp_query_store_unforce_plan @query_id=<verified_query_id>, @plan_id=<forced_plan_id>;
-- If compatibility reverted, restore 170 after fixes and canary acceptance:
-- ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 170;
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Payment API p95 | 280 ms | 3.8 s | 320 ms |
| Query CPU / call | 18 ms | 210 ms | 21 ms |
| Query logical reads | 420 | 71,000 | 580 |
| Successful payments/min | 1,100 | 710 | 1,060 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

On a restored nonproduction workload, capture Query Store baselines at the original compatibility level, then repeat the same recorded parameter mix after the approved level change. Compare plan IDs, actual plans, p95 and writes; demonstrate that a single faster procedure does not excuse slower checkout throughput.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **compatibility-level optimizer behavior changed the plan** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **A Compatibility-Level Upgrade Regresses Queries**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | Three critical procedures regress soon after a controlled database compatibility-level change from 160 to 170. |
| Scope | `SQL25,DB,MI`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Compatibility-level optimizer behavior changed the plan? |
| Second hypothesis | Parameter distribution changed independently? |
| Containment | Temporarily contain only the proven regressed statements: restore a known-good plan through a reviewed Query Store force, apply a query-level compatibility hint where supported and justified, or revert the compatibility level under approval if the problem is broad. Every change needs an explicit query ID, test set and rollback owner. |
| Permanent path | Fix predicates, statistics, parameter handling and indexing that caused the plan sensitivity; restore normal 170 behavior and retest all major query classes. Maintain pre-upgrade Query Store retention, a compatibility-canary process and scripted change records. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 005, Case 024, Case 025, Case 062. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: troubleshooting after upgrades](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-performance-version-upgrade) · [Microsoft: Intelligent Query Processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 092 — Optional Parameter Plan Optimization Does Not Engage {#case-092}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL25,DB` — SQL25: SQL Server 2025 (17.x) only for the stated 2025 feature; DB: Azure SQL Database  
**Observed symptom:** An optional search parameter still produces one compromise plan despite compatibility level 170 and seemingly enabled OPPO.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

The support portal lets employees filter ticket history by optional customer, status and date fields. Developers use the convenient predicate `WHERE (CustomerID = @CustomerID OR @CustomerID IS NULL)` in a stored procedure. When `@CustomerID` is null the intended result is a large scan; when it is a specific customer the intended result is a narrow lookup. The database was moved to SQL Server 2025 compatibility level 170. A developer expects the new optional-parameter feature to solve every search case automatically. Yet Query Store shows no evident dispatcher/variant pattern for the troublesome statement and latency is still unstable. The DBA checks eligibility, statement form and actual variants before promising anything.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Search p95, selective customer | 110 ms | 4.2 s | 130 ms |
| Search p95, all customers | 1.8 s | 2.1 s | 1.9 s |
| Reads, selective call | 900 | 290,000 | 1,100 |
| Timed-out requests/hour | 0 | 43 | 1 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

Optional Parameter Plan Optimization (OPPO) uses the Multiplan infrastructure to produce alternative plans for eligible optional-predicate shapes. At compile time, a dispatcher can route executions to variants such as null versus non-null parameter states. An eligible pattern is not a blanket guarantee: expression shape, hints, parameter types, underlying statistics and engine decisions all matter. The database must be at compatibility level 170, and `OPTIONAL_PARAMETER_OPTIMIZATION` must be on. PSP optimization is related but distinct: skew among equality values is not the same issue as an optional predicate that changes selectivity on null.

**Current platform boundary:** OPPO is available in SQL Server 2025 and eligible Azure SQL Database configurations at compatibility level 170. `optional_parameter_optimization_skipped_reason` and `query_with_optional_parameter_predicate` are diagnostic Extended Events; see whether those events exist in the deployment before defining a session.

**Two plan mechanisms:** OPPO is driven by optional null-state predicates; PSP addresses parameter value sensitivity for eligible equality predicates. They can coexist. Observe Showplan dispatcher metadata rather than count of Query Store plan IDs alone, because a recompilation also creates new plans.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Compatibility or database-scoped OPPO option is not eligible.** A query that uses `ISNULL`, `COALESCE`, a local variable, dynamic SQL, or complex Boolean nesting may not be recognized as the eligible optional predicate you expect. Inspect exact compiled text and the parameter metadata, not just a screenshot of the procedure.

**Practical check:** Check compatibility level 170 and the scoped option value. Compare against a matched control.

**Field note 2: The optional predicate is not recognized.** A Query Store plan ID alone does not prove an OPPO query variant. Inspect the actual Showplan XML for dispatcher and `PLAN PER VALUE` metadata. A query with multiple eligible optional predicates may still have a bounded set of variants.

**Practical check:** Review exact query text, parameter types and optional-predicate skipped reason event. Compare against a matched control.

**Field note 3: OPPO engaged but a different issue remains.** If a query uses different application parameter types, the implicit conversion may dominate regardless of OPPO. Matching `nvarchar` parameter types to a `varchar` index key needs controlled comparison and sometimes an application fix.

**Practical check:** Inspect dispatcher/variants, actual reads, estimates and competing waits. Compare against a matched control.

**Field note 4: A rewrite offers a more stable plan.** The `DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION` hint is for controlled A/B testing and targeted compatibility needs. Do not add it as a universal troubleshooting “fix” or disable the feature to quiet one warning.

**Practical check:** Replay selective and unfiltered cases with distinct typed statements and compare correctness and p95. Compare against a matched control.

**Field note 5: Compatibility or database-scoped OPPO option is not eligible.** The correct alternative for an ineligible statement may be explicit dynamic SQL with strongly typed `sp_executesql`, separate query branches, or a query rewrite. Parameterize the values; do not concatenate user input into executable SQL.

**Practical check:** Check compatibility level 170 and the scoped option value. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Obtain the exact optional predicate, compiled parameter types and a representative `NULL` plus non-`NULL` request. Capture both the service build and database compatibility, and ask the developer whether a query rewrite, query hint or ORM-generated `COALESCE` was introduced. Keep the SQL text private until sanitized.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Check OPPO and PSP database-scoped options

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 05 — CHECK OPPO AND PSP DATABASE-SCOPED OPTIONS */
SELECT name,value
FROM sys.database_scoped_configurations
WHERE name IN ('OPTIONAL_PARAMETER_OPTIMIZATION',
               'PARAMETER_SENSITIVE_PLAN_OPTIMIZATION');
```

**How to read the output:** OPPO requires level 170 and option ON. PSP and OPPO can both be considered; distinguish their skip reasons. 

#### SQL Script 06 — Discover OPPO skipped-reason map values

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 06 — DISCOVER OPPO SKIPPED-REASON MAP VALUES */
SELECT map_key,map_value
FROM sys.dm_xe_map_values
WHERE name='opo_skipped_reason_enum'
ORDER BY map_key;
```

**How to read the output:** Map the integer skip reason emitted on the same build; an empty result needs feature/version validation. 

#### SQL Script 07 — Find OPPO-related XE event metadata

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 07 — FIND OPPO-RELATED XE EVENT METADATA */
SELECT name,description
FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('optional_parameter_optimization_skipped_reason',
               'query_with_optional_parameter_predicate');
```

**How to read the output:** Event presence allows a narrowly filtered XE session to test actual eligibility; session creation changes state and is deliberately not run here. 

#### SQL Script 08 — Find variants in a selected Query Store plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 08 — FIND VARIANTS IN A SELECTED QUERY STORE PLAN */
DECLARE @QueryId bigint=0; -- replace; run only for proven query ID
SELECT plan_id,query_id,LEFT(CONVERT(nvarchar(max),query_plan),6000) AS plan_excerpt
FROM sys.query_store_plan
WHERE query_id=@QueryId ORDER BY plan_id DESC;
```

**How to read the output:** Look for dispatcher and `PLAN PER VALUE` metadata including optional_predicate. Strings in plan XML must be validated against actual plans. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Review exact SQL and parameterized query text

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 09 — REVIEW EXACT SQL AND PARAMETERIZED QUERY TEXT */
DECLARE @QueryId bigint=0;
SELECT q.query_id,q.query_hash,qt.query_sql_text
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON qt.query_text_id=q.query_text_id
WHERE q.query_id=@QueryId;
```

**How to read the output:** A null-aware predicate must be inspected exactly. Redact sensitive literals before exporting. 

#### SQL Script 10 — Compare all known plan variants for the affected statement

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 10 — COMPARE ALL KNOWN PLAN VARIANTS FOR THE AFFECTED STATEMENT */
DECLARE @QueryId bigint=0; -- replace with confirmed Query Store ID
SELECT p.plan_id,p.is_parallel_plan,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_logical_io_reads*rs.count_executions)*1.0/
       NULLIF(SUM(rs.count_executions),0) AS decimal(18,1)) AS avg_reads
FROM sys.query_store_plan p
JOIN sys.query_store_runtime_stats rs ON rs.plan_id=p.plan_id
WHERE p.query_id=@QueryId
GROUP BY p.plan_id,p.is_parallel_plan ORDER BY avg_reads DESC;
```

**How to read the output:** Read count differences by plan ID complement OPPO dispatcher XML; do not infer variants from IDs alone. 

#### SQL Script 11 — Check whether search requests are instead blocked

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 11 — CHECK WHETHER SEARCH REQUESTS ARE INSTEAD BLOCKED */
SELECT session_id, blocking_session_id, wait_type,wait_time,
       total_elapsed_time,logical_reads
FROM sys.dm_exec_requests
WHERE database_id=DB_ID() AND session_id<>@@SPID
  AND (blocking_session_id<>0 OR wait_type LIKE 'LCK_M%')
ORDER BY wait_time DESC;
```

**How to read the output:** Lock waits can make both OPPO variant plans appear slow without an OPPO defect. 

#### SQL Script 12 — Inspect Query Store hints potentially disabling OPPO

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 092 / SCRIPT 12 — INSPECT QUERY STORE HINTS POTENTIALLY DISABLING OPPO */
/* Query Store hints are database scoped; may not exist on older platforms. */
SELECT TOP (30) query_id, query_hint_text,
       last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_id;
```

**How to read the output:** The DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION hint may explain why the feature did not engage. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| DB compatibility 170 and OPPO setting ON | Prerequisites confirmed; not an eligibility verdict |
| No `optional_predicate` in the inspected dispatcher XML | Investigate skip reason or rewritten predicate shape |
| Typed separate-branch staging query reduces selective reads | An explicit rewrite may be safer than waiting for a variant |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Compatibility or database-scoped OPPO option is not eligible | Check compatibility level 170 and the scoped option value. |
| The optional predicate is not recognized | Review exact query text, parameter types and optional-predicate skipped reason event. |
| OPPO engaged but a different issue remains | Inspect dispatcher/variants, actual reads, estimates and competing waits. |
| A rewrite offers a more stable plan | Replay selective and unfiltered cases with distinct typed statements and compare correctness and p95. |

**Investigation branch 1 — Compatibility or database-scoped OPPO option is not eligible.** Check compatibility level 170 and the scoped option value. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — The optional predicate is not recognized.** Review exact query text, parameter types and optional-predicate skipped reason event. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — OPPO engaged but a different issue remains.** Inspect dispatcher/variants, actual reads, estimates and competing waits. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — A rewrite offers a more stable plan.** Replay selective and unfiltered cases with distinct typed statements and compare correctness and p95. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** compatibility or database-scoped oppo option is not eligible **→ THEN** Check compatibility level 170 and the scoped option value. The change branch stays closed until that evidence is corroborated.
- **IF** the optional predicate is not recognized **→ THEN** Review exact query text, parameter types and optional-predicate skipped reason event. The change branch stays closed until that evidence is corroborated.
- **IF** oppo engaged but a different issue remains **→ THEN** Inspect dispatcher/variants, actual reads, estimates and competing waits. The change branch stays closed until that evidence is corroborated.
- **IF** a rewrite offers a more stable plan **→ THEN** Replay selective and unfiltered cases with distinct typed statements and compare correctness and p95. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

For a proven offending search endpoint, reduce unbounded request size or switch to a previously tested separate-code-path implementation. A targeted Query Store hint or procedure rollback may contain risk, with approval and the original SQL preserved.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 092 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- ONLY in disposable/staging test and after prerequisite check:
-- ALTER DATABASE SCOPED CONFIGURATION SET OPTIONAL_PARAMETER_OPTIMIZATION = OFF;
-- Re-test exact parameter set and capture plans/latency.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Make optional search semantics explicit and stable: match parameter data types, avoid wrapping indexed columns, use separate typed query shapes when appropriate, and prove each result shape returns exactly the intended rows. Keep OPPO enabled if it helps eligible statements; do not build architecture around guaranteed variant creation.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 092 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Restore prior ON state only if ON was recorded originally:
-- ALTER DATABASE SCOPED CONFIGURATION SET OPTIONAL_PARAMETER_OPTIMIZATION = ON;
-- Alternative: deploy reviewed, typed IF/ELSE or sp_executesql query shapes.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Search p95, selective customer | 110 ms | 4.2 s | 130 ms |
| Search p95, all customers | 1.8 s | 2.1 s | 1.9 s |
| Reads, selective call | 900 | 290,000 | 1,100 |
| Timed-out requests/hour | 0 | 43 | 1 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

Using a disposable database with a representative indexed customer table, run an optional predicate with null and non-null typed parameters. Capture plan XML and Query Store before and after disabling OPPO **in staging only**. Repeat with a separate branched statement and compare p95 and result parity.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **compatibility or database-scoped oppo option is not eligible** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Optional Parameter Plan Optimization Does Not Engage**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | An optional search parameter still produces one compromise plan despite compatibility level 170 and seemingly enabled OPPO. |
| Scope | `SQL25,DB`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Compatibility or database-scoped OPPO option is not eligible? |
| Second hypothesis | The optional predicate is not recognized? |
| Containment | For a proven offending search endpoint, reduce unbounded request size or switch to a previously tested separate-code-path implementation. A targeted Query Store hint or procedure rollback may contain risk, with approval and the original SQL preserved. |
| Permanent path | Make optional search semantics explicit and stable: match parameter data types, avoid wrapping indexed columns, use separate typed query shapes when appropriate, and prove each result shape returns exactly the intended rows. Keep OPPO enabled if it helps eligible statements; do not build architecture around guaranteed variant creation. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 023, Case 025, Case 029, Case 093. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: OPPO eligibility](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 093 — Parameter Sensitive Plan Optimization Is Ineffective {#case-093}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `H` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL,VM,DB,MI` — SQL: SQL Server installed on-premises; VM: SQL Server on Azure Virtual Machines; DB: Azure SQL Database; MI: Azure SQL Managed Instance  
**Observed symptom:** Large and small customer parameter shapes continue to share inefficient behavior despite PSP optimization being available.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

A wholesale order-history procedure serves 98% small accounts and a few enormous resellers. On a small account it should perform an indexed seek; on a reseller with 3 million rows a scan or hash join may be better. The team raises the database to compatibility level 160 and expects Parameter Sensitive Plan optimization to eliminate the “one plan fits nobody” problem. Query Store still shows volatile latency. The on-call DBA asks whether the compiled statement is eligible, whether the value distribution is visible in statistics, and whether PSP variants actually exist, rather than treating the name of a feature as evidence it worked.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Small-account p95 | 90 ms | 2.6 s | 120 ms |
| Large-account p95 | 1.7 s | 9.4 s | 2.0 s |
| Small-account reads | 600 | 170,000 | 850 |
| Business orders/min | 3,400 | 2,850 | 3,300 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

PSP optimization can use a dispatcher plan and multiple query variants for eligible parameter-sensitive equality predicates. It begins at compatibility level 160 in SQL Server 2022 and supported managed services, with additional SQL Server 2025 improvements at level 170. It does not optimize every skewed query, every range predicate, or every statement shape. Values must matter to plan choice and be represented well enough in statistics. PSP variant evidence comes from dispatcher/Showplan details and Query Store, not merely from seeing the feature configuration set to ON.

**Current platform boundary:** SQL Server 2022+ supports PSP at compatibility level 160, with enhancements at 170 in SQL Server 2025. Azure Managed Instance availability can depend on update policy. Verify the installed engine, database compatibility and `PARAMETER_SENSITIVE_PLAN_OPTIMIZATION` setting before comparing plans.

**Two tenant populations:** Typical customers and unusually large customers can require different join and access strategies. An aggregate average can favor one segment and harm the other. Validate p95 separately for both groups, and confirm all resulting rows are identical for equivalent requests.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: PSP was skipped due to ineligible statement/setting.** A range predicate on a continuously growing timestamp does not necessarily qualify for the same PSP optimization as an eligible equality predicate. Ask whether the predicate and plan-choice skew fall within the supported feature, then try a more suitable access path if not.

**Practical check:** Verify option, compatibility and `parameter_sensitive_plan_optimization_skipped_reason` where available. Compare against a matched control.

**Field note 2: Dispatcher exists but variants still scan excessively.** A dispatcher plan can exist but be ineffective because every variant has a bad index, residual predicate or huge key lookup. Inspect logical reads and operators for every variant, not just count how many plans exist.

**Practical check:** Compare each variant actual plan, rows, reads and memory grant. Compare against a matched control.

**Field note 3: Statistics hide important customer skew.** Mixing query text versions or SET options can fragment Query Store history. A developer who pastes a literal into SSMS may not reproduce the application parameterization. Use typed `sp_executesql` with the same parameter values and settings as the application.

**Practical check:** Inspect relevant histogram and statistics update time. Compare against a matched control.

**Field note 4: Parameterization or implicit conversion changes the access path.** A forced plan or explicit hint can interact with the optimizer and feedback features. Document the preexisting hints and forced-plan state before evaluating PSP. Temporarily force a plan only with an approved staged rollback.

**Practical check:** Test strongly typed application-equivalent parameters for small and large customers. Compare against a matched control.

**Field note 5: PSP was skipped due to ineligible statement/setting.** If a large reseller must fetch millions of rows, the right solution may involve pagination, batch reporting or data access redesign rather than plan variants. A new query plan cannot make all requested work disappear.

**Practical check:** Verify option, compatibility and `parameter_sensitive_plan_optimization_skipped_reason` where available. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Separate high-value/low-volume reseller accounts from typical tenants. Capture histogram shape and parameter frequency. A mean query duration across all customers will underweight a few large customers who generate the cost. Do not confuse PSP with OPPO: the former addresses value skew; the latter addresses optional-predicate states.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Check PSP configuration and database compatibility

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 05 — CHECK PSP CONFIGURATION AND DATABASE COMPATIBILITY */
SELECT d.name,d.compatibility_level,c.name AS setting,c.value
FROM sys.databases d
CROSS JOIN sys.database_scoped_configurations c
WHERE d.database_id=DB_ID()
  AND c.name='PARAMETER_SENSITIVE_PLAN_OPTIMIZATION';
```

**How to read the output:** PSP requires compatibility 160+, even when the configuration value appears enabled. 

#### SQL Script 06 — Find PSP skipped reason enumeration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 06 — FIND PSP SKIPPED REASON ENUMERATION */
SELECT map_key,map_value
FROM sys.dm_xe_map_values
WHERE name='psp_skipped_reason_enum'
ORDER BY map_key;
```

**How to read the output:** Check supported event/enum metadata and record the build; not every statement is eligible. 

#### SQL Script 07 — Find PSP XE event availability

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 07 — FIND PSP XE EVENT AVAILABILITY */
SELECT name,description FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('parameter_sensitive_plan_optimization_skipped_reason',
              'query_with_parameter_sensitivity');
```

**How to read the output:** A narrowed staging XE trace may establish why a particular statement was skipped. 

#### SQL Script 08 — Inspect multiple plans for an affected query ID

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 08 — INSPECT MULTIPLE PLANS FOR AN AFFECTED QUERY ID */
/* Pick the query_id of the affected statement; zero is a safe placeholder. */
DECLARE @QueryId bigint=0;
SELECT plan_id,query_id, is_forced_plan, force_failure_count,
       last_force_failure_reason_desc, last_compile_start_time,
       count_compiles, query_plan
FROM sys.query_store_plan
WHERE query_id=@QueryId
ORDER BY last_compile_start_time DESC;
```

**How to read the output:** PSP evidence includes dispatcher and variant plan details, not just count of plan IDs. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Read exact Query Store statement

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 09 — READ EXACT QUERY STORE STATEMENT */
DECLARE @QueryId bigint=0;
SELECT q.query_id,q.query_hash,qt.query_sql_text
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id=qt.query_text_id
WHERE q.query_id=@QueryId;
```

**How to read the output:** Look for eligible equality predicates, typed parameters and residual conversions. 

#### SQL Script 10 — Inspect candidate key distribution metadata

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 10 — INSPECT CANDIDATE KEY DISTRIBUTION METADATA */
/* Current database; no UPDATE STATISTICS. */
SELECT TOP (30) OBJECT_SCHEMA_NAME(s.object_id) AS schema_name,
       OBJECT_NAME(s.object_id) AS table_name, s.name AS stats_name,
       p.last_updated, p.rows, p.rows_sampled,p.modification_counter
FROM sys.stats s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) p
WHERE s.object_id>0 AND OBJECTPROPERTY(s.object_id,'IsUserTable')=1
ORDER BY p.modification_counter DESC;
```

**How to read the output:** A single average cardinality estimate can hide important tenant skew. 

#### SQL Script 11 — Review query-hint conflicts

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 11 — REVIEW QUERY-HINT CONFLICTS */
/* Query Store hints are database scoped; may not exist on older platforms. */
SELECT TOP (30) query_id, query_hint_text,
       last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_id;
```

**How to read the output:** A forced shape or hint may dominate PSP behavior. 

#### SQL Script 12 — Review plan metadata for a confirmed skewed query

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 093 / SCRIPT 12 — REVIEW PLAN METADATA FOR A CONFIRMED SKEWED QUERY */
DECLARE @QueryId bigint=0;
SELECT query_id,plan_id,plan_group_id,
       compatibility_level,is_parallel_plan,query_plan_hash,
       last_execution_time
FROM sys.query_store_plan
WHERE query_id=@QueryId ORDER BY last_execution_time DESC;
```

**How to read the output:** A dispatcher/variant family requires XML inspection and eligibility evidence, not merely plan-group counts. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| Small tenant and large tenant share one scan-heavy plan | Parameter sensitivity or poor index is plausible |
| PSP skipped reason identifies an unsupported predicate | Do not claim a dispatcher malfunction |
| Separate typed search paths pass result parity for both tenants | A durable query-design alternative merits deployment testing |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| PSP was skipped due to ineligible statement/setting | Verify option, compatibility and `parameter_sensitive_plan_optimization_skipped_reason` where available. |
| Dispatcher exists but variants still scan excessively | Compare each variant actual plan, rows, reads and memory grant. |
| Statistics hide important customer skew | Inspect relevant histogram and statistics update time. |
| Parameterization or implicit conversion changes the access path | Test strongly typed application-equivalent parameters for small and large customers. |

**Investigation branch 1 — PSP was skipped due to ineligible statement/setting.** Verify option, compatibility and `parameter_sensitive_plan_optimization_skipped_reason` where available. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Dispatcher exists but variants still scan excessively.** Compare each variant actual plan, rows, reads and memory grant. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Statistics hide important customer skew.** Inspect relevant histogram and statistics update time. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — Parameterization or implicit conversion changes the access path.** Test strongly typed application-equivalent parameters for small and large customers. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** psp was skipped due to ineligible statement/setting **→ THEN** Verify option, compatibility and `parameter_sensitive_plan_optimization_skipped_reason` where available. The change branch stays closed until that evidence is corroborated.
- **IF** dispatcher exists but variants still scan excessively **→ THEN** Compare each variant actual plan, rows, reads and memory grant. The change branch stays closed until that evidence is corroborated.
- **IF** statistics hide important customer skew **→ THEN** Inspect relevant histogram and statistics update time. The change branch stays closed until that evidence is corroborated.
- **IF** parameterization or implicit conversion changes the access path **→ THEN** Test strongly typed application-equivalent parameters for small and large customers. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Protect the high-volume application path with throttled heavy-tenant reporting or a verified short-term query-specific plan/hint. Preserve both small-account and large-account SLAs and the original plan metadata.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 093 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- Narrowly scoped temporary plan containment after both parameter shapes pass:
-- EXEC sys.sp_query_store_force_plan @query_id=<reviewed_id>, @plan_id=<reviewed_id>;
-- Avoid globally disabling PSP to fix a single query.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Correct statistics, types, predicates and index design, then use appropriate query shapes or PSP variants; consider splitting out reporting tenants if business volume requires it. Revalidate small/medium/large shapes after the change and each major data growth cycle.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 093 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- After validated data/index/query correction, remove forced plan:
-- EXEC sys.sp_query_store_unforce_plan @query_id=<reviewed_id>, @plan_id=<reviewed_id>;
-- Keep PARAMETER_SENSITIVE_PLAN_OPTIMIZATION in its approved prior state.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Small-account p95 | 90 ms | 2.6 s | 120 ms |
| Large-account p95 | 1.7 s | 9.4 s | 2.0 s |
| Small-account reads | 600 | 170,000 | 850 |
| Business orders/min | 3,400 | 2,850 | 3,300 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

On a disposable skewed table, compare typed equality seeks for small and large values under compatible engine/level. Record plan XML and Query Store. Experiment with partitioning the queries by business intent when PSP is not effective, and prove parity.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **psp was skipped due to ineligible statement/setting** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Parameter Sensitive Plan Optimization Is Ineffective**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | Large and small customer parameter shapes continue to share inefficient behavior despite PSP optimization being available. |
| Scope | `SQL,VM,DB,MI`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | PSP was skipped due to ineligible statement/setting? |
| Second hypothesis | Dispatcher exists but variants still scan excessively? |
| Containment | Protect the high-volume application path with throttled heavy-tenant reporting or a verified short-term query-specific plan/hint. Preserve both small-account and large-account SLAs and the original plan metadata. |
| Permanent path | Correct statistics, types, predicates and index design, then use appropriate query shapes or PSP variants; consider splitting out reporting tenants if business volume requires it. Revalidate small/medium/large shapes after the change and each major data growth cycle. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 002, Case 025, Case 026, Case 092. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: PSP optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 094 — Optimized Locking Is Disabled or Misconfigured {#case-094}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL25,DB,MI` — SQL25: SQL Server 2025 (17.x) only for the stated 2025 feature; DB: Azure SQL Database; MI: Azure SQL Managed Instance  
**Observed symptom:** Unexpected blocking or lock-memory pressure persists after the team assumes optimized locking is active.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

A high-volume fulfillment system moves to SQL Server 2025. Update transactions still accumulate many row/key locks and can block order modifications for seconds. A consultant says optimized locking should have fixed all blocking; an engineer suggests disabling transaction isolation safeguards to get more throughput. The DBA checks whether optimized locking is enabled for the actual database, whether Accelerated Database Recovery is on, and whether RCSI permits Lock After Qualification. They then inspect the statements for locking hints and high isolation levels. Some of the observed blocking is a genuine hot-row update that no lock optimization can eliminate.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Order update p95 | 170 ms | 2.9 s | 230 ms |
| Blocked updates at peak | 2 | 112 | 8 |
| Lock memory / sampled MB | 140 | 1,300 | 310 |
| Successful orders/min | 2,900 | 1,620 | 2,730 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

Optimized locking uses transaction ID (TID) locking and, when prerequisites and query eligibility allow, Lock After Qualification (LAQ). SQL Server 2025 supports the feature but leaves it off by default for new databases; Azure SQL Database enables it, while Managed Instance availability and default state depend on its update policy. ADR must be enabled before optimized locking on SQL Server 2025. RCSI enables LAQ benefits under read committed, but optimized locking may still help through TID locking when LAQ does not apply. It does not remove incompatible concurrent updates to the same row, schema locks, or all deadlocks.

**Current platform boundary:** For SQL Server 2025 use `DATABASEPROPERTYEX(DB_NAME(),IsOptimizedLockingOn)` or version-appropriate `sys.databases` metadata. Validate the precise MI update policy and whether the property returns NULL on unsupported environments. LAQ needs RCSI and a qualifying DML plan.

**Two locking mechanisms:** TID locking reduces the lifetime/number of data locks; LAQ may avoid locking before predicate qualification under RCSI. Neither makes conflicting writes to one row simultaneous, and neither changes the purpose of schema locks or business transaction atomicity.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Optimized locking is not available or enabled.** Do not equate enabled optimized locking with enabled LAQ for every statement. `UPDLOCK`, `HOLDLOCK`, stronger isolation or specific plan shapes can prevent LAQ on individual operators. Analyze the actual SQL and hints.

**Practical check:** Check engine/product/update policy, database property and ADR/RCSI options. Compare against a matched control.

**Field note 2: LAQ is ineligible for this statement.** If an order-count row is updated by 500 concurrent sessions, serialization may be inherent to the data model. Split counters or use a queue/outbox with tested correctness; toggling optimized locking is not a magic substitute for removing a hot key.

**Practical check:** Review hints, isolation level, predicate and plan restrictions. Compare against a matched control.

**Field note 3: Remaining waits are genuine same-row conflicts.** RCSI changes read behavior and has version-store consequences. Do not enable it instantly in production simply to turn on LAQ. Test consistency assumptions, tempdb or persistent-version-store capacity, and application transaction semantics.

**Practical check:** Correlate exact key and transaction duration with active blocking and app traces. Compare against a matched control.

**Field note 4: The root cause is a different wait class.** Avoid uncontrolled `KILL` or disabling constraints. Capture blocker transaction ownership and row patterns first. A shorter transaction can reduce contention without modifying engine-wide locking policy.

**Practical check:** Check latch, worker, log, CPU and application queuing before a locking change. Compare against a matched control.

**Field note 5: Optimized locking is not available or enabled.** The correct closure includes financial correctness and inventory invariants. Lower lock count is not a pass if two orders can deduct the same last item or a retry causes duplicate updates.

**Practical check:** Check engine/product/update policy, database property and ADR/RCSI options. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Read the database’s optimized-locking, ADR and RCSI state without altering them. Ask the developer for all locking hints, transaction isolation, transaction durations and exact conflicting keys. A blocking chain may arise from schema locks, hot-row writes or business logic even if optimized locking is working correctly.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Check optimized-locking database property

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 05 — CHECK OPTIMIZED-LOCKING DATABASE PROPERTY */
/* Returns 0/1 when supported; NULL on unsupported platforms. */
SELECT DB_NAME() AS database_name,
 DATABASEPROPERTYEX(DB_NAME(),'IsOptimizedLockingOn') AS optimized_locking_enabled;
```

**How to read the output:** On SQL Server 2025 this can be OFF by default; an unsupported service can report NULL. 

#### SQL Script 06 — Read ADR and RCSI settings

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 06 — READ ADR AND RCSI SETTINGS */
SELECT name,is_accelerated_database_recovery_on,
       is_read_committed_snapshot_on
FROM sys.databases WHERE database_id=DB_ID();
```

**How to read the output:** ADR is required for boxed 2025 optimized locking; RCSI enables LAQ benefits for eligible read committed statements. 

#### SQL Script 07 — Inspect live lock inventory for current DB

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 07 — INSPECT LIVE LOCK INVENTORY FOR CURRENT DB */
SELECT TOP (80) request_session_id,resource_type,request_mode,
       request_status,resource_description
FROM sys.dm_tran_locks
WHERE resource_database_id=DB_ID()
ORDER BY request_session_id,resource_type;
```

**How to read the output:** Lock count/type is only a sample; row/key identity and conflict duration matter more than count. 

#### SQL Script 08 — Inspect live blockers and waiters

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 08 — INSPECT LIVE BLOCKERS AND WAITERS */
/* Read-only snapshot; interpret with isolation level and optimistic locking. */
SELECT r.session_id, r.blocking_session_id, r.wait_type,
       r.wait_time AS wait_ms, r.total_elapsed_time AS elapsed_ms,
       r.command
FROM sys.dm_exec_requests r
WHERE r.database_id=DB_ID() AND
      (r.blocking_session_id<>0 OR r.wait_type LIKE 'LCK%')
ORDER BY r.wait_time DESC;
```

**How to read the output:** A genuine hot row still blocks a conflicting update under optimized locking. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Inspect isolation levels of active sessions

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 09 — INSPECT ISOLATION LEVELS OF ACTIVE SESSIONS */
SELECT s.session_id,s.transaction_isolation_level,s.status,
       s.open_transaction_count,r.wait_type,r.blocking_session_id
FROM sys.dm_exec_sessions s
LEFT JOIN sys.dm_exec_requests r ON r.session_id=s.session_id
WHERE s.is_user_process=1
ORDER BY s.open_transaction_count DESC;
```

**How to read the output:** A stronger session isolation level or application locking hints may limit LAQ. 

#### SQL Script 10 — Check LAQ-related feedback only where supported

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 10 — CHECK LAQ-RELATED FEEDBACK ONLY WHERE SUPPORTED */
/* Optional on supported versions: feature_id/desc changes with platform. */
SELECT TOP (20) plan_id,feature_desc,state_desc,last_updated_time
FROM sys.query_store_plan_feedback
WHERE feature_desc='LAQ Feedback'
ORDER BY last_updated_time DESC;
```

**How to read the output:** No LAQ feedback row does not prove LAQ never ran. Inspect supported diagnostics and statement plan. 

#### SQL Script 11 — Measure object-level waits carefully

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 11 — MEASURE OBJECT-LEVEL WAITS CAREFULLY */
/* Query Store category totals are interval aggregated; focus on chosen plan IDs. */
SELECT TOP (30) w.plan_id, w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS wait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
GROUP BY w.plan_id,w.wait_category_desc
ORDER BY wait_ms DESC;
```

**How to read the output:** Wait changes should track user transactions, not merely fall after traffic declines. 

#### SQL Script 12 — Inspect open transaction age behind blocking

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 094 / SCRIPT 12 — INSPECT OPEN TRANSACTION AGE BEHIND BLOCKING */
SELECT TOP (30) st.session_id,at.name AS transaction_name,
       at.transaction_begin_time,at.transaction_state,
       s.open_transaction_count,s.status
FROM sys.dm_tran_session_transactions st
JOIN sys.dm_tran_active_transactions at ON at.transaction_id=st.transaction_id
JOIN sys.dm_exec_sessions s ON s.session_id=st.session_id
WHERE s.is_user_process=1
ORDER BY at.transaction_begin_time;
```

**How to read the output:** Long open transactions still explain blocking even if optimized locking is active. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| IsOptimizedLockingOn = 0 on SQL Server 2025 | The database has not enabled the option |
| ADR ON but RCSI OFF | TID benefits possible after enable, LAQ not available without RCSI |
| Hot counter key remains blocked even in staging with feature ON | An inherent conflicting-write hotspot needs an application redesign |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Optimized locking is not available or enabled | Check engine/product/update policy, database property and ADR/RCSI options. |
| LAQ is ineligible for this statement | Review hints, isolation level, predicate and plan restrictions. |
| Remaining waits are genuine same-row conflicts | Correlate exact key and transaction duration with active blocking and app traces. |
| The root cause is a different wait class | Check latch, worker, log, CPU and application queuing before a locking change. |

**Investigation branch 1 — Optimized locking is not available or enabled.** Check engine/product/update policy, database property and ADR/RCSI options. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — LAQ is ineligible for this statement.** Review hints, isolation level, predicate and plan restrictions. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Remaining waits are genuine same-row conflicts.** Correlate exact key and transaction duration with active blocking and app traces. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — The root cause is a different wait class.** Check latch, worker, log, CPU and application queuing before a locking change. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** optimized locking is not available or enabled **→ THEN** Check engine/product/update policy, database property and ADR/RCSI options. The change branch stays closed until that evidence is corroborated.
- **IF** laq is ineligible for this statement **→ THEN** Review hints, isolation level, predicate and plan restrictions. The change branch stays closed until that evidence is corroborated.
- **IF** remaining waits are genuine same-row conflicts **→ THEN** Correlate exact key and transaction duration with active blocking and app traces. The change branch stays closed until that evidence is corroborated.
- **IF** the root cause is a different wait class **→ THEN** Check latch, worker, log, CPU and application queuing before a locking change. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Reduce concurrency hitting the identified hot update, shorten transaction scope and cap retries; change no isolation setting without transactional correctness approval. Evaluate enabling optimized locking only on supported databases after ADR and rollback planning.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 094 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- SQL Server 2025 ONLY: reviewed database-level change; ADR prerequisite.
-- ALTER DATABASE CURRENT SET ACCELERATED_DATABASE_RECOVERY = ON;
-- ALTER DATABASE CURRENT SET OPTIMIZED_LOCKING = ON;
-- Do not toggle RCSI without dedicated transactional semantics test.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Enable only supported features under change control, remove unnecessary locking hints, verify read consistency, and redesign hot-row workflows if required. Keep RCSI/ADR prerequisites and LAQ eligibility in the release checklist.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 094 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- SQL Server 2025 ONLY: rollback to the recorded previous state:
-- ALTER DATABASE CURRENT SET OPTIMIZED_LOCKING = OFF;
-- If ADR was previously OFF, plan ADR reversion separately and only after checking dependencies.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Order update p95 | 170 ms | 2.9 s | 230 ms |
| Blocked updates at peak | 2 | 112 | 8 |
| Lock memory / sampled MB | 140 | 1,300 | 310 |
| Successful orders/min | 2,900 | 1,620 | 2,730 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

Create two test sessions in a disposable SQL Server 2025 database with ADR; compare supported lock behavior and blockers under controlled transactions. Repeat with RCSI and without conflicting hints. Demonstrate a same-row update still serializes even when optimized locking is enabled.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **optimized locking is not available or enabled** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Optimized Locking Is Disabled or Misconfigured**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | Unexpected blocking or lock-memory pressure persists after the team assumes optimized locking is active. |
| Scope | `SQL25,DB,MI`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Optimized locking is not available or enabled? |
| Second hypothesis | LAQ is ineligible for this statement? |
| Containment | Reduce concurrency hitting the identified hot update, shorten transaction scope and cap retries; change no isolation setting without transactional correctness approval. Evaluate enabling optimized locking only on supported databases after ADR and rollback planning. |
| Permanent path | Enable only supported features under change control, remove unnecessary locking hints, verify read consistency, and redesign hot-row workflows if required. Keep RCSI/ADR prerequisites and LAQ eligibility in the release checklist. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 031, Case 034, Case 035, Case 040, Case 039. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: optimized locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 095 — Dynamic SQL Compilation Storms Reduce Throughput {#case-095}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL25` — SQL25: SQL Server 2025 (17.x) only for the stated 2025 feature  
**Observed symptom:** An application release generates large numbers of distinct dynamic SQL statements, increasing compilations and CPU while useful work declines.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

A SQL Server 2025 inventory service deploys a new reporting filter builder. The programmer builds SQL by concatenating literal category IDs, date windows and optional sorts into the statement text. By noon, SQL compilations per second increase sharply and tens of thousands of single-use prepared or ad hoc plans appear. The team first blames SQL Server 2025, but the DBA compares release versions and identifies the changed SQL generator. Parameterization is promising; however, some dynamically assembled *identifiers* and genuinely different shapes need separate validation, and parameter-sensitive plans remain a possibility.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 420 ms | 5.6 s | 530 ms |
| SQL compilations/sec | 110 | 2,300 | 190 |
| Ad hoc single-use MB | 120 | 2,750 | 240 |
| Completed reports/min | 620 | 310 | 600 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

Dynamic SQL does not necessarily imply poor performance. `sp_executesql` can reuse compiled plans when statement text and strongly typed parameter definitions remain stable. Literal interpolation creates distinct cache keys and can drive compilation CPU and memory use. A static stored procedure is not automatically faster, and literal-specific plans can sometimes help when skew is extreme. The DBA must measure compilation overhead and plan-cache footprint, then choose explicit templates and typed parameters while preserving safe handling of identifiers.

**Current platform boundary:** Case targets SQL Server 2025 engine; the general phenomenon and remedies also exist on earlier releases, but the book intentionally scopes this chapter to the SQL25 estate and its newer optimizer/plan governance environment.

**Two resource footprints:** Cache memory is the retained cost of many plans; compilation CPU is the repeated work producing them. Enabling ad hoc cache stubs may address memory without addressing CPU. Measure them separately and do not clear global caches to manufacture a short-lived “fix.”

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Distinct literals create one plan per execution.** Do not use a single `SQL Compilations/sec` performance counter row as a live rate. Sample two snapshots over a known interval and compute the delta. Pair the rate with batch-request rate and CPU/p95 before declaring a compile storm.

**Practical check:** Group ad hoc single-use plans, inspect statement families and compare release traces. Compare against a matched control.

**Field note 2: Application call count increased, not uniqueness.** Single-use plans can reflect a genuine workload with many query shapes. Inspect the largest normalized families and statement patterns, not merely the count of plans. `optimize for ad hoc workloads` reduces initial cached plan footprint but does not fix repeated compilation CPU by itself.

**Practical check:** Compare API requests and SQL statements per business transaction. Compare against a matched control.

**Field note 3: Compilation cost is not actually the dominant CPU cost.** Parameterize *values*, but never assume an identifier can be passed as a query parameter. If a dynamic ORDER BY or column name is required, validate it against an explicit allow-list and use `QUOTENAME` appropriately, not raw user text.

**Practical check:** Correlate compile rate, total CPU and top worker-time statements. Compare against a matched control.

**Field note 4: Parameter reuse fixes compile CPU but harms skewed tenants.** A plan reuse improvement can uncover parameter-sensitive regressions. Re-test small, typical and heavy customer values and the writes performed by the feature. Correctness and p95 matter more than a pretty cache graph.

**Practical check:** Replay typed values across skewed distributions and compare p95/plan behavior. Compare against a matched control.

**Field note 5: Distinct literals create one plan per execution.** Avoid `DBCC FREEPROCCACHE` during an incident: it destroys useful evidence and may trigger a full-estate compilation surge. If the release must be rolled back, record query signatures, compile rate and plan-cache distribution first.

**Practical check:** Group ad hoc single-use plans, inspect statement families and compare release traces. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Pin the start of the compilation-rate change to one application release or connection. Ask the team for prepared-statement templates, executed SQL counts per report, allowed ORDER BY columns and examples of parameterized versus interpolated calls. Record plan-cache memory and batch requests per second on the same interval.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Inspect single-use ad hoc cache footprint

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 05 — INSPECT SINGLE-USE AD HOC CACHE FOOTPRINT */
SELECT objtype,usecounts,COUNT_BIG(*) AS plan_count,
 CAST(SUM(CAST(size_in_bytes AS bigint))/1048576.0 AS decimal(18,2)) AS cache_mb
FROM sys.dm_exec_cached_plans
WHERE objtype IN ('Adhoc','Prepared')
GROUP BY objtype,usecounts
ORDER BY cache_mb DESC;
```

**How to read the output:** Single-use cache pressure is evidence of many distinct compiled statements, but not a complete compile-CPU measurement. 

#### SQL Script 06 — Capture two interval samples of compilation counters

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 06 — CAPTURE TWO INTERVAL SAMPLES OF COMPILATION COUNTERS */
/* SQL Statistics counters are cumulative; compute true rates. */
DECLARE @t0 datetime2(3)=SYSUTCDATETIME();
DECLARE @comp0 bigint=0,@batch0 bigint=0;
SELECT @comp0=COALESCE(SUM(CASE WHEN counter_name='SQL Compilations/sec'
                                THEN cntr_value ELSE 0 END),0),
       @batch0=COALESCE(SUM(CASE WHEN counter_name='Batch Requests/sec'
                                 THEN cntr_value ELSE 0 END),0)
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:SQL Statistics'
  AND counter_name IN ('SQL Compilations/sec','Batch Requests/sec');
WAITFOR DELAY '00:00:05'; -- samples only; no permanent SQL state changed
SELECT CAST((SUM(CASE WHEN counter_name='SQL Compilations/sec'
                             THEN cntr_value ELSE 0 END)-@comp0)*1.0/
          NULLIF(DATEDIFF(millisecond,@t0,SYSUTCDATETIME())/1000.0,0)
          AS decimal(18,2)) AS compilations_per_sec,
       CAST((SUM(CASE WHEN counter_name='Batch Requests/sec'
                             THEN cntr_value ELSE 0 END)-@batch0)*1.0/
          NULLIF(DATEDIFF(millisecond,@t0,SYSUTCDATETIME())/1000.0,0)
          AS decimal(18,2)) AS batches_per_sec
FROM sys.dm_os_performance_counters
WHERE object_name LIKE '%:SQL Statistics'
  AND counter_name IN ('SQL Compilations/sec','Batch Requests/sec');
```

**How to read the output:** A rate needs two samples and the elapsed seconds, not a raw `cntr_value`. Validate object names and availability on your SQL instance. 

#### SQL Script 07 — Inspect top cached high-CPU statements

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 07 — INSPECT TOP CACHED HIGH-CPU STATEMENTS */
/* Server-scoped on boxed SQL/VM/MI; cache values reset on eviction/restart. */
SELECT TOP (20) qs.execution_count,qs.plan_generation_num,
       CAST(qs.total_worker_time/1000.0 AS decimal(18,2)) AS total_cpu_ms,
       CAST(qs.total_worker_time/NULLIF(qs.execution_count,0)/1000.0
           AS decimal(18,2)) AS cpu_ms_per_execution,
       LEFT(t.text,300) AS sql_excerpt
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) t
ORDER BY qs.total_worker_time DESC;
```

**How to read the output:** Top execution CPU is not the same as compile CPU; compare compilation rate and request throughput. 

#### SQL Script 08 — Read instance optimize-for-ad-hoc state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 08 — READ INSTANCE OPTIMIZE-FOR-AD-HOC STATE */
SELECT name,value_in_use
FROM sys.configurations
WHERE name='optimize for ad hoc workloads';
```

**How to read the output:** The setting affects initial cache footprint; it does not eliminate compilation itself. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Read Query Store compile frequency by plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 09 — READ QUERY STORE COMPILE FREQUENCY BY PLAN */
SELECT TOP (30) query_id,plan_id,count_compiles,
       avg_compile_duration,last_compile_start_time
FROM sys.query_store_plan ORDER BY count_compiles DESC;
```

**How to read the output:** Plan compilation metadata is historical and limited to Query Store retention; compare matched release windows. 

#### SQL Script 10 — Inspect statement families without printing full SQL

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 10 — INSPECT STATEMENT FAMILIES WITHOUT PRINTING FULL SQL */
SELECT TOP (20) qs.query_hash,COUNT(*) AS cached_statements,
 SUM(qs.execution_count) AS executions,
 CAST(SUM(qs.total_worker_time)/1000.0 AS decimal(18,2)) AS worker_ms
FROM sys.dm_exec_query_stats qs
GROUP BY qs.query_hash ORDER BY cached_statements DESC;
```

**How to read the output:** A large family of cached statements with one query hash is a lead; variations in template or parameterization must still be checked. 

#### SQL Script 11 — Inspect compilation-associated server waits

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 11 — INSPECT COMPILATION-ASSOCIATED SERVER WAITS */
SELECT wait_type,waiting_tasks_count,wait_time_ms,signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN ('RESOURCE_SEMAPHORE_QUERY_COMPILE',
                   'SOS_SCHEDULER_YIELD')
ORDER BY wait_time_ms DESC;
```

**How to read the output:** These lifetime wait counts are context only; correlate to compile-rate deltas and workload windows. 

#### SQL Script 12 — Read Query Store text of a chosen query safely

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 095 / SCRIPT 12 — READ QUERY STORE TEXT OF A CHOSEN QUERY SAFELY */
DECLARE @QueryId bigint=0;
SELECT q.query_id,LEFT(qt.query_sql_text,1000) AS sanitized_review_needed
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id=qt.query_text_id
WHERE q.query_id=@QueryId;
```

**How to read the output:** Never publish SQL literals from production without redaction and owner approval. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| Compilation delta jumps after report-builder release | Release-related template explosion is plausible |
| Single-use ad hoc cache increases by gigabytes | Memory impact accompanies the compilation pattern |
| Typed template replay improves compiles but rare tenants slow | Plan reuse alone is not enough: investigate parameter skew |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Distinct literals create one plan per execution | Group ad hoc single-use plans, inspect statement families and compare release traces. |
| Application call count increased, not uniqueness | Compare API requests and SQL statements per business transaction. |
| Compilation cost is not actually the dominant CPU cost | Correlate compile rate, total CPU and top worker-time statements. |
| Parameter reuse fixes compile CPU but harms skewed tenants | Replay typed values across skewed distributions and compare p95/plan behavior. |

**Investigation branch 1 — Distinct literals create one plan per execution.** Group ad hoc single-use plans, inspect statement families and compare release traces. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Application call count increased, not uniqueness.** Compare API requests and SQL statements per business transaction. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Compilation cost is not actually the dominant CPU cost.** Correlate compile rate, total CPU and top worker-time statements. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — Parameter reuse fixes compile CPU but harms skewed tenants.** Replay typed values across skewed distributions and compare p95/plan behavior. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** distinct literals create one plan per execution **→ THEN** Group ad hoc single-use plans, inspect statement families and compare release traces. The change branch stays closed until that evidence is corroborated.
- **IF** application call count increased, not uniqueness **→ THEN** Compare API requests and SQL statements per business transaction. The change branch stays closed until that evidence is corroborated.
- **IF** compilation cost is not actually the dominant cpu cost **→ THEN** Correlate compile rate, total CPU and top worker-time statements. The change branch stays closed until that evidence is corroborated.
- **IF** parameter reuse fixes compile cpu but harms skewed tenants **→ THEN** Replay typed values across skewed distributions and compare p95/plan behavior. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Throttle the new dynamic report endpoint or roll back its generator; use known safe code changes rather than cache-flushing shortcuts. An approved temporary ad hoc cache-stub option may reduce memory pressure, but compilation still needs correction.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 095 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- Trial a safe static template with strongly typed parameters in staging;
-- EXEC sys.sp_executesql N'SELECT ... WHERE CustomerId=@Id',
--  N'@Id int',@Id=<lab_id>;
-- Do NOT issue DBCC FREEPROCCACHE to treat one app endpoint.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Use a finite set of reviewed SQL templates with strongly typed `sp_executesql` parameters, separate genuinely different query shapes, reject untrusted identifiers, and add compile-rate/reuse tests to application CI.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 095 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Back out the report-generator release/feature flag if needed.
-- Restore any approved temporary instance cache policy to its recorded original value.
-- Keep identifier allow-lists and typed parameterization after regression testing.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 420 ms | 5.6 s | 530 ms |
| SQL compilations/sec | 110 | 2,300 | 190 |
| Ad hoc single-use MB | 120 | 2,750 | 240 |
| Completed reports/min | 620 | 310 | 600 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

Use a staging workload that submits 1,000 unique literal statements and the same number of typed `sp_executesql` calls. Compare plan-cache entries, compilation delta, p95 and CPU without clearing global caches; use a disposable SQL Server instance if cache isolation is required.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **distinct literals create one plan per execution** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Dynamic SQL Compilation Storms Reduce Throughput**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | An application release generates large numbers of distinct dynamic SQL statements, increasing compilations and CPU while useful work declines. |
| Scope | `SQL25`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Distinct literals create one plan per execution? |
| Second hypothesis | Application call count increased, not uniqueness? |
| Containment | Throttle the new dynamic report endpoint or roll back its generator; use known safe code changes rather than cache-flushing shortcuts. An approved temporary ad hoc cache-stub option may reduce memory pressure, but compilation still needs correction. |
| Permanent path | Use a finite set of reviewed SQL templates with strongly typed `sp_executesql` parameters, separate genuinely different query shapes, reject untrusted identifiers, and add compile-rate/reuse tests to application CI. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 014, Case 018, Case 025, Case 045, Case 092. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: sys.dm_exec_cached_plans](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-cached-plans-transact-sql) · [Microsoft: sp_executesql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 096 — Degree of Parallelism Feedback Causes Plan Variability {#case-096}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL,VM,DB,MI` — SQL: SQL Server installed on-premises; VM: SQL Server on Azure Virtual Machines; DB: Azure SQL Database; MI: Azure SQL Managed Instance  
**Observed symptom:** A recurring analytical query changes observed worker usage and runtime between executions while DOP feedback is active.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

An operations report sometimes uses eight parallel workers and sometimes two, with different elapsed times despite the same SQL text. A support engineer calls it a randomly changing execution plan and recommends setting MAXDOP 1 globally. The DBA verifies SQL Server 2022+ compatibility level 160, Query Store state and DOP feedback records. They then check whether DOP feedback adjusted worker counts without recompiling a different plan, and whether reduced parallelism improves throughput for everyone while slightly increasing one report's elapsed time. Both outcomes can be rational choices.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 1.3 s | 3.8 s | 1.5 s |
| Concurrent reports | 12 | 85 | 80 |
| Visible DOP (example) | 8 | 8→2 | 2–4 |
| Checkout p95 | 170 ms | 940 ms | 220 ms |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

DOP feedback targets recurring queries suffering inefficient parallelism. It evaluates waits and elapsed time, may reduce DOP on future executions, and persists stable verified feedback in Query Store. It does **not** necessarily recompile the query plan to effect the adjustment. The minimum adjusted DOP is 2; serial executions are not an adjustment target. A different observed DOP can come from hints, settings, plan choices or runtime, so the feedback record is crucial evidence before blaming DOP feedback.

**Current platform boundary:** Requires compatible SQL Server 2022+ or supported Azure service, database compatibility level 160+, and Query Store in READ_WRITE. Feature/default availability differs by engine and Managed Instance update policy. Check `DOP_FEEDBACK`, MAXDOP sources and `sys.query_store_plan_feedback` feature records.

**Two performance objectives:** Reporting speed is valuable, but an 8-worker query competing with hundreds of checkouts may lower the whole system’s throughput. A DOP reduction that costs a few milliseconds on one report could improve the real SLA by freeing workers.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: DOP feedback legitimately reduced inefficient parallelism.** A reduced DOP can make an individual long-running report slightly slower and still improve overall OLTP throughput by freeing workers. The objective function is not always fastest one execution.

**Practical check:** Check stable Query Store plan-feedback records and matched workload throughput. Compare against a matched control.

**Field note 2: MAXDOP hint or database setting explains the difference.** Do not interpret `CXPACKET` or `CXCONSUMER` alone as a defect. Observe worker allocation, runnable queues, query elapsed/CPU ratio and total concurrent throughput. Parallel waits can appear in perfectly healthy plans.

**Practical check:** Inventory query, Query Store, database and instance constraints. Compare against a matched control.

**Field note 3: Observed DOP shift is a different execution plan.** Query-scoped MAXDOP hints and Query Store hints can preempt or conflict with feedback behavior. Inventory hints and database-scoped values before a controlled A/B test. A forced plan is not necessarily incompatible with DOP feedback.

**Practical check:** Compare Query Store plan IDs and actual operator/plan differences. Compare against a matched control.

**Field note 4: A large spill or index regression is the real cause.** Compare stable repeated query executions, not a one-off query that never earns feedback. Feedback state can be rolled back if validation fails and may be reassessed after recompilation.

**Practical check:** Inspect plan warnings, grants and I/O metrics along with DOP. Compare against a matched control.

**Field note 5: DOP feedback legitimately reduced inefficient parallelism.** A DOP adjustment does not correct stale statistics, large spills, missing indexes or bad joins. If logical reads or row estimates are wrong, solve those first and let feedback manage parallel efficiency afterward.

**Practical check:** Check stable Query Store plan-feedback records and matched workload throughput. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Write down current instance/database MAXDOP and query hints before collecting feedback. Pick one repeatedly executed query with stable data; measure its plan ID, observed DOP, elapsed time, worker time, waits, concurrent-report count and OLTP throughput. A plan ID can remain unchanged when feedback adjusts DOP.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Check DOP feedback database option

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 05 — CHECK DOP FEEDBACK DATABASE OPTION */
SELECT name,value FROM sys.database_scoped_configurations
WHERE name IN ('DOP_FEEDBACK','MAXDOP');
```

**How to read the output:** DOP feedback requires compatible engine/level and a healthy Query Store. 

#### SQL Script 06 — Review DOP feedback records

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 06 — REVIEW DOP FEEDBACK RECORDS */
SELECT TOP (30) plan_id,feature_desc,state_desc,
       create_time,last_updated_time
FROM sys.query_store_plan_feedback
WHERE feature_desc='DOP Feedback'
ORDER BY last_updated_time DESC;
```

**How to read the output:** Only verified stable feedback may persist; a blank view does not prove DOP never varied. 

#### SQL Script 07 — Inspect instance-level MAXDOP

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 07 — INSPECT INSTANCE-LEVEL MAXDOP */
/* SQL Server / VM / MI; Azure SQL Database uses scoped settings. */
SELECT name,value_in_use FROM sys.configurations
WHERE name IN ('max degree of parallelism',
               'cost threshold for parallelism');
```

**How to read the output:** Record the effective cap and concurrent workloads; a query hint may override the database default. 

#### SQL Script 08 — Find running parallel requests and CPU/elapsed

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 08 — FIND RUNNING PARALLEL REQUESTS AND CPU/ELAPSED */
SELECT session_id,request_id,dop,cpu_time,total_elapsed_time,
       wait_type,logical_reads
FROM sys.dm_exec_requests
WHERE database_id=DB_ID() AND session_id<>@@SPID
ORDER BY dop DESC,total_elapsed_time DESC;
```

**How to read the output:** DOP is request context; worker consumption can exceed a naïve DOP-per-query count. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Sample schedulers for runnable tasks

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 09 — SAMPLE SCHEDULERS FOR RUNNABLE TASKS */
/* Server/MI/VM only: requires server-level view permissions. */
SELECT SUM(runnable_tasks_count) AS runnable_tasks,
       SUM(current_workers_count) AS current_workers,
       SUM(work_queue_count) AS work_queue
FROM sys.dm_os_schedulers WHERE status='VISIBLE ONLINE';
```

**How to read the output:** A point-in-time queue count needs repeat sampling during matched report concurrency. 

#### SQL Script 10 — Read Query Store feedback hints

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 10 — READ QUERY STORE FEEDBACK HINTS */
/* Query Store hints are database scoped; may not exist on older platforms. */
SELECT TOP (30) query_id, query_hint_text,
       last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_id;
```

**How to read the output:** DOP query hints may change eligibility and interpretation. 

#### SQL Script 11 — Compare parallel wait categories per plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 11 — COMPARE PARALLEL WAIT CATEGORIES PER PLAN */
/* Query Store category totals are interval aggregated; focus on chosen plan IDs. */
SELECT TOP (30) w.plan_id, w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS wait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
GROUP BY w.plan_id,w.wait_category_desc
ORDER BY wait_ms DESC;
```

**How to read the output:** `CXPACKET`/`CXCONSUMER` do not prove harm without throughput evidence. 

#### SQL Script 12 — Discover DOP feedback XE events

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 096 / SCRIPT 12 — DISCOVER DOP FEEDBACK XE EVENTS */
SELECT name,description FROM sys.dm_xe_objects
WHERE object_type='event' AND name LIKE 'dop_feedback%';
```

**How to read the output:** Build a narrowly filtered lab session only after checking event names and capture overhead. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| Query Store has a DOP Feedback row marked FEEDBACK_VALID | A stable feedback intervention has evidence |
| DOP decreases from 8 to 2 without a new plan ID | Adjustment may be feedback rather than plan churn |
| Checkout p95 improves while report median rises slightly | Overall throughput may justify a trade-off |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| DOP feedback legitimately reduced inefficient parallelism | Check stable Query Store plan-feedback records and matched workload throughput. |
| MAXDOP hint or database setting explains the difference | Inventory query, Query Store, database and instance constraints. |
| Observed DOP shift is a different execution plan | Compare Query Store plan IDs and actual operator/plan differences. |
| A large spill or index regression is the real cause | Inspect plan warnings, grants and I/O metrics along with DOP. |

**Investigation branch 1 — DOP feedback legitimately reduced inefficient parallelism.** Check stable Query Store plan-feedback records and matched workload throughput. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — MAXDOP hint or database setting explains the difference.** Inventory query, Query Store, database and instance constraints. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Observed DOP shift is a different execution plan.** Compare Query Store plan IDs and actual operator/plan differences. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — A large spill or index regression is the real cause.** Inspect plan warnings, grants and I/O metrics along with DOP. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** dop feedback legitimately reduced inefficient parallelism **→ THEN** Check stable Query Store plan-feedback records and matched workload throughput. The change branch stays closed until that evidence is corroborated.
- **IF** maxdop hint or database setting explains the difference **→ THEN** Inventory query, Query Store, database and instance constraints. The change branch stays closed until that evidence is corroborated.
- **IF** observed dop shift is a different execution plan **→ THEN** Compare Query Store plan IDs and actual operator/plan differences. The change branch stays closed until that evidence is corroborated.
- **IF** a large spill or index regression is the real cause **→ THEN** Inspect plan warnings, grants and I/O metrics along with DOP. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Protect OLTP by controlling report concurrency or applying a narrowly scoped tested hint, only after recording Query Store feedback and original MAXDOP. Avoid a global MAXDOP 1 response to one report.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 096 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- Staging-only, database-scoped A/B experiment (approved):
-- ALTER DATABASE SCOPED CONFIGURATION SET DOP_FEEDBACK = OFF;
-- A query-scoped MAXDOP test may be safer than changing the database.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Tune the expensive operators and concurrency schedule; allow verified feedback where supported, remove conflicting hints, and establish performance goals for both the report and competing workloads.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 096 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Restore exactly the original DOP_FEEDBACK value recorded before testing:
-- ALTER DATABASE SCOPED CONFIGURATION SET DOP_FEEDBACK = ON;
-- Remove any temporary query hint after the approved replay test.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 1.3 s | 3.8 s | 1.5 s |
| Concurrent reports | 12 | 85 | 80 |
| Visible DOP (example) | 8 | 8→2 | 2–4 |
| Checkout p95 | 170 ms | 940 ms | 220 ms |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

In a supported staging environment with Query Store READ_WRITE, execute a repeatable parallel report many times under controlled concurrency. Observe `sys.query_store_plan_feedback` after stabilization and test a query-scoped DOP hint only in staging. Measure app p95 and batch throughput.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **dop feedback legitimately reduced inefficient parallelism** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Degree of Parallelism Feedback Causes Plan Variability**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | A recurring analytical query changes observed worker usage and runtime between executions while DOP feedback is active. |
| Scope | `SQL,VM,DB,MI`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | DOP feedback legitimately reduced inefficient parallelism? |
| Second hypothesis | MAXDOP hint or database setting explains the difference? |
| Containment | Protect OLTP by controlling report concurrency or applying a narrowly scoped tested hint, only after recording Query Store feedback and original MAXDOP. Avoid a global MAXDOP 1 response to one report. |
| Permanent path | Tune the expensive operators and concurrency schedule; allow verified feedback where supported, remove conflicting hints, and establish performance goals for both the report and competing workloads. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 015, Case 068, Case 069, Case 046. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: DOP feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 097 — Cardinality Estimation Feedback Is Not Helping {#case-097}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `SQL,VM,DB,MI` — SQL: SQL Server installed on-premises; VM: SQL Server on Azure Virtual Machines; DB: Azure SQL Database; MI: Azure SQL Managed Instance  
**Observed symptom:** A query with severe estimated-versus-actual row differences remains slow despite CE feedback being enabled.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

A distribution report joins subscriptions to a skewed set of geographic locations. The optimizer estimates a few hundred matching rows but actually processes several hundred thousand. A DBA enables cardinality estimation feedback and expects the estimate to converge automatically. Instead, the query keeps spilling and flipping join choices. The principal DBA reviews statistics and predicate semantics, checks compatibility and Query Store health, and inspects CE feedback history to learn whether a useful hint was proposed, validated, rejected, or never eligible. Automated feedback cannot rescue every data-model or expression problem.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 800 ms | 8.7 s | 1.1 s |
| Estimated rows (operator) | 400 | 400 | 210,000 |
| Actual rows (operator) | 220,000 | 220,000 | 220,000 |
| tempdb spill MB | 0 | 2,300 | 80 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

Cardinality estimation (CE) feedback can address certain recurring optimizer assumption errors by validating corrective approaches, recorded through Query Store feedback and hint metadata. It is not generic statistics replacement or a promise to make every row estimate exact. Statistics age, multidimensional correlation, implicit conversions, parameter skew and query expression shape can dominate. CE feedback requires compatible engine/level and Query Store READ_WRITE; if a plan is already forced through Query Store, the feedback may not apply.

**Current platform boundary:** SQL Server 2022+ supports CE feedback starting at compatibility 160 where supported. SQL Server 2025 has additional improvements; exact features vary with version and managed service update policy. Inspect `CE_FEEDBACK`, `sys.query_store_plan_feedback`, Query Store hints and the target build before drawing conclusions.

**Two kinds of error:** An incorrect estimate is a model observation; a slow plan is a workload outcome. CE feedback can be enabled yet not applicable, or can be unable to correct stale statistics or non-SARGable logic. Ask for the actual runtime evidence before blaming feedback.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Feedback not eligible due to scope or settings.** Estimated rows are a model, not a measurement of actual data in every execution. Obtain an actual plan from a safe staging replay, with representative parameters. Query Store plan XML may be estimated rather than an actual-runtime plan.

**Practical check:** Check compatibility, Query Store READ_WRITE and `CE_FEEDBACK`. Compare against a matched control.

**Field note 2: Feedback tried and was invalidated.** A stats refresh can change the plan and query text shape independently of CE feedback. Record the histogram, statistic key, modification counter and recent update time. A wrong join estimate can originate from upstream filtering, not the join operator itself.

**Practical check:** Inspect feature/state in Query Store plan feedback and query hint history. Compare against a matched control.

**Field note 3: An underlying stats or expression issue dominates.** CE feedback may generate persisted or rejected recommendations; a valid feedback row is not equivalent to proven p95 improvement in your application. Compare total execution counts and matched production-mix queries.

**Practical check:** Compare actual plan rows, column types, histograms and predicate logic. Compare against a matched control.

**Field note 4: The plan is forced or another hint overrides testing.** Forcing the last good plan may be a reversible mitigation, but can suppress the feedback mechanism for the forced query. Record this interaction explicitly and revisit when unforcing is approved.

**Practical check:** Review forced-plan metadata and active Query Store hints. Compare against a matched control.

**Field note 5: Feedback not eligible due to scope or settings.** If a computed expression or correlated predicate hides selectivity, rewriting the query or adding focused statistics may be the durable fix. Never use global legacy CE as a reflex for one report.

**Practical check:** Check compatibility, Query Store READ_WRITE and `CE_FEEDBACK`. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Ask for an actual execution plan from nonproduction or from a safe bounded production capture, and name the **first operator** with a major estimate/actual divergence. Obtain statistics histograms and skewed parameter values. Query Store plan XML alone generally contains estimated plans, not actual row counts.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Check CE feedback and compat

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 05 — CHECK CE FEEDBACK AND COMPAT */
SELECT name,value
FROM sys.database_scoped_configurations
WHERE name='CE_FEEDBACK';
```

**How to read the output:** CE feedback needs compatibility 160+ and Query Store READ_WRITE on supported engines. 

#### SQL Script 06 — Review CE feedback states

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 06 — REVIEW CE FEEDBACK STATES */
SELECT TOP (30) plan_id,feature_desc,state_desc,
       feedback_data,last_updated_time
FROM sys.query_store_plan_feedback
WHERE feature_desc='CE Feedback'
ORDER BY last_updated_time DESC;
```

**How to read the output:** An absent or invalidated record changes the explanation; do not assert CE feedback “failed” without eligibility evidence. 

#### SQL Script 07 — Review query-level hints from CE feedback

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 07 — REVIEW QUERY-LEVEL HINTS FROM CE FEEDBACK */
/* Query Store hints are database scoped; may not exist on older platforms. */
SELECT TOP (30) query_id, query_hint_text,
       last_query_hint_failure_reason_desc
FROM sys.query_store_query_hints
ORDER BY query_id;
```

**How to read the output:** CE feedback can be reflected in Query Store query hints; document manually applied hints too. 

#### SQL Script 08 — Locate forced plans which may disable CE feedback

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 08 — LOCATE FORCED PLANS WHICH MAY DISABLE CE FEEDBACK */
SELECT TOP (30) query_id,plan_id,is_forced_plan,
       force_failure_count,last_force_failure_reason_desc
FROM sys.query_store_plan
WHERE is_forced_plan=1 ORDER BY query_id;
```

**How to read the output:** Forced plans can suppress CE feedback for the query. Record prior forcing before a change. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Inspect stats properties related to selected columns

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 09 — INSPECT STATS PROPERTIES RELATED TO SELECTED COLUMNS */
/* Current database; no UPDATE STATISTICS. */
SELECT TOP (30) OBJECT_SCHEMA_NAME(s.object_id) AS schema_name,
       OBJECT_NAME(s.object_id) AS table_name, s.name AS stats_name,
       p.last_updated, p.rows, p.rows_sampled,p.modification_counter
FROM sys.stats s
OUTER APPLY sys.dm_db_stats_properties(s.object_id,s.stats_id) p
WHERE s.object_id>0 AND OBJECTPROPERTY(s.object_id,'IsUserTable')=1
ORDER BY p.modification_counter DESC;
```

**How to read the output:** A histogram cannot fully represent arbitrary multi-column correlation. 

#### SQL Script 10 — Inspect Query Store XML for affected plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 10 — INSPECT QUERY STORE XML FOR AFFECTED PLAN */
/* Pick the query_id of the affected statement; zero is a safe placeholder. */
DECLARE @QueryId bigint=0;
SELECT plan_id,query_id, is_forced_plan, force_failure_count,
       last_force_failure_reason_desc, last_compile_start_time,
       count_compiles, query_plan
FROM sys.query_store_plan
WHERE query_id=@QueryId
ORDER BY last_compile_start_time DESC;
```

**How to read the output:** Query Store XML is not a substitute for actual execution plan row counts. 

#### SQL Script 11 — Review CE feedback XE names

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 11 — REVIEW CE FEEDBACK XE NAMES */
SELECT name,description FROM sys.dm_xe_objects
WHERE object_type='event'
  AND name IN ('query_feedback_analysis','query_feedback_validation');
```

**How to read the output:** For a controlled capture, use a short filtered XE session and no unbounded event_file collection. 

#### SQL Script 12 — Show recently compiled plans after feedback evaluation

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 097 / SCRIPT 12 — SHOW RECENTLY COMPILED PLANS AFTER FEEDBACK EVALUATION */
SELECT TOP (30) query_id,plan_id,compatibility_level,
       last_compile_start_time,last_execution_time,
       count_compiles,is_forced_plan
FROM sys.query_store_plan
WHERE last_compile_start_time>=DATEADD(day,-2,SYSUTCDATETIME())
ORDER BY last_compile_start_time DESC;
```

**How to read the output:** Plan compiles and forcing status establish whether the candidate query was reevaluated. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| CE Feedback state remains NO_RECOMMENDATION | No corrective feedback is recorded for this plan |
| Actual plan estimates 400 rows but receives 220,000 | A statistics or model-assumption issue deserves investigation |
| Corrected query/statistics reduce spills and p95 | Plan and business outcome must both improve |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Feedback not eligible due to scope or settings | Check compatibility, Query Store READ_WRITE and `CE_FEEDBACK`. |
| Feedback tried and was invalidated | Inspect feature/state in Query Store plan feedback and query hint history. |
| An underlying stats or expression issue dominates | Compare actual plan rows, column types, histograms and predicate logic. |
| The plan is forced or another hint overrides testing | Review forced-plan metadata and active Query Store hints. |

**Investigation branch 1 — Feedback not eligible due to scope or settings.** Check compatibility, Query Store READ_WRITE and `CE_FEEDBACK`. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Feedback tried and was invalidated.** Inspect feature/state in Query Store plan feedback and query hint history. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — An underlying stats or expression issue dominates.** Compare actual plan rows, column types, histograms and predicate logic. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — The plan is forced or another hint overrides testing.** Review forced-plan metadata and active Query Store hints. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** feedback not eligible due to scope or settings **→ THEN** Check compatibility, Query Store READ_WRITE and `CE_FEEDBACK`. The change branch stays closed until that evidence is corroborated.
- **IF** feedback tried and was invalidated **→ THEN** Inspect feature/state in Query Store plan feedback and query hint history. The change branch stays closed until that evidence is corroborated.
- **IF** an underlying stats or expression issue dominates **→ THEN** Compare actual plan rows, column types, histograms and predicate logic. The change branch stays closed until that evidence is corroborated.
- **IF** the plan is forced or another hint overrides testing **→ THEN** Review forced-plan metadata and active Query Store hints. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Protect reporting with a verified stable query shape or one targeted plan if required; keep a change ticket explaining how plan forcing affects CE feedback. Reduce report concurrency while investigating large spills.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 097 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- Approved staging-only control to isolate feedback impact:
-- ALTER DATABASE SCOPED CONFIGURATION SET CE_FEEDBACK = OFF;
-- No global LEGACY_CARDINALITY_ESTIMATION toggle in production.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Correct predicates, column types and statistics; address correlation with appropriate model or query design; then permit supported feedback and verify that repeated execution genuinely stabilizes outcomes.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 097 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Restore the prior scoped state after verifying with matched workloads:
-- ALTER DATABASE SCOPED CONFIGURATION SET CE_FEEDBACK = ON;
-- Unforce a plan only with change control if feedback evaluation needs it.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report p95 | 800 ms | 8.7 s | 1.1 s |
| Estimated rows (operator) | 400 | 400 | 210,000 |
| Actual rows (operator) | 220,000 | 220,000 | 220,000 |
| tempdb spill MB | 0 | 2,300 | 80 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

In staging build a skewed two-column example and capture an actual plan. Reproduce estimate/actual discrepancies, inspect feedback rows after repeated executions and compare with a statistics or query rewrite. Use p95 and spill volume, not estimate accuracy alone, to score success.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **feedback not eligible due to scope or settings** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Cardinality Estimation Feedback Is Not Helping**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | A query with severe estimated-versus-actual row differences remains slow despite CE feedback being enabled. |
| Scope | `SQL,VM,DB,MI`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Feedback not eligible due to scope or settings? |
| Second hypothesis | Feedback tried and was invalidated? |
| Containment | Protect reporting with a verified stable query shape or one targeted plan if required; keep a change ticket explaining how plan forcing affects CE feedback. Reduce report concurrency while investigating large spills. |
| Permanent path | Correct predicates, column types and statistics; address correlation with appropriate model or query design; then permit supported feedback and verify that repeated execution genuinely stabilizes outcomes. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 024, Case 026, Case 043, Case 047, Case 062. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: CE feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback?view=sql-server-ver17). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 098 — Automatic Tuning Recommendations Need Human Review {#case-098}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `DB,SQL25` — DB: Azure SQL Database; SQL25: SQL Server 2025 (17.x) only for the stated 2025 feature  
**Observed symptom:** A tuning recommendation promises a large gain, but its effect on writes, business semantics or alternate workloads has not been validated.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

An Azure SQL Database dashboard flags a recommendation that looks compelling: a new index could reduce search time by 70%. On another service, SQL Server 2025 suggests a plan correction. The product owner asks the DBA to approve every recommendation automatically. The senior DBA refuses to equate a recommendation with a change ticket. She checks the exact supported automatic tuning option, database/Query Store state and the lifetime of the recommendation, then examines before/after evidence. An index that saves 200 ms on one search but adds 50 ms to every checkout update may be a bad deal.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Catalog search p95 | 1.5 s | 1.5 s | 430 ms |
| Checkout update p95 | 180 ms | 180 ms | 360 ms (bad test) |
| Index storage overhead | 0 GB | 0 GB | 18 GB |
| Orders/min | 2,000 | 2,000 | 1,480 (bad test) |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

Automatic tuning covers different actions on different products. Azure SQL Database exposes automatic plan correction and optional automatic index management according to configuration; the default Azure settings enable force-last-good-plan but leave automatic create/drop-index options disabled. SQL Server 2025 supports automatic plan correction, but Azure SQL Database automatic index creation/deletion should not be assumed on boxed SQL Server. Recommendations are suggestions based on observed history; their validity can change after statistics, schema or workload changes. The DMV `sys.dm_db_tuning_recommendations` is volatile across engine restarts.

**Current platform boundary:** Check `sys.database_automatic_tuning_options` desired/actual state and `reason_desc`. For plan recommendations inspect `sys.dm_db_tuning_recommendations`, Query Store plan history and platform limits. Azure SQL Database may inherit logical-server defaults; review who can approve tenant-level index changes.

**Two recommendation families:** Automatic plan forcing can be supported on SQL Server, while automatic create/drop index is an Azure SQL Database capability and must not be assumed on boxed SQL Server 2025. Separate those permission, cost and rollback pathways.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Recommendation is relevant and available.** Do not copy a JSON `recommended_script` directly into production. Read and validate the action, target database, object/schema, estimated gain, verification state and rollback. A recommendation can expire or be superseded.

**Practical check:** Review current state, scope, score and supported tuning option. Compare against a matched control.

**Field note 2: Read gain hides unacceptable write overhead.** Automatic plan correction and automatic index management are not interchangeable. On SQL Server 2025, focus on plan correction; Azure SQL Database has separate index tuning capabilities. Treat support matrices and defaults as changeable platform configuration.

**Practical check:** Replay both query and write transactions; track log/CPU, write p95, storage and correctness. Compare against a matched control.

**Field note 3: Forced plan cannot be applied to new schema.** An automatic index may improve the observed read set while making inserts, updates, deletes, index maintenance and storage more expensive. Capture the business mix and write cost before approval.

**Practical check:** Inspect plan-forcing failure and recent DDL/stats. Compare against a matched control.

**Field note 4: Workload history is unrepresentative.** The engine may verify and revert some automatic changes, but production incident owners still need independent checks of correctness and customer impact. Human review should include schema semantics, compliance and change windows.

**Practical check:** Compare periods and hot tenants, then delay approval until representative evidence exists. Compare against a matched control.

**Field note 5: Recommendation is relevant and available.** A recommendation created before the release may be stale after a major data change. Query Store history must span the relevant before/after window, and a workload replay should include quiet and peak periods.

**Practical check:** Review current state, scope, score and supported tuning option. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Determine whether the recommendation is force-last-good-plan or Azure automatic index management; those have different product availability and validation/rollback semantics. Save the suggestion’s metadata and supporting workload window before any restart. Ask operations how index write cost and storage will be measured.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Read desired and actual tuning options

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 05 — READ DESIRED AND ACTUAL TUNING OPTIONS */
SELECT name,desired_state_desc,actual_state_desc,reason_desc
FROM sys.database_automatic_tuning_options
ORDER BY name;
```

**How to read the output:** Automatic index options are Azure SQL Database-specific; SQL Server 2025 does not inherit Azure automatic index create/drop behavior. 

#### SQL Script 06 — Read automatic tuning recommendations without executing them

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 06 — READ AUTOMATIC TUNING RECOMMENDATIONS WITHOUT EXECUTING THEM */
SELECT TOP (30) name,type,reason,score,
       is_executable_action,is_revertable_action,
       valid_since,last_refresh,JSON_VALUE(state,'$.currentValue') AS state_value
FROM sys.dm_db_tuning_recommendations
ORDER BY score DESC;
```

**How to read the output:** Recommendations are volatile and do not survive every restart; capture evidence in approved secure storage. 

#### SQL Script 07 — Inspect specific recommendation JSON (redact before sharing)

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 07 — INSPECT SPECIFIC RECOMMENDATION JSON (REDACT BEFORE SHARING) */
SELECT TOP (10) name,details,state
FROM sys.dm_db_tuning_recommendations
ORDER BY score DESC;
```

**How to read the output:** JSON may contain generated scripts and object names; inspect but do not execute the proposed action automatically. 

#### SQL Script 08 — Review forced-plan failures and success metadata

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 08 — REVIEW FORCED-PLAN FAILURES AND SUCCESS METADATA */
SELECT TOP (40) query_id,plan_id,is_forced_plan,
       force_failure_count,last_force_failure_reason_desc
FROM sys.query_store_plan
WHERE is_forced_plan=1 OR force_failure_count>0
ORDER BY force_failure_count DESC;
```

**How to read the output:** A force recommendation can become invalid after a schema or data change. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Review proposed missing-index metadata only as a lead

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 09 — REVIEW PROPOSED MISSING-INDEX METADATA ONLY AS A LEAD */
SELECT TOP (30) database_id,object_id,statement,
       equality_columns,inequality_columns,included_columns
FROM sys.dm_db_missing_index_details
WHERE database_id=DB_ID();
```

**How to read the output:** Missing-index metadata is incomplete and does not include full write overhead. Not a deployable index design. 

#### SQL Script 10 — Review existing indexes for duplicate risk

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 10 — REVIEW EXISTING INDEXES FOR DUPLICATE RISK */
SELECT OBJECT_SCHEMA_NAME(i.object_id) AS schema_name,
       OBJECT_NAME(i.object_id) AS table_name,
       i.name,i.type_desc,i.is_unique,i.has_filter
FROM sys.indexes i
WHERE i.object_id>0 AND i.index_id>0
ORDER BY table_name,i.index_id;
```

**How to read the output:** Filter, key order, included columns and write intensity need further review. 

#### SQL Script 11 — Review possible write overhead in database index usage

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 11 — REVIEW POSSIBLE WRITE OVERHEAD IN DATABASE INDEX USAGE */
SELECT TOP (30) OBJECT_SCHEMA_NAME(i.object_id) AS schema_name,
       OBJECT_NAME(i.object_id) AS table_name,i.name,
       u.user_seeks,u.user_scans,u.user_updates
FROM sys.indexes i
JOIN sys.dm_db_index_usage_stats u
  ON u.database_id=DB_ID() AND u.object_id=i.object_id AND u.index_id=i.index_id
WHERE i.index_id>0
ORDER BY u.user_updates DESC;
```

**How to read the output:** High write usage highlights which tables need a mixed read/write replay before index approval. 

#### SQL Script 12 — Inspect automatically forced query plans, not index actions

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 098 / SCRIPT 12 — INSPECT AUTOMATICALLY FORCED QUERY PLANS, NOT INDEX ACTIONS */
SELECT TOP (30) query_id,plan_id,plan_forcing_type_desc,
       last_execution_time,force_failure_count,
       last_force_failure_reason_desc
FROM sys.query_store_plan
WHERE plan_forcing_type_desc='AUTO'
ORDER BY last_execution_time DESC;
```

**How to read the output:** Automatic plan correction is distinct from Azure automatic index management; inspect both independently. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| CREATE_INDEX recommended on Azure DB; read score looks strong | A recommendation, not signed approval |
| Staging writes double in latency after candidate index | The change violates the mixed-workload objective |
| Recommendation expires after schema change | Revalidate current context before acting |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Recommendation is relevant and available | Review current state, scope, score and supported tuning option. |
| Read gain hides unacceptable write overhead | Replay both query and write transactions; track log/CPU, write p95, storage and correctness. |
| Forced plan cannot be applied to new schema | Inspect plan-forcing failure and recent DDL/stats. |
| Workload history is unrepresentative | Compare periods and hot tenants, then delay approval until representative evidence exists. |

**Investigation branch 1 — Recommendation is relevant and available.** Review current state, scope, score and supported tuning option. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Read gain hides unacceptable write overhead.** Replay both query and write transactions; track log/CPU, write p95, storage and correctness. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Forced plan cannot be applied to new schema.** Inspect plan-forcing failure and recent DDL/stats. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — Workload history is unrepresentative.** Compare periods and hot tenants, then delay approval until representative evidence exists. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** recommendation is relevant and available **→ THEN** Review current state, scope, score and supported tuning option. The change branch stays closed until that evidence is corroborated.
- **IF** read gain hides unacceptable write overhead **→ THEN** Replay both query and write transactions; track log/CPU, write p95, storage and correctness. The change branch stays closed until that evidence is corroborated.
- **IF** forced plan cannot be applied to new schema **→ THEN** Inspect plan-forcing failure and recent DDL/stats. The change branch stays closed until that evidence is corroborated.
- **IF** workload history is unrepresentative **→ THEN** Compare periods and hot tenants, then delay approval until representative evidence exists. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

If an automatic action is causing harm, use the supported reversal mechanism under approval, preserve the recommendation JSON and Query Store evidence, and restore a verified state. Avoid enabling auto index creation instance-wide without governance.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 098 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- DO NOT APPLY a generated recommended_script without review.
-- SQL Server 2025 may support FORCE_LAST_GOOD_PLAN, not Azure auto-index create/drop.
-- Azure SQL Database index tuning requires its own permissions and approval.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Create an approval rubric: scope and platform, query benefit, write amplification, storage/cost, security, rollback, observation period and product-owner SLA signoff. Automate evidence collection, not blind acceptance.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 098 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- If the candidate change fails, revert the exact index/plan change under approval.
-- Use supported Query Store plan unforcing or Azure tuning state changes.
-- Preserve old index DDL and verified plan identifiers in the change record.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Catalog search p95 | 1.5 s | 1.5 s | 430 ms |
| Checkout update p95 | 180 ms | 180 ms | 360 ms (bad test) |
| Index storage overhead | 0 GB | 0 GB | 18 GB |
| Orders/min | 2,000 | 2,000 | 1,480 (bad test) |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

In a disposable Azure SQL Database inspect automatic tuning settings and recommendations without applying them. Create a controlled index test against synthetic read/write workload only after review; compare search benefit and checkout penalty. On SQL Server 2025 test plan-correction metadata, not Azure-only automatic index behavior.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **recommendation is relevant and available** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **Automatic Tuning Recommendations Need Human Review**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | A tuning recommendation promises a large gain, but its effect on writes, business semantics or alternate workloads has not been validated. |
| Scope | `DB,SQL25`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Recommendation is relevant and available? |
| Second hypothesis | Read gain hides unacceptable write overhead? |
| Containment | If an automatic action is causing harm, use the supported reversal mechanism under approval, preserve the recommendation JSON and Query Store evidence, and restore a verified state. Avoid enabling auto index creation instance-wide without governance. |
| Permanent path | Create an approval rubric: scope and platform, query benefit, write amplification, storage/cost, security, rollback, observation period and product-owner SLA signoff. Automate evidence collection, not blind acceptance. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 027, Case 028, Case 062, Case 099, Case 100. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: automatic tuning Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview?view=azuresql) · [Microsoft: tuning recommendation DMV](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-tuning-recommendations-transact-sql). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 099 — AI-Generated Index Advice Harms Write Throughput {#case-099}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `E` (editorial estimate, not measured search traffic)  
**Applies to:** `ALL` — ALL: SQL Server on-premises, SQL Server on Azure VM, Azure SQL Database, Azure SQL Managed Instance and hybrid deployments (with feature/permission differences)  
**Observed symptom:** An AI assistant suggests several covering indexes that accelerate one SELECT but sharply increase insert and update costs.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

A DBA gives an AI coding assistant a slow order-report query and receives a convincing `CREATE INDEX` statement with six INCLUDE columns. The assistant also recommends two more indexes for similar reports. Staging query tests show an impressive 85% reduction in logical reads, so the team is eager to deploy. The enterprise architect asks what happened to the 400 daily write calls per tenant, the nightly import, and the storage budget. When the full workload is replayed, checkout p95 doubles and transaction-log activity grows. The AI proposal was a useful hypothesis—not a validated production design.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report SQL p95 | 1.9 s | 1.9 s | 350 ms |
| Checkout write p95 | 140 ms | 140 ms | 340 ms (bad test) |
| Log bytes / 1,000 orders | 310 MB | 310 MB | 540 MB |
| Completed checkouts/min | 1,800 | 1,800 | 1,240 (bad test) |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

A nonclustered index is a maintained data structure: it can reduce the cost of seeks but adds work to inserts, deletes and updates that affect indexed or included columns. Included columns still consume storage and can participate in index maintenance. An AI model sees only the SQL and metadata supplied to it; it may lack production write frequency, locking patterns, partition strategy, retention and business constraints. Index DMVs are useful clues but are cumulative since restart and not authoritative cost-benefit measurements.

**Current platform boundary:** Applies to SQL Server on-prem, Azure VMs, Azure SQL Database and Managed Instance with platform-specific visibility. AI advice must be treated as untrusted input: inspect schema and generated SQL before executing; never send unredacted customer SQL/data to unauthorized model services.

**Two-sided index economics:** A new access path is maintained on every relevant write. “Read latency down 80%” can be true and still lose business value if write throughput, logging, index storage or deadlock frequency worsens.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: The candidate index duplicates an existing one.** A missing-index DMV value is not an actionable CREATE INDEX command. It can propose duplicate/overlapping keys and does not fully account for writes or maintenance. Combine with existing index definitions and business query inventory.

**Practical check:** Compare leading keys, included columns, filters and index usage. Compare against a matched control.

**Field note 2: The read gain is real but write amplification is unacceptable.** An INCLUDE list can be huge. Every additional column increases leaf-level storage and potentially write costs. If a query runs ten times per day but the table receives millions of updates, the index tradeoff is likely unattractive.

**Practical check:** Run a mixed replay including expected writes and maintenance. Compare against a matched control.

**Field note 3: The AI based its suggestion on nonrepresentative parameters.** Do not trust AI-generated object names, quoted identifiers or unique/filtered predicates without compiling them in staging. A generated unique index may fail, a filtered index may not be usable, and a new index may alter locking and plan choices elsewhere.

**Practical check:** Test normal, peak and skewed tenant values. Compare against a matched control.

**Field note 4: A query rewrite avoids the extra index.** Measure write amplification with representative transactions; DMV usage counts and single-row microbenchmarks alone are inadequate. Capture SQL CPU, log bytes, transaction p95, deadlocks, page splits, I/O and monthly storage spend.

**Practical check:** Test selective projection, SARGability, pagination and alternative data access patterns. Compare against a matched control.

**Field note 5: The candidate index duplicates an existing one.** A trusted DBA owns the change, not the model. Record the prompt context, assumptions, reviewer, evidence, rollback, security policy and explicit reason for accepting or rejecting advice.

**Practical check:** Compare leading keys, included columns, filters and index usage. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

The AI proposal is a draft patch, not an authorized SQL command. Collect existing index definitions, expected read frequency, insert/update/delete rate, storage policy, table growth and data classification. Preserve the original prompt and generated text for review, but never expose customer SQL literals or records to an unapproved AI provider.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Inventory existing indexes on a named candidate table

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 05 — INVENTORY EXISTING INDEXES ON A NAMED CANDIDATE TABLE */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders'); -- replace
SELECT i.index_id,i.name,i.type_desc,i.is_unique,i.has_filter,i.filter_definition
FROM sys.indexes i WHERE i.object_id=@ObjectId
ORDER BY i.index_id;
```

**How to read the output:** If NULL, the sample object does not exist; choose a verified object and do not create indexes from AI text. 

#### SQL Script 06 — Read index key and include columns in order

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 06 — READ INDEX KEY AND INCLUDE COLUMNS IN ORDER */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders');
SELECT i.name AS index_name,ic.key_ordinal,ic.is_included_column,
       c.name AS column_name
FROM sys.indexes i
JOIN sys.index_columns ic ON ic.object_id=i.object_id AND ic.index_id=i.index_id
JOIN sys.columns c ON c.object_id=ic.object_id AND c.column_id=ic.column_id
WHERE i.object_id=@ObjectId
ORDER BY i.name,ic.key_ordinal,ic.index_column_id;
```

**How to read the output:** Detect duplicate leading keys or wide includes before proposing more storage. 

#### SQL Script 07 — Compare index seeks and writes since restart

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 07 — COMPARE INDEX SEEKS AND WRITES SINCE RESTART */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders');
SELECT i.name,us.user_seeks,us.user_scans,us.user_lookups,
       us.user_updates,us.last_user_update
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats us
 ON us.database_id=DB_ID() AND us.object_id=i.object_id
 AND us.index_id=i.index_id
WHERE i.object_id=@ObjectId
ORDER BY i.index_id;
```

**How to read the output:** Counters reset on engine restart or other events; they are not a standalone impact model. 

#### SQL Script 08 — Read index leaf write operation indicators

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 08 — READ INDEX LEAF WRITE OPERATION INDICATORS */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders');
IF @ObjectId IS NULL
    SELECT N'Candidate object not found: supply correct name.' AS status_message;
ELSE
    SELECT index_id,leaf_insert_count,leaf_update_count,
           leaf_delete_count,leaf_allocation_count
    FROM sys.dm_db_index_operational_stats(DB_ID(),@ObjectId,NULL,NULL);
```

**How to read the output:** Operational counters help find hot maintained structures; compare deltas under equivalent load. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Estimate index page footprint

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 09 — ESTIMATE INDEX PAGE FOOTPRINT */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders');
SELECT i.name,SUM(ps.used_page_count)*8.0/1024 AS used_mb
FROM sys.indexes i
JOIN sys.dm_db_partition_stats ps ON ps.object_id=i.object_id
 AND ps.index_id=i.index_id
WHERE i.object_id=@ObjectId
GROUP BY i.name ORDER BY used_mb DESC;
```

**How to read the output:** Added index storage has backup, logging, memory and operational cost. 

#### SQL Script 10 — Review missing index suggestions without executing any SQL

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 10 — REVIEW MISSING INDEX SUGGESTIONS WITHOUT EXECUTING ANY SQL */
SELECT TOP (20) statement,equality_columns,inequality_columns,
       included_columns
FROM sys.dm_db_missing_index_details
WHERE database_id=DB_ID();
```

**How to read the output:** DMV suggestions do not account for all writes, duplicate index overlap or correctness. 

#### SQL Script 11 — Find the database tables that receive the most recorded index updates

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 11 — FIND THE DATABASE TABLES THAT RECEIVE THE MOST RECORDED INDEX UPDATES */
SELECT TOP (20) OBJECT_SCHEMA_NAME(u.object_id) AS schema_name,
       OBJECT_NAME(u.object_id) AS table_name,
       SUM(u.user_updates) AS index_update_events,
       SUM(u.user_seeks) AS index_seeks
FROM sys.dm_db_index_usage_stats u
WHERE u.database_id=DB_ID() AND u.object_id>0
GROUP BY u.object_id
ORDER BY index_update_events DESC;
```

**How to read the output:** This is a cumulative workload clue; writes to one table may maintain several indexes and the counters are not transaction throughput. 

#### SQL Script 12 — Inspect active blocked writers

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 099 / SCRIPT 12 — INSPECT ACTIVE BLOCKED WRITERS */
/* Read-only snapshot; interpret with isolation level and optimistic locking. */
SELECT r.session_id, r.blocking_session_id, r.wait_type,
       r.wait_time AS wait_ms, r.total_elapsed_time AS elapsed_ms,
       r.command
FROM sys.dm_exec_requests r
WHERE r.database_id=DB_ID() AND
      (r.blocking_session_id<>0 OR r.wait_type LIKE 'LCK%')
ORDER BY r.wait_time DESC;
```

**How to read the output:** A new index can change lock/latch and update cost; app-level write p95 still requires external metrics. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| AI proposes a second index with nearly the same leading key | Check overlap instead of executing both |
| Report SELECT improves but updates/log bytes increase | Read-only benchmark misrepresents the business cost |
| Removing redundant include columns restores write headroom | A smaller, reviewed index can be preferable |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| The candidate index duplicates an existing one | Compare leading keys, included columns, filters and index usage. |
| The read gain is real but write amplification is unacceptable | Run a mixed replay including expected writes and maintenance. |
| The AI based its suggestion on nonrepresentative parameters | Test normal, peak and skewed tenant values. |
| A query rewrite avoids the extra index | Test selective projection, SARGability, pagination and alternative data access patterns. |

**Investigation branch 1 — The candidate index duplicates an existing one.** Compare leading keys, included columns, filters and index usage. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — The read gain is real but write amplification is unacceptable.** Run a mixed replay including expected writes and maintenance. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — The AI based its suggestion on nonrepresentative parameters.** Test normal, peak and skewed tenant values. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — A query rewrite avoids the extra index.** Test selective projection, SARGability, pagination and alternative data access patterns. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** the candidate index duplicates an existing one **→ THEN** Compare leading keys, included columns, filters and index usage. The change branch stays closed until that evidence is corroborated.
- **IF** the read gain is real but write amplification is unacceptable **→ THEN** Run a mixed replay including expected writes and maintenance. The change branch stays closed until that evidence is corroborated.
- **IF** the ai based its suggestion on nonrepresentative parameters **→ THEN** Test normal, peak and skewed tenant values. The change branch stays closed until that evidence is corroborated.
- **IF** a query rewrite avoids the extra index **→ THEN** Test selective projection, SARGability, pagination and alternative data access patterns. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

Do not deploy the index based on an AI summary. If it was already added and verified to harm throughput, arrange a reviewed rollback of only the offending index after checking dependent plans and business change windows.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 099 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- SYNTHETIC EXAMPLE ONLY, verify keys/types and index need before use:
-- CREATE INDEX IX_SalesOrders_Customer_OrderDate
--   ON dbo.SalesOrders(CustomerId,OrderDate) INCLUDE (OrderStatus);
-- Do not execute AI-generated DDL directly in production.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Institutionalize a two-sided index review that requires selectivity evidence, coverage justification, mixed read/write replay, storage/IO budget, monitoring and an approved rollback script. Record AI assistance as advisory, not authority.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 099 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- If the index fails mixed-load acceptance and dependencies checked:
-- DROP INDEX IX_SalesOrders_Customer_OrderDate ON dbo.SalesOrders;
-- Do not blindly drop an index that another important plan now uses.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Report SQL p95 | 1.9 s | 1.9 s | 350 ms |
| Checkout write p95 | 140 ms | 140 ms | 340 ms (bad test) |
| Log bytes / 1,000 orders | 310 MB | 310 MB | 540 MB |
| Completed checkouts/min | 1,800 | 1,800 | 1,240 (bad test) |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

On a disposable table create a synthetic order workload with frequent updates; compare before and after a proposed wide covering index, logging SQL p95/CPU/reads, write p95, index pages and success rate. Do not modify production indexes in the teaching lab.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **the candidate index duplicates an existing one** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **AI-Generated Index Advice Harms Write Throughput**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | An AI assistant suggests several covering indexes that accelerate one SELECT but sharply increase insert and update costs. |
| Scope | `ALL`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | The candidate index duplicates an existing one? |
| Second hypothesis | The read gain is real but write amplification is unacceptable? |
| Containment | Do not deploy the index based on an AI summary. If it was already added and verified to harm throughput, arrange a reviewed rollback of only the offending index after checking dependent plans and business change windows. |
| Permanent path | Institutionalize a two-sided index review that requires selectivity evidence, coverage justification, mixed read/write replay, storage/IO budget, monitoring and an approved rollback script. Record AI assistance as advisory, not authority. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 022, Case 027, Case 028, Case 058, Case 098, Case 100. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: index architecture](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) · [Microsoft: index operational stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-operational-stats-transact-sql). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.


---

## Case 100 — An Optimization Looks Faster but Fails End-to-End SLAs {#case-100}

**Book:** SQL Performance Troubleshooting Playbook (2026–2027)  
**Part:** X — SQL Server 2025, Upgrades, Automation and Validation  
**Author:** Ahsan Kabir  
**Demand:** `H` (editorial estimate, not measured search traffic)  
**Applies to:** `ALL` — ALL: SQL Server on-premises, SQL Server on Azure VM, Azure SQL Database, Azure SQL Managed Instance and hybrid deployments (with feature/permission differences)  
**Observed symptom:** A SQL statement benchmark improves while customer-visible p95, throughput or correctness becomes worse.  
**Publication status:** Instructor-led technical draft; all incident metrics fictional; test scripts on the target platform before production or publishing.

> **Golden rule:** AI suggests, the optimizer chooses, SQL Server measures, and the accountable DBA approves. A new feature or lower query CPU is not proof that a business transaction improved.

### 1. The incident — a senior DBA walks into the war room

An engineering team celebrates an optimization: a query now uses 60% less CPU and reports a 90 ms elapsed time in SSMS instead of 210 ms. But after release, checkout p95 climbs from 400 ms to 1.6 seconds and some customers see duplicate payment attempts. The developer insists the query is faster. The principal DBA builds an end-to-end timeline and discovers that an eager new cache layer adds serialization and retry pressure, and a new index slows the write path. The query metric was true but incomplete. The book ends with the fundamental rule: a fast SQL statement is not a successful business transaction.

The release manager needs a recovery decision, the developer needs a diagnostic path, and the product owner needs proof customers can complete transactions. Choose the **smallest reversible action supported by evidence**.

#### The incident scoreboard — invented training measurements

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Target SQL duration | 210 ms | 90 ms | 120 ms |
| Checkout end-to-end p95 | 400 ms | 1.6 s | 430 ms |
| Successful orders/min | 1,050 | 720 | 1,030 |
| Duplicate-write incidents | 0 | 11 | 0 |

These are illustrative, fabricated numbers. The final column depicts a *hypothetical controlled-test outcome*, and in Cases 098–099 it intentionally includes a **failed read-only optimization** that improves searches while harming writes. It is not a claim that a repair was performed, nor a promise of expected performance. Preserve real before/during/after evidence.

**Instructor asks:** Which metric represents the customer? Which measures SQL work? Could any number improve simply because requests stopped reaching the database? A fast report can still fail users.

### 2. Technical foundation — what is really happening?

A request traverses connection pools, gateways, application business logic, database execution, result transfer, serialization and downstream services. SQL CPU or duration covers one portion of that path. p95 and p99 are distributions, so an average can improve while the tail worsens. An optimization can shift cost elsewhere: a covering index speeds reads but slows writes, a cache reduces SQL time but returns stale data, retries increase throughput attempts but duplicate commits, or a reduced DOP frees workers but changes report latency. Use a balanced scorecard with end-to-end SLOs and correctness as gates.

**Current platform boundary:** Applies to all platform tags. Database DMVs/Query Store diagnose SQL work but cannot directly provide application p95, HTTP retries, failed business operations, network serialization or customer experience. Those require external application tracing and Azure/VM observations as appropriate.

**Two views of latency:** Query Store reports time inside SQL Server; a customer sees network and application time too. The gap can include pool waits, retries, fetching, rendering and stale cache behavior. A single SQL-only timing cannot close a whole transaction SLA.

Think of a busy warehouse. A faster forklift helps only if packages reach the truck on time and in the correct order. The SQL optimizer is a planning system, not a business oracle: it estimates costs and chooses physical work. A feature that adjusts its decisions can be helpful, inapplicable or counterproductive for a particular data distribution. The DBA therefore measures three layers: **plan behavior**, **server or Azure resource consequences**, and **successful business work**.

#### Five field notes from the production trenches

**Field note 1: Improvement is limited to one query while writes regress.** A faster average statement duration can come from dropped long-running requests or a different parameter mix. Record completed business operations and error rates in the same interval as p95.

**Practical check:** Replay whole business transactions and inspect index/write/lock costs. Compare against a matched control.

**Field note 2: Retries, pooling or serialization dominate the tail.** A query may return identical row counts while changing business meaning—wrong time zone, stale price, missing security filter or duplicate financial event. Validate semantic parity using carefully selected test sets and invariants.

**Practical check:** Join distributed tracing spans to SQL Query Store timings by sanitized correlation IDs. Compare against a matched control.

**Field note 3: Change violates correctness or freshness requirements.** Connection pooling, retries and caching introduce their own queues. Without distributed trace correlation, SQL execution time may look excellent while application end-to-end time grows.

**Practical check:** Run result parity and transactional invariant checks before any SLA signoff. Compare against a matched control.

**Field note 4: Numbers differ because comparison windows are unmatched.** Do not treat a lower resource percentage after scaling as proof of less work. The capacity denominator changed. Use normalized CPU/IO per successful business transaction and total cost as additional views.

**Practical check:** Rebuild before/after using equivalent request mix and confidence intervals. Compare against a matched control.

**Field note 5: Improvement is limited to one query while writes regress.** Control and treatment groups must have matched request rates, tenant distributions, data snapshots, sessions and isolation semantics. If the deployment changes anything else, the test can misattribute the improvement.

**Practical check:** Replay whole business transactions and inspect index/write/lock costs. Compare against a matched control.

**Professional habit:** Label every metric’s time basis and scope.

### 3. Stage 1 — Confirm and scope the incident

Trace a representative user request from ingress through the application, SQL command, result fetch, serialization and downstream services. Capture request correlation IDs, retries, idempotency tokens, successful business operations, p95/p99, server timing and correctness checks. A fast SSMS query is not a matched end-to-end experiment.

Before running scripts, record the affected database, product edition/build or managed-service tier, compatibility level, target query/request identifier, start time UTC, unaffected control and last healthy baseline. Obtain the traffic distribution: number of business operations, concurrent sessions and parameter shapes. Note changes to drivers, schema, indexes, statistics, Query Store policy, Query Store hints, forced plans and automatic tuning. Capture customer-visible errors and successful throughput.

| Intake item | Evidence to collect | Why it matters |
|---|---|---|
| UTC boundary | Last good / first bad and release record | Correlates events without relying on local-clock screenshots |
| Workload | Endpoint, `query_id`, parameters, calls per transaction | Separates plan inefficiency from extra execution frequency |
| Product feature | Engine/update policy, compatibility, scoped options | Prevents unsupported recommendations |
| User impact | p95/p99, errors, successful work, correctness | Defines a real closure target |
| Recovery ownership | Approver, deployment/DBA owner, rollback path | Keeps containment reversible |

**Handoff 1:** Produce a sanitized one-paragraph incident statement, the target query or app path, first bad UTC sample, baseline windows, supported platform flags, four competing hypotheses and a named rollback owner. If any of those are missing, continue safely gathering evidence instead of inventing a cause.

### 4. Stage 2 — Collect evidence with safe, commented T-SQL

The scripts are **separate diagnostic options**, not a single batch to run blindly. Use the appropriate database context and permissions; SQL Server/VM instance DMVs have greater visibility than database-scoped Azure SQL Database views. Do not run large Query Store scans at peak load without a scope filter. Replace `0` query-ID placeholders and example UTC boundaries with known sanitized values. Empty results can indicate permission, capture or feature-eligibility gaps.

#### SQL Script 01 — Verify engine, database, compatibility and UTC

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 01 — VERIFY ENGINE, DATABASE, COMPATIBILITY AND UTC */
/* Read only: connect to the affected database first. */
SELECT SYSUTCDATETIME() AS captured_utc, DB_NAME() AS database_name,
       SERVERPROPERTY('ProductVersion') AS engine_version,
       SERVERPROPERTY('EngineEdition') AS engine_edition;
SELECT name, compatibility_level, state_desc
FROM sys.databases WHERE database_id = DB_ID();
```

**How to read the output:** Compatibility level is database-scoped. An installed engine build alone does not activate every optimizer feature. 

#### SQL Script 02 — Confirm Query Store can record evidence

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 02 — CONFIRM QUERY STORE CAN RECORD EVIDENCE */
/* Read only: current database Query Store state. */
SELECT actual_state_desc, desired_state_desc,
       readonly_reason, current_storage_size_mb, max_storage_size_mb,
       query_capture_mode_desc
FROM sys.database_query_store_options;
```

**How to read the output:** A READ_ONLY Query Store or restrictive capture policy can hide the evidence expected by a feedback or automatic-tuning feature. 

#### SQL Script 03 — Rank recent Query Store plans by weighted CPU and duration

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 03 — RANK RECENT QUERY STORE PLANS BY WEIGHTED CPU AND DURATION */
/* Query Store runtime averages are in microseconds. Weight by execution count. */
SELECT TOP (20) p.query_id, p.plan_id,
       SUM(rs.count_executions) AS executions,
       CAST(SUM(rs.avg_cpu_time*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_cpu_ms,
       CAST(SUM(rs.avg_duration*rs.count_executions)*1.0 /
           NULLIF(SUM(rs.count_executions),0)/1000.0 AS decimal(18,2)) AS avg_duration_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
  AND rs.execution_type = 0
GROUP BY p.query_id,p.plan_id
ORDER BY avg_cpu_ms DESC;
```

**How to read the output:** Use matched UTC windows and preserve counts. Plan averages can conceal extreme parameter shapes and p95 cannot be inferred from mean alone. 

#### SQL Script 04 — Capture active requests without changing SQL state

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 04 — CAPTURE ACTIVE REQUESTS WITHOUT CHANGING SQL STATE */
/* Current requests: a point-in-time snapshot, not a historical series. */
SELECT TOP (30) session_id, DB_NAME(database_id) AS database_name,
       status, command, wait_type, blocking_session_id,
       cpu_time AS cpu_ms, total_elapsed_time AS elapsed_ms,
       logical_reads, reads, writes
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID AND database_id=DB_ID()
ORDER BY total_elapsed_time DESC;
```

**How to read the output:** Elapsed time includes waits; high elapsed/low CPU may be blocking, I/O or client flow. Repeat sparingly during comparable load. 

#### SQL Script 05 — Read exact Query Store text for the changed business query

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 05 — READ EXACT QUERY STORE TEXT FOR THE CHANGED BUSINESS QUERY */
DECLARE @QueryId bigint=0;
SELECT q.query_id,q.query_hash,qt.query_sql_text
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON qt.query_text_id=q.query_text_id
WHERE q.query_id=@QueryId;
```

**How to read the output:** Confirm the same SQL and parameterized statement participated in the before/after test. Redact literals. 

#### SQL Script 06 — Capture Query Store wait categories during the bad period

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 06 — CAPTURE QUERY STORE WAIT CATEGORIES DURING THE BAD PERIOD */
/* Query Store category totals are interval aggregated; focus on chosen plan IDs. */
SELECT TOP (30) w.plan_id, w.wait_category_desc,
       SUM(w.total_query_wait_time_ms) AS wait_ms
FROM sys.query_store_wait_stats w
JOIN sys.query_store_runtime_stats_interval i
  ON i.runtime_stats_interval_id=w.runtime_stats_interval_id
WHERE i.start_time >= DATEADD(hour,-2,SYSUTCDATETIME())
GROUP BY w.plan_id,w.wait_category_desc
ORDER BY wait_ms DESC;
```

**How to read the output:** Wait-category shifts identify SQL cost moved, but not the full client trace. 

#### SQL Script 07 — Count session pressure by application and status

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 07 — COUNT SESSION PRESSURE BY APPLICATION AND STATUS */
SELECT TOP (30) program_name,status,
       COUNT(*) AS sessions,
       SUM(open_transaction_count) AS reported_open_transactions
FROM sys.dm_exec_sessions
WHERE is_user_process=1
GROUP BY program_name,status ORDER BY sessions DESC;
```

**How to read the output:** Connection-pool and sleeping-session counts are context; pair with the client pool-wait and retry spans. 

#### SQL Script 08 — Inspect changed plan IDs before and after release

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 08 — INSPECT CHANGED PLAN IDS BEFORE AND AFTER RELEASE */
DECLARE @QueryId bigint=0; -- choose verified query ID
SELECT plan_id,query_id,is_forced_plan,
       last_compile_start_time,count_compiles
FROM sys.query_store_plan WHERE query_id=@QueryId;
```

**How to read the output:** The SQL plan can be faster while business p95 worsens due to another dependency. 

**Check the measurement clock:** Query Store intervals are historical aggregates; a live request is a momentary observation; server counters and index DMVs can be cumulative. Write the interval and any restart/scale event beside every exported result so the team does not compare unmatched units.

#### SQL Script 09 — Measure SQL wait categories for one confirmed plan

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 09 — MEASURE SQL WAIT CATEGORIES FOR ONE CONFIRMED PLAN */
DECLARE @PlanId bigint=0;
SELECT wait_category_desc,
       SUM(total_query_wait_time_ms) AS wait_ms,
       SUM(count_executions) AS executions_with_wait_category
FROM sys.query_store_wait_stats
WHERE plan_id=@PlanId
GROUP BY wait_category_desc ORDER BY wait_ms DESC;
```

**How to read the output:** The plan-level wait distribution does not report application network or serialization time. 

#### SQL Script 10 — Audit recently executed Query Store plan forcing status

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 10 — AUDIT RECENTLY EXECUTED QUERY STORE PLAN FORCING STATUS */
SELECT TOP (30) query_id,plan_id,is_forced_plan,
       plan_forcing_type_desc,last_execution_time
FROM sys.query_store_plan
WHERE last_execution_time>=DATEADD(hour,-4,SYSUTCDATETIME())
ORDER BY last_execution_time DESC;
```

**How to read the output:** A forced plan may be part of the release change even if SQL-only timing looks healthy. 

#### SQL Script 11 — Inspect index write usage for a suspected table

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 11 — INSPECT INDEX WRITE USAGE FOR A SUSPECTED TABLE */
DECLARE @ObjectId int=OBJECT_ID(N'dbo.SalesOrders'); -- replace safely
SELECT i.name,u.user_seeks,u.user_updates,
       u.last_user_seek,u.last_user_update
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats u
 ON u.database_id=DB_ID() AND u.object_id=i.object_id
 AND u.index_id=i.index_id
WHERE i.object_id=@ObjectId;
```

**How to read the output:** Counts since reset do not substitute for mixed-load replay and application trace correlation. 

#### SQL Script 12 — Review live lock pressure on writes

**Scope:** current database; check version and VIEW DATABASE PERFORMANCE STATE permissions. **Safety:** Diagnostic only; review permissions.

```sql
/* CASE 100 / SCRIPT 12 — REVIEW LIVE LOCK PRESSURE ON WRITES */
/* Read-only snapshot; interpret with isolation level and optimistic locking. */
SELECT r.session_id, r.blocking_session_id, r.wait_type,
       r.wait_time AS wait_ms, r.total_elapsed_time AS elapsed_ms,
       r.command
FROM sys.dm_exec_requests r
WHERE r.database_id=DB_ID() AND
      (r.blocking_session_id<>0 OR r.wait_type LIKE 'LCK%')
ORDER BY r.wait_time DESC;
```

**How to read the output:** Writes may be slowed by a newly added index or changed transaction duration. 

#### Example diagnostic output — hypothetical, not collected from SQL Server

| Illustrative observation | DBA inference (not proof) |
|---|---|
| Statement CPU drops by 60%; API p95 worsens fourfold | Internal metric and user metric disagree |
| Trace spans show pool wait and retry escalation | Work has moved outside the SQL statement |
| Rollback restores checkout p95 and no duplicate writes | Correctness and whole-transaction SLA govern closure |

These are illustrative interpretations, not exported DMV results. Contradictory evidence means reconsider the cause.

### 5. Stage 3 — Isolate root cause with differential diagnosis

Test rather than select these branches. Use representative parameters and an unchanged control.

| Competing explanation | Required discriminating evidence |
|---|---|
| Improvement is limited to one query while writes regress | Replay whole business transactions and inspect index/write/lock costs. |
| Retries, pooling or serialization dominate the tail | Join distributed tracing spans to SQL Query Store timings by sanitized correlation IDs. |
| Change violates correctness or freshness requirements | Run result parity and transactional invariant checks before any SLA signoff. |
| Numbers differ because comparison windows are unmatched | Rebuild before/after using equivalent request mix and confidence intervals. |

**Investigation branch 1 — Improvement is limited to one query while writes regress.** Replay whole business transactions and inspect index/write/lock costs. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 2 — Retries, pooling or serialization dominate the tail.** Join distributed tracing spans to SQL Query Store timings by sanitized correlation IDs. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 3 — Change violates correctness or freshness requirements.** Run result parity and transactional invariant checks before any SLA signoff. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

**Investigation branch 4 — Numbers differ because comparison windows are unmatched.** Rebuild before/after using equivalent request mix and confidence intervals. Record both confirming and contradictory evidence. In staging, change one variable at a time, preserving parameter mix; compare p95, throughput and writes.

#### Follow this decision path

- **IF** improvement is limited to one query while writes regress **→ THEN** Replay whole business transactions and inspect index/write/lock costs. The change branch stays closed until that evidence is corroborated.
- **IF** retries, pooling or serialization dominate the tail **→ THEN** Join distributed tracing spans to SQL Query Store timings by sanitized correlation IDs. The change branch stays closed until that evidence is corroborated.
- **IF** change violates correctness or freshness requirements **→ THEN** Run result parity and transactional invariant checks before any SLA signoff. The change branch stays closed until that evidence is corroborated.
- **IF** numbers differ because comparison windows are unmatched **→ THEN** Rebuild before/after using equivalent request mix and confidence intervals. The change branch stays closed until that evidence is corroborated.

**Root-cause statement format:** “At [UTC], [specific change or data condition] altered [plan/feature/workload behavior], observed as [supported SQL evidence] for [parameters/request mix]; this led to [customer impact]. Alternative explanations [X/Y] were tested and rejected because [measurements].” If only the first two clauses have evidence, label the finding *provisional*.

### 6. Stage 4 — Mitigate safely under incident command

If the release breaks customer SLOs or correctness, roll back the tested change path using pre-approved incident command, preserve trace and database evidence and stop unsafe automatic retries. Restore correctness before performance tuning.

Keep the change narrow. Record Query Store hints and plan forcing, prior scoped settings and feature flags. Name the operator, observation window and stop conditions: worse p95, errors, write slowdown, incorrect data or unaffordable cost.

#### Candidate change-control SQL — deliberately commented out

```sql
/* CASE 100 / CHANGE CONTROL — NOT EXECUTABLE AS PROVIDED. */
-- There is no safe universal SQL switch for an end-to-end regression.
-- Disable the specific feature flag or revert the verified deployment under approval.
-- Pause unsafe write retries if idempotency or commit status is uncertain.
```

**Approval gate:** Incident commander, DBA, application/data owners and—in cost-sensitive changes—cloud owner agree on scope, metrics and rollback. Never clear the global cache or disable durability reflexively.

**Rollback trigger:** Repeated representative windows violate p95, throughput or correctness. Restore the *recorded* prior state, then re-check errors, writes and idempotency.

### 7. Stage 5 — Apply the lasting correction

Define a release gate that covers p95/p99, successful transaction throughput, errors, idempotency, consistency, SQL resource costs, storage spend and rollback. Use tracing, canary releases and mixed workload replay as default DBA engineering practices.

Correct the underlying mechanism. Code-review the change, run representative staging replay, verify result parity and isolation, and measure p95 plus adjacent writes. Retain original feature settings for rollback.

#### Rollback illustration — not for direct production execution

```sql
/* CASE 100 / APPROVED REVERSION IDEA — COMMENTED BY DESIGN. */
-- Restore known-good app logic, cache settings and index/plan state.
-- Then canary the corrected implementation with distributed tracing,
-- correctness assertions and business p95/p99 acceptance gates.
```

#### Representative staging replay matrix

| Workload slice | What to hold constant | What to measure | Fail condition |
|---|---|---|---|
| Typical request | Params, input rows, cache state, session settings | CPU, reads, duration, app p95 | Correctness mismatch or p95 worse |
| Skewed/heavy tenant | Same heavy inputs and output cardinality | Plan choice, memory, waits, p99 | New spills, timeouts or excessive reads |
| Concurrent mixed load | Same successful requests/minute and write ratio | Worker usage, locks, log, errors, throughput | Write slowdown or business throughput loss |
| Cold/restart/rollover | Same retry and connection settings | Compile/capture behavior and first request | Surprise cold-path SLA breach |
| Cost and storage | Same data size and service tier | Index/storage footprint and Azure spend | Unapproved cost or storage growth |

Retain UTC logs and correlation IDs; mark unrun tests *not validated*. Start deployment with canaries and stop conditions.

### 8. Stage 6 — Verify, compare and close

A VALID feedback row or new index seek is not closure. Replay the same business mix. Use Query Store for SQL CPU/duration and application telemetry for p95, retries, throughput and correctness.

#### Fictional verification scorecard

| Measurement | Matched healthy baseline | Incident / unapproved test | Hypothetical validated outcome |
|---|---:|---:|---:|
| Target SQL duration | 210 ms | 90 ms | 120 ms |
| Checkout end-to-end p95 | 400 ms | 1.6 s | 430 ms |
| Successful orders/min | 1,050 | 720 | 1,030 |
| Duplicate-write incidents | 0 | 11 | 0 |

**Interpretation:** A column marked “bad test” means **reject the proposed change** even if read latency improved. Other hypothetical outcomes teach acceptance criteria, not predicted gains.

#### Editable incident closure report

**Incident ID:** ______  **First bad UTC:** ______  **Database/build/tier:** ______  **Primary endpoint and query ID:** ______

**Actual root cause and confidence:** ______  **Evidence ref/plan IDs:** ______  **Changes and approvers:** ______  **Observed risk:** ______

**Baseline vs after:** p95 ______ / ______; p99 ______ / ______; successful operations per minute ______ / ______; errors ______ / ______; query CPU ______ / ______; logical reads ______ / ______; write p95 ______ / ______; storage/cost ______ / ______.

**Correctness checks:** row-set parity ______; isolation/authorization ______; idempotency ______; error handling ______. **Rollback tested:** ______. **Owner for follow-up monitoring:** ______. **Status:** Open / Mitigated / Verified closed.

**Monitoring:** Alert on a sustained feature/resource symptom **plus** degraded p95/p99, errors or throughput; keep Query Store capture health visible.

### 9. Stage 7 — Instructor-led DBA laboratory

**Environment:** Use a disposable SQL Server 2025 / Azure SQL test instance matching the case platform. Use anonymized or synthetic test data and a controlled replay harness. Do not treat production as a sandbox, issue broad cache-clearing commands, alter globally shared settings, or demonstrate unsafe writes. Verify who can use Query Store/XE before attempting the exercise.

Run a local disposable service simulator with a SQL query and a separate artificial serialization or retry delay. Improve only the query and show the full API p95 may stay slow. Then correct the actual bottleneck and validate results and no duplicates. Use application-generated p95 rather than pretending SQL DMV data measures it.

#### Lab steps

1. **Baseline:** Record product/build, compatibility, Query Store state, user-facing p95/p99, SQL CPU/reads, successful writes and request count for an unchanged control query. Export sanitized plan/query evidence with a UTC timestamp.
2. **Reproduce:** Trigger only the intended query pattern or feature condition in the disposable lab. Run the relevant read-only SQL scripts above and capture real output; do not copy the illustrative incident values into a test report.
3. **Experiment:** Change one variable using a reviewed, approved staging-only operation. Record exactly what changed and why it isolates a hypothesis. Run typical and extreme parameter shapes and the mixed write workload.
4. **Verify:** Compare result-set parity and business transaction correctness first, then p95/p99, throughput, errors, CPU/reads, memory or waits, plan/feature evidence and cost.
5. **Revert:** Execute the lab rollback and compare the original metrics again. If a restart or Query Store reset invalidates the comparison, rerun the baseline rather than reporting a false win.

#### Pause & Inspect — instructor questions

- What output in this case establishes feature **eligibility**, and what establishes **benefit**?
- How would your conclusion change if the heaviest customers executed five times more often during the test?
- Which metric can only be captured by the application rather than a SQL Server DMV?
- Would your proposed fix still be acceptable if another important write transaction became 40% slower?
- Why is the tempting shortcut **improvement is limited to one query while writes regress** insufficient as a final conclusion without a controlled comparison?

#### Micro-Challenge — write the operator decision

In five sentences, present an incident-command recommendation for **An Optimization Looks Faster but Fails End-to-End SLAs**. Include the supported evidence, one competing hypothesis, a scoped mitigation, an explicit rollback trigger and the metric by which the product owner will judge success. Trade recommendations with another DBA and challenge assumptions about platform capabilities, data correctness and test windows.

#### Senior instructor debrief

A mature DBA should be able to say “the optimizer feature is working as designed, but this workload still needs better SQL,” without sounding defensive. Equally, they should be able to identify a genuine optimizer feedback or automatic tuning regression with precise plan/feedback history. Reward students for rejecting a change when the mixed workload fails, not only for making the target SELECT faster.

### 10. One-page emergency quick-fix card

| Field | On-call action |
|---|---|

| Symptom | A SQL statement benchmark improves while customer-visible p95, throughput or correctness becomes worse. |
| Scope | `ALL`; confirm exact engine/update policy, compatibility, Query Store visibility |
| First safe check | Engine/compatibility plus a known query or application metric and matched UTC window |
| Leading question | Improvement is limited to one query while writes regress? |
| Second hypothesis | Retries, pooling or serialization dominate the tail? |
| Containment | If the release breaks customer SLOs or correctness, roll back the tested change path using pre-approved incident command, preserve trace and database evidence and stop unsafe automatic retries. Restore correctness before performance tuning. |
| Permanent path | Define a release gate that covers p95/p99, successful transaction throughput, errors, idempotency, consistency, SQL resource costs, storage spend and rollback. Use tracing, canary releases and mixed workload replay as default DBA engineering practices. |
| Rollback | Exact recorded prior plan/config/deployment state, with owner/trigger |
| Closure | Correct results; p95/p99; successful throughput; errors; write impact; resource use/cost |

**Don’t do this:** Do not use cache clearing, blanket optimizer hinting, mass index creation, unapproved changes to durability/isolation, or automatic application of AI-recommended SQL as a substitute for root-cause evidence.

### 11. Editorial field notes and connected cases

**Related chapters:** Case 001, Case 003, Case 005, Case 028, Case 084, Case 099. Those cases cover adjacent mechanisms; use them to investigate a different bottleneck, not to copy their fix.

**Feature verification note:** The platform/prerequisite statements were checked against current Microsoft documentation during authoring. For a production change, confirm the release-specific documentation once more against the deployed engine build/update policy. In particular, availability of OPPO, optimized locking, DOP/CE feedback, and automatic index tuning is not uniform across SQL Server and Azure SQL.

**Documentation consulted for technical checks:** [Microsoft: Query Store monitoring](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store). This is an inline audit note, not a separate references chapter.

**Final instructor rule:** A feature can be available without being eligible, and eligible without improving the workload. An index or optimizer suggestion is a hypothesis until it passes a business-level, reproducible and reversible test.



# Appendix A — Universal Incident Intake Worksheet {#appendix-incident-intake}

Copy this worksheet into your incident ticket before collecting diagnostic data. Replace every placeholder with evidence; write **NOT COLLECTED** when unavailable rather than guessing.

| Field | Value to capture |
|---|---|
| Incident ID and UTC time | Ticket, first alert, last known healthy, diagnostic timestamps |
| Business impact | Endpoint, user journey, p50/p95/p99, errors, throughput, affected tenants |
| Estate and environment | Product version, CU, compatibility level, hosting model, Azure tier and limits |
| Change history | Deployment, plan/stats/index changes, jobs, failover, feature flags, scaling |
| SQL evidence | Query text/hash, plan_id, parameters, Query Store interval, reads, CPU, waits |
| Concurrency evidence | Sessions, transactions, blockers, deadlocks, latches, open transaction ages |
| Resource evidence | SQL and host CPU, memory grants, I/O file latency, log throughput, workers |
| Hypotheses and tests | Proposed cause, evidence for, evidence against, staging reproduction |
| Containment | Operator, approved change ID, expected impact, monitoring, rollback trigger |
| Permanent correction | SQL/app/index/stats/infrastructure action and owner |
| Closure | Baseline comparison, data correctness, read/write throughput, post-change alerts |

# Appendix B — Evidence Handoff Packet {#appendix-handoff}

A complete handoff makes the next DBA's investigation reproducible. Do not send only a screenshot of a red CPU chart.

```text
CASE: Case NNN — ...
INCIDENT UTC WINDOW: ...
AFFECTED PLATFORM / BUILD / COMPATIBILITY: ...
BUSINESS IMPACT: ...
QUERY / QUERY_HASH / PLAN_ID: ...
REPRESENTATIVE PARAMETER DISTRIBUTION: ...
APP-TO-DB TIMING BREAKDOWN: ...
SQL MEASUREMENTS: CPU, elapsed, logical reads, waits, executions ...
PLAN OBSERVATIONS: actual/estimated rows, predicates, lookups, spills ...
CONCURRENCY: active sessions, blockers, lock/latch resources ...
RECENT CHANGES: ...
PRIMARY HYPOTHESIS: ...
ALTERNATIVES EXCLUDED: ...
APPROVAL / CHANGE ID: ...
STAGING TEST RESULTS: read / write / correctness / rollback ...
POST-CHANGE VERIFICATION: ...
UNKNOWN OR NOT COLLECTED: ...
```

# Appendix C — Production Change and Rollback Gate {#appendix-change-gate}

Before an approved production change, confirm the following in the incident record:

- [ ] The exact SQL text, object, plan, application endpoint, or database setting is identified.
- [ ] The change owner and independent approver are named.
- [ ] The original state and recovery method are recorded and tested where feasible.
- [ ] Test data represents relevant table size, distribution, parameter skew, and concurrency.
- [ ] Before/after measurements include query CPU, logical reads, elapsed time, and business throughput.
- [ ] All changed result sets preserve required row counts, duplicates, ordering, boundary dates, and transactional invariants.
- [ ] INSERT/UPDATE/DELETE load and storage/log impact are evaluated for index or schema changes.
- [ ] A timed monitoring window, rollback owner, and explicit rollback trigger are documented.
- [ ] The incident record says which tests were actually run and which were not.

**Prohibited shortcuts:** Blind service restart, system-wide plan-cache clearing, unapproved `KILL`, unreviewed trace flags, indiscriminate `NOLOCK`, or automatic adoption of every missing-index recommendation.

# Appendix D — Cross-Case Troubleshooting Routes {#appendix-routes}

| Starting symptom | Related cases to consult |
|---|---|
| Many queries suddenly slow | [001](#case-001), [004](#case-004), [010](#case-010), [031](#case-031) |
| CPU pressure with normal request counts | [011](#case-011), [012](#case-012), [017](#case-017), [018](#case-018), [020](#case-020) |
| Large reads or scans | [009](#case-009), [013](#case-013), [021](#case-021), [023](#case-023), [027](#case-027) |
| Estimates and plan instability | [002](#case-002), [024](#case-024), [025](#case-025), [026](#case-026), [029](#case-029) |
| Indexes help reads but hurt writes | [022](#case-022), [027](#case-027), [028](#case-028), [037](#case-037) |
| Reader/writer or deadlock incidents | [031](#case-031), [032](#case-032), [033](#case-033), [035](#case-035), [038](#case-038) |
| Concurrency after SQL 2025 changes | [034](#case-034), [036](#case-036), [039](#case-039), [040](#case-040) |
| Analytics workload disappointing | [006](#case-006), [015](#case-015), [026](#case-026), [030](#case-030) |

# Appendix E — Working Glossary {#appendix-glossary}

| Term | Meaning in this playbook |
|---|---|
| Actual execution plan | Runtime execution-plan view that includes execution counters and observed rows where collected. |
| Cardinality estimation | Optimizer estimation of row counts, crucial to plan choice and memory grants. |
| DMV | Dynamic management view or function; many values are snapshots or cumulative counters. |
| Extended Events (XE) | Lightweight event infrastructure for collecting targeted engine events. |
| Key lookup | Additional access to a base row when the nonclustered index doesn't contain needed columns. |
| Logical reads | 8-KB page accesses from buffer pool, not a direct count of physical storage reads. |
| Optimized locking | Newer SQL Server transaction locking improvements that do not eliminate same-row write conflicts. |
| PSP optimization | Parameter Sensitive Plan optimization for eligible query patterns and engine versions. |
| Query Store | Database-level plan and runtime telemetry, subject to settings and retention. |
| RCSI | READ_COMMITTED_SNAPSHOT isolation behavior using row versions for read committed statements. |
| SARGability | Predicate form that allows efficient index search arguments to be considered. |
| Spinlock | Short internal synchronization primitive; requires time-delta evidence and workload correlation. |
| Version store | Storage of row versions for isolation and engine features; location depends on engine/ADR. |
| Wait type | The current or aggregated reason a task is waiting; diagnostic clue, not proof alone. |

# Appendix E.1 — Editorial and Lab Validation Checklist {#editorial-validation}

This compiled edition is suitable for structured review and training. Before external commercial publication, have a qualified reviewer perform a **script-by-script execution and supportability pass** for the intended SQL Server 2025 build, supported prior on-prem builds, Azure SQL Database, and Azure SQL Managed Instance. Verify deprecated DMVs, required permissions, Query Store version-specific columns, optimized-locking settings, Azure telemetry visibility, rollback examples, and all sample data assumptions. Render the intended paperback/Kindle editions separately and test navigation, page-breaks, code overflow and table readability on physical and small-screen layouts.

*End of the compiled Cases 001–100 training manuscript.*

# Appendix F — Platform, Feature and Evidence Map {#appendix-platform-map}

The platform tags in chapter mastheads describe **topic applicability**, not identical product features or permission grants. Always check build, compatibility level, service tier, account permissions, and current Microsoft documentation.

| Tag | Deployment | DBA access boundary | Especially relevant cases |
|---|---|---|---|
| ALL | Cross-platform troubleshooting pattern | Recreate diagnostics for each engine/service | 001–040, 041–047, 051–053, 055–056, 058, 060–064, 066, 068, 099–100 |
| SQL | SQL Server on-premises | OS, instance, and AG tooling with authorization | 019–020, 044–050, 054, 057, 059, 065–080 |
| VM | SQL Server on Azure VM | SQL plus Azure VM/storage telemetry | 020, 044, 071–080, 089–090 |
| HYB | Hybrid application/database network | Cross-region packet, DNS, driver, security and latency evidence | 071–080 |
| DB | Azure SQL Database | Database-scoped DMVs, Query Store and Azure metrics | 081–086, 091–094, 098 |
| MI | Azure SQL Managed Instance | MI service constraints; not all host controls are available | 087–088, 093–094 |
| SQL25 | SQL Server 2025 | Product/build and compatibility-level checks | 091–095, 098 |

## SQL Server 2025/2022 optimizer prerequisites

- Optional Parameter Plan Optimization (OPPO) is a compatibility-level 170 feature on supported platforms; verify the feature setting and statement eligibility.
- Parameter Sensitive Plan (PSP) optimization is associated with compatibility level 160 and has additional enhancements at level 170.
- Query Store status and capture policy affect what performance history and adaptive feedback can persist.
- Optimized locking availability and defaults differ between SQL Server 2025 and Azure SQL platforms; do not assume enabling it removes true hot-row conflicts.
- Resource Governor, Azure automatic tuning, and VM/host configuration have platform-specific administrative boundaries.

## Minimum production evidence packet

Capture: UTC timestamps and time zone, affected service and tenant, SQL Server version/build and database compatibility level, deployment history, query/plan identifiers, sanitized SQL/plan, permissions, concurrency, p95/p99 and business throughput, bottleneck metric samples, and change/rollback approvals.


# Subject Index — Case Locators {#subject-index}

*This edition uses linked **case numbers**, rather than page numbers, so the same index works in Markdown, Word, PDF and EPUB. Individual print volumes are paginated separately.*

- **Ad hoc queries** — [Case 014](#case-014), [Case 045](#case-045), [Case 095](#case-095)
- **Application latency** — [Case 003](#case-003), [Case 010](#case-010), [Case 055](#case-055), [Case 075](#case-075), [Case 079](#case-079), [Case 085](#case-085), [Case 100](#case-100)
- **Availability Groups** — [Case 071](#case-071), [Case 072](#case-072), [Case 073](#case-073), [Case 074](#case-074), [Case 075](#case-075), [Case 076](#case-076), [Case 078](#case-078)
- **Azure SQL Database** — [Case 035](#case-035), [Case 039](#case-039), [Case 061](#case-061), [Case 064](#case-064), [Case 066](#case-066), [Case 081](#case-081), [Case 082](#case-082), [Case 083](#case-083), [Case 084](#case-084), [Case 085](#case-085), [Case 086](#case-086), [Case 091](#case-091), [Case 092](#case-092), [Case 094](#case-094), [Case 098](#case-098)
- **Azure SQL Managed Instance** — [Case 044](#case-044), [Case 051](#case-051), [Case 057](#case-057), [Case 065](#case-065), [Case 066](#case-066), [Case 070](#case-070), [Case 087](#case-087), [Case 088](#case-088), [Case 093](#case-093), [Case 094](#case-094)
- **Azure Virtual Machines** — [Case 020](#case-020), [Case 044](#case-044), [Case 079](#case-079), [Case 089](#case-089), [Case 090](#case-090)
- **Backups** — [Case 059](#case-059)
- **Blocking chains** — [Case 010](#case-010), [Case 031](#case-031), [Case 033](#case-033), [Case 034](#case-034), [Case 035](#case-035), [Case 038](#case-038), [Case 040](#case-040)
- **Buffer pool and memory** — [Case 041](#case-041), [Case 044](#case-044), [Case 045](#case-045), [Case 046](#case-046), [Case 047](#case-047)
- **Cardinality estimation** — [Case 024](#case-024), [Case 026](#case-026), [Case 047](#case-047), [Case 091](#case-091), [Case 093](#case-093), [Case 097](#case-097)
- **Columnstore indexes** — [Case 030](#case-030)
- **Compatibility levels** — [Case 016](#case-016), [Case 025](#case-025), [Case 040](#case-040), [Case 091](#case-091), [Case 092](#case-092), [Case 093](#case-093), [Case 094](#case-094), [Case 096](#case-096), [Case 097](#case-097)
- **Compilation and recompile** — [Case 014](#case-014), [Case 018](#case-018), [Case 095](#case-095)
- **Concurrency** — [Case 004](#case-004), [Case 019](#case-019), [Case 031](#case-031), [Case 032](#case-032), [Case 034](#case-034), [Case 036](#case-036), [Case 037](#case-037), [Case 038](#case-038), [Case 040](#case-040)
- **CPU saturation** — [Case 011](#case-011), [Case 012](#case-012), [Case 015](#case-015), [Case 016](#case-016), [Case 019](#case-019), [Case 020](#case-020), [Case 081](#case-081)
- **CXPACKET and CXCONSUMER** — [Case 015](#case-015), [Case 068](#case-068)
- **Data I/O limits** — [Case 051](#case-051), [Case 054](#case-054), [Case 082](#case-082), [Case 087](#case-087), [Case 089](#case-089)
- **Deadlocks** — [Case 032](#case-032), [Case 066](#case-066)
- **Deep pagination** — [Case 008](#case-008)
- **Deployment regression** — [Case 005](#case-005), [Case 017](#case-017), [Case 064](#case-064), [Case 091](#case-091)
- **Disaster recovery** — [Case 071](#case-071), [Case 072](#case-072), [Case 073](#case-073), [Case 075](#case-075), [Case 076](#case-076), [Case 077](#case-077), [Case 078](#case-078)
- **Distributed Availability Groups** — [Case 078](#case-078)
- **DOP feedback** — [Case 096](#case-096)
- **Dynamic SQL** — [Case 014](#case-014), [Case 018](#case-018), [Case 095](#case-095)
- **Elastic pools** — [Case 086](#case-086)
- **End-to-end SLAs** — [Case 003](#case-003), [Case 055](#case-055), [Case 079](#case-079), [Case 099](#case-099), [Case 100](#case-100)
- **Execution plans** — [Case 002](#case-002), [Case 013](#case-013), [Case 017](#case-017), [Case 021](#case-021), [Case 022](#case-022), [Case 024](#case-024), [Case 025](#case-025), [Case 026](#case-026), [Case 027](#case-027), [Case 029](#case-029), [Case 062](#case-062), [Case 091](#case-091)
- **Extended Events** — [Case 006](#case-006), [Case 031](#case-031), [Case 032](#case-032), [Case 065](#case-065), [Case 066](#case-066), [Case 067](#case-067)
- **Failover and reconnection** — [Case 007](#case-007), [Case 075](#case-075)
- **File autogrowth** — [Case 049](#case-049), [Case 056](#case-056), [Case 057](#case-057), [Case 060](#case-060)
- **Filtered indexes** — [Case 029](#case-029)
- **Forced plans** — [Case 017](#case-017), [Case 062](#case-062)
- **Hash spills** — [Case 043](#case-043)
- **Hybrid connectivity** — [Case 074](#case-074), [Case 075](#case-075), [Case 076](#case-076), [Case 078](#case-078), [Case 079](#case-079), [Case 080](#case-080)
- **Implicit conversion** — [Case 009](#case-009), [Case 023](#case-023)
- **Index maintenance** — [Case 017](#case-017), [Case 028](#case-028), [Case 058](#case-058)
- **Index recommendations** — [Case 027](#case-027), [Case 028](#case-028), [Case 098](#case-098), [Case 099](#case-099)
- **Isolation levels** — [Case 035](#case-035), [Case 036](#case-036), [Case 039](#case-039), [Case 040](#case-040)
- **Key lookups** — [Case 022](#case-022)
- **Latch contention** — [Case 037](#case-037), [Case 048](#case-048), [Case 050](#case-050)
- **Linked servers** — [Case 080](#case-080)
- **Lock escalation** — [Case 034](#case-034)
- **Log shipping** — [Case 077](#case-077)
- **Log write saturation** — [Case 049](#case-049), [Case 052](#case-052), [Case 053](#case-053), [Case 083](#case-083)
- **Memory grant feedback** — [Case 047](#case-047)
- **Memory grants** — [Case 041](#case-041), [Case 042](#case-042), [Case 043](#case-043), [Case 046](#case-046), [Case 047](#case-047)
- **Optimized locking** — [Case 040](#case-040), [Case 094](#case-094)
- **Optional Parameter Plan Optimization (OPPO)** — [Case 092](#case-092)
- **Parallelism** — [Case 015](#case-015), [Case 068](#case-068), [Case 096](#case-096)
- **Parameter Sensitive Plan optimization (PSP)** — [Case 025](#case-025), [Case 093](#case-093)
- **Plan cache** — [Case 007](#case-007), [Case 014](#case-014), [Case 018](#case-018), [Case 045](#case-045), [Case 095](#case-095)
- **Query Store** — [Case 002](#case-002), [Case 005](#case-005), [Case 017](#case-017), [Case 024](#case-024), [Case 025](#case-025), [Case 061](#case-061), [Case 062](#case-062), [Case 063](#case-063), [Case 064](#case-064), [Case 096](#case-096), [Case 097](#case-097), [Case 098](#case-098)
- **Resource Governor** — [Case 070](#case-070)
- **RESOURCE_SEMAPHORE** — [Case 041](#case-041), [Case 046](#case-046)
- **Row versioning** — [Case 035](#case-035), [Case 039](#case-039)
- **Scalar UDFs** — [Case 016](#case-016)
- **Scheduler contention** — [Case 011](#case-011), [Case 019](#case-019), [Case 020](#case-020), [Case 069](#case-069), [Case 088](#case-088)
- **Serverless resume** — [Case 085](#case-085)
- **Shrink operations** — [Case 060](#case-060)
- **Sort spills** — [Case 042](#case-042)
- **Statistics** — [Case 017](#case-017), [Case 024](#case-024), [Case 026](#case-026), [Case 091](#case-091), [Case 097](#case-097)
- **Synchronous commit** — [Case 071](#case-071), [Case 076](#case-076)
- **tempdb** — [Case 039](#case-039), [Case 042](#case-042), [Case 043](#case-043), [Case 048](#case-048), [Case 049](#case-049), [Case 050](#case-050), [Case 090](#case-090)
- **Transaction log** — [Case 049](#case-049), [Case 052](#case-052), [Case 053](#case-053), [Case 057](#case-057), [Case 083](#case-083)
- **Virtual log files (VLFs)** — [Case 057](#case-057)
- **Wait statistics** — [Case 010](#case-010), [Case 015](#case-015), [Case 019](#case-019), [Case 031](#case-031), [Case 041](#case-041), [Case 051](#case-051), [Case 052](#case-052), [Case 054](#case-054), [Case 064](#case-064), [Case 067](#case-067), [Case 068](#case-068), [Case 069](#case-069), [Case 071](#case-071)
- **Worker threads** — [Case 015](#case-015), [Case 041](#case-041), [Case 070](#case-070), [Case 088](#case-088)
- **Write throughput** — [Case 028](#case-028), [Case 052](#case-052), [Case 053](#case-053), [Case 058](#case-058), [Case 098](#case-098), [Case 099](#case-099), [Case 100](#case-100)

# Diagnostic SQL Index {#diagnostic-sql-index}

*Find a case-specific diagnostic by its instructional script title. Commands marked as change-control or staging examples are not production-approved operations.*

### [Case 001 — Every Query Suddenly Becomes Slow](#case-001)

- SQL Script 01: Identify the database and SQL platform
- SQL Script 02: Current requests and waits
- SQL Script 03: Locate blocking sessions and open transactions
- SQL Script 04: Top CPU-consuming cached plans
- SQL Script 05: Recent high-duration Query Store statements
- SQL Script 07: Measure database-file latency over a short sample
- SQL Script 08: Confirm simple database responsiveness

### [Case 002 — One Query Is Slow While Others Remain Fast](#case-002)

- SQL Script 01: Verify which database and version you're investigating
- SQL Script 02: Check whether Query Store has useful history
- SQL Script 03: Locate the query ID from a recognizable SQL fragment
- SQL Script 04: Check whether the slow statement is active right now
- SQL Script 05: Compare Query Store execution statistics by plan and time window
- SQL Script 06: Retrieve Query Store plan status and XML
- SQL Script 07: Find the query's main wait categories
- SQL Script 08: Capture CPU and I/O for two parameter values in a test database
- SQL Script 09: Optional temporary plan forcing, intentionally disabled
- SQL Script 10: The explicit rollback (also disabled by default)
- SQL Script 11: Inspect statistics freshness on the affected table
- SQL Script 12: Query Store verification for the recent window

### [Case 003 — Queries Are Fast in SSMS but Slow in the Application](#case-003)

- SQL Script 01: Capture database, platform, and connection identity
- SQL Script 02: Examine the current request (SQL Server and Managed Instance)
- SQL Script 03: Read SET options in the **same application connection**
- SQL Script 04: See whether cached plans compiled with different options
- SQL Script 05: Check Query Store status
- SQL Script 06: Find the statement and its Query Store ID
- SQL Script 07: Compare successful and aborted executions by plan
- SQL Script 08: Inspect Query Store wait categories for the query
- SQL Script 09: Reproduce the exact parameterized call in a staging clone
- SQL Script 10: Review row counts and a bounded query pattern
- SQL Script 11: Show the intended typed parameter call
- SQL Script 12: Verify query performance over the recent window

### [Case 004 — Intermittent Slowdowns During Peak Business Hours](#case-004)

- SQL Script 01: Identify the environment and capture time
- SQL Script 02: Check Query Store settings
- SQL Script 03: See the shape of peak-hour query durations
- SQL Script 04: Find top resource consumers in a chosen peak window
- SQL Script 05: Query-level wait categories during the peak
- SQL Script 06: Current SQL requests, waits and blockers
- SQL Script 07: Identify the blocking chain
- SQL Script 08: Is runnable work piling up?
- SQL Script 09: Find currently running SQL Agent jobs
- SQL Script 10: Azure SQL Database only
- SQL Script 11: Azure SQL Managed Instance only
- SQL Script 12: Identify candidate slow files
- SQL Script 13: Optional safe testing scaffold for a batch redesign

### [Case 005 — Performance Collapses Immediately After Deployment](#case-005)

- SQL Script 01: Identify platform and capture a synchronized timestamp
- SQL Script 02: Inspect Query Store health
- SQL Script 03: Query Store timeline around the release
- SQL Script 04: Compare query IDs in clean before/after windows
- SQL Script 05: Look up the query and its recorded plans
- SQL Script 06: Check query-level wait categories
- SQL Script 07: Look at live requests and blocking
- SQL Script 08: Check potentially modified objects
- SQL Script 09: Examine statistics on a suspected table
- SQL Script 10: Find currently running SQL Agent jobs
- SQL Script 11: Azure SQL Database only: recent resource pressure
- SQL Script 12: Azure SQL Managed Instance only
- SQL Script 13: Use IO and TIME measurements in a safe test
- SQL Script 14: Optional Query Store plan forcing and explicit rollback
- SQL Script 15: Monitor the forcing outcome
- SQL Script 16: Confirm target-query performance after remediation

### [Case 006 — A Dashboard Becomes Slow as Data Grows](#case-006)

- SQL Script 01: Identify the database and engine (READ-ONLY)
- SQL Script 02: Approximate row count and data pages (READ-ONLY)
- SQL Script 03: Find candidate dashboard queries (READ-ONLY)
- SQL Script 04: Compare Query Store metrics across recent intervals (READ-ONLY)
- SQL Script 05: Baseline the current dashboard query (STAGING READ TEST)
- SQL Script 06: Candidate sargable date-range query (STAGING READ TEST)
- SQL Script 07: Retrieve captured Query Store plans (READ-ONLY)
- SQL Script 08: Investigate potential join fan-out (STAGING READ TEST)
- SQL Script 09: Example selective join for a regional report (STAGING READ TEST)
- SQL Script 10: Inspect indexes on the report table (READ-ONLY)
- SQL Script 11: Candidate index change (DISABLED; APPROVAL REQUIRED)
- SQL Script 12: Prototype the daily summary calculation (STAGING READ TEST)
- SQL Script 13: Azure SQL Database resource pressure (READ-ONLY)
- SQL Script 14: Reconcile old and candidate aggregation (STAGING TEST)
- SQL Script 15: Monitor query performance after the change (READ-ONLY)

### [Case 007 — First Execution After Restart Is Much Slower](#case-007)

- SQL Script 01: Identify the environment
- SQL Script 02: Database Engine process start time
- SQL Script 03: Repeat a representative read-only query
- SQL Script 04: Confirm Query Store status
- SQL Script 05: Find a Query Store ID for the slow statement
- SQL Script 06: Compare query duration and I/O by time window
- SQL Script 07: Cached query compilation and recent execution clues
- SQL Script 08: Check current database buffer-pool occupancy (optional)
- SQL Script 09: File-level I/O latency snapshot
- SQL Script 10: Check currently waiting requests
- SQL Script 11: Look for currently running SQL Agent jobs
- SQL Script 12: Recent Azure SQL Database resource pressure

### [Case 008 — Deep Pagination Gets Slower on Later Pages](#case-008)

- SQL Script 01: Environment fingerprint
- SQL Script 02: Approximate rows and relevant indexes
- SQL Script 03: Page 1 benchmark
- SQL Script 04: Page 1000 benchmark
- SQL Script 05: Inspect index key order
- SQL Script 06: Locate pagination SQL in Query Store
- SQL Script 07: Compare historical plan reads and duration
- SQL Script 08: Return the first page
- SQL Script 09: Fetch the next page using the cursor
- SQL Script 10: Previous page navigation
- SQL Script 11: Candidate covering ordered index (DO NOT EXECUTE IN PRODUCTION AS-IS)
- SQL Script 12: Customer-filtered keyset pagination
- SQL Script 13: Check non-unique dates (lab only)
- SQL Script 14: Verify adjacent pages return identical IDs (staging)
- SQL Script 15: Create disposable demonstration data (nonproduction only)
- SQL Script 16: Compare both algorithms against lab data
- SQL Script 17: Test an ordered lab index (nonproduction only)

### [Case 009 — Date-Range Searches Ignore an Available Index](#case-009)

- SQL Script 01: Environment and column definition
- SQL Script 02: Inspect the indexes that already exist
- SQL Script 03: Find likely statements in Query Store
- SQL Script 04: Compare duration, CPU and reads for the selected query
- SQL Script 05: Baseline the original query
- SQL Script 06: Optional actual plan in staging
- SQL Script 07: Candidate corrected query
- SQL Script 08: A parameterized example with explicit types
- SQL Script 09: Examine statistics on the date column
- SQL Script 10: A small self-contained boundary test
- SQL Script 11: Correctly form local-to-UTC boundaries (read-only)
- SQL Script 12: Candidate index (disabled by default)
- SQL Script 13: Verify original and corrected query row sets match
- SQL Script 14: Azure SQL Database resource context
- SQL Script 15: Targeted statistics maintenance (disabled by default)

### [Case 010 — A Tiny Query Waits for Seconds Despite Idle CPU](#case-010)

- SQL Script 01: Know which engine you are troubleshooting
- SQL Script 02: Spot waiting sessions and compare CPU with elapsed time
- SQL Script 03: Inspect currently waiting tasks
- SQL Script 04: Map blocked sessions to their identified blockers
- SQL Script 05: Examine session 91 without touching it
- SQL Script 06: Inspect transaction age and state
- SQL Script 07: Inspect locks held by the suspected blocker
- SQL Script 08: Inspect the most recent submitted batch
- SQL Script 09: Inspect runnable tasks on SQL Server / Azure VM / MI
- SQL Script 10: Investigate memory-grant requests
- SQL Script 11: Database-file I/O latency snapshot
- SQL Script 12: Identify active network-consumption waits
- SQL Script 13: Query Store wait categories for the slow statement
- SQL Script 14: Query Store runtime trend for the same query
- SQL Script 15: Azure SQL Database only
- SQL Script 16: Defensive transaction pattern (code-review illustration)
- SQL Script 17: Confirm whether blocking remains

### [Case 011 — SQL Server CPU Stays Near 100 Percent](#case-011)

- SQL Script 01: Confirm the environment and timestamp
- SQL Script 02: See active requests using CPU *now*
- SQL Script 03: Top cached statements by cumulative CPU
- SQL Script 04: Group cached statements by query hash
- SQL Script 05: Check Query Store status
- SQL Script 06: Top Query Store CPU plans in the last four hours
- SQL Script 07: Query Store plan timeline for one query
- SQL Script 08: Show Query Store plan XML for review
- SQL Script 09: Check runnable scheduler queues
- SQL Script 10: Sample compilation and request rates
- SQL Script 11: Check current waits, not just CPU
- SQL Script 12: Query Store waits for an identified query
- SQL Script 13: A CPU-heavy date filter (demonstration only)
- SQL Script 14: A typed half-open date range
- SQL Script 15: Inspect statistics freshness for a known table
- SQL Script 16: Candidate index change (disabled)
- SQL Script 17: Azure SQL Database resource utilization
- SQL Script 18: Azure SQL Managed Instance resource utilization
- SQL Script 19: Recheck the Query Store CPU baseline

### [Case 012 — CPU Spikes Despite Stable Transaction Volume](#case-012)

- SQL Script 01: Identify what you're investigating
- SQL Script 02: Take a ten-second counter sample
- SQL Script 03: Identify current expensive requests
- SQL Script 04: Rank cached statements by CPU per execution
- SQL Script 05: Compare the entire captured workload in two windows
- SQL Script 06: Identify the specific query whose CPU increased
- SQL Script 07: Compare Query Store plans for the suspect query
- SQL Script 08: Retrieve the captured plan XML
- SQL Script 09: Find expensive Query Store compile activity
- SQL Script 10: Look for short-lived cached plans and many ad hoc statements
- SQL Script 11: Inspect modification levels for relevant statistics
- SQL Script 12: Review existing indexes (don't add one blindly)
- SQL Script 13: Costly pattern to inspect (staging only)
- SQL Script 14: Candidate typed half-open range
- SQL Script 15: Optional temporary plan forcing (DISABLED)
- SQL Script 16: Monitor the forcing state (read-only)
- SQL Script 17: Azure SQL Database recent utilization
- SQL Script 18: Managed Instance utilization
- SQL Script 19: Before/after metrics for one specific Query Store query

### [Case 013 — Unexpected Table Scans Consume Excessive CPU](#case-013)

- SQL Script 01: Environment and timing
- SQL Script 02: Live CPU and read consumers
- SQL Script 03: Find expensive cached SQL statements
- SQL Script 04: Find the affected Query Store query ID
- SQL Script 05: Compare Query Store plans and average resource use
- SQL Script 06: Estimate row count using metadata
- SQL Script 07: Read index keys and included columns
- SQL Script 08: Controlled workload benchmark
- SQL Script 09: Capture actual plan in staging
- SQL Script 10: Compare customer selectivity in staging
- SQL Script 11: Inspect statistics freshness and modification counts
- SQL Script 12: Optional targeted statistics update (disabled)
- SQL Script 13: Candidate index (disabled until approved)
- SQL Script 14: Examine index usage and write activity signals
- SQL Script 15: Check Query Store metrics during a defined validation window
- SQL Script 16: Inspect missing-index suggestions (read-only)
- SQL Script 17: Azure SQL Database resource telemetry

### [Case 014 — Ad Hoc SQL Floods the Plan Cache](#case-014)

- SQL Script 01: Environment and database parameterization
- SQL Script 02: Cache distribution by object type and reuse
- SQL Script 03: Isolate single-use compiled ad hoc plans
- SQL Script 04: Inspect a bounded sample of actual single-use text
- SQL Script 05: Two-sample counter rates
- SQL Script 06: Strongly typed parameterized query (example)
- SQL Script 07: Evaluate optimize for ad hoc workloads (server-managed platforms)
- SQL Script 08: Inspect whether Query Store is capturing data

### [Case 015 — Excessive Parallelism Increases CPU and Waits](#case-015)

- SQL Script 01: Current parallelism settings
- SQL Script 02: Current requests with DOP, CPU and elapsed time
- SQL Script 03: Count active execution contexts
- SQL Script 04: Snapshot scheduler queues
- SQL Script 05: Parallelism wait counters (cumulative)
- SQL Script 06: A repeatable read-only DOP experiment
- SQL Script 07: Query Store hint: intentionally disabled
- SQL Script 08: Query Store plan and CPU evidence

### [Case 016 — Scalar Functions Make a Query CPU Bound](#case-016)

- SQL Script 01: Environment and scalar UDF configuration
- SQL Script 02: Function metadata and inlineability
- SQL Script 03: Per-function execution statistics
- SQL Script 04: Query Store: costly statements to investigate
- SQL Script 05: Example scalar UDF (staging DDL only)
- SQL Script 06: Scalar function version: baseline
- SQL Script 07: Inline TVF alternative (staging DDL only)
- SQL Script 08: Compare iTVF and direct set-based expression
- SQL Script 09: Exact keyed parity test (staging)
- SQL Script 10: Compare Query Store performance after rewrite

### [Case 017 — Statistics Maintenance Triggers New CPU Regressions](#case-017)

- SQL Script 01: Server/database context
- SQL Script 02: Statistics properties and sampling metadata
- SQL Script 03: Inspect a targeted histogram (example)
- SQL Script 04: Plan CPU and reads over recent time windows
- SQL Script 05: Retrieve the captured plan XML for review
- SQL Script 06: Targeted FULLSCAN trial (disabled)
- SQL Script 07: Filtered statistic trial (disabled)
- SQL Script 08: Temporary plan forcing and rollback (disabled)
- SQL Script 09: Inspect forcing status before/after change

### [Case 018 — Frequent Recompiles Saturate CPU](#case-018)

- SQL Script 01: Current environment and database settings
- SQL Script 02: Batch and compilation rates (10 seconds)
- SQL Script 03: Cached statements with high plan-generation count
- SQL Script 04: Example Extended Events session (disabled)
- SQL Script 05: Illustrative unnecessary recompile hint
- SQL Script 06: Candidate reusable parameterized statement
- SQL Script 07: Check existing Query Store coverage
- SQL Script 08: Query Store weighted CPU by plan

### [Case 019 — High Concurrency Causes Spinlock Contention](#case-019)

- SQL Script 01: Build and startup context
- SQL Script 02: Fifteen-second spinlock delta sampler
- SQL Script 03: Scheduler runnable queue snapshot
- SQL Script 04: Confirm whether any one query explains CPU
- SQL Script 05: Inspect cache churn as one possible correlate

### [Case 020 — Virtual Machine CPU Contention Slows SQL Server](#case-020)

- SQL Script 01: SQL Server/OS environment
- SQL Script 02: Scheduler monitor ring-buffer CPU samples
- SQL Script 03: Scheduler queues and worker counts
- SQL Script 04: Active SQL requests by CPU and elapsed time
- SQL Script 05: NUMA and scheduler placement
- SQL Script 06: Query Store CPU by historical time interval

### [Case 021 — A Query Scans Millions of Rows Instead of Seeking](#case-021)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Find expensive cached statements without scanning all plan XML
- SQL Script 03: Inventory actual index keys and INCLUDE columns
- SQL Script 04: Review statistics age and modification counters
- SQL Script 05: Query Store: compare plan-level CPU, reads and duration
- SQL Script 06: Controlled A/B: predicate rewrite against staged Orders data
- SQL Script 07: Candidate selective index — disabled until staging confirms benefit
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 022 — Key Lookups Dominate an Execution Plan](#case-022)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Find expensive cached statements without scanning all plan XML
- SQL Script 03: Inventory actual index keys and INCLUDE columns
- SQL Script 04: Review statistics age and modification counters
- SQL Script 05: Query Store: compare plan-level CPU, reads and duration
- SQL Script 06: Index access observations since last counter reset
- SQL Script 07: STAGING: reproduce the lookup-heavy query with reads and timing
- SQL Script 08: Candidate covering index and exact reversal (disabled)
- SQL Script 09: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 023 — Implicit Conversion Prevents Index Usage](#case-023)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Inspect CustomerCode type, length and collation
- SQL Script 03: Find expensive cached statements without scanning all plan XML
- SQL Script 04: Query Store: compare plan-level CPU, reads and duration
- SQL Script 05: Inspect ONLY the chosen Query Store plans for conversion text
- SQL Script 06: STAGING: reproduce mismatched versus matching RPC types
- SQL Script 07: Optional conversion-specific XE collection: deliberately disabled
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 024 — Outdated Statistics Produce Bad Row Estimates](#case-024)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Review statistics age and modification counters
- SQL Script 03: Inventory actual index keys and INCLUDE columns
- SQL Script 04: Query Store: compare plan-level CPU, reads and duration
- SQL Script 05: Review database automatic statistics settings
- SQL Script 06: Focused histogram for a known statistics object (read-only)
- SQL Script 07: Controlled statistics correction — deliberately disabled
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 025 — Parameter-Sensitive Plans Cause Unstable Runtime](#case-025)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Review statistics age and modification counters
- SQL Script 03: Query Store: compare plan-level CPU, reads and duration
- SQL Script 04: Show PSP dispatcher and variant relationships when supported
- SQL Script 05: Inspect optimizer-level feature configuration
- SQL Script 06: STAGING: compare representative typed parameter executions
- SQL Script 07: Optional targeted workaround — comments only
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 026 — Cardinality Estimation Gets a Skewed Join Wrong](#case-026)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Inventory actual index keys and INCLUDE columns
- SQL Script 03: Review statistics age and modification counters
- SQL Script 04: Query Store: compare plan-level CPU, reads and duration
- SQL Script 05: Inspect key constraints and relational assumptions
- SQL Script 06: STAGING: independent count to detect many-to-many surprises
- SQL Script 07: Targeted statistics experiment — disabled DDL
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 027 — A Missing Covering Index Causes Excessive Reads](#case-027)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Inventory actual index keys and INCLUDE columns
- SQL Script 03: Find expensive cached statements without scanning all plan XML
- SQL Script 04: Query Store: compare plan-level CPU, reads and duration
- SQL Script 05: Index usage: reads and updates (counters reset)
- SQL Script 06: Index space estimate from current metadata
- SQL Script 07: STAGING: measure read-heavy report before and after
- SQL Script 08: Candidate minimal covering index — disabled change
- SQL Script 09: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 028 — Too Many Indexes Make Inserts and Updates Slow](#case-028)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Inventory actual index keys and INCLUDE columns
- SQL Script 03: Index read/write counters with reset caveat
- SQL Script 04: Per-index operational activity (read only)
- SQL Script 05: Index footprint by reserved pages
- SQL Script 06: Constraint safety: never treat these as disposable indexes
- SQL Script 07: Query Store: compare plan-level CPU, reads and duration
- SQL Script 08: Controlled staged removal and exact restoration — disabled

### [Case 029 — The Optimizer Refuses to Use a Filtered Index](#case-029)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Read the actual filtered index definition and columns
- SQL Script 03: Review statistics age and modification counters
- SQL Script 04: Query Store: compare plan-level CPU, reads and duration
- SQL Script 05: Inspect SET options in the real execution context
- SQL Script 06: STAGING: compare literal and parameterized predicates
- SQL Script 07: Candidate separate Pending path with logical safety
- SQL Script 08: Candidate filtered index (disabled DDL)
- SQL Script 09: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 030 — Columnstore Analytics Runs Slower Than Expected](#case-030)

- SQL Script 01: Capture environment, compatibility and Query Store state
- SQL Script 02: Columnstore index and partition inventory
- SQL Script 03: Compressed rowgroups: volume, deletes and state
- SQL Script 04: Summarize rowgroup health by partition and state
- SQL Script 05: Query Store: compare plan-level CPU, reads and duration
- SQL Script 06: STAGING: benchmark analytic query and input projection
- SQL Script 07: Targeted rowgroup maintenance — disabled state-changing example
- SQL Script 08: Staging-only: prove row-set equivalence with EXCEPT both ways

### [Case 031 — A Blocking Chain Freezes an Entire Application](#case-031)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Find sleeping sessions that could be head blockers
- SQL Script 07: Trace positive session IDs toward the root blocker
- SQL Script 08: Show lock waiter / grant relationships for the database
- SQL Script 09: Capture a bounded SQL statement sample for active waiters
- SQL Script 10: Measure number and age of currently blocked requests

### [Case 032 — Deadlock Victim Error 1205 Interrupts Transactions](#case-032)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Read deadlock XML from system_health (SQL Server / MI)
- SQL Script 07: Inspect existing database XE targets (Azure SQL Database)
- SQL Script 08: Review recent error events already stored in Query Store (context only)
- SQL Script 09: Inspect current lock owners and waiters around reproducer
- SQL Script 10: Inventory relevant isolation settings

### [Case 033 — An Idle Session Holds Locks for Minutes](#case-033)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Identify sleeping user sessions with outstanding transactions
- SQL Script 07: Tie the session to the active transaction ID
- SQL Script 08: Locate blocked requests whose blocker is sleeping
- SQL Script 09: Inspect the most recent input buffer carefully (optional)
- SQL Script 10: Show locks held by one identified session

### [Case 034 — Lock Escalation Causes Sudden Blocking](#case-034)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Look for broad granted and waiting object locks
- SQL Script 07: Estimate index-level lock and leaf modification activity
- SQL Script 08: Inspect current transaction footprint and long DML
- SQL Script 09: Check if a lock-escalation XE session is already configured (server / MI)
- SQL Script 10: Inspect index keys for the affected cleanup predicate

### [Case 035 — Readers Block Writers or Writers Block Readers](#case-035)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Inspect isolation and versioning configuration
- SQL Script 07: List active sessions and transaction isolation levels
- SQL Script 08: Summarize lock modes for current database
- SQL Script 09: Measure traditional tempdb version-store usage
- SQL Script 10: Review plan-cache statement text for intentional locking hints

### [Case 036 — Serializable Transactions Create a Hotspot](#case-036)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Find serializable sessions with open work
- SQL Script 07: Find current key-range lock requests
- SQL Script 08: Inspect unique indexes for voucher protection
- SQL Script 09: Check current waits and transaction ages for range-lock holders
- SQL Script 10: Review selective predicate-supporting indexes

### [Case 037 — Last-Page Insert Contention Slows High-Volume Inserts](#case-037)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Find current PAGELATCH_EX waits
- SQL Script 07: Compare memory latch waits with I/O latch waits
- SQL Script 08: Measure index-specific latch waits and inserts
- SQL Script 09: Inspect leading index keys and index types
- SQL Script 10: Version-gated sequential-key configuration inventory

### [Case 038 — Application Timeouts Leave Transactions Open](#case-038)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Identify old open transactions linked to inactive requests
- SQL Script 07: Relate waiters to suspected timed-out sessions
- SQL Script 08: Inventory active XE sessions for attention events (server / MI)
- SQL Script 09: Check currently running applications by name and wait
- SQL Script 10: Check database isolation and ADR configuration

### [Case 039 — Snapshot Isolation Causes Version Store Pressure](#case-039)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Capture versioning options and ADR support
- SQL Script 07: Measure traditional tempdb version-store pages for the database
- SQL Script 08: Measure ADR persistent version store (version-gated)
- SQL Script 09: Inspect long version-dependent transactions and XSNs
- SQL Script 10: Inspect user database file allocation for ADR PVS capacity

### [Case 040 — Hot-Row Updates Still Serialize Under Optimized Locking](#case-040)

- SQL Script 01: Identify the engine, database options and collection time
- SQL Script 02: See active requests, wait type and blocker identifiers
- SQL Script 03: Capture currently waiting tasks without assuming every wait is a lock
- SQL Script 04: Find open transactions even when the owning request is sleeping
- SQL Script 05: Inspect granted and waiting locks for an affected database
- SQL Script 06: Check optimized-locking / ADR state without invalid old-version columns
- SQL Script 07: Inspect hot writer requests and wait resources
- SQL Script 08: Look for transaction-ID lock resources on supporting engines
- SQL Script 09: Compare waiting tasks for lock versus latch bottlenecks
- SQL Script 10: Review index uniqueness and leading key for hot inventory row

### [Case 041 — RESOURCE_SEMAPHORE Waits Make Queries Stall](#case-041)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: See running and waiting requests
- SQL Script 03: Find relevant cumulative server waits
- SQL Script 04: Azure SQL Database-scoped wait evidence
- SQL Script 05: Collect memory grant pressure counters
- SQL Script 06: Inspect resource semaphore headroom
- SQL Script 07: Inspect pending and granted workspace memory
- SQL Script 08: Inspect cached plans for large memory grants
- SQL Script 09: Identify running SQL text only when authorized
- SQL Script 10: Locate engine memory consumers
- SQL Script 11: Find high-read, high-CPU cached statements
- SQL Script 12: Query Store weighted duration and CPU by interval
- SQL Script 13: Candidate query-scoped memory grant cap, disabled
- SQL Script 14: Controlled query-level STATISTICS IO/TIME comparison

### [Case 042 — Sort Spills Flood tempdb](#case-042)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Find high-read, high-CPU cached statements
- SQL Script 03: Rank plans by reported spill pages
- SQL Script 04: Inspect pending and granted workspace memory
- SQL Script 05: Break down tempdb space consumers
- SQL Script 06: Find active sessions allocating tempdb pages
- SQL Script 07: Compare tempdb session allocations
- SQL Script 08: Verify available Extended Events rather than assuming names
- SQL Script 09: Illustrative controlled sort test
- SQL Script 10: Inspect relevant statistics metadata
- SQL Script 11: Inspect candidate indexes before a new one
- SQL Script 12: Measured candidate covering index, disabled
- SQL Script 13: Controlled query-level STATISTICS IO/TIME comparison

### [Case 043 — Hash Join Spills Cause Sudden Slowdowns](#case-043)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Find high-read, high-CPU cached statements
- SQL Script 03: Rank plans by reported spill pages
- SQL Script 04: Inspect pending and granted workspace memory
- SQL Script 05: Break down tempdb space consumers
- SQL Script 06: Find active sessions allocating tempdb pages
- SQL Script 07: Verify available Extended Events rather than assuming names
- SQL Script 08: Illustrative controlled hash-join test
- SQL Script 09: Inspect relevant statistics metadata
- SQL Script 10: Inspect candidate indexes before a new one
- SQL Script 11: Query Store weighted duration and CPU by interval
- SQL Script 12: Controlled query-level STATISTICS IO/TIME comparison

### [Case 044 — The Operating System Pressures SQL Server Memory](#case-044)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Check SQL Server process memory pressure flags
- SQL Script 03: Inspect OS-visible physical memory pressure
- SQL Script 04: Read max/min server memory settings
- SQL Script 05: Locate engine memory consumers
- SQL Script 06: Collect memory grant pressure counters
- SQL Script 07: See running and waiting requests
- SQL Script 08: Find relevant cumulative server waits
- SQL Script 09: Find high-read, high-CPU cached statements
- SQL Script 10: Query Store weighted duration and CPU by interval
- SQL Script 11: Approved-only max-server-memory example
- SQL Script 12: Controlled query-level STATISTICS IO/TIME comparison

### [Case 045 — Plan Cache Bloat Wastes SQL Server Memory](#case-045)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Locate engine memory consumers
- SQL Script 03: Describe cache use and single-use ad hoc plans
- SQL Script 04: Measure single-use ad hoc plan share
- SQL Script 05: Strongly typed parameterization example
- SQL Script 06: Find high-read, high-CPU cached statements
- SQL Script 07: Query Store weighted duration and CPU by interval
- SQL Script 08: Check SQL Server process memory pressure flags
- SQL Script 09: Inspect OS-visible physical memory pressure
- SQL Script 10: Collect memory grant pressure counters
- SQL Script 11: Identify running SQL text only when authorized
- SQL Script 12: Controlled query-level STATISTICS IO/TIME comparison

### [Case 046 — One Query Requests an Enormous Memory Grant](#case-046)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Inspect pending and granted workspace memory
- SQL Script 03: Inspect cached plans for large memory grants
- SQL Script 04: Inspect resource semaphore headroom
- SQL Script 05: Collect memory grant pressure counters
- SQL Script 06: See running and waiting requests
- SQL Script 07: Identify running SQL text only when authorized
- SQL Script 08: Find high-read, high-CPU cached statements
- SQL Script 09: Query Store weighted duration and CPU by interval
- SQL Script 10: Inspect relevant statistics metadata
- SQL Script 11: Break down tempdb space consumers
- SQL Script 12: Rank plans by reported spill pages
- SQL Script 13: Candidate query-scoped memory grant cap, disabled
- SQL Script 14: Controlled query-level STATISTICS IO/TIME comparison

### [Case 047 — Memory Grant Feedback Does Not Stabilize Performance](#case-047)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Check memory grant feedback feature settings
- SQL Script 03: Inspect persistent Query Store plan feedback
- SQL Script 04: Verify available Extended Events rather than assuming names
- SQL Script 05: Controlled parameter-variation test statement
- SQL Script 06: Inspect pending and granted workspace memory
- SQL Script 07: Query Store weighted duration and CPU by interval
- SQL Script 08: Find high-read, high-CPU cached statements
- SQL Script 09: Rank plans by reported spill pages
- SQL Script 10: Inspect relevant statistics metadata
- SQL Script 11: Controlled query-level STATISTICS IO/TIME comparison
- SQL Script 12: Candidate query-level feedback experiment, disabled

### [Case 048 — tempdb Allocation Latches Limit Throughput](#case-048)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: See running and waiting requests
- SQL Script 03: Locate active tempdb PAGELATCH waiters
- SQL Script 04: Classify tempdb page resources on supported builds
- SQL Script 05: Inspect tempdb file sizes and growth policy
- SQL Script 06: Break down tempdb space consumers
- SQL Script 07: Find active sessions allocating tempdb pages
- SQL Script 08: Representative app activity by session
- SQL Script 09: Compare tempdb file I/O and stalls
- SQL Script 10: Find relevant cumulative server waits
- SQL Script 11: Controlled tempdb multiple-data-file template
- SQL Script 12: Controlled query-level STATISTICS IO/TIME comparison

### [Case 049 — tempdb Log Growth Interrupts Batch Processing](#case-049)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Inspect tempdb file sizes and growth policy
- SQL Script 03: Inspect tempdb file allocation and autogrowth
- SQL Script 04: Measure tempdb log usage
- SQL Script 05: Find transactions retaining tempdb log records
- SQL Script 06: Compare tempdb file I/O and stalls
- SQL Script 07: Discover file size change XE event
- SQL Script 08: Break down tempdb space consumers
- SQL Script 09: See running and waiting requests
- SQL Script 10: Find relevant cumulative server waits
- SQL Script 11: Approved-only tempdb growth configuration template
- SQL Script 12: Controlled query-level STATISTICS IO/TIME comparison

### [Case 050 — tempdb Metadata Contention Slows Temporary Table Workloads](#case-050)

- SQL Script 01: Capture engine, database and UTC time
- SQL Script 02: Locate active tempdb PAGELATCH waiters
- SQL Script 03: Classify tempdb page resources on supported builds
- SQL Script 04: Check memory-optimized tempdb metadata state
- SQL Script 05: Representative app activity by session
- SQL Script 06: Identify highly active sessions using tempdb
- SQL Script 07: Inspect tempdb file sizes and growth policy
- SQL Script 08: Break down tempdb space consumers
- SQL Script 09: See running and waiting requests
- SQL Script 10: Compare tempdb file I/O and stalls
- SQL Script 11: Staging-only temp-table reuse pattern
- SQL Script 12: Memory-optimized tempdb metadata option, disabled
- SQL Script 13: Controlled query-level STATISTICS IO/TIME comparison

### [Case 051 — PAGEIOLATCH Waits Indicate Slow Reads](#case-051)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Capture active I/O page waits
- SQL Script 06: Compare historical I/O related waits
- SQL Script 07: Inspect the target query logical and physical reads
- SQL Script 08: Find missing selectivity in index definitions
- SQL Script 09: Inspect index size and partition row counts
- SQL Script 10: Review Azure SQL Database resource saturation
- SQL Script 11: Inspect the current database file placements
- SQL Script 12: Inspect the captured plan without executing a heavy replay

### [Case 052 — WRITELOG Waits Delay Every Commit](#case-052)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Measure log files separately from data files
- SQL Script 06: Identify current write-log requests
- SQL Script 07: Compare log space and active usage
- SQL Script 08: Check log reuse reason
- SQL Script 09: Sample log flush counters cautiously
- SQL Script 10: Inspect current database log properties
- SQL Script 11: Identify log-heavy SQL from Query Store
- SQL Script 12: Inspect Azure SQL Database log resource pressure

### [Case 053 — Large Transactions Saturate Log Throughput](#case-053)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Identify active log-intensive transactions
- SQL Script 06: Associate transaction owners with sessions
- SQL Script 07: Check transaction-log capacity and active usage
- SQL Script 08: Find the log truncation constraint
- SQL Script 09: Inspect SQL Server AG send and redo queues
- SQL Script 10: Sample current user transactions before mitigation
- SQL Script 11: Demonstrate restartable batch concept
- SQL Script 12: Verify data rows per batch with a read-only control

### [Case 054 — IO_COMPLETION Waits Persist During Data Operations](#case-054)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Capture current I/O-related request waits
- SQL Script 06: Check tempdb task-space consumption
- SQL Script 07: Inspect tempdb session-space usage
- SQL Script 08: Inspect tempdb I/O by file
- SQL Script 09: Read stored Query Store plan XML for sort/hash warnings
- SQL Script 10: Examine tempdb free/allocated file space
- SQL Script 11: Inspect relevant waits over two timestamps
- SQL Script 12: Measure staged ETL statement cost

### [Case 055 — ASYNC_NETWORK_IO Waits Slow Result Delivery](#case-055)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Find connections with network wait
- SQL Script 06: Inspect transport and packet counters
- SQL Script 07: List large-result queries from Query Store
- SQL Script 08: Compare current wait and blocking state
- SQL Script 09: Inspect candidate result-set columns
- SQL Script 10: Demonstrate narrow ordered result projection
- SQL Script 11: Inspect Azure database resource counters
- SQL Script 12: Compare batch and query wait totals

### [Case 056 — File Autogrowth Pauses Production Queries](#case-056)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Inspect current files and growth settings
- SQL Script 06: Check used transaction-log space
- SQL Script 07: Check the log reuse wait
- SQL Script 08: Locate file I/O before and after growth
- SQL Script 09: Review current request stalls
- SQL Script 10: Review database engine warnings
- SQL Script 11: Document approved proactive growth without executing it
- SQL Script 12: Track approximate data pages by partition

### [Case 057 — Too Many Virtual Log Files Slow Recovery](#case-057)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Summarize VLF count and active log footprint
- SQL Script 06: List VLF distribution by physical file
- SQL Script 07: Group VLF counts by size
- SQL Script 08: Inspect log file growth policy
- SQL Script 09: Check log reuse constraints
- SQL Script 10: Inspect history of last backup/log backups
- SQL Script 11: Measure log file write/read lifetime metrics
- SQL Script 12: Illustrate a future growth policy without changing files

### [Case 058 — Index Maintenance Competes with OLTP Work](#case-058)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Find active index maintenance requests
- SQL Script 06: Find affected indexes and approximate size
- SQL Script 07: Inspect targeted index physical properties
- SQL Script 08: Inspect index workload usage
- SQL Script 09: Check database file write deltas while maintenance runs
- SQL Script 10: Inspect OLTP blocking while maintenance overlaps
- SQL Script 11: Demonstrate a targeted maintenance command, disabled
- SQL Script 12: Check Azure resource pressure during index work

### [Case 059 — Backups Consume the I/O Bandwidth Needed by Queries](#case-059)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Find current backup requests
- SQL Script 06: Inspect backup history for this database
- SQL Script 07: Find backup target devices (sanitize paths)
- SQL Script 08: Sample backup-related server waits
- SQL Script 09: Observe source database I/O
- SQL Script 10: Review backup compression configuration
- SQL Script 11: Show safe example BACKUP syntax as disabled change
- SQL Script 12: Assess concurrent SQL request latency

### [Case 060 — Frequent File Shrinks Trigger Repeat Performance Problems](#case-060)

- SQL Script 01: Establish the evidence timestamp and engine context
- SQL Script 02: Inspect live requests and individual waits
- SQL Script 03: Compare captured Query Store runtime intervals
- SQL Script 04: Measure database file-level I/O and separate read from write latency
- SQL Script 05: Check AUTO_SHRINK database settings
- SQL Script 06: Compare file size and growth policy
- SQL Script 07: Inspect used vs allocated database pages
- SQL Script 08: Check SQL Agent job history for shrink operations
- SQL Script 09: Locate ongoing shrink requests
- SQL Script 10: Review index physical condition after changes
- SQL Script 11: Inspect growth and I/O symptoms
- SQL Script 12: Disabled maintenance change example

### [Case 061 — Query Store Stops Capturing Important Evidence](#case-061)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check effective Query Store state and capture policy
- SQL Script 03: Count captured plans and queries over recent hours
- SQL Script 04: Inspect Query Store query context and compile counts
- SQL Script 05: Rank Query Store statements by recent total CPU and duration
- SQL Script 06: Find a query by text, preserving query IDs and plan context
- SQL Script 07: Confirm database Query Store wait collection option
- SQL Script 08: Inventory configured server-scoped Extended Events sessions
- SQL Script 09: See what current requests wait for
- SQL Script 10: Change-controlled Query Store policy example (disabled)
- SQL Script 11: Inspect Query Store storage usage and freshness
- SQL Script 12: Report interval-level execution counts for one query

### [Case 062 — A Forced Plan Becomes Worse as Data Changes](#case-062)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check effective Query Store state and capture policy
- SQL Script 03: Review plan forcing state and failures
- SQL Script 04: Find a query by text, preserving query IDs and plan context
- SQL Script 05: Compare one query across plans and representative windows
- SQL Script 06: Rank Query Store statements by recent total CPU and duration
- SQL Script 07: Summarize Query Store waits by plan and time interval
- SQL Script 08: Check Query Store hints without applying changes
- SQL Script 09: See what current requests wait for
- SQL Script 10: Documented force/unforce workflow (disabled)
- SQL Script 11: Count captured plans and queries over recent hours
- SQL Script 12: Sample visible schedulers and runnable queues

### [Case 063 — A Critical Query Is Missing from Query Store](#case-063)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check effective Query Store state and capture policy
- SQL Script 03: Find a query by text, preserving query IDs and plan context
- SQL Script 04: Inspect Query Store query context and compile counts
- SQL Script 05: Count captured plans and queries over recent hours
- SQL Script 06: Rank Query Store statements by recent total CPU and duration
- SQL Script 07: Confirm database Query Store wait collection option
- SQL Script 08: Inventory configured server-scoped Extended Events sessions
- SQL Script 09: Inspect Azure SQL Database database-scoped XE sessions
- SQL Script 10: Create a narrow XE sample only after approval (disabled)
- SQL Script 11: See what current requests wait for
- SQL Script 12: Report interval-level execution counts for one query

### [Case 064 — Query-Level Wait Patterns Change After a Release](#case-064)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check effective Query Store state and capture policy
- SQL Script 03: Confirm database Query Store wait collection option
- SQL Script 04: Summarize Query Store waits by plan and time interval
- SQL Script 05: Rank Query Store statements by recent total CPU and duration
- SQL Script 06: Compare one query across plans and representative windows
- SQL Script 07: See what current requests wait for
- SQL Script 08: Measure wait statistics over an interval without clearing counters
- SQL Script 09: Find a query by text, preserving query IDs and plan context
- SQL Script 10: Sample visible schedulers and runnable queues
- SQL Script 11: Inventory configured server-scoped Extended Events sessions
- SQL Script 12: Count captured plans and queries over recent hours

### [Case 065 — Extended Events Collection Adds Too Much Overhead](#case-065)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Inventory configured server-scoped Extended Events sessions
- SQL Script 03: Inspect XE session runtime health and event loss
- SQL Script 04: Correlate captured event volume and event drops
- SQL Script 05: Check XE event-file and ring-buffer targets
- SQL Script 06: List XE event metadata for targeted design
- SQL Script 07: See what current requests wait for
- SQL Script 08: Measure wait statistics over an interval without clearing counters
- SQL Script 09: Sample visible schedulers and runnable queues
- SQL Script 10: Create a narrow XE sample only after approval (disabled)
- SQL Script 11: Rank Query Store statements by recent total CPU and duration
- SQL Script 12: Review configured server XE targets and rotation policy

### [Case 066 — Deadlock Graphs Are Missing During an Incident](#case-066)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Inventory configured server-scoped Extended Events sessions
- SQL Script 03: Read existing system_health deadlock graphs on SQL Server/MI
- SQL Script 04: Check XE event-file and ring-buffer targets
- SQL Script 05: Inspect XE session runtime health and event loss
- SQL Script 06: Inspect Azure SQL Database database-scoped XE sessions
- SQL Script 07: Inspect database-scoped XE deadlock capture in Azure SQL Database
- SQL Script 08: List XE event metadata for targeted design
- SQL Script 09: Azure database-scoped deadlock session example (disabled)
- SQL Script 10: See what current requests wait for
- SQL Script 11: Inspect the system_health session state without modifying it
- SQL Script 12: Create a narrow XE sample only after approval (disabled)

### [Case 067 — Lifetime Wait Stats Point to the Wrong Bottleneck](#case-067)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Measure wait statistics over an interval without clearing counters
- SQL Script 03: See what current requests wait for
- SQL Script 04: Sample visible schedulers and runnable queues
- SQL Script 05: Check current SQL request CPU relative to duration
- SQL Script 06: Summarize Query Store waits by plan and time interval
- SQL Script 07: Rank Query Store statements by recent total CPU and duration
- SQL Script 08: Inventory configured server-scoped Extended Events sessions
- SQL Script 09: Inspect XE session runtime health and event loss
- SQL Script 10: Inspect Resource Governor workload group execution counters
- SQL Script 11: Report interval-level execution counts for one query
- SQL Script 12: Check effective Query Store state and capture policy

### [Case 068 — CXPACKET and CXCONSUMER Are Misinterpreted](#case-068)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check effective Query Store state and capture policy
- SQL Script 03: Summarize Query Store waits by plan and time interval
- SQL Script 04: Rank Query Store statements by recent total CPU and duration
- SQL Script 05: Compare one query across plans and representative windows
- SQL Script 06: See what current requests wait for
- SQL Script 07: Check current SQL request CPU relative to duration
- SQL Script 08: Sample visible schedulers and runnable queues
- SQL Script 09: Measure wait statistics over an interval without clearing counters
- SQL Script 10: Check Query Store hints without applying changes
- SQL Script 11: Inspect Resource Governor configured pools and workload groups
- SQL Script 12: Count captured plans and queries over recent hours

### [Case 069 — SOS_SCHEDULER_YIELD Is Misdiagnosed as I/O](#case-069)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Check current SQL request CPU relative to duration
- SQL Script 03: Sample visible schedulers and runnable queues
- SQL Script 04: Measure wait statistics over an interval without clearing counters
- SQL Script 05: See what current requests wait for
- SQL Script 06: Rank Query Store statements by recent total CPU and duration
- SQL Script 07: Summarize Query Store waits by plan and time interval
- SQL Script 08: Compare one query across plans and representative windows
- SQL Script 09: Inventory configured server-scoped Extended Events sessions
- SQL Script 10: Inspect Resource Governor configured pools and workload groups
- SQL Script 11: Check effective Query Store state and capture policy
- SQL Script 12: Review resource pool runtime usage and governance

### [Case 070 — Resource Governor Limits an Otherwise Healthy Workload](#case-070)

- SQL Script 01: Establish time, database, build, and compatibility
- SQL Script 02: Inspect Resource Governor configured pools and workload groups
- SQL Script 03: Inspect Resource Governor workload group execution counters
- SQL Script 04: Join current connections with workload-group assignments
- SQL Script 05: See what current requests wait for
- SQL Script 06: Summarize Query Store waits by plan and time interval
- SQL Script 07: Rank Query Store statements by recent total CPU and duration
- SQL Script 08: Measure wait statistics over an interval without clearing counters
- SQL Script 09: Change-controlled group policy and rollback (disabled)
- SQL Script 10: Review resource pool runtime usage and governance
- SQL Script 11: Report interval-level execution counts for one query
- SQL Script 12: Check effective Query Store state and capture policy

### [Case 071 — HADR_SYNC_COMMIT Slows User Transactions](#case-071)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect Availability Group topology and modes
- SQL Script 03: Inspect database-level AG transport and redo queues
- SQL Script 04: Capture active HADR-related waits
- SQL Script 05: Inspect cumulative Always On and log waits
- SQL Script 06: Check data/log file I/O latency with cumulative counters
- SQL Script 07: Discover AG performance counters without guessing instance names
- SQL Script 08: Compare queue movement across a bounded interval
- SQL Script 09: Inspect database transaction log generation
- SQL Script 10: Check visible scheduler queues
- SQL Script 11: Compare query behavior over recent Query Store intervals
- SQL Script 12: Inspect AG database primary role and synchronization state

### [Case 072 — Secondary Replica Redo Queue Keeps Growing](#case-072)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect Availability Group topology and modes
- SQL Script 03: Inspect database-level AG transport and redo queues
- SQL Script 04: Compare queue movement across a bounded interval
- SQL Script 05: Look for heavy readers on the secondary
- SQL Script 06: Check data/log file I/O latency with cumulative counters
- SQL Script 07: Check visible scheduler queues
- SQL Script 08: Discover AG performance counters without guessing instance names
- SQL Script 09: Capture recent cached query CPU and reads
- SQL Script 10: Compare query behavior over recent Query Store intervals
- SQL Script 11: Capture active HADR-related waits
- SQL Script 12: Inspect current application sessions and network transport
- SQL Script 13: Inspect AG database primary role and synchronization state

### [Case 073 — Availability Group Send Queue Creates Data Lag](#case-073)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect Availability Group topology and modes
- SQL Script 03: Inspect database-level AG transport and redo queues
- SQL Script 04: Compare queue movement across a bounded interval
- SQL Script 05: Discover AG performance counters without guessing instance names
- SQL Script 06: Inspect database transaction log generation
- SQL Script 07: Check data/log file I/O latency with cumulative counters
- SQL Script 08: Check visible scheduler queues
- SQL Script 09: Inspect cumulative Always On and log waits
- SQL Script 10: Capture active HADR-related waits
- SQL Script 11: Compare query behavior over recent Query Store intervals
- SQL Script 12: Inspect AG database primary role and synchronization state

### [Case 074 — Read-Only Routing Directs Queries to a Slow Replica](#case-074)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect read-only routing configuration and priorities
- SQL Script 03: Identify the replica role actually serving a connection
- SQL Script 04: Inspect Availability Group topology and modes
- SQL Script 05: Inspect database-level AG transport and redo queues
- SQL Script 06: Look for heavy readers on the secondary
- SQL Script 07: Compare query behavior over recent Query Store intervals
- SQL Script 08: Capture recent cached query CPU and reads
- SQL Script 09: Check visible scheduler queues
- SQL Script 10: Check data/log file I/O latency with cumulative counters
- SQL Script 11: Inspect current application sessions and network transport
- SQL Script 12: Inspect listener configuration and AG membership

### [Case 075 — Failover Causes Long Reconnection Times](#case-075)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect listener configuration and AG membership
- SQL Script 03: Inspect Availability Group topology and modes
- SQL Script 04: Inspect database-level AG transport and redo queues
- SQL Script 05: Identify the replica role actually serving a connection
- SQL Script 06: Inspect current application sessions and network transport
- SQL Script 07: Create server-side timing anchor for a tiny probe
- SQL Script 08: Check TCP connections and recent connection patterns
- SQL Script 09: Capture active HADR-related waits
- SQL Script 10: Check visible scheduler queues
- SQL Script 11: Compare query behavior over recent Query Store intervals
- SQL Script 12: Inspect AG database primary role and synchronization state

### [Case 076 — Synchronous Cross-Region Replicas Raise Commit Latency](#case-076)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect Availability Group topology and modes
- SQL Script 03: Inspect database-level AG transport and redo queues
- SQL Script 04: Inspect cumulative Always On and log waits
- SQL Script 05: Discover AG performance counters without guessing instance names
- SQL Script 06: Check data/log file I/O latency with cumulative counters
- SQL Script 07: Compare queue movement across a bounded interval
- SQL Script 08: Inspect database transaction log generation
- SQL Script 09: Capture active HADR-related waits
- SQL Script 10: Check visible scheduler queues
- SQL Script 11: Compare query behavior over recent Query Store intervals
- SQL Script 12: Inspect AG database primary role and synchronization state

### [Case 077 — Log Shipping Secondary Falls Behind](#case-077)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect log shipping primary monitor and backup sequence
- SQL Script 03: Inspect log shipping secondary monitor history
- SQL Script 04: Inspect SQL Agent job state and last outcomes
- SQL Script 05: Inspect log shipping restore policy and delay
- SQL Script 06: Inspect current restore/backup operations
- SQL Script 07: Check data/log file I/O latency with cumulative counters
- SQL Script 08: Capture active HADR-related waits
- SQL Script 09: Check visible scheduler queues
- SQL Script 10: Inspect current application sessions and network transport
- SQL Script 11: Capture recent cached query CPU and reads
- SQL Script 12: Check TCP connections and recent connection patterns

### [Case 078 — Distributed Availability Groups Have Unstable Lag](#case-078)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Identify distributed and local availability groups
- SQL Script 03: Inspect database-level AG transport and redo queues
- SQL Script 04: Compare queue movement across a bounded interval
- SQL Script 05: Discover AG performance counters without guessing instance names
- SQL Script 06: Inspect cumulative Always On and log waits
- SQL Script 07: Check data/log file I/O latency with cumulative counters
- SQL Script 08: Check visible scheduler queues
- SQL Script 09: Inspect database transaction log generation
- SQL Script 10: Inspect AG database primary role and synchronization state
- SQL Script 11: Capture active HADR-related waits
- SQL Script 12: Compare query behavior over recent Query Store intervals

### [Case 079 — Hybrid Application-to-Database Latency Is Excessive](#case-079)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Create server-side timing anchor for a tiny probe
- SQL Script 03: Review current user requests in this database
- SQL Script 04: Check Azure SQL Database service-tier resource percentages
- SQL Script 05: Inspect database-scoped waits on Azure SQL Database
- SQL Script 06: Inspect current application sessions and network transport
- SQL Script 07: Check TCP connections and recent connection patterns
- SQL Script 08: Find request waits associated with client data consumption
- SQL Script 09: Compare query behavior over recent Query Store intervals
- SQL Script 10: Capture recent cached query CPU and reads
- SQL Script 11: Capture active HADR-related waits
- SQL Script 12: Check visible scheduler queues
- SQL Script 13: Check data/log file I/O latency with cumulative counters

### [Case 080 — Linked-Server Queries Stall Across Environments](#case-080)

- SQL Script 01: Record UTC, build, database and edition
- SQL Script 02: Inspect linked servers and provider options
- SQL Script 03: Minimal linked-server availability probe (staging only)
- SQL Script 04: Compare pass-through with four-part query (staging)
- SQL Script 05: Find remote execution waits and offending sessions
- SQL Script 06: Detect active transactions before remote calls
- SQL Script 07: Inspect current application sessions and network transport
- SQL Script 08: Check TCP connections and recent connection patterns
- SQL Script 09: Capture recent cached query CPU and reads
- SQL Script 10: Capture active HADR-related waits
- SQL Script 11: Check visible scheduler queues
- SQL Script 12: Create server-side timing anchor for a tiny probe
- SQL Script 13: Find request waits associated with client data consumption

### [Case 081 — Azure SQL Database CPU Reaches Its Compute Limit](#case-081)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Find top Query Store reads to complement CPU
- SQL Script 11: Check active connection concurrency
- SQL Script 12: Compute recent resource maxima and averages

### [Case 082 — Azure SQL Database Data I/O Reaches 100 Percent](#case-082)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Rank Query Store logical-read outliers
- SQL Script 11: Inspect indexes and usage for the affected database
- SQL Script 12: Separate CPU from data I/O resource ceilings

### [Case 083 — Azure SQL Log Write Percent Stays Saturated](#case-083)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Inspect log occupied space, not throughput
- SQL Script 11: Identify high-write Query Store plans
- SQL Script 12: Compare database log rate with worker and CPU pressure

### [Case 084 — DTU or vCore Sizing Does Not Match Workload](#case-084)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Summarize recent multidimensional utilization
- SQL Script 11: Inspect current database storage footprint
- SQL Script 12: Inspect peak slot frequency across the short window

### [Case 085 — Azure SQL Serverless Resume Adds Connection Delay](#case-085)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Confirm post-connect SQL-side timestamp
- SQL Script 11: Inspect serverless database objective after resume
- SQL Script 12: Inspect successful connection sessions

### [Case 086 — One Elastic Pool Database Affects Other Databases](#case-086)

- SQL Script 01: Record engine and database context
- SQL Script 02: Read database service objective and elastic-pool placement
- SQL Script 03: Sample 15-second database resource history
- SQL Script 04: Read longer resource history from virtual master
- SQL Script 05: Inspect database-scoped cumulative waits
- SQL Script 06: Inspect current database requests
- SQL Script 07: Find expensive Query Store statements
- SQL Script 08: Review Query Store operating state
- SQL Script 09: Inspect Query Store wait-category totals
- SQL Script 10: Read pool-wide recent utilization from user database
- SQL Script 11: Inspect pool membership
- SQL Script 12: Inspect the current database versus the pool ceiling

### [Case 087 — Managed Instance General Purpose Storage Is Latency Bound](#case-087)

- SQL Script 01: Capture Managed Instance environment
- SQL Script 02: Inspect historical MI resource utilization from master
- SQL Script 03: Inspect instance active requests
- SQL Script 04: Read instance cumulative wait patterns
- SQL Script 05: Inspect per-file I/O totals for current database
- SQL Script 06: Inspect database file layout
- SQL Script 07: Identify Query Store CPU-intensive plans
- SQL Script 08: Inspect active user sessions
- SQL Script 09: Measure scheduler worker and queue pressure
- SQL Script 10: Compute currently accumulated file read averages
- SQL Script 11: Inspect active page read waits
- SQL Script 12: Inspect historical MI read bytes by tier

### [Case 088 — Managed Instance Reaches Worker or Session Limits](#case-088)

- SQL Script 01: Capture Managed Instance environment
- SQL Script 02: Inspect historical MI resource utilization from master
- SQL Script 03: Inspect instance active requests
- SQL Script 04: Read instance cumulative wait patterns
- SQL Script 05: Inspect per-file I/O totals for current database
- SQL Script 06: Inspect database file layout
- SQL Script 07: Identify Query Store CPU-intensive plans
- SQL Script 08: Inspect active user sessions
- SQL Script 09: Measure scheduler worker and queue pressure
- SQL Script 10: Count sessions by status and database
- SQL Script 11: Count active requests by wait and blocking
- SQL Script 12: Measure schedulers queued work

### [Case 089 — SQL Server on Azure VM Hits Disk or VM IOPS Limits](#case-089)

- SQL Script 01: Record SQL Server and VM-facing engine context
- SQL Script 02: Inspect SQL Server OS and scheduler capacities
- SQL Script 03: Review current database file IO totals
- SQL Script 04: Inspect SQL file placement and growth
- SQL Script 05: Inspect cumulative waits
- SQL Script 06: Inspect runnable and work queues
- SQL Script 07: Review active user requests
- SQL Script 08: Inspect query CPU and reads from Query Store
- SQL Script 09: Check tempdb file paths without making changes
- SQL Script 10: Calculate SQL data/log file lifetime latency by file
- SQL Script 11: Inspect file read/write volumes as context
- SQL Script 12: Check SQL file growth pressure

### [Case 090 — Azure VM tempdb Storage Configuration Causes Slowdowns](#case-090)

- SQL Script 01: Record SQL Server and VM-facing engine context
- SQL Script 02: Inspect SQL Server OS and scheduler capacities
- SQL Script 03: Review current database file IO totals
- SQL Script 04: Inspect SQL file placement and growth
- SQL Script 05: Inspect cumulative waits
- SQL Script 06: Inspect runnable and work queues
- SQL Script 07: Review active user requests
- SQL Script 08: Inspect query CPU and reads from Query Store
- SQL Script 09: Check tempdb file paths without making changes
- SQL Script 10: Inspect tempdb space classes from tempdb context
- SQL Script 11: Inspect tempdb file I/O totals
- SQL Script 12: Inspect current tempdb use by session

### [Case 091 — A Compatibility-Level Upgrade Regresses Queries](#case-091)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Read optimizer-related scoped configurations
- SQL Script 06: Show Query Store plans before and after a change boundary
- SQL Script 07: List plans with recent compiles and forcing state
- SQL Script 08: Check estimated plan XML for a selected plan
- SQL Script 09: Check relevant statistics properties
- SQL Script 10: Read plan-level wait changes
- SQL Script 11: Read Query Store query hints
- SQL Script 12: Count variant plans by Query Store query and compatibility

### [Case 092 — Optional Parameter Plan Optimization Does Not Engage](#case-092)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Check OPPO and PSP database-scoped options
- SQL Script 06: Discover OPPO skipped-reason map values
- SQL Script 07: Find OPPO-related XE event metadata
- SQL Script 08: Find variants in a selected Query Store plan
- SQL Script 09: Review exact SQL and parameterized query text
- SQL Script 10: Compare all known plan variants for the affected statement
- SQL Script 11: Check whether search requests are instead blocked
- SQL Script 12: Inspect Query Store hints potentially disabling OPPO

### [Case 093 — Parameter Sensitive Plan Optimization Is Ineffective](#case-093)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Check PSP configuration and database compatibility
- SQL Script 06: Find PSP skipped reason enumeration
- SQL Script 07: Find PSP XE event availability
- SQL Script 08: Inspect multiple plans for an affected query ID
- SQL Script 09: Read exact Query Store statement
- SQL Script 10: Inspect candidate key distribution metadata
- SQL Script 11: Review query-hint conflicts
- SQL Script 12: Review plan metadata for a confirmed skewed query

### [Case 094 — Optimized Locking Is Disabled or Misconfigured](#case-094)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Check optimized-locking database property
- SQL Script 06: Read ADR and RCSI settings
- SQL Script 07: Inspect live lock inventory for current DB
- SQL Script 08: Inspect live blockers and waiters
- SQL Script 09: Inspect isolation levels of active sessions
- SQL Script 10: Check LAQ-related feedback only where supported
- SQL Script 11: Measure object-level waits carefully
- SQL Script 12: Inspect open transaction age behind blocking

### [Case 095 — Dynamic SQL Compilation Storms Reduce Throughput](#case-095)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Inspect single-use ad hoc cache footprint
- SQL Script 06: Capture two interval samples of compilation counters
- SQL Script 07: Inspect top cached high-CPU statements
- SQL Script 08: Read instance optimize-for-ad-hoc state
- SQL Script 09: Read Query Store compile frequency by plan
- SQL Script 10: Inspect statement families without printing full SQL
- SQL Script 11: Inspect compilation-associated server waits
- SQL Script 12: Read Query Store text of a chosen query safely

### [Case 096 — Degree of Parallelism Feedback Causes Plan Variability](#case-096)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Check DOP feedback database option
- SQL Script 06: Review DOP feedback records
- SQL Script 07: Inspect instance-level MAXDOP
- SQL Script 08: Find running parallel requests and CPU/elapsed
- SQL Script 09: Sample schedulers for runnable tasks
- SQL Script 10: Read Query Store feedback hints
- SQL Script 11: Compare parallel wait categories per plan
- SQL Script 12: Discover DOP feedback XE events

### [Case 097 — Cardinality Estimation Feedback Is Not Helping](#case-097)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Check CE feedback and compat
- SQL Script 06: Review CE feedback states
- SQL Script 07: Review query-level hints from CE feedback
- SQL Script 08: Locate forced plans which may disable CE feedback
- SQL Script 09: Inspect stats properties related to selected columns
- SQL Script 10: Inspect Query Store XML for affected plan
- SQL Script 11: Review CE feedback XE names
- SQL Script 12: Show recently compiled plans after feedback evaluation

### [Case 098 — Automatic Tuning Recommendations Need Human Review](#case-098)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Read desired and actual tuning options
- SQL Script 06: Read automatic tuning recommendations without executing them
- SQL Script 07: Inspect specific recommendation JSON (redact before sharing)
- SQL Script 08: Review forced-plan failures and success metadata
- SQL Script 09: Review proposed missing-index metadata only as a lead
- SQL Script 10: Review existing indexes for duplicate risk
- SQL Script 11: Review possible write overhead in database index usage
- SQL Script 12: Inspect automatically forced query plans, not index actions

### [Case 099 — AI-Generated Index Advice Harms Write Throughput](#case-099)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Inventory existing indexes on a named candidate table
- SQL Script 06: Read index key and include columns in order
- SQL Script 07: Compare index seeks and writes since restart
- SQL Script 08: Read index leaf write operation indicators
- SQL Script 09: Estimate index page footprint
- SQL Script 10: Review missing index suggestions without executing any SQL
- SQL Script 11: Find the database tables that receive the most recorded index updates
- SQL Script 12: Inspect active blocked writers

### [Case 100 — An Optimization Looks Faster but Fails End-to-End SLAs](#case-100)

- SQL Script 01: Verify engine, database, compatibility and UTC
- SQL Script 02: Confirm Query Store can record evidence
- SQL Script 03: Rank recent Query Store plans by weighted CPU and duration
- SQL Script 04: Capture active requests without changing SQL state
- SQL Script 05: Read exact Query Store text for the changed business query
- SQL Script 06: Capture Query Store wait categories during the bad period
- SQL Script 07: Count session pressure by application and status
- SQL Script 08: Inspect changed plan IDs before and after release
- SQL Script 09: Measure SQL wait categories for one confirmed plan
- SQL Script 10: Audit recently executed Query Store plan forcing status
- SQL Script 11: Inspect index write usage for a suspected table
- SQL Script 12: Review live lock pressure on writes


# About the Author and Editorial Status {#about-author}

**Ahsan Kabir** develops professional training material focused on Microsoft SQL Server administration, performance troubleshooting, enterprise database architecture, and responsible application of AI-assisted tooling. The manuscript is written for DBAs, performance engineers, data architects, and SQL Server development teams across U.S. and international organizations.

## Editorial status of this edition

- **Source coverage:** 100 chapter drafts; all case numbers present in order.
- **Editorial integration:** Unified book structure, US-English masthead, consistent part/case heading levels, navigable case table of contents, appendices and indexes.
- **Script verification:** Code blocks retained from supplied chapter sources. No SQL Server or Azure environment was connected; statement syntax, permissions and runtime behavior need technical review.
- **Publication:** Prepared for publisher review. No ISBN or commercial imprint has been assigned. Proofing, cover clearance, rights review, and final publisher production checks remain outstanding.
- **Index style:** Case locators are authoritative for digital navigation. A final typeset page-number index must be generated separately for each print volume after pagination is frozen.

---
