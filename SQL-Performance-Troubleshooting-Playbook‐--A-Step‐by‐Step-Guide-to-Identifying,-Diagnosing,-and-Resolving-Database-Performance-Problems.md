# SQL Performance Troubleshooting Playbook

## A Step-by-Step Guide to Identifying, Diagnosing, and Resolving Database Performance Problems

**2026–2027 Professional Edition · 100 Symptom-First SQL Server Troubleshooting Cases**  
**Author:** Ahsan Kabir  
**Coverage:** SQL Server on-premises (including SQL Server 2025), hybrid SQL Server, SQL Server on Azure Virtual Machines, Azure SQL Database, Azure SQL Managed Instance  
**Audience:** SQL Server DBAs, SREs, database developers, performance specialists, enterprise and cloud data architects  
**Working status:** Proposed book blueprint and chapter idea catalog, not the completed manuscript.

> **The operating principle:** Start with the symptom. Capture reliable evidence. Prove the root cause. Make a reversible change. Verify the improvement against a baseline.

## Market positioning and promise

A hands-on reference for the DBA who gets paged when production slows down. Every chapter opens with a realistic incident, helps the reader separate engine execution time from waits, and culminates in a measurable recovery. The narrative mixes core T-SQL diagnosis with platform-specific constraints for SQL Server 2025 and Azure SQL. It is structured for **search-driven discovery** (“SQL Server high CPU”, “why is my query slow”, “Azure SQL data IO 100%”) and **urgent, practical reader value**.

**Demand key:** VH = Very High *qualitative* search/buyer potential; H = High potential; E = Emerging/specialist potential. The ranking is an editorial hypothesis, **not** measured Google search volume, Amazon book sales, or keyword difficulty. Validate with Google Keyword Planner, Google Trends, and Amazon search analytics before pricing and cover decisions.

## Five-stage chapter format

1. **Symptoms:** Actual complaint, sample error, timeline, workload pattern, impact, and severity.
2. **Diagnosis:** SQL Server DMVs, actual execution plans, Query Store, Extended Events, OS counters, Azure metrics, and evidence collection scripts.
3. **Troubleshooting:** Numbered, production-safe checks to distinguish hypotheses; include expected results and interpretation.
4. **Resolution:** Immediate mitigation, proven root-cause fix, risk, change control, and rollback.
5. **Verification:** Baseline-versus-after p95/p99 latency, elapsed/CPU time, logical reads, waits, throughput, errors, and Azure spend where relevant.

**Required chapter callouts:** Applies to; minimum version/compatibility/edition/tier; prerequisites and permissions; safe/unsafe commands; impact and rollback; T-SQL lab; expected results; optional Azure equivalent; operator checklist; field notes; relevant Microsoft Learn references.

## Platform legend

- **ALL:** general concepts apply to all supported SQL Server family targets; diagnostics and permission requirements vary.
- **SQL:** on-premises SQL Server, usually Windows or Linux depending on feature.
- **SQL25:** SQL Server 2025 (17.x) where supported.
- **VM:** SQL Server running on Azure Virtual Machines.
- **HYB:** hybrid or cross-environment deployments.
- **DB:** Azure SQL Database (PaaS).
- **MI:** Azure SQL Managed Instance (PaaS).

> A diagnostic option listed for ALL must still be translated into platform-specific tools. For example, VM-level disk counters and operating-system configuration are not available to the tenant in Azure SQL Database.

## 100 troubleshooting case ideas

The 100 entries below are candidate chapters, each with a distinctive symptom, main evidence source, and suggested remediation direction—not final diagnoses. The actual root cause must be proved from measurements.

