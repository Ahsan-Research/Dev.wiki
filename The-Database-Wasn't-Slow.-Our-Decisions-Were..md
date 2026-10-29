## Why the Next Leap in SQL Server Performance Will Come from Better Engineering Habits—not More AI-Generated SQL

**By Ahsan Kabir**  
**For:** SQL Server DBAs, T-SQL developers, database architects, platform engineers, and engineering leaders  
**Editorial edition:** October 2026

> **About the story:** The production incident and conversations in this article are an illustrative composite of familiar enterprise engineering patterns. They are not presented as a verified account of a specific employer, customer, or deployment. The technical recommendations are practical guidance, not a substitute for testing in your environment.

---

## The Release Was Green. The Customers Were Not.

At 4:45 on a Thursday afternoon, the release dashboard was showing a lovely shade of green.

Build completed. Unit tests passed. Database deployment succeeded. The release manager sent the message everyone likes to see: *“All checks passed. We're good.”*

Forty minutes later, a customer-support supervisor called the operations bridge.

“Why does the order page feel like it's walking through wet cement?”

There are two kinds of silence on an incident call. The first comes when no one knows what happened. The second comes when six people know exactly which other team must have caused it.

The application developer said the stored procedure had been refactored but its results were unchanged. The DBA said CPU wasn't particularly high, so the server wasn't overloaded. The infrastructure engineer said storage latency looked normal. Someone proposed adding memory. Someone else suggested rebuilding every index. A third person offered to restart SQL Server—because apparently restarting things is now a universal troubleshooting philosophy.

Then the most useful voice on the call asked an unfashionable question:

**“What, specifically, is the customer waiting for?”**

That question changed the investigation. Not a clever new query. Not a new AI model. Just the decision to investigate the *business symptom* before touching the database.

The team traced the slow requests to one API endpoint. They compared fast and slow customer accounts, inspected the procedure's recent plans, and discovered that a change which helped common small orders behaved badly for a relatively small set of high-volume accounts. The bad executions held transactions open longer; other requests began queuing behind them. The service felt broken even though the instance-level CPU chart looked comfortable.

The immediate fix was not a heroic server upgrade. It was a targeted, verified correction to the query and its release test coverage, implemented through the team's change process.

That incident illustrates a habit I wish more teams would adopt: **stop treating database performance as a contest to find the fastest-looking SQL. Treat it as an exercise in protecting the whole business transaction.**

And this is where AI becomes genuinely interesting.

---

## 1. The Metric That Matters Isn't CPU. It's the Customer's Experience.

DBAs have an understandable affection for dashboards. Wait statistics, memory grants, buffer cache, execution plans, log flush rates—these are the instruments of our profession. Developers have their own instruments: request traces, endpoint latency, exceptions, dependency timings, and feature flags.

The trouble starts when everyone looks only at the panel mounted in front of their own chair.

Suppose checkout takes five seconds. The database statement may account for 300 milliseconds, but an application retry loop executes it ten times. Or the query may finish quickly in isolation but wait several seconds for locks when a separate job runs. Or the problem may be a plan regression that affects only one parameter distribution.

In all three cases, optimizing the obvious SQL text before understanding the call path may waste a day—or make things worse.

I prefer to begin with a **transaction map**, written in plain language:

- What is the business action? “Place an order,” not merely “execute `usp_SaveOrder`.”
- What is the customer-facing performance objective? Median, slow tail, throughput, and acceptable errors all matter.
- Which application calls and SQL statements participate in that action?
- Which users, tenants, time windows, and parameter ranges are affected?
- Is the problem delay, incorrect results, blocking, resource exhaustion, or a combination?

Once we agree on the customer-facing problem, SQL Server telemetry becomes far more useful. We now know what we are trying to prove.

**Field note:** A healthy-looking SQL Server can still host an unhealthy business transaction. Servers don't buy products; customers do.

---

