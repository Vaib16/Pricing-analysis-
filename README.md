# Pricing Exceptions & Demand Forecasting

A Python project showing how to monitor a product catalogue without reviewing it line by line. Rule-based checks surface only the records that need attention, a competitor price index shows where prices drift out of line, and a time-series forecast projects demand.

**Data:** a public retail pricing dataset of 676 product-month records covering 52 products, monthly from 2017 to 2018, with each product's price alongside three competitor prices.

---

## What the project does

### 1. Data model
The raw file is split into a **products** dimension table (attributes that don't change) and a **facts** table (monthly price, quantity, competitor prices), a star-schema shape that loads cleanly into Power BI.

### 2. Validation checks
pandas checks for missing values, duplicate product-month rows, and negative prices or quantities.

### 3. Exceptions queue
Each product-month is flagged if:
- the price moved more than **20% month on month**, or
- the price sits more than **5% above** any of the three competitors.

Flagged rows are ranked (price jumps first, then the widest competitor gap) and written to `exceptions_queue.csv`, so review effort goes only to the records that need it.

### 4. Competitor price index
Own price ÷ best competitor price, tracked monthly by category, with a parity line at 1.0 to show which categories are priced above the market.

### 5. Demand forecast
Monthly units are aggregated by category and forecast with Holt-Winters exponential smoothing (statsmodels). Seasonal decomposition is applied when a category has at least 24 months of history. The sample category (garden tools, 19 months) uses a trend-only model with a rolling average.

### 6. Promotion impact
Promotion windows are detected as month-on-month price drops of 15% or more, then units and a gross-margin proxy are compared before, during and after each window.

---

## Tech stack
- **Python:** pandas, numpy, matplotlib, statsmodels
- **Jupyter Notebook**
- Star-schema CSV outputs designed to feed **Power BI**

## How to run
1. Save the dataset as `data/retail_price.csv`.
2. Open `Pricing.ipynb` and run all cells. Intermediate tables and the exceptions queue are written to `data/`.

## Files
| File | Purpose |
|---|---|
| `Pricing.ipynb` | Full workflow: data model, validation, exceptions queue, price index, forecast, promotion analysis |
| `README.md` | This document |

## Next steps
- Add cost data (COGS) for true margin figures instead of a proxy
- Build a Power BI report on the star-schema outputs, with exception alerts
- Add automated data-quality tests (e.g. Great Expectations) and scheduled runs

## License
MIT
