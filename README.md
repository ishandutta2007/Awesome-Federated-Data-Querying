# Awesome-Federated-Data-Querying

## Top Federated Data Querying Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed SQL Query Engines, Data Virtualization & Semantic Federation, Lakehouse & Object-Storage Querying (Iceberg/Delta/Parquet), Foreign Data Wrappers & Zero-Copy Cross-Database Joins*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Federated Data Querying**. These distributed SQL engines, data virtualization fabrics, and query optimizers allow analysts and applications to join data across heterogeneous sources—PostgreSQL, MySQL, MongoDB, S3/GCS object stores, Apache Iceberg tables, Snowflake, Kafka, and REST APIs—in a single SQL query without costly ETL duplication.



**Examples** include MongoDB Atlas Data Federation, Starburst Galaxy, Dremio Cloud, Trino (Enterprise/Managed), Denodo Platform, Google BigQuery Omni, Snowflake (Iceberg & Cross-Cloud), MotherDuck, DuckDB (Commercial/Ecosystem), and Presto (Managed/IBM watsonx.data) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship MPP federated SQL engines (Trino, Presto, StarRocks, Apache Doris, Apache Drill), embeddable & local-first analytical engines (DuckDB, Apache DataFusion, GlareDB, chDB), PostgreSQL Foreign Data Wrappers (Multicorn, Steampipe, Wrappers), and SQL query optimizers/federators (Apache Calcite, MindsDB, Cube) — ideal for data architects, lakehouse engineers, analytics leads, and distributed query developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery Omni](https://google.com)** | Multi-cloud analytics and federated query service enabling enterprises to run standard BigQuery SQL directly over data stored in AWS S3 and Azure Blob Storage without moving data across clouds. | ~$350B+ annual revenue (Alphabet / Google) | $0.06 per slot-hour (Enterprise Edition) | Standard BigQuery free tier: 1 TiB query data processed/month & 10 GiB active storage (external cloud egress fees still apply) |
| **[Presto (IBM watsonx.data & Ahana / Managed Presto)](https://prestodb.io)** | Enterprise-supported distributed SQL query engine (with native C++ Velox acceleration) federating object storage, relational databases, and NoSQL stores for BI and AI workloads. | ~$62.8B annual revenue (IBM) | $1.00 per Resource Unit (RU) | 30-day free trial with capped active jobs/replications for initial evaluation |
| **[Snowflake (External Tables, Apache Iceberg & Cross-Cloud)](https://snowflake.com)** | Cloud data platform supporting federated querying across external S3/GCS/Azure data lakes, open Apache Iceberg catalogs, and zero-copy cross-cloud data sharing. | ~$3.6B annual revenue (Snowflake Inc.) | $2.00 per credit (Standard Edition) + ~$23/TB/month storage | 30-day free trial with $400 in usage credits (no forever-free tier) |
| **[MongoDB Atlas Data Federation](https://mongodb.com)** | Serverless query federation service allowing developers to query, join, and transform live MongoDB Atlas clusters alongside AWS S3, Azure Blob, and Google Cloud Storage buckets using MQL or SQL. | ~$2.0B annual revenue (MongoDB Inc.) | $5.00 per TB of data processed (10 MB minimum per query) | No forever-free tier for Data Federation (Atlas M0 free cluster is 512 MB storage, but Data Federation is strictly pay-per-TB) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed cloud data lakehouse and federated SQL platform powered by Trino featuring Warp Speed acceleration, cross-cloud governance, and 50+ enterprise connectors. | $3.35B valuation (>$100M ARR) | $0.50 per compute credit (Pro Tier) | Forever-free tier: up to 3 clusters; plus 30-day free trial with $500 in compute credits |
| **[Trino (Enterprise / Managed Cloud Providers)](https://trino.io)** | Commercial managed offerings (Starburst, Amazon Athena, Alibaba EMR) built around the open-source Trino MPP SQL engine for interactive petabyte-scale cross-source analytics. | $3.35B valuation (Starburst) / AWS (Amazon Athena) | $5.00 per TB scanned (Amazon Athena, 10 MB min/query) or $0.50/credit (Starburst) | Amazon Athena: no free tier for queries (DDL/failed queries free); Starburst: 3 forever-free clusters + 30-day/$500 trial |
| **[Dremio Cloud](https://dremio.com)** | Self-service lakehouse and federated query platform built on Apache Arrow and Apache Iceberg featuring Reflections query acceleration, semantic views, and zero-copy database federation. | $2.0B valuation (~$40M–$66M est. ARR) | $0.20 per DCU (Dremio Compute Unit) | Forever-free Standard tier: up to 10 users, 200 tables, 1,000 views, Small engine cap; plus 30-day trial with $400 credit |
| **[Denodo Platform](https://denodo.com)** | Industry-benchmark enterprise data virtualization and logical data fabric platform unifying relational databases, cloud warehouses, SaaS APIs, and big data lakes with AI-assisted query optimization. | ~$164M–$288M est. annual revenue ($336M+ Series B) | Custom enterprise quote (consumption-based by GB/TB processed, data products & cores) | Developer Tier: 60-day free evaluation (4-core limit); Cloud Marketplace Professional tier: 30-day free trial |
| **[MotherDuck](https://motherduck.com)** | Serverless cloud analytics platform powered by DuckDB enabling hybrid query execution that seamlessly joins local DuckDB tables and Parquet files with cloud data warehouses. | $400M valuation ($133M total funding) | $250/month per org + metered usage (Business Plan) | Forever-free Lite plan: up to 3 active users, 2 service accounts, 10 GB storage, 10 hrs/month Pulse compute |
| **[DuckDB (Enterprise Ecosystem & Commercial Extensions)](https://duckdb.org)** | Ubiquitous high-speed analytical SQL engine deployed across cloud notebooks, edge devices, and commercial lakehouse connectors (`httpfs`, `postgres`, `mysql`, `iceberg`) for zero-copy querying. | Acquired by AWS (DuckDB Labs; terms undisclosed) | $0 (MIT open-source; MotherDuck Business starts at $250/month) | Forever-free MIT-licensed local/embedded engine with unlimited local compute & storage |



## Open-Source GitHub Projects



- **[Trino (`trinodb/trino`)](https://github.com)**  

  Flagship open-source distributed MPP SQL query engine engineered for fast interactive analytics across heterogeneous data sources—joining PostgreSQL, MySQL, MongoDB, Iceberg, Delta Lake, Kafka, Elasticsearch, and S3 in one query.



- **[Presto (`prestodb/presto` & Prestissimo C++ Velox)](https://github.com)**  

  Battle-tested Linux Foundation open-source distributed SQL query engine originally created at Meta for low-latency federated queries across petabyte data lakes and operational databases.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Ultra-fast, in-process open-source analytical SQL database written in C++ featuring native extensions to attach and join live PostgreSQL, MySQL, SQLite, S3 Parquet, Iceberg, and Delta tables directly without ETL.



- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  

  Extensible, high-performance open-source query execution framework written in Rust using Apache Arrow—serving as the foundational engine for building custom federated SQL and lakehouse systems.



- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  

  Next-generation open-source vectorized MPP analytical database featuring native external catalogs to query and join Apache Iceberg, Hive, Hudi, Delta Lake, and JDBC databases at sub-second speed.



- **[Apache Doris (`apache/doris`)](https://github.com)**  

  Modern open-source MPP analytical database offering Multi-Catalog federation to seamlessly query MySQL, PostgreSQL, Oracle, SQL Server, Iceberg, and Elasticsearch alongside local columnar tables.



- **[Apache Drill (`apache/drill`)](https://github.com)**  

  Schema-free open-source SQL query engine engineered for ad-hoc exploration and federated joins across self-describing JSON/Parquet files, MongoDB, HBase, Kafka, and RDBMS sources.



- **[GlareDB (`GlareDB/glaredb`)](https://github.com)**  

  Modern open-source SQL database written in Rust designed specifically for hybrid and federated analytics—joining PostgreSQL, BigQuery, Snowflake, MongoDB, and Parquet files in a single query.



- **[Apache Calcite (`apache/calcite`)](https://github.com)**  

  Industry-standard open-source dynamic data management and SQL query optimization framework providing cost-based federated query planning, pushdown rules, and adapters across dozens of backends.



- **[PostgreSQL Foreign Data Wrappers (`postgres_fdw`, `mongo_fdw`, `tds_fdw`, `multicorn`)](https://github.com)**  

  Built-in SQL/MED (`Management of External Data`) federation layer in PostgreSQL allowing standard Postgres instances to mount and join remote Postgres, MySQL, MongoDB, Oracle, and REST tables as local foreign tables.



- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com)**  

  Modern open-source Rust framework for building PostgreSQL Foreign Data Wrappers with pre-built connectors for Stripe, Firebase, BigQuery, ClickHouse, Airtable, S3, and Redis.



- **[Steampipe (`turbot/steampipe`)](https://github.com)**  

  Developer-favorite open-source CLI and PostgreSQL FDW server exposing 140+ live cloud, SaaS, and API services (AWS, GitHub, Kubernetes, Okta, Jira, Slack) as queryable SQL tables.



- **[MindsDB (`mindsdb/mindsdb`)](https://github.com)**  

  Open-source AI data virtualization and federated query engine connecting 200+ databases, SaaS apps, and vector stores into a unified SQL/AI layer for cross-source queries and ML models.



- **[ClickHouse (`ClickHouse/ClickHouse` - Table Engines & `clickhouse-local`)](https://github.com)**  

  Blazing-fast open-source columnar OLAP engine featuring native `PostgreSQL`, `MySQL`, `MongoDB`, `S3`, `Iceberg`, and `URL` table functions to join external sources directly with ClickHouse tables.



- **[Apache Kyuubi (`apache/kyuubi`) & Apache Spark SQL (`apache/spark`)](https://github.com)**  

  Enterprise-grade open-source serverless SQL gateway and multi-tenant Thrift/JDBC server built on Apache Spark for large-scale federated lakehouse and JDBC queries.



- **[Dremio OSS (`dremio/dremio-oss`)](https://github.com)**  

  Open-source edition of Dremio's Arrow-native SQL lakehouse engine enabling federated queries across relational databases, object storage, and Apache Iceberg catalogs.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer federating metrics and pre-aggregations across multiple underlying SQL warehouses and query engines behind unified SQL/REST/GraphQL APIs.



- **[GraphQL Mesh (The Guild `ardatan/graphql-mesh`)](https://github.com)**  

  Open-source federated API query gateway uniting SQL databases, REST/OpenAPI endpoints, gRPC, SOAP, and Kafka streams into a single federated GraphQL query graph.



- **[Apache Ranger (`apache/ranger`) & OPA (`open-policy-agent/opa`)](https://github.com)**  

  Essential open-source fine-grained authorization engines enforcing centralized row-level filtering, dynamic column masking, and table ACLs across federated Trino, Presto, and Spark clusters.