## 2. The Most Expensive Optimization Is the One That Solves the Wrong Problem.

Here is a very common engineering conversation:

Developer: “The query scans a table. We need an index.”

DBA: “The query scans a table. We need to know *why*.”

The distinction sounds minor until you have to live with the index for the next three years.

An index can speed up a particular read. It can also increase insert and update work, consume storage, add logging, affect maintenance, and change plan selection for other queries. A query hint can stabilize one plan while preventing the optimizer from adapting to future data. A cursor rewrite can reduce elapsed time and simultaneously change business semantics around ordering, error handling, or transaction boundaries.

The right answer begins with evidence, not a preferred technique.

For a slow statement, I want the team to answer a sequence of questions:

**Does the time go to CPU, I/O, waiting, or repeated execution?** Look at actual workload observations, not an isolated development execution.

**Did the plan change?** Query Store can retain runtime and plan history and expose regressions, subject to its configuration and capture limitations. It can also support carefully governed plan forcing where appropriate. That is a targeted mitigation tool, not a substitute for finding the underlying cause.

**Are estimates far from actual row counts?** Investigate statistics, cardinality, data skew, parameter sensitivity, and plan choices before assuming the solution is a new index.

**Is the query slow on its own or only under concurrency?** Blocking, lock escalation, long transactions, and contention change the nature of the problem.

**What does the change cost elsewhere?** Check write throughput, log generation, memory use, other plans, and affected service objectives.

A performance recommendation isn't complete until it states both the expected benefit **and** the workload trade-off.

And if an AI assistant confidently suggests `NOLOCK` on a finance reconciliation query, that is not clever optimization. That is a very polite request to produce untrustworthy numbers.

---

## 3. AI Should Help Us Find the Missing Question.

GitHub Copilot can assist with explaining T-SQL, drafting queries and tests, identifying suspicious patterns, and making code easier to review. Microsoft documents Copilot support in SSMS 22 and later, subject to setup and feature prerequisites. Newer agent capabilities have their own minimum-version requirements; do not assume every machine running SSMS 22 exposes identical tooling.

But there is a crucial difference between a tool that *suggests* a diagnosis and one that *demonstrates* it.

Consider this prompt for a DBA and developer working together:

```text
We have a SQL Server performance regression affecting one customer-facing endpoint.

Here are sanitized observations: application latency by time window,
Query Store query/plan identifiers, execution counts, runtime and wait data,
relevant parameter distributions, and the recent deployment summary.

Please:
1. Separate confirmed observations from possible explanations.
2. Identify the two most useful missing pieces of evidence.
3. Suggest a low-risk experiment that could disprove your leading hypothesis.
4. Identify correctness, locking, and write-workload risks.
5. Recommend what to monitor during an approved deployment.

Do not invent measurements. Do not issue production-changing commands.
```

The unusual instruction here is number three: **suggest a test that could disprove the hypothesis**.

AI is often better at generating plausible explanations than at admitting that the explanation is wrong. We should make falsification part of the workflow.

I also encourage developers to bring one thing to every performance conversation that a query plan cannot reveal: **the business contract**. If a stored procedure must preserve a specific order, return every qualifying transaction, or handle partial refunds in a particular way, those requirements belong next to the tuning evidence.

This is the collaboration I want to see: the AI drafts alternatives, the DBA analyzes engine behavior, and the developer protects application meaning.

Not three people competing to be first with a solution.

---

## 4. Give the Assistant a Laboratory, Not the Keys to the Building.

I like automation. I also like sleeping without wondering whether a helpful agent decided to “clean up” a production table at 2 a.m.

Those two preferences are compatible when we design the tools properly.

A responsible architecture separates **observation**, **analysis**, **experimentation**, and **execution**.

First, an approved telemetry collector retrieves a narrow set of information from SQL Server. It should use the permissions actually required by the target SQL Server version and deployment model. SQL Server 2022 and later introduced more specific performance-state permissions for many diagnostic views; the permission matrix is not identical to earlier versions or every Azure SQL offering.

