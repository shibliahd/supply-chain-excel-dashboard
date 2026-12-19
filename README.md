# Supply Chain Excel Dashboard

**📊 [Live interactive dashboard](https://shibliahd.github.io/dashboards/supply/)**: filter the data and hover any chart.

An Excel dashboard for a makeup brand's supply chain. Which suppliers and carriers cause quality problems, where is stock running out, and which shipping mode is cheapest?

**Tool:** Excel only. `SUMIFS`, `AVERAGEIFS`, `COUNTIF`, `INDEX`/`MATCH`, `LARGE`, `IFERROR`, an Excel Table and native charts. Every number on the dashboard is a live formula.

**Data:** 100 SKUs across skincare, haircare and cosmetics, with 5 suppliers, 3 carriers and 4 transport modes

📥 **[Download the workbook (supply_chain_dashboard.xlsx)](supply_chain_dashboard.xlsx)**

---

## What's in the workbook

| Sheet | What it does |
|---|---|
| **Dashboard** | 6 KPI tiles, a stock-risk box, the top 5 SKUs by revenue, and 4 charts |
| **Summary** | Results by product type, supplier, carrier and transport mode, built with `COUNTIF`, `SUMIFS` and `AVERAGEIFS` |
| **SKU Lookup** | Type any SKU in the yellow cell and `INDEX`/`MATCH` pulls up its 12 key details |
| **Data** | The original 100 rows as an Excel Table, plus 2 helper columns: *Failed inspection* and *Low stock* |
| **About** | Source, notes on the fields, and how to use the file |

The low-stock threshold (10 units) sits in one yellow input cell. Change it, and the whole stock-risk box updates.

## Key findings

1. **Only 23% of SKUs passed inspection.** 36% failed and 41% are still pending.
2. **Supplier 4 fails two-thirds of its inspections (67%).** Suppliers 1 and 3 fail about 1 in 5 (22% and 20%). Supplier 1 is also the biggest by revenue (27%) and has the lowest defect rate (1.80%).
3. **Carrier B is the most reliable carrier.** It has the lowest defect rate (**1.76%** vs 2.60–2.74%) and the lowest failure rate (**23%** vs 43–48%), and it already carries 43% of SKUs.
4. **Sea is the cheapest transport mode.** Average total costs are **418** per SKU, against **542–562** for air, rail and road.
5. **14 SKUs are close to running out** (under 10 units in stock). Together they account for **12%** of all units sold, and some sell 600 to 900+ units.
6. **Skincare drives the business** with **42%** of revenue (241.6K of 577.6K).

![Supplier inspection failures](images/supplier_fail.png)

![Carrier defect rates](images/carrier_defects.png)

![Transport costs](images/transport_costs.png)

## What I'd recommend

- **Put Supplier 4 on a quality plan,** or shift volume to Suppliers 1 and 3.
- **Move more volume to Carrier B.**
- **Use sea freight where lead times allow.** It's about 25% cheaper.
- **Restock the 14 low-stock SKUs first,** starting with the fast sellers.
- **Clear the pending inspections:** 41% of SKUs have no result yet.

---

## Data

| | |
|---|---|
| Source | [Supply Chain Analysis](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) by Harsh Singh, Kaggle |
| License | CC0: Public Domain |
| Rows | 100 SKUs, 24 columns (no blanks, no duplicates) |

**Notes on the data:**
- Defect rates are percentages (2.3 = 2.3%).
- I used the supplier "Lead time" column for lead times. The source also has a separate "Lead times" column.
- "Costs" is the total cost column as named in the source. No currency is given.
- Revenue is taken as given. In the source it isn't simply price × units sold.
- With only 100 SKUs, a group of 15–20 can swing a lot. Treat the supplier and carrier gaps as strong signals to check, not final verdicts.

## Project files

```
supply-chain-excel-dashboard/
├── supply_chain_dashboard.xlsx   the dashboard (open in Excel)
├── data/raw/                     original Kaggle CSV
└── images/                       charts used in this README
```

---

**About me:** I'm Shibli Ahmed. I spent 7+ years in brand and sales (KTM, Royal Enfield, JTI), and I'm finishing an MBA in MIS. See my other projects at [github.com/shibliahd](https://github.com/shibliahd).
