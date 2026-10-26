<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>From Midnight Firefighting to Intelligent Operations</span></h1><h2><span>How AI, GitHub Copilot, and SQL Server Are Redefining DBA Productivity, Risk Management, and Enterprise IT Costs</span></h2><p><strong><span>A CIO's Perspective on Building the Next Generation of Database Operations</span></strong></p><p><em><span>By Ahsan Kabir</span></em></p><div><hr></div><h3><span>The 2:17 AM Phone Call That Every CIO Understands</span></h3><p><span>Good morning, everyone.</span></p><p><span>Before I talk about artificial intelligence, automation, or the future of database administration, I want you to imagine something familiar.</span></p><p><span>It's 2:17 on a Tuesday morning.</span></p><p><span>Your phone rings.</span></p><p><span>And nobody calls the CIO at 2:17 AM to say, "Everything is running beautifully. Just thought you'd like to know."</span></p><p><span>Usually, it's something considerably less cheerful.</span></p><p><span>A critical business application is timing out. The customer service team cannot access orders. Payment transactions are backing up. The infrastructure monitoring dashboard is flashing red, and somewhere in the middle of this digital traffic jam sits a SQL Server instance that was perfectly healthy six hours ago.</span></p><p><span>The DBA joins the incident call.</span></p><p><span>The infrastructure team suspects storage latency. The application team insists that nothing changed. The developers are convinced it must be a missing index.</span></p><p><span>And then someone says the four most dangerous words in IT:</span></p><p><strong><span>"It worked yesterday."</span></strong></p><p><span>Now the investigation begins.</span></p><p><span>Someone checks Dynamic Management Views. Someone else opens Query Store. Another engineer analyzes blocking sessions. The operations team digs through error logs, execution plans, and Extended Events.</span></p><p><span>Forty minutes later, the team identifies a query plan regression introduced after a deployment. A carefully reviewed correction restores performance.</span></p><p><span>The business is back online.</span></p><p><span>Everyone congratulates the team.</span></p><p><span>But as CIO, I have a different question:</span></p><p><strong><span>Why did it take forty minutes to bring together information our systems already possessed?</span></strong></p><p><span>That is where the real conversation about AI-powered database administration begins.</span></p><p><em><span>The incident above is an illustrative composite based on common enterprise SQL Server production scenarios, rather than a claim about a specific documented outage.</span></em></p><div><hr></div><h2><span>1. We Don't Have a DBA Talent Problem. We Have a Productivity Design Problem.</span></h2><p><span>Let me say something that might make a few people uncomfortable.</span></p><p><span>For decades, we've employed some of our most experienced technology professionals to perform tasks that computers should already be helping them complete.</span></p><p><span>Think about a senior SQL Server DBA.</span></p><p><span>This person understands transaction isolation, execution plans, indexing strategies, backup chains, recovery models, clustering, and high availability.</span></p><p><span>They know the difference between a slow query and a dangerous one. They understand why a five-second reporting delay might be acceptable while a five-second payment authorization delay is not.</span></p><p><span>Yet we still ask them to spend valuable hours doing routine work:</span></p><ul><li><p><span>Writing repetitive diagnostic queries.</span></p></li><li><p><span>Manually gathering database health information.</span></p></li><li><p><span>Reviewing similar execution-plan patterns repeatedly.</span></p></li><li><p><span>Preparing maintenance scripts from templates.</span></p></li><li><p><span>Documenting familiar production incidents.</span></p></li><li><p><span>Comparing backup histories.</span></p></li><li><p><span>Investigating recurring alerts without enough context.</span></p></li></ul><p><span>None of these activities is unimportant.</span></p><p><span>But there is a difference between important work and work that must be performed manually every time.</span></p><p><span>That distinction matters enormously to a CIO.</span></p><p><span>Because when a highly experienced database professional spends two hours reconstructing an incident timeline, those are two hours they cannot spend improving our disaster recovery design, reducing cloud consumption, or eliminating the underlying problem permanently.</span></p><p><strong><span>AI should not replace the DBA's judgment. It should reduce the administrative friction surrounding that judgment.</span></strong></p><p><span>And that changes how we think about productivity.</span></p><p><span>We're not simply asking engineers to type faster.</span></p><p><span>We're asking them to solve better problems, with better evidence, in less time.</span></p><div><hr></div><h2><span>2. GitHub Copilot and SSMS: Turning the DBA Workbench into an Intelligent Workspace</span></h2><p><span>Let me introduce three technologies that belong together in this discussion:</span></p><p><strong><span>SQL Server, SQL Server Management Studio (SSMS), and GitHub Copilot.</span></strong></p><p><span>SQL Server is the database engine. It stores our business-critical data, executes queries, enforces transactions, and provides diagnostic evidence.</span></p><p><span>SSMS is a professional environment for administering and troubleshooting that engine.</span></p><p><span>GitHub Copilot adds AI-assisted capabilities to help engineers understand, draft, explain, and improve T-SQL and database-related work.</span></p><p><span>With supported versions of SSMS 22 and the appropriate Copilot setup, engineers can work with AI assistance directly inside a familiar database administration environment.</span></p><p><span>That integration matters more than it might initially appear.</span></p><p><span>Consider this situation.</span></p><p><span>A developer sends our DBA a 300-line stored procedure and says:</span></p><p><span>"This takes twelve seconds in production. Can you make it faster?"</span></p><p><span>The traditional approach often involves several rounds of manual investigation before the engineer even reaches a useful hypothesis.</span></p><p><span>In an AI-assisted workflow, the DBA can use Copilot to help inspect the procedure and suggest questions worth investigating.</span></p><p><span>For example:</span></p><blockquote><p><span>Analyze this T-SQL stored procedure for possible performance problems. Identify non-SARGable predicates, implicit conversions, expensive joins, parameter sensitivity, and potentially unnecessary operations. Do not assume an index is required. Explain what evidence from Query Store and actual execution plans would confirm or reject each hypothesis.</span></p></blockquote><p><span>Notice the last sentence.</span></p><p><strong><span>We are not asking AI to declare the answer. We are asking it to help structure the investigation.</span></strong></p><p><span>The DBA then examines actual execution plans, Query Store history, logical reads, CPU consumption, and workload characteristics.</span></p><p><span>Perhaps Copilot identifies a function applied to an indexed column.</span></p><p><span>Perhaps it suggests rewriting the predicate.</span></p><p><span>Perhaps its recommendation is correct.</span></p><p><span>Or perhaps the real issue is parameter-sensitive plan behavior, outdated statistics, or a blocking chain unrelated to the query's syntax.</span></p><p><span>That is exactly why experienced DBAs remain essential.</span></p><p><span>AI can accelerate the first draft of an investigation. SQL Server supplies the operational evidence. The engineer determines whether the proposed solution is appropriate.</span></p><p><span>This is the operating model I want across the enterprise:</span></p><p><strong><span>AI proposes. The database engine provides evidence. The DBA verifies. Change control authorizes.</span></strong></p><p><span>That is not just a catchy slogan.</span></p><p><span>It is a practical way to increase speed without surrendering accuracy.</span></p><div><hr></div><h2><span>3. Increasing Productivity Without Sacrificing Accuracy</span></h2><p><span>Every technology executive likes the phrase "productivity improvement."</span></p><p><span>But let me challenge that phrase.</span></p><p><span>If an AI tool helps an engineer generate twenty scripts in an hour, and five of those scripts are wrong, have we actually improved productivity?</span></p><p><span>Not necessarily.</span></p><p><span>We may have simply increased the speed at which defects enter our environment.</span></p><p><span>For database operations, I would measure productivity through three dimensions.</span></p><h3><span>First: Time to a useful diagnosis</span></h3><p><span>How long does it take the DBA to move from a production alert to a technically credible explanation?</span></p><p><span>Copilot can assist with T-SQL diagnostics, documentation, script analysis, and interpretation of supplied technical context.</span></p><p><span>But the diagnosis should be validated against actual SQL Server telemetry.</span></p><p><span>Our objective is not faster guesses.</span></p><p><span>It is </span><strong><span>faster, evidence-backed conclusions</span></strong><span>.</span></p><h3><span>Second: Time to a verified solution</span></h3><p><span>A suggested query rewrite is not a solution merely because it executes successfully.</span></p><p><span>We should compare the original and modified behavior.</span></p><p><span>Did CPU consumption decrease?</span></p><p><span>Did logical reads improve?</span></p><p><span>Did the query preserve identical business results?</span></p><p><span>What happened to concurrency?</span></p><p><span>Did the change increase write overhead?</span></p><p><span>Did the execution plan improve under different parameter values?</span></p><p><span>Consider an example.</span></p><p><span>An AI assistant recommends a large covering index that reduces a reporting query from eight seconds to one second.</span></p><p><span>Excellent.</span></p><p><span>Until the DBA notices that the table processes thousands of inserts per minute and the additional index creates substantial write overhead.</span></p><p><span>The query becomes faster.</span></p><p><span>The business system becomes slower.</span></p><p><span>That is not optimization. That is moving the problem to another department.</span></p><p><span>This is where the experienced DBA earns their value.</span></p><h3><span>Third: Time saved through repeatability</span></h3><p><span>The biggest gains often come from reusable engineering assets.</span></p><p><span>Instead of asking a DBA to reconstruct the same diagnostic script during every incident, we establish a version-controlled library of approved queries, test procedures, investigation checklists, and operational runbooks.</span></p><p><span>Copilot helps maintain and extend those assets.</span></p><p><span>Human reviewers ensure correctness.</span></p><p><span>Git-based workflows preserve the history.</span></p><p><span>Over time, every resolved incident becomes an opportunity to improve the next response.</span></p><p><strong><span>The most productive DBA team is not necessarily the one that works fastest. It is the one that solves recurring problems permanently.</span></strong></p><div><hr></div><h2><span>4. Moving from Reactive Firefighting to Intelligent Monitoring</span></h2><p><span>Here is another uncomfortable truth.</span></p><p><span>Most enterprises have plenty of monitoring data.</span></p><p><span>What they often lack is enough time to interpret it.</span></p><p><span>We have CPU metrics, memory statistics, storage latency, wait statistics, blocking reports, backup status, Extended Events, and availability replica health.</span></p><p><span>The information is scattered across monitoring dashboards, logs, scripts, and databases.</span></p><p><span>During an incident, engineers must assemble the story.</span></p><p><span>That's the problem I want AI to help solve.</span></p><p><span>Imagine that our monitoring systems detect three apparently separate events:</span></p><ol start="1"><li><p><span>Transaction log write latency increases.</span></p></li><li><p><span>Application transaction duration rises.</span></p></li><li><p><span>Blocking alerts appear across several services.</span></p></li></ol><p><span>A conventional alerting system might generate three separate tickets.</span></p><p><span>An intelligently designed correlation service can bring those events together, retrieve the relevant metrics, and produce an evidence-based summary:</span></p><blockquote><p><span>Multiple symptoms began within the same time window. Storage write latency may be contributing to slower transaction log flushes and longer-running transactions. Confirm the affected storage path, wait patterns, transaction duration, and recent infrastructure changes before choosing a mitigation.</span></p></blockquote><p><span>That is much more useful than three disconnected red warning lights.</span></p><p><span>But there is an important technical distinction.</span></p><p><strong><span>GitHub Copilot in SSMS is not, by itself, a continuously running predictive monitoring platform.</span></strong></p><p><span>To deliver this capability, we need an architecture that combines SQL Server telemetry, established monitoring tools, event correlation, appropriate AI services, and a controlled notification workflow.</span></p><p><span>Query Store provides valuable historical evidence about query plans and runtime behavior. Extended Events, SQL Server monitoring, and infrastructure telemetry add other dimensions.</span></p><p><span>AI can then help summarize, correlate, classify, and explain that evidence.</span></p><p><span>For certain anomaly-detection requirements, statistical baselines or specialized machine-learning models may be more appropriate than a general-purpose language model.</span></p><p><span>The architecture should choose the right tool for each responsibility.</span></p><p><span>As CIO, I want our team to answer four questions quickly:</span></p><p><strong><span>What changed? What is affected? What is the likely cause? What action is safe?</span></strong></p><p><span>If an AI-assisted operations platform helps us answer those four questions more reliably, we are already delivering measurable value.</span></p><div><hr></div><h2><span>5. Reducing Operational Risk: Making AI Part of the Safety System</span></h2><p><span>People often ask me whether AI introduces risk into enterprise IT.</span></p><p><span>Of course it does.</span></p><p><span>Any technology that generates code or influences operational decisions introduces additional failure modes.</span></p><p><span>The real question is whether we are designing the system to control those risks.</span></p><p><span>I do not want a model that can independently connect to a production database, decide an index is unnecessary, and drop it because a prompt sounded convincing.</span></p><p><span>I want a controlled process.</span></p><p><span>Consider an engineer preparing to modify a large transactional table.</span></p><p><span>Before the change, our AI-assisted workflow should help the team identify questions such as:</span></p><ul><li><p><span>What objects and applications depend on this table?</span></p></li><li><p><span>Could foreign keys or triggers change the expected behavior?</span></p></li><li><p><span>Will the operation acquire disruptive locks?</span></p></li><li><p><span>Is there enough transaction log capacity?</span></p></li><li><p><span>Does the change require a maintenance window?</span></p></li><li><p><span>Have we tested rollback and recovery?</span></p></li><li><p><span>What evidence will demonstrate that the deployment succeeded?</span></p></li></ul><p><span>Copilot can help generate dependency queries, review scripts, draft test cases, and prepare deployment checklists.</span></p><p><span>But it cannot guarantee that it has discovered every undocumented application dependency.</span></p><p><span>Nor should its explanation be mistaken for a complete simulation of production impact.</span></p><p><span>That requires schema inspection, workload testing, permissions analysis, deployment tooling, and experienced reviewers.</span></p><h3><span>My non-negotiable security principle</span></h3><p><span>AI-generated SQL must operate under real database permissions.</span></p><p><span>Not under a promise from a chatbot that it intends to be careful.</span></p><p><span>This is particularly relevant to GitHub Copilot in SSMS, where generated queries may execute under a configured database security context.</span></p><p><span>A classifier that attempts to recognize read-only queries is not an adequate security boundary.</span></p><p><span>The database must enforce least privilege.</span></p><p><span>I would also insist on approved rules for handling database schemas, sensitive query text, customer records, credentials, and proprietary business logic.</span></p><p><span>The lesson for executives is simple:</span></p><p><strong><span>AI adoption without governance creates faster risk. AI adoption with governance can produce faster, safer engineering.</span></strong></p><div><hr></div><h2><span>6. Disaster Recovery: Where Intelligent Automation Can Make the Greatest Difference</span></h2><p><span>Now let us talk about the scenario that keeps CIOs awake.</span></p><p><span>Not a slow report.</span></p><p><span>Not an inconvenient dashboard.</span></p><p><span>I'm talking about losing access to a mission-critical database.</span></p><p><span>The kind of incident where the first question from the CEO is:</span></p><p><span>"How long until we're back?"</span></p><p><span>And the second question is:</span></p><p><span>"How much data have we lost?"</span></p><p><span>Those are fundamentally different questions.</span></p><p><span>The first relates to our Recovery Time Objective, or RTO.</span></p><p><span>The second relates to our Recovery Point Objective, or RPO.</span></p><p><span>No amount of impressive AI terminology changes the need to design, test, and fund those recovery capabilities.</span></p><p><span>But AI can improve how quickly our people interpret an incident and coordinate a response.</span></p><h3><span>Imagine a major production failure</span></h3><p><span>It's 1:40 AM.</span></p><p><span>Our monitoring platform detects that an important SQL Server workload is unavailable.</span></p><p><span>At the same time, an availability-group health alert appears, application connections begin failing, and storage latency increases.</span></p><p><span>Traditional operations may generate several parallel alerts and force the on-call team to gather evidence manually.</span></p><p><span>An intelligent incident-digestion service could collect approved monitoring information and produce a concise situation report:</span></p><p><strong><span>Incident:</span></strong><span> Primary database service unavailable.</span></p><p><strong><span>Observed evidence:</span></strong><span> Connection failures, abnormal storage latency, and availability replica health changes.</span></p><p><strong><span>Business impact:</span></strong><span> Order processing and customer account updates may be affected.</span></p><p><strong><span>Next checks:</span></strong><span> Confirm replica synchronization state, cluster health, listener connectivity, and storage conditions.</span></p><p><strong><span>Candidate responses:</span></strong><span> Follow the approved HA/DR runbook; evaluate whether the configured failover path is safe.</span></p><p><strong><span>Approval:</span></strong><span> Required for any manual operation that could risk data loss.</span></p><p><span>Notice what the system does not say.</span></p><p><span>It does not say, "The primary has failed, so force failover immediately."</span></p><p><span>Because a forced failover can introduce data-loss risks depending on the configuration and synchronization state.</span></p><p><span>We must distinguish high availability from disaster recovery, and automatic failover from emergency failover with potential data loss.</span></p><h3><span>The automation model I would authorize</span></h3><p><span>I would divide recovery actions into three categories.</span></p><p><strong><span>Category A — Automated observation</span></strong></p><p><span>Gather health signals, correlate alerts, query approved metadata, produce incident summaries, notify responders, and open incident records.</span></p><p><span>These are appropriate early automation targets when data access and collection have been secured.</span></p><p><strong><span>Category B — Pre-approved, narrowly scoped remediation</span></strong></p><p><span>Execute a small set of tested operational actions when explicit conditions are satisfied.</span></p><p><span>Each playbook needs defined triggers, permissions, limits, logging, escalation, and rollback behavior.</span></p><p><strong><span>Category C — High-risk recovery decisions</span></strong></p><p><span>Activities such as forced failover, destructive cleanup, terminating critical transactions, or restoring over existing data require explicit controls and, in most enterprise environments, human authorization.</span></p><p><span>An AI assistant can prepare options and explain consequences.</span></p><p><span>It should not independently choose a potentially data-losing recovery operation.</span></p><h3><span>The disaster-recovery question that matters most</span></h3><p><span>I don't want our first DR test to happen during the disaster.</span></p><p><span>I want regular restore tests, controlled failover exercises, validated backups, measured RTO/RPO performance, and evidence that application owners understand the recovery sequence.</span></p><p><span>AI can help analyze test results, identify documentation gaps, and improve runbooks.</span></p><p><span>But a successful restore is demonstrated by a successful restore—not by an AI-generated paragraph saying the backups look healthy.</span></p><p><strong><span>Our recovery confidence should come from tested capabilities, not optimistic dashboards.</span></strong></p><p><span>That principle is worth considerably more than any automation license.</span></p><div><hr></div><h2><span>7. The Financial Argument: Less Waste, Lower Risk, Better Return on Expertise</span></h2><p><span>Eventually, every CIO must answer the same question:</span></p><p><span>"What does this actually save us?"</span></p><p><span>And that is a fair question.</span></p><p><span>Technology investments should generate business value.</span></p><p><span>But I would be cautious about presenting attractive productivity percentages without an enterprise baseline.</span></p><p><span>For example, consider a hypothetical database operations team of twelve engineers.</span></p><p><span>Suppose we can recover an average of five hours per engineer each week by improving script development, incident documentation, repetitive diagnostics, and standard administrative processes.</span></p><p><span>Across 46 working weeks, that represents:</span></p><p><strong><span>12 engineers × 5 hours × 46 weeks = 2,760 hours of annual capacity.</span></strong></p><p><span>At an illustrative fully loaded cost of $90 per hour, the value of that capacity is approximately </span><strong><span>$248,400 per year</span></strong><span>.</span></p><p><span>But let's be financially disciplined.</span></p><p><span>That is not automatically $248,400 in cash savings.</span></p><p><span>If we retain the same staff and give them more time for architecture, modernization, testing, or backlog reduction, the benefit is increased productive capacity.</span></p><p><span>It becomes a direct cost reduction only when it allows us to avoid planned spending, reduce paid overtime, replace external services, or otherwise lower actual expenditure.</span></p><p><span>And we must subtract licensing, implementation, security, infrastructure, training, and ongoing operation costs.</span></p><p><span>The other potential savings are equally important.</span></p><h3><span>Infrastructure efficiency</span></h3><p><span>Better workload analysis may help us avoid unnecessary capacity upgrades, reduce excessive resource consumption, and identify unused or poorly justified infrastructure.</span></p><p><span>In cloud environments, that can include more informed decisions about compute tiers, storage, reservations, and deployment architecture.</span></p><h3><span>Reduced incident impact</span></h3><p><span>Faster, more accurate investigations can shorten incidents and potentially reduce business disruption.</span></p><p><span>But we must measure that improvement using actual incident data rather than claiming that AI automatically cuts downtime by a certain percentage.</span></p><h3><span>Lower change-related risk</span></h3><p><span>Well-tested, AI-assisted change-review processes may help teams catch defects earlier, lowering the cost of rework and failed deployments.</span></p><h3><span>Reduced dependency on individual experts</span></h3><p><span>When diagnostic procedures, known failure patterns, and runbooks are captured as governed organizational knowledge, the business becomes less dependent on a small number of experienced individuals.</span></p><p><span>That improves resilience.</span></p><p><span>And resilience has financial value, even when it doesn't appear as a neat line item in the monthly infrastructure budget.</span></p><div><hr></div><h2><span>8. What I Would Measure Before Declaring Success</span></h2><p><span>As a CIO, I would not approve an AI modernization program based solely on the number of prompts submitted or lines of SQL generated.</span></p><p><span>Those are activity metrics.</span></p><p><span>I care about outcomes.</span></p>
Business objective | Measurement
-- | --
Faster troubleshooting | Median and 90th-percentile time to diagnosis
Improved recovery | MTTR, tested RTO, and measured RPO
Better accuracy | Defect escape rate and query-result correctness
Safer changes | Change failure rate and rollback frequency
Higher productivity | Verified engineering time saved per workflow
Less alert fatigue | Actionable alert ratio and duplicate alert reduction
Lower costs | Actual operational savings net of AI program costs
Better governance | Percentage of high-risk changes with documented approvals

