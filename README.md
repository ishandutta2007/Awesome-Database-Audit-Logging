# Awesome-Database-Audit-Logging

## Top Database Audit Logging Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Database Activity Monitoring (DAM), Immutable SQL Query Audit Trails, Session Recording, CDC Audit Histories & Compliance SIEM Pipelines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Audit Logging**. These tools capture, parse, ship, and analyze granular database events—tracking who queried or modified which tables and columns, recording privileged DBA sessions, detecting anomalous bulk data exfiltration, and preserving tamper-evident audit logs for SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, and DPDP compliance.



**Examples** include MongoDB Atlas Audit Logs, Splunk Enterprise Security, Datadog Database Monitoring & Cloud SIEM, Sumo Logic, Panther, Vanta, Drata, Cyral (Varonis), Imperva Data Security Fabric, and Snowflake Access History (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for database-native audit extensions (`pgAudit`, `MariaDB Audit Plugin`, `Percona Audit Log Plugin`, `CyanAudit`), zero-trust database proxies with session recording (`Teleport`, `Hoop.dev`, `HashiCorp Boundary`), high-throughput audit log collectors & SIEMs (`Vector`, `Fluent Bit`, `OpenSearch`, `Wazuh`, `Grafana Loki`, `Graylog`), and immutable audit storage & row-level history (`MinIO Object Lock`, `JaVers`, `Temporal Table Extensions`) — ideal for DBAs, security engineers, and compliance architects building sovereign audit logging stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Snowflake Access History & Account Usage](https://snowflake.com)** | Built-in data governance and auditing views recording every read/write query, column-level lineage accessed, role used, and user login across Snowflake accounts. | Standard Edition from **$2.00/credit** (on-demand, AWS US East) | **30-day free trial** with **$400 in free credits** (no credit card required) | **$50B–$80B+ market cap** (~$4.68B FY26 revenue) |
| **[Datadog Database Monitoring & Cloud SIEM](https://datadoghq.com)** | Unified observability and security platform correlating normalized SQL query execution plans, user access logs, and real-time threat detection rules across cloud databases. | DBM from **$70/host/mo** (annual) or **$84/host/mo** (on-demand); Cloud SIEM from **$5–$7.50/M events** | **14-day free trial** with full platform access (no credit card required) | **$40B–$45B+ market cap** (~$4.51B CY26 run-rate) |
| **[Splunk Enterprise & Splunk Cloud](https://splunk.com)** | Enterprise SIEM and log analytics platform ingesting high-volume database audit trails via DB Connect to power compliance dashboards, anomaly alerts, and forensic investigations. | Ingest/Workload-based commercial contracts (custom quote via sales/partners) | **14–15 day free trial** up to **5 GB/day** ingestion in Splunk Cloud (no export, auto-deleted on expiry) | **$28B acquisition** by Cisco (~$4B+ standalone ARR) |
| **[MongoDB Atlas Audit Logs](https://mongodb.com)** | Managed database auditing service capturing DDL, DML, authentication, and authorization events across MongoDB clusters in JSON/BSON format with AWS S3/Azure Blob archival. | **M10 Dedicated** from **$0.08/hr (~$57/mo)** (required for audit logs) | **M0 Free Forever** (512 MB storage, shared vCPU/RAM; *audit logs not included*) | **$26B–$27B market cap** (~$2.46B–$2.5B FY26 revenue) |
| **[Cyral (Acquired by Varonis)](https://cyral.com)** | Cloud-native database activity monitoring and stateless data proxy capturing identity-attributed SQL queries, dynamic PII masking events, and real-time governance telemetry. | Enterprise annual subscription (~$60k–$80k+/yr median Varonis contract; legacy Cyral tiers from $50–$500/db/mo) | **No self-serve free trial**; offers a **Free Risk Assessment** or guided sales PoC | **$5B+ enterprise value** (Varonis; ~$716M CY26 TTM revenue) |
| **[Vanta](https://vanta.com)** | Continuous compliance automation platform that continuously verifies database audit logging configurations, retention policies, and privileged access reviews for SOC 2 and ISO 27001. | Essentials tier from **~$10,000–$14,000/yr** (1–20 employees, 1 framework) | **No public free tier**; **5–7 day guided PoC** available upon request during sales demo | **$4.15B–$4.2B valuation** (~$400M+ 2026 ARR) |
| **[Imperva Data Security Fabric (DAM)](https://imperva.com)** | Enterprise Database Activity Monitoring (DAM) platform delivering real-time SQL traffic inspection, behavioral user profiling, policy violation alerts, and automated compliance reports. | Enterprise subscription (custom quote based on protected assets & data volume) | **No self-serve free trial**; evaluated via **custom demo / guided sales PoC** | **$3.6B acquisition** by Thales (~$500M+ revenue) |
| **[Drata](https://drata.com)** | Continuous compliance automation platform that continuously verifies database audit logging configurations, retention policies, and privileged access reviews for SOC 2 and ISO 27001. | Foundation/Essential tier from **~$7,500–$10,000/yr** (<50 employees, 1 framework) | **No free tier or self-serve trial**; requires booking a sales demo | **$2.2B valuation** (~$150M–$160M+ 2026 ARR) |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log management and SIEM service offering pre-built apps and PCI-DSS/HIPAA compliance dashboards for AWS RDS, MongoDB Atlas, PostgreSQL, and SQL Server audit logs. | Essentials credit packs from **~$3,000/yr** (unlimited user seats) | **30-day free trial** (~1 GB/day, 30-day retention, 20 seats); converts to **Free Account** (3 users, 7-day retention, no ingestion) | **$1.7B acquisition** by Francisco Partners (~$250M–$300M+ ARR) |
| **[Panther](https://panther.com)** | Cloud-native, detection-as-code SIEM engineered for security teams to ingest petabytes of database and cloud audit logs into a structured security data lake with Python detection rules. | From **$50,000/yr per 1 TB/mo** ingestion (AWS Marketplace; ~$73k–$90k+/yr typical contract) | **No permanent free tier or self-serve trial**; evaluated via **sales demo / custom PoC** | **$1.4B valuation** (acquired by Databricks in mid-2026; ~$56M+ ARR) |



## Open-Source GitHub Projects



- **[pgAudit (PostgreSQL Audit Extension)](https://github.com)**  

  The industry-standard open-source PostgreSQL extension providing detailed session and object-level SQL audit logging via standard PostgreSQL logging facilities for regulatory compliance.



- **[Teleport (Community Edition)](https://github.com)**  

  Leading open-source identity-aware access proxy recording full interactive SQL sessions, individual queries, and user identity metadata across PostgreSQL, MySQL, MongoDB, and MSSQL.



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM platform ingesting database audit logs (`pgAudit`, MySQL/MariaDB, MongoDB, Oracle) with out-of-the-box PCI-DSS, HIPAA, NIST, and GDPR alerting rules.



- **[OpenSearch & OpenSearch Security Analytics](https://github.com)**  

  Apache 2.0-licensed distributed search and SIEM analytics engine ideal for indexing, querying, and retaining high-volume JSON database audit logs with Sigma detection rules.



- **[Grafana Loki](https://github.com)**  

  Horizontally scalable, multi-tenant log aggregation system inspired by Prometheus, storing compressed database audit logs in S3/GCS object storage with LogQL querying in Grafana.



- **[Vector (Datadog)](https://github.com)** & **[Fluent Bit](https://github.com)**  

  High-performance, memory-safe telemetry pipelines written in Rust and C for tailing database audit files, scrubbing sensitive SQL bind parameters, and shipping logs to SIEM/S3 sinks.



- **[Percona Audit Log Plugin (`percona-server`)](https://github.com)**  

  Open-source MySQL/Percona Server audit logging plugin recording connection events, query executions, and administrative actions in structured JSON or XML formats.



- **[MariaDB Audit Plugin](https://github.com)**  

  Built-in open-source audit plugin for MariaDB and MySQL tracking user logins, failed authentication attempts, DDL/DML queries, and table accesses.



- **[Hoop.dev](https://github.com)**  

  Open-source identity-aware database access gateway featuring zero-trust session auditing, query output PII redaction, and Slack-based Just-in-Time approval logs.



- **[Graylog](https://github.com)**  

  Scalable open-source log management and SIEM platform offering structured parsing pipelines, role-based access control, and long-term archival for database audit trails.



- **[pg_stat_statements & pg_stat_monitor (Percona)](https://github.com)**  

  Essential PostgreSQL query performance and telemetry extensions tracking query execution statistics, user IDs, client IPs, and histogram latency metrics.



- **[Temporal Tables (`temporal_tables` / `pg_auditor`)](https://github.com)**  

  PostgreSQL extensions and trigger frameworks maintaining full row-level change history (`sys_period` valid-time tables) to audit every historical version of modified records.



- **[JaVers](https://github.com)**  

  Popular open-source object auditing and diff framework for Java/Spring applications automatically recording entity state changes, authors, and commit histories in SQL or MongoDB.



- **[MinIO (Object Lock WORM)](https://github.com)**  

  High-performance Kubernetes-native S3 object storage supporting SEC 17a-4(f) compliant Object Lock (Write-Once-Read-Many) so database audit log archives cannot be altered or deleted.



- **[Debezium](https://github.com)**  

  Distributed Change Data Capture (CDC) platform streaming immutable row-level before/after database change events with transaction metadata into Kafka for downstream audit lakes.



- **[SigNoz](https://github.com)** & **[OpenObserve](https://github.com)**  

  Modern ClickHouse- and Parquet-backed open-source observability platforms capable of ingesting and querying massive volumes of structured database audit logs at low storage cost.



- **[Sigma Rules (SigmaHQ)](https://github.com)**  

  Vendor-agnostic open signature format enabling security teams to write database intrusion and privilege-escalation detection rules once and deploy them across Wazuh, OpenSearch, and Splunk.



### Additional Strong Open-Source Options



- **[Microsoft Presidio](https://github.com)** for scrubbing sensitive PII literals from raw SQL query strings inside log shipping pipelines (`Vector` / `Fluent Bit`) before SIEM ingestion.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for building executive compliance dashboards over archived audit logs stored in ClickHouse or DuckDB.

- **[HashiCorp Boundary](https://github.com)** for identity-based session brokering and connection audit trails across private database networks.

- **[osquery](https://github.com)** for auditing host-level database configuration files, binary integrity, and OS user access on database servers.

- Many community **PostgreSQL / MySQL JSON Audit Log Parsers** normalizing native database logs into Open Cybersecurity Schema Framework (OCSF) format.
