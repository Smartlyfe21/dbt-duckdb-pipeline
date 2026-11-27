# Automated Job Postings Pipeline (v1) - dbt + DuckDB

[![dbt build & publish](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml/badge.svg)](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml)
[![dbt Docs](https://img.shields.io/badge/dbt_docs-live-blue)](https://smartlyfe21.github.io/dbt-duckdb-pipeline/)

![dbt pipeline diagram](img/dbt_pipeline.png)

A public dbt + DuckDB pipeline over ~692k real job postings, rebuilt and republished automatically on pushes to the configured branch.

- Models the raw postings into tested, documented insight marts
- Publishes the docs site and the finished warehouse — open to anyone, no credentials
- Runs itself on GitHub Actions: on pushes to the configured branch and every Monday
- Supports manual pipeline execution through GitHub Actions

> **v1 of this pipeline** — everything free and local-friendly: DuckDB as the warehouse, GitHub Actions as the scheduler. [v2](https://github.com/Smartlyfe21/dbt-databricks-pipeline) rebuilds it production-grade on Databricks.

| What I Built              | How I Implemented                           | Where to Look                                                                                          |
| ------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **dbt pipeline**          | sources → cleaned model → insight marts     | [`analytics/models/`](analytics/models/)                                                               |
| **Data tests**            | `unique` / `not_null` on mart grains        | [`schema.yml`](analytics/models/schema.yml)                                                            |
| **Hosted dbt docs**       | lineage, descriptions, column tests         | [Live docs site](https://smartlyfe21.github.io/dbt-duckdb-pipeline/)                                   |
| **Public CI**             | build + test + publish on configured pushes | [Actions workflow](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml) |
| **Environments**          | local `dev` vs CI `prod` targets            | [`ci/profiles.yml`](ci/profiles.yml)                                                                   |
| **Published warehouse**   | one `ATTACH`, queryable by anyone           | [Query it](#query-the-published-warehouse)                                                             |
| **Data ingestion**        | automated raw Parquet downloads             | [`scripts/download_data.py`](scripts/download_data.py)                                                 |
| **Dependency management** | reproducible Python environment with `uv`   | [`pyproject.toml`](pyproject.toml), [`uv.lock`](uv.lock)                                               |

---

## ⚙️ The dbt Pipeline

Raw postings flow through three dbt layers — declared sources → cleaned staging views → insight marts — with tests gating every build. The DAG below is the whole flow:

![dbt dag diagram](img/dag_pipeline.png)

### Models

| Model             | What it contains                                          |
| ----------------- | --------------------------------------------------------- |
| `job_postings`    | Cleaned job-posting records used by the downstream models |
| `jobs_per_month`  | Monthly job-posting counts                                |
| `top_locations`   | Leading locations by job-posting count                    |
| `monthly_summary` | Monthly posting and remote-work metrics                   |

And the dbt features doing the work:

| dbt Feature                                  | How I Used It                                                                       |
| -------------------------------------------- | ----------------------------------------------------------------------------------- |
| Declared sources (no hardcoded paths in SQL) | [`sources.yml`](analytics/models/sources.yml) + `source('raw', 'job_postings')`     |
| Model dependencies                           | `ref()` everywhere downstream; dbt resolves order and parallelism                   |
| Materializations                             | project default `table`; staging override to `view`                                 |
| Data tests                                   | `unique` / `not_null` on mart grains in [`schema.yml`](analytics/models/schema.yml) |
| Environments                                 | local `dev` vs CI `prod` targets ([`ci/profiles.yml`](ci/profiles.yml))             |

`dbt build` compiles SQL, materializes models, and fails the run if an error-level test fails — same command locally and in CI.

---

## 🚀 Production

GitHub Actions runs the whole pipeline — no laptop required: [`.github/workflows/dbt_build.yml`](.github/workflows/dbt_build.yml)

| Trigger                       | What happens                             |
| ----------------------------- | ---------------------------------------- |
| Push to the configured branch | Full rebuild                             |
| Weekly (Monday)               | Scheduled rebuild — pipeline stays fresh |
| Manual (`workflow_dispatch`)  | Run button in the Actions UI             |

On each run, Actions:

1. Checks out the repository and installs deps with `uv`
2. Downloads raw Parquet
3. Runs `dbt build` with the committed CI profile (`prod`)
4. Publishes `prod.duckdb` as a GitHub Release asset

The badge at the top of this README links to the latest runs.

The finished warehouse is available under [GitHub Releases](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/releases/tag/warehouse).

---

<a id="query-the-published-warehouse"></a>

## 🦆 Query the published warehouse

No clone required. [Install DuckDB](https://duckdb.org/docs/installation/) (`brew install duckdb`), then from a `duckdb` session:

```sql
INSTALL httpfs;
LOAD httpfs;

ATTACH 'https://github.com/Smartlyfe21/dbt-duckdb-pipeline/releases/download/warehouse/prod.duckdb' AS jobs (READ_ONLY);

USE jobs;

SHOW TABLES;

SELECT * FROM top_locations;
SELECT * FROM monthly_summary;
SELECT * FROM jobs_per_month;
SELECT * FROM job_postings LIMIT 10;
```

> The database itself lives at the release asset URL, which works directly in `ATTACH`:
> [https://github.com/Smartlyfe21/dbt-duckdb-pipeline/releases/download/warehouse/prod.duckdb](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/releases/download/warehouse/prod.duckdb)

### Query the warehouse locally

Alternatively, follow [Run it yourself](#run-it-yourself) to build `data/prod.duckdb` locally, or download the published warehouse from [GitHub Releases](https://github.com/Smartlyfe21/dbt-duckdb-pipeline/releases/tag/warehouse).

From the repository root, open the locally built database:

```bash
duckdb -readonly data/prod.duckdb
```

Inside DuckDB, run:

```sql
SHOW TABLES;

SELECT * FROM top_locations;
SELECT * FROM monthly_summary;
SELECT * FROM jobs_per_month;
SELECT * FROM job_postings LIMIT 10;
```

---

## 📖 Docs

Docs are generated with `dbt docs generate` and published to GitHub Pages.

**→ [smartlyfe21.github.io/dbt-duckdb-pipeline/](https://smartlyfe21.github.io/dbt-duckdb-pipeline/)**

The site shows:

- The full **lineage graph** (sources → models → marts)
- **Model and column descriptions** from the YAML
- Which columns carry **tests**

The model descriptions and data tests live in [`analytics/models/schema.yml`](analytics/models/schema.yml).

---

<a id="run-it-yourself"></a>

## 💻 Run it yourself

With [Git](https://git-scm.com/) and [`uv`](https://docs.astral.sh/uv/) installed, clone the repository:

```bash
git clone https://github.com/Smartlyfe21/dbt-duckdb-pipeline.git
cd dbt-duckdb-pipeline
```

Install dependencies and download the raw data:

```bash
uv sync
uv run python scripts/download_data.py
```

Build the pipeline locally using the configured development profile:

```bash
cd analytics
uv run dbt build
```

Alternatively, use the committed CI profile to build the production DuckDB warehouse locally:

```bash
uv run dbt build --profiles-dir ../ci --target prod
```

### Optional docs locally

Generate and serve the dbt documentation:

```bash
uv run dbt docs generate
uv run dbt docs serve
```

For the production target using the committed CI profile:

```bash
uv run dbt docs generate --profiles-dir ../ci --target prod
uv run dbt docs serve --profiles-dir ../ci --target prod
```

---

## 📁 Project layout

```text
.
├── .github/workflows/dbt_build.yml    # public CI: build, test, publish
├── ci/profiles.yml                    # prod DuckDB target for Actions
├── data/                              # raw data + generated warehouses
├── docs/                              # dbt docs site (GitHub Pages)
├── analytics/
│   ├── dbt_project.yml                # dbt project configuration
│   ├── models/                        # sources, staging, marts, schema.yml
│   ├── macros/
│   └── seeds/
├── img/                               # pipeline and lineage diagrams
│   ├── dbt_pipeline.png
│   └── dag_pipeline.png
├── scripts/download_data.py           # fetch raw Parquet before build
├── src/dbt_duckdb_pipeline/
├── .gitignore
├── .python-version
├── pyproject.toml                     # Python project dependencies
├── uv.lock                            # dependency lock file
└── README.md
```

---

_My build for Project #1 of Luke Barousse's [dbt for Data Analytics & Engineering course](https://www.lukebarousse.com/) (lessons 1.01–2.02), following the [reference build](https://github.com/lukebarousse/dbt_Analytics_Engineering_Course/tree/main/project_1). Dataset: real job postings scraped daily._