<p><span>We should measure a baseline before rollout and compare results over meaningful periods.</span></p><p><span>Otherwise, every enthusiastic engineer will tell us the AI project is amazing, and every skeptical finance director will ask why the budget is higher.</span></p><p><span>Both might be right.</span></p><p><span>We need evidence.</span></p><div><hr></div><h2><span>9. My 90-Day CIO Roadmap for AI-Augmented Database Operations</span></h2><p><span>I would not begin with an autonomous production agent.</span></p><p><span>That would be like teaching someone to drive by giving them the keys to a commercial aircraft.</span></p><p><span>I'd start smaller, establish trust, and expand deliberately.</span></p><h3><span>Days 1–30: Establish the baseline and prove the fundamentals</span></h3><p><span>Select a small group of experienced DBAs and developers.</span></p><p><span>Configure supported SSMS versions and approved GitHub Copilot access.</span></p><p><span>Introduce structured prompts, least-privilege access, repository controls, code review, and documented testing procedures.</span></p><p><span>Pilot low-risk use cases such as diagnostic query generation, stored procedure explanation, documentation, and test-case drafting.</span></p><p><span>Measure actual time saved and error rates.</span></p><h3><span>Days 31–60: Integrate observability and repeatable automation</span></h3><p><span>Build a governed collection of diagnostic scripts and incident runbooks.</span></p><p><span>Integrate Query Store evidence, monitoring alerts, and other approved telemetry with an incident-summary workflow.</span></p><p><span>Test whether AI-generated summaries help responders identify root-cause hypotheses faster and more accurately.</span></p><p><span>Review results with production DBAs and security teams.</span></p><h3><span>Days 61–90: Expand into operational intelligence</span></h3><p><span>Pilot pre-approved, low-risk remediation playbooks.</span></p><p><span>Conduct a disaster-recovery tabletop exercise and a controlled restore or failover test.</span></p><p><span>Measure incident-response improvement, quality of alert correlation, false positives, and time saved.</span></p><p><span>Prepare a business-value report that separates productive capacity from verified cash savings.</span></p><p><span>Then—and only then—decide where further automation is justified.</span></p><div><hr></div><h2><span>10. The Part of This Transformation That Excites Me Most</span></h2><p><span>Let me finish with something personal about the kind of technology organization I want to build.</span></p><p><span>I don't want our most talented database engineers to spend their careers fighting the same incidents with slightly better scripts.</span></p><p><span>I want them designing systems where those incidents become less likely.</span></p><p><span>I want junior DBAs to learn faster because they have an assistant that can explain an execution plan, propose a diagnostic approach, and help them understand unfamiliar code.</span></p><p><span>But I also want them learning to challenge that assistant.</span></p><p><span>I want senior DBAs spending more time on high availability, architecture, data security, cloud economics, performance engineering, and the systems that support our next generation of applications.</span></p><p><span>And I want business leaders to recognize something important.</span></p><p><span>Our database professionals are not merely administrators of servers.</span></p><p><span>They are guardians of transaction integrity, business continuity, and trusted information.</span></p><p><span>When a retailer cannot process orders, when a bank cannot complete payments, or when a healthcare system cannot access critical records, database reliability becomes a business issue—not an infrastructure issue.</span></p><p><span>That is why this transformation matters.</span></p><p><span>Not because AI is fashionable.</span></p><p><span>Not because we want another dashboard.</span></p><p><span>And certainly not because we expect a language model to become our new database administrator overnight.</span></p><p><span>It matters because we can finally connect deep human expertise with intelligent assistance, trustworthy engine telemetry, and carefully designed automation.</span></p><p><span>That combination can make us more productive.</span></p><p><span>It can help us operate more safely.</span></p><p><span>And, when we measure and implement it properly, it can reduce the real cost of delivering reliable technology services.</span></p><div><hr></div><h2><span>Closing: The Future DBA Is Not Replaced. The Future DBA Is Amplified.</span></h2><p><span>Let me leave you with one final thought.</span></p><p><span>When I look at the future of enterprise database operations, I don't imagine a data center without DBAs.</span></p><p><span>I imagine a data center where DBAs no longer spend half the night searching for the information they need to make a good decision.</span></p><p><span>Where performance problems are investigated before they become major incidents.</span></p><p><span>Where an alert arrives with context rather than confusion.</span></p><p><span>Where deployment risks are examined before a change reaches production.</span></p><p><span>Where disaster recovery is practiced, measured, documented, and improved continuously.</span></p><p><span>And where the best engineers have more time to create business value instead of endlessly repairing yesterday's problems.</span></p><p><strong><span>SQL Server remains our data engine. SSMS remains an important professional workbench. GitHub Copilot becomes an intelligent engineering assistant. And the DBA remains the person accountable for getting the decision right.</span></strong></p><p><span>That's the future I would invest in.</span></p><p><span>Because the goal isn't to build an IT department that works harder.</span></p><p><strong><span>It's to build an IT organization that thinks faster, acts more safely, spends more intelligently, and delivers greater business value.</span></strong></p><p><span>And if we do all of that successfully, perhaps our best database engineers can finally enjoy a full night's sleep.</span></p><p><span>Thank you.</span></p><div><hr></div><h3><span>Technical References and Editorial Notes</span></h3><p><span>This article is an executive perspective, not a report of a documented deployment or independently audited financial outcome. The opening incident and financial calculation are illustrative. All proposed improvements should be validated against an organization's own systems and operating metrics.</span></p><p><span>Recommended primary references:</span></p><ul><li><p><a href="https://learn.microsoft.com/en-us/ssms/github-copilot/get-started"><span>GitHub Copilot in SQL Server Management Studio — Microsoft Learn</span></a></p></li><li><p><a href="https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-chat"><span>Copilot Chat in SSMS — Microsoft Learn</span></a></p></li><li><p><a href="https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-best-practices"><span>GitHub Copilot Best Practices in SSMS — Microsoft Learn</span></a></p></li><li><p><a href="https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"><span>Monitor Performance with Query Store — Microsoft Learn</span></a></p></li><li><p><a href="https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server"><span>Always On Availability Groups — Microsoft Learn</span></a></p></li><li><p><a href="https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion"><span>GitHub Copilot Content Exclusion and Limitations — GitHub Docs</span></a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># From Midnight Firefighting to Intelligent Operations
## How AI, GitHub Copilot, and SQL Server Are Redefining DBA Productivity, Risk Management, and Enterprise IT Costs

