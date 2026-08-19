# Logistics SLA & Delivery Performance Analytics --- Project Documentation

## 1. Objective

The purpose of this project is to analyze supply-chain delivery
performance and identify factors associated with SLA breaches.

The analysis answers four questions: 1. What is the current SLA
performance? 2. What operational factor is most strongly associated with
SLA breaches? 3. Where are late deliveries occurring? 4. What sales and
profit value is associated with late orders?

## 2. Data Validation

Validation covered: - Record counts - Empty/NULL values - Data types -
Key fields - Business rules - Aggregated KPI totals - Power BI
relationships

Final working dataset: **180,519 records**.

Order-level business-impact analysis: **65,752 unique Order IDs**.

## 3. SLA Definitions

### SLA Variance

**SLA Variance = Actual Shipping Days − Scheduled Shipping Days**

-   Positive → actual shipping took longer than scheduled
-   Zero → actual and scheduled duration are aligned
-   Negative → actual shipping was shorter than scheduled

### Late Records

The dataset's `Late_delivery_risk` field is the primary late-delivery
indicator.

### SLA Breach Rate

**SLA Breach Rate = Late Records / Total Records × 100**

Overall:

**98,977 / 180,519 × 100 = 54.83%**

## 4. Business Logic Validation

An independent late-shipment flag was created using:

> **Actual Shipping Days \> Scheduled Shipping Days**

The independent logic produced **4,423 mismatches** compared with
`Late_delivery_risk`.

Investigation showed these mismatches were associated with **Shipping
canceled records**.

Therefore, the simple comparison was not sufficient to classify every
record correctly. The dataset's `Late_delivery_risk` field was retained
as the **primary late-delivery indicator**.

The independent calculation remains useful as a validation/control
check.

## 5. Overall EDA

  Metric                             Result
  ----------------------------- -----------
  Total Records                     180,519
  Late Records                       98,977
  On-Time Records                    81,542
  SLA Breach Rate                    54.83%
  Average SLA Variance            0.57 days
  Avg Actual Shipping Days             3.50
  Avg Scheduled Shipping Days          2.93

## 6. Shipping Mode Analysis

  Shipping Mode      Records   Late Records   SLA Breach Rate
  ---------------- --------- -------------- -----------------
  First Class         27,814         26,513            95.32%
  Same Day             9,737          4,454            45.74%
  Second Class        35,216         26,987            76.63%
  Standard Class     107,752         41,023            38.07%

### Interpretation

First Class has the highest breach rate.

Second Class has the largest average SLA variance.

Standard Class has the lowest breach rate and is approximately aligned
with its scheduled duration.

## 7. Actual vs Scheduled Shipping

  Shipping Mode      Avg Actual   Avg Scheduled   Approx. Gap
  ---------------- ------------ --------------- -------------
  First Class              2.00            1.00         +1.00
  Same Day                 0.48            0.00         +0.48
  Second Class             3.99            2.00         +1.99
  Standard Class           4.00            4.00           \~0

Second Class has approximately a two-day gap, and First Class has
approximately a one-day gap.

## 8. Monthly Analysis

  Month         SLA Breach Rate
  ----------- -----------------
  January                54.66%
  February               54.55%
  March                  55.25%
  April                  54.28%
  May                    54.74%
  June                   54.83%
  July                   54.06%
  August                 55.79%
  September              55.30%
  October                54.60%
  November               54.55%
  December               55.34%

The range is relatively narrow, so month/seasonality does not appear to
be the primary driver.

## 9. Market Analysis

  Market           SLA Breach Rate   Late Records
  -------------- ----------------- --------------
  Africa                    54.59%          6,340
  Europe                    55.21%         27,743
  LATAM                     54.36%         28,044
  Pacific Asia              55.05%         22,712
  USCA                      54.80%         14,138

Broad market rates are close. LATAM and Europe have the highest
late-record volumes because of their larger shipment volumes.

## 10. Market × Shipping Mode

