---
title: "MATIS Road Accident Data Integration"
description: "Data engineering and analytics project focused on consolidating, standardizing and validating heterogeneous road accident datasets from multiple Excel sources."
weight: 3

categories:
  - "Data Engineering"
  - "Data Analytics & BI"

tags:
  - Python
  - Excel
  - ETL
  - Data Integration
  - Data Quality Frameworks
  - Data Standardization
  - Traceability

---

A data engineering and analytics project focused on integrating and standardizing 33 heterogeneous Excel datasets containing Portuguese road accident data from 16 different roads, provided by ANSR and APCAP between 2019 and 2023.

The project involved data cleaning, schema and field standardization, validation and consolidation of multiple sources into a consistent dataset suitable for subsequent analysis.


## Overview

- Source inventory and documentation of the available ANSR and APCAP datasets.
- Automated column and schema auditing across heterogeneous Excel files.
- Identification of structural differences between sources and reporting periods.
- Data normalization and standardization rules.
- Consolidation of normalized datasets into a common analytical dataset.
- Generation of consolidated CSV outputs for subsequent analysis.


## Architecture

![MATIS data pipeline architecture](/img/matis-data-architecture.png)

![MATIS Cross-cutting engineering practices: Testing, Logging, Type Checking and CI/CD](/img/matis-data-architecture-2part.png)



## Project Structure

```text
matis-road-accidents/
│
├── main.py
├── pyproject.toml
├── README.md
│
├── config/
│   ├── canonical_schema.yaml
│   └── column_mappings.yaml
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── src/
│   └── matis/
│       ├── __init__.py
│       ├── config.py
│       │
│       ├── extractor.py
│       ├── schema_mapper.py
│       ├── normalizer.py
│       ├── validator.py
│       ├── consolidator.py
│       ├── audit.py
│       └── pipeline.py
│
├── tests/
│   ├── test_schema_mapper.py
│   ├── test_normalizer.py
│   ├── test_validator.py
│   └── test_consolidator.py
│
├── audit/
│   ├── source_inventory.csv
│   ├── schema_audit.csv
│   ├── quality_report.csv
│   └── pipeline_runs.csv
│
├── notebooks/
│   └── data_profiling.ipynb
│
└── docs/
    ├── data_dictionary.md
    ├── source_mapping.md
    └── pipeline_architecture.md
```


## Data Quality & Traceability

The planned engineering workflow extends the current normalization pipeline with explicit data quality and traceability mechanisms.

Planned controls include:

- Missing-value monitoring.
- Duplicate detection.
- Schema consistency validation.
- Detection of inconsistent categorical values.
- Validation of standardized fields.
- Source-level traceability.
- Processing audit records.