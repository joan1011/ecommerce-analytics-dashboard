# E-commerce Analytics Dashboard

A production-style business intelligence application built in Python — transforming raw transactional CSV data into an interactive analytics dashboard with real-time filtering, KPI tracking, and geographic visualizations.

---

## Dashboard

![E-commerce Analytics Dashboard](dashboard_screenshot.png)

> **Live metrics from 2023 data** — $3.4M total revenue across 4,635 orders, with year-over-year trend comparison, state-level choropleth map, category breakdown, and customer satisfaction analysis. All charts update in real time when the year/month filter changes.

---

## What This Project Demonstrates

| Area | Implementation |
|---|---|
| **Data Engineering** | ETL pipeline joining 6 relational CSV tables (orders, items, products, customers, reviews, payments) with datetime feature engineering and multi-level filtering |
| **Software Design** | 3-layer modular architecture separating data loading, metric calculation, and presentation — each independently testable and reusable |
| **Analytics** | YoY revenue growth, AOV, category market share, state-level penetration, delivery SLA analysis, satisfaction scoring |
| **Visualization** | Matplotlib for static charts, Plotly for interactive choropleth maps, Streamlit for the reactive web UI |

---

## Architecture

```
ecommerce_data/ (6 CSVs)
       │
       ▼
data_loader.py          ← EcommerceDataLoader: loads, cleans, joins, filters
       │
       ▼
business_metrics.py     ← BusinessMetricsCalculator: KPIs, trends, geo & satisfaction
       │                   MetricsVisualizer: matplotlib + plotly chart generation
       ▼
dashboard.py            ← Streamlit UI: filters → KPI cards → 2×2 chart grid → experience row
```

The presentation layer (`dashboard.py`) only calls `load_and_process_data()` and `generate_comprehensive_report()` — the modules are fully reusable in the notebooks without any changes.

---

## Key Findings (2023 Dataset)

- **$3.4M revenue** from 4,635 delivered orders — **$725 average order value**
- **Electronics dominates** at $1.4M (41% category share), followed by Home & Garden at $863K
- **California and São Paulo** are the highest-revenue states by significant margins
- **Average delivery time: 9.9 days** with an average review score of **4.1 / 5.0**
- 2023 revenue is slightly down vs 2022 (-2.5%), visible in the month-by-month trend overlay

---

## Tech Stack

- **Python** — pandas, numpy
- **Visualization** — matplotlib, seaborn, plotly (choropleth maps)
- **Dashboard** — Streamlit
- **Notebooks** — Jupyter (`EDA.ipynb` original → `EDA_Refactored.ipynb` modularized)

---

## Setup

```bash
pip install -r requirements.txt

# Interactive dashboard
streamlit run dashboard.py

# Notebook analysis
jupyter notebook EDA_Refactored.ipynb
```

### Configuring the analysis period (notebook)
```python
ANALYSIS_YEAR    = 2023   # year to analyse
COMPARISON_YEAR  = 2022   # year-over-year baseline
ANALYSIS_MONTH   = None   # set to 1–12 for a single month, or None for full year
```

---

## Module API

```python
from data_loader import load_and_process_data
from business_metrics import BusinessMetricsCalculator, MetricsVisualizer

loader, processed = load_and_process_data('ecommerce_data/')
sales  = loader.create_sales_dataset(year_filter=2023, status_filter='delivered')

calc   = BusinessMetricsCalculator(sales)
report = calc.generate_comprehensive_report(current_year=2023, previous_year=2022)

viz    = MetricsVisualizer(report)
viz.plot_revenue_trend()        # matplotlib figure
viz.plot_category_performance() # matplotlib figure
# choropleth map returned as a plotly Figure object
```
