# MedFlow: ADF Repo

Metadata-driven data ingestion and orchestration for a healthcare lakehouse on Azure.

This repository holds the **Azure Data Factory** artifacts. The transformation notebooks live in the companion repo: [medflow-databricks](https://github.com/<your-username>/vitallake-databricks).

## About

A hospital group stores data in an internal PostgreSQL system and receives lab and insurance data as partner CSV files. This project ingests both sources automatically, loads them through Bronze, Silver and Gold layers, logs every run, and emails a status summary.

One generic set of pipelines serves every table. A control table in Azure SQL Database defines what to load and how (full, merge or append), so adding a table means adding a row.

## Architecture

```mermaid
flowchart LR
    PG[(PostgreSQL)] --> ADF[Azure Data Factory]
    CSV[CSV files in ADLS] --> ADF
    ADF --> LAND[ADLS landing]
    LAND --> DBX[Databricks<br/>Bronze, Silver, Gold]
    SQL[(Azure SQL<br/>control + audit)] <--> ADF
    ADF --> LA[Logic App] --> MAIL[Status email]
```

## Tech stack

Azure Data Factory, ADLS Gen2, Azure SQL Database, Azure Key Vault, Azure Logic Apps, Azure Databricks, Delta Lake, Unity Catalog, PostgreSQL (Neon), GitHub.

## Features

- Metadata-driven pipelines controlled by `control.table_config`
- Full, merge and append loads with watermark-based incremental loading
- Two source types: PostgreSQL and CSV files
- Audit logging for every table and run (`control.audit_log`)
- Status email with a Success/Failed subject and a run summary table
- Daily schedule trigger
- Secrets stored in Key Vault, access through managed identity

## Pipelines

| Pipeline | Purpose |
|---|---|
| `PL_master` | Runs the full job and passes one shared run id to all child pipelines |
| `PL_source_to_silver_main` | Loops over active tables for one source system |
| `PL_source_to_silver_inner` | Loads a single table from source to Silver |
| `PL_silver_to_gold` | Runs the Gold notebooks |
| `PL_send_email` | Builds the status summary and calls the Logic App |

## Repository structure

```
pipeline/       ADF pipelines
dataset/        Parameterised datasets
linkedService/  Connections (ADLS, PostgreSQL, Azure SQL, Key Vault, Databricks)
trigger/        Daily schedule trigger
factory/        Global parameters
sql/            Control-table and sample-data scripts
```