Second, a sanitization step classifies what can leave the protected environment. Query text, plans, metadata, and diagnostic logs may expose sensitive literals, object names, or business details. “Read-only” is not synonymous with “safe to upload.”

Third, the AI analyzes the permitted evidence and proposes questions or changes. For high-sensitivity systems, this can happen through a curated internal reporting interface rather than a general-purpose agent connection to the live database.

Fourth, experiments run in a controlled nonproduction environment using representative, appropriately protected data. A staging database restored from production does not automatically satisfy privacy policy, and a tiny staging instance does not automatically reproduce production concurrency.

Finally, a named owner reviews the evidence and authorizes the change through an established release process.

The assistant may help write the script. **Database permissions, deployment controls, and human accountability decide whether that script ever runs.**

One more subtle point: even a read-only diagnostic query can overload a busy system if it performs costly work. Bound queries, timeouts, workload constraints, logging, and monitoring of the observation service matter too.

---

## 5. A Better Performance Test Looks Suspiciously Like an Experiment.

Suppose we think a rewrite will improve a report. I ask the team to make a prediction *before* applying it.

For example:

> “For the high-volume customer cohort, this rewrite should reduce logical reads materially without changing returned rows or increasing the average duration of the order-write workload.”

Now we have a claim we can test.

A useful test pack should contain:

1. **Baseline context:** engine build, database compatibility level, relevant configuration, indexing, statistics, and dataset characteristics.
2. **Representative inputs:** small and large customers, empty results, null-related edges, relevant dates, and concurrency patterns.
3. **Correctness assertions:** expected row counts, important aggregates, transaction semantics, and comparisons between old and new results.
4. **Performance evidence:** actual plans, logical reads, CPU, elapsed time, and repeated-run variation.
5. **Side-effect evidence:** write throughput, locks, log volume, memory grants, and other affected queries.
6. **Release controls:** review sign-off, monitoring thresholds, abort conditions, and recovery plan.

If a proposed change removes rows, it isn't faster. It's incomplete.

If it helps a test query but worsens production's peak write path, it isn't necessarily an improvement.

And if it works only with one convenient parameter value, we haven't finished testing—we've merely met the friendliest possible customer.

### A small, safe illustration: how predicates shape index use

Here is a conceptual example using a date column. The first expression can prevent a straightforward seek on an index whose leading key is `OrderDate`; the second expresses a date range that is often more index-friendly. The actual plan still depends on available indexes, statistics, selectivity, and workload conditions.

```sql
-- Example only: adapt table/column names in a disposable test database.
-- Avoid applying a function to the indexed column in the filter.
SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE CONVERT(date, OrderDate) = @TargetDate;

-- Alternative to evaluate in the same test database.
SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= @TargetDate
  AND OrderDate < DATEADD(day, 1, @TargetDate);
```

Before declaring a win, check the `OrderDate` data type, the semantics of the original filter, boundary cases, query plans, and execution measurements. Some SQL Server patterns have optimizer-specific behavior; “function on a column” is a clue to investigate, not a universal guarantee of a table scan.

This is precisely the sort of first draft Copilot can help prepare. It is also precisely the sort of claim a DBA should verify rather than repeat as folklore.

---

## 6. Build a Performance Budget into the Pull Request.

This is where I think many organizations miss the best opportunity.

They treat database performance as an operational problem discovered *after* development. The DBA receives the slow query once it is already causing pain. Everyone then works heroically to fix something that might have been caught during delivery.

What if every material database change carried a small performance budget?

Not a simplistic rule like “every query must finish in 100 milliseconds.” That would be meaningless across different workloads.

I mean a short statement accompanying the pull request:

**Expected workload:** Which application path calls this code, at roughly what frequency and concurrency?

**Data shape:** How big are the relevant tables and what data skew matters?