### Part I — Incident Triage and Slow Queries

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 1 | **Every Query Suddenly Becomes Slow** | Broad application slowdown | Compare baseline, waits, OS and app telemetry | Fix the proven CPU, I/O, network or blocking bottleneck | VH | ALL |
| 2 | **One Query Is Slow While Others Remain Fast** | One endpoint has high latency | Query Store, actual plan and query-level waits | Tune the affected query, estimates or indexes | VH | ALL |
| 3 | **Queries Are Fast in SSMS but Slow in the Application** | App-only timeouts | Compare parameters, SET options, fetch time and network | Correct client behavior or plan differences | VH | ALL |
| 4 | **Intermittent Slowdowns During Peak Business Hours** | Latency spikes at peak load | Correlate resource metrics, waits and concurrency | Fix hot queries and reduce concurrency pressure | VH | ALL |
| 5 | **Performance Collapses Immediately After Deployment** | New release triggers a spike | Correlate release timestamp with Query Store plans | Rollback or repair the offending change | VH | ALL |
| 6 | **A Dashboard Becomes Slow as Data Grows** | Read-heavy report latency | Track logical reads, scans and filter selectivity | Rewrite predicates and create tested access paths | H | ALL |
| 7 | **First Execution After Restart Is Much Slower** | Cold-cache first-use delay | Compare compilation, physical I/O and warm-cache behavior | Fix expensive compilation or physical-read dependency | H | ALL |
| 8 | **Deep Pagination Gets Slower on Later Pages** | Page 1000 loads slowly | Compare OFFSET/FETCH plans and rows scanned | Consider seek-based pagination with stable order | H | ALL |
| 9 | **Date-Range Searches Ignore an Available Index** | Filtering produces scans | Inspect SARGability and actual predicates | Rewrite expressions to preserve indexed seeks | VH | ALL |
| 10 | **A Tiny Query Waits for Seconds Despite Idle CPU** | Low CPU but high elapsed time | Inspect session wait type and blocking session | Remove the specific blocking or resource wait | VH | ALL |

### Part II — CPU, Compilation and Parallelism

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 11 | **SQL Server CPU Stays Near 100 Percent** | Sustained high CPU | Identify top CPU query hashes and plans | Reduce expensive work before scaling compute | VH | ALL |
| 12 | **CPU Spikes Despite Stable Transaction Volume** | CPU rises without more requests | Compare pre/post plans and recompilations | Address regressed or unstable execution plans | VH | ALL |
| 13 | **Unexpected Table Scans Consume Excessive CPU** | High reads and processor use | Rank queries by CPU and logical reads | Use selective predicates and appropriate indexes | VH | ALL |
| 14 | **Ad Hoc SQL Floods the Plan Cache** | Many single-use plans | Inspect plan-cache distribution and compilation rates | Parameterize safely and control ad hoc plan churn | H | SQL,VM,MI |
| 15 | **Excessive Parallelism Increases CPU and Waits** | High CPU under parallel query load | Inspect plans, DOP, CX waits and throughput | Tune expensive queries and tested DOP settings | H | ALL |
| 16 | **Scalar Functions Make a Query CPU Bound** | Slow row-by-row function calls | Examine actual plan and UDF inlining eligibility | Rewrite or inline functions when appropriate | H | ALL |
| 17 | **Statistics Maintenance Triggers New CPU Regressions** | CPU rises after statistics update | Compare estimated rows and Query Store plans | Improve statistics strategy and stabilize plans | H | ALL |
| 18 | **Frequent Recompiles Saturate CPU** | High compile CPU and low throughput | Capture recompilation reasons and schema changes | Remove avoidable recompiles and parameter misuse | H | ALL |
| 19 | **High Concurrency Causes Spinlock Contention** | CPU pressure without clear top query | Investigate spinlock stats and scheduler symptoms | Address proven contention pattern with tested changes | E | SQL,VM,MI |
| 20 | **Virtual Machine CPU Contention Slows SQL Server** | High host or guest scheduling delay | Compare SQL CPU, guest and hypervisor metrics | Right-size or reduce host contention | H | VM,HYB |

