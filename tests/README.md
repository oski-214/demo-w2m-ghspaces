# Tests for SSIS to Fabric Migration

This directory contains automated tests for validating the SSIS to Microsoft Fabric migration process.

## Test Structure

- `test_data_validation.py`: Tests for data quality and validation
- `test_etl_processes.py`: Tests for ETL pipeline processes and package migration

## Setup

Install dependencies:
```bash
pip install -r requirements.txt
```

## Running Tests

Run all tests:
```bash
pytest
```

Run with coverage:
```bash
pytest --cov=. --cov-report=html
```

Run specific test file:
```bash
pytest test_data_validation.py
```

Run specific test:
```bash
pytest test_data_validation.py::TestDataValidation::test_row_count_validation
```

## Test Coverage

Current test coverage includes:
- Data validation (row counts, nulls, data types)
- ETL process validation (extract, transform, load)
- SSIS package migration verification
- Stored procedure existence checks