**A CIO's Perspective on Building the Next Generation of Database Operations**

*By Ahsan Kabir*

---

### The 2:17 AM Phone Call That Every CIO Understands

Good morning, everyone.

Before I talk about artificial intelligence, automation, or the future of database administration, I want you to imagine something familiar.

It's 2:17 on a Tuesday morning.

Your phone rings.

And nobody calls the CIO at 2:17 AM to say, "Everything is running beautifully. Just thought you'd like to know."

Usually, it's something considerably less cheerful.

A critical business application is timing out. The customer service team cannot access orders. Payment transactions are backing up. The infrastructure monitoring dashboard is flashing red, and somewhere in the middle of this digital traffic jam sits a SQL Server instance that was perfectly healthy six hours ago.

The DBA joins the incident call.

The infrastructure team suspects storage latency. The application team insists that nothing changed. The developers are convinced it must be a missing index.

And then someone says the four most dangerous words in IT:

**"It worked yesterday."**

Now the investigation begins.

Someone checks Dynamic Management Views. Someone else opens Query Store. Another engineer analyzes blocking sessions. The operations team digs through error logs, execution plans, and Extended Events.

Forty minutes later, the team identifies a query plan regression introduced after a deployment. A carefully reviewed correction restores performance.

The business is back online.

Everyone congratulates the team.