### Part III — Execution Plans, Indexes and Statistics

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 21 | **A Query Scans Millions of Rows Instead of Seeking** | Unexpected large scan | Actual plan, seek predicates and row estimates | Make filters SARGable and validate useful indexes | VH | ALL |
| 22 | **Key Lookups Dominate an Execution Plan** | Thousands of repeated lookups | Actual plan, lookup count and read totals | Test a covering index or query rewrite | VH | ALL |
| 23 | **Implicit Conversion Prevents Index Usage** | Plan warning and slow predicate | Check data types and CONVERT_IMPLICIT warning | Align types or rewrite comparisons | VH | ALL |
| 24 | **Outdated Statistics Produce Bad Row Estimates** | Estimated rows differ greatly | Inspect statistics freshness and distributions | Update targeted statistics and verify plan | VH | ALL |
| 25 | **Parameter-Sensitive Plans Cause Unstable Runtime** | Procedure alternates fast and slow | Compare parameter values, variants and plans | Use supported PSP strategies or targeted fixes | VH | ALL |
| 26 | **Cardinality Estimation Gets a Skewed Join Wrong** | Wrong join and underestimated rows | Compare actual versus estimated rows | Improve stats, query shape or CE compatibility | H | ALL |
| 27 | **A Missing Covering Index Causes Excessive Reads** | Read-heavy frequent query | Inspect reads, seeks, lookups and index inventory | Build and benchmark a justified covering index | VH | ALL |
| 28 | **Too Many Indexes Make Inserts and Updates Slow** | Write latency climbs after adding indexes | Inspect write workload and index usage | Remove redundant indexes after validation | H | ALL |
| 29 | **The Optimizer Refuses to Use a Filtered Index** | Filtered index remains unused | Compare filter definition and parameter semantics | Adjust predicates or index design | H | ALL |
| 30 | **Columnstore Analytics Runs Slower Than Expected** | Analytical scan or aggregate lag | Inspect rowgroup health and batch-mode plans | Tune load patterns, rowgroups or query shape | H | SQL,VM,DB,MI |

### Part IV — Blocking, Deadlocks and Concurrency

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 31 | **A Blocking Chain Freezes an Entire Application** | Many sessions wait on one blocker | Find head blocker and open transaction | Fix transaction lifetime and hot SQL path | VH | ALL |
| 32 | **Deadlock Victim Error 1205 Interrupts Transactions** | Intermittent transaction failures | Collect deadlock graph via Extended Events | Normalize access order and improve index paths | VH | ALL |
| 33 | **An Idle Session Holds Locks for Minutes** | Blocking with sleeping blocker | Check open transaction and client connection | Correct application transaction handling | VH | ALL |
| 34 | **Lock Escalation Causes Sudden Blocking** | Broad blocking during batch updates | Inspect lock escalation events and batch size | Batch writes and improve selective access | H | ALL |
| 35 | **Readers Block Writers or Writers Block Readers** | Reports and updates interfere | Check isolation, RCSI and lock waits | Consider row versioning and shorter transactions | VH | ALL |
| 36 | **Serializable Transactions Create a Hotspot** | Throughput falls under SERIALIZABLE | Inspect key-range locks and plan access paths | Reduce isolation scope when business rules permit | H | ALL |
| 37 | **Last-Page Insert Contention Slows High-Volume Inserts** | PAGELATCH_EX under insert load | Inspect latch resource and clustered key pattern | Evaluate key strategy and sequential-key optimization | H | ALL |
| 38 | **Application Timeouts Leave Transactions Open** | Timeout followed by blocking storm | Correlate cancellations and transaction state | Guarantee rollback and cleanup on timeout | VH | ALL |
| 39 | **Snapshot Isolation Causes Version Store Pressure** | Version storage grows during long reads | Inspect active snapshot transactions and version usage | End runaway transactions and manage retention | H | ALL |
| 40 | **Hot-Row Updates Still Serialize Under Optimized Locking** | Many sessions contend on the same logical row | Identify hot keys, transaction IDs and blocking graph | Redesign the update hotspot and shorten transactions | E | SQL25,DB,MI |

### Part V — Memory, Spills and tempdb

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 41 | **RESOURCE_SEMAPHORE Waits Make Queries Stall** | Queries await memory grants | Inspect sys.dm_exec_query_memory_grants and plans | Reduce excessive grants and improve estimates | VH | ALL |
| 42 | **Sort Spills Flood tempdb** | Large sort operations spill to disk | Actual plan spill warnings and tempdb writes | Tune indexing, ordering or grant sizing | H | ALL |
| 43 | **Hash Join Spills Cause Sudden Slowdowns** | Hash warning and heavy tempdb reads | Check actual plan spill details and estimates | Improve joins, stats or grant behavior | H | ALL |
| 44 | **The Operating System Pressures SQL Server Memory** | Paging and unstable buffer cache | Compare SQL memory and OS available memory | Correct max server memory and external pressure | VH | SQL,VM |
| 45 | **Plan Cache Bloat Wastes SQL Server Memory** | Excess single-use cached plans | Inspect cache store consumption and query patterns | Improve parameterization and cache usage | H | SQL,VM,MI |
| 46 | **One Query Requests an Enormous Memory Grant** | Other queries are starved | Compare requested, granted and used memory | Rewrite expensive operators and improve estimates | VH | ALL |
| 47 | **Memory Grant Feedback Does Not Stabilize Performance** | Grant sizes oscillate across executions | Inspect plan feedback state and runtime variation | Address parameter skew or use targeted remedies | E | SQL,VM,DB,MI |
| 48 | **tempdb Allocation Latches Limit Throughput** | PAGELATCH waits on tempdb pages | Correlate tempdb page patterns and file layout | Adjust tempdb configuration when justified | VH | SQL,VM,MI |
| 49 | **tempdb Log Growth Interrupts Batch Processing** | Autogrowth and slow temporary writes | Inspect tempdb log activity and space usage | Right-size files and reduce temp table churn | H | SQL,VM,MI |
| 50 | **tempdb Metadata Contention Slows Temporary Table Workloads** | Many sessions create and drop temp objects | Inspect metadata latch waits and temp-object churn | Reduce object churn or use supported metadata options | H | SQL,VM,MI |

