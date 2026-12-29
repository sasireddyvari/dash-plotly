# Dash and Plotly Dashboard

Interactive dashboard built with Plotly Dash and sample COVID reporting data.

**Status:** Application prototype.

## Problem and approach

Provides interactive visualization through Python without requiring a separate JavaScript frontend.

## Architecture / workflow

```text
CSV data → transformation → Plotly charts → Dash callbacks → browser dashboard
```

## Advantages and trade-offs

Provides interactive visualization through Python without requiring a separate JavaScript frontend.

The dashboard uses historical data for visualization practice; it is not a current public health source.

## Repository structure

`app.py`, `covid_rep.csv`, `requirements.txt`, `Procfile`.

## Installation and usage

Install compatible dependencies in an isolated environment, inspect `app.py` and run the local application.
