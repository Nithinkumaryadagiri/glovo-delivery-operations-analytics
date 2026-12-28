# Delivery Operations Analytics

Synthetic-data learning project built to prepare for the Glovo internship. Not production or employer work.

## Problem
Tracked delivery time, cancellation and courier utilisation by zone and hour, revealing where operations strain before customers feel it.

## Approach
- Diagnosed metric movements into demand, supply and distance components, turning descriptive reporting into actionable root causes.
- Automated recurring operational reporting with Python, replacing manual spreadsheet preparation for weekly reviews.

## Architecture
```mermaid
flowchart LR
 A[Synthetic records] --> B[Validation and deduplication]
 B --> C[Grouped analytics]
 C --> D[Summary and flags]
 B --> E[Monitoring: flagged rate]
```

## Run
`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring
Accepted count, flagged identifiers, per-group count, total and mean. In production: freshness, flagged rate, latency and drift alerts.