### Part VI — Storage, Log Files and I/O Bottlenecks

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 51 | **PAGEIOLATCH Waits Indicate Slow Reads** | Large physical-read wait time | Measure file latency and query read patterns | Reduce physical I/O or improve storage path | VH | ALL |
| 52 | **WRITELOG Waits Delay Every Commit** | Transaction commits are slow | Correlate log-write latency and write rate | Reduce log pressure and correct latency limits | VH | ALL |
| 53 | **Large Transactions Saturate Log Throughput** | Batch loads slow and log grows | Inspect log generation, waits and transaction size | Batch safely and tune log throughput | H | ALL |
| 54 | **IO_COMPLETION Waits Persist During Data Operations** | I/O-dependent operations lag | Inspect file I/O and storage-level metrics | Eliminate identified storage or workload limits | H | SQL,VM,MI |
| 55 | **ASYNC_NETWORK_IO Waits Slow Result Delivery** | SQL waits while app receives rows | Check fetch speed and response payload | Stream efficiently and return fewer rows | H | ALL |
| 56 | **File Autogrowth Pauses Production Queries** | Latency coincides with file growth | Correlate autogrowth events and disk capacity | Pre-size files and select reasonable growth | VH | ALL |
| 57 | **Too Many Virtual Log Files Slow Recovery** | Database recovery or log operations delay | Inspect VLF count and log growth history | Right-size and maintain log with safe procedure | H | SQL,VM,MI |
| 58 | **Index Maintenance Competes with OLTP Work** | Maintenance causes business-hour latency | Measure maintenance I/O, CPU and blocking | Reschedule and make maintenance selective | H | ALL |
| 59 | **Backups Consume the I/O Bandwidth Needed by Queries** | Queries slow during backup window | Correlate backup throughput and disk pressure | Tune backup schedule, compression and storage | H | SQL,VM,MI |
| 60 | **Frequent File Shrinks Trigger Repeat Performance Problems** | High I/O after shrinking files | Track growth-shrink cycles and fragmentation | Stop routine shrink and right-size capacity | H | ALL |

### Part VII — Query Store, Extended Events and Wait Forensics

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 61 | **Query Store Stops Capturing Important Evidence** | No historical plans during incident | Inspect Query Store state, limits and retention | Correct capture mode, quota or read-only state | H | ALL |
| 62 | **A Forced Plan Becomes Worse as Data Changes** | Forced plan no longer performs | Compare forced versus alternative plans and metrics | Unforce or replace the plan after validation | H | ALL |
| 63 | **A Critical Query Is Missing from Query Store** | Troublesome SQL has no history | Inspect capture policy and query eligibility | Adjust Query Store capture settings safely | H | ALL |
| 64 | **Query-Level Wait Patterns Change After a Release** | Different waits after deployment | Compare Query Store wait categories by interval | Address the new resource bottleneck | H | ALL |
| 65 | **Extended Events Collection Adds Too Much Overhead** | Tracing worsens response times | Review event predicates, actions and targets | Narrow capture and use time-limited sessions | H | SQL,VM,MI |
| 66 | **Deadlock Graphs Are Missing During an Incident** | Deadlocks occur without usable evidence | Check system_health and targeted XEvent session | Capture and retain deadlock XML correctly | VH | ALL |
| 67 | **Lifetime Wait Stats Point to the Wrong Bottleneck** | Historical waits dominate current view | Compare deltas over incident windows | Use interval-based wait analysis and baselines | H | SQL,VM,MI |
| 68 | **CXPACKET and CXCONSUMER Are Misinterpreted** | Parallel waits trigger knee-jerk DOP edits | Correlate parallel waits with query plans | Tune actual work rather than waits alone | H | ALL |
| 69 | **SOS_SCHEDULER_YIELD Is Misdiagnosed as I/O** | Runnable pressure with high CPU | Check scheduler queues and top CPU statements | Reduce CPU-heavy execution work | H | SQL,VM,MI |
| 70 | **Resource Governor Limits an Otherwise Healthy Workload** | Latency varies by workload group | Inspect classifier and resource pool stats | Correct resource governance limits | E | SQL,VM,MI |

