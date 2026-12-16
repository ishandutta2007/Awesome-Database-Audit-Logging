# Awesome-Database-Audit-Logging

# Top Database Audit Logging Ecosystem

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

- **[MongoDB Atlas Audit Logs](https://mongodb.com)**  
  Managed database auditing service capturing DDL, DML, authentication, and authorization events across MongoDB clusters in JSON/BSON format with AWS S3/Azure Blob archival.

- **[Snowflake Access History & Account Usage](https://snowflake.com)**  
  Built-in data governance and auditing views recording every read/write query, column-level lineage accessed, role used, and user login across Snowflake accounts.

- **[Datadog Database Monitoring & Cloud SIEM](https://datadoghq.com)**  
  Unified observability and security platform correlating normalized SQL query execution plans, user access logs, and real-time threat detection rules across cloud databases.

- **[Splunk Enterprise & Splunk Cloud](https://splunk.com)**  
  Enterprise SIEM and log analytics platform ingesting high-volume database audit trails via DB Connect to power compliance dashboards, anomaly alerts, and forensic investigations.

- **[Panther](https://panther.com)**  
  Cloud-native, detection-as-code SIEM engineered for security teams to ingest petabytes of database and cloud audit logs into a structured security data lake with Python detection rules.

- **[Imperva Data Security Fabric (DAM)](https://imperva.com)**  
  Enterprise Database Activity Monitoring (DAM) platform delivering real-time SQL traffic inspection, behavioral user profiling, policy violation alerts, and automated compliance reports.

- **[Cyral (Acquired by Varonis)](https://cyral.com)**  
  Cloud-native database activity monitoring and stateless data proxy capturing identity-attributed SQL queries, dynamic PII masking events, and real-time governance telemetry.

- **[Sumo Logic](https://sumologic.com)**  
  Cloud-native log management and SIEM service offering pre-built apps and PCI-DSS/HIPAA compliance dashboards for AWS RDS, MongoDB Atlas, PostgreSQL, and SQL Server audit logs.

- **[Vanta](https://vanta.com)** & **[Drata](https://drata.com)**  
  Continuous compliance automation platforms that continuously verify database audit logging configurations, retention policies, and privileged access reviews for SOC 2 and ISO 27001.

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
