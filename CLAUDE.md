# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the Streamlit dashboard (available at localhost:8501)
streamlit run dashboard.py

# Open notebooks
jupyter notebook EDA_Refactored.ipynb
jupyter notebook EDA.ipynb
```

No test framework or linter is configured in this project.

## Architecture

Three-module pipeline feeding into either the Streamlit dashboard or Jupyter notebooks:

**`data_loader.py`** → **`business_metrics.py`** → **`dashboard.py`** / notebooks

### data_loader.py
- `EcommerceDataLoader` loads 6 CSVs from `ecommerce_data/` (orders, order_items, products, customers, reviews, payments)
- `create_sales_dataset(year, month, status)` joins all tables and filters; this is the primary data access point
- `load_and_process_data()` is the convenience entry point used by dashboard and notebooks

### business_metrics.py
- `BusinessMetricsCalculator` computes KPIs: revenue/growth, product category performance, state-level geographic analysis, delivery times, and review scores
- `MetricsVisualizer` creates charts — uses **matplotlib** for static charts and **plotly** for interactive choropleth maps
- `generate_comprehensive_report()` is the main entry point that returns all metrics at once

### dashboard.py
- Streamlit app with global year/month sidebar filters that re-run the full pipeline on change
- Layout: 4 KPI cards → 2×2 chart grid (revenue trend, top categories, state choropleth, satisfaction vs delivery) → delivery/satisfaction summary row
- Custom CSS is injected inline at startup for styling KPI cards and trend indicators

### Notebooks
- `EDA.ipynb` — original exploratory analysis
- `EDA_Refactored.ipynb` — refactored version using the three modules above; use this as the reference for how modules are consumed