### Part VIII — Always On, Hybrid Connectivity and Availability

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 71 | **HADR_SYNC_COMMIT Slows User Transactions** | Commit waits rise with synchronous AG | Measure replica log flush and network RTT | Fix replica, storage or synchronous-path latency | H | SQL,VM,HYB |
| 72 | **Secondary Replica Redo Queue Keeps Growing** | Read replica lags behind primary | Inspect redo queue, redo rate and secondary I/O | Reduce secondary bottleneck and tune workload | H | SQL,VM,HYB |
| 73 | **Availability Group Send Queue Creates Data Lag** | Log send backlog grows | Measure send queue, network throughput and primary load | Correct network or replica throughput limit | H | SQL,VM,HYB |
| 74 | **Read-Only Routing Directs Queries to a Slow Replica** | Report latency differs by replica | Verify routing and replica performance metrics | Repair routing or replica sizing | H | SQL,VM,HYB |
| 75 | **Failover Causes Long Reconnection Times** | App unavailable after failover | Check listener, client retries and DNS behavior | Tune connection handling and failover configuration | H | SQL,VM,HYB |
| 76 | **Synchronous Cross-Region Replicas Raise Commit Latency** | Remote acknowledgments slow OLTP | Measure RTT and synchronization mode | Redesign replica placement or availability tradeoffs | H | SQL,VM,HYB |
| 77 | **Log Shipping Secondary Falls Behind** | Restore queue accumulates | Inspect backup-copy-restore job history | Fix copy, restore or log backup cadence | H | SQL,VM,HYB |
| 78 | **Distributed Availability Groups Have Unstable Lag** | Inter-site replication delay | Inspect distributed AG state and transport | Correct network or throughput constraints | E | SQL,VM,HYB |
| 79 | **Hybrid Application-to-Database Latency Is Excessive** | App is slow only across hybrid link | Measure round trips and chatty call patterns | Reduce trips or optimize connectivity and placement | H | HYB,VM,DB,MI |
| 80 | **Linked-Server Queries Stall Across Environments** | Distributed query takes minutes | Inspect remote query plans and data movement | Push computation closer to data and reduce transfers | H | SQL,VM,HYB,MI |

### Part IX — Azure SQL Database, Managed Instance and Azure VMs

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 81 | **Azure SQL Database CPU Reaches Its Compute Limit** | CPU percent stays near 100 | Query Store and Azure resource utilization metrics | Tune expensive SQL then right-size compute if needed | VH | DB |
| 82 | **Azure SQL Database Data I/O Reaches 100 Percent** | Resource dashboard shows I/O saturation | Inspect data I/O percent and high-read queries | Reduce reads or increase suitable resource capacity | VH | DB |
| 83 | **Azure SQL Log Write Percent Stays Saturated** | Commit throughput stalls | Review log write percent and write-intensive SQL | Optimize transactions or resource tier | H | DB |
| 84 | **DTU or vCore Sizing Does Not Match Workload** | Resource peaks or high cost | Compare CPU, I/O, memory and workload baseline | Choose service model and tier from measurements | H | DB |
| 85 | **Azure SQL Serverless Resume Adds Connection Delay** | First connection is slow after inactivity | Correlate resume events and auto-pause setting | Change pause policy or client retry behavior | H | DB |
| 86 | **One Elastic Pool Database Affects Other Databases** | Several tenants slow at once | Inspect pool and database-level utilization | Rebalance tenant workloads and pool resources | H | DB |
| 87 | **Managed Instance General Purpose Storage Is Latency Bound** | High file latency under load | Inspect MI file limits, IOPS and tier metrics | Optimize I/O and select suitable tier or capacity | H | MI |
| 88 | **Managed Instance Reaches Worker or Session Limits** | Connections fail or queue | Inspect resource governance and active sessions | Reduce session churn and right-size resources | H | MI |
| 89 | **SQL Server on Azure VM Hits Disk or VM IOPS Limits** | Latency despite healthy-looking SQL plans | Compare disk caps, uncached IOPS and VM throughput | Adjust storage and VM configuration safely | VH | VM |
| 90 | **Azure VM tempdb Storage Configuration Causes Slowdowns** | tempdb stalls or disappears after reprovisioning | Check temp disk lifecycle and SQL IaaS setup | Place and reinitialize tempdb per supported guidance | H | VM |