But as CIO, I have a different question:

**Why did it take forty minutes to bring together information our systems already possessed?**

That is where the real conversation about AI-powered database administration begins.

*The incident above is an illustrative composite based on common enterprise SQL Server production scenarios, rather than a claim about a specific documented outage.*

---

## 1. We Don't Have a DBA Talent Problem. We Have a Productivity Design Problem.

Let me say something that might make a few people uncomfortable.

For decades, we've employed some of our most experienced technology professionals to perform tasks that computers should already be helping them complete.

Think about a senior SQL Server DBA.

This person understands transaction isolation, execution plans, indexing strategies, backup chains, recovery models, clustering, and high availability.

They know the difference between a slow query and a dangerous one. They understand why a five-second reporting delay might be acceptable while a five-second payment authorization delay is not.

Yet we still ask them to spend valuable hours doing routine work:

- Writing repetitive diagnostic queries.
- Manually gathering database health information.
- Reviewing similar execution-plan patterns repeatedly.
- Preparing maintenance scripts from templates.
- Documenting familiar production incidents.
- Comparing backup histories.
- Investigating recurring alerts without enough context.

None of these activities is unimportant.

But there is a difference between important work and work that must be performed manually every time.

That distinction matters enormously to a CIO.

Because when a highly experienced database professional spends two hours reconstructing an incident timeline, those are two hours they cannot spend improving our disaster recovery design, reducing cloud consumption, or eliminating the underlying problem permanently.

