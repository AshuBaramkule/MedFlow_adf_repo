# MedFlow: ADF Repo

Metadata-driven data ingestion and orchestration for a healthcare lakehouse on Azure.

This repository holds the **Azure Data Factory** artifacts. The transformation notebooks live in the companion repo: [medflow-databricks]([https://github.com/<your-username>/medflow-databricks](https://github.com/AshuBaramkule/-medflow-adb-repo.git)).

## About

A hospital group stores data in an internal PostgreSQL system and receives lab and insurance data as partner CSV files. This project ingests both sources automatically, loads them through Bronze, Silver and Gold layers, logs every run, and emails a status summary.

One generic set of pipelines serves every table. A control table in Azure SQL Database defines what to load and how (full, merge or append), so adding a table means adding a row.

## Project Explanation

**The problem.** Data lived in different places, was combined manually, new data wasn't picked up automatically, and nobody noticed when reports went stale.

**What I built**

1. **Ingestion.** ADF copies data from PostgreSQL and from CSV files in ADLS into a landing area, using timestamped folders so no file is overwritten.
2. **Metadata-driven design.** A `table_config` table in Azure SQL says which tables to load, from where, and with which load type (full, merge or append). One generic pipeline serves every table, so adding a table means adding a row.
3. **Incremental loading.** A watermark table tracks the last load. Postgres is filtered by a watermark column, and CSV files by last-modified time.
4. **Transformation.** Reusable Databricks notebooks load landing to Bronze (append, full history), then Bronze to Silver (overwrite, merge or append). Gold tables (patient 360, hospital daily summary, lab test trends) were built from a source-to-target mapping document.
5. **Monitoring.** Every table load writes to an audit table. A Logic App sends an HTML summary email, with Success or Failed in the subject.
6. **Security and governance.** Secrets are in Key Vault, access uses managed identity, and tables are governed in Unity Catalog.
7. **Delivery.** ADF and Databricks are both integrated with GitHub, using feature branches and pull requests.
8. **Consumption.** There is a Databricks dashboard, a Genie agent, and Genie One for business users.

**Design decisions**

- **Why metadata-driven?** No code changes for new tables, consistent behaviour, and one place to control which tables run (`is_active`).
- **How are failures handled?** The failure path updates the audit row to Failed. A Fail activity then marks the pipeline as failed, so it doesn't falsely show Success.
- **How is one run's data grouped?** The master pipeline passes its own run id to every child pipeline, and the email reads all audit rows for that id.
- **How does the Silver merge work?** It merges on the key. Matched rows update every column except `insert_timestamp`, and unmatched rows are inserted.
- **What if no new file arrives?** The notebook exits cleanly with a "no new files" message, and the audit row shows Success with 0 records.

**Problems solved**

- Pipeline showed Success even when a table failed, fixed with a Fail activity.
- Incremental CSV run failed when there was no new file, fixed with a path check and a clean exit.
- Null merge keys broke the notebook parameters, fixed with `coalesce`.
- Azure SQL free tier timed out on first connection, fixed with activity retries.

## Architecture

```mermaid
flowchart LR
    subgraph SRC["Data Sources"]
        direction TB
        PG[("PostgreSQL")]
        BLOB[("Blob Storage")]
    end

    subgraph ORCH["Orchestration"]
        direction LR
        ADF1["ADF"]
        SQL[("SQL DB<br/>Metadata + Auditing")]
    end

    subgraph ING["Data Ingestion"]
        ADF2["ADF"]
    end

    subgraph TRN["Data Transformation"]
        direction LR
        TECH["Notebooks, Apache Spark,<br/>Delta Lake"]
        BRZ[("Bronze")] --> SLV[("Silver")] --> GLD[("Gold")]
        TECH --- BRZ
    end

    subgraph CON["Consumption"]
        direction TB
        DASH["Databricks Dashboard"]
        GENIE["Databricks Genie Agents"]
        G1["Databricks Genie ONE"]
    end

    subgraph CICD["CICD"]
        GH["GitHub"]
    end

    subgraph GOV["Governance and Security"]
        direction LR
        UC["Unity Catalog"]
        LA["Email with Logic Apps"]
        KV["Key Vault"]
    end

    PG --> ADF2
    BLOB --> ADF2
    ADF2 --> TRN
    TRN --> DASH
    TRN --> GENIE
    TRN --> G1

    ORCH <--> TRN
    ADF1 <--> SQL
    CICD <--> ING
    CICD <--> TRN
    GOV <--> TRN

    classDef bronze fill:#CD7F32,stroke:#222,color:#000
    classDef silver fill:#C0C0C0,stroke:#222,color:#000
    classDef gold fill:#FFD700,stroke:#222,color:#000
    class BRZ bronze
    class SLV silver
    class GLD gold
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
