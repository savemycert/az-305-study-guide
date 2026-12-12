# AZ-305 Study Guide: Microsoft Certified: Azure Solutions Architect Expert

A free, open study guide for the **Microsoft Certified: Azure Solutions Architect Expert (AZ-305)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full free lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Design identity, governance, and monitoring solutions](#domain-1-design-identity-governance-and-monitoring-solutions)
  - [Domain 2: Design data storage solutions](#domain-2-design-data-storage-solutions)
  - [Domain 3: Design business continuity solutions](#domain-3-design-business-continuity-solutions)
  - [Domain 4: Design infrastructure solutions](#domain-4-design-infrastructure-solutions)
- [How to study for AZ-305](#how-to-study-for-az-305)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AZ-305 |
| Level | Professional |
| Questions | 40–60 |
| Time limit | 100 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Design identity, governance, and monitoring solutions](#domain-1-design-identity-governance-and-monitoring-solutions) | 28% | 3 |
| 2 | [Design data storage solutions](#domain-2-design-data-storage-solutions) | 22% | 3 |
| 3 | [Design business continuity solutions](#domain-3-design-business-continuity-solutions) | 17% | 2 |
| 4 | [Design infrastructure solutions](#domain-4-design-infrastructure-solutions) | 33% | 4 |

That is 4 domains and 12 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Design identity, governance, and monitoring solutions

**Weight: 28%.** Designing logging and monitoring (Azure Monitor, Log Analytics, log routing), authentication, identity management and authorization for Azure and on-premises resources, secrets, certificates and keys, and governance: management groups, subscriptions, resource groups, tagging, compliance and identity governance. Official weighting 25–30%.

- [ ] **Design solutions for logging and monitoring**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a logging solution; Recommend a solution for routing logs; Recommend a monitoring solution.
  - 📖 Lesson: [AZ-305 Logging and Monitoring Design: Log Analytics Workspaces, Log Routing, Alerts and Azure Monitor](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-logging-and-monitoring-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Start with one Log Analytics workspace; split only for residency, separate tenants, data ownership, split billing or different retention for the same table.
  - Must know: Resource-context access (the default mode) separates teams by resource; table-level access separates by table; granular RBAC with ABAC conditions separates rows, all with one copy of the data.
- [ ] **Design authentication and authorization solutions**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend an authentication solution; Recommend an identity management solution; Recommend a solution for authorizing access to Azure resources; Recommend a solution for authorizing access to on-premises resources; Recommend a solution to manage secrets, certificates, and keys.
  - 📖 Lesson: [AZ-305 Authentication and Authorization Design: Hybrid Sign-in, Conditional Access, External Identities, RBAC, PIM and Key Vault](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-identity-authentication-authorization-key-vault/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: PTA enforces on-premises lockout, expiry and sign-in hours at each sign-in with internal agents only; keep PHS on as well for leaked-credential detection and as the manual fallback if domain controllers go down.
  - Must know: Staged rollout moves groups of a federated domain to PHS, PTA or CBA without changing UPNs; converting the domain is all-or-nothing.
- [ ] **Design governance**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a structure for management groups, subscriptions, and resource groups, and a strategy for resource tagging; Recommend a solution for managing compliance; Recommend a solution for identity governance.
  - 📖 Lesson: [Azure Governance Design for AZ-305: Management Groups, Subscriptions, Tagging, Azure Policy and Identity Governance](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-azure-governance-management-groups-policy/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Assign policies and roles once at the highest management group where they are true; subscriptions added later inherit them.
  - Must know: Management groups follow policy archetypes (Platform, Corp, Online, Sandbox); environments are subscriptions, not management groups.

### Domain 2: Design data storage solutions

**Weight: 22%.** Choosing and sizing relational data stores (service and compute tiers, scalability, protection), semi-structured and unstructured storage that balances features, performance and cost, and data integration and analysis solutions. Official weighting 20–25%.

- [ ] **Design data storage solutions for relational data**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a solution for storing relational data; Recommend a database service tier and compute tier; Recommend a solution for database scalability; Recommend a solution for data protection.
  - 📖 Lesson: [AZ-305 Relational Data Storage Design: Azure SQL Database, Managed Instance, Tiers, Scaling and Data Protection](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-azure-sql-relational-data-storage-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: SQL Server Agent, cross-database queries, Database Mail or CLR plus a PaaS requirement point to Azure SQL Managed Instance; no Azure SQL Database tier adds them.
  - Must know: FILESTREAM, SSRS on the server, linked servers to non-SQL Server sources or a pinned engine version point to SQL Server on an Azure VM; compatibility level doesn't pin the engine.
- [ ] **Design data storage solutions for semi-structured and unstructured data**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a solution for storing semi-structured data; Recommend a solution for storing unstructured data; Recommend a data storage solution to balance features, performance, and costs; Recommend a data solution for protection and durability.
  - 📖 Lesson: [AZ-305 Semi-Structured and Unstructured Storage Design: Cosmos DB, Blob Storage, Azure Files and Data Protection](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-semi-structured-unstructured-storage/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Varying JSON queried on any property, in one or many regions, is Cosmos DB for NoSQL; key-only lookups in one region at the lowest cost are Azure Table storage.
  - Must know: Pick the Cosmos DB API from the existing code: Tables SDK apps move to the API for Table, CQL apps to the API for Apache Cassandra (no nodes); Managed Instance for Apache Cassandra still means choosing nodes.
- [ ] **Design data integration**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a solution for data integration; Recommend a solution for data analysis.
  - 📖 Lesson: [AZ-305 Data Integration and Analysis Design: Data Factory, Data Lake, Databricks, Synapse, Fabric and Stream Analytics](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-data-integration-and-analysis/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Copy activity moves data; mapping data flows transform it without code; Lookup, Web and Get Metadata are control activities for small results, not bulk movement.
  - Must know: On-premises or private-network sources need a self-hosted IR (outbound HTTPS only); private Azure stores with no VMs to manage need an Azure IR in a managed virtual network with managed private endpoints.

### Domain 3: Design business continuity solutions

**Weight: 17%.** Designing backup and disaster recovery that meet recovery objectives for Azure and hybrid workloads, compute, databases and unstructured data, and high availability for compute, relational data and semi-structured and unstructured data. Official weighting 15–20%.

- [ ] **Design solutions for backup and disaster recovery**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a recovery solution for Azure and hybrid workloads that meets recovery objectives; Recommend a backup and recovery solution for compute; Recommend a backup and recovery solution for databases; Recommend a backup and recovery solution for unstructured data.
  - 📖 Lesson: [AZ-305 Backup and Disaster Recovery Design: Site Recovery, Azure Backup, Database and Storage Recovery](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-backup-and-disaster-recovery-design/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: RPO is how much data you may lose, RTO is how fast you must run again; decide both per workload and per failure scope.
  - Must know: Site Recovery replicates for minutes-level RPO and failover; Azure Backup keeps history. Replication copies corruption, so ransomware recovery needs backup.
- [ ] **Design for high availability**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a high availability solution for compute; Recommend a high availability solution for relational data; Recommend a high availability solution for semi-structured and unstructured data.
  - 📖 Lesson: [AZ-305 High Availability Design: Availability Zones, Scale Sets, App Service, AKS, Azure SQL, Cosmos DB and Storage](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-high-availability-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Name the failure scope first: availability sets handle racks and maintenance, zones handle datacenters, and only a second region handles a region outage.
  - Must know: The least redundant component on the request path caps the whole workload; give every dependency the same failure isolation as the tier that calls it.

### Domain 4: Design infrastructure solutions

**Weight: 33%.** Designing compute (VMs, containers, serverless, batch), application architecture (messaging, events, APIs, caching, configuration, automated deployment), migrations with the Cloud Adoption Framework, and network connectivity, performance, security, load balancing and routing. Official weighting 30–35%.

- [ ] **Design compute solutions**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Specify components of a compute solution based on workload requirements; Recommend a virtual machine-based solution; Recommend a container-based solution; Recommend a serverless-based solution; Recommend a compute solution for batch processing.
  - 📖 Lesson: [AZ-305 Compute Design: Virtual Machines, Scale Sets, Containers, Functions and Azure Batch](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-compute-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Pick the most managed compute that meets every requirement: VMs only when you need the OS, App Service for web code, Container Apps for containers without Kubernetes, AKS when you need the Kubernetes API.
  - Must know: VM families follow resource shape: B burstable, D general purpose, E/M memory, F compute, L storage, N GPU, H-series HPC with InfiniBand for tightly coupled MPI.
- [ ] **Design an application architecture**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a messaging architecture; Recommend an event-driven architecture; Recommend a solution for API integration; Recommend a caching solution for applications; Recommend an application configuration management solution; Recommend an automated deployment solution for applications.
  - 📖 Lesson: [AZ-305 Application Architecture: Messaging, Events, APIs, Caching, Configuration and Deployment](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-application-architecture-messaging-caching-apis/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Business messages that must be processed once go to Service Bus; reactions to discrete events go to Event Grid; high-volume replayable streams go to Event Hubs; huge simple backlogs at lowest cost go to Queue Storage.
  - Must know: Service Bus sessions give ordered, exclusive handling per key; duplicate detection drops retried sends with the same MessageId; the dead-letter queue takes messages past the maximum delivery count; transactions make receive-and-forward atomic.
- [ ] **Design migrations**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Evaluate a migration solution that leverages the Microsoft Cloud Adoption Framework for Azure; Evaluate on-premises servers, data, and applications for migration; Recommend a solution for migrating workloads to infrastructure as a service (IaaS) and platform as a service (PaaS); Recommend a solution for migrating databases; Recommend a solution for migrating unstructured data.
  - 📖 Lesson: [AZ-305 Migration Design: Cloud Adoption Framework, Azure Catalyst, Database and Data Transfer](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-migration-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: Assign a CAF strategy per workload: rehost for speed and stability, replatform to stop patching, rearchitect for structural limits, replace when SaaS fits, retain (with Azure Arc) when regulation or hardware keeps it on premises.
  - Must know: Deploy an Azure landing zone before the first wave; start with simple, low-integration apps and non-production environments, and keep directly dependent components in the same wave.
- [ ] **Design network solutions**
  <br>Skills outline section (AZ-305, skills measured as of April 17, 2026): Recommend a connectivity solution that connects Azure resources to the internet; Recommend a connectivity solution that connects Azure resources to on-premises networks; Recommend a solution to optimize network performance; Recommend a solution to optimize network security; Recommend a load-balancing and routing solution.
  - 📖 Lesson: [AZ-305 Network Design: Hybrid Connectivity, Private Endpoints, Firewalls and Load Balancing](https://www.savemycert.com/revision/azure-solutions-architect-expert/az-305-design-azure-network-solutions/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
  - Must know: NAT gateway is the recommended outbound path for private subnets: static IPs you own, no inbound connections, dynamic SNAT ports. Default outbound access is being retired and new VNets default to private subnets.
  - Must know: One Azure Bastion host from the Basic tier up serves peered VNets; native clients need Standard, session recording needs Premium, and Developer has no peering support.

## How to study for AZ-305

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [AZ-305 revision notes](https://www.savemycert.com/revision/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide).
2. **Practice straight after reading.** Answer [AZ-305 practice questions](https://www.savemycert.com/practice/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AZ-305 mock exam](https://www.savemycert.com/mocks/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AZ-305 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AZ-305 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305): the official source (Microsoft Learn)
- [AZ-305 certification overview](https://www.savemycert.com/certifications/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide)
- [AZ-305 revision notes](https://www.savemycert.com/revision/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide): every lesson, free to read
- [AZ-305 practice questions](https://www.savemycert.com/practice/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide): with an explanation on every option
- [AZ-305 mock exams](https://www.savemycert.com/mocks/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide): full-length and timed
- [AZ-305 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-solutions-architect-expert/?utm_source=github&utm_medium=readme&utm_campaign=az-305-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Azure Solutions Architect Expert and AZ-305 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