**AI should not replace the DBA's judgment. It should reduce the administrative friction surrounding that judgment.**

And that changes how we think about productivity.

We're not simply asking engineers to type faster.

We're asking them to solve better problems, with better evidence, in less time.

---

## 2. GitHub Copilot and SSMS: Turning the DBA Workbench into an Intelligent Workspace

Let me introduce three technologies that belong together in this discussion:

**SQL Server, SQL Server Management Studio (SSMS), and GitHub Copilot.**

SQL Server is the database engine. It stores our business-critical data, executes queries, enforces transactions, and provides diagnostic evidence.

SSMS is a professional environment for administering and troubleshooting that engine.

GitHub Copilot adds AI-assisted capabilities to help engineers understand, draft, explain, and improve T-SQL and database-related work.

With supported versions of SSMS 22 and the appropriate Copilot setup, engineers can work with AI assistance directly inside a familiar database administration environment.

That integration matters more than it might initially appear.

Consider this situation.

A developer sends our DBA a 300-line stored procedure and says:

"This takes twelve seconds in production. Can you make it faster?"

The traditional approach often involves several rounds of manual investigation before the engineer even reaches a useful hypothesis.

In an AI-assisted workflow, the DBA can use Copilot to help inspect the procedure and suggest questions worth investigating.

