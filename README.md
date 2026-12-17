# Business Data Management | IIT Madras

### Inventory and Pricing Insights for a Stationery Business

![Academic project](https://img.shields.io/badge/IIT%20Madras-BDM%20Capstone-8B1E24?style=flat-square)
![Excel](https://img.shields.io/badge/Microsoft-Excel-217346?style=flat-square)
![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-F2C811?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Retail%20Analytics-315B7D?style=flat-square)

An academic business analytics case study undertaken as part of the **IIT Madras BS Degree – Business Data Management (BDM) Capstone Project**. The study uses primary sales and inventory records from Shri Durga Store, a stationery retailer in Digha, Patna, to investigate short-term demand fluctuations and improve inventory planning through quantitative analysis.

**Author:** Aditya Raj  
**Observation period:** 1 January – 30 March 2026  
**Tools:** Microsoft Excel · Microsoft Power BI

---

## Project at a glance

| Metric | Reported result |
|:--|--:|
| Product-level sales records | 1,335 |
| Products analysed | 15 |
| Selling days | 89 |
| Units sold | 4,692 |
| Sales revenue analysed | ₹1,90,611.75 |
| A-class products | 8 |
| Revenue share of A-class products | 77.99% |

*Figures are from the final project report and viva presentation; they represent the observed study period, not annual business performance.*

## Business context

The store supplies notebooks, pens, paper and other educational and office stationery to students, teachers and local customers. Stock replenishment traditionally relied on practical experience. The project investigated two operational problems:

- **Demand fluctuation:** changing sales volumes make it difficult to plan purchases from historical monthly totals alone.
- **Inventory imbalance:** popular products can reach zero stock while other products require different levels of replenishment and monitoring.

The aim was to convert business records into practical, evidence-based recommendations rather than build a production inventory system.

## Dataset and analytical approach

The primary records cover product-level sales and inventory movements. The sales variables include date, product, category, quantity sold, MRP, discount, selling price and revenue. Inventory variables include opening stock, quantity received, quantity sold and closing stock.

| Stage | Approach |
|:--|:--|
| Data collection | Field visit, business records and owner interaction |
| Data preparation | Cleaning, normalization and product/date aggregation |
| Exploratory analysis | Sales trends, revenue contribution and inventory depletion |
| Demand forecasting | 7-day moving average and simple exponential smoothing |
| Forecast evaluation | Final 14-day holdout; MAE, RMSE and MAPE |
| Inventory prioritization | ABC/Pareto analysis by sales revenue |
| Replenishment planning | Economic Order Quantity (EOQ), safety stock and Reorder Point (ROP) |
| Communication | Excel calculations, Power BI visualizations and business recommendations |

## Results and visualizations

### 1. Demand trends

![Actual daily demand and seven-day moving average](Visualizations/demand-trends.png)

| Period | Units sold | Revenue |
|:--|--:|--:|
| January 2026 | 1,208 | ₹50,562.75 |
| February 2026 | 1,961 | ₹77,132.00 |
| March 2026 | 1,523 | ₹62,917.00 |
| **Total** | **4,692** | **₹1,90,611.75** |

February recorded the highest volume. Demand declined during the second half of March, illustrating the need to update short-term forecasts rather than rely on a fixed monthly average.

### 2. Demand forecasting

![Actual versus forecasted demand during the 14-day holdout](Visualizations/demand-forecasting.png)

| Forecasting method | MAE (units) ↓ | RMSE (units) ↓ | MAPE ↓ |
|:--|--:|--:|--:|
| 7-day moving average | 12.46 | 15.79 | 61.21% |
| **Simple exponential smoothing (α = 0.28)** | **10.23** | **13.58** | **60.33%** |

Simple exponential smoothing had lower error on the reported holdout and was selected for short-term planning. Both methods had high percentage errors; MAE and RMSE were the primary comparison metrics because low-demand days can distort MAPE.

### 3. Revenue and pricing insights

![Product-wise sales revenue from Power BI](Visualizations/revenue-analysis.png)

Product-level revenue varies with both sales quantity and selling price. The analysis distinguishes high-volume items from high-revenue items so that replenishment decisions do not depend on either measure alone. The project does not establish a causal pricing effect or a validated optimal price.

### 4. ABC inventory analysis

![ABC and Pareto analysis of product revenue](Visualizations/abc-analysis.png)

Eight A-class products contributed approximately **77.99% of total revenue**. The study recommends more frequent review of these items while maintaining appropriate controls for B- and C-class products.

### 5. Inventory depletion and replenishment

![Closing inventory levels and zero-stock instances](Visualizations/inventory-depletion.png)

The final report identifies 10 zero-closing-stock days for Reynolds Ball Pen and four for Classmate Notebook A4. Using EOQ, safety stock and ROP, the study develops product-specific replenishment suggestions. For example, scenario reorder points for these two items are approximately 52 and 26 units, respectively.

The replenishment calculations use **assumed** ordering cost (₹100/order), annual holding cost (20% of selling price), supplier lead time (3 days) and cycle service level (95%). These values are planning scenarios, not verified operating costs or guaranteed service outcomes.

## Business recommendations

- Maintain a rolling short-term demand forecast and update it as new sales arrive.
- Prioritize A-class inventory while also accounting for high-volume, lower-priced products.
- Use EOQ as an initial order-quantity guide and ROP as a replenishment trigger.
- Record actual supplier lead times, purchasing costs, holding costs and stockout-related lost sales to refine the models.

## Project planning and fieldwork

The original proposal includes a work breakdown structure and a planned Gantt timeline. The planning chart dates are in 2025, while the final report and viva describe a January–March 2026 observation period. The original dates are preserved; the planned timeline should not be read as the verified execution timeline for the final dataset.

<details>
<summary>View work breakdown structure and original Gantt chart</summary>

### Work breakdown structure

![Project work breakdown structure](Project%20Planning/work-breakdown-structure.webp)

### Original planned timeline

![Original 2025 project Gantt chart](Project%20Planning/gantt-chart.webp)

</details>

<details>
<summary>View selected fieldwork photographs</summary>

<p align="center">
  <img src="Assets/store-front.webp" alt="Storefront signage from the fieldwork" width="420" />
  <img src="Assets/store-interior.webp" alt="Stationery product shelving" width="230" />
</p>

The storefront image is cropped from an original fieldwork photograph; the interior shows the range of stationery products. Identifiable portraits, signed documents, payment QR codes and customer invoices are excluded from this package.

</details>

## Repository structure

```text
business-data-management/
├── README.md
├── Dashboard/
├── Data/
├── Presentation/
├── Reports/
├── Visualizations/
│   ├── demand-trends.png
│   ├── inventory-depletion.png
│   ├── revenue-analysis.png
│   ├── abc-analysis.png
│   └── demand-forecasting.png
├── Project Planning/
│   ├── gantt-chart.webp
│   └── work-breakdown-structure.webp
└── Assets/
    ├── store-front.webp
    └── store-interior.webp
```

The PNGs are original chart exports from the project archive, not newly simulated results. The repository includes dedicated folders for the dashboard, data, presentation and reports. Original workbooks, Power BI models, raw records and complete academic reports should be shared only after reviewing publication permissions and removing confidential information.

## Limitations

- The dataset covers approximately three months, which is insufficient to establish annual seasonality.
- Sales during stockouts may understate underlying demand; lost sales are not directly measured.
- Forecast performance is based on a limited holdout and may not generalize to future periods.
- EOQ and ROP depend on scenario assumptions rather than measured supplier and inventory costs.
- Recommendations are proposed decision-support measures; no realized profit increase or post-implementation improvement is established.

## Source materials and academic context

The reported results and methods are summarized from the author's *Inventory and Pricing Insights for a Stationery Business* final report (especially sections 2 and 3), mid-term report and viva presentation. The planning diagrams are from the original project materials. This is an individual academic case study and does not imply institutional endorsement of the business recommendations.

**Data and publication:** The original business data and field evidence were collected for academic purposes. Permission for unrestricted public redistribution has not been established in preparing this package. Review consent and course policies before publishing the store identity, photos or commercially sensitive aggregate figures. No license is granted for third-party business data or images by this README.

---

**Aditya Raj** · Business Data Management Capstone · IIT Madras BS Degree
