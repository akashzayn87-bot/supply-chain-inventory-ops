# 📦 Supply Chain & Inventory — Which Products Will Run Out?

> An inventory and supplier report for a Fashion & Beauty startup: which products need reordering, which supplier to trust, and which delivery to use.

![Python](https://img.shields.io/badge/Python-3.13-blue)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-green)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)

## The question

A makeup brand's warehouse keeps running low. They asked:

1. Which products will run out of stock soon?
2. Which supplier is the best?
3. Which delivery carrier is cheapest vs fastest?

## The data

- **Supply Chain Analysis** dataset (Kaggle)
- **100 products, 24 columns, 0 missing values**
- Columns: product type, SKU, price, products sold, revenue, stock levels, lead times, order quantities, shipping times/carriers/costs, supplier name, location, defect rates, and more

📌 **Assumption (stated clearly):** sales happened over a 30-day period. Daily demand = products sold / 30. Stock cover = stock levels / daily demand. Reorder point = daily demand × lead time.

## Key findings

| Finding | Number |
|---|---|
| Products needing reorder **now** | **82 out of 100** |
| SKU4 stock left | **0.17 days** (under 5 hours) |
| SKU9 stock left | 0.43 days |
| Best supplier | **Supplier 1** — 27 products, 14.8-day lead time, 1.80% defects |
| Worst supplier | Supplier 5 — 2.67% defect rate |
| Best carrier | **Carrier B** — cheapest ($5.51) AND fastest (5.30 days) |
| Slowest carrier | Carrier A — 6.14 days, same price |

- 💰 **Supplier 3 is cheapest on shipping ($4.79) but slowest (20.1 days)** — only for non-urgent stock
- 🚚 **Faster delivery does NOT cost more here** — all three carriers cost about $5.50

## Recommendation

**So the business should…**

- 🚨 **Reorder 82 products immediately** — the warehouse is nearly empty
- 🤝 **Give more orders to Supplier 1** (fastest, fewest defects) and fix or drop Supplier 5
- 🚚 **Ship everything with Carrier B** — cheapest and fastest; no trade-off
- 🔔 **Set a reorder alert:** order when stock hits daily demand × lead time, so this never happens again

## How I did it

1. Loaded the data in Python (pandas) on Kaggle
2. Health check: 0 missing values, no cleaning needed
3. Calculated daily demand, stock cover in days, and reorder point for every product
4. Built a supplier scorecard (products, lead time, defect rate, shipping cost)
5. Compared carriers on cost vs time (scatter chart + averages)

## Files

- `supply-chain-inventory-ops.ipynb` — full analysis with code, outputs and chart
- `README.md` — this file

## Tools

Python (pandas, matplotlib) · Kaggle Notebooks · Power BI dashboard (coming soon)

---

**Akash Surya** — Data Analyst aspirant · [LinkedIn](https://www.linkedin.com/in/akash-surya-15876b330) · [GitHub](https://github.com/akashzayn87-bot)
