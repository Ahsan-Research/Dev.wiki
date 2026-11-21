


---


# Chapter 21: Patching, Updates, and Lifecycle Management — The Operational Discipline That Outlives the Migration



---

I want to tell you about a conversation I had with a client's security team that changed how I think about patching.

We were reviewing their migration plan. The database migration was on schedule. The cutover was six weeks away. Then the security lead asked a question that stopped the meeting: "What is your patching cadence for the on-premises instances that are not migrating until Q3?"

The DBA said, "We patch quarterly, unless there is a critical security update."

The security lead nodded. Then she said, "And what happens when Microsoft stops releasing patches for SQL Server 2016 in July 2026, but your Q3 migration slips to Q4 because the application vendor needs more testing time?"

Silence.

That is the lifecycle trap. The migration plan assumes the source environment stays supported until the cutover. The calendar does not care about your plan. SQL Server 2016 reached end of extended support in July 2026. If your migration slips, you are running an unsupported database while you wait.

This chapter is about the operational discipline that keeps your estate secure and supported through the migration window and beyond. It is not glamorous. It is not the part of the project that gets executive attention. But it is the difference between a migration that completes cleanly and one that stumbles into a compliance finding because the source outlived its support window.

---

## 21.1 The Patching Dilemma: Who Owns What on Each Platform

The first thing you need to understand about patching in a hybrid environment is that the responsibility model changes depending on where the database lives. This is not a minor detail. It determines who gets woken up at 2 AM when a security bulletin drops.

**SQL Server on Azure VMs:** You own the patching. Microsoft patches the underlying host infrastructure, but the guest OS and the SQL Server instance are your responsibility. The SQL IaaS Agent Extension can automate patching, but you configure the schedule and you verify the outcome. If a patch breaks something, you roll it back.

**Azure SQL Managed Instance:** Microsoft owns the patching. The instance receives updates on a schedule determined by the update policy you selected. You can configure a maintenance window to control when updates are applied, but you cannot indefinitely defer them. If an update introduces a regression, your options are limited: you can open a support case, but you cannot roll back the platform update yourself.

**Azure SQL Database:** Microsoft owns the patching, completely. There is no maintenance window configuration at the database level (though there are some controls at the server level). The database receives updates on Microsoft's schedule. You have no visibility into what is being patched and no control over when.

**The trainer's note:** If you are migrating to Managed Instance, the update policy decision from Chapter 12 is a patching decision. The SQL Server 2025 update policy aligns your database format with SQL Server 2025 and gates access to features like Optimized Locking and DOP Feedback . The Always-up-to-date policy gives you the newest features faster but removes your ability to restore to SQL Server 2025 or configure bidirectional failover with the link feature . Choose based on your operational requirements, not just the feature list.

---

## 21.2 The SQL Server 2025 Update Cadence: What to Expect

SQL Server 2025 is now shipping cumulative updates on a regular cadence. As of November 2026, the current build is CU11 (17.0.5065.9), released on November 12, 2026 . The CU cadence has been roughly monthly since the initial release.

**What the CUs contain:** Cumulative updates include both security fixes and non-security bug fixes. They are cumulative, meaning CU11 includes all fixes from CU1 through CU10. You do not need to install intermediate CUs. You install the latest one.

**The GDR releases:** Microsoft also releases GDR (General Distribution Release) updates that contain only security fixes, no non-security fixes. These are for organizations that want the minimum change footprint. The current GDR is 17.0.1155.3, also released in November 2026 .

**The decision:** Most organizations should be on the CU cadence. The non-security fixes in CUs address real bugs that affect real workloads. The GDR cadence is for organizations with strict change control that cannot absorb non-security changes on a monthly basis. If you are on GDR, you are accepting that known bugs will not be fixed until the next GDR release.

**The SQL Server 2025 CU11 security fixes:** This is worth noting because it illustrates why patching matters. CU11 includes a significant number of security hardening fixes for replication, SQL Server Agent, and PolyBase . If you are running replication in your environment (and many enterprises are), this CU is not optional. The fixes address input validation, authorization checks, and information disclosure vulnerabilities.

---

## 21.3 The 2027 Monitoring Retirement: A Patching-Adjacent Deadline

I covered the monitoring retirement in Chapter 19, but it belongs here too because it is a lifecycle event that affects your patching strategy.

Microsoft is retiring its legacy on-premises monitoring tools in early 2027. This is not a SQL Server patch. It is a platform change. But it affects how you verify that your patches were applied correctly.

If your patching verification process depends on SQL Server Profiler traces or SCOM dashboards, that process will break in 2027. You need to move your verification to Extended Events and Azure Monitor before the retirement date.

**The practical implication:** Do not schedule a major patching cycle for Q1 2027 without first validating that your monitoring and verification tooling is functional on the new stack. You do not want to apply a CU and then discover that you cannot verify the outcome because your monitoring tool has been retired.

---

## 21.4 The Hybrid Patching Strategy: Coordinating Across Platforms

If you have a hybrid estate during migration—some databases on-premises, some in Azure—you have a coordination problem. The on-premises instances follow your patching schedule. The Managed Instance follows Microsoft's schedule. The Azure VMs follow your schedule, but the underlying host is patched by Microsoft on a different cadence.

**The coordination principles:**

**Align the SQL Server build versions.** If you are using the Managed Instance link or any form of replication between on-premises and Azure, the source and target should be on compatible build versions. A major version mismatch can break replication. A CU mismatch is usually fine, but the source should not be more recent than the target if you are failing over to the target.

**Test patches on the target first.** If you are migrating to Managed Instance, you do not control when the instance is patched. But you can control when you test your application against the new build. Before a major CU that you know is coming (check the SQL Server release notes), run your application smoke test against a staging Managed Instance that has already received the update.

**Document the patching responsibility matrix.** For every database in your estate, document who is responsible for patching, what the cadence is, and what the verification process is. This document should be part of your migration runbook, not an afterthought.

| **Platform** | **Patching Owner** | **Cadence** | **Your Verification** |
|:---|:---|:---|:---|
| SQL Server on Azure VMs | You (guest OS and SQL) | Your schedule (via SQL IaaS Extension) | Check SQL error log, query `@@VERSION` |
| Azure SQL Managed Instance | Microsoft (with maintenance window) | Microsoft schedule (policy-dependent) | Check portal for update status, query `@@VERSION` |
| Azure SQL Database | Microsoft | Microsoft schedule | Query `@@VERSION`, check portal |
| On-premises SQL Server | You | Your schedule | Check SQL error log, query `@@VERSION` |

---

## 21.5 The ESU Countdown: Keeping Unsupported Instances Secure Until Migration

This is the uncomfortable part. If you have SQL Server 2016 or 2017 instances that are not migrating until 2027 or later, you are running unsupported software. The ESU bridge is the only thing keeping you compliant and secure.

**The ESU reality for SQL Server 2016:** Support ended in July 2026. ESU is available for three years, through July 2029. After that, there is no legal, supported way to run SQL Server 2016.

**The ESU reality for SQL Server 2017:** Support ends in October 2027. ESU will be available after that, but the pricing escalates and the window is finite.

**What ESU actually gives you:** Security updates only. Not bug fixes. Not feature updates. Not support for new compatibility levels. If you have a non-security bug that is causing production problems, ESU will not fix it. You live with it until you migrate.

**The operational discipline for ESU instances:**

**Apply every ESU security update promptly.** The whole point of ESU is security. If you are paying for it and not applying the patches, you are paying for nothing. Schedule the ESU patches on the same cadence as your supported instances.

**Monitor for vulnerabilities actively.** Unsupported software is a target. Security researchers know that SQL Server 2016 instances are not receiving regular patches. If a vulnerability is discovered and Microsoft does not release an ESU patch (because it is not rated critical), you are exposed. Keep your firewall rules tight. Limit network access to the instance.

**Document the decommission date.** Every ESU instance should have a planned decommission date in the project plan. The ESU bridge has a hard stop in 2029. The decommission date should be before that, not on that date.

---

## 21.6 Automating Patching with Azure Arc and Automation

If you have Arc-enabled SQL Server instances on-premises or on Azure VMs, you can automate the patching process using Azure Automation and the SQL IaaS Agent Extension.

**The automation path:**

**Step 1: Register the SQL Server VMs with the SQL IaaS Agent Extension.** This is required for automated patching. The extension provides the management plane for patching, backup, and other operational tasks.

**Step 2: Configure the patching schedule.** In the Azure portal, navigate to the SQL virtual machine resource. Select "Patching." Configure the schedule: day of week, time, and maintenance window duration.

**Step 3: Configure the patch classification.** You can choose to apply all patches, or only critical security updates, or only CU updates. The classification depends on your change control policy.

**Step 4: Set up notifications.** Configure alerts for patch success and failure. If a patch fails, you need to know immediately, not when the next scheduled patching window arrives.

**Step 5: Verify.** After the patching window, query `@@VERSION` on the instance to confirm the build number. Check the SQL Server error log for any errors during startup.

**The Arc-enabled on-premises path:** If the SQL Server instance is Arc-enabled but running on-premises (not on an Azure VM), the automation options are more limited. The SQL IaaS Agent Extension is designed for Azure VMs. For on-premises Arc-enabled instances, you can use Azure Automation runbooks to execute patching scripts, but the integration is not as seamless.

---

## 🧪 Lab 21A: Configure Automated Patching for a SQL Server on Azure VM

**Objective:** Configure automated patching for a SQL Server on Azure VM using the SQL IaaS Agent Extension and verify the patch was applied.

**Prerequisites:**
- A SQL Server on Azure VM registered with the SQL IaaS Agent Extension.
- Access to the Azure portal with appropriate permissions.
- A maintenance window defined.

**Step 1: Verify the SQL IaaS Agent Extension is registered.**

In the Azure portal, navigate to the SQL virtual machine resource. Verify that the status shows "Registered" and the management mode is "Full."

```powershell
# Or verify via PowerShell
Get-AzSqlVM -ResourceGroupName "YourRG" -Name "YourSQLVM" | Select-Object SqlManagementType
```

**Step 2: Configure the patching schedule.**

In the SQL virtual machine resource, select **Patching** from the left menu. Select **Enable**. Configure the schedule:
- **Day of week:** Sunday (or your preferred day)
- **Start time:** 2:00 AM (or your maintenance window)
- **Maintenance window duration:** 60 minutes (adjust based on your patch size)
- **Patch classification:** Critical or All (depending on your policy)

**Step 3: Verify the configuration.**

After saving, verify that the patching schedule is active.

```powershell
# Verify patching configuration
Get-AzSqlVMPatchingSettings -ResourceGroupName "YourRG" -SqlVMName "YourSQLVM"
```

**Step 4: Trigger an on-demand patch assessment (optional).**

You can trigger a patch assessment to see what patches are available without applying them.

```powershell
# Trigger assessment
Start-AzSqlVMPatchAssessment -ResourceGroupName "YourRG" -SqlVMName "YourSQLVM"

# Check results
Get-AzSqlVMPatchAssessment -ResourceGroupName "YourRG" -SqlVMName "YourSQLVM"
```

**Step 5: Verify after the patching window.**

After the scheduled patching window, connect to the SQL Server instance and query the version.

```sql
SELECT @@VERSION AS SQLVersion;
```

Compare the build number to the expected build from the Microsoft release notes .

**Expected output:** A SQL Server on Azure VM with automated patching configured and verified. The build number should match the latest CU or GDR for your SQL Server version.

> **⚠️ WARNING:** Automated patching can restart the SQL Server service and the VM. Schedule the patching window during a maintenance window that is approved by the business. Test the patching process on a non-production VM before enabling it on production.

---

## Chapter Summary

Patching and lifecycle management are the operational disciplines that keep your estate secure and supported through the migration window and beyond.

The patching responsibility model changes by platform. You own patching on Azure VMs. Microsoft owns it on Managed Instance and Azure SQL Database. The update policy you select determines what features you get and what rollback capabilities you retain.

SQL Server 2025 is on a monthly CU cadence. The current build is CU11 (November 2026). The CUs contain security and non-security fixes. Apply them unless you have a documented reason to be on the GDR cadence.

The 2027 monitoring retirement affects your ability to verify patches. Migrate your verification tooling to Extended Events and Azure Monitor before the retirement date.

For hybrid estates, align SQL Server builds, test patches on the target, and document the responsibility matrix.

ESU instances require active management. Apply every security update. Monitor for vulnerabilities. Document the decommission date. The ESU bridge has a hard stop in 2029.

Automate patching with the SQL IaaS Agent Extension and Azure Automation where possible. Verify after every patching window.

**Next chapter:** We will move into Part VI and tackle performance tuning in the Azure environment—the "it was fast on-premises" problem, the Azure-specific wait stats, and the query tuning strategies that work when the storage architecture is different.

---

## References and Source Notes

- Managed Instance update policy feature comparison, SQL Server 2025 update policy default, and Always-up-to-date limitations: Microsoft Learn, Update policy for Azure SQL Managed Instance .
- SQL Server 2025 CU11 (17.0.5065.9) and GDR (17.0.1155.3) build numbers and release dates: Microsoft Support, Latest updates and version history for SQL Server .
- SQL Server 2025 CU11 security hardening fixes for replication, SQL Server Agent, and PolyBase: Microsoft Support, KB5129223 .
- SQL Server 2025 breaking changes for linked servers and replication encryption: Microsoft Learn, Breaking changes to Database Engine features in SQL Server 2025 .
- SQL Server 2025 supported upgrade paths from SQL Server 2014 SP3 and later: Microsoft Learn, Supported version and edition upgrades .

**Verification Needed:** The SQL Server 2025 CU cadence and build numbers should be verified against the Microsoft release notes at the time of publication. The specific patching automation cmdlets for the SQL IaaS Agent Extension may vary by module version. The ESU pricing and availability for SQL Server 2016 and 2017 should be confirmed with your Microsoft licensing representative.

---


# Chapter 22: Performance Tuning in the Azure Environment — The "It Was Fast On-Premises" Problem



---

I want to tell you about the first time a client said to me, "The database is slower in Azure, and I don't know why."

We had migrated a 400GB OLTP database from a physical server with a local SAN to Azure SQL Managed Instance General Purpose. The cutover was clean. The data was intact. The application connected. But the users noticed immediately. Reports that took eight seconds on-premises took twenty-two seconds on Managed Instance. The DBA checked CPU. It was fine. He checked memory. It was fine. He checked the query plans. They were identical to the on-premises plans.

The problem was not the plan. It was the storage latency. The on-premises SAN had 2ms read latency. General Purpose Managed Instance uses remote storage with 5–10ms latency. For a workload that was doing thousands of small random reads per second, that difference was cumulative. Every read was a few milliseconds slower. Multiply that by a million reads, and the report goes from eight seconds to twenty-two.

That is the "it was fast on-premises" problem. It is not a bug. It is an architectural difference. And the fix is not always to throw more compute at it. Sometimes the fix is to understand what Azure is actually doing and to tune for the platform you are on, not the platform you left.

This chapter is about performance tuning in Azure. The wait statistics that mean something different. The resource limits that are hard ceilings. The query tuning strategies that work when the storage architecture has changed. And the SQL Server 2025 features that can help—if you understand what they actually do.

---

## 22.1 The Azure Resource Model: Ceilings, Not Bottlenecks

On-premises, performance tuning is about finding the bottleneck and eliminating it. You have a fixed amount of CPU, memory, and I/O. The bottleneck is whichever resource runs out first. You add more of that resource, or you reduce consumption.

In Azure, the model is different. You have **resource limits**—hard ceilings that are enforced by the platform. When you hit the ceiling, you are throttled. It does not matter that the underlying hardware has more capacity. The platform enforces the limit you paid for.

**For Azure SQL Database**, the limits are exposed in `sys.dm_db_resource_stats`. This view shows CPU, data I/O, log write, and worker utilization as a percentage of the limit. If CPU is at 100%, you are being throttled. If data I/O is at 100%, you are being throttled. The DMV tells you which resource is the constraint .

**For Managed Instance**, the limits depend on the service tier and the hardware generation. General Purpose and Business Critical have different storage architectures and different limits. The `sys.dm_user_db_resource_governance` view shows the resource governance limits for the instance.

**For SQL Server on Azure VMs**, the limits are the VM size caps. The VM has a maximum IOPS and throughput, regardless of how many disks you attach. If you attach four Premium SSDs that can each do 5,000 IOPS, but the VM size caps at 12,800 IOPS, you get 12,800. The VM-level cap is the ceiling.

**The tuning principle:** In Azure, you do not tune to eliminate the bottleneck. You tune to stay below the ceiling. If you are consistently hitting the CPU ceiling, you either need more CPU (scale up) or less CPU consumption (tune queries). If you are hitting the I/O ceiling, you need more IOPS (scale up or change tier) or less I/O consumption (tune queries, add indexes).

---

## 22.2 The Wait Statistics That Mean Something Different in Azure

I covered wait statistics in Chapter 6. In Azure, some of them mean something different than they did on-premises.

**PAGEIOLATCH vs. IO_QUEUE_LIMIT.** On-premises, `PAGEIOLATCH_SH` and `PAGEIOLATCH_EX` indicate storage latency. In Azure, they still indicate storage latency, but the cause is different. If you see `PAGEIOLATCH` waits on Azure SQL Database, it usually means you are hitting the data I/O limit for your service tier. The storage is not slow. The platform is throttling you. The fix is to reduce I/O consumption or scale up to a tier with more I/O capacity.

`IO_QUEUE_LIMIT` is an Azure-specific wait type. It indicates that the I/O queue depth has reached the limit for your service tier. This is a hard ceiling. You cannot tune your way past it. You need more I/O capacity.

**INSTANCE_LOG_GOVERNOR on Managed Instance.** This wait type indicates that the log generation rate is being throttled. Managed Instance enforces a log rate limit. If your workload generates log faster than the limit, you will see this wait. The limit depends on the service tier and the hardware. The fix is to reduce log generation (smaller transactions, fewer index rebuilds) or move to a tier with a higher log rate limit.

**RBIO_RG_* waits in Hyperscale.** If you are on Azure SQL Database Hyperscale, you may see wait types that start with `RBIO_RG_`. These indicate that log consumption is being delayed by a secondary replica, a page server, or the log service. The Hyperscale architecture distributes log processing across multiple components. If one component falls behind, the log rate is reduced. The `sys.dm_hs_database_log_rate()` function provides details on which component is the constraint .

**The translation table:** When you see a wait type in Azure that you did not see on-premises, do not assume it is a SQL Server problem. Look it up. It is probably a platform limit. The fix is usually to adjust the tier or reduce consumption, not to rewrite the query.

---

## 22.3 Query Store: The Most Important Tool You Are Not Using Enough

I mentioned Query Store in earlier chapters. In Azure, it is not just useful. It is essential.

**Why Query Store matters more in Azure:** The platform enforces limits. If a query regresses and starts consuming more CPU or I/O than it did before, you will hit the ceiling faster. Query Store tells you which queries are consuming the most resources, which queries have regressed, and which plans changed.

**The baseline workflow:** Before you migrate, capture the top queries by CPU, by logical reads, and by duration on the source. After migration, compare the target to the baseline. If a query that was in the top 20 on-premises is now consuming 40% of the CPU on Azure, it regressed. Query Store will show you the plan change.

**Forcing plans:** If a query regressed because the optimizer chose a different plan, you can force the old plan with `sp_query_store_force_plan`. This is a temporary fix, not a permanent solution. But it buys you time to investigate and tune properly.

**The SQL Server 2025 enhancement:** Query Store now captures performance on readable secondaries by default . If you are using Always On Availability Groups on Azure VMs, this means you can monitor query performance on the secondary replicas, not just the primary. This is valuable for read-scale-out architectures.

---

## 22.4 The SQL Server 2025 Features That Actually Help

