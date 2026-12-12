# AZ-305 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Azure Solutions Architect Expert (AZ-305)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AZ-305 practice questions](https://www.savemycert.com/practice/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide) on SaveMyCert.

## Question 1

*Design identity, governance, and monitoring solutions*

**Contoso runs workloads in East US and West Europe under a single Microsoft Entra tenant. It has no data residency requirement, and one central operations team monitors everything. Contoso wants the simplest log design, with cross-resource queries that need no extra syntax and the best chance of reaching a commitment tier discount. What should you recommend?** Choose one.

- **a.** One Log Analytics workspace in each Azure region that hosts resources
- **b.** One Log Analytics workspace in each subscription that hosts resources
- **c.** A single Log Analytics workspace for all regions and resources
- **d.** One Log Analytics workspace for each application's resource group

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Per-region workspaces only pay off for residency or significant bandwidth costs; here they split ingestion across tiers and complicate queries.
- **b** ❌ Workspaces per subscription are justified for split billing, which isn't a requirement; they fragment the data and the commitment tier.
- **c** ✅ With no residency, tenant or ownership split, Microsoft recommends one workspace: simplest to manage and query, and all ingestion counts towards one commitment tier.
- **d** ❌ Per-application workspaces add management overhead and need cross-workspace queries; nothing in the requirements calls for that isolation.

**The concept.** Start a Log Analytics design with a single workspace and add workspaces only when a criterion forces it.

**Why this is correct.** Microsoft's workspace design guidance says to start with one workspace and add more only for specific criteria such as data residency, separate Microsoft Entra tenants, data ownership, split billing or different retention for the same table. None of those applies here. One workspace also pools all ingestion, which is how a commitment tier discount is reached. Per-region, per-subscription and per-application workspaces all add complexity without meeting a stated need.

**How to reason it out**

1. List the criteria that force extra workspaces: residency, tenants, ownership, billing, retention.
2. Check the stem: one tenant, no residency need, one team.
3. With no forcing criterion, keep one workspace so queries and commitment tiers stay simple.

> **Exam tip:** No residency, tenant or ownership split? Recommend one Log Analytics workspace.

</details>

