# Logistics & Supply Chain Performance Analytics

> Part of my data analytics portfolio: [irshad480.github.io](https://irshad480.github.io/)

---

## 📌 Project Overview

A Power BI case study focused on **delivery performance, operational risk, and financial exposure** across a global supply chain.

The project uses the **DataCo Supply Chain Dataset** to analyze delivery outcomes across shipping modes, regions, markets, product categories, and customer segments.

The analysis combines **Python-based data validation, Power Query, DAX, and Power BI** to transform raw supply-chain data into an interactive business intelligence solution for identifying delivery risks and supporting operational decision-making.

---

## 🎯 Business Problem

The logistics operation experiences inconsistent delivery performance across different shipping modes and geographic markets.

Management needs visibility into:

- Overall delivery performance
- Major shipping-mode delay patterns
- Regional and market-level delivery risk
- Product categories with higher delay rates
- Sales associated with late orders
- High-risk operational segments
- Areas requiring further investigation and action

---

## 🎯 Project Objectives

### 1. Measure Delivery Performance
- On-Time Delivery Rate
- Late Delivery Rate
- Average Shipping Time
- Delivery Status Distribution

### 2. Identify Delay Drivers
- Shipping Mode
- Region
- Market
- Product Category
- Customer Segment

### 3. Quantify Business Impact
- Total Sales
- Total Profit
- Late-Order Sales
- Late-Order Profit
- Late-Order Sales %
- Late-Order Profit Margin

### 4. Identify High-Risk Areas
- Region × Shipping Mode
- Region × Product Category
- High-volume regions
- High financial-exposure regions

### 5. Develop Operational Recommendations
- Shipping-mode investigation
- Carrier and routing review
- Regional prioritization
- Fulfillment monitoring
- Product-category risk monitoring

---

## 📊 Dataset

- **Source:** DataCo Smart Supply Chain dataset. Constante, F., Silva, F., & Pereira, A. (2019). *DataCo Smart Supply Chain for Big Data Analysis*. Mendeley Data, V5. [https://doi.org/10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5)
- **Records:** 180,519
- **Unique Orders:** 65,752
- **Data Grain:** Order-item level
- **Delivery Status:** 4 categories

Multiple records can belong to the same `Order Id`, so duplicate Order IDs were retained.

---

## 🔍 Data Preparation & Validation

The dataset was validated using **Python and Pandas** before Power BI development.

- Data and column validation
- Missing-value analysis
- Duplicate-row validation
- Order ID analysis
- Delivery-status validation
- Late-delivery-risk validation
- KPI and financial cross-checking

No exact duplicate rows were identified.

---

## 🧮 Delivery Performance Methodology

- `Late_delivery_risk = 1` identifies late deliveries.
- `Advance shipping` and `Shipping on time` are treated as on-time outcomes.
- `Shipping canceled` records are excluded from delivery-rate denominators.
- Delivery rates are calculated at order-item level (the dataset's grain), while `DISTINCTCOUNT(Order Id)` is used for Total Orders.

**Late Delivery Rate:** 57.29%  
**On-Time Delivery Rate:** 42.71%  
**Average Shipping Time:** 3.50 days

---

## 📐 Key KPIs

| KPI | Result |
|---|---:|
| Total Orders | 65,752 |
| Total Sales | $36.78M |
| Total Profit | $3.97M |
| On-Time Delivery Rate | 42.71% |
| Late Delivery Rate | 57.29% |
| Average Shipping Time | 3.50 Days |
| Late-Order Sales | $20.13M |
| Late-Order Sales % | 54.71% |
| Late-Order Profit | $2.14M |
| Late-Order Profit Margin | 10.63% |
| Average Order Value | $559.45 |

---

## 📊 Power BI Dashboard

### 1. Delivery Performance Overview
- Overall delivery KPIs
- Delivery status distribution
- Late delivery by shipping mode
- Late-order sales by region

### 2. Root Cause Analysis
- Regional delivery performance
- Product-category performance
- Customer segment analysis
- Shipping-time analysis

### 3. Business Impact
- Sales and profit exposure
- Late-order sales by region
- Late-order profit by category
- Customer segment and monthly impact analysis

### 4. Recommendations
- Shipping-mode risk
- Regional financial exposure
- Region × Shipping Mode risk
- Product-category risk monitoring

---

## 🖥️ Dashboard Preview

### 1. Delivery Performance Overview

![Delivery Performance Overview](Assets/Dashboard_Overview.png)

### 2. Root Cause Analysis

![Root Cause Analysis](Assets/Dashboard_Root_Cause.png)

### 3. Business Impact

![Business Impact](Assets/Dashboard_Business_Impact.png)

### 4. Recommendations

![Recommendations](Assets/Dashboard_Recommendations.png)

---

## 🔎 Key Findings

- **57.29%** late-delivery rate
- **42.71%** on-time delivery rate
- **First Class:** 95.32% observed late-delivery rate
- **$20.13M** sales associated with late orders
- **54.71%** of total sales associated with late orders
- **Central Africa:** 57.96% observed regional late-delivery rate
- **Golf Bags & Carts:** 68.85% observed category late-delivery rate
- Several Region × Shipping Mode combinations show concentrated delivery risk

---

## 💡 Business Recommendations

### 01 — Investigate First Class Operations
Review carrier allocation, routing, fulfillment, and promised delivery windows.

### 02 — Prioritize High Financial Exposure
Focus operational investigation on high-volume regions with substantial late-order sales exposure.

### 03 — Investigate Region × Shipping Mode Risk
Review carrier performance, routing, fulfillment, and shipping allocation across high-risk combinations.

### 04 — Monitor Product Category Risk
Track categories with elevated delay rates within their regional and shipping contexts.

---

## ⚠️ Analytical Considerations

This project focuses on **descriptive and diagnostic analytics**.

The findings identify operational patterns, risk concentrations, associations, and financial exposure. They do not establish that delivery delays directly cause changes in profitability.

Additional operational data would be required for causal analysis.

---

## 🛠️ Technology Stack

- **Power BI** — Dashboard & Business Intelligence
- **DAX** — KPI and analytical measures
- **Power Query** — Data preparation
- **Python** — Data validation
- **Pandas** — Data analysis and validation
- **DataCo Supply Chain Dataset** — Source data

---

## 🚀 Project Workflow

1. Load and validate the DataCo dataset
2. Analyze data quality and structure using Python
3. Prepare data using Power Query
4. Build the Power BI data model
5. Develop DAX measures and KPIs
6. Validate Power BI results against Python calculations
7. Build the four dashboard pages
8. Identify operational and financial risk patterns
9. Develop business recommendations

---

## 📁 Project Structure

```text
Logistics-Supply-Chain-Performance-Analytics/
│
├── Assets/
├── Data/
├── Documentation/
├── PowerBI/
├── Python/
└── README.md
```

---

## 📈 Future Enhancements

- Carrier-level performance analysis
- Route-level delay analysis
- Predictive late-delivery modeling
- Delivery-risk scoring
- Automated high-risk alerts
- Cost-of-delay analysis
- What-if analysis for shipping-mode allocation

---

## 👤 Author

**Muhammed Irshad M K**

Junior Data Analyst | Power BI | SQL | Python

**Project Focus:** Supply Chain Analytics · Logistics Performance · Delivery Risk · Financial Impact · Business Intelligence

- 🌐 Portfolio: [irshad480.github.io](https://irshad480.github.io/)
- 💼 LinkedIn: [Muhammed Irshad M K](https://www.linkedin.com/in/muhammed-irshad-b21523360)
- 🐙 GitHub: [irshad480](https://github.com/irshad480)
- ✉️ Email: [muhd.irshad.mk@gmail.com](mailto:muhd.irshad.mk@gmail.com)