SQL Server 2025 includes several intelligent query processing features that can improve performance without manual tuning. But they come with caveats. I am going to tell you which ones matter for migration and what to watch out for.

**Optional Parameter Plan Optimization (OPPO).** This is the feature that has the most immediate impact for common application patterns. If you have queries with `WHERE col = @p OR @p IS NULL`, OPPO generates separate plans for the NULL and NOT NULL cases. The improvement can be dramatic. I have seen queries go from millions of reads to thousands .

The caveat: OPPO requires compatibility level 170. If you are staging your compatibility level upgrade as I recommended in Chapter 7, you will not get OPPO until you reach 170. Plan for this in your optimization timeline.

**Parameter Sensitive Plan (PSP) optimization.** PSP generates multiple plans for queries where different parameter values produce different cardinality estimates. This is the feature that fixes parameter sniffing. It has been available since SQL Server 2022, but it is more aggressive at level 170.

The caveat: PSP can change plans that were working fine. Use Query Store to detect regressions and force plans if needed.

**Degree of Parallelism (DOP) feedback.** This is now on by default in SQL Server 2025 . It learns the optimal DOP for a query based on historical performance and persists the correction through Query Store. The caveat: if you had instance-level MAXDOP configured as a workaround for a specific query, DOP feedback might conflict with it. Check your MAXDOP settings after migration.

**Cardinality Estimation (CE) feedback for expressions.** This extends CE feedback to expressions, not just columns. It can correct row estimate errors for things like `WHERE YEAR(OrderDate) = @year` . The caveat: if your workload was tuned around a bad estimate, CE feedback might "fix" it and change performance. Test with Query Store forced plans as a safety net.

**The compatibility level warning.** Microsoft's own guidance and community experience confirm that flipping directly from an old compatibility level to 170 can cause performance regressions . The recommended approach is to stage the upgrade: run at the old level for a week or two with Query Store enabled, then flip to 170, then use Query Store to find and fix regressions.

---

## 22.5 The Storage Tuning That Actually Matters

Storage is where most Azure performance problems originate. The compute is usually fine. The memory is usually fine. The storage is where the architectural difference between on-premises and Azure shows up.

**For Managed Instance General Purpose:** The storage uses remote page blobs. The latency is 5–10ms, not the 1–2ms you might have had on-premises. If your workload is sensitive to read latency—many small random reads—you will feel the difference. The fix is either to move to Business Critical (local SSD, 1–2ms latency) or to reduce the number of reads (add indexes, optimize queries).

**The Next-gen General Purpose option:** If you are on General Purpose and the latency is a problem, check whether Next-gen General Purpose is available in your region. It uses managed disks instead of page blobs and offers better storage performance at the same baseline cost. It is the better choice for new deployments.

**For SQL Server on Azure VMs:** The storage tuning is more direct. You control the disk configuration. The key decisions: Premium SSD v2 for data and log (independent IOPS and throughput), tempdb on local ephemeral SSD, host caching Read-only for data and None for logs. The VM-level IOPS cap is the constraint you need to design around.

**The tempdb trap:** On Azure VMs, tempdb on the local D: drive is the single most impactful storage optimization. The local SSD offers microsecond latency. If you are running tempdb on a remote disk, you are leaving performance on the table.

---

## 22.6 The Application Tuning That Azure Demands

Azure is less forgiving of inefficient application patterns than on-premises. On-premises, you could throw hardware at a chatty application. In Azure, the resource limits and the per-operation cost make chatty applications expensive and slow.

**The chatty application problem:** An application that makes many small round trips to the database—one query per row, one call per lookup—performs poorly in Azure. The network latency between the application and the database is higher than it was on-premises, especially if the application is not co-located with the database. The fix is to batch operations, use stored procedures, or reduce the number of round trips.

**The connection pooling problem:** If the application opens and closes connections frequently, it will suffer in Azure. Connection establishment is slower, especially for serverless databases that may have paused. Use connection pooling. Keep connections alive.

**The retry logic problem:** I mentioned this in Chapter 7. If the retry logic is configured to retry all exceptions, it will retry constraint violations and deadlocks, creating duplicate data or masking problems. Configure retry logic to handle only transient faults.

**The parameterization problem:** Ad-hoc queries that are not parameterized cause compilation storms. On-premises, the plan cache could absorb this. In Azure, the resource limits make compilation storms more visible. Use parameterized queries or `sp_executesql`. SQL Server 2025 includes `OPTIMIZED_SP_EXECUTESQL` to reduce compilation storms by treating `sp_executesql` like stored procedures for compilation .

---

## 🧪 Lab 22A: Diagnose and Resolve a Post-Migration Performance Regression

**Objective:** Use Query Store and wait statistics to diagnose a performance regression after migration and resolve it.

**Prerequisites:**
- A migrated database on Azure SQL Managed Instance or Azure SQL Database.
- Query Store enabled on the database.
- A baseline of top queries by CPU and logical reads from the source.

**Step 1: Identify the regression.**

Query Query Store for queries where the average CPU or duration has increased significantly since migration.

```sql
SELECT TOP 10
    q.query_id,
    p.plan_id,
    rs.count_executions,
    CAST(rs.avg_cpu_time / 1000.0 AS decimal(18, 2)) AS avg_cpu_ms,
    CAST(rs.avg_duration / 1000.0 AS decimal(18, 2)) AS avg_duration_ms,
    rs.avg_logical_io_reads,
    qt.query_sql_text
FROM sys.query_store_runtime_stats AS rs
JOIN sys.query_store_plan AS p ON p.plan_id = rs.plan_id
JOIN sys.query_store_query AS q ON q.query_id = p.query_id
JOIN sys.query_store_query_text AS qt ON qt.query_text_id = q.query_text_id
WHERE rs.last_execution_time > DATEADD(hour, -24, GETUTCDATE())
ORDER BY rs.avg_cpu_time DESC;
```

**Step 2: Check the wait statistics.**

Check the current wait statistics to identify the resource constraint.

```sql
SELECT TOP 10
    wait_type,
    wait_time_ms / 1000.0 AS wait_time_seconds,
    waiting_tasks_count,
    wait_time_ms / NULLIF(waiting_tasks_count, 0) AS avg_wait_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN (
    'CLR_SEMAPHORE', 'LAZYWRITER_SLEEP', 'RESOURCE_QUEUE',
    'SLEEP_TASK', 'SLEEP_SYSTEMTASK', 'SQLTRACE_BUFFER_FLUSH',
    'WAITFOR', 'LOGMGR_QUEUE', 'CHECKPOINT_QUEUE'
)
ORDER BY wait_time_ms DESC;
```

If the top wait is `PAGEIOLATCH` or `IO_QUEUE_LIMIT`, you are I/O-bound. If it is `RESOURCE_SEMAPHORE`, you are memory-bound. If it is `CXPACKET` or `CXCONSUMER`, you are parallelism-bound.

**Step 3: Force the old plan (temporary fix).**

If Query Store shows that the query regressed because the plan changed, force the old plan.

```sql
EXEC sp_query_store_force_plan @query_id = <query_id>, @plan_id = <old_plan_id>;
```

**Step 4: Investigate and tune.**

Use the execution plan to identify the root cause. Check for missing indexes, stale statistics, or query patterns that are not optimal for the Azure storage architecture. Add indexes or rewrite the query as needed.

**Step 5: Remove the forced plan.**

Once the query is tuned and performing well, remove the forced plan so the optimizer can choose the best plan naturally.

```sql
EXEC sp_query_store_unforce_plan @query_id = <query_id>, @plan_id = <old_plan_id>;
```

**Expected output:** A diagnosed performance regression with a documented root cause and a resolved query plan.

> **⚠️ WARNING:** Forcing a plan is a temporary fix, not a permanent solution. If you force a plan and forget to remove it, the query will use that plan forever, even if a better plan becomes available. Track your forced plans and review them regularly.

---

## Chapter Summary

Azure performance tuning is not the same as on-premises tuning. The platform enforces resource limits—hard ceilings that you cannot tune past. You tune to stay below the ceiling, not to eliminate the bottleneck.

Wait statistics mean something different in Azure. `PAGEIOLATCH` and `IO_QUEUE_LIMIT` indicate platform throttling, not storage hardware problems. `INSTANCE_LOG_GOVERNOR` and `RBIO_RG_*` waits indicate log rate limits. The fix is usually to adjust the tier or reduce consumption.

Query Store is essential. It tells you which queries regressed, which plans changed, and where the resource consumption is concentrated. Force plans as a temporary fix. Investigate and tune as the permanent solution.

SQL Server 2025 features—OPPO, PSP, DOP feedback, CE feedback—can help, but they require compatibility level 170 and they change plans. Stage the compatibility level upgrade. Use Query Store as your safety net.

Storage is where most Azure performance problems originate. General Purpose latency is higher than on-premises SAN. Business Critical is the fix for latency-sensitive workloads. On Azure VMs, Premium SSD v2 and tempdb on local SSD are the key optimizations.

Application tuning matters more in Azure. Chatty applications, frequent connection open/close, broad retry logic, and non-parameterized queries all perform worse in Azure than on-premises.

**Next chapter:** We will cover SQL Server 2025 feature validation post-migration—the specific queries to verify that Optimized Locking, OPPO, and the feedback features are actually engaged, and the process for confirming that the features you paid for are working.

---

## References and Source Notes

- SQL Server 2025 IQP features including OPPO, CE feedback for expressions, DOP feedback default-on, Query Store for readable secondaries default-on, and `OPTIMIZED_SP_EXECUTESQL`: Microsoft Learn, Maximize performance .
- Compatibility level upgrade staging recommendation and Query Store regression detection: Microsoft Q&A on SQL Server 2025 performance .
- OPPO behavior at compatibility level 170, plan splitting for NULL vs. NOT NULL parameters, and `DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION` hint: Darling Data analysis .
- Hyperscale log rate governance limits and RBIO_RG_* wait types: Microsoft Learn, Hyperscale performance diagnostics .
- Azure SQL Database isolation levels, RCSI and optimized locking default-on, Query Store usage for plan forcing: Microsoft Learn training summary .
- Azure SQL Database resource limits and `sys.dm_db_resource_stats`: Microsoft Learn training summary .

**Verification Needed:** The specific resource limits for your Azure SQL Database or Managed Instance tier should be verified against current Microsoft documentation for your region and hardware generation. The SQL Server 2025 feature behavior at compatibility level 170 should be tested in a staging environment before applying to production. The `OPTIMIZED_SP_EXECUTESQL` feature and its impact on compilation storms should be validated for your workload.

---

# Chapter 23: SQL Server 2025 Feature Validation Post-Migration — Proving You Got What You Paid For

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,800 (body)

---

I want to tell you about a validation failure that made a client question the entire migration.

We had migrated their OLTP database to Azure SQL Managed Instance with the SQL Server 2025 update policy. The cutover was clean. The application was running. The performance was acceptable. Everyone was happy.

Three months later, during a routine review, the DBA asked a simple question: "Is Optimized Locking actually working?"

We checked. It was not. The database was at compatibility level 160, not 170. The update policy was correct, but the database-level compatibility level had never been raised. The feature that was supposed to reduce lock memory and blocking had been sitting there, disabled, for three months. The migration had delivered the platform, but not the feature.

That is the validation gap. You can configure everything correctly at the platform level and still miss the database-level switch that actually enables the feature. This chapter is about closing that gap. Not with assumptions. With queries that return binary answers: on or off, working or not working.

---

## 23.1 The Validation Mindset: Prove It, Don't Assume It

The SQL Server 2025 features that matter for migration—Optimized Locking, OPPO, DOP Feedback, CE Feedback—all have prerequisites. Some require a specific compatibility level. Some require a database-scoped configuration. Some require a specific update policy on Managed Instance. Some require ADR and RCSI to be enabled.

The marketing materials show the feature working in a demo. The documentation lists the prerequisites. The validation step is where you confirm that your specific database, with your specific configuration, is actually getting the benefit.

I have seen every one of these fail:

A database at compatibility level 160 trying to use OPPO, which requires 170 .

Optimized Locking disabled because ADR was never turned on, and nobody noticed because the setting was at the database level, not the instance level .

DOP Feedback showing as enabled in the configuration but not generating any feedback because the workload never triggered a parallel plan.

CE Feedback active but the query store retention too short to capture the learning cycle.

The validation queries in this chapter are not academic. They are the same queries I run after every migration. They tell you whether the feature is available, enabled, and actually doing something.

---

## 23.2 Validating Optimized Locking

Optimized Locking is the headline feature of SQL Server 2025 for OLTP workloads. It reduces lock memory by using Transaction ID (TID) locks instead of per-row locks, and it reduces blocking through Lock After Qualification (LAQ) when RCSI is enabled .

**The prerequisites, in order:**

The database must be at compatibility level 170. ADR must be enabled. RCSI should be enabled for the full LAQ benefit. On Managed Instance, the instance must be on the SQL Server 2025 update policy or Always-up-to-date .

**The validation query:**

```sql
SELECT 
    name AS database_name,
    compatibility_level,
    is_accelerated_database_recovery_on AS ADR_Enabled,
    is_read_committed_snapshot_on AS RCSI_Enabled,
    DATABASEPROPERTYEX(name, 'IsOptimizedLockingOn') AS OptimizedLockingStatus
FROM sys.databases
WHERE database_id > 4
ORDER BY name;
```

**How to read the results:**

`OptimizedLockingStatus` returns 1 if enabled, 0 if disabled, NULL if you are not connected to the database you are querying . If it returns 0, check ADR first. If ADR is 0, Optimized Locking cannot be enabled. Enable ADR, then re-check.

If ADR is 1 but RCSI is 0, Optimized Locking may be on but the LAQ benefit is partial. The TID locking still reduces memory, but the blocking reduction requires RCSI. Decide whether to enable RCSI based on your application's tolerance for snapshot isolation semantics.

**The real-world check that matters more than the configuration:**

Configuration says the feature is on. Workload behavior tells you whether it is working. Run this query during a period of concurrent activity:

```sql
SELECT 
    request_session_id,
    resource_type,
    resource_description,
    request_mode,
    request_status
FROM sys.dm_tran_locks
WHERE resource_type = 'XACT';
```

If you see `XACT` resources with `LCK_M_S_XACT_READ` or `LCK_M_S_XACT_MODIFY` waits in `sys.dm_os_wait_stats`, Optimized Locking is engaging . If you see no XACT resources and no XACT wait types during a workload that should be generating them, the feature may be configured but not active for the queries you are running.

**The caveat that catches people:** Query hints like `UPDLOCK`, `READCOMMITTEDLOCK`, `XLOCK`, and `HOLDLOCK` reduce the benefits of Optimized Locking . If your application uses these hints heavily, the feature may be enabled but not delivering the expected improvement. Check your top queries for lock hints before you conclude that Optimized Locking is not working.

---

## 23.3 Validating OPPO (Optional Parameter Plan Optimization)

OPPO is the feature that fixes the `WHERE col = @p OR @p IS NULL` pattern. It generates separate plans for the NULL and NOT NULL cases and dispatches at runtime based on the actual parameter value .

**The prerequisite:** Compatibility level 170. On Managed Instance, the SQL Server 2025 or Always-up-to-date update policy . OPPO is on by default at level 170, but it can be disabled with the `DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION` hint or a database-scoped configuration.

**The validation approach:**

OPPO does not have a simple "is it on" property like Optimized Locking. The validation is behavioral. You find a query that uses the optional parameter pattern, check its plan cache or Query Store entries, and look for multiple plan variants.

```sql
-- Find queries with the optional parameter pattern
SELECT TOP 20
    q.query_id,
    p.plan_id,
    qt.query_sql_text,
    p.query_plan
FROM sys.query_store_query AS q
JOIN sys.query_store_query_text AS qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan AS p ON q.query_id = p.query_id
WHERE qt.query_sql_text LIKE '%OR @% IS NULL%'
   OR qt.query_sql_text LIKE '%IS NULL OR%'
ORDER BY q.query_id;
```

If OPPO is working, you should see multiple plans for the same `query_id`. One plan is optimized for the NULL case (typically a scan), and one is optimized for the NOT NULL case (typically a seek).

**The verification test:**

Run the query with a NULL parameter and a NOT NULL parameter. Check the actual execution plan for each execution.

```sql
-- Test with NULL
EXEC dbo.YourProcedure @Param = NULL;

-- Test with a value
EXEC dbo.YourProcedure @Param = 'SomeValue';
```

If the plans are different, OPPO is working. If both executions use the same plan, either OPPO is not engaged or the optimizer determined that a single plan is optimal for both cases.

**The common failure:** The database is at compatibility level 160. OPPO requires 170. This is the most common reason I see OPPO "not working" after migration. Check the compatibility level first .

---

## 23.4 Validating DOP Feedback and CE Feedback

These two features share a validation mechanism: `sys.query_store_plan_feedback`. This view shows which feedback features have generated corrections for which queries .

**The validation query:**

```sql
SELECT 
    qsq.query_id,
    qsp.plan_id,
    qspf.feature_desc,
    qspf.state_desc,
    qspf.feedback_data,
    qspf.create_time,
    qspf.last_updated_time
FROM sys.query_store_plan_feedback AS qspf
JOIN sys.query_store_plan AS qsp ON qspf.plan_id = qsp.plan_id
JOIN sys.query_store_query AS qsq ON qsp.query_id = qsq.query_id
ORDER BY qspf.last_updated_time DESC;
```

**The `feature_desc` values:**

1 = CE Feedback. 2 = Memory Grant Feedback. 3 = DOP Feedback. 4 = LAQ Feedback .

**How to interpret the results:**

If the view is empty, no feedback has been generated. That could mean the features are disabled, the workload has not triggered any feedback scenarios, or Query Store retention is too short to capture the learning cycle.

If the view has rows, check the `state_desc` column. `FEEDBACK_VALID` means the feedback was applied and verified. `VERIFICATION_PASSED` means the feedback was applied and the results were validated. `VERIFICATION_REGRESSED` means the feedback was applied but made performance worse, and the system rolled it back .

**The permission requirement:** Reading `sys.query_store_plan_feedback` requires `VIEW DATABASE PERFORMANCE STATE` on the database . If your monitoring account does not have this permission, the query will fail. This is the new permissions model from Chapter 2. Grant the permission to the accounts that need it.

**The DOP Feedback specific check:**

DOP Feedback is on by default at compatibility level 170 in SQL Server 2025 . But "on" does not mean "generating feedback." The feedback only generates when a query runs with a parallel plan and the system determines that a different DOP would be better. If your workload is entirely serial (small queries, OLTP), you will see no DOP Feedback entries. That is not a failure. It is a workload characteristic.

**The CE Feedback caveat:**

CE Feedback at compatibility level 170 extends to expressions, not just columns. If your workload has queries like `WHERE YEAR(OrderDate) = @year`, the feedback can correct row estimate errors for that expression. But if your workload does not have these patterns, the feedback will not generate . Again, empty is not failure. Empty is "no applicable workload."

---

## 23.5 The Validation Checklist: What to Run and When

The validation should happen in two phases. Phase 1 is immediate: confirm that the features are enabled and configured correctly. Phase 2 is after the first week of production traffic: confirm that the features are actually engaging and delivering benefit.

**Phase 1: Configuration validation (day 1 after cutover)**

Check compatibility level. Check ADR and RCSI status. Check Optimized Locking status. Check update policy on Managed Instance. Verify that the permissions for reading feedback views are in place.

**Phase 2: Behavioral validation (day 7 after cutover)**

Check `sys.query_store_plan_feedback` for entries. Check `sys.dm_os_wait_stats` for XACT wait types. Check Query Store for multiple plans on optional-parameter queries. Review the top queries for plan regressions and confirm that forced plans (if any) are still in place.