### Part X — SQL Server 2025, Upgrades, Automation and Validation

| # | Problem / chapter title | Symptom | First diagnostic evidence | Resolution direction | Demand | Platform |
|---:|---|---|---|---|:---:|---|
| 91 | **A Compatibility-Level Upgrade Regresses Queries** | Slow queries follow compatibility change | Compare plans and CE behavior with Query Store | Use validated tuning, hints or staged rollback | VH | SQL25,DB,MI |
| 92 | **Optional Parameter Plan Optimization Does Not Engage** | Optional-filter queries reuse poor plan | Check level 170, eligibility and skipped-reason events | Fix eligibility or rewrite query safely | E | SQL25,DB |
| 93 | **Parameter Sensitive Plan Optimization Is Ineffective** | Skewed parameters still cause variance | Inspect PSP variants and eligibility | Correct query shape or use targeted mitigation | H | SQL,VM,DB,MI |
| 94 | **Optimized Locking Is Disabled or Misconfigured** | Expected concurrency gains do not occur | Check engine, tier, ADR, RCSI and opt-in state | Enable only where supported and test impact | E | SQL25,DB,MI |
| 95 | **Dynamic SQL Compilation Storms Reduce Throughput** | High compilations under identical sp_executesql calls | Inspect compile contention and plan-cache patterns | Test optimized sp_executesql and parameterization | E | SQL25 |
| 96 | **Degree of Parallelism Feedback Causes Plan Variability** | DOP changes across executions | Inspect Query Store feedback and performance history | Identify regression and adjust supported controls | E | SQL,VM,DB,MI |
| 97 | **Cardinality Estimation Feedback Is Not Helping** | Estimation-driven regressions continue | Check feedback eligibility and persistence | Improve statistics and query estimates directly | E | SQL,VM,DB,MI |
| 98 | **Automatic Tuning Recommendations Need Human Review** | Tuning action changes plan unexpectedly | Review recommendation evidence and before/after data | Accept or revert only with measured improvements | E | DB,SQL25 |
| 99 | **AI-Generated Index Advice Harms Write Throughput** | Suggested index improves reads but slows writes | Benchmark read/write costs, size and maintenance | Reject or redesign unverified AI recommendation | E | ALL |
| 100 | **An Optimization Looks Faster but Fails End-to-End SLAs** | Query faster but app/cost still unacceptable | Compare p95/p99, throughput, errors and cloud cost | Validate end-to-end outcome and roll back if worse | H | ALL |

## Suggested reader navigation

- **I need to fix a production incident right now:** Start with case 1 for overall slowness, case 11 for high CPU, case 31 for blocking, case 41 for memory grants, case 51 for I/O, or case 81 for Azure SQL CPU.
- **I need to stop repeat incidents:** Read the related deep dive and adopt baseline and rollback checklists.
- **I am moving to Azure:** Focus on Parts VIII and IX and compare supported platform diagnostics.
- **I am upgrading to SQL Server 2025:** Read Part X first, plus cases 25, 30, 40, and 47.

## Suggested complete-book structure

- **Front matter (15–25 pages):** Why this playbook, how to read a production incident, severity rules, evidence-first mindset, safety, cross-platform feature matrix.
- **Core incident methodology (25–35 pages):** Running vs waiting; SQL metrics and baselines; the five stages; event timelines; evidence collection; change and rollback controls.
- **100 case chapters (4–6 pages each):** Anonymized or explicitly simulated incident narrative, checks, SQL scripts, alternative hypotheses, resolution, validation.
- **Appendices (40–60 pages):** Platform applicability matrix, DMV / XEvent / Query Store quick reference, permission matrix, scripts, common wait-category map, lab prerequisites, troubleshooting runbooks.
- **Estimated length:** Roughly 480–700 pages depending on code listings, screenshots, and lab depth; use shorter digital editions for a more accessible publication.