📖 Learn this topic: [AZ-305 Logging and Monitoring Design: Log Analytics Workspaces, Log Routing, Alerts and Azure Monitor](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-logging-and-monitoring-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 2

*Design identity, governance, and monitoring solutions*

**Fabrikam has a European subsidiary and a US subsidiary in one Microsoft Entra tenant. Regulators require the European subsidiary's log data to be stored in the EU, and the US subsidiary's log data to be stored in the United States. Both subsidiaries share a central operations team. You need to meet the requirements with the fewest Log Analytics workspaces. What should you recommend?** Choose one.

- **a.** Separate Log Analytics workspaces per subscription, each in its region
- **b.** One workspace in a US region, replicated to a secondary region in the EU
- **c.** One workspace in an EU region, with table-level RBAC for each subsidiary
- **d.** Two Log Analytics workspaces, one in an EU region and one in a US region

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Subscriptions aren't tied to a region, and per-subscription workspaces could exceed two without guaranteeing residency.
- **b** ❌ Replication copies data to a secondary region in the same region group, and the primary still stores EU data in the US.
- **c** ❌ Table-level RBAC controls who can read data, not where it is stored; the US data would be stored in the EU.
- **d** ✅ Each workspace stores its data in its own region, so two residency rules in two geographies need exactly two workspaces.

**The concept.** Each Log Analytics workspace resides in one Azure region; residency rules for different geographies require a workspace per geography.

**Why this is correct.** A workspace stores its data in the region where it is created. Two residency rules (EU data in the EU, US data in the US) therefore need two workspaces, and nothing else forces more. Access control such as table-level RBAC limits who can read data but does not change where it is stored. Workspace replication keeps the primary copy in the primary region and only replicates within a region group, so it can't satisfy both rules with one workspace.

**How to reason it out**

1. Identify every residency rule and its geography.
2. Remember that a workspace's data lives in its region; access controls don't move it.
3. Create one workspace per required geography and no more.

> **Exam tip:** Data residency in two geographies = two workspaces; RBAC never changes where data is stored.

</details>

📖 Learn this topic: [AZ-305 Logging and Monitoring Design: Log Analytics Workspaces, Log Routing, Alerts and Azure Monitor](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-logging-and-monitoring-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 3

*Design identity, governance, and monitoring solutions*

**A company sends logs from all subscriptions to one Log Analytics workspace. Application teams already hold the Reader role on their own resource groups and must be able to query the logs of those resources only. The central operations team needs every log in the workspace. You need to minimize administrative effort. What should you recommend for the application teams?** Choose one.

- **a.** Keep the 'Use resource or workspace permissions' mode and rely on their resource access
- **b.** Set 'Require workspace permissions' and give each team Log Analytics Reader on the workspace
- **c.** Create a separate Log Analytics workspace for each team and point its resources at it
- **d.** Assign each team a custom role with table-level read on the tables their resources write to

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ In this default mode, a user with read access to a resource can query that resource's logs in resource context, with no workspace role to manage.
- **b** ❌ Log Analytics Reader on the workspace exposes every table and every resource's data, which breaks the 'their resources only' requirement.
- **c** ❌ Separate workspaces would work but add the most administrative effort and split the operations team's view.
- **d** ❌ Table-level RBAC is per table, not per resource; teams would see other teams' rows in the same tables.

**The concept.** Resource-context RBAC lets users query the logs of resources they can read, without explicit workspace permissions.

**Why this is correct.** With the access control mode 'Use resource or workspace permissions' (the default), a user who has read access to an Azure resource inherits access to that resource's data in the workspace when querying in resource context. The application teams already have Reader, so nothing new needs to be assigned, while the operations team gets workspace-level access. 'Require workspace permissions' with Log Analytics Reader exposes all data. Table-level RBAC can't separate rows from different resources in the same table, and per-team workspaces add effort.

**How to reason it out**

1. Note that the boundary is 'their resources', not 'certain tables'.
2. Resource-context RBAC follows the user's existing permissions on resources.
3. Keep the default access mode so those permissions apply, and grant workspace access only to the central team.

> **Exam tip:** 'Only the logs of my resources' = resource-context RBAC in the default access mode.

</details>

📖 Learn this topic: [AZ-305 Logging and Monitoring Design: Log Analytics Workspaces, Log Routing, Alerts and Azure Monitor](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-logging-and-monitoring-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 4

*Design identity, governance, and monitoring solutions*

**Contoso has 8,000 users in an on-premises Active Directory forest and is moving its line-of-business apps to Microsoft Entra ID. Security requires that a user whose on-premises account is locked out, expired or outside its permitted sign-in hours is refused at the next cloud sign-in, with no delay. Contoso wants no servers in its perimeter network. Which sign-in method should you recommend?** Choose one.

- **a.** Federation with AD FS, with Web Application Proxy servers in the perimeter
- **b.** Microsoft Entra pass-through authentication with agents on internal servers
- **c.** Microsoft Entra password hash synchronization with a staging-mode server
- **d.** Microsoft Entra password hash synchronization with Seamless single sign-on

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ AD FS does enforce on-premises account states, but it needs Web Application Proxy servers in the perimeter network, which Contoso ruled out.
- **b** ✅ Pass-through authentication validates each password against on-premises AD at sign-in, so locked-out, expired and sign-in-hours states apply immediately; its agents make outbound connections only and sit on internal servers.
- **c** ❌ A staging-mode Connect server is a standby for synchronization; it doesn't change where passwords are validated, so account states still aren't enforced at sign-in.
- **d** ❌ Password hash sync validates in the cloud; locked-out and password-expired states aren't synced and a disabled state can take up to about 30 minutes, so the 'no delay' rule fails.

**The concept.** Pass-through authentication (PTA) checks credentials against on-premises Active Directory at every sign-in through outbound-only agents.

**Why this is correct.** The deciding requirements are immediate enforcement of on-premises account states (locked out, expired, sign-in hours) and no perimeter servers. PTA enforces those states at sign-in because the domain controller validates the password, and its lightweight agents run on internal servers with outbound access only. Password hash synchronization validates in the cloud and doesn't carry locked-out or expired states; AD FS meets the policy requirement but needs WAP servers in the perimeter.

**How to reason it out**

1. List the account states that must apply at sign-in: locked out, expired, sign-in hours.
2. Remember password hash sync validates in the cloud and lags or omits those states.
3. Choose between PTA and AD FS by infrastructure: AD FS needs perimeter proxies, PTA needs only internal agents.
4. Pick PTA, ideally with three agents for availability.

> **Exam tip:** On-premises account states enforced at every sign-in without a federation farm: pass-through authentication.

</details>

📖 Learn this topic: [AZ-305 Authentication and Authorization Design: Hybrid Sign-in, Conditional Access, External Identities, RBAC, PIM and Key Vault](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-identity-authentication-authorization-key-vault/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 5

*Design identity, governance, and monitoring solutions*

**Fabrikam is building Azure landing zones for 120 applications. Each application has development, test and production subscriptions. Internal applications need private connectivity rules, while internet-facing ones need web application firewall rules. The architects want each policy set assigned once and want an application to move between environments without being re-parented. What management group structure should you recommend?** Choose one.

- **a.** Corp and Online groups under a Landing zones group, with every environment's subscription placed in its archetype group
- **b.** One group per application under a Landing zones group, holding that application's development, test and production subscriptions
- **c.** Development, Test and Production groups under a Landing zones group, with Corp and Online groups nested beneath each
- **d.** Corp and Online groups under a Landing zones group, with Development, Test and Production groups nested beneath each

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Archetype groups carry the policies that differ (private vs internet-facing), and environments stay as subscriptions, so promotion never moves a subscription between groups.
- **b** ❌ 120 application groups produce 120 places to assign the same Corp or Online policies, the opposite of assigning each policy set once.
- **c** ❌ Nesting archetypes under each environment repeats every Corp and Online assignment three times, which breaks the 'assign once' requirement.
- **d** ❌ Environment groups under each archetype mean moving between environments re-parents subscriptions, and policy differences by environment rarely justify a group.

**The concept.** The Cloud Adoption Framework builds the management group hierarchy around archetypes that need different policy, not around environments or org charts.

**Why this is correct.** Management groups exist to apply policy and access at scale. The two policy sets that differ here are internal (Corp) versus internet-facing (Online), so those are the groups. Development, test and production differ mainly in access and cost, which are handled at subscription level; putting environments into the hierarchy either repeats the archetype assignments or forces a re-parent whenever a workload is promoted. Per-application groups are the org-chart anti-pattern and multiply assignments.

**How to reason it out**

1. List the policy sets that genuinely differ between workloads.
2. Make one management group per such archetype under Landing zones.
3. Keep environments as separate subscriptions inside the archetype group.
4. Check that no change of environment requires moving a subscription.

> **Exam tip:** Management groups follow policy archetypes (Corp, Online); environments are subscriptions, not groups.

</details>

📖 Learn this topic: [Azure Governance Design for AZ-305: Management Groups, Subscriptions, Tagging, Azure Policy and Identity Governance](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-azure-governance-management-groups-policy/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 6

*Design identity, governance, and monitoring solutions*

**A security team and an operations team share one Log Analytics workspace to reach a commitment tier. Resource owners must keep querying the logs of their own resources without workspace roles. Internal auditors must be able to read only the SigninLogs and AuditLogs tables across the whole workspace, and no other table. You need to keep a single copy of the data. Which TWO actions should you recommend? (Select TWO.)** Choose 2.

- **a.** Change the access mode to 'Require workspace permissions'
- **b.** Grant the auditors read on the workspace with Log Analytics Reader
- **c.** Grant the auditors table-level read on SigninLogs and AuditLogs
- **d.** Route SigninLogs and AuditLogs to a second workspace for auditors
- **e.** Leave the access mode at 'Use resource or workspace permissions'

<details>
<summary>Show answer and explanation</summary>

**Answer: c, e**

- **a** ❌ This mode removes resource-context access, so resource owners would lose their logs unless they got workspace roles.
- **b** ❌ Log Analytics Reader at workspace scope reads every table, which breaks the 'no other table' requirement.
- **c** ✅ Table-level RBAC grants read on specific tables across the workspace, which is exactly the auditors' scope.
- **d** ❌ A second destination duplicates the sign-in and audit data and its cost, which breaks the single-copy requirement.
- **e** ✅ This mode keeps resource-context access working, so resource owners query their own resources' logs without workspace roles.

**The concept.** Resource-context RBAC and table-level RBAC combine in one workspace to give different groups different slices of data.

**Why this is correct.** Two different access needs are combined in one workspace. Resource owners need resource-context access, which only works while the access control mode is 'Use resource or workspace permissions'. Auditors need two named tables across all resources, which is what table-level RBAC grants. Switching to 'Require workspace permissions' breaks the resource owners, Log Analytics Reader over-grants the auditors, and a second workspace duplicates data the stem says to keep once.

**How to reason it out**

1. Separate the two access needs: per-resource for owners, per-table for auditors.
2. Per-resource access needs the default access mode, so keep it.
3. Per-table access across the workspace is table-level RBAC.
4. Reject options that over-grant or duplicate data.

> **Exam tip:** Per-resource access = resource-context RBAC; per-table access = table-level RBAC; both work in one workspace.

</details>

📖 Learn this topic: [AZ-305 Logging and Monitoring Design: Log Analytics Workspaces, Log Routing, Alerts and Azure Monitor](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-logging-and-monitoring-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 7

*Design data storage solutions*

**Tailwind Traders is moving an on-premises SQL Server instance that hosts three databases to Azure. Stored procedures join tables across the three databases by using three-part names, and nightly maintenance runs as SQL Server Agent jobs. The company wants a PaaS service so that Microsoft handles patching and backups, and it doesn't want to rewrite the jobs. What should you recommend?** Choose one.

- **a.** Azure SQL Database with the three databases in one elastic pool
- **b.** Azure SQL Managed Instance with all three databases on one instance
- **c.** SQL Server on Azure Virtual Machines with automated patching
- **d.** Azure SQL Database with the three databases as single databases

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Databases in an elastic pool share resources but remain separate Azure SQL databases: still no SQL Server Agent and no cross-database queries.
- **b** ✅ Managed Instance supports SQL Server Agent and cross-database queries between databases on the same instance, and it is PaaS, so patching and backups are managed for you.
- **c** ❌ A VM runs everything unchanged, but it is IaaS: you still manage the OS and SQL Server, which the PaaS requirement rules out.
- **d** ❌ Azure SQL Database has no SQL Server Agent and doesn't support three-part-name cross-database queries, so the jobs and procedures would need rewriting.

**The concept.** Azure SQL Managed Instance is the PaaS option for workloads that need instance-scoped SQL Server features.

**Why this is correct.** SQL Server Agent jobs and cross-database queries are instance-level features. Azure SQL Managed Instance supports both, so the jobs and stored procedures move unchanged, while Microsoft runs patching and automated backups. Azure SQL Database (single or pooled) offers elastic jobs and elastic query as partial substitutes, which means rewriting. SQL Server on a VM supports everything but leaves OS and SQL Server management with the customer.

**How to reason it out**

1. List the SQL Server features the workload depends on (Agent jobs, cross-database queries).
2. Remove options that lack them: Azure SQL Database single and pooled databases.
3. Between the remaining options, apply the PaaS requirement: Managed Instance over a VM.

> **Exam tip:** Agent jobs or cross-database queries plus PaaS = Azure SQL Managed Instance.

</details>

📖 Learn this topic: [AZ-305 Relational Data Storage Design: Azure SQL Database, Managed Instance, Tiers, Scaling and Data Protection](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-azure-sql-relational-data-storage-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 8

*Design data storage solutions*

**Woodgrove Bank runs a line-of-business database on SQL Server 2019. The application depends on SQL Server Agent jobs, email sent with sp_send_dbmail through Database Mail, and a CLR assembly that the vendor supplies as a compiled binary and that is created from binary. Woodgrove wants to move the database to Azure without changing any of these components. Which TWO services meet the requirement? Each correct answer presents a complete solution. (Select TWO.)** Choose 2.

- **a.** Azure SQL Database Business Critical on a logical server
- **b.** SQL Server Enterprise on an Azure virtual machine
- **c.** Azure SQL Managed Instance in the General Purpose tier
- **d.** Azure SQL Database elastic pool on a logical server
- **e.** Azure SQL Database Hyperscale on a logical server

<details>
<summary>Show answer and explanation</summary>

**Answer: b, c**

- **a** ❌ Business Critical adds performance and replicas, but Azure SQL Database still lacks SQL Server Agent, Database Mail and CLR.
- **b** ✅ A SQL Server VM runs the same engine as on-premises, so Agent, Database Mail and CLR all work as they do today.
- **c** ✅ Managed Instance supports SQL Server Agent jobs, Database Mail (sp_send_dbmail) and CLR assemblies created FROM BINARY, so the components move unchanged.
- **d** ❌ Pooling databases changes only resource sharing; the engine features missing from Azure SQL Database stay missing.
- **e** ❌ Hyperscale scales storage and compute, but it is still Azure SQL Database: no SQL Server Agent, Database Mail or CLR.

**The concept.** Feature compatibility, not tier, decides between Azure SQL Database, Managed Instance and SQL Server on VMs.

**Why this is correct.** SQL Server Agent jobs, Database Mail and CLR assemblies created from binary are supported by Azure SQL Managed Instance and, naturally, by SQL Server running on an Azure VM. Azure SQL Database doesn't support any of the three in any service tier or deployment option; Hyperscale, Business Critical and elastic pools change performance, size and cost, not engine surface area. So exactly the Managed Instance and VM options each present a complete solution.

**How to reason it out**

1. Identify the engine features the application can't live without.
2. Check them against Azure SQL Database: none of them is supported, whatever the tier.
3. Keep every service that supports all three: Managed Instance and SQL Server on a VM.

> **Exam tip:** Changing the Azure SQL Database tier never adds SQL Server Agent, Database Mail or CLR.

</details>

📖 Learn this topic: [AZ-305 Relational Data Storage Design: Azure SQL Database, Managed Instance, Tiers, Scaling and Data Protection](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-azure-sql-relational-data-storage-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 9

*Design data storage solutions*

**Fabrikam is building a product catalogue. Each product is a JSON document whose attributes vary by category, and the app filters on many different attributes. Shoppers in three Azure regions need single-digit millisecond reads, and the team wants every property indexed without defining a schema up front. What should you recommend?** Choose one.

- **a.** Azure Database for PostgreSQL flexible server with JSONB product columns
- **b.** Azure Blob Storage with one JSON blob per product and blob index tags
- **c.** Azure Cosmos DB for NoSQL with the account replicated to all three regions
- **d.** Azure Table storage in a storage account configured for RA-GZRS replication

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ JSONB can store varied documents, but you design indexes yourself and read replicas in other regions are a relational add-on, not automatic indexing with turnkey multi-region reads.
- **b** ❌ Blobs can hold the documents, but index tags are a small set of key-value pairs, not a query engine over every attribute with millisecond reads in each region.
- **c** ✅ Cosmos DB for NoSQL is schema-agnostic, indexes every property automatically and replicates the account to any regions you add, giving low-latency local reads.
- **d** ❌ Table storage indexes only PartitionKey and RowKey, so filters on other attributes scan; RA-GZRS gives one read-only secondary region, not three read regions.

**The concept.** Semi-structured documents with varying shapes, queried on many properties and read in several regions, fit Azure Cosmos DB for NoSQL.

**Why this is correct.** Cosmos DB for NoSQL stores JSON items without a fixed schema and, by default, indexes every property, so new attributes are queryable without schema work. Adding regions to the account replicates data so each region serves local reads at low latency. Table storage only indexes its two keys; blob index tags are not a document query engine; PostgreSQL with JSONB works but needs hand-built indexes and has no turnkey multi-region distribution.

**How to reason it out**

1. Note the data shape: JSON documents whose attributes vary.
2. Note the query need: filters on many attributes with no schema work.
3. Note the latency and geography: low-latency reads in three regions.
4. Pick the store that indexes everything automatically and replicates to any region: Cosmos DB for NoSQL.

> **Exam tip:** Varying JSON + query any property + several regions = Cosmos DB for NoSQL.

</details>

📖 Learn this topic: [AZ-305 Semi-Structured and Unstructured Storage Design: Cosmos DB, Blob Storage, Azure Files and Data Protection](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-semi-structured-unstructured-storage/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 10

*Design data storage solutions*

**Fabrikam runs SQL Server 2019 in its own datacenter behind a firewall that allows no inbound connections from the internet. A new Azure Data Factory pipeline must copy several tables from that server to Azure Data Lake Storage every night. Which integration runtime should you recommend for the copy?** Choose one.

- **a.** An Azure-SSIS integration runtime provisioned in the same region as the lake
- **b.** A self-hosted integration runtime installed on a server on the corporate network
- **c.** An Azure integration runtime set to autoresolve its region from the sink store
- **d.** An Azure integration runtime deployed inside a Data Factory managed virtual network

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The Azure-SSIS IR exists to execute SSIS packages; the requirement is a Copy activity, and it would still need a virtual network link to reach the datacenter.
- **b** ✅ A self-hosted IR runs inside the private network and makes only outbound HTTPS connections to the service, so it can reach the server without any inbound firewall rule.
- **c** ❌ The Azure IR runs in Azure and needs line of sight to a public endpoint; it can't reach a server behind a firewall that blocks inbound traffic.
- **d** ❌ A managed virtual network gives private endpoints to Azure PaaS stores; it has no path into an on-premises datacenter.

**The concept.** Data in a private network is reached by a self-hosted integration runtime.

**Why this is correct.** A self-hosted integration runtime is installed on a Windows machine inside the private network. It pulls work from the service and makes only outbound HTTPS connections, so no inbound port is opened. Copy activities between a cloud store and a private-network store run on it. The Azure IR, with or without a managed virtual network, runs in Azure and can only reach endpoints Azure can see; the Azure-SSIS IR runs SSIS packages rather than Copy activities.

**How to reason it out**

1. Locate the source: an on-premises server with no inbound access.
2. Ask which runtime runs inside that network: only the self-hosted IR.
3. Confirm it needs outbound connectivity only, which the firewall allows.

> **Exam tip:** On-premises or private-network source? Use a self-hosted integration runtime.

</details>

📖 Learn this topic: [AZ-305 Data Integration and Analysis Design: Data Factory, Data Lake, Databricks, Synapse, Fabric and Stream Analytics](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-data-integration-and-analysis/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 11

*Design business continuity solutions*

**Fabrikam runs a claims-processing application on six Azure VMs in East US 2. If the region becomes unavailable, the application must be running in Central US within two hours, and no more than a few minutes of data written to the VM disks may be lost. Daily backups already exist for compliance. What should you add to meet the recovery objectives?** Choose one.

- **a.** Back up the VMs to a geo-redundant vault and use Cross Region Restore into Central US
- **b.** Back up the VMs at four-hour intervals with an Azure Backup Enhanced policy
- **c.** Spread the VMs across availability zones and add zone-to-zone Site Recovery
- **d.** Replicate the VMs to Central US with Azure Site Recovery

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Cross Region Restore lets you restore in the paired region, but recovery points are only as recent as the last backup (hours), and restoring six VMs from a vault takes far longer than a failover.
- **b** ❌ An Enhanced policy reduces the RPO of backups to four hours at best, which is far more than a few minutes, and the restore stays in the same region.
- **c** ❌ Zones, and zone-to-zone Site Recovery, protect against a datacenter failure inside East US 2; neither helps when the whole region is unavailable.
- **d** ✅ Site Recovery replicates disk changes continuously and creates crash-consistent recovery points every five minutes, so a failover meets an RPO of minutes and an RTO measured in the time it takes to start the VMs.

**The concept.** Disaster recovery (replication and failover) and backup (point-in-time copies) meet very different recovery objectives.

**Why this is correct.** An RPO of minutes and a cross-region RTO of hours call for replication, not backup. Azure Site Recovery continuously replicates VM disks to the target region and creates crash-consistent recovery points every five minutes; failing over starts the replicated VMs in Central US. Backups, even with Cross Region Restore or an Enhanced policy, are periodic, so their RPO is hours, and restoring from a vault is slower. Zones address a different failure scope.

**How to reason it out**

1. Read the RPO and RTO together with the failure scope: a whole region.
2. Rule out zone-based options, which only survive a datacenter failure.
3. Compare backup RPO (hours) with replication RPO (minutes).
4. Choose replication with failover to the target region.

> **Exam tip:** RPO of minutes across regions = Azure Site Recovery; backup alone gives an RPO of hours.

</details>

📖 Learn this topic: [AZ-305 Backup and Disaster Recovery Design: Site Recovery, Azure Backup, Database and Storage Recovery](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-backup-and-disaster-recovery-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 12

*Design business continuity solutions*

**A retailer's order system runs on Azure VMs. The design must let the system run in a second region within an hour of a regional outage with minimal data loss. It must also let operators recover the VMs to their state from up to 90 days ago if ransomware corrupts the data and the corruption goes unnoticed for weeks. Which two components should you recommend? (Select TWO.)** Choose 2.

- **a.** Site Recovery replication to the second region with 90-day point retention
- **b.** A geo-redundant vault with Cross Region Restore to the second region
- **c.** Azure Site Recovery replication of the VMs to the second region
- **d.** Azure Backup of the VMs with a 90-day retention policy
- **e.** Zone-redundant storage for the Azure managed disks of the VMs

<details>
<summary>Show answer and explanation</summary>

**Answer: c, d**

- **a** ❌ Site Recovery keeps recovery points for a short window measured in days, so it can't reach back 90 days; it's built for failover, not long-term history.
- **b** ❌ Backups restored in the paired region have an RPO of hours and a slower RTO, so the one-hour, minimal-loss requirement isn't met without replication.
- **c** ✅ Replication with failover meets the one-hour RTO and minimal data loss for a regional outage.
- **d** ✅ Backup keeps point-in-time recovery points for as long as the policy says, so a copy from before the corruption still exists weeks later.
- **e** ❌ ZRS disks survive a zone failure, but they replicate corruption instantly and give neither cross-region failover nor older copies.

**The concept.** Replication and backup are complementary: one gives fast failover, the other gives history.

**Why this is correct.** Site Recovery replicates every change, so it also replicates corruption, and it keeps recovery points only for a short window. That makes it right for the regional outage requirement and wrong for recovering a state from weeks ago. Azure Backup keeps recovery points for the retention you configure, which meets the 90-day requirement but can't meet a one-hour RTO with minimal data loss in another region. A design that needs both objectives uses both services.

**How to reason it out**

1. Split the scenario into two failure types: region loss and data corruption.
2. Match region loss with low RPO/RTO to replication with failover.
3. Match late-detected corruption to long-retention backup recovery points.
4. Reject options that try to stretch one service to cover both.

> **Exam tip:** Site Recovery for failover, Azure Backup for history: replication also copies the corruption.

</details>

📖 Learn this topic: [AZ-305 Backup and Disaster Recovery Design: Site Recovery, Azure Backup, Database and Storage Recovery](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-backup-and-disaster-recovery-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 13

*Design business continuity solutions*

**Contoso runs a stateless order-entry web app on two Windows VMs in East US 2, a region with availability zones. The business requires the app to keep serving users if one entire datacenter in the region goes offline. Contoso wants to keep using VMs. What should you recommend?** Choose one.

- **a.** Place the two VMs in one availability set with two fault domains behind a zone-redundant Standard Load Balancer
- **b.** Deploy the VMs to different availability zones behind a zone-redundant Standard Load Balancer
- **c.** Deploy the two VMs to the same availability zone behind a Standard Load Balancer
- **d.** Place the two VMs in one proximity placement group behind a Standard Load Balancer

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ An availability set spreads VMs across racks (fault domains) inside one datacenter; it doesn't survive the loss of that datacenter.
- **b** ✅ Zones are physically separate datacenter groups, so a VM in a surviving zone keeps serving through a zone-redundant frontend.
- **c** ❌ Both VMs share one zone, so the outage of that zone takes the whole app down.
- **d** ❌ A proximity placement group keeps VMs physically close for low latency, which concentrates rather than spreads the failure risk.

**The concept.** Availability zones protect VMs from datacenter-level failure; availability sets protect only within a datacenter.

**Why this is correct.** An availability zone is a separate group of datacenters with independent power, cooling and networking. Spreading VMs across zones and fronting them with a zone-redundant Standard Load Balancer means losing one datacenter removes only the VM in that zone. An availability set distributes VMs across fault and update domains inside one datacenter, which handles rack and host-maintenance failures but not a datacenter outage. A proximity placement group is a latency feature, and a single zone is a single failure domain.

**How to reason it out**

1. Identify the failure to survive: an entire datacenter.
2. Match it to the isolation boundary: availability zones, not fault domains.
3. Add a zone-redundant load balancer so traffic reaches the surviving zone.

> **Exam tip:** Datacenter failure means zones; rack failure means availability sets.

</details>

📖 Learn this topic: [AZ-305 High Availability Design: Availability Zones, Scale Sets, App Service, AKS, Azure SQL, Cosmos DB and Storage](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-high-availability-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 14

*Design business continuity solutions*

**Auditors require Contoso to prove twice a year that its Site Recovery-protected application VMs can start in the recovery region. The drill must not interrupt replication, must not affect the production VMs and must not let the recovered VMs communicate with the production network. What should you recommend?** Choose one.

- **a.** Restore the latest backup to the recovery region with Cross Region Restore
- **b.** Run a test failover to the virtual network used for production failover
- **c.** Run a test failover to an isolated virtual network in the recovery region
- **d.** Run a failover to the recovery region and then re-protect and fail back

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This proves backups can be restored, not that the Site Recovery configuration fails over, which is what the auditors asked about.
- **b** ❌ Using the production failover network risks IP and name conflicts with the live environment; Microsoft recommends an isolated network for drills.
- **c** ✅ A test failover creates VMs from a recovery point in a network you choose while replication continues, so production is untouched and an isolated VNet keeps the copies off the production network.
- **d** ❌ A real failover moves the workload: replication stops in its current direction and production is affected until you fail back.

**The concept.** Site Recovery DR drills use test failover.

**Why this is correct.** A test failover starts VMs in the target region from a chosen recovery point without stopping replication and without touching the source VMs. Microsoft recommends pointing it at a network isolated from production so the copies can't conflict with live systems; you clean up the test failover afterwards. A real failover interrupts the source, and a backup restore tests a different mechanism.

**How to reason it out**

1. Identify that the requirement is a drill, not a real recovery.
2. Choose the Site Recovery operation that leaves replication running.
3. Pick a target network that is isolated from production.
4. Clean up the test VMs when the drill is complete.

> **Exam tip:** DR drill with no impact on production = test failover into an isolated VNet.

</details>

📖 Learn this topic: [AZ-305 Backup and Disaster Recovery Design: Site Recovery, Azure Backup, Database and Storage Recovery](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-backup-and-disaster-recovery-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 15

*Design infrastructure solutions*

**Tailwind Traders is moving a vendor inventory application to Azure. The installer adds a Windows service, writes to the registry, and needs a third-party backup agent on the operating system. The vendor will not repackage it. Which compute option should you recommend?** Choose one.

- **a.** An Azure App Service web app hosted on a Windows plan
- **b.** An Azure Functions app hosted on the Premium hosting plan
- **c.** A Windows container image hosted in Azure Container Apps
- **d.** Azure virtual machines running a Windows Server image

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ App Service is a managed sandbox for web code; you can't install Windows services or OS agents on its workers.
- **b** ❌ Functions runs your function code; it gives no access to install services or agents on the host OS.
- **c** ❌ Container Apps runs Linux containers only, and the vendor won't repackage the app into an image anyway.
- **d** ✅ VMs give full control of the guest OS, so the Windows service, registry writes and backup agent install as they do on premises.

**The concept.** Software that needs the operating system itself points to IaaS virtual machines.

**Why this is correct.** The deciding requirements are OS-level changes: a Windows service, registry writes and an installed agent, with no option to repackage. Only infrastructure as a service gives you the guest operating system. App Service and Functions are platform services that hide the OS, and Container Apps would need a container image (Linux only) that the vendor refuses to build.

**How to reason it out**

1. List what the software needs from the host: service install, registry, agents.
2. Rule out platform services that hide the operating system.
3. Rule out containers because the app can't be repackaged.
4. Choose virtual machines.

> **Exam tip:** Needs to install things on the OS and can't change? Use virtual machines.

</details>

📖 Learn this topic: [AZ-305 Compute Design: Virtual Machines, Scale Sets, Containers, Functions and Azure Batch](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-compute-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 16

*Design infrastructure solutions*

**A development team is building a .NET web API that must scale out automatically and support staged releases with a warm swap into production. The team deploys code from a pipeline and has no experience building or securing container images. You need to minimize administrative effort. Which compute option should you recommend?** Choose one.

- **a.** Azure App Service on a Premium v3 plan with deployment slots
- **b.** Azure Kubernetes Service with a blue-green deployment pipeline
- **c.** Virtual Machine Scale Sets with autoscale and a rolling upgrade
- **d.** Azure Container Apps with revisions and traffic splitting

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ App Service hosts code directly, autoscales, and deployment slots give a warmed-up swap into production with nothing to patch.
- **b** ❌ AKS can do blue-green releases, but the team would need to build images and run a cluster, which is the most administration.
- **c** ❌ Scale sets autoscale, but the team would patch and configure every VM and build its own swap mechanism.
- **d** ❌ Revisions give staged releases, but Container Apps deploys container images, which the team has no experience building.

**The concept.** Code-based web apps that need slots and autoscale with the least effort belong on App Service.

**Why this is correct.** App Service runs web code without containers, scales out with autoscale rules, and its deployment slots let a release warm up in a staging slot before a swap. Container Apps and AKS both meet the release requirement, but both deploy container images, which the team can't build yet, and AKS adds a cluster to operate. Scale sets leave OS patching and the release mechanism to the team.

**How to reason it out**

1. Note the deployment unit: code, not containers.
2. Note the release need: staged release with a warm swap.
3. Weigh administration: platform service beats cluster or VMs.
4. Choose App Service with deployment slots.

> **Exam tip:** Web code plus staging slots and least effort: App Service.

</details>

📖 Learn this topic: [AZ-305 Compute Design: Virtual Machines, Scale Sets, Containers, Functions and Azure Batch](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-compute-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 17

*Design infrastructure solutions*

**Fabrikam's connected-car platform receives a status reading from every one of 50,000 vehicles each second. Three teams (fraud detection, dashboards and a data science group) each need to read the full stream at their own pace, and the data science group sometimes re-reads the previous day's readings. What should you recommend for ingestion?** Choose one.

- **a.** Azure Queue Storage with a separate queue for each team
- **b.** Azure Event Grid custom topics with one subscription per team
- **c.** Azure Event Hubs with one consumer group per team
- **d.** Azure Service Bus topics with one subscription per team

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Each queue is read once and messages are deleted after processing, so there is no replay, and the producer would have to write every reading three times.
- **b** ❌ Event Grid pushes discrete events to handlers and doesn't keep a stream that consumers can replay.
- **c** ✅ Event Hubs is built for high-volume telemetry; each consumer group reads the whole stream independently and can rewind to an earlier offset within the retention period.
- **d** ❌ Service Bus is a transactional broker: each message is removed once settled, so re-reading yesterday's data isn't possible, and it isn't sized for this event rate.

**The concept.** Event Hubs is the streaming option: partitioned, retained, and read independently by consumer groups.

**Why this is correct.** The deciding facts are very high event volume, several independent readers and replay. Event Hubs keeps events for its retention period and lets each consumer group track its own position, so a reader can go back in time. Service Bus and Queue Storage delete messages once they are processed, and Event Grid delivers events once to each subscriber without keeping a replayable log.

**How to reason it out**

1. Notice the shape: a continuous stream of telemetry, not business commands.
2. Several readers need the whole stream independently: consumer groups.
3. Replay needs a retained log: Event Hubs keeps events, brokers delete them.
4. Recommend Event Hubs.

> **Exam tip:** Stream of telemetry, many readers, replay: Event Hubs. Commands that must be processed once: Service Bus.

</details>

📖 Learn this topic: [AZ-305 Application Architecture: Messaging, Events, APIs, Caching, Configuration and Deployment](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-application-architecture-messaging-caching-apis/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 18

*Design infrastructure solutions*

**Fabrikam runs a stable order-tracking application on six Windows Server virtual machines. The datacenter lease ends in four months, the operations team has little Azure experience, and the business has no plans to change the application for at least two years. Which Cloud Adoption Framework migration strategy should you recommend?** Choose one.

- **a.** Rehost the servers as Azure virtual machines
- **b.** Refactor the code to use Azure SDKs on new virtual machines
- **c.** Replatform the app from its servers onto Azure App Service
- **d.** Rearchitect the app into microservices on AKS

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A like-for-like move fits a stable, Azure-compatible workload with a hard deadline, no modernization plans and a team that is new to Azure.
- **b** ❌ Refactoring changes code to reduce technical debt; nothing in the scenario asks for code changes.
- **c** ❌ Replatforming adds code and packaging work that the deadline and the team's limited Azure experience don't leave room for.
- **d** ❌ Rearchitecting is for workloads whose architecture blocks business goals, and it's far too slow for a four-month exit.

**The concept.** Rehost moves a workload like-for-like with minimal change.

**Why this is correct.** The Cloud Adoption Framework lists the indicators for rehost: the workload is stable and compatible with Azure, there's no near-term need to modernize (Microsoft says to confirm it won't need modernizing within two years), and the team lacks Azure experience. A datacenter deadline makes speed matter too. Replatform, refactor and rearchitect all add change and time that nothing in the scenario requires.

**How to reason it out**

1. Note the drivers: deadline, stable app, no modernization planned.
2. Note the team's limited Azure skills.
3. Match those indicators to the like-for-like strategy.
4. Rule out strategies that change code or architecture.

> **Exam tip:** Stable app, hard deadline, no plan to change it: rehost.

</details>

📖 Learn this topic: [AZ-305 Migration Design: Cloud Adoption Framework, Azure Catalyst, Database and Data Transfer](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-migration-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 19

*Design infrastructure solutions*

**A company is building a new virtual network for application VMs that have no public IP addresses. The VMs must download operating system updates from the internet, a partner must be able to allowlist the source addresses in advance, and no connection may be started into the VMs from the internet. What should you recommend?** Choose one.

- **a.** Put the VMs in the back-end pool of an internal Standard load balancer
- **b.** Keep the default outbound access that Azure gives VMs without IPs
- **c.** Assign a Standard public IP address to each virtual machine's NIC
- **d.** Attach an Azure NAT gateway with a public IP prefix to the subnets

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An internal load balancer has only a private frontend, so it provides no path to the internet at all.
- **b** ❌ Default outbound access uses addresses Microsoft owns and can change, so nothing can be allowlisted; Microsoft is retiring it and new virtual networks default to private subnets.
- **c** ❌ Instance public IPs do give known source addresses, but each VM gets its own inbound-addressable public endpoint that must be locked down with NSGs per VM, whereas a NAT gateway is outbound-only by design.
- **d** ✅ A NAT gateway gives every VM in the subnet outbound-only internet access from addresses you own, so the partner can allowlist the prefix and nothing can connect inward.

**The concept.** A NAT gateway is the recommended outbound-only internet path for private subnets.

**Why this is correct.** Azure NAT Gateway translates outbound flows from a subnet to one or more static public IP addresses or a public IP prefix that you own, and it accepts no unsolicited inbound connections. That meets all three requirements: internet updates, addresses known in advance, and nothing reachable from outside. Instance-level public IPs give each VM an inbound-addressable endpoint that has to be locked down VM by VM. Default outbound access is not under your control and is being retired. An internal load balancer has no public side.

**How to reason it out**

1. Note the need: outbound internet only, from VMs without public IPs.
2. Note the deciding constraint: source addresses must be known and stable.
3. Rule out anything that makes the VMs reachable inbound.
4. Choose a NAT gateway with a public IP prefix on the subnets.

> **Exam tip:** Private VMs that need outbound internet from known addresses: put a NAT gateway on the subnet.

</details>

📖 Learn this topic: [AZ-305 Network Design: Hybrid Connectivity, Private Endpoints, Firewalls and Load Balancing](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-network-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

## Question 20

*Design infrastructure solutions*

**An analytics team is moving an in-memory database to an Azure virtual machine. The workload uses little CPU but needs a high ratio of memory to vCPUs so the whole dataset stays in RAM. Which VM family should you recommend?** Choose one.

- **a.** Compute optimized F-series virtual machines
- **b.** Storage optimized L-series virtual machines
- **c.** Memory optimized E-series virtual machines
- **d.** Burstable B-series virtual machines

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ F-series sizes have a high CPU-to-memory ratio, the opposite of what an in-memory database needs.
- **b** ❌ L-series sizes are optimized for local NVMe throughput, not for holding a large dataset in memory.
- **c** ✅ E-series sizes are built for a high memory-to-core ratio, which suits in-memory databases and caches.
- **d** ❌ B-series sizes are for low average CPU with short bursts; they don't offer a high memory ratio for a large dataset.

**The concept.** VM families are chosen by the workload's resource ratio.

**Why this is correct.** Azure groups VM sizes by their resource shape. Memory optimized sizes (E-series, and M-series for the largest SAP HANA systems) give the most memory per vCPU, which is what an in-memory database needs. Compute optimized F-series favour CPU, B-series are burstable general-purpose sizes, and L-series favour fast local storage.

**How to reason it out**

1. Identify the bottleneck resource: memory.
2. Map it to the family that maximizes memory per vCPU.
3. Choose memory optimized E-series.

> **Exam tip:** High memory per core: E-series (M-series for the very largest).

</details>

📖 Learn this topic: [AZ-305 Compute Design: Virtual Machines, Scale Sets, Containers, Functions and Azure Batch](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-compute-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)

---

[← Back to the AZ-305 study guide](README.md)