| **Feature** | **Configuration Check** | **Behavioral Check** | **When** |
|:---|:---|:---|:---|
| Optimized Locking | `DATABASEPROPERTYEX(..., 'IsOptimizedLockingOn')` = 1 | XACT wait types in `sys.dm_os_wait_stats` | Day 1 / Day 7 |
| OPPO | Compatibility level 170 | Multiple plans for optional-param queries | Day 1 / Day 7 |
| DOP Feedback | `sys.query_store_plan_feedback` has entries with `feature_desc` = 3 | Parallel queries show DOP changes | Day 7 |
| CE Feedback | `sys.query_store_plan_feedback` has entries with `feature_desc` = 1 | Expression queries show row estimate corrections | Day 7 |
| Memory Grant Feedback | `sys.query_store_plan_feedback` has entries with `feature_desc` = 2 | Spills reduced or eliminated | Day 7 |
| LAQ | RCSI enabled | Blocking reduced on update-heavy tables | Day 7 |

---

## 23.6 The Human Review Gate: AI Suggestions Are Not Approvals

I need to add a warning that belongs in every chapter about automatic tuning features. **Query Store feedback and automatic tuning recommendations are suggestions, not approvals.**

The feedback features in SQL Server 2025 learn and persist corrections automatically. That is the value. But automatic does not mean infallible. The `VERIFICATION_REGRESSED` state exists because the system sometimes applies a correction that makes performance worse . The system rolls it back, but the fact that it happened means you need to review the feedback entries, not just assume they are correct.

**The review process:**

Review `sys.query_store_plan_feedback` weekly for the first month after cutover. Look for entries in `VERIFICATION_REGRESSED` or `ROLLEDBACK_BY_APRC` states. Investigate why the feedback failed. If the feedback is repeatedly failing for the same query, force a known-good plan and disable feedback for that query.

Do not disable the feedback features globally because one query regressed. The features are valuable for the majority of queries. Address the specific query, not the feature.

---

## 🧪 Lab 23A: Validate All SQL Server 2025 IQP Features on a Migrated Database

**Objective:** Run the complete validation suite against a migrated database and produce a report that documents which features are enabled and engaging.

**Prerequisites:**
- A migrated database on SQL Server 2025 or Azure SQL Managed Instance with SQL Server 2025 update policy.
- Compatibility level 170.
- `VIEW DATABASE PERFORMANCE STATE` permission on the database.

**Step 1: Run the configuration validation.**

```sql
SELECT 
    name AS database_name,
    compatibility_level,
    is_accelerated_database_recovery_on AS ADR_Enabled,
    is_read_committed_snapshot_on AS RCSI_Enabled,
    DATABASEPROPERTYEX(name, 'IsOptimizedLockingOn') AS OptimizedLockingStatus
FROM sys.databases
WHERE name = 'YourDatabase';
```

**Expected:** compatibility_level = 170, ADR_Enabled = 1, OptimizedLockingStatus = 1.

**Step 2: Check feedback entries.**

```sql
SELECT 
    qspf.feature_desc,
    qspf.state_desc,
    COUNT(*) AS entry_count
FROM sys.query_store_plan_feedback AS qspf
GROUP BY qspf.feature_desc, qspf.state_desc
ORDER BY qspf.feature_desc, qspf.state_desc;
```

**Expected:** At least some entries for CE Feedback (feature_desc = 1) or Memory Grant Feedback (feature_desc = 2) after a week of production traffic. DOP Feedback (feature_desc = 3) only if parallel queries are running.

**Step 3: Check for XACT waits.**

```sql
SELECT 
    wait_type,
    wait_time_ms / 1000.0 AS wait_seconds,
    waiting_tasks_count
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE 'LCK_M_S_XACT%'
ORDER BY wait_time_ms DESC;
```

**Expected:** Some XACT wait activity if Optimized Locking is engaging during concurrent updates. Zero is possible if the workload has no concurrency on the same rows.

**Step 4: Check for OPPO plan variants.**

```sql
SELECT 
    q.query_id,
    COUNT(DISTINCT p.plan_id) AS plan_count
FROM sys.query_store_query AS q
JOIN sys.query_store_plan AS p ON q.query_id = p.query_id
JOIN sys.query_store_query_text AS qt ON q.query_text_id = qt.query_text_id
WHERE qt.query_sql_text LIKE '%IS NULL%'
GROUP BY q.query_id
HAVING COUNT(DISTINCT p.plan_id) > 1;
```

**Expected:** At least one query with multiple plans if OPPO is engaging for optional-parameter patterns.

**Step 5: Document the findings.**

Create a validation report with: Feature name, Configuration status (enabled/disabled), Behavioral status (engaging/not engaging), Evidence (query results), Action required (none, investigate, enable).

**Expected output:** A completed validation report that can be shared with the application owner and the compliance team.

> **⚠️ WARNING:** Do not disable feedback features globally because of a single regression. Address the specific query. The `VERIFICATION_REGRESSED` state means the system caught the problem and rolled it back. That is the feature working as designed, not failing.

---

## Chapter Summary

Feature validation is not optional. The platform configuration and the database-level configuration are separate. You can migrate successfully and still not get the features you paid for.

Optimized Locking requires compatibility level 170, ADR, and ideally RCSI. Validate with `DATABASEPROPERTYEX` and check for XACT wait types during concurrent activity.

OPPO requires compatibility level 170. Validate by finding optional-parameter queries and checking for multiple plan variants in Query Store.

DOP Feedback and CE Feedback generate entries in `sys.query_store_plan_feedback`. An empty view is not failure. It means the workload has not triggered the feedback scenarios. Review the `state_desc` column for regressions.

The validation happens in two phases: configuration on day 1, behavior on day 7. Document both.

Automatic feedback is a suggestion, not an approval. Review the feedback entries weekly for the first month. Address specific query regressions, not the feature globally.

**Next chapter:** We will cover vector search and AI features post-migration—the native VECTOR data type, DiskANN indexes, and the migration strategy for moving existing embeddings into SQL Server 2025. This is the newest feature set and the one with the least operational experience in the field.

---

## References and Source Notes

- OPPO requires compatibility level 170 and SQL Server 2025 or Always-up-to-date update policy on Managed Instance: Microsoft Learn IQP documentation .
- `sys.query_store_plan_feedback` feature_desc values (1=CE, 2=Memory Grant, 3=DOP, 4=LAQ), state_desc values, and permission requirements: Microsoft Learn .
- Optimized Locking validation query (`DATABASEPROPERTYEX`), ADR requirement, RCSI for LAQ, and lock hint caveat: Microsoft Learn Optimized Locking .
- XACT wait types (`LCK_M_S_XACT_READ`, `LCK_M_S_XACT_MODIFY`) for Optimized Locking diagnostics: Microsoft Learn .
- DOP Feedback and CE Feedback default-on at level 170 in SQL Server 2025: SQL Authority .
- CE Feedback for expressions at compatibility level 170: MODB analysis .
- Managed Instance update policy feature gates including Optimized Locking and DOP Feedback: Microsoft Learn .

**Verification Needed:** The `IsOptimizedLockingOn` property and the `sys.query_store_plan_feedback` view are documented for SQL Server 2025 and Azure SQL. Verify behavior on your specific build and update policy. The XACT wait types may appear differently depending on the workload concurrency pattern.

---




# Chapter 24: Vector Search and AI Features Post-Migration — The Newest Capability and the Least Operational Experience

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,900 (body)

---

I want to start this chapter with a warning that I give every client who asks about vector search. It is a warning that comes from experience, not from the marketing slides.

The warning is this: **vector search is the feature that gets the most attention and the least production experience.** SQL Server 2025 introduced native vector capabilities. Azure SQL Database made DiskANN indexes and `VECTOR_SEARCH` generally available in September 2026 . The demos are impressive. The documentation is thorough. But the number of organizations actually running vector workloads in production on SQL Server is still small. The operational playbooks are still being written.

That does not mean you should ignore vector search. It means you should approach it with the same discipline you applied to the migration itself. Test thoroughly. Validate the performance. Understand the limitations. And do not let the AI hype distract you from the core migration drivers.

This chapter is about the vector features as they exist in late 2026. What they do. How to validate them after migration. And the operational realities that the demos do not show.

---

## 24.1 What SQL Server 2025 Actually Delivers for Vector Workloads

Let me separate the capability from the hype.

SQL Server 2025 includes a native `VECTOR` data type. You can store embeddings as a column in a table, just like any other data type. The `VECTOR_DISTANCE` function calculates the distance between two vectors using a specified metric (cosine, Euclidean, dot product). The `VECTOR_SEARCH` function performs approximate nearest neighbor (ANN) search using a DiskANN index .

**The critical distinction between exact and approximate search:**

`VECTOR_DISTANCE` with an `ORDER BY` clause performs exact k-NN search. It calculates the distance for every row in the table and returns the top N. This is accurate but slow for large datasets. It is a full table scan.

`VECTOR_SEARCH` with a DiskANN index performs approximate search. It uses the index to find the nearest neighbors without scanning every row. This is fast but approximate—it may not return the absolute closest matches, but it returns matches that are close enough for most use cases .

**The syntax that catches people:** For the latest vector index version, the approximate search must use `SELECT TOP (N) WITH APPROXIMATE`. The older syntax with `TOP_N` parameter in the `VECTOR_SEARCH` function is deprecated and will return an error on the latest index version . If you are following an older tutorial or a blog post from early 2026, the syntax may be wrong. Check the current documentation.

**The platform difference that matters:** On Azure SQL Database, vector indexes and `VECTOR_SEARCH` are generally available as of September 2026 . On Azure SQL Managed Instance, the feature availability depends on the update policy. The SQL Server 2025 update policy includes vector indexes and `VECTOR_SEARCH` in preview. The Always-up-to-date policy includes them as generally available . If you are on Managed Instance and you need GA vector search, you need the Always-up-to-date policy. But that policy removes your ability to restore to SQL Server 2025 or use the link feature for bidirectional failover. The tradeoff is real.

---

## 24.2 The Migration Strategy for Existing Embeddings

If you already have embeddings stored somewhere else—a dedicated vector database, a file-based store, or an application database—moving them to SQL Server 2025 is a data migration within your migration. It has its own considerations.

**Where are your embeddings today?** The answer determines the migration path. If they are in Pinecone, Weaviate, Qdrant, or another vector database, you need to export them and import them into SQL Server. If they are in a JSON column in your existing SQL Server database, you need to convert them to the native `VECTOR` type.

**The export format matters.** Most vector databases export embeddings as JSON arrays or binary blobs. SQL Server's `VECTOR` type expects a specific format. You will need to transform the data during the import. The `VECTOR` type can be constructed from a JSON array or a binary representation. Test the transformation on a small sample before you attempt the full dataset.

**The index rebuild is not automatic.** Creating the `VECTOR` column and inserting the data does not create the DiskANN index. You need to `CREATE VECTOR INDEX` explicitly. The index creation requires a minimum of 100 rows of data . It also requires the `PREVIEW_FEATURES` database-scoped configuration to be enabled on SQL Server 2025 (this requirement does not apply to Azure SQL Database or Fabric SQL) .

**The performance validation is essential.** The whole point of moving embeddings into SQL Server is to avoid maintaining a separate vector database and to combine vector search with relational filters. But that benefit only materializes if the performance is acceptable. Test your typical query patterns—vector search with WHERE clauses, joins to relational tables, pagination—against a representative dataset before you commit to the migration.

---

## 24.3 The Iterative Filtering Improvement (and Why It Matters)

One of the most important improvements in the latest vector index version is iterative filtering. I need to explain this because it changes how you write queries and what performance you can expect.

**The old behavior (post-filtering):** In earlier vector index versions, the search first found the top N nearest neighbors by vector distance, then applied the relational predicates. If the top N neighbors did not match the predicate, the result could be empty or contain fewer rows than expected . This was a significant problem for real-world queries where you want "similar items that are also in stock" or "similar documents that are also from this department."

**The new behavior (iterative filtering):** In the latest index version, the relational predicates are applied during the vector search. The engine continues searching until it finds enough qualifying rows or exhausts the search space . This means you get the expected number of results when qualifying data exists, without manually over-sampling or rewriting the query.

**Why this matters for your application:** If you are building a RAG (Retrieval-Augmented Generation) pipeline or a semantic search feature, the ability to combine vector similarity with relational filters is essential. The old post-filtering behavior made this unreliable. The new iterative filtering behavior makes it reliable. But it only works if you are on the latest vector index version.

**The migration action:** If you created vector indexes on an earlier version of SQL Server 2025 or Azure SQL, check the index version. If it is an earlier version, migrate to the latest version. The documentation provides guidance on migrating from earlier vector index versions . This is not optional if you rely on filtered vector search.

---

## 24.4 The AI_GENERATE_EMBEDDINGS Function: What It Actually Requires

The `AI_GENERATE_EMBEDDINGS` function is the T-SQL interface for generating embeddings from text. It calls an external AI model to convert text into a vector. This is convenient for demos. It has operational requirements for production.

**You need an external model endpoint.** The function does not generate embeddings locally. It calls an external inference endpoint. In Azure SQL, this is typically Azure OpenAI. On SQL Server 2025, you can define an external model using `CREATE EXTERNAL MODEL` . The model must be accessible from the SQL Server instance.

**The network and security requirements are real.** The SQL Server instance must be able to reach the model endpoint. This means network connectivity, authentication credentials, and firewall rules. If your SQL Server is in a restricted network segment (which it should be), you need to plan for this connectivity.

**The cost model is per-call.** Every call to `AI_GENERATE_EMBEDDINGS` incurs a cost from the model provider. If you are generating embeddings for a large dataset, the cost can be significant. Calculate the cost before you run a bulk embedding generation. For a one-time migration of existing embeddings, you are importing, not generating, so this cost does not apply. For ongoing operations where you generate embeddings for new content, it does.

**The model version matters.** Embeddings generated by different models are not compatible. If you change the model, you need to regenerate all embeddings. This is the same problem you have with any embedding store. The difference is that in SQL Server, the embeddings are in the same database as your relational data, so the regeneration is a bulk update rather than an export/import cycle.

---

## 24.5 The Operational Validation: What to Check After Migration

If you migrated vector workloads to SQL Server 2025 or Azure SQL, you need to validate that the features are working as expected. The validation is not just "does the query return results." It is "does the query return the right results, with acceptable performance, using the expected execution plan."

**Validation 1: Index existence and version.**

```sql
SELECT 
    name AS index_name,
    type_desc,
    -- Check the index version
    CAST(JSON_VALUE(CAST(properties AS nvarchar(max)), '$.Version') AS int) AS index_version
FROM sys.indexes
WHERE type_desc LIKE '%VECTOR%';
```

If the index version is not the latest, migrate it.

**Validation 2: Query plan uses the vector index.**

Run a representative `VECTOR_SEARCH` query with `SET STATISTICS IO ON` and `SET STATISTICS TIME ON`. Check the execution plan. The plan should show a vector index seek, not a full table scan. If it shows a scan, the index is not being used.

**Validation 3: Iterative filtering works.**

Run a query with a relational predicate that filters out most of the nearest neighbors. Verify that the query returns the expected number of rows when qualifying data exists. If it returns fewer rows or zero rows, the iterative filtering is not working. Check the index version.

**Validation 4: Performance is acceptable.**

Measure the latency of typical vector search queries. Compare to the baseline from your previous vector store (if you had one). The acceptable latency depends on your application. For a real-time recommendation system, it might be milliseconds. For a batch RAG pipeline, it might be seconds. Define the threshold before you migrate and validate against it after.

| **Validation Check** | **Query/Method** | **Expected Result** | **Action if Fail** |
|:---|:---|:---|:---|
| Index exists | `sys.indexes` where type is vector | Index present | Create index |
| Index version | `sys.indexes` properties | Latest version | Migrate index version |
| Index used | Execution plan for `VECTOR_SEARCH` | Index seek | Check query syntax (`WITH APPROXIMATE`) |
| Iterative filtering | Filtered `VECTOR_SEARCH` query | Expected row count | Migrate index version |
| Performance | `SET STATISTICS TIME` | Within threshold | Tune query or index |

---

## 24.6 When to Use SQL Server Vectors (and When Not To)

I want to close this chapter with an honest assessment. Vector search in SQL Server is a real capability. It is not the right choice for every vector workload.

**SQL Server vectors are the right choice when:**

You already have relational data and you want to combine vector search with relational filters without maintaining a separate database. You want to reduce infrastructure sprawl. You have a moderate-scale vector workload (millions of embeddings, not billions). You are comfortable with the operational model of SQL Server and do not want to learn a new vector database platform.

**SQL Server vectors are not the right choice when:**

You have a massive-scale vector workload that requires specialized vector database features (sharding, replication, advanced index types). You need sub-millisecond latency at very high query throughput. You are already invested in a dedicated vector database and the integration cost of moving to SQL Server outweighs the consolidation benefit.

**The honest assessment from the field:** Most enterprises migrating in 2027 do not have a production vector workload yet. They have experiments. They have proof-of-concepts. They have a few applications that are "exploring AI." The vector features in SQL Server 2025 are a future capability, not a migration driver. Enable them if you have a use case. Validate them if you plan to use them. But do not let them distract from the core migration work.

---

## 🧪 Lab 24A: Validate Vector Search on a Migrated Database

**Objective:** Create a vector index, run a filtered vector search query, and validate that iterative filtering works and the index is used.

**Prerequisites:**
- SQL Server 2025 or Azure SQL Database with vector support.
- A table with a `VECTOR` column containing at least 100 rows.
- `PREVIEW_FEATURES` enabled (SQL Server 2025 only).

**Step 1: Create the vector index.**

```sql
-- SQL Server 2025 only: Enable preview features
ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;
GO

-- Create the vector index (requires at least 100 rows)
CREATE VECTOR INDEX idx_embedding ON dbo.Articles(embedding);
```

**Step 2: Run a basic vector search.**

```sql
DECLARE @qv VECTOR(5) = '[0.1, 0.2, 0.3, 0.4, 0.5]';

SELECT TOP (10) WITH APPROXIMATE
    t.id,
    t.title,
    r.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Articles AS t,
    COLUMN = embedding,
    SIMILAR_TO = @qv,
    METRIC = 'cosine'
) AS r
ORDER BY r.distance;
```

**Step 3: Run a filtered vector search.**

Add a WHERE clause that filters the results. Verify that the query returns the expected number of rows when qualifying data exists.

```sql
SELECT TOP (10) WITH APPROXIMATE
    t.id,
    t.title,
    t.category,
    r.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.Articles AS t,
    COLUMN = embedding,
    SIMILAR_TO = @qv,
    METRIC = 'cosine'
) AS r
WHERE t.category = 'Technology'
ORDER BY r.distance;
```

**Step 4: Check the execution plan.**

Enable the actual execution plan and rerun the query. Verify that the plan shows a vector index seek, not a table scan.

**Step 5: Document the results.**

Record the query latency, the number of rows returned, and whether the index was used. Compare to the baseline from your previous vector store if applicable.

**Expected output:** A validated vector search implementation with confirmed index usage, correct filtered results, and documented performance.

> **⚠️ WARNING:** The `WITH APPROXIMATE` syntax is required for the latest vector index version. Using the older `TOP_N` parameter syntax will return an error. Check the index version before writing queries.

---

## Chapter Summary

Vector search is the newest SQL Server 2025 capability and the one with the least production operational experience. Approach it with discipline.

SQL Server 2025 provides a native `VECTOR` data type, `VECTOR_DISTANCE` for exact search, and `VECTOR_SEARCH` with DiskANN indexes for approximate search. The syntax has evolved. The latest index version requires `SELECT TOP (N) WITH APPROXIMATE`.

Iterative filtering is a significant improvement. The latest index version applies relational predicates during the vector search, not after. This makes filtered vector search reliable.

`AI_GENERATE_EMBEDDINGS` requires an external model endpoint. It is convenient for demos but has real network, security, and cost implications for production.