## Sample complete five-stage chapter outline — Case 11

**Title:** SQL Server CPU Stays Near 100 Percent

**1. Symptoms:** Users report long response times; CPU is persistently high during a normal transaction volume. Record affected databases, incident window, baseline CPU and business error rates.

**2. Diagnosis:** Confirm SQL Server is responsible for CPU pressure (host process and OS metrics where available); compare Query Store top CPU queries and query plans over the incident window; examine worker queues, logical reads, compilation rates, and changes to application releases or workload mix.

**3. Troubleshooting:** Determine whether demand increased or work per execution increased. Compare a known-good and regressed plan, parameter values, estimates, scan/seek choices, and compilation behavior. Separate current CPU consumption from sessions mostly waiting on locks or storage.

**4. Resolution:** Choose the least disruptive cause-specific response: revert a regressed deployment, tune the expensive query or indexes, correct stats, or temporarily mitigate a verified bad plan. Scale compute only when sizing evidence supports it. Apply tested rollback criteria.

**5. Verification:** Compare the same business workload before and after using CPU %, query CPU/exec, logical reads, p95/p99 response time, throughput, timeouts, and any infrastructure/cloud cost impact. Confirm no new write or concurrency regression.

**Suggested lab assets:** Query Store “top CPU” worksheet, before/after execution plans, safe query-level performance script, decision tree, and a rollback checklist.

## 2026–2027 platform feature verification notes

1. **Optional Parameter Plan Optimization (OPPO):** SQL Server 2025 and Azure SQL Database; compatibility level **170** is required, as are eligibility conditions. Do not present it as universally available in Managed Instance or older SQL Server versions.
2. **Optimized locking:** Available in SQL Server 2025 (not enabled by default), Azure SQL Database (enabled), and supported Azure SQL Managed Instance update policies. Availability and defaults depend on MI update policy. ADR must be enabled for SQL Server 2025 opt-in; RCSI matters for LAQ benefit.
3. **Intelligent Query Processing:** Feature-level support and SQL Server editions vary. Explicitly show minimum version/compatibility and edition in each lab.
4. **Optimized sp_executesql:** SQL Server 2025 feature to investigate compilation storms; do not recommend indiscriminate enabling without workload validation.
5. **Query Store:** Particularly useful for comparing historical plans, regressions, top consumers, and per-query wait categories; verify capture settings, permission and platform behavior.
6. **Azure SQL Database, Managed Instance, and Azure VMs:** Different resource ceilings and storage controls require separate metric and mitigation pathways. Do not treat them as interchangeable product names.

## Search-first title and metadata candidates (25 editorial alternatives)

