# Logistics & Supply Chain Performance Analytics

## Project Case Study

## 1. Executive Summary

This project analyzes supply-chain delivery performance, operational risk, and financial exposure using the DataCo Supply Chain Dataset.

The analysis combines Python and Pandas for data validation with Power Query, DAX, and Power BI for data preparation, KPI development, and interactive dashboard analysis.

The project evaluates delivery performance across shipping modes, regions, product categories, and customer segments, while also measuring the sales and profit associated with late orders.

The analysis identified a **57.29% late-delivery rate**, with **$20.13M in sales associated with late orders**. These findings were used to identify areas requiring further operational investigation and to develop recommendations around shipping modes, regional exposure, and product-category risk.

## 2. Data & Methodology

### Dataset

- **Source:** DataCo Supply Chain Dataset
- **Records:** 180,519
- **Unique Orders:** 65,752
- **Data Grain:** Order-item level
- **Delivery Status:** 4 categories

Because the dataset operates at order-item level, multiple records can belong to the same `Order Id`. Order-level metrics therefore use `DISTINCTCOUNT(Order Id)` where appropriate.

### Data Validation

Python and Pandas were used to validate the dataset before Power BI development.

Validation included:

- Data and column validation
- Missing-value analysis
- Duplicate-row validation
- Order ID analysis
- Delivery-status validation
- Late-delivery-risk validation
- KPI and financial cross-checking

No exact duplicate rows were identified.

### Delivery Methodology

`Late_delivery_risk = 1` identifies late deliveries.

For delivery-rate calculations:

- `Advance shipping` and `Shipping on time` are treated as successful delivery outcomes.
- `Shipping canceled` records are excluded from the delivery-rate denominator.
- `DISTINCTCOUNT(Order Id)` is used for Total Orders.

The resulting overall delivery metrics are:

- **Late Delivery Rate:** 57.29%
- **On-Time Delivery Rate:** 42.71%
- **Average Shipping Time:** 3.50 days

## 3. KPI Definitions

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

## 4. Dashboard Analysis

### 4.1 Delivery Performance Overview

The Delivery Performance Overview provides a high-level view of overall delivery performance and operational exposure.

The page focuses on:

- Overall delivery KPIs
- Delivery status distribution
- Late delivery by shipping mode
- Late-order sales by region

The analysis shows an overall **57.29% late-delivery rate** compared with a **42.71% on-time delivery rate**, with an average shipping time of **3.50 days**.

The shipping-mode analysis highlights differences in observed late-delivery performance between shipping modes. Regional analysis further shows that late orders represent a significant financial exposure across the supply chain.

This page establishes the overall performance baseline used for the deeper diagnostic analysis in the following dashboard pages.

## 5. Root Cause Analysis

The Root Cause Analysis page examines delivery performance across operational and customer dimensions to identify areas associated with higher delay rates.

The analysis covers:

- Regional delivery performance
- Product-category performance
- Customer segment analysis
- Shipping-time analysis

The analysis identified variation in observed delivery performance across regions and product categories. **Central Africa recorded a 57.96% observed regional late-delivery rate**, while **Golf Bags & Carts recorded a 68.85% observed category late-delivery rate**.

Shipping-time analysis provides additional context for understanding delivery performance, while customer-segment analysis helps identify whether delay patterns differ across customer groups.

These results are used as diagnostic signals for further investigation rather than as evidence of direct causation.

## 6. Business Impact

The Business Impact page connects delivery performance with financial outcomes.

The analysis focuses on:

- Sales and profit exposure
- Late-order sales by region
- Late-order profit by product category
- Customer-segment impact
- Monthly financial impact

Late orders were associated with **$20.13M in sales**, representing **54.71% of total sales**. Late-order profit was **$2.14M**, with a **10.63% late-order profit margin**.

The regional and category-level analysis helps identify where delivery delays coincide with greater financial exposure. This allows operational risk to be evaluated alongside its potential business impact rather than using delivery rate alone.

The results support prioritization of areas for further operational investigation.

## 7. Business Recommendations

The dashboard analysis identifies several areas that warrant operational investigation and monitoring.

### 7.1 Investigate Shipping-Mode Risk

Review carrier allocation, routing, fulfillment processes, and promised delivery windows for shipping modes with elevated observed late-delivery rates.

### 7.2 Prioritize High Financial Exposure

Focus operational investigation on regions with substantial late-order sales exposure, particularly where high order volume coincides with delivery risk.

### 7.3 Investigate Region × Shipping Mode Risk

Examine combinations of regions and shipping modes where delivery risk is concentrated. This can support more targeted reviews of carrier performance, routing, fulfillment, and shipping allocation.

### 7.4 Monitor Product-Category Risk

Track product categories with elevated delay rates within their regional and shipping contexts to identify recurring operational patterns.

These recommendations are intended as areas for investigation and monitoring rather than definitive causal conclusions.

## 8. Technical Implementation

The project combines Python, Pandas, Power Query, DAX, and Power BI across the analytical workflow.

### Python & Pandas

Python and Pandas were used for initial data validation and analytical cross-checking.

The validation process included:

- Dataset and column validation
- Missing-value analysis
- Duplicate-row validation
- Order ID analysis
- Delivery-status validation
- Late-delivery-risk validation
- KPI and financial cross-checking

### Power Query

Power Query was used to prepare and transform the dataset before analysis in Power BI.

### DAX

DAX was used to develop reusable analytical measures and KPI calculations for delivery performance, sales, profit, and late-order exposure.

### Power BI

Power BI was used to build the semantic model and four interactive dashboard pages covering delivery performance, root-cause analysis, business impact, and recommendations.

### Validation Workflow

Power BI results were cross-checked against Python calculations to improve consistency between the data-validation layer and the dashboard layer.

The overall workflow was:

1. Load and validate the dataset
2. Prepare the data
3. Build the Power BI model
4. Develop DAX measures
5. Validate KPI results
6. Build dashboard pages
7. Analyze operational and financial patterns

## 9. Analytical Limitations & Conclusion

### Analytical Limitations

This project focuses on **descriptive and diagnostic analytics**.

The analysis identifies delivery patterns, risk concentrations, associations, and financial exposure. It does not establish that delivery delays directly cause changes in profitability.

Additional operational data would be required for causal analysis, including information such as carrier performance, routes, fulfillment operations, and other operational factors.

### Conclusion

The analysis provides a structured view of supply-chain delivery performance and its associated financial exposure.

The results show a **57.29% observed late-delivery rate** and **$20.13M in sales associated with late orders**. The dashboard analysis further identifies differences across shipping modes, regions, product categories, and other operational dimensions.

By combining data validation in Python with Power BI-based diagnostic analysis, the project provides a foundation for identifying areas requiring operational investigation and ongoing performance monitoring.