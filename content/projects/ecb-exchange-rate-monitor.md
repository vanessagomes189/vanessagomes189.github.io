---
title: "ECB — Exchange Rate Monitor"
description: "Serverless AWS FX data pipeline (S3, Lambda, CDK, EventBridge Scheduler, CloudWatch) and interactive Streamlit dashboard for monthly EUR exchange rate comparison, volatility tracking, and transaction cost simulation."
weight: 2
personal_project: true
categories:
  - "Data Engineering"
tags:
  - Python
  - AWS
  - AWS Lambda
  - AWS CDK
  - Amazon EventBridge Scheduler
  - Amazon CloudWatch
  - Amazon S3
  - Streamlit
  - Altair
  - Parquet
  - PyArrow
  - Pytest
  - Ruff
  - Mypy
  - CI/CD
  - GitHub Actions
---

## Overview

This personal project implements a daily ECB exchange rate ingestion pipeline and an interactive Streamlit dashboard for monthly EUR exchange rate comparison, volatility analysis, and transaction cost simulation.

It fetches daily reference rates from the European Central Bank (via the Frankfurter API), persists idempotent `raw` (JSON) and `curated` (Parquet) partitions by date locally or on Amazon S3, and provides a live public Streamlit demo (`https://ecb-fx-monitor-demo.streamlit.app`) backed by monthly Parquet datasets.

## AWS Stack Used

- **Amazon S3:** Stores date-partitioned `raw` (JSON) and `curated` (Parquet) data lake objects and supports object existence checks for idempotent writes when `ECB_FX_S3_BUCKET` is configured.
- **AWS Lambda:** Runs the ingestion and transformation handler (`EcbFxIngestionFunction`) in a serverless environment with a least-privilege IAM execution role.
- **AWS CDK:** Provisions the cloud infrastructure (`EcbFxPipelineStack` under `infra/`) in `eu-north-1`.
- **Amazon EventBridge Scheduler:** Triggers the daily ingestion schedule (`EcbFxDailySchedule`).
- **Amazon CloudWatch:** Used to verify and inspect Lambda execution logs during end-to-end cloud validation.

## What I Implemented

- Resilient HTTP client with retries and backoff for fetching ECB reference rates (`USD`, `CNY`, `GBP`, `BRL`, `CHF`, `JPY`).
- Idempotent date-partitioned ingestion (`year=YYYY/month=MM/day=DD`) writing raw JSON and typed Parquet files to local disk or Amazon S3.
- Serverless AWS CDK stack (`EcbFxPipelineStack`) provisioning the private S3 bucket, Lambda function (`EcbFxIngestionFunction`), and daily schedule (`EcbFxDailySchedule`) in `eu-north-1`.
- Pure analytical module (`src/ecb_fx/analytics.py`) for currency filtering, series summary statistics, sample standard deviation volatility, and baseline comparisons.
- Interactive wide-layout Streamlit dashboard (`app/streamlit_app.py`) with Executive Snapshot metrics, Altair daily movement chart, daily percentage table, and Business Insights cost simulation.
- Public demo deployment (`ecb-fx-demo`) hosting the Streamlit app, analytics module, and monthly Parquet datasets while keeping the full pipeline repository private.

## Engineering Decisions

- **Idempotency across local and S3 storage:** Checks existing local files or S3 objects before writing partitions so re-runs or non-trading days do not create duplicate or inconsistent outputs unless overwrite is explicitly enabled.
- **Average-vs.-average movement in Business Insights:** Compares period mean rates (`target_mean` vs. `baseline_mean`) so currency movement and simulated transaction costs stay consistent, returning `0.00%` and `€0.00` when comparing the same period.
- **Public demo mirror (`ecb-fx-demo`):** Publishes a lightweight demo repository with the Streamlit app, `analytics.py`, and monthly Parquet files while keeping the private pipeline codebase separated.
- **Explicit `sys.path` setup for Streamlit Cloud:** Inserts `src` into `sys.path` in `app/streamlit_app.py` without relying on editable installation (`pyproject.toml` / `-e .`), avoiding build and TOML parsing issues in cloud deployments.
- **Automated code quality and testing:** Runs `pytest`, `ruff`, and `mypy` checks to verify API error handling, Parquet schemas, idempotency, and analytical calculations.

## Testing & Quality

- Unit tests with `pytest` covering API client behavior, storage idempotency, Parquet transformation, data quality rules, and analytics edge cases.
- Code formatting and linting with `ruff`, static type checking with `mypy`, and CI workflows.