**Correctness:** Which invariants must not change?

**Performance expectation:** What baseline will be compared, and which metrics matter?

**Operational risk:** Could the change increase blocking, log volume, memory use, or lock duration?

**Ownership:** Who will watch the release and what would trigger rollback?

Developers can use GitHub Copilot to draft test cases and explain SQL changes. DBAs can contribute Query Store evidence, indexing advice, and concurrency review. CI/CD can run deterministic schema and test checks.

This is not about placing a DBA as a human checkpoint in front of every SELECT statement. It's about making the engineering cost visible *before* the customer pays it.

The best production incident is the one that never makes it onto the incident call.

---

## 7. The Forgotten Failure Mode: The “Fix” That Makes Tomorrow Worse.

Let's talk about a classic pattern: a query regresses, somebody forces an older plan, and the incident quiets down.

Sometimes that is exactly the right containment action, used under appropriate controls. Query Store supports identifying regressed queries and, in suitable circumstances, forcing a known plan. But that temporary stability can become permanent technical debt if nobody investigates why the plan changed in the first place.

Perhaps data distribution changed. Perhaps statistics no longer represent important skew. Perhaps an index was removed. Perhaps the application introduced a new customer segment. Perhaps parameter-sensitive behavior means there is no single plan that serves all workloads equally well.

The plan forcing saved the afternoon. Good.

Now ask: **Will this still be safe after next month's data growth?**

A mature team creates two work items after an emergency mitigation: one to verify the live service is stable, another to identify and remove the root cause where practical. Otherwise the workaround becomes an invisible dependency, ready to break during the next upgrade.

One of my favorite questions in a post-incident review is:

“Which assumption did the system make that was true last year and false today?”

That question is often more valuable than asking who wrote the query.

---

## 8. Make Previous Incidents Useful Without Building a Museum.

Every DBA team has an archive of knowledge. Often it is spread among tickets, a wiki, an old shared drive, saved query windows, and that one senior engineer who knows exactly why a nightly job must never run before 1:00 a.m.

If the engineer takes a vacation, the knowledge takes a vacation too.

We don't solve this by creating another 400-page document nobody reads.

Instead, I would build a small set of **engineering decision records**. Each record answers a concrete operational question:

- What business symptom did we observe?
- What evidence distinguished it from other possible causes?
- Which ideas did we test, including those that failed?
- What changed, and why was it approved?
- How did the production outcome compare with the prediction?
- Under what conditions would the fix cease to be appropriate?

This is more valuable than merely storing a final SQL script. It preserves the *reasoning around the decision* without pretending the reasoning itself is authoritative forever.

A searchable knowledge base—ordinary indexed documents at first, retrieval-augmented generation later if needed—can help Copilot or another approved assistant locate related cases. But every recommendation needs context: date, database version, workload, data shape, validation status, and known limitations.

“Similar incident” does not mean “same solution.”

And the failed experiments matter. If three people have independently tried the same attractive but ineffective index, that failed result deserves a place in the team library. Repeating failure is expensive; documenting it is cheap.

---

## 9. Monitoring Isn't a Wall of Red. It's a Decision Service.

I have seen monitoring stacks that can detect everything except what matters.

An overnight index maintenance operation makes a job run three minutes longer, and the pager sounds. A critical business query slows from 200 milliseconds to four seconds for an important tenant, and nobody notices because average server CPU is still low.

The solution is not simply “add more AI.” The solution is to define better signals.

I would organize database alerting around **customer impact, service objectives, and actionable context**:

- A measured change in the slow tail of a critical API, not only a change in average CPU.
- Sustained blocking on a transactional path, not every brief lock wait.
- Query regressions weighted by execution frequency and business impact.
- Capacity signals tied to time-to-exhaustion, not only a one-time threshold.
- Backup or recovery failures verified against the actual recovery objective.
- An explicit correlation between database symptoms, deployment changes, and infrastructure events.

