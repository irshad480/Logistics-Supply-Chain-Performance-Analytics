<p align="center">
  <img src="Assets/banner.png" alt="LSCA — Logistics and Supply Chain Analytics" width="100%">
</p>

# Logistics & Supply Chain Performance Analytics (LSCA)

**Delivery Reliability · Operational Risk · Commercial Exposure · Business Intelligence**

> Part of my data analytics portfolio: [irshad480.github.io](https://irshad480.github.io/)

<p align="center">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
  <img alt="DAX" src="https://img.shields.io/badge/DAX-KPI%20Development-355643?style=for-the-badge">
  <img alt="Power Query" src="https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge">
  <img alt="Python" src="https://img.shields.io/badge/Python-Data%20Validation-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img alt="Data Modeling" src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-718A79?style=for-the-badge">
</p>

---

## 📌 Project Overview

**LSCA** is an interactive Power BI case study that evaluates delivery reliability, operational risk and financial exposure across a global supply chain. It uses the historical **DataCo Smart Supply Chain dataset** to compare shipping modes, destination regions, markets and product categories.

Python-based validation, Power Query, dimensional modeling and DAX are used to build a decision-support report with four interconnected analytical pages.

## 🎯 Business Problem

Inconsistent delivery performance makes it difficult to identify service failures, prioritize operational investigations and understand the commercial value associated with late orders. Management needs to distinguish between segments with high delay rates and those generating the greatest volume of delays or financial exposure.

## 🎯 Project Objectives

- **Measure delivery performance:** Distinct-order delivery rates, order outcomes, shipping duration and delay severity.
- **Diagnose operational risk:** Scheduled versus actual shipping days, shipping-mode performance, regional and category risk.
- **Quantify commercial exposure:** Gross and net sales, recorded profit, late-order sales exposure and margin comparisons.
- **Prioritize interventions:** Identify high-rate and high-volume delay segments and high-exposure regions.
- **Support management decisions:** Evidence-based recommendations, suggested owners and monitoring KPIs.

---

## 📊 Dataset

| Attribute | Details |
|---|---|
| Source | [DataCo Smart Supply Chain for Big Data Analysis (V5)](https://doi.org/10.17632/8gx2fvg2k6.5) |
| Period | January 2015 – January 2018 |
| Source records | 180,519 order lines |
| Distinct orders | 65,752 |
| Eligible orders | 62,897 non-cancelled orders |
| Data grain | Order-item level |
| Repository extract | [`LSCA_Analytical_Data.csv`](Data/LSCA_Analytical_Data.csv) — 16 analytical fields |
| Delivery outcomes | Late, early, on time, cancelled |
| Financial currency | USD |

Multiple order lines can share an Order ID. These records are retained to preserve product-level financial detail. The final year is incomplete and should not be compared with full years without adjustment.

The repository includes a reduced, uncompressed analytical CSV with compact delivery-status labels and financial fields rounded to cents. All 180,519 lines are retained; the notebook normalizes status labels and reconciles rounding differences against the original full-precision model totals. See [dataset notes](Data/README.md) and [validation notebook](Python/LSCA_Data_Validation.ipynb).

**Source citation:** Constante, F., Silva, F., & Pereira, A. (2019). *DataCo Smart Supply Chain for Big Data Analysis*. Mendeley Data, V5. DOI: 10.17632/8gx2fvg2k6.5.

## 🔍 Data Preparation & Validation

Python and Pandas were used to audit the dataset and cross-check the reporting metrics:

- Inspect data types, missing values, order-item IDs and distinct order IDs.
- Validate consistency of delivery status, late-risk flags and shipping durations within orders.
- Reconcile delivery statuses against scheduled and actual shipping days.
- Validate order-date coverage, delay distribution and financial totals.
- Compare order-level and order-line calculations to avoid inflated service metrics.
- Retain only analytical fields in the final reporting model; direct customer identifiers and contact details are excluded.

## 🧮 Delivery Performance Methodology

| Metric | Calculation / definition |
|---|---|
| Placed orders | Distinct count of Order IDs |
| Eligible orders | Late + early + on-time orders; excludes cancelled shipments |
| Late-delivery rate | Distinct late orders ÷ eligible orders |
| On-time or early rate | Distinct early and on-time orders ÷ eligible orders |
| Cancellation rate | Cancelled orders ÷ all placed orders |
| Mean late delay | Average actual days beyond schedule among late orders |
| Severe delay share | Orders at least 3 days late ÷ late orders |
| Gross sales | Sum of gross order-line sales, all statuses |
| Net sales | Sum of order-line sales after discounts |
| Late-order gross sales share | Gross sales associated with late orders ÷ total gross sales |
| Delivery-outcome margin | Recorded profit ÷ net sales for the selected outcome |

Service KPIs use **distinct orders**, while financial KPIs aggregate **order lines**. An order may span several product categories, so distinct-order counts across categories are non-additive.

---

## 🗂️ Data Architecture & Model

The Power BI semantic model uses a **star-schema design** with one order-line fact table, six dimensions and a centralized measure table.

| Table | Purpose |
|---|---|
| `Fact Lines` | Order IDs, shipping durations, delay days, quantities and financial values |
| `Dim Date` | Order-date, year, month and quarter analysis |
| `Dim Geography` | Market, region and country |
| `Dim Mode` | Shipping-mode analysis |
| `Dim Category` | Product-category diagnostics |
| `Dim Segment` | Customer-segment context |
| `Dim Status` | Delivery outcomes, service grouping and sorting |
| `LSCA Measures` | Centralized DAX calculations and display measures |

**8 model tables · 6 active, single-direction relationships · 86 DAX measures**

<p align="center">
  <img src="Assets/data-model.png" alt="LSCA star schema: Fact Lines, six dimensions, and the centralized DAX measures table" width="95%">
</p>

## 📐 Key KPIs

Full historical period, all markets and shipping modes:

| Delivery KPI | Result | Commercial KPI | Result |
|---|---:|---|---:|
| Placed orders | 65,752 | Gross sales | $36.78M |
| Eligible orders | 62,897 | Net sales | $33.05M |
| Late orders | 36,048 | Recorded profit | $3.97M |
| Late-delivery rate | 57.31% | Late-order gross sales | $20.13M |
| On time or early | 42.69% | Late-order gross sales share | 54.71% |
| Average shipping time | 3.50 days | Late-order margin | 11.83% |
| Mean late delay | 1.62 days | On-time/early margin | 12.29% |
| Severe late orders | 4,908 | Top two regions' late-order gross sales | $6.40M |
| Severe delay share | 13.62% | | |
| Cancelled orders | 2,855 | | |
| Cancellation rate | 4.34% | | |

## 🧮 DAX & Measure Framework

The final model contains **86 measures**, including core business KPIs, contextual rankings, dynamic insights, display formatting and recent-period sparklines.

| Measure group | Examples |
|---|---|
| Order performance | Placed orders, eligible orders, late rate, cancellation rate |
| Shipping diagnostics | Average actual days, average scheduled days, mean late delay, severe late share |
| Commercial analytics | Gross sales, net sales, recorded profit, late gross sales, margin gap |
| Context and rankings | Period late rate, rate benchmark, top two regional exposure, volume share |
| Dynamic insights | Highest-risk shipping mode, largest late-order volume, regional exposure, margin comparison |
| Visual support | Display measures, outcome/service mix, conditional colors and six-month sparklines |

### Selected DAX measures

```dax
Placed orders = DISTINCTCOUNT('Fact Lines'[OrderID])

Eligible orders = [Late orders] + [Early orders] + [On-time orders]

Late rate = DIVIDE([Late orders], [Eligible orders])

Severe late orders =
    CALCULATE([Late orders], KEEPFILTERS('Fact Lines'[DelayDays] >= 3))

Late gross share = DIVIDE([Late gross sales], [Gross sales])

Late margin = DIVIDE([Late profit], [Late net sales])
```

The model uses filter-context functions (`CALCULATE`, `KEEPFILTERS`, `ALLSELECTED`), distinct counting, iterator functions, safe division, ranking and dynamic text measures. Financial values remain numeric for aggregation and are formatted in USD.

- [Complete DAX measure dictionary](Documentation/DAX_Dictionary.csv)
- [Expected baseline KPI values](Documentation/Expected_KPIs.csv)
- [DAX validation queries](Documentation/Validate_KPIs.dax)

---

## 📊 Power BI Dashboard

| # | Dashboard page | Analytical focus |
|---|---|---|
| 01 | **Executive Overview** | Service reliability, monthly performance, outcome reconciliation and management priorities |
| 02 | **Delivery Diagnostics** | Scheduled vs actual shipping, delay severity, regional and category risk |
| 03 | **Commercial Exposure** | Regional sales exposure, profitability comparisons and category economics |
| 04 | **Action Center** | Evidence, recommended actions, responsible business functions and monitoring measures |

## 🖥️ Dashboard Preview

### 01 — Executive Overview

![Executive Overview](Assets/executive-overview.png)

### 02 — Delivery Diagnostics

![Delivery Diagnostics](Assets/delivery-diagnostics.png)

### 03 — Commercial Exposure

![Commercial Exposure](Assets/commercial-exposure.png)

### 04 — Action Center

![Action Center](Assets/action-center.png)

## ⚙️ Interactive Reporting & Design

- Four analytical pages with horizontal page navigation.
- Synchronized **Period (year), Market and Shipping mode** slicers.
- Reset filters controls on all four pages.
- Dynamic KPI values, period benchmarks, management evidence and recent six-month sparklines.
- Combined volume/rate trends, proportional outcome bars and diagnostic tables.
- Conditional risk colors, forest-green outlines and a sage/ivory visual identity.

---

## 🔎 Key Findings

| Finding | Evidence |
|---|---|
| Delivery reliability gap | 36,048 of 62,897 eligible orders were late (57.31%). |
| Premium service risk | First Class recorded a 100% late rate among eligible orders; 1 day scheduled versus 2 days actual. |
| Volume concentration | Standard Class had the largest late-order count (14,995), despite a lower late rate of 39.85%. |
| Delay severity | 4,908 orders were at least 3 days late (13.62% of late orders). |
| Regional exposure | Western Europe ($3.29M) and Central America ($3.11M) accounted for $6.40M combined late-order gross sales. |
| Commercial exposure | $20.13M, or 54.71% of gross sales, was associated with late orders. |
| Margin comparison | Late-order margin was 11.83% versus 12.29% for early/on-time orders, a difference of 0.46 percentage points. |

## 💡 Business Recommendations

| Priority area | Recommended action | Monitor |
|---|---|---|
| Service promise | Review First Class promised shipping windows and investigate fulfillment constraints. | Late-delivery rate |
| Volume concentration | Prioritize high-volume Standard Class delays and investigate process bottlenecks. | Late-order count |
| Regional exposure | Review order mix and operational performance in high-exposure regions. | Late-order gross sales |
| Delay severity | Investigate long schedule overruns and test targeted interventions. | Severe delay share |
| Commercial outcomes | Review margin mix by delivery outcome without assuming a causal loss. | Net sales margin |
| Measurement quality | Maintain distinct-order calculations, cancellation exclusions and reconciliation checks. | KPI reconciliation |

## ⚠️ Analytical Considerations

LSCA is a historical **descriptive and diagnostic analytics** case study. Observed risk concentrations and margin associations do not establish causal root causes. Late-order gross sales represent **commercial exposure, not realized financial loss**. Additional carrier, route, cost and operational event data would be needed to establish causes or quantify the cost of delays.

---

## 🛠️ Technology Stack

| Tool / method | Application |
|---|---|
| Microsoft Power BI Desktop | Interactive reporting, visualization and navigation |
| DAX | Distinct-order KPIs, financial measures, rankings, dynamic insights and conditional formatting |
| Power Query (M) | Analytical data preparation and imported model tables |
| Python | Source-data audit and independent KPI calculations |
| Pandas | Grouping, deduplication checks, aggregation and reconciliation |
| Jupyter Notebook | Reproducible data-validation workflow |
| Dimensional modeling | Star schema, relationships and reusable measures |
| PBIP / PBIR | Editable report and semantic-model project structure |

## 🚀 Project Workflow

**DataCo dataset → Python/Pandas validation → Analytical data preparation → Power Query / Power BI model → DAX measures → KPI reconciliation → Interactive dashboards → Management recommendations**

## 📁 Project Structure

```text
Logistics-Supply-Chain-Performance-Analytics/
├── Assets/
│   ├── banner.png
│   ├── executive-overview.png
│   ├── delivery-diagnostics.png
│   ├── commercial-exposure.png
│   ├── action-center.png
│   └── data-model.png
├── Data/
│   ├── LSCA_Analytical_Data.csv
│   └── README.md
├── Documentation/
│   ├── DAX_Dictionary.csv
│   ├── Expected_KPIs.csv
│   └── Validate_KPIs.dax
├── PowerBI/
├── Python/
│   └── LSCA_Data_Validation.ipynb
└── README.md
```

Use Power BI Desktop to explore the report in `PowerBI/`. Static dashboard previews are available above. The source dataset is available through the cited DOI; avoid publishing unnecessary customer personal data.

## 📈 Future Enhancements

Subject to availability of additional operational data:

- Carrier and route-level diagnostics.
- Delivery-risk prediction and validation.
- Cost-of-delay estimation and service-level scenario analysis.

---

## 👤 Author

**Muhammed Irshad M K**  
Junior Data Analyst | Power BI | SQL | Python

| Contact | Link |
|---|---|
| 🌐 Portfolio | [irshad480.github.io](https://irshad480.github.io/) |
| 💼 LinkedIn | [Muhammed Irshad M K](https://www.linkedin.com/in/muhammed-irshad-b21523360) |
| ✉️ Email | [muhd.irshad.mk@gmail.com](mailto:muhd.irshad.mk@gmail.com) |
