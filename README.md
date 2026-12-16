# Awesome-Data-Ecosystem-Partner-Integration

## Top Data Ecosystem Partner Integration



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

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI](https://microsoft.com)** | Enterprise BI and semantic modeling platform deeply integrated with Microsoft Fabric, Azure Synapse, Databricks, Snowflake, and hundreds of partner data connectors. | **$14 / user / mo** (Power BI Pro, billed annually); **$24 / user / mo** (PPU) | **Free forever** (Personal *My Workspace* only, 1 GB model limit, 8 refreshes/day; cannot share content outside Fabric F64+ capacity) | **~$3.2T market cap** ($331.83B FY26 revenue) |
| **[Tableau (Salesforce)](https://tableau.com)** | Enterprise visual analytics suite offering native connectors across cloud data warehouses, lakehouses, Salesforce Customer 360, and semantic metadata catalogs. | **$15 / user / mo** (Viewer); **$42 / user / mo** (Explorer); **$75 / user / mo** (Creator, billed annually) | **14-day free trial** (Tableau Cloud; no permanent free tier) | **~$250B+ market cap** ($41.5B FY26 revenue) |
| **[Databricks Partner Connect](https://databricks.com)** | One-click partner integration portal inside Databricks that automatically provisions service principals, SQL warehouses, and ready-to-run connections with Fivetran, dbt, Tableau, Power BI, Sigma, and Atlan. | **~$0.15 / DBU** (Data Engineering) / **~$0.22 / DBU** (Data Warehousing) pay-as-you-go | **14-day free trial** (free platform credits/DBUs) + **Community Edition** (free forever, single-node for learners) | **$190B valuation** ($7B+ revenue run-rate) |
| **[Fivetran](https://fivetran.com)** | Managed ELT data movement platform offering 500+ automated, zero-maintenance connectors syncing SaaS applications, ERPs, and databases into cloud data warehouses and lakehouses. | **~$5 / connection** base + **~$500 per 1M MAR** (Standard tier) | **Free forever** up to **500,000 MAR** (connections), **3,500 MAR** (activations), and **5,000 MMR** (transformations) | **$5.6B–$5.87B valuation** (merged with dbt Labs) |
| **[dbt Cloud (dbt Labs)](https://getdbt.com)** | Cloud transformation control plane integrating directly with Git providers, cloud warehouses, BI semantic layers, and metadata catalogs for governed analytics engineering. | **$100 / developer seat / mo** (Starter tier, up to 5 seats) | **Developer Plan (Free forever):** 1 developer seat, 1 project, up to **3,000 successful model builds / mo** | **$4.2B valuation** ($100M+ ARR; merged with Fivetran) |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native spreadsheet-interface BI platform integrating natively with Snowflake, Databricks, BigQuery, and Redshift for live warehouse exploration and write-back workflows. | **Sales-quoted** (tiered per-user licenses: View, Act, Analyze, Build + usage credits) | **14-day free trial** (no credit card required; no permanent free tier) | **$3.0B valuation** ($200M ARR) |
| **[Hightouch](https://hightouch.com)** | Leading Reverse ETL and Composable CDP platform syncing modeled warehouse data and audiences directly back into 200+ CRM, advertising, and operational SaaS tools. | **Self-serve / Sales-quoted** (scales past 10 active syncs & volume-based tiers) | **Free forever (Basic):** Unlimited destinations & seats, up to **2 active syncs** on hourly frequency | **$2.75B valuation** ($100M+ ARR) |
| **[Monte Carlo](https://montecarlodata.com)** | End-to-end Data + AI Observability platform integrating with warehouses, lakes, orchestrators, and BI tools to correlate pipeline anomalies with downstream dashboard impact. | **~$50,000 / yr** (AWS Marketplace entry enterprise tier: up to 10 users & 1,000 monitors) | **No free tier or self-serve trial** (sales-assisted PoC / guided demo only) | **$1.6B valuation** ($80M+ est. revenue) |
| **[Hex](https://hex.tech)** | Collaborative SQL and Python data workspace connecting directly to cloud data warehouses, dbt semantic models, and Git repositories to publish interactive data apps. | **$36 / editor / mo** (Professional tier); **$75 / editor / mo** (Team tier) | **Community Plan (Free forever):** Solo use, basic SQL/Python, small compute, limited AI trials & published apps | **$1.2B valuation** |
| **[Atlan](https://atlan.com)** | Active metadata platform connecting across the entire data stack (warehouses, dbt, Airflow, Fivetran, Tableau, Slack) to unify lineage, governance, and collaborative context. | **~$100,000–$120,000 / yr** (enterprise marketplace baseline; ~$15,000–$32,000 / yr SMB) | **No free tier or self-serve trial** (sales-led PoC / guided evaluation only) | **$750M valuation** ($10M+ ARR) |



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
