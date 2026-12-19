# Pricing Exceptions & Demand Forecasting

A Python project showing how to monitor a product catalogue without reviewing it line by line. Rule-based checks surface only the records that need attention, a competitor price index shows where prices drift out of line, and a time-series forecast projects demand.

**Data:** a public retail pricing dataset (Kaggle, "Retail Price Optimization") of 676 product-month records covering 52 products in 9 categories, monthly from January 2017 to August 2018, with each product's price alongside three competitor prices.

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

Flagged rows are ranked (price jumps first, then the widest competitor gap) and written to `exceptions_queue.csv`.

**Result:** 369 of 676 product-months (55%) were flagged, across 37 of the 52 products. 11 were price jumps; the rest were priced more than 5% above at least one competitor. Tightening the rule to "more than 10% above *all* three competitors" would cut the queue to 103 rows.

![Exception example: own price vs competitors](images/exception_example.png)

### 4. Competitor price index
Own price ÷ best competitor price, tracked monthly by category, with a parity line at 1.0 to show which categories are priced above the market.

**Result:** garden tools sat at parity in early 2017, then priced 20–70% above the cheapest competitor from May 2017 onwards, peaking around 1.68 in January 2018.

![Garden tools price index](images/garden_tools_price_index.png)

### 5. Demand forecast
Monthly units are aggregated by category and forecast with Holt-Winters exponential smoothing (statsmodels). Seasonal decomposition is applied when a category has at least 24 months of history. The sample category (garden tools, 19 months) uses a trend-only model with a rolling average.

**Result:** garden tools demand peaked in November 2017 (around 440 units) and declined through 2018; the trend-only forecast projects roughly 60–80 units a month for the following six months.

![Garden tools demand forecast](images/garden_tools_forecast.png)

### 6. Promotion impact
Promotion windows are detected as month-on-month price drops of 15% or more (with at least two months of data either side), then units and a margin proxy, (unit price − freight) × quantity, are compared before, during and after the window.

**Result:** 6 qualifying promotions were found. The deepest (watches1, a 28% price cut from June 2017) lifted sales from 8 units over the 2 months before to 50 units over the 4-month promotion (about 4 → 12.5 units a month), and the margin proxy rose from about €1,800 to €8,000. Sales stayed higher afterwards (27 units over 3 months).

![Promotion impact](images/promo_impact.png)

---

## Tech stack
- **Python:** pandas, numpy, matplotlib, statsmodels
- **Jupyter Notebook**
- Star-schema CSV outputs designed to feed **Power BI**

## How to run
1. Download the dataset from Kaggle and save it as `data/retail_price.csv` (the data is not included in this repository).
2. Open `Pricing.ipynb` and run all cells. Intermediate tables and the exceptions queue are written to `data/`.

## Files
| File | Purpose |
|---|---|
| `Pricing.ipynb` | Full workflow: data model, validation, exceptions queue, price index, forecast, promotion analysis |
| `images/` | Charts exported from the notebook |
| `README.md` | This document |

## Next steps
- Add cost data (COGS) for true margin figures instead of a proxy
- Build a Power BI report on the star-schema outputs, with exception alerts
- Add automated data-quality tests (e.g. Great Expectations) and scheduled runs

## License
MIT