An AI assistant can summarize such evidence and prepare an incident brief. It does **not** inherently become an always-on SQL Server monitor just because it runs inside SSMS. Continuous collection, scheduling, anomaly detection, ticketing, and remediation require separate, appropriately engineered systems.

The objective is to give the on-call engineer fewer useless interruptions and more useful information when the phone actually rings.

**Field note:** If every alert is urgent, eventually none of them is.

---

## 10. What I Would Change in the First Month.

If I inherited a SQL Server estate tomorrow and wanted to improve developer–DBA collaboration with AI, I would not begin by buying a collection of autonomous agents.

I'd start with four practical changes.

### Week 1: Pick one critical business transaction

Find an endpoint, job, or report with known performance pain. Establish baseline application latency, query behavior, concurrency, and recent change history. Verify Query Store is operating as expected and identify gaps in telemetry. Agree on what counts as an improvement.

### Week 2: Improve how the team investigates

Introduce a shared investigation note: symptom, time window, hypothesis, supporting observations, missing evidence, and one experiment. Let the AI help summarize approved data, but require a person to check every important claim. Keep production access narrow and audited.

### Week 3: Put evidence into delivery

Add a small performance-and-correctness section to the relevant pull requests. Require representative parameter tests and a documented release observation plan for high-risk changes. Avoid turning this into a ceremonial approval process for every harmless edit.

### Week 4: Review outcomes, not excitement

Compare the time to a credible diagnosis, defect escape rate, repeat incidents, release regression frequency, and actual DBA/developer hours spent. Ask which procedures should be automated and which should remain human-led.

If the experiment does not save time or reduce mistakes, revise it. AI adoption is an engineering initiative, not a loyalty test.

---

## 11. Where the Cost Savings Actually Come From.

The financial case for this approach is often misunderstood.

I would not promise that every DBA will be 40% more productive or that Copilot will cut database outages in half. Those are impressive claims until somebody asks to see the measurements.

The real opportunities are more concrete:

**Less investigation waste.** Better telemetry and AI-assisted summarization can reduce time spent assembling familiar evidence. Measure the minutes actually saved across comparable incidents.

**Fewer escaped regressions.** Representative performance tests and stronger review habits can prevent expensive deployment mistakes. Track changes that failed before release versus incidents found afterward.

**Less overprovisioning by guesswork.** If a database is slow because one poorly behaved workload drives contention, adding hardware might conceal the issue rather than cure it. A verified tuning improvement may defer unnecessary capacity expenditure—but only if actual capacity plans change.

**Better use of senior expertise.** Senior DBAs can spend less time rewriting routine diagnostics and more time on architecture, recoverability, security, and modernization. This is productive capacity, not automatic payroll savings.

**Faster recovery when something does break.** Good incident context, reliable backups, tested runbooks, and clearly owned decisions can reduce recovery confusion. Any claim of lower MTTR must be proven with real incident records.

If you want a business case, measure the baseline first, include AI tooling and monitoring costs, and compare actual outcomes over time. There is nothing wrong with a small improvement supported by evidence. There is something wrong with a big percentage invented for a slide.

---

## Closing: Hire AI for Speed. Keep Engineers for Judgment.

Back to that Thursday release.

The initial instinct was to find the fastest technical response: add an index, restart something, upgrade hardware, force a plan. Each idea sounded proactive. None was the first question the team actually needed to answer.

The breakthrough was understanding which customer transaction had failed, why one data distribution behaved differently from another, and what the evidence said about the change.

That is what experienced database professionals do well. They connect query behavior to business consequences.

AI can help us move through the mechanical parts of that work: explaining code, locating related incidents, preparing test cases, checking assumptions, and summarizing observations. But the most important work remains human. Someone must understand what the application promises. Someone must decide whether the risk is acceptable. Someone must own the release—and the rollback if the world behaves differently than the test lab.

The future of SQL Server engineering is not a contest between an experienced DBA and an enthusiastic assistant.

