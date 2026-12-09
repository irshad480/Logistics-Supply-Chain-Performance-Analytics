# LSCA analytical dataset

`LSCA_Analytical_Data.csv` is a reduced, uncompressed CSV derived from the historical DataCo Smart Supply Chain dataset. It contains 180,519 order lines representing 65,752 distinct orders, from January 2015 through January 2018.

Source: Constante, Fabian; Silva, Fernando; Pereira, António (2019), *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS*, Mendeley Data, V5. https://doi.org/10.17632/8gx2fvg2k6.5. Source license: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes: selected 16 analytical columns, renamed fields, reduced order timestamps to dates, and excluded customer identifiers, names, emails, credential fields, street addresses, postal codes and coordinates. Order and line IDs are retained for reconciliation; this extract is not claimed to be fully anonymized. The source is cited rather than bundling the unrestricted original CSV.

To reproduce baseline results, run [LSCA_Data_Validation.ipynb](../Python/LSCA_Data_Validation.ipynb) using Python 3 with pandas, numpy and matplotlib installed. The plain CSV can be opened directly in Pandas or spreadsheet software. Delivery-status labels are shortened to `Late`, `Early`, `On time`, and `Cancelled`, corresponding to `Late delivery`, `Advance shipping`, `Shipping on time`, and `Shipping canceled`. The notebook restores the original terminology before calculation. Financial fields (GrossSales, NetSales and Profit) are rounded to two decimal places per order line to reduce file size. Consequently, aggregated dollar totals may differ slightly from the full-precision Power BI model; headline metrics agree at displayed dashboard precision. The final Power BI report imports its own model data.

## Fields

| Field(s) | Meaning |
|---|---|
| LineID, OrderID | Source order-item and order identifiers |
| OrderDate | Order date, calendar-day precision |
| Market, Region, Country | Destination geography |
| ShippingMode, Category, Segment | Shipping class, product category, customer segment |
| DeliveryStatus | Historical delivery outcome |
| ActualDays, ScheduledDays | Observed and scheduled shipping durations |
| Quantity | Order-line item quantity |
| GrossSales, NetSales, Profit | Gross sales, after-discount sales and recorded profit (USD) |

Service KPIs use distinct orders, excluding cancelled shipments from reliability rates. Financial KPIs sum order lines. Category order counts are non-additive. Gross sales associated with late orders are not proven financial loss.
