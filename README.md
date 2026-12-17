# Brawl Stars Mobile Game Match Logs & Brawler Metadata Dataset

> Competitive mobile gaming match logs, brawler pick/win rates, trophy tiers, and map metadata — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-328,457-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`328,457` total rows, `78.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/brawl-stars-mobile-game-logs/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `raw_battlelogs.parquet` | 305,393 | 48.70 MB | [Download Parquet](https://github.com/everyinfra/brawl-stars-mobile-game-logs/releases/dow |
| `player_metadata.parquet` | 22,736 | 29.26 MB | [Download Parquet](https://github.com/everyinfra/brawl-stars-mobile-game-logs/releases/dow |
| `bounded_player_retention.parquet` | 328 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/brawl-stars-mobile-game-logs/releases/dow |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `raw_battlelogs.parquet` | 305,393 | 48.70 MB | battleTime, event_id, event_mode, event_map, battle_mode |
| `player_metadata.parquet` | 22,736 | 29.26 MB | player_id, name, nameColor, trophies, highestTrophies |
| `bounded_player_retention.parquet` | 328 | 0.01 MB | first_log, D0R, D0_Sessions, D1R, D1_Sessions |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/brawl-stars-mobile-game-logs/releases/download/v2026.12/raw_battlelogs.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("raw_battlelogs.parquet")
```

## Schema Preview (`raw_battlelogs.parquet`)

| Column | Parquet Type |
| --- | --- |
| `battleTime` | `VARCHAR` |
| `event_id` | `VARCHAR` |
| `event_mode` | `VARCHAR` |
| `event_map` | `VARCHAR` |
| `battle_mode` | `VARCHAR` |
| `battle_type` | `VARCHAR` |
| `battle_result` | `VARCHAR` |
| `battle_duration` | `VARCHAR` |
| `battle_trophyChange` | `VARCHAR` |
| `battle_starPlayer_tag` | `VARCHAR` |
| `battle_starPlayer_name` | `VARCHAR` |
| `battle_starPlayer_brawler_id` | `VARCHAR` |
| `battle_starPlayer_brawler_name` | `VARCHAR` |
| `battle_starPlayer_brawler_power` | `VARCHAR` |
| `battle_starPlayer_brawler_trophies` | `VARCHAR` |
| `battle_teams` | `VARCHAR` |
| `battle_rank` | `VARCHAR` |
| `battle_players` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-brawl-b&utm_source=github&utm_medium=dataset&utm_campaign=brawl-stars-mobile-game-logs) — Monitor live mobile gaming community sentiment across YouTube, Reddit, and TapTap via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset robguilarr/brawl-stars-logs-and-metadata-2023 and original public platform records) and enriched with reproducible refresh tooling._
