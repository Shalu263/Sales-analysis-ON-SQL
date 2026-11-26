### HEAVY-SQL-ANALYSIS-ON-SALES-DATA
### 1. Background and Overview

### Business Problem:
##### Sales and merchandising teams often track raw revenue totals without visibility into **product lifecycle performance**, **category concentration**, **year-over-year momentum**, or **customer retention and spend tiers**. Without consolidated reporting layers, stakeholders have to repeatedly join raw fact and dimension tables to answer recurring business questions.

### Project Objectives:
##### **Time-Series & Trend Analysis:** Track revenue, order volume, unique customers, and units sold across years and months, alongside cumulative running totals and moving price averages.
##### **Performance & Contribution Analysis:** Evaluate product YoY growth and benchmark against product averages; quantify each category's share of total revenue.
##### **Segmentation:** Group products by cost brackets and revenue tiers (`High-Performer`, `Mid-Range`, `Low-Performer`) and classify customers by lifespan and spend (`VIP`, `Regular`, `New`).
##### **Reusable Reporting Views:** Build SQL views (`dbo.product_report` and `dbo.report_customer`) that standardize KPIs such as lifespan, recency, Average Order Revenue/Value (AOR/AOV), and average monthly revenue/spend.

### Data Structure Overview:
<p align="LEFT">
  <img src="https://raw.githubusercontent.com/Shalu263/HEAVY-SQL-ANALYSIS-ON-SALES-DATA/615b8efb3d79bd4889bd62f72d084d8b33e63ef8/Screenshot%202026-11-26%20192311.png" alt="Sales Analysis Screenshot" width="450">
</p>

### 3. Executive Summary

##### *Total Revenue & Volume:* Generated **$29,351,258** in total sales across **27,657 unique orders** and **60,404 units** sold (`60,379` valid order rows).
 **2013 Inflection Point:** Annual revenue surged from **$7,075,088** in 2011 and **$5,842,231** in 2012 to **$16,344,878** in 2013 (**55.68%** of all-time sales), driven by **21,287 orders** and **17,427 active customers** (partial-year data appears at the edges in late Dec 2010 with `$43,419` and Jan 2014 with `$45,642`).
##### *Heavy Category Concentration:* **Bikes** account for **96.46%** (**$28,311,657**) of total revenue, far ahead of **Accessories** at **2.38%** (**$699,909**) and **Clothing** at **1.16%** (**$339,692**).
##### *Product Tier Distribution:* Among the 130 sold products, **66 are High-Performers** (`>$50,000`), **58 are Mid-Range** (`$10,000–$50,000`), and **6 are Low-Performers** (`<$10,000`), led by `Mountain-200` variants (~$1.29M–$1.37M each).
##### *Customer Value Split:* **New** customers (`<12` months lifespan) represent **79.15%** (`14,629`) of active buyers and **37.77%** (**$11,086,797**) of revenue, while **VIP** customers (`>=12` months lifespan and `>$5,000` spend) are just **8.94%** (`1,653`) of buyers yet drive **36.66%** (**$10,760,470**) of revenue—nearly matching the entire New cohort.

### 4. Recommendations:

##### 1. **Protect & Nurture the VIP Cohort (`8.94%` of buyers, `36.66%` of revenue):** Launch dedicated retention touchpoints (priority availability on high-demand `Mountain-200` and bike lines, loyalty perks, or maintenance/service reminders) to keep high-value repeat buyers active.
##### 2. **Build Post-Purchase Journeys to Move `New` Buyers Past 12 Months (`79.15%` of buyers):** Trigger targeted second-order campaigns (e.g., 30-, 90-, and 180-day follow-ups) so single-year or first-time buyers cross the 12-month retention threshold.
##### 3. **Cross-Sell Accessories & Clothing onto Bike Orders:** Since `Bikes` drive `96.46%` of revenue while `Accessories` (`2.38%`) and `Clothing` (`1.16%`) trail far behind, introduce bike-compatible bundles and checkout add-ons to lift basket size without heavy acquisition spend.
##### 4. **Review Low-Performing SKUs & Cost Outliers:** Audit the `6` low-performing products and any zero/low-cost `dim_products` records to decide whether to reposition, bundle, or retire underperforming SKUs.
##### 5. **Standardize Reporting Dates & Add Profit/Margin Metrics:** Parameterize a "report as-of date" (instead of `GETDATE()`) for reproducible historical snapshots, and extend `dbo.product_report` with gross margin (`sales_amount - cost * quantity`) alongside top-line revenue.