It is a partnership between **developers who understand the business contract, DBAs who understand the engine and workload, and AI tools that make the evidence easier to work with**.

I would rather have a team that asks one brilliant question and measures the answer than a team that generates fifty beautiful scripts and deploys the wrong one.

Because sometimes the database isn't slow.

**Our decisions are.**

---

## Author's Technical Notes and References

**Scope:** This article is an original editorial treatment of evidence-driven SQL Server engineering. The incident and dialogue are illustrative, not a representation of a documented customer incident. Recommendations must be adapted to the SQL Server build, deployment model, corporate security policy, and workload.

**Selected official references:**

1. Microsoft Learn — [Monitor Performance by Using the Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store?view=sql-server-ver17). Background for plan history, runtime aggregates, wait dimensions, and regression investigations.
2. Microsoft Learn — [Best Practices for Monitoring Workloads with Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store?view=sql-server-ver17). Workload investigation and meaningful metric comparisons.
3. Microsoft Learn — [Tune Performance with the Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/tune-performance-with-the-query-store?view=sql-server-ver17). Supported query-tuning and plan-related capabilities.
4. Microsoft Learn — [Get Started with GitHub Copilot in SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/get-started). Copilot availability, supported workbench versions, and setup.
5. Microsoft Learn — [GitHub Copilot Agent Mode in SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/agent-mode). Agent tooling is version-dependent and requires additional review of tool access and execution behavior.
6. Microsoft Learn — [Database Instructions in GitHub Copilot for SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/database-instructions). Database context guidance and its version-specific prerequisites.

**Verification boundary:** No production database, SSMS installation, Copilot account, benchmark workload, or customer incident was tested for this article. The example SQL is conceptual and must be tested before reuse. Neither a successful compilation nor model agreement is proof of correctness, performance, or operational safety.


# The Index That Made One Query Fast and the Whole System Slower

**A realistic release-night story about how experienced SQL Server DBAs and developers actually find the real problem using Query Store, execution plans, telemetry, GitHub Copilot, and disciplined automation**

It was 11:47 p.m. on a Thursday release night.

The deployment had gone in cleanly. The application team was already celebrating in the Teams channel. Then the first alerts started landing: checkout latency was climbing, and a handful of “payment authorization timeout” tickets appeared. By 12:10 a.m. the average checkout time had moved from ~180 ms to just over 1.4 seconds. Not a full outage, but bad enough that the on-call rotation was activated.

I’ve been on both sides of this call more times than I care to count — as the DBA staring at wait stats and as the developer who just pushed what looked like a harmless performance improvement. What follows is a composite of several real nights, cleaned up and made specific so the lessons are clear.

---

## What the Team Saw First

The first thing everyone looked at was the obvious candidate: a newly introduced query that fetched recent order history for the logged-in customer. In staging it had been slow. Someone (with the help of GitHub Copilot) had added a covering index and the query went from 80 ms to 4 ms. The PR was approved. Everyone was happy.

On production, that same query was indeed fast. Query Store confirmed it. The problem was everything else.

This is the less-discussed failure mode I want to highlight:

> **Teams often optimize one query so successfully that they make the overall workload slower.**

The new index was great for the order-history query. It was terrible for the high-volume insert and update path that wrote new orders and payment records. Those writes now had to maintain an extra nonclustered index on a hot table during peak traffic. Logical writes went up, PAGEIOLATCH and WRITELOG waits increased, and the checkout pipeline — which is dominated by writes — slowed down.

The single-query win created a system-level loss.

---

## How Experienced Teams Actually Investigate

Here is the sequence that worked that night. It is deliberately boring and measurable.

### 1. Establish the time boundary first

We did not start by guessing indexes. We started by asking:

- When did the regression begin?
- Which queries or plans changed behavior in that window?
- Did the overall workload shape change, or only a few statements?

Query Store + the deployment timestamp answered the first two questions quickly.