Validation after migration is essential. Check the index version, the execution plan, the iterative filtering behavior, and the performance.

SQL Server vectors are the right choice for moderate-scale workloads that benefit from combining vector search with relational data. They are not the right choice for every vector workload. Do not let the AI hype distract from the core migration drivers.

**Next chapter:** We will cover high availability and disaster recovery in Azure—the built-in HA of Azure SQL Database and Managed Instance, the Always On Availability Groups on Azure VMs, and the backup and restore strategies that protect your data after migration.

---

## References and Source Notes

- Azure SQL Database GA announcement for vector indexes and `VECTOR_SEARCH` (September 2026), including iterative filtering, `SELECT TOP (N) WITH APPROXIMATE` syntax, and `FORCE_ANN_ONLY` hint: Microsoft Learn, Azure SQL Database what's new .
- SQL Server 2025 AI capabilities including `VECTOR` data type, `VECTOR_DISTANCE`, DiskANN indexes, and `VECTOR_SEARCH`: Microsoft Learn training summary .
- `VECTOR_SEARCH` syntax for latest vs. earlier index versions, iterative filtering behavior, `TOP (N) WITH APPROXIMATE` requirement, and minimum 100 rows for index creation: Microsoft Learn, VECTOR_SEARCH T-SQL reference .
- Managed Instance update policy feature gates: SQL Server 2025 policy includes vector indexes and `VECTOR_SEARCH` in preview; Always-up-to-date policy includes them as GA: Microsoft Learn, Update Policy .
- `AI_GENERATE_EMBEDDINGS`, `CREATE EXTERNAL MODEL`, and related AI functions: Microsoft Learn, What's new in SQL Server 2025 .
- SQL Server 2025 DOP Feedback and Query Store for readable secondaries default-on: Microsoft Learn, What's new in SQL Server 2025 .

**Verification Needed:** The exact behavior of vector index migration between versions should be validated against your specific build. The performance characteristics of DiskANN indexes on your hardware and workload should be tested before production deployment. The cost of `AI_GENERATE_EMBEDDINGS` depends on your model provider and usage volume; calculate before bulk operations.

---


# Chapter 25: High Availability and Disaster Recovery in Azure — Designing for the Failure You Hope Never Comes

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,900 (body)

---

I want to tell you about a conversation I had with a DBA after a regional Azure outage in 2025. His company had migrated to Azure SQL Managed Instance six months earlier. The migration was successful. The performance was good. The cost was within budget. But when the region went down for four hours, their application was offline for six hours. The extra two hours were not Azure's fault. They were his.

He had configured the Managed Instance with zone redundancy, which protected against a datacenter failure. But he had not configured a failover group to a secondary region. When the entire region became unavailable, there was no secondary region to fail over to. The database was safe—the backups were geo-replicated—but the application could not reach it.

That is the gap between high availability and disaster recovery. HA protects against local failures: a disk, a node, a datacenter. DR protects against regional failures: a hurricane, a widespread power event, a configuration error that takes down an entire region. Most organizations configure HA and assume they are protected. They are not.

This chapter is about both. The built-in HA that Azure provides, the DR options that you must configure yourself, and the RPO/RTO tradeoffs that determine which option is right for your workload.

---

## 25.1 The Azure SQL HA/DR Landscape: What You Get and What You Build

Azure SQL Managed Instance and Azure SQL Database are PaaS platforms. Microsoft manages the hardware, the patching, and the local high availability. You do not configure an Always On Availability Group. You do not build a Windows Server Failover Cluster. The platform does it for you.

**The built-in HA:** When you deploy a Managed Instance or Azure SQL Database, Microsoft provisions multiple replicas behind the scenes. For Business Critical tier, there are three additional replicas. For General Purpose, the architecture is different but still provides local redundancy. If a node fails, the platform fails over automatically. The RTO for zone-redundant deployments is typically under 30 seconds, with an RPO of 0 .

**The zone redundancy option:** By default, the replicas may be in the same datacenter. If you enable zone redundancy, the replicas are distributed across availability zones—physically separate datacenters with independent power, cooling, and networking. This protects against a datacenter-level failure. The RTO for zone-redundant Managed Instance is typically under 30 seconds, RPO 0 .

**What you must configure for DR:** Cross-region disaster recovery is not automatic. You must configure it. The two primary options are **failover groups** and **geo-restore**. Failover groups provide continuous replication to a secondary region and an endpoint that allows the application to reconnect without changing the connection string. Geo-restore restores a backup from geo-replicated storage to a new database in any region. The RTO for failover groups is typically under 60 seconds for Managed Instance, with an RPO that depends on replication lag. Geo-restore has an RTO of up to 12 hours and an RPO of up to 1 hour .

| **Option** | **Protects Against** | **RTO** | **RPO** | **Configuration** |
|:---|:---|:---|:---|:---|
| Built-in HA (same zone) | Node/disk failure | Seconds | 0 | Automatic |
| Zone redundancy | Datacenter failure | < 30 seconds | 0 | Enable at deployment |
| Failover group | Regional failure | < 60 seconds | Seconds to minutes | Configure secondary region |
| Geo-restore | Regional failure | Up to 12 hours | Up to 1 hour | Automatic backups |

---

## 25.2 Failover Groups: The DR Option That Does Not Require Connection String Changes

Failover groups are the recommended DR solution for Azure SQL Database and Managed Instance. They are built on the same technology as Always On Availability Groups, but they are managed by the platform .

**How they work:** You create a failover group and designate a primary instance and a secondary instance in a different region. The platform replicates databases continuously from primary to secondary. The group provides two listener endpoints: one for read-write traffic and one for read-only traffic. The application connects to the listener endpoint, not the instance directly. When a failover occurs, the platform updates the DNS record. The application reconnects to the same endpoint and reaches the new primary. No connection string change is required .

**The failover policies:** You can configure the failover group to fail over automatically or manually. The automatic policy triggers a failover when the platform detects that the primary is unavailable. The manual policy requires a human to trigger the failover. For most production workloads, automatic failover is appropriate. But there is a tradeoff: automatic failover may trigger during a transient network issue, causing an unnecessary failover. The grace period parameter controls how long the platform waits before triggering the failover. The default is one hour. If you have a tight RPO and cannot tolerate data loss, increase the grace period. This gives the secondary more time to synchronize with the primary .

**The Managed Instance limitation:** Managed Instance supports only one failover group. Azure SQL Database supports multiple. If you have multiple Managed Instances that need DR, each instance can have its own failover group, but an instance cannot belong to more than one group .

**The SQL Server 2025 link feature for hybrid DR:** If you have on-premises SQL Server 2025 and want to use Managed Instance as a DR target, the link feature provides bidirectional replication. You can fail over to Managed Instance during a disaster and fail back to SQL Server after the disaster is mitigated. SQL Server 2025 enhances this with improved monitoring dashboards and health checks .

---

## 25.3 The Azure VM DR Story: Always On Availability Groups and Site Recovery

If you are running SQL Server on Azure VMs, the DR story is different. You are not on a PaaS platform. You build the HA and DR yourself, or you use the SQL Server features you already know.

**Always On Availability Groups on Azure VMs:** This is the standard HA/DR solution for SQL Server on IaaS. You build a Windows Server Failover Cluster, configure the AG, and place replicas in different availability zones or regions. The RTO depends on the failover mode: synchronous commit has zero data loss but requires low-latency networking between replicas. Asynchronous commit has some data loss but can span regions with higher latency.

**The Azure Load Balancer requirement:** When you use an AG listener on Azure VMs, you need an Azure Load Balancer to route traffic to the primary replica. The load balancer health probe checks a port on the cluster. If the probe fails, the load balancer stops sending traffic to that node. The default probe port is 59999. You must configure the cluster to respond to the probe and exclude the port from the dynamic port range to avoid conflicts .

**Azure Site Recovery:** If you do not have an AG and need DR, Site Recovery replicates the entire VM to a secondary region. It is application-agnostic, meaning it does not know or care that SQL Server is running. The RTO is typically less than 15 minutes, and the RPO is one hour for application consistency or five minutes for crash consistency . The caveat is that Site Recovery does not validate database consistency. A VM that is replicated while SQL Server is running may have uncommitted transactions. For a consistent recovery, you must stop SQL Server or use a database-level DR solution.

**The SQL Server 2025 backup enhancement:** SQL Server 2025 introduces enhanced backup capabilities for availability groups. You can now perform full and differential backups on secondary replicas, not just copy-only and transaction log backups. This is enabled through trace flags (TF 3261 for differential, TF 3262 for full). The benefit is that you can offload backup workloads from the primary replica, reducing I/O pressure on the production system while maintaining backup consistency across the hybrid environment .

---

## 25.4 The Query Store Enhancement for Readable Secondaries

If you are using Always On Availability Groups and you have readable secondaries, SQL Server 2025 includes a feature that changes how you monitor performance on those secondaries.

**The problem:** Before this feature, Query Store only captured performance data on the primary replica. If you were running read-only workloads on a secondary, you had no visibility into their performance. You could see that the secondary was busy, but you could not see which queries were consuming resources.

**The solution:** Query Store for readable secondary replicas captures execution statistics on the secondary and sends them to the primary for aggregation. The data is persisted at the role level, so you can distinguish between queries running on the primary and queries running on the secondary .

**The validation query:**

```sql
SELECT desired_state_desc, actual_state_desc, readonly_reason
FROM sys.database_query_store_options;
```

On a secondary replica with the feature enabled, the result should show `READ_CAPTURE_SECONDARY` with a `readonly_reason` of 8 .

**The implication for DR testing:** When you test your DR failover, you can now monitor the performance of the application against the secondary before the failover. This gives you confidence that the secondary can handle the workload if the primary fails. It also gives you data to tune the secondary if it is under-provisioned.

---

## 25.5 The DR Testing Protocol: What to Test and When

I have a rule for DR: **if you have not tested it, you do not have it.** A failover group that has never been failed over is a configuration, not a capability.

**The annual DR drill:** At least once a year, perform a planned failover to the secondary region. Measure the actual RTO. Verify that the application reconnects. Verify that the data is intact. Verify that the monitoring and alerting work in the new region.

**The tabletop exercise:** Every quarter, walk through the failover procedure with the team. Who triggers the failover? Who notifies the business? Who verifies the application? Who decides to fail back? The tabletop does not test the technology, but it tests the human process. Most DR failures are human, not technical.

**The SQL Server 2025 link failover test:** If you are using the link feature for hybrid DR, test the failover and failback. SQL Server 2025 improves the monitoring for this scenario, so you can see the replication health before, during, and after the failover . Use the new dashboards to validate that the failover completed cleanly.

**The validation checklist after failover:**

Confirm that the application is connecting to the new primary. Check the data integrity (row counts, checksums). Verify that SQL Agent jobs are running on the new primary (they do not migrate with the failover group). Verify that linked servers and other instance-level objects are configured. Verify that the monitoring is collecting data from the new primary.

---

## 🧪 Lab 25A: Configure a Failover Group for Azure SQL Managed Instance

**Objective:** Create a failover group between a primary Managed Instance and a secondary Managed Instance in a different region, and test the failover.

**Prerequisites:**
- Two Managed Instances in different Azure regions.
- Network connectivity between the regions (for replication).
- Appropriate permissions to create failover groups.

**Step 1: Create the failover group.**

In the Azure portal, navigate to the primary Managed Instance. Select **Failover groups** from the left menu. Select **Add group**. Provide a name for the group (must be unique in the `*.database.windows.net` domain). Select the secondary instance. Configure the failover policy: automatic or manual. Configure the grace period.

**Step 2: Add databases to the group.**

Select the databases from the primary instance that should be replicated to the secondary. The platform will seed the databases to the secondary. Depending on the database size, this may take some time .

**Step 3: Verify replication.**

Check the replication status in the failover group dashboard. The status should show that the databases are synchronized or synchronizing.

**Step 4: Test the failover (planned).**

For a planned failover, use the Azure portal or PowerShell to trigger the failover. The failover should complete within the expected RTO.

```powershell
# Example PowerShell for failover (syntax may vary by module version)
Invoke-AzSqlInstanceFailoverGroupFailover -ResourceGroupName "YourRG" -InstanceName "PrimaryMI" -FailoverGroupName "YourFOG"
```

**Step 5: Verify the application.**

After the failover, verify that the application connects to the listener endpoint and reaches the new primary. Run the smoke test.

**Step 6: Fail back.**

After validating the failover, fail back to the original primary. Verify that the application reconnects.

**Expected output:** A working failover group with tested failover and failback procedures.

> **⚠️ WARNING:** A failover group failover is a production event. Even a planned failover causes a brief outage. Schedule the test during a maintenance window and notify stakeholders. Do not test failover during peak business hours.

---

## Chapter Summary

High availability and disaster recovery are different. HA protects against local failures. DR protects against regional failures. Azure provides HA automatically. You must configure DR.

Zone redundancy protects against datacenter failures with an RTO under 30 seconds and RPO 0. Failover groups protect against regional failures with an RTO under 60 seconds and an RPO that depends on replication lag. Geo-restore is the last resort with a 12-hour RTO.

Failover groups are the recommended DR option for PaaS because they provide a stable listener endpoint. The application does not need to change connection strings after failover.

For SQL Server on Azure VMs, Always On Availability Groups provide HA and DR. The Azure Load Balancer and probe port configuration are required. Site Recovery is an alternative for VMs without AGs, but it does not validate database consistency.

Query Store for readable secondaries captures performance data from secondary replicas, giving you visibility into the DR target before failover.

Test DR at least annually. A failover group that has never been failed over is a configuration, not a capability.

**Next chapter:** We will cover automation, DevOps, and infrastructure as code—the discipline that makes your Azure SQL environment reproducible, version-controlled, and auditable. This is where the DBA becomes an engineer.

---

## References and Source Notes

- Azure SQL Managed Instance business continuity overview, zone redundancy RTO/RPO (<30 seconds, 0), failover group RTO/RPO (<60 seconds, variable), and geo-restore RTO/RPO (12 hours, 1 hour): Microsoft Learn .
- Failover group behavior, listener endpoints, automatic vs. manual policy, grace period, and Managed Instance single failover group limitation: Microsoft Learn training .
- SQL Server 2025 link feature enhancements for hybrid DR including improved monitoring and bidirectional failover: Microsoft Learn .
- SQL Server 2025 backup enhancement for AG secondary replicas (full/differential via trace flags 3261/3262): Microsoft Learn .
- Query Store for readable secondary replicas, validation query, and `READ_CAPTURE_SECONDARY` state: Microsoft Learn .
- Azure VM Always On AG load balancer probe port configuration and port exclusion: GitHub MicrosoftDocs .
- Azure Site Recovery RTO (<15 minutes) and RPO (1 hour app-consistent, 5 minutes crash-consistent): Azure.cn .

**Verification Needed:** The specific RTO/RPO values for failover groups depend on the replication lag and the failover policy configuration. Validate in your environment. The SQL Server 2025 link feature failover/failback capabilities should be verified against the current Azure SQL Managed Instance documentation for your update policy. Site Recovery RPO depends on the replication frequency you configure.

---

# Chapter 26: Automation, DevOps, and Infrastructure as Code — From DBA to Platform Engineer


---

I want to tell you about a client who rebuilt their entire production environment by hand. Every managed instance, every database, every firewall rule. They clicked through the Azure portal for six weeks. When they were done, they had a working environment and no way to reproduce it.

Six months later, a developer accidentally deleted a resource group. The production database was gone. The backups were in a storage account that was also in the resource group. The recovery took four days. The root cause was not the deletion. It was the fact that nobody could rebuild the environment because the configuration existed only in the portal and in the memory of the DBA who clicked the buttons.

That is the problem that infrastructure as code solves. Not just for disaster recovery, but for consistency, auditability, and the ability to test changes before they reach production. This chapter is about the automation and DevOps practices that turn your migration from a manual project into a repeatable engineering discipline.

---

## 26.1 Why Infrastructure as Code Matters for Migration

I want to be clear about the value proposition. Infrastructure as code is not about being "cloud-native" or "modern." It is about three practical benefits that directly affect your migration.

**Reproducibility.** You can rebuild your entire environment from a code repository. If a resource is deleted, you redeploy it. If you need a staging environment that mirrors production, you deploy the same template with different parameters. If you need to test a configuration change, you deploy it to a temporary environment, validate it, then deploy to production with confidence.

**Consistency.** Every environment is configured the same way. The development instance has the same firewall rules, the same backup configuration, the same alerting rules as production. Drift is eliminated because the code is the source of truth, and the deployment process enforces it.

**Auditability.** Every change to the infrastructure is a pull request. Every deployment is a pipeline run. The history is in Git. The compliance team can see who changed what and when. This is not just a DevOps nicety. It is an audit requirement for regulated industries.

The Microsoft SQL team has been investing heavily in this area. The recent updates include SqlPackage 170.5 and SQL Projects SDK 2.3 (GA), which add deployment versioning, pre-plan scripts, and a force-Azure-compatibility export option . The Database Hub in Microsoft Fabric now supports code-based database changes through SQL project import and export APIs . The tooling is maturing. The migration is the time to adopt it.

---

## 26.2 The Toolchain: ARM, Bicep, Terraform, and SqlPackage

There is no single "right" tool for infrastructure as code. There are tradeoffs. Let me give you the practical guidance I use with clients.

**ARM templates** are the native Azure infrastructure-as-code format. They are JSON-based, verbose, and difficult to read and maintain. I do not recommend starting a new project with ARM templates. Use Bicep instead.

**Bicep** is the domain-specific language that compiles to ARM templates. It is more readable, more concise, and has better tooling support. If you are deploying Azure resources—managed instances, SQL databases, networking, firewall rules—Bicep is the right choice. It is Microsoft's recommended path for new infrastructure-as-code projects.

**Terraform** is the multi-cloud infrastructure-as-code tool. If your organization already uses Terraform for other cloud resources, use it for Azure SQL as well. The benefit is consistency across clouds. The tradeoff is that Terraform's Azure SQL provider may lag behind the latest Azure features. Check the provider documentation for the features you need before committing.

**SqlPackage** is the tool for database schema deployment. It is not infrastructure as code in the same sense as Bicep or Terraform. It is the tool that takes a DACPAC (a compiled database schema) and applies it to a target database. The recent 170.5 release adds deployment versioning and pre-plan scripts, which improve the safety and traceability of schema changes .

**The practical architecture:** Use Bicep (or Terraform) to deploy the infrastructure—the managed instance, the database, the firewall rules, the private endpoints. Use SqlPackage to deploy the schema—the tables, the stored procedures, the indexes. Use a CI/CD pipeline to orchestrate both. The infrastructure deployment runs first, then the schema deployment.

---

## 26.3 The CI/CD Pipeline: From Commit to Production

The pipeline is the mechanism that enforces the discipline. Without a pipeline, infrastructure as code is just code that nobody deploys consistently.

**The pipeline stages:**

**Stage 1: Build.** The pipeline compiles the Bicep files to ARM templates. It compiles the SQL project to a DACPAC. It runs static analysis—linting for Bicep, schema validation for SQL. If anything fails, the pipeline stops.

**Stage 2: Validate.** The pipeline deploys the infrastructure and schema to a temporary environment. It runs the smoke test against that environment. It compares the deployed schema to the expected schema. If anything fails, the pipeline stops. Nothing reaches production without passing validation.

**Stage 3: Deploy to Staging.** The pipeline deploys to the staging environment, which mirrors production. The application team runs their integration tests. The DBA runs the performance validation. If anything fails, the pipeline stops.

**Stage 4: Deploy to Production.** The pipeline deploys to production with an approval gate. The approval is a human decision, not an automated one. The person approving sees the validation results, the staging results, and the change summary. They click approve. The deployment runs.

