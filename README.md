<p align="center">
  <img src="assets/banner.svg" alt="Awesome Federated Data Querying Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Data-Querying/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Federated-Data-Querying?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Data-Querying/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Federated-Data-Querying?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Data-Querying/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Federated Data Querying

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects for Federated SQL, Data Virtualization, and Lakehouse Querying**

*Focused on Distributed SQL Query Engines, Data Virtualization & Semantic Federation, Lakehouse & Object-Storage Querying (Apache Iceberg / Delta Lake / Parquet), Foreign Data Wrappers (FDW), and Zero-Copy Cross-Database Joins.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Federated Data Querying**. These distributed SQL engines, data virtualization fabrics, and query optimizers allow data engineers, analysts, and applications to join data across heterogeneous sources—PostgreSQL, MySQL, MongoDB, AWS S3, GCS, Azure Blob, Apache Iceberg tables, Snowflake, Kafka, and REST APIs—in a single SQL query without costly ETL duplication.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **data virtualization and federated data querying market** is estimated at roughly **$5B–$7B in 2026** (within the broader $100B+ cloud data management and lakehouse analytics ecosystem), growing at ~18–22% CAGR as enterprises adopt zero-copy, multi-cloud architectures over traditional ETL pipelines.

The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (Google BigQuery Omni, AWS Athena, Snowflake) dominate native cloud-ecosystem workloads, while specialized open-source-backed vendors (Starburst/Trino, Dremio, Denodo, MotherDuck) thrive on cross-cloud neutrality, open table formats (Apache Iceberg, Delta Lake), and workload-specific performance.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified analytics engine for large-scale distributed SQL, streaming, and federated data processing across JDBC sources, Apache Iceberg, Delta Lake, Hive, and object storage.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Ultra-fast, in-process open-source analytical SQL database written in C++ featuring native extensions to attach and join live PostgreSQL, MySQL, SQLite, S3 Parquet, Iceberg, and Delta tables directly without ETL.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com/mindsdb/mindsdb)** [![GitHub_Stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers)  
  Open-source AI and federated query engine connecting hundreds of databases, data warehouses, and SaaS APIs so developers can query and join federated data alongside ML models using standard SQL.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer federating metrics and pre-aggregations across multiple underlying SQL warehouses and query engines behind unified SQL/REST/GraphQL APIs.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Battle-tested Linux Foundation open-source distributed SQL query engine (with Prestissimo C++ Velox acceleration) originally created at Meta for low-latency federated queries across petabyte data lakes and operational databases.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Modern open-source MPP analytical database offering Multi-Catalog federation to seamlessly query MySQL, PostgreSQL, Oracle, SQL Server, Iceberg, and Elasticsearch alongside local columnar tables.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Flagship open-source distributed MPP SQL query engine engineered for fast interactive analytics across heterogeneous data sources—joining PostgreSQL, MySQL, MongoDB, Iceberg, Delta Lake, Kafka, Elasticsearch, and S3 in one query.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose policy engine widely used to enforce fine-grained access control, row-level filtering, and data governance across federated Trino, Presto, and API gateways.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source vectorized MPP analytical database featuring native external catalogs to query and join Apache Iceberg, Hive, Hudi, Delta Lake, and JDBC databases at sub-second speed.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible, high-performance open-source query execution framework written in Rust using Apache Arrow—serving as the foundational engine for building custom federated SQL and lakehouse systems.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL SQL query engine powered by PostgreSQL Foreign Data Wrappers (FDW) that lets you query cloud APIs (AWS, GCP, Azure, GitHub, Kubernetes) using live SQL joins.

- **[Apache Calcite (`apache/calcite`)](https://github.com/apache/calcite)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/calcite?style=social&color=white)](https://github.com/apache/calcite/stargazers)  
  Foundational dynamic data management and SQL query optimization framework powering federated query planning across dozens of databases, warehouses, and custom adapters.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Open-source federated API query gateway uniting SQL databases, REST/OpenAPI endpoints, gRPC, SOAP, and Kafka streams into a single federated GraphQL query graph.

- **[chDB (`chdb-io/chdb`)](https://github.com/chdb-io/chdb)** [![GitHub_Stars](https://img.shields.io/github/stars/chdb-io/chdb?style=social&color=white)](https://github.com/chdb-io/chdb/stargazers)  
  In-process SQL OLAP engine powered by ClickHouse, enabling ultra-fast local and federated queries over Parquet, Arrow, S3, and Python DataFrames without a separate server.

- **[Apache Kyuubi (`apache/kyuubi`)](https://github.com/apache/kyuubi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kyuubi?style=social&color=white)](https://github.com/apache/kyuubi/stargazers)  
  Enterprise-grade open-source serverless SQL gateway and multi-tenant Thrift/JDBC server built on Apache Spark for large-scale federated lakehouse and JDBC queries.

- **[Apache Drill (`apache/drill`)](https://github.com/apache/drill)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/drill?style=social&color=white)](https://github.com/apache/drill/stargazers)  
  Schema-free open-source SQL query engine engineered for ad-hoc exploration and federated joins across self-describing JSON/Parquet files, MongoDB, HBase, Kafka, and RDBMS sources.

- **[Dremio OSS (`dremio/dremio-oss`)](https://github.com/dremio/dremio-oss)** [![GitHub_Stars](https://img.shields.io/github/stars/dremio/dremio-oss?style=social&color=white)](https://github.com/dremio/dremio-oss/stargazers)  
  Open-source edition of Dremio's Arrow-native SQL lakehouse engine enabling federated queries across relational databases, object storage, and Apache Iceberg catalogs.

- **[Apache Ranger (`apache/ranger`)](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Essential open-source fine-grained authorization engine enforcing centralized row-level filtering, dynamic column masking, and table ACLs across federated Trino, Presto, and Spark clusters.

- **[GlareDB (`glaredb/glaredb`)](https://github.com/glaredb/glaredb)** [![GitHub_Stars](https://img.shields.io/github/stars/glaredb/glaredb?style=social&color=white)](https://github.com/glaredb/glaredb/stargazers)  
  Distributed SQL database written in Rust (built on DataFusion) designed for fast federated queries across Postgres, Snowflake, BigQuery, DuckDB, and Parquet files.

- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com/supabase/wrappers)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/wrappers?style=social&color=white)](https://github.com/supabase/wrappers/stargazers)  
  Framework for building PostgreSQL Foreign Data Wrappers (FDW) in Rust, enabling direct SQL queries against Stripe, Firebase, Airtable, S3, BigQuery, and ClickHouse from Postgres.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Federated-Data-Querying&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Federated-Data-Querying&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Federated Data Querying**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your data engineering and analytics community

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
