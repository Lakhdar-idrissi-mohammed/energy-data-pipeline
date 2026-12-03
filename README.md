# Energy Consumption Data Pipeline

A small ETL pipeline in Python that cleans raw energy meter data and prepares it for reporting in Power BI.

## What it does

1. **Ingest:** reads the raw `meter_data.csv`
2. **Clean:** converts timestamps to datetime, removes duplicate meter readings, and fills missing consumption values with a moving average
3. **Output:** writes `cleaned_data.csv` for reporting tools

## Tech stack

- **Python, Pandas:** data ingestion, duplicate removal, handling of missing values
- **Matplotlib:** trend chart (`energy_chart.png`)
- **Power BI:** interactive dashboard (`Dashboard.pbix`)

## Run it

    pip install pandas matplotlib
    python analysis.py

## Result

![Energy consumption chart](energy_chart.png)
