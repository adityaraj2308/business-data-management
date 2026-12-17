# Data Dictionary

**Project:** Inventory and Pricing Insights for a Stationery Business  
**Academic context:** Business Data Management Capstone · IIT Madras BS Degree  
**Source:** `Shri_Durga_Store_Data.xlsx` (original project workbook)  
**Observation period:** 1 January–30 March 2026

This document describes the original workbook's schema and analytical variables. It contains no individual sales records, customer identifiers, invoices or payment details. The original workbook is not included in the public showcase package.

## 1. Dataset overview

| Attribute | Value |
|---|---|
| Sales records | 1,335 product-day rows |
| Inventory records | 1,335 product-day rows |
| Distinct products | 15 |
| Distinct sales dates | 89 |
| Currency | Indian rupee (INR) |
| Record granularity | One row per date and product in each detail sheet |
| Candidate join key | `Date` + `Product`, after date normalization |

The counts above were checked against the supplied workbook. A product-day row is not necessarily a customer transaction; zero-sales rows may be present.

## 2. Sales Data

Header row: 2. Data begins at row 3.

| Field (original header) | Type | Unit / format | Definition |
|---|---|---|---|
| `Date` | Date | Excel date; normalize to YYYY-MM-DD | Calendar date of the sales record. |
| `Day` | Text | Day of week | Weekday corresponding to the sales date. |
| `Product` | Text | Product label | Product or SKU description. |
| `Category` | Text | Category label | Product grouping used for analysis. |
| `Qty Sold` | Integer | Units | Quantity sold for the product on that date. |
| `MRP (₹)` | Decimal | INR per unit | Maximum retail price per unit. |
| `Discount (%)` | Numeric | Percentage points, 0–100 | Discount from MRP; e.g., a stored value of 5 means 5%. |
| `Selling Price (₹)` | Decimal | INR per unit | Selling price after discount. |
| `Revenue (₹)` | Decimal | INR | Product-day sales revenue; not profit. |

Expected relationships (subject to currency rounding):

- Selling price = MRP × (1 − Discount / 100).
- Revenue = Qty Sold × Selling Price.
- Daily sales demand proxy = sum of Qty Sold for each date.

## 3. Inventory Data

Header row: 3. Data begins at row 4.

| Field (original header) | Type | Unit / format | Definition |
|---|---|---|---|
| `Date` | Text date | DD-MMM-YYYY; normalize to YYYY-MM-DD | Calendar date of the inventory record. |
| `Product` | Text | Product label | Product or SKU description. |
| `Category` | Text | Category label | Product grouping. |
| `Opening Stock` | Integer | Units | Stock available at the beginning of the day. |
| `Qty Received` | Integer | Units | Stock received during the day. |
| `Qty Sold` | Integer | Units | Quantity sold during the day. |
| `Closing Stock` | Integer | Units | Recorded stock remaining at the end of the day. |

Expected stock balance: `Closing Stock = Opening Stock + Qty Received − Qty Sold`.

A zero-closing-stock day indicates that the recorded closing inventory reached zero. It does not establish the time of depletion or the number of sales lost.

## 4. Product Summary

Header row: 3. One row per product.

| Field (original header) | Type | Unit | Definition |
|---|---|---|---|
| `Product` | Text | — | Product description. |
| `Category` | Text | — | Product category. |
| `MRP (₹)` | Decimal | INR/unit | Product MRP listed in the summary. |
| `Disc (%)` | Numeric | Percentage points | Product discount listed in the summary. |
| `Jan Sales` | Integer | Units | Quantity sold in January 2026. |
| `Feb Sales` | Integer | Units | Quantity sold in February 2026. |
| `Mar Sales` | Integer | Units | Quantity sold during the observed March period. |
| `Total Sales` | Integer | Units | Sum of monthly quantities sold. |
| `Total Revenue (₹)` | Decimal | INR | Total product revenue over the study period. |
| `Stockout Days` | Integer | Days | Number of recorded zero-closing-stock days for the product. |

## 5. Trend Summary

Header row: 3. One row per summarized period.

| Field | Type | Definition |
|---|---|---|
| `Period` | Text | Month or partial-month reporting period. |
| `Total Units Sold` | Integer | Sum of units sold over the period. |
| `Avg Daily Units` | Numeric | Average daily units sold over the period. |
| `Interpretation` | Text | Qualitative description of the observed trend, not an independent measurement. |

