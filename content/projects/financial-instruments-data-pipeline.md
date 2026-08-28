---
title: "Financial Instruments Data Pipeline"
description: "End-to-end data engineering pipeline for extracting, transforming and validating financial instrument reference data."
weight: 1
personal_project: true
categories:
  - "Data Engineering"
tags:
  - Python
  - ETL 
  - Airflow
  - AWS
  - Azure
  - XML
  - Data Quality 
  - Observability
  - Pytest
  - CI/CD
  - GitHub Actions
  - Release Automation
---

## Overview

This personal project implements an end-to-end data engineering pipeline for processing financial instrument reference data.

The pipeline retrieves a remote data catalogue, identifies the required instrument dataset, downloads and extracts the source XML files, transforms the relevant records into a structured tabular dataset, validates the resulting output, and supports multiple storage backends.

The project was designed with maintainability and software engineering practices in mind, including modular ETL components, type hints, structured logging, automated tests, code quality checks and continuous integration.


## Architecture

![Financial instruments data pipeline architecture](/img/financial-data-architecture.png)

![Cross-cutting engineering practices: Testing, Logging, Type Checking and CI/CD](/img/financial-data-architecture-2part.png)



## What I Implemented

- Automated retrieval of a remote financial data catalogue and identification of the required instrument dataset.
- Download and extraction of compressed source files.
- Parsing of ISO 20022 XML records and extraction of the required financial instrument fields.
- Transformation of records into a consistent tabular structure.
- Validation of the generated output, including checks for empty datasets.
- Modular Extract, Transform and Load components organized through an object-oriented pipeline.
- Structured logging for pipeline execution and error tracking.
- Support for local, AWS S3 and Azure storage backends.
- Automated unit and integration testing.
- Code quality and continuous integration checks using GitHub Actions.



## Engineering Decisions

- **Modular ETL design:** the pipeline was organized around separate Extract, Transform and Load responsibilities, with a public `run_pipeline()` method coordinating the complete workflow.

- **Flexible XML namespace handling:** ISO 20022 elements were parsed using the wildcard namespace syntax (`{*}`), reducing dependency on a hard-coded namespace prefix.

- **Multiple record types:** the transformation logic handles records while producing a consistent output schema.

- **Output validation:** the pipeline validates the generated dataset before writing the final output, including checks to prevent the creation of an empty CSV.

- **Storage abstraction:** the storage layer supports local filesystem, AWS S3 and Azure storage modes, allowing the same pipeline logic to be reused across different storage backends.

- **Defensive network requests:** HTTP requests use explicit timeouts to avoid indefinitely waiting for unavailable external resources.



## Project Structure

The project is organized into modular components covering ETL processing, orchestration, data quality, observability, automated testing and CI/CD.

```text
.
├── .github/workflows/
│   ├── ci.yaml
│   └── release-please.yml
│
├── main.py
├── config.py
├── pipeline_processor.py
├── pipeline_orchestrator.py
│
├── data_quality.py
├── great_expectations_validation.py
│
├── logging_config.py
├── observability_utils.py
├── azure_monitor_observability.py
│
├── http_utils.py
│
├── dags/
│   └── financial_pipeline_dag.py
│
├── tests/
│   ├── test_pipeline_processor.py
│   ├── test_pipeline_orchestrator.py
│   ├── test_data_quality.py
│   ├── test_great_expectations_validation.py
│   └── test_azure_monitor_observability.py
│
├── pyproject.toml
└── uv.lock
```


## Testing & Quality

The project includes multiple layers of automated validation and code quality control:

- Unit and integration testing with `pytest`.
- Custom data quality validation and audit reporting.
- Additional validation using Great Expectations.
- Static type checking and code quality checks.
- Structured logging using `structlog`.
- Automated CI through GitHub Actions.
- Automated release workflow using Release Please.
- Dedicated tests for pipeline processing, orchestration, data quality and observability.


## Observability & Reliability

The pipeline includes dedicated components for monitoring and operational reliability:

- Structured application logging with `structlog`.
- Performance measurement utilities.
- Optional Azure Monitor / Application Insights telemetry integration.
- HTTP retry logic with exponential backoff.
- Dedicated automated tests for observability components.


## Storage Options

The pipeline supports multiple storage modes while keeping the ETL logic independent from the selected backend:

- **Local filesystem**
- **AWS S3**
- **Azure storage**

The storage mode is configurable, allowing the same processing pipeline to be reused across local and cloud environments.