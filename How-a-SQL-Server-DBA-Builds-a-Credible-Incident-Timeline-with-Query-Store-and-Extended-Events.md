# Stop Guessing 
## How a SQL Server DBA Builds a Credible Incident Timeline with Query Store and Extended Events

*An experience-driven field manual for SQL Server 2022, SQL Server 2025, and teams supporting Azure SQL workloads*

> **From the DBA's chair:** The clock doesn't care how many certifications we have. When production is down, the only currency that matters is evidence.

*Editorial note: The conversations, incident timings, and workload figures below are illustrative composites of common production-support situations. They make the troubleshooting lessons tangible; they are not presented as documented incidents from a particular organization.*

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/38e01826-e9ff-4b91-919b-cad023f63e45" />

---

<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/65146568-d2a5-4b9c-bd03-7cf424336c01" />

## 2:47 AM — That Familiar Message: “The Database Is Slow”

It's 2:47 AM. My phone is buzzing on the bedside table. The monitoring alert says **P95 checkout latency: 8.2 seconds**. Five minutes earlier, the application was responding in under 300 milliseconds.

I join the incident call. Before I can say good morning—or whatever we call 3 AM—three voices arrive together.

**Application lead:** “SQL Server suddenly became slow.”  
**Infrastructure engineer:** “Storage looks healthy on our dashboard.”  
**Developer:** “We haven't deployed anything today.”

Then somebody asks the question every DBA knows is coming: **“Can we restart SQL Server?”**

Here's what experience teaches you: a restart is not a root-cause analysis. It might temporarily remove the symptom, but it can also erase useful in-memory evidence, force recompilation, disrupt connections, and make the next incident harder to explain.

My first response is usually: “Give me five minutes to establish what changed. Then we'll decide whether we need containment.”

Not because I have a magic DMV query. I don't. It's because the fastest route through an incident is to stop arguing about which team owns the problem and start arranging facts in time order.

**The question I want answered is simple: What changed at T0?**

Did SQL Server change an execution plan? Did lock waits rise *before* CPU went up? Was the database waiting for storage, or did an inefficient query cause all that I/O? Did the client give up while SQL Server was still doing work?

That's where two built-in tools earn their place on every serious DBA's checklist: **Query Store** and **Extended Events (XE)**.

---

## The Problem Isn't Missing Logs. It's Missing Relationships Between the Logs.

I've sat through postmortems that went something like this:

> 09:05 — CPU high.  
> 09:12 — Application team restarted a service.  
> 09:18 — Database team updated statistics.  
> 09:24 — Response times returned to normal.  
> **Root cause:** “SQL performance issue.”

That's a sequence of activities, not a diagnosis. Which action actually helped? What failed first? Would it happen again tomorrow?

A useful incident timeline distinguishes four things:

1. **Signal:** What users or monitors noticed.
2. **Evidence:** Which query, plan, wait, transaction, event, or infrastructure metric changed.
3. **Causation:** Why the observed change plausibly produced the symptom, backed by independent data.
4. **Action and result:** What we changed, how we verified improvement, and how we would roll it back.

Query Store gives us history: query text, execution plans, aggregated runtime data, and categorized waits. Extended Events gives us precise engine events: deadlock graphs, client attention events, blocking reports when configured, and other targeted diagnostic records.

Think of **Query Store as the flight recorder** and **Extended Events as the incident camera**. Neither solves everything. Together, they tell a much better story than “CPU was high, so we added CPUs.”

**A distinction I teach new DBAs:** A correlation between two timestamps is a lead, not proof of causation. Confirm it with plans, waits, application telemetry, and before/after behavior.

---

## My Five-Stage Production Troubleshooting Routine

<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/845985da-f9df-4937-901f-71dc5b049213" />


### Stage 1 — Configure the Black Boxes *Before* the Pager Rings

The worst time to discover that Query Store has been in `READ_ONLY` for six weeks is during a revenue-impacting outage.

On SQL Server 2022 and 2025, Query Store is enabled by default for **newly created databases**, but an upgraded or restored database may retain older settings. Never assume a feature is collecting useful history just because the engine version is new.

My first check in a new environment is read-only and boring—which is exactly why I like it:

```sql
-- Run in the database you want to investigate.
SELECT
    actual_state_desc,
    desired_state_desc,
    readonly_reason,
    current_storage_size_mb,
    max_storage_size_mb,
    query_capture_mode_desc,
    wait_stats_capture_mode_desc
FROM sys.database_query_store_options;
```

If Query Store is off, read-only unexpectedly, or filling up with disposable ad hoc statements, we address its configuration during a controlled change window. For a suitable workload, we might consider `QUERY_CAPTURE_MODE = AUTO`, enable wait capture, establish appropriate retention and cleanup policies, and set a storage limit based on measured query churn.