## 6. Analytical and chart worksheets

| Worksheet | Fields / measures | Purpose |
|---|---|---|
| `Daily Demand` | Date; Sum of Qty Sold; 7-Day Moving Average | Aggregated daily sales and smoothed trend. |
| `Graph 1 Daily Demand` | Date; Sum of Qty Sold; 7-Day Moving Average | Chart-ready daily demand series. |
| `Graph 2 and 3 Forecast Analysis` | Date; Actual Demand; 7-Day MA Forecast; SES Forecast (α = 0.28); Model; MAE; RMSE | Fourteen-day holdout forecast comparison and error summary. Model metrics occupy a separate block on the sheet. |
| `Graph 4 ABC Pareto` | Product; Revenue (₹); Cumulative Revenue (%); ABC Class; 80% Threshold; 95% Threshold | Product revenue ranking and ABC classification. Percentage columns here use Excel fractions (0.8 = 80%). |
| `Graph 5 SS ROP` | Product; Safety Stock (Units); Reorder Point (Units) | Chart-ready scenario replenishment quantities. |

## 7. Derived metrics and analytical terminology

| Metric | Definition / calculation | Unit |
|---|---|---|
| Daily demand | Sum of observed units sold by date; a proxy for demand rather than unconstrained demand. | Units/day |
| 7-day moving-average forecast | Mean of the preceding seven daily observations. | Units/day |
| Simple exponential smoothing (SES) | Next forecast = α × current actual + (1 − α) × current forecast; reported α = 0.28. | Units/day |
| MAE | Mean absolute difference between actual and forecast quantities. | Units |
| RMSE | Square root of the mean squared forecast error. | Units |
| MAPE | Mean absolute percentage error; requires explicit handling of zero actual demand and is sensitive to low actuals. Reported in the final report. | % |
| Revenue share | Product revenue divided by total revenue. | % |
| Cumulative revenue share | Running sum of revenue shares after descending revenue sort. | % |
| ABC class | Workbook rule: A if cumulative share ≤ 80%; B if > 80% and ≤ 95%; C otherwise. | A/B/C |
| EOQ | Economic Order Quantity = √(2DS/H), where D is annual demand estimate, S is ordering cost and H is annual holding cost per unit. | Units/order |
| Safety stock | Buffer for demand uncertainty during lead time; scenario formula z × daily demand standard deviation × √L, assuming constant lead time and independent daily demand. | Units |
| ROP | Reorder Point = average daily demand × lead time + safety stock. | Units |

EOQ, safety stock and ROP are model outputs, not observations. The final report uses scenario assumptions for ordering cost, holding cost, supplier lead time and service level; these should be replaced with validated operating parameters before practical adoption.

## 8. Data quality and provenance notes

- Normalize the date columns before joining the sales and inventory sheets: the workbook stores dates differently in the two sheets.
- The sales sheet contains 1,335 distinct date-product keys, 89 dates and 15 products. Its recorded totals reproduce 4,692 units and INR 190,611.75 in revenue.
- A direct arithmetic check found 12 of 1,335 inventory rows that do not satisfy the expected stock-balance equation. Investigate stock adjustments, recording errors or other explanations before relying on those rows for inventory decisions. No source values were corrected here.
- The inventory worksheet includes a note indicating that restocking was tuned. Clarify which inventory values were directly observed, reconstructed or adjusted before describing the entire dataset as unmodified primary records.
- The workbook's chart-ready reorder points differ from some rounded examples in the portfolio README (e.g., 28 versus 26 for the A4 notebook and 53 versus 52 for the ball pen). Reconcile the calculation versions and rounding before using them operationally.
- Check for missing values, duplicate keys, negative quantities and inconsistent product labels when preparing a reproducible analysis. This dictionary is not a comprehensive data-quality audit.
- Three months of sales do not establish annual seasonality; observed sales can understate demand during stockouts.

## 9. Access and publication

The original workbook and Power BI model may contain commercially sensitive information. Publish only data authorized for redistribution or an explicitly labeled anonymized/synthetic derivative. If fields or values change in a public derivative, update this dictionary to document those changes. Academic use does not establish permission for unrestricted public redistribution.
