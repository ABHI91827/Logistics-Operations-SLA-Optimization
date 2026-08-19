# Logistics SLA & Delivery Performance Analytics

## Project Overview

This project analyzes supply-chain delivery performance and SLA
compliance using the DataCo Supply Chain dataset.

The objective is to identify: - How frequently shipments breach their
promised SLA - Which shipping modes contribute most to SLA breaches -
Whether SLA performance changes materially by month or market - How
actual shipping time compares with scheduled shipping time - Which
markets contribute the largest volume of late shipments - How late
deliveries are associated with order-level sales and profit

The project combines Excel-based EDA and business validation with an
interactive Power BI dashboard.

## Business Problem

> What are the major drivers of SLA breaches, where are they occurring,
> and what business impact is associated with late orders?

## Tools

-   Microsoft Excel --- data validation, EDA and pivot-table analysis
-   Power BI --- data modeling, DAX and dashboard development
-   DAX --- KPI calculations and analytical measures
-   GitHub --- documentation and version control

## Key Metrics

-   Total Records
-   Total Sales
-   Total Profit
-   Total Quantity
-   Late Records
-   On-Time Records
-   SLA Breach Rate
-   Average SLA Variance
-   Average Actual Shipping Days
-   Average Scheduled Shipping Days

**SLA Breach Rate = Late Records / Total Records × 100**

The dataset's `Late_delivery_risk` field is used as the primary
late-delivery indicator after business-logic validation.

## Data Validation

Validation included row counts, business-rule checks, empty/NULL checks,
key-field checks, KPI reconciliation, and Power BI model/relationship
validation.

The final working dataset contains **180,519 records**.

For order-level business-impact analysis, the data was aggregated to
**65,752 unique Order IDs**.

## Business Logic Validation

An independent late-shipment flag was calculated using only:

> Actual Shipping Days \> Scheduled Shipping Days

This produced **4,423 mismatches** against the dataset's
`Late_delivery_risk` field.

Investigation showed that these mismatches were associated with
**Shipping canceled records**. Therefore, the simple actual-vs-scheduled
comparison was not sufficient to classify all records.

The dataset's `Late_delivery_risk` field was retained as the **primary
late-delivery indicator**. The independent flag was retained as a
validation/control check.

## Key Findings

### Overall SLA Performance

  Metric                             Result
  ----------------------------- -----------
  Total Records                     180,519
  Late Records                       98,977
  On-Time Records                    81,542
  SLA Breach Rate                    54.83%
  Average SLA Variance            0.57 days
  Avg Actual Shipping Days             3.50
  Avg Scheduled Shipping Days          2.93

### Shipping Mode

  Shipping Mode      SLA Breach Rate   Avg SLA Variance
  ---------------- ----------------- ------------------
  First Class                 95.32%           1.00 day
  Second Class                76.63%          1.99 days
  Same Day                    45.74%           0.48 day
  Standard Class              38.07%         \~0.00 day

Second Class has the largest average SLA deviation, while First Class
has the highest breach rate.

### Actual vs Scheduled Shipping

  Shipping Mode      Avg Actual Days   Avg Scheduled Days
  ---------------- ----------------- --------------------
  First Class                   2.00                 1.00
  Same Day                      0.48                 0.00
  Second Class                  3.99                 2.00
  Standard Class                4.00                 4.00

### Monthly Performance

Monthly SLA breach rates remain relatively stable, ranging from
approximately **54.06% to 55.79%**. This suggests month/seasonality is
not the primary explanation for the overall breach rate.

### Market Performance

  Market           SLA Breach Rate   Late Records
  -------------- ----------------- --------------
  Africa                    54.59%          6,340
  Europe                    55.21%         27,743
  LATAM                     54.36%         28,044
  Pacific Asia              55.05%         22,712
  USCA                      54.80%         14,138

Broad market performance is relatively consistent. Shipping mode shows a
stronger operational pattern than broad market geography.

### Order-Level Business Impact

The order-level analysis contains **65,752 unique orders**.

  Delivery Status        Total Sales
  ----------------- ----------------
  On-Time             ₹16,658,339.75
  Late                ₹20,126,395.27
  Total               ₹36,784,735.01

  Delivery Status      Order Profit
  ----------------- ---------------
  On-Time             ₹1,916,809.42
  Late                ₹2,319,553.26
  Total               ₹4,236,362.68

These figures represent business value associated with late and on-time
orders. They do **not** prove that delivery delays caused an equivalent
amount of revenue or profit loss.

## Business Recommendations

1.  Investigate First Class execution because its breach rate is
    exceptionally high.
2.  Investigate the approximately two-day execution gap in Second Class.
3.  Review whether SLA commitments are realistic for First Class and
    Second Class.
4.  Monitor both SLA breach rate and late-record volume.
5.  Treat canceled and suspected-fraud orders separately from normal
    delivery operations.
6.  Continue monitoring shipping-mode performance across markets.

## Power BI Dashboard

### Page 1 --- Executive SLA Overview

Overall SLA performance, monthly trend, shipping-mode breach rate and
delivery status.

### Page 2 --- Shipping Mode & SLA Root Cause Analysis

Average SLA variance, actual vs scheduled shipping days and shipment
volume by shipping mode.

### Page 3 --- Geographic & Operational SLA Analysis

Market breach rate, Market × Shipping Mode matrix and late-record volume
by market.

### Page 4 --- Order Status & Business Impact Analysis

Order-status analysis plus sales and profit associated with late vs
on-time orders.

## Dashboard Slicers

Synchronized slicers: - Order Date - Shipping Mode - Market - Order
Region - Order Status

## Suggested Repository Structure

``` text
Logistics-SLA-Delivery-Analytics/
├── README.md
├── Documentation/
│   └── PROJECT_DOCUMENTATION.md
├── Data/
│   └── README.md
├── Excel/
│   └── EDA.xlsx
├── PowerBI/
│   └── Logistics_SLA_Dashboard.pbix
└── Screenshots/
    ├── page1-executive-overview.png
    ├── page2-root-cause.png
    ├── page3-geographic-analysis.png
    └── page4-business-impact.png
```

Do not upload restricted or confidential raw data to GitHub. If
redistribution is restricted, document the dataset source instead.

## Final Conclusion

The strongest operational pattern identified is **shipping mode** rather
than month or broad market geography.

The most important findings are: - Overall SLA breach rate is
**54.83%**. - First Class has the highest breach rate at **95.32%**. -
Second Class has the highest average SLA variance at approximately
**1.99 days**. - Second Class averages approximately 4 days against a
2-day schedule. - First Class averages approximately 2 days against a
1-day schedule. - Standard Class is approximately aligned with its
scheduled duration. - Monthly and broad market performance are
comparatively stable. - The independent validation produced **4,423
mismatches**, associated with canceled shipping records. - Therefore,
`Late_delivery_risk` was retained as the primary late-delivery
indicator.

## Project Workflow

``` text
Raw Dataset
    ↓
Data Cleaning & Validation
    ↓
Business Logic Validation
    ↓
Excel EDA
    ↓
Root-Cause Analysis
    ↓
Order-Level Aggregation
    ↓
Power BI Data Model
    ↓
DAX Measures
    ↓
Interactive Dashboard
    ↓
Business Recommendations
```
