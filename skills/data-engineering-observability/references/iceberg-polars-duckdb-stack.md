# Lean Data Lakehouse: Apache Iceberg, Polars & DuckDB

Authoritative manual for building high-throughput, zero-cluster-overhead data pipelines using Apache Arrow memory semantics, Polars lazy execution, DuckDB SQL analytics, and Apache Iceberg open tables.

---

## 1. Polars Lazy Execution (`LazyFrame`)

Unlike eager Pandas execution (which materializes intermediate copies and struggles with single-core GIL limits), **Polars** builds a query plan and applies predicate/projection pushdown before multithreaded Rust execution:

```python
from __future__ import annotations

import polars as pl

def transform_events_lazy(input_glob: str, output_parquet: str, min_amount: float) -> None:
    """Streams Parquet files lazily with predicate pushdown and zero-copy Arrow output."""
    lf = (
        pl.scan_parquet(input_glob)
        .filter(pl.col("status") == "SETTLED")
        .filter(pl.col("amount_usd") >= min_amount)
        .with_columns(
            pl.col("event_ts").dt.truncate("1h").alias("hour_bucket"),
        )
        .group_by(["tenant_id", "hour_bucket"])
        .agg(
            pl.col("amount_usd").sum().alias("hourly_revenue_usd"),
            pl.len().alias("tx_count"),
        )
    )
    # Streaming sink avoids OOM on datasets larger than host RAM
    lf.sink_parquet(output_parquet, compression="zstd")
```

---

## 2. DuckDB In-Process Analytical Engine

DuckDB acts as *"SQLite for Analytics"*, executing vectorized columnar SQL directly against Parquet and Apache Iceberg tables in S3/GCS or local storage, and seamlessly powering CI/CD data quality tests:

```python
from __future__ import annotations

import duckdb

def query_iceberg_snapshot(iceberg_metadata_path: str, tenant_id: str) -> list[tuple[str, float]]:
    """Queries an Apache Iceberg table directly without an external data warehouse."""
    with duckdb.connect(database=":memory:") as conn:
        conn.execute("INSTALL iceberg; LOAD iceberg;")
        rows = conn.execute(
            """
            SELECT hour_bucket::TEXT, hourly_revenue_usd
            FROM iceberg_scan(?)
            WHERE tenant_id = ?
            ORDER BY hour_bucket DESC
            LIMIT 24
            """,
            [iceberg_metadata_path, tenant_id],
        ).fetchall()
    return [(str(r[0]), float(r[1])) for r in rows]
```

---

## 3. Apache Iceberg Best Practices

| Capability | Operational Standard |
| :--- | :--- |
| **ACID & Time-Travel** | Pin analytical reads to snapshot IDs for deterministic ML feature reproducibility (`AS OF SYSTEM TIME`). |
| **Hidden Partitioning** | Define `days(event_ts)` transforms in table metadata so analysts never write brittle manual partition filters. |
| **Small-File Compaction** | Schedule periodic `rewrite_data_files` maintenance to compact streaming micro-batches into optimal 128–512 MB Parquet files. |
| **Catalog Governance** | Use an open REST Catalog (Polaris / Lakekeeper / Unity) so multiple engines share atomic table commits safely. |

---

## 4. Apache Iceberg v3 (Deletion Vectors), Polaris & Zero-Copy Arrow Pipelines

### 4.1 Iceberg Format Version 3 & Apache Polaris
- **Deletion Vectors (DVs)**: Replace v2 positional delete file proliferation (and expensive sort-merge read amplification) with compact **Roaring Bitmaps** (Puffin blobs or inline), enabling `O(1)` deleted-row skips during scans.
- **Native Row Lineage**: Format v3 tracks `_row_id` and `_last_updated_sequence_number` natively for downstream incremental CDC without brittle custom columns.
- **Maintenance & Polaris Credential Vending**: Use **Apache Polaris** REST Catalog for RBAC and short-lived scoped storage credential vending; pair `binpack` (streaming) or `sort`/`z-order` (off-peak analytical) `rewrite_data_files` with `remove_orphan_files` using a safe `>= 3 day` retention window.

### 4.2 Zero-Copy `DuckDB -> Arrow -> Polars` & `ADBC / Flight SQL`
Eliminate row-wise JDBC/ODBC serialization taxes by passing Apache Arrow C Data Interface buffers directly in memory or over gRPC (**Arrow Flight SQL** / **ADBC**):

```python
from __future__ import annotations

import duckdb
import polars as pl

def zero_copy_duckdb_to_polars(parquet_glob: str) -> pl.DataFrame:
    """Pushes aggregations to DuckDB and hands Arrow memory zero-copy to Polars."""
    with duckdb.connect(database=":memory:") as conn:
        arrow_tbl = conn.execute(
            "SELECT tenant_id, SUM(amount_usd) AS total FROM read_parquet(?) GROUP BY 1",
            [parquet_glob],
        ).fetch_arrow_table()
    return pl.from_arrow(arrow_tbl).lazy().filter(pl.col("total") > 1000).collect()
```

### 4.3 `PyIceberg` & JVM-Free Lakehouse Control
- Use **`PyIceberg`** in Python serverless workers/containers to inspect Iceberg v3 snapshots, prune manifests, and stream Arrow batches directly from **Apache Polaris** REST catalogs into Polars or DuckDB—zero JVM/Spark startup overhead.
- Pair **ADBC** drivers (replacing JDBC/ODBC row cursors) with **Arrow Flight SQL** over gRPC for line-rate columnar microservice reads.