**The schema deployment safety:** Schema changes are the most dangerous part of database CI/CD. A column drop or a data type change can break the application. SqlPackage provides a `Script` action that generates the deployment script without executing it. You can review the script before you run it. For production deployments, always generate the script first, review it, then execute it. The pre-plan scripts in SqlPackage 170.5 allow you to run custom logic before the deployment, which is useful for data migrations that must happen before the schema change .

---

## 26.4 The Azure SQL Database Container: Local Development and CI/CD

One of the most useful additions to the SQL toolchain in 2026 is the Azure SQL Database local development container. It is in public preview, and it changes how developers and DBAs test database changes.

**What it is:** A Docker container that runs the Azure SQL Database engine locally. It supports x64 and ARM64 natively, including Apple Silicon. It does not require an Azure subscription. It is designed to let developers build and test against the same engine behavior they will see in production .

**Why it matters for CI/CD:** Before this container, testing schema changes in a CI/CD pipeline required a live Azure SQL Database. That meant either a shared development database (which was always in an inconsistent state) or a per-pipeline database (which was expensive and slow to provision). The container eliminates both problems. The pipeline spins up a container, deploys the schema, runs the tests, and tears it down. The test environment is disposable, reproducible, and isolated.

**The SQL Server 2025 parallel:** SQL Server 2025 introduced the `PREVIEW_FEATURES` database-scoped configuration, which allows you to try preview features safely before they reach general availability. The Azure SQL Database container is the local equivalent. You can test the behavior of Azure SQL Database features without deploying to Azure.

**The limitation:** The container is not a production environment. It does not have the same resource limits, the same storage architecture, or the same high availability configuration as the cloud service. It is for development and testing, not for performance benchmarking or production validation. Use it for schema validation and application compatibility testing. Do not use it to validate production performance.

---

## 26.5 Policy as Code: Enforcing Governance Through Automation

Infrastructure as code is not just about deploying resources. It is about enforcing the rules that keep your environment compliant.

**Azure Policy as code:** You can define Azure Policy definitions and assignments in code, deploy them through the pipeline, and track changes in Git. This means the policy that requires TDE on all SQL databases is version-controlled. The policy that enforces a specific backup retention period is auditable. The policy that restricts which regions can host databases is deployed consistently across subscriptions.

**The built-in policies for Azure SQL:** Microsoft provides built-in policy definitions for common SQL governance scenarios. These include policies for enabling Defender for SQL, enforcing TDE, requiring auditing, and configuring the SQL Server 2025 update policy on Managed Instance. You can assign these policies through code, with parameters that specify the desired configuration.

**The compliance evidence:** When the auditor asks how you ensure that every database has TDE enabled, the answer is not "we have a process." The answer is "we have a policy assignment in code, deployed through a pipeline, with a compliance report that shows 100% enforcement." The policy is the control. The pipeline is the enforcement mechanism. The compliance report is the evidence.

---

## 26.6 The Migration-Specific Automation: Assessment and Deployment

The migration itself can be automated. Not the entire migration—the decisions still require human judgment—but the repetitive parts can be scripted.

**Automated assessment:** The assessment queries from Chapter 5 can be wrapped in a PowerShell script that runs against every instance in the estate and produces a consolidated report. The script can be scheduled to run weekly during the migration, so you always have current data.

**Automated provisioning:** The target environments—managed instances, databases, firewall rules—can be deployed from Bicep templates. When you need a new environment for testing, you deploy it from code. When you need to rebuild an environment after a failure, you deploy it from code. The provisioning time drops from days to minutes.

**Automated migration execution:** The DMS or LRS migration can be orchestrated through PowerShell or Azure CLI. For large estates, the automation is essential. The manual portal experience does not scale. The migration scripts can be version-controlled, tested in a staging environment, and executed consistently across databases.

**The SQL Server 2025 migration tooling:** The Microsoft SQL team has been investing in migration automation. The Modernize CLI (App+DB) delivers an end-to-end assessment that evaluates an application and its database dependencies as a single workload . The Azure Arc migration path now includes agentic assessment and migration optimization through Database Hub . These tools reduce the manual effort, but they do not eliminate the need for judgment. You still need to review the assessment, make the decisions, and validate the outcome.

---

## 🧪 Lab 26A: Deploy an Azure SQL Database Using Bicep and GitHub Actions

**Objective:** Create a Bicep template for an Azure SQL Database and a GitHub Actions pipeline that deploys it.

**Prerequisites:**
- An Azure subscription.
- A GitHub repository.
- Azure credentials configured as a GitHub secret (service principal with Contributor access).

**Step 1: Create the Bicep template.**

Create a file named `sqldb.bicep` with the following content (simplified for the lab):

```bicep
param location string = resourceGroup().location
param serverName string
param databaseName string
param adminLogin string
param adminPassword string

resource sqlServer 'Microsoft.Sql/servers@2023-08-01-preview' = {
  name: serverName
  location: location
  properties: {
    administratorLogin: adminLogin
    administratorLoginPassword: adminPassword
    version: '12.0'
  }
}

resource sqlDatabase 'Microsoft.Sql/servers/databases@2023-08-01-preview' = {
  parent: sqlServer
  name: databaseName
  location: location
  sku: {
    name: 'GP_Gen5_2'
    tier: 'GeneralPurpose'
  }
}
```

**Step 2: Create the GitHub Actions workflow.**

Create a file named `.github/workflows/deploy-sqldb.yml`:

```yaml
name: Deploy Azure SQL Database

on:
  push:
    branches: [ main ]
    paths:
      - 'sqldb.bicep'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      - name: Deploy Bicep
        uses: azure/arm-deploy@v2
        with:
          resourceGroupName: 'YourResourceGroup'
          template: ./sqldb.bicep
          parameters: >
            serverName=sqlserver-${{ github.run_id }}
            databaseName=sqldb-${{ github.run_id }}
            adminLogin=sqladmin
            adminPassword=${{ secrets.SQL_ADMIN_PASSWORD }}
```

**Step 3: Configure the secrets.**

In the GitHub repository settings, add:
- `AZURE_CREDENTIALS`: The service principal credentials in JSON format.
- `SQL_ADMIN_PASSWORD`: The SQL administrator password.

**Step 4: Commit and push.**

Commit both files and push to the `main` branch. The pipeline runs automatically.

**Step 5: Verify the deployment.**

In the Azure portal, verify that the SQL server and database were created. Check the GitHub Actions run log for success.

**Expected output:** A working GitHub Actions pipeline that deploys an Azure SQL Database from a Bicep template.

> **⚠️ WARNING:** Do not store secrets in the Bicep template or the workflow file. Use GitHub secrets. Rotate the SQL admin password regularly. The service principal should have the minimum permissions required for deployment, not Contributor on the entire subscription.

---

## Chapter Summary

Infrastructure as code is not optional for a migration. It is the discipline that makes your environment reproducible, consistent, and auditable.

Bicep is the recommended tool for Azure infrastructure. Terraform is the alternative if your organization already uses it. SqlPackage is the tool for schema deployment. The CI/CD pipeline orchestrates both.

The pipeline stages are Build, Validate, Deploy to Staging, and Deploy to Production. Schema changes are the most dangerous part. Always generate the deployment script, review it, then execute it.

The Azure SQL Database local container is a new tool for local development and CI/CD. It runs the Azure SQL Database engine locally, without an Azure subscription. Use it for schema validation and application testing, not for production performance benchmarking.

Policy as code enforces governance. Define policies in code, deploy them through the pipeline, and use the compliance reports as audit evidence.

The migration itself can be automated. Assessment, provisioning, and migration execution can be scripted. The decisions still require human judgment.

**Next chapter:** We will move into Part VII and cover the industry case studies—financial services, healthcare, and e-commerce. These are the real-world scenarios that show how the principles in this book apply to the most demanding verticals.

---

## References and Source Notes

- SqlPackage 170.5 and SQL Projects SDK 2.3 GA with deployment versioning, pre-plan scripts, and force-Azure-compatibility export: Microsoft Developer Blogs, Ignite 2026 roundup .
- Azure SQL Database local development container public preview, ARM64 support, and local testing without Azure subscription: Microsoft Developer Blogs .
- SQL project database-definition import and export APIs, CI/CD pre- and post-deployment scripts, and maximum vCore limits: Microsoft Developer Blogs, PASS Summit West roundup .
- Modernize CLI (App+DB) end-to-end assessment and Azure Arc agentic assessment/migration optimization: Microsoft Developer Blogs, Ignite 2026 roundup .
- Database Hub agentic assessment and Copilot integration: Microsoft Developer Blogs .

**Verification Needed:** The Azure SQL Database container preview status and feature set should be verified against current Microsoft documentation before relying on it for CI/CD. The SqlPackage and SQL Projects SDK versions should be confirmed for your toolchain. The GitHub Actions workflow in the lab is simplified; production pipelines should include proper validation, approval gates, and rollback procedures.

---

# Chapter 27: Case Study — Financial Services Migration (The Double-Entry Ledger That Could Not Fail)

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  


I want to start this chapter with a confession. Financial services migrations are the ones that keep me up at night. Not because the technology is harder. Because the consequences of failure are different. A retail website that goes down for an hour loses revenue. A payment system that goes down for an hour loses trust. And in financial services, trust is the entire business.

This case study is a composite. It is based on patterns I have seen across multiple financial services migrations, not a single client engagement. I have changed the names, the numbers, and the specific details. But the architecture, the challenges, and the lessons are real. I have labeled the illustrative elements so you can distinguish them from the principles.

The client in this case is a mid-sized financial services organization with a core payment processing platform and a double-entry ledger system. The database was SQL Server 2016 Enterprise, running on a physical server with a SAN. The migration target was Azure SQL Managed Instance Business Critical, with a failover group to a secondary region. The downtime tolerance was four hours for the cutover window, but the RPO was zero. Not "near zero." Zero. Every transaction had to survive.

---

## 27.1 The Architecture: Why This Was Not a Simple Lift-and-Shift

The payment platform had five interdependent databases. The core ledger database held the double-entry accounting records—every debit had a corresponding credit, and the sum of all entries had to balance to zero at all times. The transaction staging database received incoming payment files from multiple channels. The reconciliation database compared the ledger against external statements. The reporting database served regulatory reports. The audit database held immutable records of every change.

These databases were queried across each other using three-part naming. The stored procedures that processed payments joined the staging database to the ledger database. The reconciliation procedures joined the ledger to the reporting database. This was not a design choice made for convenience. It was a design choice made for consistency. The double-entry invariant required that all related records be visible in the same transaction.

**The first decision:** Azure SQL Database was immediately ruled out. Cross-database queries are not supported. The application would have required a rewrite that would have taken longer than the migration itself. Azure SQL Managed Instance was the only PaaS option that preserved the architecture.

**The second decision:** General Purpose vs. Business Critical. The payment platform processed thousands of transactions per second during peak hours. The latency of General Purpose storage (5–10ms) would have been visible to users. The Business Critical tier, with local SSD storage and 1–2ms latency, was the only option that met the performance requirement. The cost difference was significant, but the cost of a failed payment was higher.

**The third decision:** The migration method. The four-hour cutover window was generous compared to most financial services migrations. But the zero-RPO requirement meant that backup and restore was unacceptable. The final transaction log had to be applied to the target before the application was allowed to write. The Managed Instance link feature (the managed distributed AG) was the chosen method. It provided continuous replication with a controlled failover and a tested rollback path .

---

## 27.2 The Migration Execution: What Went According to Plan

The assessment phase took three weeks. The DMA report identified the usual issues: a few deprecated syntax patterns, a linked server to a legacy reporting system, and the TDE certificate that needed to be migrated separately. None of these were blockers. They were tickets.

The target environment was provisioned in week four. The Managed Instance was deployed with the SQL Server 2025 update policy, 16 vCores, Business Critical tier, zone-redundant. The failover group was configured to a secondary region in the same geography. The TDE certificate was migrated. The logins were scripted and created. The SQL Agent jobs were recreated and disabled, waiting for the cutover.

The link was established in week five. The initial seeding took eighteen hours for the largest database (1.2TB). The transaction log replication kept up with the workload without significant lag. The DBA team monitored the link health daily using the built-in dashboards that SQL Server 2025 provides.

**The parallel run** started in week six. The application team ran their end-of-day batch on a restored copy of the target, comparing the output to production line by line. The reconciliation report had to match exactly. It did. The payment processing smoke test passed on the third attempt, after two issues with connection string timeouts were resolved.

**The cutover** happened on a Sunday morning. The write freeze was enforced at 2:00 AM. The final transaction log backup was taken and uploaded. The link replication confirmed that the last LSN matched. The failover was triggered at 2:18 AM. The application was repointed and validated by 2:45 AM. The business opened at 6:00 AM without incident.

The cutover window was eighteen minutes from write freeze to application validation. The four-hour window was not needed. That is the value of preparation.

---

## 27.3 What Went Wrong (Because Something Always Does)

I want to tell you about the part that did not go according to plan, because that is where the learning is.

Two weeks after cutover, the reconciliation team reported a discrepancy. The ledger balance was off by a small amount—less than a thousand dollars in a system that processed millions per day. It was not a data loss. It was a rounding difference that appeared in a specific currency conversion scenario.

The root cause was not the migration. It was a stored procedure that used a deprecated conversion function. The function behaved differently on SQL Server 2025 than it did on SQL Server 2016. The difference was documented in the compatibility level changes. We had missed it because the DMA report did not flag it as a breaking change. It was a behavioral change, not a syntax change.

**The lesson:** DMA catches syntax incompatibilities. It does not catch every behavioral change. The compatibility level staging process (migrate at the source level, then move to 160, then to 170) is designed to catch these differences. We had moved directly to 170 because the application vendor had certified SQL Server 2025. We skipped the staging step. That was a mistake.

The fix was a code change to the stored procedure. It took two days to identify, one day to fix, and one week to validate. The financial impact was negligible. The reputational impact was not. The reconciliation team lost confidence in the system for a month.

**The second issue:** The SQL Agent job that generated the regulatory report had a schedule that overlapped with the end-of-day batch. On the old server, the job ran on a separate CPU core and finished in time. On the Managed Instance, the job competed for the same vCores as the batch. It ran longer. The report was late by forty-five minutes on the first day. The business noticed.

The fix was to move the report job to a readable secondary. The Business Critical tier includes a readable secondary at no additional cost. The report job now runs on the secondary, isolated from the primary workload. The report is on time. The primary has more capacity for the batch .

**The third issue:** The failover group failover test, which was supposed to happen two weeks after cutover, was delayed by a month because of the reconciliation issue. When it finally happened, the application team discovered that their connection string used the primary instance name, not the failover group listener. The application did not automatically reconnect after the failover. The connection string had to be updated manually. This was a documentation gap, not a technology failure. The runbook said "use the listener." The application team had not updated their configuration.

---

## 27.4 The FinOps Outcome: What the Bill Looked Like

I want to include the financial outcome because financial services migrations are often judged by the CFO, not the CTO.

**The cost comparison:** The on-premises environment had a fully depreciated physical server, a SAN that was due for refresh, and SQL Server Enterprise licenses with Software Assurance. The annual run rate was approximately $180,000, including hardware maintenance, storage, and the amortized license cost.

**The Azure run rate:** The Managed Instance Business Critical with 16 vCores, plus the failover group secondary in General Purpose, plus storage and backup, came to approximately $240,000 per year at pay-as-you-go rates. With Azure Hybrid Benefit applied to the existing Enterprise licenses, the compute cost dropped by 40%. The net Azure run rate was approximately $180,000 per year.

**The break-even:** The migration cost was approximately $150,000 (consulting, internal effort, and the one-time tooling). The ongoing cost was roughly equal to the on-premises run rate. The business case was not about saving money on the monthly bill. It was about avoiding the SAN refresh ($200,000+), avoiding the ESU cost for SQL Server 2016, and gaining the disaster recovery capability that the on-premises environment did not have.

**The hidden saving:** The DBA time. The on-premises environment required approximately forty hours per month for patching, backup verification, and cluster maintenance. The Managed Instance reduced that to approximately six hours per month. The DBA team used the freed time to build the reconciliation automation that had been on the backlog for two years.

---

## 27.5 The Lessons for Your Financial Services Migration

I want to close with the lessons that apply beyond this specific case. These are the principles I would carry into any financial services migration.

**Lesson 1: The compatibility level staging is not optional.** The behavioral change in the currency conversion function cost two weeks of remediation and a month of lost confidence. Stage the compatibility level upgrade. Test at 160 before moving to 170. Use Query Store to compare plans. Do not skip this step because the vendor certified the version.

**Lesson 2: The readable secondary is your friend.** The Business Critical tier includes a readable secondary. Use it for reporting, for batch jobs that compete with OLTP, and for any workload that does not need to run on the primary. The cost of Business Critical is justified partly by this capability.

**Lesson 3: The failover group listener is not the same as the instance name.** The application connection string must use the listener endpoint, not the instance name. Test the failover before you need it. Update the runbook with the exact connection string. Verify that the application reconnects automatically.

**Lesson 4: The zero-RPO requirement dictates the method.** Backup and restore cannot guarantee zero RPO. The Managed Instance link (or a distributed AG) is the only method that provides continuous replication with a controlled failover. If your business requires zero RPO, you need one of those methods. There is no workaround.

**Lesson 5: The business case is not always about the monthly bill.** The Azure run rate may be similar to the on-premises run rate. The value is in the avoided refresh, the avoided ESU, the DR capability, and the operational efficiency. Frame the business case around the total cost of ownership, not the monthly invoice.

---

## Chapter Summary

Financial services migrations require zero-RPO discipline. The method must guarantee that every transaction survives the cutover. The Managed Instance link or a distributed AG is the only method that meets this requirement.

The architecture decision is driven by cross-database dependencies. Azure SQL Database is not viable for applications that use three-part naming. Managed Instance is the PaaS option that preserves the architecture.

The compatibility level staging is essential. Behavioral changes in deprecated functions can cause reconciliation discrepancies that erode trust. Test at intermediate compatibility levels before moving to 170.

The readable secondary is a cost-justified feature of Business Critical. Use it for reporting and batch workloads that would otherwise compete with OLTP.

The failover group listener must be used in the application connection string. Test the failover before you need it.

The business case is about total cost of ownership, not the monthly bill. The avoided refresh, the avoided ESU, and the DR capability are the value.

**Next chapter:** We will cover the healthcare hybrid migration case study—the HIPAA compliance requirements, the data residency constraints, and the Azure Arc governance model that keeps the on-premises data secure while migrating the non-sensitive workloads to Azure.

---

## References and Source Notes

- Managed Instance link for zero-downtime migration with continuous replication and controlled failover: Microsoft Learn, Managed Instance link overview (cited in Chapter 10).
- Readable secondary for reporting and batch workloads on Business Critical Managed Instance: Microsoft Learn, Business Critical tier (cited in Chapters 12 and 25).
- Failover group listener endpoint and connection string requirements: Microsoft Learn, Failover groups overview (cited in Chapter 25).
- Behavioral changes in deprecated functions at higher compatibility levels: Microsoft Learn, ALTER DATABASE Compatibility Level (cited in Chapter 7).
- Financial services migration patterns including zero-RPO requirements and hybrid licensing: Composite of industry patterns observed across multiple engagements.

**Verification Needed:** The specific cost figures and the migration timeline are illustrative composites, not actual client data. The behavioral change in the currency conversion function is a representative example of the type of compatibility issue that can occur; the specific function and behavior should be verified against your own workload during assessment. The Managed Instance link cutover procedure should be validated in a staging environment before production use.

---

# Chapter 28: Case Study — Healthcare Hybrid Migration (The Data That Cannot Leave the Building)

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,700 (body)

---

I want to start this chapter with a constraint that sounds simple but changes everything: some data cannot leave the building.

Not "should not." Not "we prefer it stays." Cannot. As in, the regulator will fine you, the contract will be terminated, and the patients will be notified. That is the reality for a subset of healthcare workloads, and it is the constraint that shaped the migration I am about to describe.

