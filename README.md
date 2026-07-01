# EDA-Project
# E-Commerce Orders — Exploratory Data Analysis (EDA)

## Project Overview
An exploratory data analysis of a 1,200-row e-commerce orders dataset. The goal was to understand the structure and distribution of the data, uncover patterns, identify anomalies, and generate questions worth investigating further before building dashboards or models.

## Tools Used
- Microsoft Excel (PivotTables, summary statistics, conditional formatting)
- Python (pandas, descriptive statistics) *(optional: include if you ran Python EDA)*

## Dataset
- **Source:** E-Commerce Orders Dataset
- **Rows:** 1,200 orders
- **Columns:** 14 (OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, TrackingNumber, ItemsInCart, CouponCode, ReferralSource, TotalPrice)
- **Date range:** January 2023 – June 2025

## EDA Steps Performed

### 1. Dataset Overview
- Confirmed shape: 1,200 rows × 14 columns
- Reviewed data types for each column
- Identified one column with missing values (CouponCode: 309 nulls)

### 2. Descriptive Statistics — Numeric Columns
| Column | Min | Max | Mean | Notes |
|---|---|---|---|---|
| Quantity | 1 | 10 | ~5 | No negatives |
| UnitPrice | $5 | $600 | ~$297 | Wide range across product types |
| TotalPrice | $5 | $6,000 | ~$892 | Right-skewed distribution |
| ItemsInCart | 1 | 10 | ~5 | Uniform distribution |

### 3. Categorical Column Analysis
| Column | Unique Values | Top Value |
|---|---|---|
| Product | 7 | Chair, Printer (tied at ~$196K revenue) |
| PaymentMethod | 5 | Online (258 orders) |
| OrderStatus | 5 | Cancelled (250 orders) |
| ReferralSource | 5 | Instagram (259 orders) |
| CouponCode | 3 (+null) | SAVE10 |

### 4. Key Patterns Identified
- **Revenue trend:** Monthly revenue fluctuates significantly — no consistent growth trend over the 30-month period
- **Fulfillment concern:** 20.8% cancellation rate and 20.6% return rate — combined 41.4% of orders did not reach the customer successfully
- **Product performance:** All 7 products generate revenue within a relatively narrow band ($152K–$196K), suggesting no single product drives disproportionate sales
- **Channel balance:** All 5 referral sources contribute similarly — no dominant acquisition channel
- **Coupon usage:** ~74% of orders used a coupon, most commonly SAVE10, suggesting heavy reliance on discounting

### 5. Anomalies & Questions Raised
- Why is the combined cancellation + return rate so high (41%)?
- Is monthly revenue fluctuation seasonal or random?
- Does coupon usage correlate with higher order values or specific products?
- Are cancellations concentrated in specific products, payment methods, or referral sources?

## Files in This Repository
- `Ecommerce_EDA.xlsx` — Excel EDA workbook with PivotTables and summary statistics
- `README.md` — This file

## Skills Demonstrated
Exploratory data analysis · Descriptive statistics · Pattern recognition · Excel PivotTables · Data storytelling · Analytical thinking
