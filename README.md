# Pipeline ETL DataOps

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Pytest" src="https://img.shields.io/badge/pytest-Testing-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white">
</p>

Python ETL pipeline that extracts sales data from CSV, cleans and transforms it with pandas, then loads validated datasets into PostgreSQL.

Author: **Salaheddine Abbar**

## Core Principle

Transform before loading.

All data quality rules are applied in pandas before insertion into PostgreSQL. The database receives only clean, validated, analytics-ready data.

## Architecture

| Step | Tool | File |
| --- | --- | --- |
| Extract | `pandas.read_csv()` | `src/extract.py` |
| Transform | pandas cleaning and aggregation | `src/transform.py` |
| Load | SQLAlchemy + psycopg2 | `src/load.py` |
| Orchestration | Python runner + logging | `src/run.py` |
| Validation | pytest | `tests/` |
| Warehouse | PostgreSQL 15 | `docker-compose.yml` |

## Repository Structure

```text
src/
  extract.py
  transform.py
  load.py
  run.py
data/
  ventes.csv
tests/
  conftest.py
  test_transforms.py
  test_load.py
.github/
  workflows/
    ci.yml
docker-compose.yml
requirements.txt
pytest.ini
```

## Quick Start

Start PostgreSQL:

```bash
docker-compose up -d
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the ETL pipeline:

```bash
python src/run.py
```

Run tests:

```bash
pytest -v tests/test_transforms.py
pytest -v tests/test_load.py
pytest -v --cov=src --cov-report=term-missing
```

## Source Data

The input file is `data/ventes.csv`.

It contains 10 rows with 2 intentionally invalid records:

| Invalid case | Rule |
| --- | --- |
| Empty email | Removed by `clean()` |
| Negative amount | Removed by `clean()` |

Expected transformation results:

- Valid rows after cleaning: `8`
- Total revenue: `1290.40 EUR`
- Distinct months: `3`
- Monthly revenue:
  - January: `485.50`
  - February: `315.40`
  - March: `505.00`

## Environment

Default database URL:

```text
postgresql://etl_user:etl_secret@localhost:5432/warehouse
```

Override with:

```bash
export DATABASE_URL="postgresql://user:password@host:5432/database"
```

On PowerShell:

```powershell
$env:DATABASE_URL="postgresql://user:password@host:5432/database"
```

## Quality Checks

This project includes:

- Unit tests for transformation logic
- Integration tests for PostgreSQL loading
- Dockerized database environment
- GitHub Actions workflow
- Clear separation between extraction, transformation, loading, and orchestration

## What This Project Demonstrates

- Data engineering fundamentals
- Data quality validation before storage
- Python ETL project structure
- PostgreSQL loading workflow
- Docker-based local development
- Automated testing mindset
