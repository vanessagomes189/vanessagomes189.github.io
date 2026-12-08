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

Automated AWS pipeline that ingests daily ECB exchange rates, transforms raw JSON data into Parquet on Amazon S3, and feeds a live Streamlit dashboard ([https://ecb-fx-monitor-demo.streamlit.app](https://ecb-fx-monitor-demo.streamlit.app)).

![ECB Exchange Rate Monitor — Dashboard Overview](/img/ECB_1.png)


## Who It’s For

* **Finance & Treasury Teams:** Monitor daily EUR exchange rates, compare periods, and estimate transaction cost impacts without relying on manual spreadsheets.
* **Cross-Border Businesses & E-Commerce:** Track currency volatility across key markets to support pricing, budgeting, and timing of international payments.
* **Data Engineers & Analytics Practitioners:** Use a clean reference example of an automated, serverless AWS ingestion pipeline (JSON to Parquet on S3) paired with an interactive Streamlit interface.


## AWS Stack Used

- **Amazon S3:** Stores date-partitioned `raw` (JSON) and `curated` (Parquet) data lake objects and supports object existence checks for idempotent writes when `ECB_FX_S3_BUCKET` is configured.
- **AWS Lambda:** Runs the ingestion and transformation handler (`EcbFxIngestionFunction`) in a serverless environment with a least-privilege IAM execution role.
- **AWS CDK:** Provisions the cloud infrastructure (`EcbFxPipelineStack` under `infra/`) in `eu-north-1`.
- **Amazon EventBridge Scheduler:** Triggers the daily ingestion schedule (`EcbFxDailySchedule`).
- **Amazon CloudWatch:** Used to verify and inspect Lambda execution logs during end-to-end cloud validation.

![ECB Exchange Rate Monitor — Dashboard Overview](/img/ECB_2.png)


## Testing & Quality

- Unit tests with `pytest` covering API client behavior, storage idempotency, Parquet transformation, data quality rules, and analytics edge cases.
- Code formatting and linting with `ruff`, static type checking with `mypy`, and CI workflows.


## Application Demo

<p>
  <a href="/video/ecb_monitor.mp4" target="_blank">
    Watch application demo ↗
  </a>
</p>

<video controls style="width: 100%; max-width: 850px; display: block; margin: 1.5rem auto;">
  <source src="/video/ecb_monitor.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>