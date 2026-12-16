# Awesome-Data-Ecosystem-Partner-Integration

# Top Data Ecosystem Partner Integration

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Modern Data Stack Connectors, ELT Ingestion, Reverse ETL Activation, Transformation Orchestration, Semantic BI Bridges & Open Metadata Interoperability*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Ecosystem Partner Integration**. These tools unify the Modern Data Stack—connecting cloud warehouses and lakehouses seamlessly with automated ELT ingestion connectors, SQL/Python transformation pipelines, Reverse ETL operational syncs, BI & notebook workspaces, and active metadata catalogs without brittle glue code.

**Examples** include Databricks Partner Connect, Fivetran, dbt Cloud, Sigma Computing, Tableau, Microsoft Power BI, Atlan, Monte Carlo, Hex, and Hightouch (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & CDC data integration (`Airbyte`, `Meltano`, `dlt`, `Debezium`, `Apache SeaTunnel`), SQL transformation & semantic layers (`dbt Core`, `SQLMesh`, `Cube Core`), Reverse ETL & event routing (`RudderStack`, `Multiwoven`), workflow orchestration (`Apache Airflow`, `Dagster`, `Prefect`, `Kestra`), and open BI, notebooks & metadata hubs (`Apache Superset`, `Metabase`, `JupyterLab`, `DataHub`, `OpenMetadata`) — ideal for data architects and platform engineers building composable, zero-lock-in data ecosystems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Partner Connect](https://databricks.com)**  
  One-click partner integration portal inside Databricks that automatically provisions service principals, SQL warehouses, and ready-to-run connections with Fivetran, dbt, Tableau, Power BI, Sigma, and Atlan.

- **[Fivetran](https://fivetran.com)**  
  Managed ELT data movement platform offering 500+ automated, zero-maintenance connectors syncing SaaS applications, ERPs, and databases into cloud data warehouses and lakehouses.

- **[dbt Cloud (dbt Labs)](https://getdbt.com)**  
  Cloud transformation control plane integrating directly with Git providers, cloud warehouses, BI semantic layers, and metadata catalogs for governed analytics engineering.

- **[Hightouch](https://hightouch.com)**  
  Leading Reverse ETL and Composable CDP platform syncing modeled warehouse data and audiences directly back into 200+ CRM, advertising, and operational SaaS tools.

- **[Sigma Computing](https://sigmacomputing.com)**  
  Cloud-native spreadsheet-interface BI platform integrating natively with Snowflake, Databricks, BigQuery, and Redshift for live warehouse exploration and write-back workflows.

- **[Tableau (Salesforce)](https://tableau.com)**  
  Enterprise visual analytics suite offering native connectors across cloud data warehouses, lakehouses, Salesforce Customer 360, and semantic metadata catalogs.

- **[Microsoft Power BI](https://microsoft.com)**  
  Enterprise BI and semantic modeling platform deeply integrated with Microsoft Fabric, Azure Synapse, Databricks, Snowflake, and hundreds of partner data connectors.

- **[Atlan](https://atlan.com)**  
  Active metadata platform connecting across the entire data stack (warehouses, dbt, Airflow, Fivetran, Tableau, Slack) to unify lineage, governance, and collaborative context.

- **[Monte Carlo](https://montecarlodata.com)**  
  End-to-end Data + AI Observability platform integrating with warehouses, lakes, orchestrators, and BI tools to correlate pipeline anomalies with downstream dashboard impact.

- **[Hex](https://hex.tech)**  
  Collaborative SQL and Python data workspace connecting directly to cloud data warehouses, dbt semantic models, and Git repositories to publish interactive data apps.

## Open-Source GitHub Projects

- **[Airbyte](https://github.com)**  
  Leading open-source data integration platform featuring 350+ ELT connectors, Change Data Capture (CDC), and a low-code Connector Development Kit (CDK) for syncing any source to warehouses and vector stores.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  
  The foundational open-source analytics engineering CLI connecting seamlessly with cloud warehouses, BI tools, and metadata catalogs via standardized SQL models and manifest artifacts.

- **[Meltano](https://github.com)**  
  GitOps-native open-source ELT and data pipeline hub orchestrating Singer taps/targets, dbt transformations, and Great Expectations tests in modular, version-controlled workflows.

- **[dlt (data load tool)](https://github.com)**  
  Pythonic open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema evolution and warehouse normalization.

- **[Debezium](https://github.com)**  
  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and lakehouses.

- **[Apache Airflow](https://github.com)** & **[Dagster](https://github.com)**  
  Industry-standard open-source data orchestrators featuring hundreds of provider integrations (`airbyte`, `dbt`, `spark`, `snowflake`, `databricks`) and asset-centric lineage.

- **[Multiwoven](https://github.com)**  
  Open-source Reverse ETL and AI-activation platform (open-source Hightouch/Census alternative) syncing warehouse data and embeddings directly into CRMs, marketing tools, and vector DBs.

- **[RudderStack (`rudder-server`)](https://github.com)**  
  Open-source, warehouse-first Customer Data Platform collecting behavioral events and routing unified customer profiles across 200+ cloud destinations.

- **[Apache Superset](https://github.com)** & **[Metabase](https://github.com)**  
  Enterprise-ready open-source BI and self-service analytics platforms connecting natively to dozens of SQL warehouses, lakehouses, and semantic layers.

- **[DataHub](https://github.com)** & **[OpenMetadata](https://github.com)**  
  Open-source active metadata platforms integrating across ingestion, transformation, orchestration, and BI tools to provide end-to-end cross-platform lineage and governance.

- **[Cube (Cube Core)](https://github.com)**  
  Open-source universal semantic layer and metrics API bridging cloud data warehouses with BI tools, notebooks, and embedded frontend applications via SQL, REST, and GraphQL.

- **[SQLMesh](https://github.com)**  
  Modern open-source data transformation framework featuring multi-dialect SQL transpilation, Virtual Data Environments, and automated column-level lineage across partner warehouses.

- **[Kestra](https://github.com)** & **[Prefect](https://github.com)**  
  Modern declarative and Python-native workflow orchestrators boasting hundreds of plug-and-play plugins across cloud storage, warehouses, dbt, Airbyte, and notification tools.

- **[Apache SeaTunnel](https://github.com)**  
  High-performance, distributed open-source data integration engine supporting batch and streaming synchronization across 100+ databases, message queues, and lakehouse formats.

- **[JupyterLab](https://github.com)** & **[marimo](https://github.com)**  
  Interactive open-source computational notebooks connecting directly to SQL warehouses, DuckDB, and Spark clusters for collaborative exploration and data app publishing.

- **[OpenLineage](https://github.com)** & **[Marquez](https://github.com)**  
  Open interoperability standard and metadata server capturing standardized lineage events across Airflow, Dagster, Spark, dbt, and Flink automatically.

### Additional Strong Open-Source Options

- **[Apache Iceberg](https://github.com)** and **[Delta Sharing](https://github.com)** for open table and cross-platform data sharing interoperability across engines.
- **[Great Expectations](https://github.com)** and **[Elementary](https://github.com)** for automated data quality checks integrated into dbt and orchestrator pipelines.
- **[n8n](https://github.com)** for low-code webhook and API glue connecting operational SaaS tools with data warehouse alerts and Reverse ETL triggers.
- **[DuckDB](https://github.com)** and **[Trino](https://github.com)** for federated SQL querying across disparate partner data sources without data movement.
- Many community **Terraform Providers** for codifying partner connections, service principals, and RBAC grants across cloud warehouses and SaaS tools.

**Frameworks for building custom systems**: Combine **Airbyte / dlt + Debezium** (ELT & CDC ingestion), **dbt Core / SQLMesh** (transformations), **Dagster / Airflow** (orchestration), **Multiwoven / RudderStack** (Reverse ETL activation), **Apache Superset / Metabase** (BI), and **DataHub / OpenMetadata** (unified ecosystem catalog) for a sovereign, modular Data Ecosystem stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