This case study is a composite, like the financial services chapter. It is based on patterns I have seen across healthcare migrations, not a single engagement. The names, numbers, and specific details are illustrative. The architecture, the compliance requirements, and the lessons are real.

The client was a regional healthcare provider with a mix of clinical and administrative systems. The EHR (Electronic Health Record) database was SQL Server 2017 Enterprise, running on-premises. The patient portal and scheduling system were SQL Server 2016. The billing and claims processing system was SQL Server 2016. The reporting data warehouse was SQL Server 2017.

The regulatory environment was HIPAA. The state had additional data residency requirements. The organization had a strict interpretation of those requirements: any data that could be linked to a patient identity had to remain within the state's borders. That meant the EHR could not move to Azure. The patient portal could, because the data was de-identified. The billing system could, because the claims data was already transmitted to payers and the local copy was a working set, not the system of record. The reporting warehouse could, because it used aggregated and de-identified data.

The migration target was a mix: Azure SQL Managed Instance for the billing and reporting systems, and Azure Arc for the EHR and patient portal instances that were staying on-premises.

---

## 28.1 The Architecture: A Split That Had to Be Defensible

The first decision was not technical. It was legal. The compliance team and the legal team had to agree on which data was in scope for cloud migration and which was not. That agreement had to be documented, auditable, and defensible if a regulator asked.

**The classification framework:**

The organization classified data into three tiers. Tier 1 was data that could be linked to a patient identity, directly or indirectly. Tier 2 was de-identified data that could not be re-linked without additional information that was held separately. Tier 3 was aggregated data used for reporting and analytics.

**The mapping to systems:**

The EHR database was Tier 1. It contained patient names, dates of birth, medical record numbers, diagnoses, and treatment records. It could not leave the state. It stayed on-premises, managed by Azure Arc.

The patient portal database was Tier 2. It contained login credentials and appointment history, but the clinical data was referenced by a token that mapped to the EHR system. The portal itself did not contain identifiable clinical data. It could migrate to Azure SQL Managed Instance.

The billing database was Tier 2. It contained claims data, which included patient identifiers, but the claims were already transmitted to payers and the local database was a working copy. The compliance team determined that the risk of moving the working copy was acceptable, provided that the data was encrypted at rest and in transit, and that access was restricted to the billing team.

The reporting warehouse was Tier 3. It contained aggregated data. It could migrate to Azure.

**The Arc decision:** The EHR and patient portal instances stayed on-premises. But they still needed governance. The compliance team required the same security posture, the same vulnerability assessment, and the same audit trail as the cloud resources. Azure Arc was the only way to provide that without building a separate on-premises management stack.

The onboarding was straightforward. The instances were registered with Arc. Defender for SQL was enabled. The best practices assessment was configured. The vulnerability assessment results appeared in the same portal as the cloud resources. The compliance team could see the entire estate in one view.

---

## 28.2 The Migration Execution: What Went According to Plan

The billing and reporting migrations were the simpler part of the project. The billing database was 400GB. The reporting warehouse was 800GB. Both were migrated using the Managed Instance link feature, which provided continuous replication and a controlled cutover.

The link setup was the same as the financial services case. The databases were seeded over a weekend. The replication kept up with the workload. The cutover was planned for a Sunday morning.

**The billing cutover** went according to plan. The write freeze was enforced at 3:00 AM. The final log backup was applied. The link was failed over. The application was repointed. The smoke test passed. The billing team was processing claims by 6:00 AM.

**The reporting cutover** had a small issue. The reporting team had a scheduled report that ran at 5:00 AM on Sundays. They had not mentioned it during the planning. The report failed because the database was in the middle of the cutover. The report was re-run manually at 8:00 AM. No data was lost. The lesson was predictable: the runbook had missed a scheduled job because the reporting team had not been asked about their Sunday schedule.

**The Arc onboarding** was uneventful. The EHR and patient portal instances were registered. The best practices assessment identified a few configuration issues—a missing backup compression setting, an index fragmentation issue that had been ignored for years—that were remediated. The vulnerability assessment was clean after the patches were applied.

---

## 28.3 What Went Wrong (The Compliance Surprise)

The issue that almost derailed the project was not technical. It was the audit evidence.

The compliance team had approved the migration plan based on the data classification framework. But when the auditor reviewed the project, they asked a question that nobody had prepared for: "Show me the evidence that the EHR database, which stayed on-premises, was subject to the same security monitoring as the databases that moved to Azure."

The organization had Defender for SQL enabled on the Arc-enabled EHR instance. But they had not configured the alerting to route to the security operations center (SOC). The alerts were visible in the Azure portal, but nobody was watching them. The SOC was still using the old on-premises monitoring tool, which was being retired.

**The fix** was to configure the alert routing. The Defender alerts were sent to the SOC's ticketing system through a webhook. The SOC team was trained on the new portal. The evidence was documented: a screenshot of the alert configuration, a ticket showing the SOC receiving a test alert, and a runbook describing the response procedure.

**The lesson:** Compliance is not about having the controls. It is about having the evidence that the controls are working. Arc gave the organization the controls. But the evidence trail required configuration that nobody had planned for.

---

## 28.4 The SQL Server 2025 Wrinkle: Update Policy and Feature Availability

The billing and reporting instances were deployed with the SQL Server 2025 update policy. This was a deliberate choice. The organization wanted the performance features—Optimized Locking, DOP Feedback, OPPO—and they wanted the ability to restore to SQL Server 2025 if they needed to fail back to on-premises.

The SQL Server 2025 update policy provides access to Optimized Locking, DOP Feedback, JSON data type, and the ability to link with bidirectional failover to SQL Server 2025 . It does not provide access to the Always-up-to-date features like automatic index compaction or the generally available vector functions . For the billing workload, those features were not needed. The performance features were.

**The validation** followed the process from Chapter 23. Optimized Locking was confirmed enabled. DOP Feedback showed entries in `sys.query_store_plan_feedback`. The billing queries that used optional parameters were checked for OPPO plan variants. The validation report was shared with the application owner and the compliance team.

---

## 28.5 The Lessons for Your Healthcare Migration

**Lesson 1: The data classification is the foundation.** Do not start the technical migration until the compliance and legal teams have agreed on what data can move and what cannot. Document the classification. Make it auditable. The auditor will ask.

**Lesson 2: Azure Arc is not optional for the instances that stay behind.** The compliance team will not accept a different security posture for on-premises instances. Arc gives you the same controls—Defender, Policy, best practices assessment—for the instances that cannot move. But you must configure the alerting and the evidence trail, not just the controls.

**Lesson 3: The update policy determines what features you get.** The SQL Server 2025 update policy on Managed Instance provides Optimized Locking and DOP Feedback. It does not provide the GA vector functions. Choose the policy based on the features you need, not the default .

**Lesson 4: The scheduled jobs that nobody mentions will break.** The reporting team's Sunday morning report was not in the runbook because nobody asked. Inventory every scheduled job, every report, every integration. Ask the business users, not just the IT team.

**Lesson 5: The audit evidence is a deliverable.** The migration is not complete until the evidence trail is documented. The controls are not enough. The proof that the controls are working is what the auditor needs.

---

## Chapter Summary

Healthcare migrations are constrained by data residency and compliance requirements. The data classification framework determines what can move and what cannot. The technical migration follows the classification, not the other way around.

Azure Arc extends the security and governance controls to the on-premises instances that cannot migrate. But the controls must be configured, the alerting must be routed, and the evidence must be documented.

The SQL Server 2025 update policy provides specific features on Managed Instance. Choose the policy based on the feature requirements, not the default. Validate that the features are enabled and engaging after migration.

Inventory every scheduled job and integration. The ones that nobody mentions are the ones that will break.

The audit evidence is a deliverable, not an afterthought. Document the controls and the proof that they are working.

**Next chapter:** We will cover the e-commerce platform modernization case study—the high-throughput OLTP workload, the seasonal spikes, and the serverless and elastic pool strategies that keep costs under control without sacrificing performance during Black Friday.

---

## References and Source Notes

- SQL Server 2025 update policy feature set including Optimized Locking, DOP Feedback, JSON data type, and bidirectional failover with SQL Server 2025: Microsoft Learn, Update policy for Azure SQL Managed Instance .
- Always-up-to-date policy feature set including automatic index compaction, Query Store for secondary replicas, and generally available vector functions: Microsoft Learn, Update policy for Azure SQL Managed Instance .
- Azure Arc for SQL Server security and governance (cited from Chapter 19).
- Defender for SQL Servers on Machines and vulnerability assessment (cited from Chapter 20).
- HIPAA data residency and compliance requirements: Composite of industry patterns, not a specific regulatory citation. Consult your legal and compliance teams for specific requirements.

**Verification Needed:** The specific data classification framework and the regulatory interpretation in this case study are illustrative. Your organization's compliance and legal teams must determine the applicable requirements. The SQL Server 2025 update policy feature availability should be verified against current Microsoft documentation for your specific instance configuration and region.

---

# Chapter 29: Case Study — E-Commerce Platform Modernization (The Black Friday That Did Not Break the Budget)

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,700 (body)

---

I want to start this chapter with a number that keeps e-commerce CTOs awake at night: 100x. That is the traffic multiplier between a normal Tuesday and Black Friday for a mid-sized online retailer. The database that handles 200 transactions per second on a quiet afternoon needs to handle 20,000 transactions per second when the deals go live. And it needs to do it without overselling inventory, without double-charging customers, and without the cloud bill destroying the margin on every discounted item.

This case study is a composite. The architecture, the challenges, and the lessons are drawn from multiple e-commerce migrations I have worked on. The specific numbers and names are illustrative. But the patterns are real, and they are the patterns that determine whether your Black Friday is a success or a disaster.

The client was a multi-channel retailer with a SQL Server 2016 database running their order management and inventory system. The database was 800GB. The workload was classic OLTP: high transaction volume, heavy read activity on product catalog and inventory, and a checkout process that had to be ACID-compliant or customers would be charged for items that were already sold out. The target was Azure SQL Database, using serverless for the catalog and reporting workloads, and provisioned General Purpose for the transactional core. The migration was completed in September, eight weeks before Black Friday. That timing was deliberate, and it was the most important decision in the project.

---

## 29.1 The Architecture: Why Not Everything Goes to the Same Tier

The first instinct for many e-commerce migrations is to put everything on the same Azure SQL Database tier. It is simpler. It is easier to manage. It is also a recipe for either over-provisioning (paying for peak capacity all year) or under-provisioning (crashing on Black Friday).

The architecture we used split the workload by access pattern.

**The transactional core**—orders, payments, inventory reservations—went to Azure SQL Database General Purpose, provisioned at 8 vCores. This tier does not auto-pause. It does not scale down to zero. It runs continuously at a predictable cost. The reason is simple: the checkout process cannot tolerate cold starts. A serverless database that has been idle for an hour takes seconds to resume. Seconds of latency during checkout means abandoned carts and lost revenue.

**The product catalog** went to Azure SQL Database Serverless, with a minimum of 1 vCore and a maximum of 16. The catalog is read-heavy and the access pattern is bursty. During normal hours, it scales down. During promotional events, it scales up automatically. The cold-start latency is acceptable for catalog browsing because the application caches the most popular queries in Redis. If the database takes two seconds to resume after a pause, the cache absorbs the request. If the cache misses, the user sees a slightly slower page load, not a failed checkout.

**The reporting and analytics workload** went to a separate serverless database, with a minimum of 0.5 vCores and a maximum of 8. This database is used by the merchandising team to analyze sales trends and by the finance team to reconcile orders. It does not need to be available during checkout. It can pause during the night. It can scale up during the morning reporting window. The cost savings compared to a provisioned database are substantial, and the performance impact is acceptable for internal users.

**The elastic pool** was used for the multi-tenant aspects of the platform—the seller accounts, the storefront configurations, the per-tenant customization data. There are hundreds of small databases, each serving a single seller. An elastic pool shares compute across all of them. The noisy-neighbor problem is real, but the resource governor in Azure SQL Database provides a level of isolation that is sufficient for this workload. The cost per tenant is a fraction of what it would be with individual provisioned databases.

---

## 29.2 The Serverless Strategy: The Cold Start Problem and How We Solved It

I want to spend time on serverless because it is the feature that makes the economics of e-commerce migration work, and it is also the feature that causes the most problems if you do not understand its behavior.

**The cold start problem:** When a serverless database is paused, the first connection attempt triggers a resume. The resume takes time—typically a few seconds, but it can be longer if the database is large or the platform is busy. During the resume, connections fail or time out. If your application does not handle this gracefully, users see errors.

**The solution we used:** We did not rely on the application to handle cold starts. We relied on the cache. The product catalog queries that are most frequently accessed—the home page, the category pages, the search results for popular terms—are cached in Redis with a short TTL (time to live). When the catalog database is paused, the cache serves the requests. When a cache miss occurs and the database is resuming, the application waits with a short timeout and retries. The user sees a slightly slower page, not an error.

**The warm-up schedule:** For known promotional events—Black Friday, Cyber Monday, flash sales—we configured a schedule that prevents the database from pausing during the event window. The serverless database has a `min_vcores` setting and a `auto_pause_delay` setting. During the event, we set `auto_pause_delay` to -1, which disables auto-pausing. After the event, we set it back to 60 minutes. This is a manual process, but it is scripted and scheduled. The cost of running at minimum capacity during the event is negligible compared to the cost of a failed checkout.

**The performance validation:** Before Black Friday, we ran a load test against the serverless database with the auto-pause disabled and the maximum vCores set to the expected peak. The test simulated 10,000 concurrent users browsing the catalog. The database scaled up as expected. The latency was acceptable. The cost for the test window was a few hundred dollars. That was the insurance policy.

---

## 29.3 The Inventory Reservation Pattern: The Problem That Kills Flash Sales

The most dangerous part of an e-commerce migration is not the read workload. It is the inventory reservation logic during a flash sale.

**The problem:** When 10,000 users try to buy 100 limited-edition items at the same moment, the naive approach is to lock the inventory row, decrement the quantity, and commit. This creates a queue. The first 100 users get the item. The other 9,900 wait. The locks escalate. The database becomes a bottleneck. Users see timeouts. Some give up. Some complain. The flash sale is a PR disaster.

**The pattern we used:** Optimistic concurrency with a reservation table. Instead of locking the inventory row, we insert a reservation record with a unique constraint on the item ID and a status of "pending." The insert either succeeds (the item is reserved for this user) or fails (the item is already reserved). The application handles the failure by showing the user that the item is sold out. The inventory row is updated asynchronously by a background process that processes the pending reservations in batches.

**Why this works:** The unique constraint is enforced by the database, but it does not create the same blocking behavior as a row lock. The insert is fast. The failures are fast. The user gets immediate feedback. The inventory is not oversold because the unique constraint prevents it. The background process reconciles the reservations and updates the inventory in a controlled manner.

**The migration implication:** This pattern was already in place on the on-premises system. The migration did not change the application logic. But the migration changed the performance characteristics. The on-premises server had a fast local SAN. The Azure SQL Database General Purpose tier has higher latency. The reservation inserts were slightly slower. We tuned the batch size and the indexing to compensate. The load test confirmed that the pattern held at the expected Black Friday volume.

---

## 29.4 The FinOps Outcome: What Black Friday Actually Cost

I want to include the cost numbers because e-commerce migrations are often justified by cost, and the reality is more nuanced than the marketing slides.

**The steady-state cost:** The General Purpose transactional database at 8 vCores, with Azure Hybrid Benefit applied, cost approximately $1,800 per month. The serverless catalog database, averaging 2 vCores during business hours and pausing at night, cost approximately $400 per month. The reporting database, pausing on weekends, cost approximately $150 per month. The elastic pool cost approximately $600 per month. Total steady-state: approximately $2,950 per month.

**The Black Friday cost:** During the four-day event window, the transactional database was scaled to 16 vCores (double the steady state). The catalog database ran at maximum 16 vCores continuously. The reporting database was paused. The total cost for the four days was approximately $1,200. That is less than half the monthly steady-state cost, for the four most critical days of the year.

**The comparison to on-premises:** The on-premises environment had a physical server that was sized for peak Black Friday capacity but sat idle for the rest of the year. The annual depreciation, maintenance, and license cost was approximately $60,000. The Azure cost for the year was approximately $37,000. The savings were real, but they came from the ability to scale down, not from a lower per-unit price.

**The hidden saving:** The DBA time. The on-premises environment required manual intervention during Black Friday—scaling up, monitoring for bottlenecks, troubleshooting. The Azure environment scaled automatically. The DBA watched the dashboards from home, drank coffee, and intervened once to adjust a threshold. The on-call stress was significantly lower.

---

## 29.5 The Lessons for Your E-Commerce Migration

**Lesson 1: The timing of the migration matters as much as the execution.** Migrating in September, eight weeks before Black Friday, gave us time to validate, tune, and load test. Migrating in November would have been a gamble. If you have a seasonal peak, migrate at least one full quarter before the peak. Use the quiet period to validate the system under controlled load.

**Lesson 2: Serverless is not for everything.** The transactional core needs provisioned capacity. The catalog and reporting workloads are good candidates for serverless. Do not put your checkout process on a serverless database unless you have a cache that can absorb the cold start and a warm-up schedule for peak events.

**Lesson 3: The inventory reservation pattern is more important than the database tier.** The pattern that prevents overselling is application-level, not platform-level. If your application uses pessimistic locking for inventory, migrate the pattern before you migrate the database. Otherwise, you will bring the bottleneck with you.

**Lesson 4: The load test is the insurance policy.** The cost of the load test was a few hundred dollars. The cost of a failed Black Friday would have been millions. Run the load test. Simulate the peak. Fix the problems before the real traffic arrives.

**Lesson 5: The steady-state savings come from scaling down, not from a lower unit price.** Do not expect Azure to be cheaper per vCore than on-premises. Expect it to be cheaper because you only pay for what you use. If your workload is steady and predictable, the savings may be smaller than you expect. If your workload is spiky, the savings can be significant.

---

## Chapter Summary

E-commerce migrations are shaped by the seasonal peak. The architecture must handle the peak without paying for peak capacity all year. Serverless and elastic pools are the tools that make this possible, but they must be used selectively.

The transactional core needs provisioned capacity. The catalog and reporting workloads can use serverless. The inventory reservation pattern is the critical application-level design that prevents overselling during flash sales.

The Black Friday cost was manageable because the environment could scale up for four days and scale down for the other 361. The steady-state savings came from scaling down, not from a lower per-unit price.

The load test before the peak is not optional. It is the insurance policy that protects the business from a failed peak event.

**Next chapter:** We will move to the final pillar and cover career mastery, leadership, and technical strategy—the skills that separate the DBA who survives the AI transition from the one who is displaced by it.

---

## References and Source Notes

- Azure SQL Database serverless auto-pause behavior, cold start latency, and `auto_pause_delay` configuration: Microsoft Learn, Serverless compute tier (cited in Chapter 12).
- Azure SQL Database elastic pools and resource governance for multi-tenant workloads: Microsoft Learn, Elastic pools (cited in Chapter 12).
- Optimistic concurrency and unique constraint patterns for inventory reservation: Composite of industry patterns observed in e-commerce migrations.
- Azure Hybrid Benefit application to provisioned Azure SQL Database: Microsoft Learn, Azure Hybrid Benefit (cited in Chapter 15).
- Retail migration case study with zero trading disruption and staged cutover: Arinco case study on JB Hi-Fi Azure SQL Managed Instance migration .

**Verification Needed:** The specific cost figures and load test results are illustrative composites, not actual client data. The serverless cold-start behavior and the effectiveness of caching as a mitigation should be validated against your specific application architecture and latency requirements. The elastic pool resource governance behavior for noisy-neighbor isolation should be tested with your tenant workload patterns.

---


