# Zero-ETL Streaming, Data Contracts & OpenTelemetry Tail-Based Sampling

Authoritative guide for enforcing schema contracts at ingestion boundaries, Zero-ETL Kafka-to-Iceberg streaming, DuckDB CI quality gates, and cost-controlled OTel tail-based sampling.

---

## 1. Zero-ETL Streaming & Data Contracts

Treat producer-to-lakehouse schemas as formal versioned APIs (**Data Contracts**) validated before landing in Apache Iceberg:
- **Dead-Letter Quarantine**: Route schema-violating events to a quarantined DLQ topic rather than silently corrupting downstream ML feature tables.
- **DuckDB CI Quality Gate**: Run deterministic SQL assertions on sample Parquet/Iceberg batches inside pull requests:

```python
from __future__ import annotations

import duckdb

def assert_iceberg_batch_quality(parquet_path: str) -> None:
    """Deterministic CI gate verifying zero null keys and valid positive amounts."""
    with duckdb.connect(database=":memory:") as conn:
        violations = conn.execute(
            """
            SELECT COUNT(*) FROM read_parquet(?)
            WHERE tenant_id IS NULL OR amount_usd < 0
            """,
            [parquet_path],
        ).fetchone()
    if violations is None or violations[0] > 0:
        raise ValueError(f"Data contract failed: {violations[0] if violations else 'unknown'} invalid rows")
```

---

## 2. OpenTelemetry Collector Tail-Based Sampling (FinOps for Telemetry)

At high throughput (`growth-10k-rps`+), storing 100% of healthy `200 OK` traces wastes observability spend. Configure **Tail-Based Sampling** in the OpenTelemetry Collector so **100% of error/high-latency traces** are kept while healthy traffic is sampled at `5%`:

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: keep-all-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow-traces
        type: latency
        latency: { threshold_ms: 1000 }
      - name: probabilistic-healthy
        type: probabilistic
        probabilistic: { sampling_percentage: 5.0 }
```
