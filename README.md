# BankDataToDatabaseTool

## Goal
Import and store bank transaction data (e.g. CSV exports from banking portals) into a structured database so it can be queried, aggregated, and used by other applications.

## Scope

### In scope
- Parsing bank data exports (CSV / CAMT.053 / similar formats)
- Validating and normalizing transactions
- Storing transactions in a database with deduplication
- Command-line interface to run imports

### Out of scope
- Bank API / screen scraping login automation
- Visualization or reporting (see BankDataVisualizationApp)
- Multi-user web interface

## Tech stack
- TBD

## Getting started
- Create the virtual environment: `python -m venv .venv`
- Activate it: `.venv\Scripts\activate` (Windows) or `source .venv/bin/activate` (Linux/macOS)
- Install dependencies: `pip install -r requirements.txt` (create this file when adding libraries)

## Status
- TBD