We pulled a narrow window (the 30 minutes before and after the release) and looked at:

- Top consumers by total duration and total CPU
- Plan changes for the same query_id
- Wait categories that moved the most

The order-history query looked better. Several write-heavy procedures looked worse. That single observation already changed the conversation from “the new query is slow” to “something about the release is hurting the write path.”

### 2. Use GitHub Copilot for structured analysis, not for “the answer”

Inside SSMS we used Copilot the same way a senior engineer uses a junior: give it clean evidence and force it to stay inside the evidence.

We fed it:

- The before/after plan XML for the order-history query
- The before/after runtime stats for the top write procedures
- A short list of the new indexes that shipped in the release
- The exact deployment time

The prompt was deliberately constrained:

```text
You are assisting a senior SQL Server DBA and application developer.
Analyze only the telemetry and plans provided below.
Do not invent missing data.

1. Identify which statements improved and which degraded after the deployment.
2. For each degraded statement, list the most likely contributing changes from the release.
3. Separate single-query improvements from overall workload impact.
4. Suggest the smallest set of measurements we should take next in staging.
5. Do not recommend production changes yet.
```

Copilot correctly highlighted that the new covering index on the Orders table was the strongest candidate for the write regression. It also correctly noted that the order-history query itself was no longer the problem. That saved us from spending the night tuning a query that was already fast.

### 3. Reproduce the write impact in staging with realistic concurrency

This is where many teams go wrong. They test the SELECT in isolation and declare victory.

We did the opposite. We took the new index into a staging environment that had:

- A realistic data distribution
- Concurrent order-insert and payment-update traffic
- The same compatibility level and max degree of parallelism settings as production

We measured three things before and after the index:

- Duration and logical writes of the high-volume write procedures
- Average and p95 checkout latency under load
- Transaction log generation rate

The numbers were unambiguous. The single SELECT was faster. The overall checkout path was slower. The extra index maintenance was the dominant cost.

### 4. Controlled automation for the repetitive parts only

We did not let any tool touch production. We did use controlled automation for three safe tasks:

- Pulling the same Query Store window every 10 minutes so we could see whether the regression was still growing
- Capturing a consistent set of wait stats and file I/O stats
- Packaging the before/after plans and runtime numbers into a single evidence folder

Everything that could change data or schema stayed behind a human approval gate.

---

## The Actual Root Cause (and the Fix)

The root cause was straightforward once we stopped looking only at the query that “looked” slow:

- A new nonclustered covering index on the Orders table dramatically helped one read path.
- The same table received a high rate of inserts and updates during checkout.
- The additional index maintenance increased write latency enough to move the entire checkout distribution.

The fix was not “remove the index and suffer.” It was:

1. Keep the index, but make it filtered so it only covered the rows the order-history query actually needed.
2. Confirm in staging that the filtered index still gave the SELECT its win while dramatically reducing the write overhead.
3. Deploy the filtered version with a clear rollback plan and explicit success metrics (checkout p95 and write procedure duration).

After the filtered index went in, the SELECT stayed fast and the overall checkout latency returned to normal.

---

## Different Example Code: Finding Workload-Level Regressions

Here is a different set of diagnostic scripts from the ones used in previous articles. These focus on comparing total workload impact rather than single-query averages.

### 1. Identify statements whose total impact moved the most