| Rank | Alternative book title | Demand | Primary focus |
|---:|---|:---:|---|
| 1 | SQL Server Performance Troubleshooting Bible: 100 Real-World Problems and Proven Fixes | VH | On-prem, Hybrid, Azure |
| 2 | Why Is My SQL Server Slow? A Practical DBA Troubleshooting Guide | VH | Overall performance |
| 3 | SQL Server Slow Query Rescue: Diagnose, Tune, and Fix Queries Step by Step | VH | Query optimization |
| 4 | SQL Server High CPU Troubleshooting: From Symptoms to Root Cause | VH | CPU bottlenecks |
| 5 | SQL Server Blocking and Deadlocks: The Complete Troubleshooting Playbook | VH | Concurrency |
| 6 | SQL Server Execution Plans Explained: Find and Fix Slow Queries | VH | Execution plans |
| 7 | SQL Server Indexing Problems: Missing Indexes, Fragmentation, and Performance Fixes | VH | Index tuning |
| 8 | Azure SQL Database Performance Troubleshooting: Real Problems, Real Solutions | VH | Azure SQL Database |
| 9 | SQL Server Query Store Masterclass: Detect and Fix Performance Regressions | H | Query Store |
| 10 | SQL Server Wait Statistics: Diagnose Performance Bottlenecks Like an Expert | H | Wait analysis |
| 11 | SQL Server Memory Troubleshooting: Memory Grants, Spills, and RESOURCE_SEMAPHORE | H | Memory pressure |
| 12 | SQL Server TempDB Troubleshooting: Contention, Spills, and Storage Bottlenecks | H | tempdb |
| 13 | SQL Server I/O Performance Troubleshooting: Diagnose Disk Latency and WRITELOG Waits | H | Storage and I/O |
| 14 | SQL Server Parameter Sniffing: Diagnose and Fix Unstable Query Performance | H | Plan sensitivity |
| 15 | Azure SQL Managed Instance Performance: Troubleshooting for Enterprise DBAs | H | Managed Instance |
| 16 | SQL Server Always On Performance Troubleshooting: AG Latency, Synchronization, and Failover | H | High availability |
| 17 | SQL Server on Azure VMs: Troubleshooting CPU, Storage, and Network Bottlenecks | H | Azure IaaS |
| 18 | SQL Server Performance After Migration: Fixing Slow Queries in Azure and Hybrid Environments | H | Cloud migration |
| 19 | SQL Server Performance After Upgrades: Query Plan Regression and Compatibility Fixes | H | Version upgrades |
| 20 | Azure SQL Performance and Cost Optimization: Fix Bottlenecks Before Scaling Up | H | Cloud performance and cost |
| 21 | SQL Server Extended Events: Production Performance Troubleshooting and Root Cause Analysis | H | Performance forensics |
| 22 | SQL Server 2025 Performance Troubleshooting: Intelligent Query Processing and Optimized Locking | E | SQL Server 2025 |
| 23 | Hybrid SQL Server Troubleshooting: On-Premises to Azure Performance Diagnostics | E | Hybrid architecture |
| 24 | SQL Server Performance War Room: 50 Production Incidents and Their Resolutions | H | Production case studies |
| 25 | AI-Assisted SQL Server Troubleshooting: Query Store, Copilot, and DBA Automation | E | AI-assisted DBA workflows |

**Primary recommendation:** Use *SQL Performance Troubleshooting Playbook* as the main series title and *A Step-by-Step Guide to Identifying, Diagnosing, and Resolving Database Performance Problems* as the subtitle. The 100-case count should be prominent on the cover and description, not forced into an excessively long title.

## Proposed SEO search clusters (unverified volumes)

- **Slow SQL:** SQL Server slow query troubleshooting; SQL query suddenly slow; SQL Server query timeout; SQL Server execution plan.
- **CPU and concurrency:** SQL Server high CPU 100%; blocking query SQL Server; SQL deadlock error 1205; SQL Server lock escalation.
- **Memory and I/O:** SQL Server RESOURCE_SEMAPHORE; SQL Server tempdb contention; WRITELOG waits; PAGEIOLATCH_SH; SQL Server disk latency.
- **Diagnostics:** Query Store performance regression; SQL Server wait stats; SQL Server Extended Events troubleshooting.
- **Cloud:** Azure SQL Database high CPU; Azure SQL data IO 100%; Azure SQL Managed Instance performance; SQL Server Azure VM IOPS.
- **2025 features:** SQL Server 2025 optional parameter plan optimization; optimized locking; optimized sp_executesql.

## Source references — Microsoft Learn

- Slow-running queries (running vs waiting): https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-slow-running-queries
- All SQL Server queries are slow: https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-entire-sqlserver-slow
- High CPU SQL Server: https://learn.microsoft.com/en-us/troubleshoot/sql/performance/troubleshoot-high-cpu-usage-issues
- Memory grants: https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-memory-grant-issues
- Query Store performance monitoring: https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store
- OPPO: https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization
- Optimized locking: https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking
- Intelligent Query Processing: https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing?view=sql-server-ver17
- SQL Server 2025 changes: https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025?view=sql-server-ver17
- SQL Server 2025 edition matrix: https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025?view=sql-server-ver17
- Azure VM storage performance: https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-storage?view=azuresql-vm
- Managed Instance resource limits: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/resource-limits?view=azuresql

## Editorial and technical guardrails

All 100 entries are **topics and plausible troubleshooting pathways**, not claims of incidents personally observed or fixes tested in a live environment. Real manuscript chapters should be based on lab reproductions, documented product behavior, or anonymized case evidence. Validate each SQL script, required permission, edition, support level, and rollback. Avoid blanket advice to rebuild every index, clear every plan cache, kill sessions indiscriminately, change MAXDOP without measurement, or scale cloud resources before eliminating inefficient SQL. Recheck the cited Microsoft feature tables immediately before publication.
