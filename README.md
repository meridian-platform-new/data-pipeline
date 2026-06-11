# data-pipeline

Python ETL: app Postgres → Pandera validation → DuckDB (or Snowflake trial).

## Week 10 goals

- Extract / transform / load pipeline
- Kubernetes CronJob orchestration
- Prometheus metrics for pipeline runs
- Lineage diagram in platform-docs

## Local dev (Week 10+)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pipeline.run
```
