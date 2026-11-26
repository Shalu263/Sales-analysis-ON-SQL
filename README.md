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
