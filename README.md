# medallion-pipeline-pandas

A pandas and Parquet reference implementation of the Medallion Architecture
(Bronze → Silver → Gold). Same layer contracts as a Spark and Delta Lake build, runnable
on a laptop with no JVM.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=flat&logo=pandas&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-Storage-50ABF1?style=flat)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**What this is and is not.** It is a complete, tested, single-machine implementation of the
three-layer pattern: ingestion with metadata, standardization and validation, business
aggregations, written to partition-friendly Parquet. It is not a Spark job. There is no
PySpark or Delta dependency, and the repo was renamed from `spark-medallion-pipeline` to say
so. The Spark and Delta mapping is in the table at the end; the point of the repo is the
layer contracts, which are the same either way.

---

## 📋 Overview

- **🥉 Bronze:** raw ingestion with `_ingestion_timestamp`, `_source_system`, `_file_name`
- **🥈 Silver:** column standardization, multi-format date parsing, null handling, calculated fields, year/month/day partition columns
- **🥇 Gold:** daily sales summary, customer metrics with spend rankings, product metrics with revenue rankings

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA LAKEHOUSE (local Parquet)           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │   🥉 BRONZE  │    │   🥈 SILVER  │    │   🥇 GOLD    │     │
│  │ Raw Data    │───▶│ Cleaned     │───▶│ Aggregated  │     │
│  │ + Metadata  │    │ Validated   │    │ Analytics   │     │
│  │             │    │ Standardized│    │ Ready       │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│                                                             │
│  • Parquet format   • Data quality    • Daily summary      │
│  • Source tracking  • Type conversion • Customer metrics   │
│  • Ingestion time   • Deduplication   • Product metrics    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick start

```bash
pip install -r requirements.txt
jupyter notebook Medallion-Pipeline.ipynb     # run all cells
pytest -q                                      # transformation tests in tests/
```

The notebook generates synthetic transactions, writes each layer under
`medallion_lakehouse/`, and exports the three Gold tables to CSV.

---

## 📁 Project structure

```
medallion-pipeline-pandas/
├── Medallion-Pipeline.ipynb          # the pipeline, Bronze → Silver → Gold
├── config/pipeline_config.yaml       # paths, standardization rules, metadata columns
├── tests/test_medallion_pipeline.py  # fixtures and tests for each transformation
├── requirements.txt                  # pandas, numpy, pyarrow, pytest, PyYAML (+ plotting)
├── medallion_lakehouse/              # generated at run time
│   ├── bronze/transactions/
│   ├── silver/transactions/
│   └── gold/{daily_summary,customer_metrics,product_metrics}/
└── gold_*.csv                        # exported at run time
```

---

## 🔄 Transformations

### Bronze → Silver

| transformation | description |
|---|---|
| Column standardization | uppercase customer ids with separators removed, title-case product names, normalized regions and statuses |
| Date parsing | `YYYY-MM-DD`, `MM/DD/YYYY`, `DD-MM-YYYY`, `YYYY/MM/DD` |
| Null handling | `discount_pct` defaults to 0; notes normalized |
| Calculated fields | `gross_amount`, `discount_amount`, `net_amount` |
| Partition columns | `year`, `month`, `day` |

### Silver → Gold

| aggregation | metrics |
|---|---|
| Daily summary | transaction count, gross and net revenue, average order value, by day and region |
| Customer metrics | total orders, total spend, first and last purchase, spend rank |
| Product metrics | units sold, revenue, average price and discount, revenue rank |

---

## 🧪 Tests

`tests/test_medallion_pipeline.py` builds a small raw frame with the messy cases the Silver
layer has to handle (mixed id formats, four date formats, mixed-case regions and statuses,
nulls) and asserts each transformation's output. Run with `pytest -q`.

---

## 🔁 How this maps to Spark and Delta

| here | on Databricks / Spark |
|---|---|
| `pd.DataFrame` per layer | `DataFrame` per layer; same column contracts |
| `to_parquet` with `year/month/day` columns | `write.format("delta").partitionBy("year","month","day")` |
| metadata columns added in Bronze | same, plus `_metadata` file columns and Auto Loader checkpoints |
| fixture-based tests | same tests against a local SparkSession, or `pytest` with `chispa` |
| full rewrite per run | `MERGE INTO` for incremental and CDC loads |
| no catalog | Unity Catalog for governance and lineage |

Operationally a production build adds orchestration (Airflow or Databricks Workflows),
data-quality checks as a gate between layers (Great Expectations or Delta constraints), and
schema evolution handling. None of that changes the layer contracts above.

---

## 🔮 Future improvements

- [x] Unit tests for transformations
- [ ] Incremental and CDC processing
- [ ] Data-quality gate between layers
- [ ] Schema evolution handling
- [ ] A PySpark twin of the notebook with the same tests

---

## 👤 Author

**Brian Stratton**
Senior AI Engineer | Data Engineer | Doctoral Researcher, UMD Smith
[LinkedIn](https://www.linkedin.com/in/briankstratton/) | [GitHub](https://github.com/BrianKeith2027)

## 📄 License

MIT