**Do not treat “2 GB to 10 GB” as a universal production standard.** A modest business application and an ad-hoc reporting platform have very different capture and retention needs. Measure growth and check why Query Store becomes read-only before simply increasing its limit.

My onboarding questions are mundane but essential:

- Are Query Store options and retention reviewed for each business-critical database?
- Do we have a known-good performance baseline covering the actual busy period?
- Do we know where `.xel` files live, who can read them, and how much disk they may consume?
- Are database compatibility level, CU/build, workload patterns, and deployment windows documented?
- Does the on-call DBA have access to the right read-only performance views without waiting for a privilege escalation?

**Field lesson:** A monitoring system you haven't tested during a quiet Tuesday cannot be trusted during a noisy Friday.

### Stage 2 — Compare Query Plans Before Touching Server Settings

Here's a representative war-room problem.

At 9:05 AM every Tuesday, a payment-processing workload jumps from normal CPU utilization to near saturation. The application owner suspects the new microservice. A developer points at the network. The DBA is tempted to add processors.

But Query Store shows one procedure with two very different plans:

| Evidence | Healthy period | Problem period |
|---|---:|---:|
| Plan ID | 412 | 889 |
| Logical reads per execution | 1,400 | 1,800,000 |
| Predominant join shape | Hash join | Nested loops |
| Average duration | 75 ms | 4,900 ms |

In this illustrative case, a parameter-sensitive compilation pattern produced a plan that worked for a tiny rowset but performed terribly for a large one. No deployment was necessary. A change in data distribution and compile-time parameter values was enough.

**What do I do first?** Identify the query, compare the execution plans, compare the execution counts, and inspect whether runtime statistics and waits support the story. I do *not* immediately announce that “parameter sniffing is the root cause.” The plan may be an effect of stale statistics, changed data, a compatibility-level shift, or another factor.

This read-only sample surfaces plans with high average duration in the most recent 24-hour window. It deliberately uses **execution-count-weighted** averages, because Query Store can hold more than one runtime row for an active interval:

```sql
-- Read-only triage query. Execute inside the affected database.
-- Query Store duration is recorded in microseconds; convert to ms.
SELECT TOP (20)
    q.query_id,
    p.plan_id,
    SUM(rs.count_executions) AS executions,
    CAST(
        SUM(rs.avg_duration * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0) / 1000.0
        AS decimal(18, 2)
    ) AS weighted_avg_duration_ms,
    CAST(
        SUM(rs.avg_logical_io_reads * rs.count_executions)
        / NULLIF(SUM(rs.count_executions), 0)
        AS decimal(18, 2)
    ) AS weighted_avg_logical_reads
FROM sys.query_store_runtime_stats AS rs
JOIN sys.query_store_runtime_stats_interval AS rsi
    ON rsi.runtime_stats_interval_id = rs.runtime_stats_interval_id
JOIN sys.query_store_plan AS p
    ON p.plan_id = rs.plan_id
JOIN sys.query_store_query AS q
    ON q.query_id = p.query_id
WHERE rs.execution_type = 0
  AND rsi.end_time >= DATEADD(HOUR, -24, SYSDATETIMEOFFSET())
GROUP BY q.query_id, p.plan_id
HAVING SUM(rs.count_executions) > 0
ORDER BY weighted_avg_duration_ms DESC;
```

This is a **starting point**, not a complete regression detector. For root-cause analysis, run a second comparison against a matched healthy time window—ideally the same hour and workload pattern on a previous day. Include execution counts and application request volume so a surge in traffic isn't mistaken for a slower query.

A temporary forced known-good plan can be an appropriate **containment** action after validation and approval. But plan forcing is not a cure for every parameter-sensitive workload. Investigate statistics, indexing, parameter distribution, Query Store hints, and Parameter Sensitive Plan optimization as appropriate. Keep the unforce or revert action documented.

**Field lesson:** The goal is not to win an argument about whose deployment caused it. The goal is to prove whether the engine changed its behavior, and why.

### Stage 3 — Read Waits Like a Mechanic Listens to an Engine

One mistake I see from otherwise talented engineers: they look at high CPU and assume CPU is the bottleneck. Or they see `CXPACKET` and immediately lower `MAXDOP`.

I ask a different question: **“Is SQL Server actively working, or mostly waiting?”**

Imagine the same query now takes 4 seconds instead of 70 milliseconds. If worker CPU remains roughly flat but lock waits rise sharply, increasing CPU won't unlock the blocked transaction. If logical reads explode, the new plan is a better suspect. If physical I/O response times deteriorate across unrelated queries at the same moment, look beyond the individual query.

Use Query Store wait categories to narrow your investigation:

| Evidence | Likely line of investigation | Common premature mistake |
|---|---|---|
| **Lock waits** | Long transactions, blockers, isolation behavior, transaction scope | Killing a session without understanding its rollback or business operation |
| **Buffer I/O waits** | Physical reads, storage latency, inefficient access paths | Buying faster storage before checking the query plan |
| **Memory-grant waits** | Grant pressure, cardinality errors, concurrent expensive queries | Increasing instance memory without analyzing the requesting queries |
| **Parallelism-related waits** | Parallel plan shape, skew, other underlying resource waits | Setting `MAXDOP = 1` server-wide during an incident |
| **Log-related waits** | Log I/O, transaction patterns, commit bottlenecks | Blaming data-file performance for slow log flushes |

Query Store waits are aggregated **by category and interval**. They provide direction; they don't replace instance-level waits, request-level DMVs, storage counters, or the actual execution plan.

I also watch for an important trap: **client timeouts**. An application that abandons a request may generate an XE `attention` event. That tells us the client cancelled or stopped waiting; it does not, by itself, prove a timeout or that a transaction remained open. Check the client logs and transaction state before making that claim.

**Field lesson:** A wait type is a symptom with a name tag. It is not a signed confession from the root cause.

### Stage 4 — Use Extended Events to Catch What Averages Hide

Query Store is excellent for trends. But suppose checkout freezes for 40 seconds, the connection times out, and everything returns to normal before the next aggregated interval has finished. The average may barely move.

That's when a small, targeted XE session helps.

For example, I may want to capture deadlocks and client attention events during a short diagnostic window. On **SQL Server 2025**, `MAX_DURATION` lets an XE session stop itself after the specified time. That is the correct option name—not `DURATION`.

```sql
-- SQL Server 2025 (17.x) and later: illustrative XE session.
-- Review event volume, target folder, access and storage limits first.
-- Create the target folder and verify SQL Server service permissions.
CREATE EVENT SESSION [DBA_Incident_Burst]
ON SERVER
    ADD EVENT sqlserver.xml_deadlock_report,
    ADD EVENT sqlserver.attention
    ADD TARGET package0.event_file
    (
        SET filename = N'D:\SQLXEvents\DBA_Incident_Burst.xel',
            max_file_size = (50),
            max_rollover_files = (4)
    )
WITH
(
    MAX_DISPATCH_LATENCY = 5 SECONDS,
    MAX_DURATION = 30 MINUTES,
    STARTUP_STATE = OFF
);
GO

ALTER EVENT SESSION [DBA_Incident_Burst]
ON SERVER STATE = START;
GO
```

**Why those guardrails?** The session has a defined purpose, a finite collection window, and capped rolling-file storage. Automatic stop does not replace file-size controls, and it does not automatically erase existing files. Event selection still matters: even XE can impose noticeable overhead when an engineer collects extremely frequent events without predicates.

To review the recorded events:

```sql
-- SQL Server 2017+; adjust the file path for your environment.
SELECT
    timestamp_utc,
    object_name AS event_name,
    CAST(event_data AS xml) AS event_xml
FROM sys.fn_xe_file_target_read_file
(
    N'D:\SQLXEvents\DBA_Incident_Burst*.xel',
    NULL, NULL, NULL
)
ORDER BY timestamp_utc;
```

For blocking investigations, `sqlserver.blocked_process_report` can add useful evidence—but **it requires a configured blocked-process threshold** at the instance level. It is disabled by default. The practical threshold is at least five seconds, and reports are best-effort rather than an exact real-time clock. Enable it deliberately under your operational policy, not as a surprise side effect of a generic diagnostic script.

Don't forget the built-in `system_health` session when investigating deadlocks. Often, the evidence you need has already been captured and does not require another production session.

A second representative incident shows why these details matter:

- **14:10:02 UTC:** A batch update begins and leaves a transaction open.
- **14:10:07 UTC:** Checkout requests start waiting on locks.
- **14:10:22 UTC:** The application records rising latency and connection cancellations.
- **14:10:23 UTC:** XE records an `attention` event for one affected request.
- **14:10:43 UTC:** The blocking transaction commits; queued requests recover.

Notice how different this is from “SQL Server was slow for 40 seconds.” We now have an actual hypothesis to test: transaction scope caused blocking, and application requests timed out while waiting. We still need to match session identifiers and application traces before marking that hypothesis **confirmed**.

**Field lesson:** Short, well-targeted captures beat collecting everything forever. Production diagnostics must have an exit plan.

### Stage 5 — Turn the Investigation Into a Repeatable Playbook

I have a rule for postmortems: if the on-call person next month has to start from a blank SSMS window, the incident has not taught us enough.

A simple operating sequence helps:

```text
ALERT: Checkout P95 latency exceeds threshold
    |
    +--> Confirm affected service, database, time window and scope
    |        |
    |        +--> Compare Query Store plans and workload volumes
    |                 |
    |                 +--> Plan changed? Compare before/after reads,
    |                 |                  CPU, duration, row counts
    |                 |                  and compile conditions
    |                 |
    |                 +--> Plan stable? Examine wait categories
    |                                    and resource telemetry
    |
    +--> Correlate XE and application evidence
    |        |
    |        +--> Lock waits --> blocker, transaction, deadlock evidence
    |        +--> Attention  --> client cancellation / timeout evidence
    |        +--> I/O waits --> storage latency and query access path
    |
    +--> Choose containment only after validating risk
    |
    +--> Recheck business latency + Query Store metrics
    |
    +--> Record root cause, confidence, rollback and prevention
```

For major incidents, my team keeps a compact **evidence ledger** instead of a messy chat thread:

| UTC time | Observation | Evidence source | Confidence / next check |
|---|---|---|---|
| 09:04:30 | Checkout latency begins rising | Application APM | Confirm database calls are affected |
| 09:04:44 | A different query plan starts dominating | Query Store | Compare compiled plan and reads |
| 09:05:02 | Worker demand and logical reads rise | Query Store + OS/DMVs | Test relationship to plan change |
| 09:07:10 | Containment change applied | Change/incident log | Record command and approver |
| 09:08:00 | Latency and reads return near baseline | APM + Query Store | Watch sustained improvement |

Those times are examples, not a guarantee that Query Store alone exposes a plan change to the second. **Query Store stores aggregate intervals**, so infer a plan's precise change time only where the available data truly supports it. XE and application logs can often be aligned more tightly; be clear about each source's timestamp precision and collection delays.

---

## Closing the Incident: My Four Non-Negotiable Checks

Management wants to know whether the system is fixed. I understand. But the ticket doesn't get closed because the graph looks green for 90 seconds.

### 1. One shared clock

Normalize application logs, XE `timestamp_utc`, Query Store `datetimeoffset` intervals, and infrastructure telemetry to **UTC**. Note clock skew, bucket width, and ingestion delay. Don't pretend a 15-minute average proves a sequence accurate to one second.

### 2. A defensible explanation

Write one sentence that connects the change to the impact:

> “The checkout procedure began using a less selective plan under a changed parameter distribution, increasing logical reads and CPU demand; application latency returned to baseline after a validated containment change.”

Then attach the evidence. If you cannot prove the explanation, label it **probable**, not **confirmed**.

### 3. Before-and-after measurements

For query tuning, record execution counts, duration distributions, CPU, logical reads, and waits. In a safe test environment, `SET STATISTICS IO, TIME ON` and actual execution plans may help validate the change. In production, favor low-impact telemetry and watch the end-user experience.

### 4. An executable rollback

If you forced a Query Store plan, document its query/plan IDs and the approved `sys.sp_query_store_unforce_plan` action. If you applied a hint or modified a database-scoped configuration, preserve the original state and the reversal procedure. Every emergency fix needs an owner and an expiration or review date.

**Field lesson:** “We restarted it and it worked” is an operational observation. It's not an RCA.

---

## SQL Server 2022 vs. 2025 vs. Azure SQL: Don't Assume They're Identical

This distinction matters when an organization operates mixed versions and managed services.

- **SQL Server 2022:** Query Store defaults to on for *new* databases. Existing/restored databases may retain their former state. Time-bound XE `MAX_DURATION` as described above is **not** an on-premises SQL Server 2022 feature.
- **SQL Server 2025:** Supports time-bound XE sessions using `MAX_DURATION`. Query Store for readable secondary replicas has an enablement path, but check its **current preview/support status** and prerequisites before using it in production.
- **SQL Server 2022 readable secondaries:** Query Store on readable secondary replicas requires limited-preview trace-flag behavior and is **not supported for production use** in SQL Server 2022 according to Microsoft guidance.
- **Azure SQL Database / Managed Instance:** Query Store defaults and operational controls differ by platform and service tier. XE support and targets also vary. Check the exact service and deployment mode; don't paste server-level on-premises XE scripts into Azure SQL Database and assume they'll work unchanged.

This is the part of training where I remind people that **“supported by SQL Server” and “supported in *your* deployment” are not the same sentence**.

---

## A Final Note from the DBA Who Gets the 3 AM Call

The longer you work with SQL Server, the less exciting random tuning changes become.

When I was less disciplined, a sudden CPU spike tempted me to think about indexes, memory, parallelism settings, and maybe a coffee strong enough to troubleshoot the optimizer. These days my sequence is calmer:

**Find the time window. Compare the workload. Identify the query and plan. Read the waits. Correlate the events. Test a cause. Make a reversible change. Measure the result.**

Query Store and Extended Events won't make production incidents disappear. But they'll make it harder for us to confuse a symptom with a cause—and easier for the next DBA to learn from what happened.

At 3 AM, that's a very good return on investment.

> **The DBA's golden rule:** Don't tune the story. Prove the timeline. Then tune the system.