# Chapter 30: Career Mastery and Technical Strategy — The DBA Who Survives the AI Transition

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~4,800 (body)

---

I want to start this chapter with a question I get asked at almost every conference, every user group, and every client engagement: "Will AI replace DBAs?"

The honest answer is no. But that is not the useful answer. The useful answer is: **AI will replace DBAs who only do the things AI can do.** And that list is growing.

I have watched this transition happen in real time. Five years ago, the DBA who could write a complex query tuning script was valuable. Today, GitHub Copilot can write that script. Five years ago, the DBA who could diagnose a blocking chain from a deadlock graph was a hero. Today, Query Store and automatic tuning can diagnose the same chain and suggest the fix. The technical skills that defined the DBA role for two decades are being automated.

But here is what is not being automated: the judgment to know which fix to apply, the governance to ensure the fix does not create a new problem, and the communication to explain to the business why the fix matters. Those are the skills that will define the next generation of database professionals.

This chapter is about building that skill stack. Not the technical skills you already have, but the layers on top that make you difficult to replace.

---

## 30.1 The Four-Layer Skill Stack

I have been mentoring DBAs and developers for over fifteen years. The ones who thrive in the AI era share a common pattern. They have built their careers in layers, not in a single specialization.

**Layer 1: Core SQL Server Mastery.** This is non-negotiable. Deep understanding of the query optimizer, statistics, cardinality estimation, locking, blocking, isolation levels, Query Store, Extended Events, and wait analysis. This is the foundation. AI does not replace this. It amplifies people who already have it .

The DBA who cannot read an execution plan cannot evaluate whether the AI-generated query is correct. The DBA who does not understand lock escalation cannot judge whether Optimized Locking is helping or hurting. The core skills are the filter that separates the AI's suggestions from the AI's mistakes.

**Layer 2: AI Literacy for Database Professionals.** This is the new literacy. It is not about building machine learning models. It is about understanding how to work with AI tools effectively. Prompt patterns that produce reliable T-SQL instead of hallucinated syntax. Verification pipelines that catch the AI's mistakes before they reach production. Understanding of embeddings, vector indexes, and when to use them. Awareness of model limitations, context windows, and failure modes .

The DBA who can prompt Copilot to generate a migration script is useful. The DBA who can verify that the script is safe, correct, and follows the organization's standards is indispensable.

**Layer 3: Systems Thinking and Governance.** This is where the career differentiation happens. Designing approval workflows for AI-generated changes. Least-privilege models for AI agents. Auditability and compliance in AI-assisted environments. Measuring outcomes that the business actually cares about .

Gartner's top trends for 2027 confirm this direction. AI agent identity is now a strategic concern, with predictions that by 2028, 25% of enterprise security breaches will trace back to AI agent abuse due to unmanaged machine privileges . The organizations that govern AI agents safely will need people who understand both the database and the governance model. That is the DBA's opportunity.

**Layer 4: Influence and Communication.** This is the layer that most technical professionals neglect. Explaining complex database behavior to non-technical stakeholders. Framing AI adoption in terms of risk reduction and business value. Mentoring teams so the organization raises its collective floor .

The DBA who can walk into a CFO's office and explain why the ESU costs are a financial risk is more valuable than the DBA who can only explain it in technical terms. The DBA who can train the application team to write safer queries is more valuable than the DBA who fixes the queries after they break.

---

## 30.2 The 2027 Career Reality: What the Market Is Telling Us

I want to ground this in data, not optimism. The signals from the industry are clear.

**The demand for core SQL Server skills is not disappearing.** A recent analysis of job postings showed that Backend Engineer and Data Engineer roles have the highest demand for SQL Server skills, not pure DBA roles. The DBA title is evolving, but the skills are in demand. The people who can design data platforms, not just administer them, are the ones getting hired.

**The orchestration work is growing.** Brent Ozar, one of the most respected voices in the SQL Server community, recently said that within two to three years, more DBAs will be doing orchestration work—giving work to AI, evaluating the results, and working at a higher level—rather than hand-tuning indexes and queries . This is not a prediction of replacement. It is a prediction of elevation.

**The skills that AI cannot replace are architectural and governance-oriented.** The search results for 2027 technical book demand confirm this. The books that are expected to sell are not "AI for beginners." They are "Designing Data-Intensive Applications," "Fundamentals of Software Architecture," and "A Philosophy of Software Design"—books about judgment, tradeoffs, and complexity management . These are the skills that AI does not have.

**The SQL Server 2025 features themselves point toward governance.** The update policy on Managed Instance now gates access to features like Optimized Locking, DOP Feedback, and bidirectional failover based on the policy you choose . The vector features are split between preview and GA depending on the policy. The database professional who understands these tradeoffs and can make the right decision for the organization is more valuable than the one who just enables the latest feature.

---

## 30.3 The Migration as a Career Opportunity

I want to reframe the migration project. It is not just a technical initiative. It is a career opportunity.

**The migration is where you demonstrate the four layers.** The core SQL Server mastery is demonstrated by the assessment and the performance tuning. The AI literacy is demonstrated by using Copilot or DMS to accelerate the migration while verifying the results. The systems thinking is demonstrated by the governance model, the security posture, and the compliance evidence. The communication is demonstrated by the business case, the stakeholder management, and the post-migration operational rhythm.

**The migration is where you build visibility.** A migration touches every part of the organization. The DBA who leads a successful migration is visible to the CIO, the CFO, and the business leaders. That visibility is career capital. The DBA who stays in the server room and only fixes queries is invisible.

**The migration is where you learn the cloud.** The on-premises skills are still valuable, but the cloud skills are the differentiator. The DBA who understands Azure SQL Managed Instance, Azure Arc, and the FinOps model is more valuable than the DBA who only knows SQL Server 2016 on a physical server.

---

## 30.4 The Anti-Patterns: What Not to Do

I have seen careers stall because of these patterns. I am listing them so you can avoid them.

**The "I'll learn AI later" pattern.** The DBA who ignores AI tools because they are "just hype" will be the DBA who cannot work with the next generation of tooling. The AI tools are not going away. They are becoming the interface for everything from query tuning to migration. Learn them now.

**The "I only do databases" pattern.** The DBA who refuses to learn about the application, the business process, or the cloud platform is limiting their value. The most valuable database professionals understand the entire stack, from the application connection string to the Azure billing model.

**The "I don't do politics" pattern.** The DBA who refuses to engage with stakeholders, build business cases, or explain technical risk to non-technical audiences will be overlooked for the roles that matter. Communication is not politics. It is a professional skill.

**The "I'll wait for the company to train me" pattern.** The organizations that are migrating in 2027 are not waiting for their DBAs to learn on the job. They are hiring people who already have the skills. The DBA who waits for training will be waiting while the job goes to someone else.

---

## 30.5 The Action Plan: What to Do in the Next 90 Days

I want to close with a practical plan. Not a five-year vision. A 90-day plan that builds the skills that matter.

**Days 1–30: Build the AI verification habit.** Every time you use an AI tool—Copilot, ChatGPT, whatever—verify the output. Read the query plan. Check the syntax. Test the script. Document what the AI got right and what it got wrong. Build the verification pipeline that becomes your professional differentiator.

**Days 31–60: Build the governance knowledge.** Read the Microsoft documentation on Azure Policy, Defender for SQL, and the SQL Server 2025 permissions model. Understand how the controls work. Build a small proof of concept—a policy that enforces a configuration, a Defender assessment that identifies a vulnerability. The governance skills are the ones that organizations are willing to pay for.

**Days 61–90: Build the communication muscle.** Write a business case for a migration or an optimization project. Present it to your manager or your team. Practice explaining a technical concept—Optimized Locking, the ESU cliff, whatever—in terms that a non-technical person can understand. Get feedback. Improve.

The DBA who does these three things will be more valuable in 2027 than the DBA who only tunes queries. The technical skills are the foundation. The layers on top are the career.

---

## Chapter Summary

AI will not replace DBAs. It will replace DBAs who only do the things AI can do.

The four-layer skill stack is core SQL Server mastery, AI literacy, systems thinking and governance, and influence and communication. The technical skills are the foundation. The governance and communication skills are the differentiator.

The 2027 market signals are clear: the demand for core SQL Server skills is evolving, not disappearing. The orchestration work is growing. The skills that AI cannot replace are architectural, governance-oriented, and communicative.

The migration is a career opportunity. It demonstrates all four layers. It builds visibility. It teaches the cloud skills that are the differentiator.

Avoid the anti-patterns: waiting to learn AI, refusing to learn the full stack, avoiding communication, waiting for the company to train you.

The 90-day plan: build the AI verification habit, build the governance knowledge, build the communication muscle.

---

## References and Source Notes

- Four-layer skill stack for database professionals in the AI era: GitHub Ahsan-Research wiki, "SQL Server Careers in the Age of AI" .
- Gartner top strategic technology trends for 2027, including AI agent identity and the prediction that 25% of security breaches will trace to AI agent abuse by 2028: Gartner .
- Brent Ozar on the shift toward orchestration work and working at a higher level with AI: LinkedIn .
- 2027 technical book demand focused on architecture, judgment, and complexity management rather than AI tool tutorials: felixtineo.com analysis .
- SQL Server 2025 update policy feature gates on Managed Instance, including Optimized Locking, DOP Feedback, and bidirectional failover: Microsoft Learn .

**Verification Needed:** The career outcomes described in this chapter are based on observed industry patterns and public commentary, not on a controlled study. Your specific career trajectory depends on your organization, your market, and your willingness to invest in the skill stack. The 90-day plan is a recommendation, not a guarantee.

---

# Chapter 31: Capstone Lab — The End-to-End Migration Project (Everything You Have Learned, Applied)

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  
**Word Count:** ~5,200 (body)

---

I want to start this final chapter with a confession that every trainer eventually makes: the capstone is not really about the technology. It is about whether you can hold all the pieces in your head at the same time.

Over the past thirty chapters, we have covered assessment, destination selection, baseline capture, compatibility validation, migration execution, cutover discipline, FinOps, Azure Arc, security, performance tuning, and feature validation. Each chapter was a single discipline. The capstone is all of them, in sequence, under a simulated deadline, with the constraints that real projects have: limited time, incomplete information, and a business that expects results.

This lab is designed to be run as a complete project simulation. You will not have a production environment. You will have a test environment, a set of constraints, and a deliverable list. The goal is not to migrate a real database. The goal is to prove that you can execute the process from Chapter 1 through Chapter 30 without skipping the steps that matter.

I have structured this as a fourteen-day sprint. You can compress it or extend it. What matters is that you complete every phase and produce every deliverable. If you skip the assessment, you will not know what you missed. If you skip the rollback test, you will not know whether your rollback plan works.

---

## 31.1 The Scenario: What You Are Migrating

You are the lead DBA for a mid-sized organization. The source environment is a SQL Server 2016 instance running on a physical server. The instance hosts three databases: a 50GB OLTP database (Orders), a 200GB reporting database (Reporting), and a 10GB reference database (Reference). The application uses cross-database queries between Orders and Reference. The Reporting database has a nightly ETL job that runs as a SQL Agent job. The application connects with a SQL login that has `VIEW SERVER STATE` for monitoring.

The target environment is Azure SQL Managed Instance. The organization has Software Assurance on the SQL Server licenses and wants to use Azure Hybrid Benefit. The cutover window is four hours. The RPO is fifteen minutes. The RTO is one hour. The compliance team requires that all databases have TDE enabled and that vulnerability assessment is active on the target.

The SQL Server 2025 update policy is required because the organization wants Optimized Locking and DOP Feedback for the OLTP workload. The Reporting database does not need those features, but it must be on the same instance because the ETL job uses cross-database queries to the Orders database.

---

## 31.2 Phase 1: Assessment and Planning (Days 1–3)

**Objective:** Produce a complete assessment report and a migration plan that addresses every constraint in the scenario.

**Step 1: Run the assessment queries.**

Use the DMA assessment from Chapter 5. Run it against the source instance. Document the compatibility issues, the instance-level dependencies, and the permissions that will need to change.

**Step 2: Capture the baseline.**

Use the Query Store and DMV queries from Chapter 6. Capture the top ten queries by CPU, by logical reads, and by duration for the Orders database. Capture the wait statistics during a representative workload. Capture the storage IOPS and latency. Document the baseline in a format you can compare against after migration.

**Step 3: Document the dependencies.**

Create a dependency map. List every cross-database query, every SQL Agent job, every linked server, and every login that has `VIEW SERVER STATE`. For each dependency, note whether it will work on Managed Instance as-is, requires a change, or requires a workaround.

**Step 4: Produce the assessment report.**

The report should include: the compatibility findings, the baseline metrics, the dependency map, and a risk assessment. The risk assessment should identify the top three risks and the mitigation for each.

**Deliverable:** `Assessment_Report.md` with the compatibility findings, baseline metrics, dependency map, and risk assessment.

---

## 31.3 Phase 2: Target Provisioning and Configuration (Days 4–5)

**Objective:** Provision the Managed Instance with the correct configuration for the scenario.

**Step 1: Provision the instance.**

Create a Managed Instance with the SQL Server 2025 update policy. Choose the Business Critical tier because the OLTP workload is latency-sensitive. Enable zone redundancy. Configure the storage according to the capacity plan from the baseline.

**Step 2: Configure networking.**

Create the VNet and subnet. Delegate the subnet to Managed Instance. Configure the NSG rules. Verify connectivity from the source environment to the target.

**Step 3: Configure security.**

Enable TDE on the target instance. Configure Microsoft Defender for SQL. Enable the vulnerability assessment. Configure the auditing to meet the compliance requirement.

**Step 4: Document the configuration.**

Create a configuration record that lists every setting and why it was chosen. This is the evidence trail for the compliance team.

**Deliverable:** `Target_Configuration.md` with the instance specifications, networking configuration, and security settings.

---

## 31.4 Phase 3: Migration Execution (Days 6–8)

**Objective:** Migrate the three databases to Managed Instance using the appropriate method.

**Step 1: Choose the method.**

The Orders database is 50GB and has a four-hour cutover window. The Reporting database is 200GB and has a nightly ETL job. The Reference database is 10GB and is relatively static.

For the Orders and Reference databases, use the Managed Instance link for continuous replication with a controlled cutover. The link provides near-real-time replication and a tested failover path . For the Reporting database, use the Managed Instance link as well, because the database must be on the same instance as Orders and the cutover must be coordinated.

**Step 2: Prepare the source for the link.**

Verify that the source instance meets the prerequisites: SQL Server 2016 SP3 or later, the Azure Connect pack installed, and network connectivity to Azure . Create the certificates for the link authentication.

**Step 3: Configure the link.**

Use SSMS or the scripts to configure the link between the source instance and the Managed Instance. Start the replication. Monitor the link health until the databases are synchronized.

**Step 4: Validate the migration.**

Run the row count and checksum validation queries from Chapter 9. Compare the source and target for all three databases. Run the application smoke test against the target.

**Deliverable:** `Migration_Validation.md` with the link configuration, synchronization status, and validation results.

---

## 31.5 Phase 4: Cutover Execution (Day 9)

**Objective:** Execute the cutover using the runbook from Chapter 14.

**Step 1: Prepare the runbook.**

Create a minute-by-minute runbook for the cutover. Include the write freeze, the final synchronization, the go/no-go decision, the connection string update, and the smoke test. Define the rollback trigger and the rollback procedure.

**Step 2: Execute the cutover (simulated).**

In your test environment, execute the cutover following the runbook. Time each step. Record the actual duration versus the expected duration. Record any deviations from the plan.

**Step 3: Validate the cutover.**

Run the smoke test. Verify that the application connects to the target. Verify that the SQL Agent jobs are running. Verify that the cross-database queries work. Verify that the permissions are correct.

**Deliverable:** `Cutover_Runbook.md` with the executed timeline, actual durations, deviations, and validation results.

---

## 31.6 Phase 5: Post-Migration Validation (Days 10–11)

**Objective:** Validate that the SQL Server 2025 features are working and that the security posture meets the compliance requirement.

**Step 1: Validate the IQP features.**

Run the validation queries from Chapter 23. Check that Optimized Locking is enabled. Check that DOP Feedback has entries in `sys.query_store_plan_feedback`. Check that the compatibility level is 170. Document the results.

**Step 2: Validate the security posture.**

Verify that TDE is enabled on all databases. Verify that Defender for SQL is active. Verify that the vulnerability assessment is configured and has run. Verify that the auditing is capturing the required events.

**Step 3: Compare the performance.**

Run the top ten queries from the baseline against the target. Compare the duration and CPU to the baseline. Identify any regressions and document the investigation plan for each.

**Deliverable:** `Post_Migration_Validation.md` with the feature validation results, security validation, and performance comparison.

---

## 31.7 Phase 6: FinOps and Governance (Days 12–13)

**Objective:** Establish the ongoing cost and governance rhythm.

**Step 1: Calculate the cost.**

Use the Azure pricing calculator to estimate the monthly cost of the Managed Instance with Azure Hybrid Benefit. Include the compute, storage, backup, and networking. Document the assumptions.

**Step 2: Configure the reservation strategy.**

Using the "reserve the floor, flex the ceiling" strategy from Chapter 16, determine the reservation quantity for the instance. Document the rationale.

**Step 3: Configure the governance.**

Apply Azure Policy to the Managed Instance for the compliance requirements. Configure the alerting for the key metrics from Chapter 19. Document the alert routing and the on-call procedure.

**Deliverable:** `FinOps_and_Governance.md` with the cost estimate, reservation strategy, and governance configuration.

---

## 31.8 Phase 7: Final Report and Lessons Learned (Day 14)

**Objective:** Produce the final project report and document the lessons learned.

**Step 1: Compile the deliverables.**

Review all previous deliverables. Ensure that each one is complete and consistent with the others. Identify any gaps or inconsistencies.

**Step 2: Write the executive summary.**

The executive summary should state the project outcome, the key metrics, the risks that were mitigated, and the remaining risks. It should be one page.

**Step 3: Document the lessons learned.**

For each phase, document what went according to plan, what deviated, and what you would do differently. Be honest. The lessons learned are the most valuable output of the capstone.

**Deliverable:** `Final_Report.md` with the executive summary, lessons learned, and a consolidated list of all deliverables.

---

## 31.9 The Capstone Deliverables Checklist

| **Phase** | **Deliverable** | **Required Content** | **Completed?** |
|:---|:---|:---|:---|
| Phase 1 | Assessment Report | Compatibility findings, baseline, dependency map, risk assessment | ☐ |
| Phase 2 | Target Configuration | Instance specs, networking, security settings | ☐ |
| Phase 3 | Migration Validation | Link configuration, sync status, row counts/checksums | ☐ |
| Phase 4 | Cutover Runbook | Timeline, actual durations, deviations, validation | ☐ |
| Phase 5 | Post-Migration Validation | IQP features, security posture, performance comparison | ☐ |
| Phase 6 | FinOps and Governance | Cost estimate, reservation strategy, policy/alerting | ☐ |
| Phase 7 | Final Report | Executive summary, lessons learned, deliverable index | ☐ |

---

## 31.10 The Final Word

I have been teaching this material for fifteen years. The technology changes. The platforms change. The features change. But the discipline does not.

The migration that succeeds is not the one with the most advanced tooling. It is the one where the team did the assessment, captured the baseline, tested the rollback, and validated the outcome. The migration that fails is not the one where the technology was wrong. It is the one where someone skipped a step because they were in a hurry.

You have the playbook now. The assessment queries. The baseline metrics. The destination decision framework. The migration methods. The cutover runbook. The validation queries. The FinOps rhythm. The governance model. The career strategy.

What you do with it is up to you.

The 2029 deadline is real. The ESU bridge is closing. The SQL Server 2016 instances are already out of support. The SQL Server 2017 instances are next. The organizations that plan now will have a controlled transition. The organizations that wait will have an emergency.

You are not the organization that waits. You are the one who read the book.