The same shipping-mode pattern appears across markets: - First Class:
approximately 95% - Second Class: approximately 76--77% - Same Day:
approximately 44--48% - Standard Class: approximately 38%

This consistency strengthens the conclusion that shipping mode is a
stronger operational signal than broad market geography.

## 11. Order Status Analysis

Statuses analyzed: - CANCELED - CLOSED - COMPLETE - ON_HOLD -
PAYMENT_REVIEW - PENDING - PENDING_PAYMENT - PROCESSING -
SUSPECTED_FRAUD

Canceled and suspected-fraud records were handled separately because
they do not represent normal completed delivery flows.

The analysis did not establish a single order status as the primary root
cause. Shipping mode remained the stronger signal.

## 12. Order-Level Business Impact

Order-level analysis used **65,752 unique orders**.

### Sales

  Delivery Status              Sales
  ----------------- ----------------
  On-Time             ₹16,658,339.75
  Late                ₹20,126,395.27
  Total               ₹36,784,735.01

### Profit

  Delivery Status      Order Profit
  ----------------- ---------------
  On-Time             ₹1,916,809.42
  Late                ₹2,319,553.26
  Total               ₹4,236,362.68

These values are associated with late/on-time orders. They should not be
described as causal revenue or profit loss caused by delivery delays.

## 13. Root-Cause Summary

### Primary operational signal

**Shipping Mode**

### Other dimensions investigated

-   Month
-   Market
-   Order Region
-   Order Country
-   Order Status

### Strongest evidence

**Second Class** - Avg SLA Variance: \~1.99 days - Actual: \~3.99 days -
Scheduled: 2 days - SLA Breach Rate: \~76.63%

**First Class** - Avg SLA Variance: 1 day - Actual: \~2 days -
Scheduled: 1 day - SLA Breach Rate: \~95.32%

**Standard Class** - Avg SLA Variance: \~0 - Actual: \~4 days -
Scheduled: 4 days - SLA Breach Rate: \~38.07%

## 14. Recommendations

### 1. Investigate First Class execution

Its breach rate is exceptionally high despite the short SLA window.

### 2. Investigate Second Class delay

The approximately two-day actual-vs-scheduled gap is the largest
identified execution gap.

### 3. Review SLA commitments

Evaluate whether promised delivery windows are realistic.

### 4. Monitor rate and volume together

Use both SLA Breach Rate and Late Records to distinguish risk from
operational scale.

### 5. Separate non-delivery states

Canceled and suspected-fraud orders should be monitored separately from
normal delivery operations.

### 6. Continue shipping-mode monitoring

The shipping-mode pattern remains consistent across broad markets.

## 15. Power BI Model

### Main dataset

`DataCoSupplyChainDataset (2)`

### Date table

`DateTable`

Date table fields include: - Date - Month - Month Number - Month Start -
Month-Year - YearMonth

The date table supports chronological monthly analysis.

## 16. Dashboard Pages

### Page 1 --- Executive SLA Overview

Overall SLA performance, monthly trend, shipping-mode breach rate and
delivery status.

### Page 2 --- Shipping Mode & SLA Root Cause Analysis

Average SLA variance, actual vs scheduled shipping days and shipment
volume.

### Page 3 --- Geographic & Operational SLA Analysis

Market breach rate, Market × Shipping Mode matrix and late-record
volume.

### Page 4 --- Order Status & Business Impact Analysis

Order-status analysis plus sales and profit associated with late vs
on-time orders.

## 17. Slicers

Synchronized across all four pages: - Order Date - Shipping Mode -
Market - Order Region - Order Status

## 18. Final Conclusion

The strongest operational pattern identified is **shipping mode**, not
month or broad market geography.

The project demonstrates:

**Data Validation → EDA → Business Logic Testing → Root-Cause Analysis →
Order-Level Analysis → DAX Modeling → Power BI Dashboard → Business
Recommendations**

The central conclusion is:

> **SLA performance is consistently weak overall, with shipping mode
> showing the strongest operational relationship to SLA breaches. Second
> Class has the largest average SLA deviation, while First Class has the
> highest breach rate.**
