# Chapter 27: Case Study — Financial Services Migration (The Double-Entry Ledger That Could Not Fail)

**Book Title:** The SQL Server Migration Countdown — Updated Edition  
**Author:** Ahsan Kabir  
**Edition:** 2026–2027 Professional Reference  
**Date:** November 2026  


---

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

