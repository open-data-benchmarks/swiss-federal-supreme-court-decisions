# Swiss Federal Supreme Court Multilingual Decisions Dataset (DE/FR/IT)

> Multilingual Swiss Federal Supreme Court rulings in German, French, and Italian — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-118,443-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`118,443` total rows, `11.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/swiss-federal-supreme-court-decisions/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `bger-2023-4.parquet` | 118,443 | 11.44 MB | [Download Parquet](https://github.com/open-data-benchmarks/swiss-federal-supreme-court-dec |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `bger-2023-4.parquet` | 118,443 | 11.44 MB | column00, docref, url, date, year |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/swiss-federal-supreme-court-decisions/releases/download/v2026.12/bger-2023-4.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("bger-2023-4.parquet")
```

## Schema Preview (`bger-2023-4.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column00` | `VARCHAR` |
| `docref` | `VARCHAR` |
| `url` | `VARCHAR` |
| `date` | `VARCHAR` |
| `year` | `VARCHAR` |
| `proc_type` | `VARCHAR` |
| `merged_cases` | `VARCHAR` |
| `division` | `VARCHAR` |
| `division_type` | `VARCHAR` |
| `n_judges` | `VARCHAR` |
| `language` | `VARCHAR` |
| `length` | `VARCHAR` |
| `area_general` | `VARCHAR` |
| `area_intermediate` | `VARCHAR` |
| `area_detailed` | `VARCHAR` |
| `topic` | `VARCHAR` |
| `issue` | `VARCHAR` |
| `source_date` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-swlaw-d&utm_source=github&utm_medium=dataset&utm_campaign=swiss-federal-supreme-court-decisions) for structured `news` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mahdavi1202/swiss-federal-supreme-court-dataset-scd and original public platform records) and enriched with reproducible refresh tooling._