Now go run the capstone. Then go run the real migration.

---

## Chapter Summary

The capstone is a complete project simulation that applies every discipline from the previous thirty chapters. It is structured as a fourteen-day sprint with seven phases: assessment and planning, target provisioning, migration execution, cutover execution, post-migration validation, FinOps and governance, and final report.

The deliverables are the evidence trail. They prove that the process was followed and that the outcome was validated. In a real migration, these deliverables are what the compliance team reviews and what the auditor accepts.

The technology will change. The discipline does not. Assessment, baseline, validation, cutover, and governance are the constants. Master them, and you can migrate any workload to any platform.

---

## References and Source Notes

- Managed Instance link for continuous replication and controlled cutover, including SQL Server 2016 SP3 prerequisites and network connectivity requirements: Microsoft Learn, Managed Instance link overview .
- SQL Server 2025 update policy feature set including Optimized Locking, DOP Feedback, and restore/link capabilities: Microsoft Learn, Update policy .
- Managed Instance migration overview including Business Critical tier for latency-sensitive workloads and 99.99% availability: Microsoft Learn, Migration overview .
- DMS and LRS as alternative migration methods: Microsoft Learn, Migration guide .
- Azure Arc for on-premises instances that cannot migrate: Microsoft Learn, Azure Arc-enabled SQL Server .
- Database Hub in Fabric for unified estate monitoring (preview): Microsoft Learn, Database Hub FAQ .
- Serverless compute tier for intermittent workloads: Microsoft Learn, Serverless tier .

**Verification Needed:** The capstone scenario is a composite designed for training. The specific database sizes, cutover windows, and compliance requirements should be adjusted for your environment. The Managed Instance link cutover procedure should be validated in a staging environment before production use. The SQL Server 2025 update policy feature availability should be confirmed against current Microsoft documentation for your instance configuration.

---

# Appendix A: SQL Server End-of-Support and Extended Security Update Timeline (2012–2029)

This appendix is the reference chart for the deadlines that drive every migration decision in this book. Dates are based on Microsoft's Fixed Lifecycle Policy and the Extended Security Updates (ESU) program. All dates are in US Pacific Time unless otherwise noted.

## The Timeline at a Glance

| SQL Server Version | Mainstream Support Ended | Extended Support Ended (Free Security Updates Stop) | Final ESU Date (Paid Updates Stop) | Status as of November 2026 |
|:---|:---|:---|:---|:---|
| SQL Server 2012 | 11 July 2017 | 12 July 2022 | 8 July 2025 | **Ended.** No supported path. |
| SQL Server 2014 | 9 July 2019 | 9 July 2024 | 12 July 2027 | **Out of support.** ESU available (Standard/Enterprise only). |
| SQL Server 2016 | 13 July 2021 | 14 July 2026 | 17 July 2029 | **Out of support.** ESU available (Standard/Enterprise only). |
| SQL Server 2017 | 11 October 2022 | 12 October 2027 | Not yet announced | **Extended support.** Security updates only. |
| SQL Server 2019 | 28 February 2025 | 8 January 2030 | Not yet announced | **Extended support.** Security updates only. |
| SQL Server 2022 | 11 January 2028 | 11 January 2033 | Not yet announced | **Mainstream support.** Fully supported. |
| SQL Server 2025 | 6 January 2031 | 6 January 2036 | Not yet announced | **Mainstream support.** Current release. |

**Sources:** Microsoft Lifecycle pages for each version, verified against the Extended Security Updates FAQ .

## What Each Date Means

**Mainstream Support Ended:** No new features, no non-security fixes, no design changes. Security updates continue.

**Extended Support Ended (End of Support):** Free security updates stop. The product continues to run, but every new vulnerability discovered after this date remains unpatched unless you purchase ESU. This is the date that triggers compliance findings.

**Final ESU Date:** Paid security updates stop. After this date, there is no legal, supported way to run the version. No patches. No Microsoft support. No compliance coverage.

## ESU Program Details

**Eligibility:** ESU is available only for SQL Server 2014 and SQL Server 2016, and only for Enterprise and Standard editions. Express, Web, and Developer editions are not eligible .

**Coverage:** ESU provides security updates rated Critical by the Microsoft Security Response Center, if and when needed. It does not include non-security bug fixes, feature updates, or technical support .

**Duration:** Up to three years after the end of extended support. For SQL Server 2016, ESU runs through 17 July 2029. For SQL Server 2014, ESU runs through 12 July 2027.

**Pricing Structure:** For SQL Server 2016, ESU pricing escalates annually. Industry analysis indicates the structure is approximately 75% of license cost in Year 1, 150% in Year 2, and 300% in Year 3 . For SQL Server 2014, ESU is a flat annual fee of approximately three-quarters of the license price.

**Azure Exception:** For SQL Server 2014, ESU is free on Azure virtual machines. For SQL Server 2016, there is no free Azure path; ESU must be purchased even on Azure VMs .

**Billing Start Date for SQL Server 2016:** Billing starts at midnight UTC on 15 July 2026. If you subscribe after that date, billing starts on the day you subscribe and includes a one-time bill-back charge to 15 July 2026 .

## Windows Server Deadlines

The operating system lifecycle matters as much as the SQL Server lifecycle. A supported SQL Server running on an unsupported OS is still an unsupported system.

| Windows Server Version | Extended Support Ended |
|:---|:---|
| Windows Server 2016 | 12 January 2027 |
| Windows Server 2019 | 9 January 2029 |
| Windows Server 2022 | 13 October 2031 (estimated) |

**Source:** Microsoft Lifecycle for Windows Server.

## The Practical Decision Rule

If you are on SQL Server 2016: You are already out of support. ESU is your only compliance option. The ESU bridge closes in July 2029. Plan your migration to complete before that date, not on that date.

If you are on SQL Server 2017: Extended support ends October 2027. You have less than a year from the publication of this book. Start now. Enterprise migrations take 12–18 months.

If you are on SQL Server 2019: Extended support ends January 2030. You have time, but not unlimited time. Begin planning in 2027 or 2028.

If you are on SQL Server 2022 or 2025: You are supported. No immediate action required. Monitor the lifecycle and plan for the next version.

---

# Appendix C: SQL Server 2025 Feature Availability by Platform

This appendix is the reference table for which SQL Server 2025 features are available on which platform, and under what conditions. It is the quick-reference companion to Chapters 2 and 23.

## The Platform Columns

**On-Premises (SQL Server 2025):** A traditional installation on physical hardware or a VM you manage. You control the patch level, the OS, and the configuration.

**Azure VM:** SQL Server 2025 running on an Azure Virtual Machine. You manage the guest OS and SQL Server, but Microsoft manages the host infrastructure.

**Azure SQL Managed Instance:** The PaaS instance-scoped offering. Feature availability depends on the update policy.

**Azure SQL Database:** The PaaS database-scoped offering. No instance-level features.

**Fabric SQL Database:** The SaaS database in Microsoft Fabric. Built on Azure SQL Database.

## Feature Availability Matrix

| Feature | On-Premises | Azure VM | Managed Instance | Azure SQL Database | Fabric SQL |
|:---|:---|:---|:---|:---|:---|
| **Compatibility Level 170** | Yes | Yes | Yes (update policy dependent) | Yes | Yes |
| **Optimized Locking (TID + LAQ)** | Yes (OFF by default) | Yes (OFF by default) | Yes (SQL 2025 policy; ON by default at 170) | Yes (ON) | Yes |
| **OPPO (Optional Parameter Plan Optimization)** | Yes (requires 170) | Yes (requires 170) | Yes (requires 170) | Yes (requires 170) | Yes |
| **PSP (Parameter Sensitive Plan)** | Yes (160+) | Yes (160+) | Yes (160+) | Yes (160+) | Yes |
| **DOP Feedback** | Yes (ON by default at 170) | Yes (ON by default at 170) | Yes (SQL 2025 policy) | Yes | Yes |
| **CE Feedback (expressions at 170)** | Yes | Yes | Yes | Yes | Yes |
| **Memory Grant Feedback (percentile)** | Yes | Yes | Yes | Yes | Yes |
| **ADR + tempdb PVS** | Yes | Yes | Yes | Yes (Hyperscale different) | Yes |
| **VIEW SERVER PERFORMANCE STATE** | Yes | Yes | Yes | Yes (database-scoped) | Yes |
| **Resource Governor (expanded editions)** | Yes | Yes | Yes | No | No |
| **Native VECTOR Data Type** | Yes (preview, requires PREVIEW_FEATURES) | Yes (preview) | Preview (SQL 2025 policy) / GA (Always-up-to-date) | GA | GA |
| **VECTOR_DISTANCE / VECTOR_SEARCH** | Yes (preview) | Yes (preview) | Preview / GA (policy dependent) | GA | GA |
| **DiskANN Vector Indexes** | Yes (preview, requires PREVIEW_FEATURES) | Yes (preview) | Preview / GA (policy dependent) | GA | GA |
| **AI_GENERATE_EMBEDDINGS** | Yes (requires external model) | Yes (requires external model) | Yes (requires external model) | Yes (requires external model) | Yes |
| **ABORT_QUERY_EXECUTION hint** | Yes | Yes | Yes | Yes | Yes |
| **Query Store for readable secondaries** | Yes (ON by default at 170) | Yes (ON by default at 170) | Yes | N/A (no readable secondaries) | N/A |
| **SQL Agent** | Yes | Yes | Yes | **No** | **No** |
| **Cross-database queries** | Yes | Yes | Yes | **No** (limited preview in Hyperscale) | **No** |
| **Linked Servers** | Yes | Yes | Yes | **No** (Elastic Query only) | **No** |
| **CLR** | Yes | Yes | Yes | **No** | **No** |
| **SSIS/SSRS/SSAS** | Yes | Yes | **No** | **No** | **No** |
| **Database Mail** | Yes | Yes | Yes | **No** | **No** |
| **TDE** | Yes | Yes | Yes | Yes | Yes |
| **Always Encrypted** | Yes | Yes | Yes | Yes | Yes |
| **Microsoft Entra Authentication** | Yes (SQL 2025, via Arc) | Yes | Yes | Yes | Yes |
| **Failover Groups** | No (use AGs) | No (use AGs) | Yes (1 per instance) | Yes (multiple) | No |
| **Zone Redundancy** | N/A | N/A (availability zones) | Yes | Yes | Yes |

## Managed Instance Update Policy Feature Gates

The SQL Server 2025 update policy on Managed Instance gates specific features. This table summarizes which features require which policy, based on Microsoft documentation .

| Feature | SQL Server 2025 Policy | Always-Up-to-Date Policy |
|:---|:---|:---|
| Optimized Locking | **Yes** | Yes |
| DOP Feedback | **Yes** | Yes |
| JSON Data Type | **Yes** | Yes |
| Regular Expressions | **Yes** | Yes |
| Automatic Backup Immutability | **Yes** | Yes |
| Change Event Streaming (Preview) | **Yes** | Yes |
| Restore to SQL Server 2025 | **Yes** | **No** |
| Link with Bidirectional Failover (SQL 2025) | **Yes** | **No** |
| Vector Data Type | Preview | **GA** |
| Vector Functions | Preview | **GA** |
| Vector Indexes | Preview | **GA** |
| VECTOR_SEARCH | Preview | **GA** |

**The tradeoff:** SQL Server 2025 policy gives you compatibility with on-premises SQL Server 2025 and the ability to fail back. Always-up-to-date gives you the latest vector features as GA. You cannot have both. Choose based on your primary requirement: failback compatibility or vector feature maturity.

## Key Differences That Affect Migration Planning

**Optimized Locking default state:** OFF on-premises and on Azure VMs. ON in Azure SQL Database. Managed Instance depends on update policy. You must explicitly enable it on IaaS platforms.

**Vector features:** Preview on SQL Server 2025 and SQL Server 2025-policy Managed Instance. GA on Azure SQL Database and Always-up-to-date Managed Instance. Do not assume preview features are production-ready without validation.

**Instance-level features:** SQL Agent, cross-database queries, linked servers, and CLR are available on Managed Instance and IaaS platforms. They are not available on Azure SQL Database or Fabric SQL. This is the primary decision point for destination selection (see Chapter 3).

**Permissions model:** The `VIEW SERVER PERFORMANCE STATE` / `VIEW DATABASE PERFORMANCE STATE` replacement for `VIEW SERVER STATE` applies across all platforms running SQL Server 2025 engine. Scripts must be updated regardless of platform.

---

# Glossary of Azure and SQL Server Migration Terms

This glossary defines the core terms used throughout this book. Definitions are written for the migration practitioner, not the academic. Where a term has a specific meaning in the context of this book, that meaning is noted.

**Accelerated Database Recovery (ADR):** A SQL Server feature that dramatically reduces database recovery time after a crash or failover by using a persistent version store. Required for Optimized Locking. Moves version store from tempdb to the user database.

**Azure Arc:** A control plane that projects on-premises and multi-cloud resources into Azure Resource Manager. For SQL Server, Arc enables Azure Policy, Defender for SQL, and Azure Monitor for instances that remain outside Azure.

**Azure Database Migration Service (DMS):** A managed orchestration service for migrating databases to Azure. Uses existing backups. Supports offline and online migration to Managed Instance and Azure VMs. Does not support online migration to Azure SQL Database in the portal version.

**Azure Hybrid Benefit (AHB):** A licensing benefit that allows existing SQL Server licenses with Software Assurance to be applied to Azure SQL Database, Managed Instance, or Azure VMs, reducing compute costs. Must be explicitly enabled. Does not apply to the DTU purchasing model.

**Azure SQL Database:** A database-scoped PaaS offering. No instance-level features (SQL Agent, cross-database queries, linked servers, CLR). Supports serverless, elastic pools, and Hyperscale.

**Azure SQL Managed Instance (MI):** An instance-scoped PaaS offering with near-full SQL Server compatibility. Supports SQL Agent, cross-database queries, linked servers, and CLR. Requires VNet injection. Uses a dedicated subnet.

**Business Critical tier:** The higher-performance service tier for Azure SQL Database and Managed Instance. Uses local SSD storage with 1–2ms latency. Includes built-in high availability with multiple replicas. Approximately 2.7 times the cost of General Purpose.

**Compatibility Level:** A per-database setting that controls query optimizer behavior. SQL Server 2025 introduces level 170, which enables Optimized Locking, OPPO, and expression-level CE feedback. Staged upgrades (130 → 160 → 170) are recommended to isolate regressions.

**Cutover:** The point during migration when the application is switched from the source to the target. The write freeze, final synchronization, go/no-go decision, connection string update, and smoke test are the core steps.

**Data Migration Assistant (DMA):** A Microsoft tool that assesses SQL Server databases for compatibility with target platforms. Identifies deprecated syntax, unsupported features, and some behavioral changes. Does not catch application-level dependencies or the permissions model change.

**DiskANN:** The vector index type used by SQL Server 2025 and Azure SQL for approximate nearest neighbor search. Requires the latest vector index version for iterative filtering. Minimum 100 rows for index creation.

**Distributed Availability Group (DAG):** A construct that spans two separate availability groups, enabling cross-cluster or cross-cloud replication. Used for zero-downtime migration. Requires WSFC on both sides and matching instance names for automatic seeding.

**Extended Events:** The replacement for SQL Server Profiler. Lighter weight, scriptable, and works across all SQL Server platforms. The `system_health` session is the default starting point.

**Extended Security Updates (ESU):** A paid program that provides Critical-rated security updates for SQL Server 2014 and 2016 after end of support. Limited to three years. Escalating annual cost. No non-security fixes. No technical support.

**Failover Group:** An Azure SQL feature that replicates databases to a secondary region and provides a stable listener endpoint. The application connects to the listener, not the instance. Supports automatic or manual failover.

**General Purpose tier:** The default service tier for Azure SQL Database and Managed Instance. Uses remote storage with 5–10ms latency. Suitable for most workloads but not latency-sensitive OLTP.

**Infrastructure as Code (IaC):** The practice of defining and deploying infrastructure through code (Bicep, ARM, Terraform) rather than manual portal configuration. Enables reproducibility, consistency, and auditability.

**Log Replay Service (LRS):** A continuous sync migration method for Azure SQL Managed Instance. Uploads backups to Azure Blob Storage and restores them continuously. The database is in `NORECOVERY` state until cutover. Cutover is irreversible.

**Managed Instance Link:** A managed distributed availability group between SQL Server and Azure SQL Managed Instance. Provides continuous replication and controlled failover. SQL Server 2025 policy enables bidirectional failover and restore to SQL Server 2025.

**Migration Readiness Assessment:** The evaluation of a database's compatibility, dependencies, and performance characteristics before migration. Uses DMA, Query Store, and manual dependency mapping. Produces a scorecard that determines the migration wave.

**OPPO (Optional Parameter Plan Optimization):** A SQL Server 2025 feature that generates separate plans for queries with `WHERE col = @p OR @p IS NULL` patterns. Requires compatibility level 170. On by default at 170.

**Optimized Locking:** A SQL Server 2025 feature that uses Transaction ID (TID) locks instead of per-row locks, reducing lock memory and escalation. Requires ADR. Full Lock After Qualification (LAQ) benefit requires RCSI. OFF by default on-premises, ON in Azure SQL Database.

**Parameter Sensitive Plan (PSP):** A feature that generates multiple plans for queries with skewed parameter cardinality. Available since SQL Server 2022. More aggressive at compatibility level 170.

**Premium SSD v2:** An Azure managed disk type that allows independent configuration of capacity, IOPS, and throughput. The recommended storage for SQL Server data and log files on Azure VMs.

**Query Store:** A SQL Server feature that captures query execution history, plans, and runtime statistics. Essential for detecting plan regressions after migration. Also stores feedback corrections for DOP, CE, and memory grant features.

**RCSI (Read Committed Snapshot Isolation):** A database setting that uses row versioning to avoid read/write blocking. Required for the full LAQ benefit of Optimized Locking. Moves version store to the user database when ADR is enabled.

**RPO (Recovery Point Objective):** The maximum acceptable amount of data loss measured in time. Zero RPO means no data loss is acceptable. Determines whether backup/restore or a continuous replication method is required.

**RTO (Recovery Time Objective):** The maximum acceptable time to restore service after a failure. Determines the choice of high availability and disaster recovery configuration.

**Serverless (Azure SQL Database):** A compute tier that auto-scales and auto-pauses based on workload. Cost-effective for intermittent workloads. Not suitable for latency-sensitive checkout processes due to cold-start latency.

**SQL Server 2025 Update Policy:** A configuration on Azure SQL Managed Instance that aligns the database format with SQL Server 2025. Enables Optimized Locking, DOP Feedback, JSON, and regular expressions. Required for restore to SQL Server 2025 and bidirectional link failover. Vector features are preview under this policy.

**TDE (Transparent Data Encryption):** Encryption at rest for SQL Server databases. Required for many compliance frameworks. The certificate must be migrated separately when moving between instances.

**Transactional Replication:** A data distribution technology that can be used for migration. Replicates changes from a publisher to a subscriber. Requires primary keys on all replicated tables. Does not replicate foreign keys, indexes, or permissions.

**Vector (Data Type):** A native data type in SQL Server 2025 for storing embeddings. Used with `VECTOR_DISTANCE` (exact search) and `VECTOR_SEARCH` (approximate search with DiskANN index).

**VIEW SERVER PERFORMANCE STATE:** The new permission in SQL Server 2025 that replaces `VIEW SERVER STATE` for performance telemetry access. Scoped to performance data only. Scripts that use the old permission must be updated.

**VNet Injection:** The deployment model for Azure SQL Managed Instance. The instance is deployed into a dedicated subnet in your virtual network. The subnet cannot be shared with other resources and cannot be resized after deployment.

**Write Freeze:** The period during cutover when the application is prevented from writing to the source database. The write freeze is the only downtime in a well-executed online migration.

---