For example:

> Analyze this T-SQL stored procedure for possible performance problems. Identify non-SARGable predicates, implicit conversions, expensive joins, parameter sensitivity, and potentially unnecessary operations. Do not assume an index is required. Explain what evidence from Query Store and actual execution plans would confirm or reject each hypothesis.

Notice the last sentence.

**We are not asking AI to declare the answer. We are asking it to help structure the investigation.**

The DBA then examines actual execution plans, Query Store history, logical reads, CPU consumption, and workload characteristics.

Perhaps Copilot identifies a function applied to an indexed column.

Perhaps it suggests rewriting the predicate.

Perhaps its recommendation is correct.

Or perhaps the real issue is parameter-sensitive plan behavior, outdated statistics, or a blocking chain unrelated to the query's syntax.

That is exactly why experienced DBAs remain essential.

AI can accelerate the first draft of an investigation. SQL Server supplies the operational evidence. The engineer determines whether the proposed solution is appropriate.

This is the operating model I want across the enterprise:

**AI proposes. The database engine provides evidence. The DBA verifies. Change control authorizes.**

That is not just a catchy slogan.

It is a practical way to increase speed without surrendering accuracy.

---

## 3. Increasing Productivity Without Sacrificing Accuracy

Every technology executive likes the phrase "productivity improvement."

But let me challenge that phrase.

If an AI tool helps an engineer generate twenty scripts in an hour, and five of those scripts are wrong, have we actually improved productivity?

Not necessarily.

We may have simply increased the speed at which defects enter our environment.

For database operations, I would measure productivity through three dimensions.

### First: Time to a useful diagnosis

How long does it take the DBA to move from a production alert to a technically credible explanation?

Copilot can assist with T-SQL diagnostics, documentation, script analysis, and interpretation of supplied technical context.

But the diagnosis should be validated against actual SQL Server telemetry.

Our objective is not faster guesses.

It is **faster, evidence-backed conclusions**.

### Second: Time to a verified solution

A suggested query rewrite is not a solution merely because it executes successfully.

We should compare the original and modified behavior.

Did CPU consumption decrease?

Did logical reads improve?

Did the query preserve identical business results?

What happened to concurrency?

Did the change increase write overhead?

Did the execution plan improve under different parameter values?

Consider an example.

An AI assistant recommends a large covering index that reduces a reporting query from eight seconds to one second.

Excellent.

Until the DBA notices that the table processes thousands of inserts per minute and the additional index creates substantial write overhead.

The query becomes faster.

The business system becomes slower.

That is not optimization. That is moving the problem to another department.

This is where the experienced DBA earns their value.

### Third: Time saved through repeatability

The biggest gains often come from reusable engineering assets.

Instead of asking a DBA to reconstruct the same diagnostic script during every incident, we establish a version-controlled library of approved queries, test procedures, investigation checklists, and operational runbooks.

Copilot helps maintain and extend those assets.

Human reviewers ensure correctness.

Git-based workflows preserve the history.

Over time, every resolved incident becomes an opportunity to improve the next response.

**The most productive DBA team is not necessarily the one that works fastest. It is the one that solves recurring problems permanently.**

---

## 4. Moving from Reactive Firefighting to Intelligent Monitoring

Here is another uncomfortable truth.

Most enterprises have plenty of monitoring data.

What they often lack is enough time to interpret it.

We have CPU metrics, memory statistics, storage latency, wait statistics, blocking reports, backup status, Extended Events, and availability replica health.

The information is scattered across monitoring dashboards, logs, scripts, and databases.

During an incident, engineers must assemble the story.

That's the problem I want AI to help solve.

Imagine that our monitoring systems detect three apparently separate events:

1. Transaction log write latency increases.
2. Application transaction duration rises.
3. Blocking alerts appear across several services.

A conventional alerting system might generate three separate tickets.

An intelligently designed correlation service can bring those events together, retrieve the relevant metrics, and produce an evidence-based summary:

> Multiple symptoms began within the same time window. Storage write latency may be contributing to slower transaction log flushes and longer-running transactions. Confirm the affected storage path, wait patterns, transaction duration, and recent infrastructure changes before choosing a mitigation.

That is much more useful than three disconnected red warning lights.

But there is an important technical distinction.

**GitHub Copilot in SSMS is not, by itself, a continuously running predictive monitoring platform.**

To deliver this capability, we need an architecture that combines SQL Server telemetry, established monitoring tools, event correlation, appropriate AI services, and a controlled notification workflow.

Query Store provides valuable historical evidence about query plans and runtime behavior. Extended Events, SQL Server monitoring, and infrastructure telemetry add other dimensions.

AI can then help summarize, correlate, classify, and explain that evidence.

For certain anomaly-detection requirements, statistical baselines or specialized machine-learning models may be more appropriate than a general-purpose language model.

The architecture should choose the right tool for each responsibility.

As CIO, I want our team to answer four questions quickly:

