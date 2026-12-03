# Airflow + dbt + CSV → JSON + DuckDB

A portfolio-ready batch ELT pipeline orchestrated by Apache Airflow and transformed with dbt.

## What it does
1. Reads sample `customers.csv` and `sales.csv`.
2. Converts CSV inputs into JSON Lines files in `data/bronze/`.
3. Uses dbt + DuckDB to clean and transform the JSON data.
4. Builds a Gold customer sales summary table.
5. Exports the Gold table to `data/gold/customer_sales_summary.json`.
6. Runs through GitHub Actions and uploads outputs as a downloadable artifact.

**Storage design:** JSON Lines files are the Bronze/Silver interchange layer. DuckDB (`data/warehouse/sales.duckdb`) is the SQL execution and analytics database used by dbt. No PostgreSQL, NeonDB, or Docker is required.

## Run in GitHub Actions
Open **Actions** → **Airflow + dbt JSON/DuckDB Pipeline** → **Run workflow**. The workflow also runs daily at 02:00 UTC (10:00 AM Philippines time). Outputs are uploaded as the `pipeline-output` artifact for 14 days. GitHub-hosted runners are temporary, so outputs are not automatically committed to the repository.

## Local setup (Windows 11, Python 3.11)
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
$env:AIRFLOW_HOME = "$PWD\.airflow"
$env:PIPELINE_ROOT = "$PWD"
$env:DBT_PROFILES_DIR = "$PWD\dbt_project"
$env:DUCKDB_PATH = "$PWD\data\warehouse\sales.duckdb"
pip install "apache-airflow==2.10.5" --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.10.5/constraints-3.11.txt"
pip install -r requirements.txt
airflow db migrate
airflow dags test sales_json_duckdb_pipeline 2026-01-01
```

## Models
| Model | Layer | Purpose |
|---|---|---|
| `stg_customers` | Staging | Typed customer records from Bronze JSONL |
| `stg_sales` | Staging | Typed sales records from Bronze JSONL |
| `customer_sales_summary` | Gold | Revenue, order count and average order value per customer |

Only COMPLETED sales are included. dbt schema tests check unique/non-null identifiers and required fields; a singular test checks for negative sale amounts.

## Notes
Airflow's metadata database is temporary and separate from DuckDB. This GitHub Actions pattern is a lightweight portfolio demonstration, not a persistent production Airflow service.

## Download and inspect the DuckDB database

The DuckDB database is generated during each GitHub Actions run. It is intentionally **not committed to Git** because it is a generated binary output. The `.gitkeep` file only keeps the otherwise-empty `data/warehouse/` folder in the repository.

### 1. Download the pipeline artifact from GitHub

1. Open the repository's **Actions** tab.
2. Select **Airflow + dbt JSON/DuckDB Pipeline** from the workflows list.
3. Open the latest run with a **successful** status.
4. Scroll to the **Artifacts** section at the bottom of the run summary.
5. Download **pipeline-output**.
6. Extract the downloaded ZIP file.
7. Open `data/warehouse/` inside the extracted artifact. It should contain `sales.duckdb`.

> **Artifact availability:** GitHub Actions retains this artifact for 14 days. Run the workflow again to generate a fresh copy after it expires. The artifact contains the generated pipeline outputs; it does not permanently store them in the Git repository.

### 2. Open the database in DBeaver

1. Install and open [DBeaver Community](https://dbeaver.io/download/).
2. Choose **Database → New Database Connection**.
3. Search for and select **DuckDB**. If prompted, allow DBeaver to download the DuckDB driver.
4. In the connection settings, browse to the extracted `sales.duckdb` file as the database file.
5. Finish the connection and open the SQL Editor.

Try this query:

```sql
SHOW TABLES;
```

Then inspect the Gold customer summary:

```sql
SELECT *
FROM customer_sales_summary
ORDER BY total_revenue DESC;
```

The database file must remain at a location your computer can access. You can keep the extracted artifact in your project folder, for example `data/warehouse/sales.duckdb`.

### 3. Open the database with the DuckDB CLI (optional)

If you have the DuckDB command-line tool installed, open PowerShell in the folder containing the downloaded database and run:

```powershell
duckdb .\sales.duckdb
```

At the DuckDB prompt, run:

```sql
SHOW TABLES;

SELECT *
FROM customer_sales_summary
ORDER BY total_revenue DESC;
```

Type `.quit` to exit.

### 4. Understand the generated files

| File | Purpose |
|---|---|
| `data/bronze/*.jsonl` | Raw ingested customer and sales records |
| `data/gold/customer_sales_summary.json` | Exported Gold customer summary |
| `data/warehouse/sales.duckdb` | DuckDB database containing the built analytics table |

If `sales.duckdb` is missing from the artifact, check that the workflow run completed the **Run Airflow DAG** and **Upload pipeline output** steps successfully. The DuckDB file is created by the pipeline run, not by committing `.gitkeep`.