```sql
-- Compare total duration impact in two Query Store windows
-- Window A = before release, Window B = after release
DECLARE @BeforeStart datetimeoffset = '2026-10-29 22:00:00 -05:00';
DECLARE @BeforeEnd   datetimeoffset = '2026-10-29 23:00:00 -05:00';
DECLARE @AfterStart  datetimeoffset = '2026-10-29 23:15:00 -05:00';
DECLARE @AfterEnd    datetimeoffset = '2026-10-30 00:15:00 -05:00';

;WITH BeforeStats AS (
    SELECT
        q.query_id,
        SUM(rs.count_executions) AS execs,
        SUM(rs.avg_duration * rs.count_executions) AS total_duration_us
    FROM sys.query_store_query q
    JOIN sys.query_store_plan p ON p.query_id = q.query_id
    JOIN sys.query_store_runtime_stats rs ON rs.plan_id = p.plan_id
    JOIN sys.query_store_runtime_stats_interval i
        ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE i.start_time >= @BeforeStart AND i.end_time <= @BeforeEnd
      AND rs.execution_type = 0
    GROUP BY q.query_id
),
AfterStats AS (
    SELECT
        q.query_id,
        SUM(rs.count_executions) AS execs,
        SUM(rs.avg_duration * rs.count_executions) AS total_duration_us
    FROM sys.query_store_query q
    JOIN sys.query_store_plan p ON p.query_id = q.query_id
    JOIN sys.query_store_runtime_stats rs ON rs.plan_id = p.plan_id
    JOIN sys.query_store_runtime_stats_interval i
        ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
    WHERE i.start_time >= @AfterStart AND i.end_time <= @AfterEnd
      AND rs.execution_type = 0
    GROUP BY q.query_id
)
SELECT
    COALESCE(b.query_id, a.query_id) AS query_id,
    b.execs AS before_execs,
    a.execs AS after_execs,
    CAST(b.total_duration_us / 1000.0 AS decimal(18,1)) AS before_total_ms,
    CAST(a.total_duration_us / 1000.0 AS decimal(18,1)) AS after_total_ms,
    CAST((a.total_duration_us - b.total_duration_us) / 1000.0 AS decimal(18,1)) AS delta_total_ms
FROM BeforeStats b
FULL OUTER JOIN AfterStats a ON a.query_id = b.query_id
ORDER BY ABS(ISNULL(a.total_duration_us,0) - ISNULL(b.total_duration_us,0)) DESC;
```

### 2. Check whether a new index is hurting writes

```sql
-- Simple operational check: look at write-related waits and log flush latency
-- around the time the new index became active
SELECT
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    signal_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type IN (
    'WRITELOG',
    'PAGEIOLATCH_EX',
    'PAGEIOLATCH_SH',
    'PAGELATCH_EX',
    'PAGELATCH_SH',
    'LOGBUFFER'
)
ORDER BY wait_time_ms DESC;
```

These two queries push the investigation toward total impact and write-path cost instead of single-statement averages.

---

## Lessons That Actually Stick

1. **A fast query is not the same as a healthy workload.**  
   Always measure the statements that dominate total duration and total CPU, not just the one that looks ugly in isolation.

2. **GitHub Copilot is excellent at organizing evidence and generating testable hypotheses.**  
   It is a poor replacement for measured proof and human judgment about production risk.

3. **Staging must include the write path.**  
   If your test only exercises the SELECT, you will miss the index-maintenance cost that shows up under real concurrency.

4. **Record the negative result.**  
   The fact that the original covering index helped one query and hurt the system is valuable knowledge. Put it in the case library so the next engineer does not repeat the same experiment.

5. **Automation should collect and package evidence. Humans should still own every change that can affect data or schema.**

---

## Closing

Release nights will keep happening. New indexes will keep looking attractive in isolation. The teams that get through those nights cleanly are the ones that treat “what changed for the whole workload?” as a first-class question instead of an afterthought.

Use Query Store and telemetry to establish the facts.  
Use GitHub Copilot to organize those facts and propose the next measurement.  
Use staging to prove impact on both the target query and the surrounding workload.  
Use controlled automation only for the repetitive collection work.  
Keep the final decision with the people who understand the business risk.

That combination does not eliminate tough nights. It just makes them shorter, clearer, and far less likely to end with an index that helps one statement while quietly damaging everything else.

---

*Written for SQL Server DBAs and developers who have lived through release-night regressions and want a more reliable way to find the real problem.*
