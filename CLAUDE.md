# Project Codename

Deal data analysis pipeline for [deal name].

## Snowflake
- Account: mbyzjby-ku20877
- Database: PROJECT_CODENAME
- Role: PROJECT_CODENAME_ANALYST
- Warehouse: PROJECT_CODENAME_WH
- **Snowflake MCP is read-only** — use it for `SELECT` / `SHOW` / exploration. Loads, stages, `COPY INTO`, and other writes: **Snowflake CLI** (`snow …`). Model builds: **dbt** (`uv run dbt … --profiles-dir .`).

## Raw data
Egnyte path: S:\Deals\ProjectCodename\raw\

## dbt
Run dbt via uv from the repo root: e.g. `uv run dbt run --profiles-dir .`, `uv run dbt test --profiles-dir .`. Always pass `--profiles-dir .` so dbt finds `profiles.yml` in the repo root.

## Credentials (gitignored)
- `rsa_key.p8` — RSA private key, place in project root manually (never commit)
- `profiles.yml` — dbt connection profile, copied from `profiles.yml.example` at session start
