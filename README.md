<div align="center">

![Awesome Database Audit Logging Banner](./assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🛡️ Awesome Database Audit Logging

> **Curated list of the best SaaS platforms and open-source GitHub projects for Database Audit Logging, Database Activity Monitoring (DAM), immutable SQL query audit trails, zero-trust session recording, CDC audit histories, and compliance SIEM pipelines.**

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Audit Logging**. These tools capture, parse, ship, and analyze granular database events—tracking who queried or modified which tables and columns, recording privileged DBA sessions, detecting anomalous bulk data exfiltration, and preserving tamper-evident audit logs for **SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, and DPDP** compliance.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Database Activity Monitoring (DAM) & Audit Logging** market is estimated at **$4.19 billion** in 2026 (with broader database security and monitoring ecosystems exceeding **$9.6 billion**), growing at a **12%–14% CAGR** driven by multi-cloud sprawl and strict data privacy regulations. The sector is **moderately concentrated** at the enterprise core—anchored by established platforms like Imperva (Thales), IBM Guardium, Oracle, and Varonis (Cyral)—while remaining **fragmented at the cloud-native edge**, where open-source telemetry pipelines, zero-trust proxies, and detection-as-code SIEMs are rapidly gaining adoption.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern data exploration and visualization platform used to build executive compliance dashboards over archived database audit logs stored in ClickHouse, DuckDB, or Trino.

- **[MinIO (Object Lock WORM)](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance Kubernetes-native S3 object storage supporting SEC 17a-4(f) compliant Object Lock (Write-Once-Read-Many) so database audit log archives cannot be altered or deleted.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Open-source BI and analytics tool enabling security and compliance teams to query, visualize, and schedule alerts on structured SQL audit log tables.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native observability platform backed by ClickHouse for ingesting, filtering, and alerting on high-volume structured database audit logs.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, multi-tenant log aggregation system inspired by Prometheus, storing compressed database audit logs in S3/GCS object storage with LogQL querying in Grafana.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation framework for auditing host-level database configuration files, binary integrity, and OS user access on database servers.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native, Parquet-backed open-source observability platform capable of ingesting and querying massive volumes of structured database audit logs at low storage cost.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, memory-safe telemetry pipeline written in Rust for tailing database audit files, scrubbing sensitive SQL bind parameters, and shipping logs to SIEM or S3 sinks.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Leading open-source identity-aware access proxy recording full interactive SQL sessions, individual queries, and user identity metadata across PostgreSQL, MySQL, MongoDB, and MSSQL.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform ingesting database audit logs (`pgAudit`, MySQL/MariaDB, MongoDB, Oracle) with out-of-the-box PCI-DSS, HIPAA, NIST, and GDPR alerting rules.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache 2.0-licensed distributed search and SIEM analytics engine ideal for indexing, querying, and retaining high-volume JSON database audit logs with Sigma detection rules.

- **[Debezium](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed Change Data Capture (CDC) platform streaming immutable row-level before/after database change events with transaction metadata into Kafka for downstream audit lakes.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware PII detection and anonymization engine for scrubbing sensitive literals from raw SQL query strings inside log shipping pipelines before SIEM ingestion.

- **[Sigma Rules (SigmaHQ)](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Vendor-agnostic open signature format enabling security teams to write database intrusion and privilege-escalation detection rules once and deploy them across Wazuh, OpenSearch, and Splunk.

- **[MariaDB Audit Plugin](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Built-in open-source audit plugin for MariaDB and MySQL tracking user logins, failed authentication attempts, DDL/DML queries, and table accesses.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  Lightweight, high-speed log processor and forwarder written in C for tailing database audit logs, parsing JSON/syslog formats, and routing events to SIEMs.

- **[Graylog](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management and SIEM platform offering structured parsing pipelines, role-based access control, and long-term archival for database audit trails.

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Identity-based privileged access management tool providing session brokering and connection audit trails across private database networks.

- **[pgAudit (PostgreSQL Audit Extension)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  The industry-standard open-source PostgreSQL extension providing detailed session and object-level SQL audit logging via standard PostgreSQL logging facilities for regulatory compliance.

- **[JaVers](https://github.com/javers/javers)** [![GitHub_Stars](https://img.shields.io/github/stars/javers/javers?style=social&color=white)](https://github.com/javers/javers/stargazers)  
  Popular open-source object auditing and diff framework for Java/Spring applications automatically recording entity state changes, authors, and commit histories in SQL or MongoDB.

- **[Percona Audit Log Plugin (`percona-server`)](https://github.com/percona/percona-server)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Open-source MySQL/Percona Server audit logging plugin recording connection events, query executions, and administrative actions in structured JSON or XML formats.

- **[Temporal Tables (`temporal_tables`)](https://github.com/arkhipov/temporal_tables)** [![GitHub_Stars](https://img.shields.io/github/stars/arkhipov/temporal_tables?style=social&color=white)](https://github.com/arkhipov/temporal_tables/stargazers)  
  PostgreSQL extension maintaining full row-level change history (`sys_period` valid-time tables) to audit every historical version of modified records.

- **[Hoop.dev](https://github.com/hoophq/hoop)** [![GitHub_Stars](https://img.shields.io/github/stars/hoophq/hoop?style=social&color=white)](https://github.com/hoophq/hoop/stargazers)  
  Open-source identity-aware database access gateway featuring zero-trust session auditing, query output PII redaction, and Slack-based Just-in-Time approval logs.

- **[pg_stat_monitor (Percona)](https://github.com/percona/pg_stat_monitor)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/pg_stat_monitor?style=social&color=white)](https://github.com/percona/pg_stat_monitor/stargazers)  
  PostgreSQL query performance and telemetry extension tracking query execution statistics, user IDs, client IPs, and histogram latency metrics.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Audit-Logging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Audit-Logging&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Audit Logging**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your security, DBA, and compliance teams
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!
