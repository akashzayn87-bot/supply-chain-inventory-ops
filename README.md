# Supply Chain & Inventory Ops — Makeup Brand

An inventory and supplier report for a Fashion & Beauty startup. It answers which products will run out of stock, which supplier to trust, and which delivery carrier to use.

## Dataset
- **Supply Chain Analysis** (Kaggle)
- 100 products, 24 columns, **0 missing values**
- Columns: product type, SKU, price, availability, products sold, revenue, demographics, stock levels, lead times, order quantities, shipping times/carriers/costs, supplier name, location, production volumes, manufacturing lead/costs, inspection results, defect rates, transport modes, routes, costs

## Assumption (stated clearly)
Sales happened over a 30-day period. Daily demand = products sold / 30. Stock cover = stock levels / daily demand. Reorder point = daily demand × lead time.

## What I did
1. Loaded the data in Python (pandas) on Kaggle.
2. Health check: 0 missing values, no cleaning needed.
3. Calculated daily demand, stock cover in days, and reorder point for every product.
4. Built a supplier scorecard (products, lead time, defect rate, shipping cost).
5. Compared carriers on cost vs time (scatter chart + averages).

## Key findings
- **82 out of 100 products need reordering NOW.** SKU4 has 0.17 days of stock left (under 5 hours), SKU9 has 0.43 days.
- **Supplier 1 is the best:** most products (27), fastest delivery (14.8 days), lowest defect rate (1.80%).
- **Supplier 5 is the worst:** highest defect rate (2.67%).
- **Supplier 3 is cheapest on shipping ($4.79) but slowest (20.1 days)** — only for non-urgent stock.
- **Carrier B is the best:** cheapest ($5.51) AND fastest (5.30 days). Carrier A is slowest (6.14 days) at the same price.
- **Faster delivery does NOT cost more here** — all three carriers cost about $5.50.

## Recommendation
**So the business should…**
- Reorder 82 products immediately — the warehouse is nearly empty.
- Give more orders to Supplier 1; fix or drop Supplier 5.
- Ship everything with Carrier B.
- Set a reorder alert: order when stock hits daily demand × lead time.

## Tools
Python (pandas, matplotlib), Kaggle Notebooks. Dashboard in Power BI (coming soon).

## Files
- Notebook: Supply chain analysis (stock cover + supplier scorecard + carrier chart)
- This README: the client question, the findings, and the final recommendation