**What changed? What is affected? What is the likely cause? What action is safe?**

If an AI-assisted operations platform helps us answer those four questions more reliably, we are already delivering measurable value.

---

## 5. Reducing Operational Risk: Making AI Part of the Safety System

People often ask me whether AI introduces risk into enterprise IT.

Of course it does.

Any technology that generates code or influences operational decisions introduces additional failure modes.

The real question is whether we are designing the system to control those risks.

I do not want a model that can independently connect to a production database, decide an index is unnecessary, and drop it because a prompt sounded convincing.

I want a controlled process.

Consider an engineer preparing to modify a large transactional table.

Before the change, our AI-assisted workflow should help the team identify questions such as:

- What objects and applications depend on this table?
- Could foreign keys or triggers change the expected behavior?
- Will the operation acquire disruptive locks?
- Is there enough transaction log capacity?
- Does the change require a maintenance window?
- Have we tested rollback and recovery?
- What evidence will demonstrate that the deployment succeeded?

Copilot can help generate dependency queries, review scripts, draft test cases, and prepare deployment checklists.

But it cannot guarantee that it has discovered every undocumented application dependency.

Nor should its explanation be mistaken for a complete simulation of production impact.

That requires schema inspection, workload testing, permissions analysis, deployment tooling, and experienced reviewers.

### My non-negotiable security principle

AI-generated SQL must operate under real database permissions.

Not under a promise from a chatbot that it intends to be careful.

This is particularly relevant to GitHub Copilot in SSMS, where generated queries may execute under a configured database security context.

A classifier that attempts to recognize read-only queries is not an adequate security boundary.

The database must enforce least privilege.

I would also insist on approved rules for handling database schemas, sensitive query text, customer records, credentials, and proprietary business logic.

The lesson for executives is simple:

**AI adoption without governance creates faster risk. AI adoption with governance can produce faster, safer engineering.**

---

## 6. Disaster Recovery: Where Intelligent Automation Can Make the Greatest Difference

Now let us talk about the scenario that keeps CIOs awake.

Not a slow report.

Not an inconvenient dashboard.

I'm talking about losing access to a mission-critical database.

The kind of incident where the first question from the CEO is:

"How long until we're back?"

And the second question is:

"How much data have we lost?"

Those are fundamentally different questions.

The first relates to our Recovery Time Objective, or RTO.

The second relates to our Recovery Point Objective, or RPO.

No amount of impressive AI terminology changes the need to design, test, and fund those recovery capabilities.

But AI can improve how quickly our people interpret an incident and coordinate a response.

### Imagine a major production failure

It's 1:40 AM.

Our monitoring platform detects that an important SQL Server workload is unavailable.

At the same time, an availability-group health alert appears, application connections begin failing, and storage latency increases.

Traditional operations may generate several parallel alerts and force the on-call team to gather evidence manually.

An intelligent incident-digestion service could collect approved monitoring information and produce a concise situation report:

**Incident:** Primary database service unavailable.

**Observed evidence:** Connection failures, abnormal storage latency, and availability replica health changes.

**Business impact:** Order processing and customer account updates may be affected.

**Next checks:** Confirm replica synchronization state, cluster health, listener connectivity, and storage conditions.

**Candidate responses:** Follow the approved HA/DR runbook; evaluate whether the configured failover path is safe.

**Approval:** Required for any manual operation that could risk data loss.

Notice what the system does not say.

It does not say, "The primary has failed, so force failover immediately."

Because a forced failover can introduce data-loss risks depending on the configuration and synchronization state.

We must distinguish high availability from disaster recovery, and automatic failover from emergency failover with potential data loss.

### The automation model I would authorize

I would divide recovery actions into three categories.

**Category A — Automated observation**

Gather health signals, correlate alerts, query approved metadata, produce incident summaries, notify responders, and open incident records.

These are appropriate early automation targets when data access and collection have been secured.

**Category B — Pre-approved, narrowly scoped remediation**

Execute a small set of tested operational actions when explicit conditions are satisfied.

Each playbook needs defined triggers, permissions, limits, logging, escalation, and rollback behavior.

**Category C — High-risk recovery decisions**

Activities such as forced failover, destructive cleanup, terminating critical transactions, or restoring over existing data require explicit controls and, in most enterprise environments, human authorization.

An AI assistant can prepare options and explain consequences.

It should not independently choose a potentially data-losing recovery operation.

### The disaster-recovery question that matters most

I don't want our first DR test to happen during the disaster.

I want regular restore tests, controlled failover exercises, validated backups, measured RTO/RPO performance, and evidence that application owners understand the recovery sequence.

AI can help analyze test results, identify documentation gaps, and improve runbooks.

But a successful restore is demonstrated by a successful restore—not by an AI-generated paragraph saying the backups look healthy.

**Our recovery confidence should come from tested capabilities, not optimistic dashboards.**

That principle is worth considerably more than any automation license.

---

## 7. The Financial Argument: Less Waste, Lower Risk, Better Return on Expertise

Eventually, every CIO must answer the same question:

"What does this actually save us?"

And that is a fair question.

Technology investments should generate business value.

But I would be cautious about presenting attractive productivity percentages without an enterprise baseline.

For example, consider a hypothetical database operations team of twelve engineers.

Suppose we can recover an average of five hours per engineer each week by improving script development, incident documentation, repetitive diagnostics, and standard administrative processes.

Across 46 working weeks, that represents:

**12 engineers × 5 hours × 46 weeks = 2,760 hours of annual capacity.**

At an illustrative fully loaded cost of $90 per hour, the value of that capacity is approximately **$248,400 per year**.

But let's be financially disciplined.

That is not automatically $248,400 in cash savings.

If we retain the same staff and give them more time for architecture, modernization, testing, or backlog reduction, the benefit is increased productive capacity.

It becomes a direct cost reduction only when it allows us to avoid planned spending, reduce paid overtime, replace external services, or otherwise lower actual expenditure.

And we must subtract licensing, implementation, security, infrastructure, training, and ongoing operation costs.

The other potential savings are equally important.

### Infrastructure efficiency

Better workload analysis may help us avoid unnecessary capacity upgrades, reduce excessive resource consumption, and identify unused or poorly justified infrastructure.

In cloud environments, that can include more informed decisions about compute tiers, storage, reservations, and deployment architecture.

### Reduced incident impact

