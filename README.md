# Bike Weather Analytics

Bike Weather Analytics is a project for exploring how weather relates to Citi Bike usage in New York City. The project has currently only been scaffolded; the pipeline is in development.

## Planned data pipeline

The intended workflow is:

**Citi Bike trip data + Open-Meteo historical weather → Python and dlt ingestion → PostgreSQL → dbt transformations → Dagster orchestration → Power BI dashboards**

- **Citi Bike** provides trip records; **Open-Meteo** provides historical weather observations.
- **Python** will coordinate data collection and processing. **dlt** is the planned ingestion framework for loading source data.
- **PostgreSQL** will store ingested data for analysis.
- **dbt** will transform the raw data into models suitable for analysis.
- **Dagster** will orchestrate and monitor the pipeline.
- **Power BI** is the planned dashboard and reporting layer.

## Project status

This repository currently contains the initial directory layout and a Python dependency manifest. The ingestion modules, Dagster definitions, dbt project configuration, Docker files, `.env.example`, and test files are empty. There are no implemented ingestion, transformation, orchestration, PostgreSQL startup, or dashboard commands yet.

Python 3.13 or newer is specified in `pyproject.toml`. Dependencies include Dagster, dbt for PostgreSQL, dlt with PostgreSQL support, Psycopg, Requests, and python-dotenv. The dev dependency group includes pytest and SQLFluff. 

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── dashboards/
│   └── power_bi/
├── data/
│   └── raw/
│       └── citibike/
├── dbt/
│   ├── macros/
│   ├── models/
│   │   ├── intermediate/
│   │   ├── marts/
│   │   └── staging/
│   │       ├── citibike/
│   │       └── weather/
│   ├── seeds/
│   ├── snapshots/
│   ├── tests/
│   └── dbt_project.yml
├── docker/
│   └── postgres/
│       └── init/
├── src/
│   └── bike_weather/
│       ├── definitions.py
│       └── defs/
│           ├── dbt/
│           │   ├── assets.py
│           │   └── resources.py
│           └── ingestion/
│               ├── assets.py
│               ├── citibike.py
│               ├── resources.py
│               └── weather.py
├── tests/
│   ├── test_citibike.py
│   ├── test_database.py
│   └── test_weather.py
├── .env.example
├── compose.yaml
├── Dockerfile
├── pyproject.toml
└── uv.lock
```

## Setup

[uv](https://docs.astral.sh/uv/) and Python 3.13 or newer are needed to prepare the Python environment. The lockfile is present, so install the declared dependencies with:

```sh
uv sync
```

Environment variable names and values have not been defined: `.env.example` is empty. Do not assume database credentials or connection settings. Add local secrets to `.env` only after the project defines the required variables; `.env` files and `data/raw/` are excluded from Git.

## Running the pipeline

The repository does not yet support starting PostgreSQL, running ingestion, executing dbt, or launching Dagster: `compose.yaml`, `dbt/dbt_project.yml`, and the relevant Python source files are empty. These commands should be documented once their configuration and implementations exist.

## Tests

pytest is included in the development dependency group, and test file placeholders exist. The test files are currently empty, so there are no implemented tests to run yet.

## References

- [Citi Bike System Data](https://citibikenyc.com/system-data)
- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- [dlt documentation](https://dlthub.com/docs)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [dbt documentation](https://docs.getdbt.com/)
- [Dagster documentation](https://docs.dagster.io/)
- [Power BI documentation](https://learn.microsoft.com/power-bi/)