Faster, more accurate investigations can shorten incidents and potentially reduce business disruption.

But we must measure that improvement using actual incident data rather than claiming that AI automatically cuts downtime by a certain percentage.

### Lower change-related risk

Well-tested, AI-assisted change-review processes may help teams catch defects earlier, lowering the cost of rework and failed deployments.

### Reduced dependency on individual experts

When diagnostic procedures, known failure patterns, and runbooks are captured as governed organizational knowledge, the business becomes less dependent on a small number of experienced individuals.

That improves resilience.

And resilience has financial value, even when it doesn't appear as a neat line item in the monthly infrastructure budget.

---

## 8. What I Would Measure Before Declaring Success

As a CIO, I would not approve an AI modernization program based solely on the number of prompts submitted or lines of SQL generated.

Those are activity metrics.

I care about outcomes.

| Business objective | Measurement |
|---|---|
| Faster troubleshooting | Median and 90th-percentile time to diagnosis |
| Improved recovery | MTTR, tested RTO, and measured RPO |
| Better accuracy | Defect escape rate and query-result correctness |
| Safer changes | Change failure rate and rollback frequency |
| Higher productivity | Verified engineering time saved per workflow |
| Less alert fatigue | Actionable alert ratio and duplicate alert reduction |
| Lower costs | Actual operational savings net of AI program costs |
| Better governance | Percentage of high-risk changes with documented approvals |

We should measure a baseline before rollout and compare results over meaningful periods.

Otherwise, every enthusiastic engineer will tell us the AI project is amazing, and every skeptical finance director will ask why the budget is higher.

Both might be right.

We need evidence.

---

## 9. My 90-Day CIO Roadmap for AI-Augmented Database Operations

I would not begin with an autonomous production agent.

That would be like teaching someone to drive by giving them the keys to a commercial aircraft.

I'd start smaller, establish trust, and expand deliberately.

### Days 1–30: Establish the baseline and prove the fundamentals

Select a small group of experienced DBAs and developers.

Configure supported SSMS versions and approved GitHub Copilot access.

Introduce structured prompts, least-privilege access, repository controls, code review, and documented testing procedures.

Pilot low-risk use cases such as diagnostic query generation, stored procedure explanation, documentation, and test-case drafting.

Measure actual time saved and error rates.

### Days 31–60: Integrate observability and repeatable automation

Build a governed collection of diagnostic scripts and incident runbooks.

Integrate Query Store evidence, monitoring alerts, and other approved telemetry with an incident-summary workflow.

Test whether AI-generated summaries help responders identify root-cause hypotheses faster and more accurately.

Review results with production DBAs and security teams.

### Days 61–90: Expand into operational intelligence

Pilot pre-approved, low-risk remediation playbooks.

Conduct a disaster-recovery tabletop exercise and a controlled restore or failover test.

Measure incident-response improvement, quality of alert correlation, false positives, and time saved.

Prepare a business-value report that separates productive capacity from verified cash savings.

Then—and only then—decide where further automation is justified.

---

## 10. The Part of This Transformation That Excites Me Most

Let me finish with something personal about the kind of technology organization I want to build.

I don't want our most talented database engineers to spend their careers fighting the same incidents with slightly better scripts.

I want them designing systems where those incidents become less likely.

I want junior DBAs to learn faster because they have an assistant that can explain an execution plan, propose a diagnostic approach, and help them understand unfamiliar code.

But I also want them learning to challenge that assistant.

I want senior DBAs spending more time on high availability, architecture, data security, cloud economics, performance engineering, and the systems that support our next generation of applications.

And I want business leaders to recognize something important.

Our database professionals are not merely administrators of servers.

They are guardians of transaction integrity, business continuity, and trusted information.

When a retailer cannot process orders, when a bank cannot complete payments, or when a healthcare system cannot access critical records, database reliability becomes a business issue—not an infrastructure issue.

That is why this transformation matters.

Not because AI is fashionable.

Not because we want another dashboard.

And certainly not because we expect a language model to become our new database administrator overnight.

It matters because we can finally connect deep human expertise with intelligent assistance, trustworthy engine telemetry, and carefully designed automation.

That combination can make us more productive.

It can help us operate more safely.

And, when we measure and implement it properly, it can reduce the real cost of delivering reliable technology services.

---

## Closing: The Future DBA Is Not Replaced. The Future DBA Is Amplified.

Let me leave you with one final thought.

When I look at the future of enterprise database operations, I don't imagine a data center without DBAs.

I imagine a data center where DBAs no longer spend half the night searching for the information they need to make a good decision.

Where performance problems are investigated before they become major incidents.

Where an alert arrives with context rather than confusion.

Where deployment risks are examined before a change reaches production.

Where disaster recovery is practiced, measured, documented, and improved continuously.

And where the best engineers have more time to create business value instead of endlessly repairing yesterday's problems.

**SQL Server remains our data engine. SSMS remains an important professional workbench. GitHub Copilot becomes an intelligent engineering assistant. And the DBA remains the person accountable for getting the decision right.**

That's the future I would invest in.

Because the goal isn't to build an IT department that works harder.

**It's to build an IT organization that thinks faster, acts more safely, spends more intelligently, and delivers greater business value.**

And if we do all of that successfully, perhaps our best database engineers can finally enjoy a full night's sleep.

Thank you.

---

### Technical References and Editorial Notes

This article is an executive perspective, not a report of a documented deployment or independently audited financial outcome. The opening incident and financial calculation are illustrative. All proposed improvements should be validated against an organization's own systems and operating metrics.

Recommended primary references:

- [[GitHub Copilot in SQL Server Management Studio — Microsoft Learn](https://learn.microsoft.com/en-us/ssms/github-copilot/get-started)](https://learn.microsoft.com/en-us/ssms/github-copilot/get-started)
- [[Copilot Chat in SSMS — Microsoft Learn](https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-chat)](https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-chat)
- [[GitHub Copilot Best Practices in SSMS — Microsoft Learn](https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-best-practices)](https://learn.microsoft.com/en-us/ssms/copilot/copilot-in-ssms-best-practices)
- [[Monitor Performance with Query Store — Microsoft Learn](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- [[Always On Availability Groups — Microsoft Learn](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server)](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server)
- [[GitHub Copilot Content Exclusion and Limitations — GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion)](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion)