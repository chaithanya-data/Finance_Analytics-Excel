<img width="1460" height="1755" alt="pl_by_months" src="https://github.com/user-attachments/assets/74c1396c-f844-44f8-aa3e-c1a909972679" /># AtliQ Hardwares: Finance Analytics (P&L Reporting)

A Finance analytics project that builds **Profit & Loss (P&L) statements** for AtliQ Hardwares, a consumer hardware company. The P&L is analyzed across three views: **Fiscal Year**, **Fiscal Months / Quarters**, and **Markets**. The reports were built in **Excel** using **Power Query** (data cleaning and transformation), **Power Pivot** (data model), **DAX measures** (calculations) and **Pivot Tables** (reporting), with Excel/CSV files as the data source.

> All monetary values are in **INR** (shown in millions, "M").

## Project Objective
To give finance and business stakeholders a clear view of AtliQ Hardwares' profitability by answering:
- How have **Net Sales, COGS and Gross Margin** changed year over year (FY2019 to FY2021)?
- What is the **monthly and quarterly** pattern of sales and margin?
- Which **markets** drive revenue, and which are the most and least profitable?

## Reports Delivered

| # | Report | File | Description |
|---|--------|------|-------------|
| 1 | **P&L by Fiscal Year** | [P&L Statement by_Fiscal_Year.pdf](https://github.com/chaithanya-data/Finance_Analytics-Excel/blob/main/P%26L%20Statement%20by%20Fiscal%20Year.pdf) | Net Sales, COGS, GM and GM% for FY2019 to FY2021, with FY21 vs FY20 growth |
| 2 | **P&L by Fiscal Months / Quarters** | [P&L Statement_by_Months.pdf](https://github.com/chaithanya-data/Finance_Analytics-Excel/blob/main/P%26L%20Statement%20by%20Months.pdf) | Month-wise P&L (Sep to Aug) grouped into Q1 to Q4 for each fiscal year, plus YoY Net Sales comparison (21 vs 20, 20 vs 19) |
| 3 | **P&L by Markets** | `P_L_Statement_by_Markets.pdf` | FY2021 P&L for 23 markets (Net Sales, COGS, GM, GM%) |

**Filters available in the pivot reports:** market, region, sub_zone, division, customer.

## Metrics and Definitions

| Metric | Definition |
|--------|------------|
| **Net Sales** | Gross sales - pre and post_invoice deductions |
| **COGS** | Cost of Goods Sold (manufacturing + freight + other costs) |
| **GM (Gross Margin)** | Net Sales − COGS |
| **GM %** | Gross Margin ÷ Net Sales × 100 |
| **YoY Comparison** | Current-year value ÷ prior-year value, shown as a percentage |

## Tools
| Tool | Purpose |
|------|---------|
| **Power Query** | Import, clean and transform the raw Excel / CSV data (ETL) |
| **Power Pivot** | Build the in-memory data model and relationships |
| **Data Modelling** | Star schema with fact and dimension tables |
| **DAX** | Measures for Net Sales, COGS, GM, GM% and YoY comparisons |
| **Excel Pivot Tables** | Interactive P&L reports with filters|


## Key Insights
### 1. Fiscal Year Performance
| Metric | FY2019 | FY2020 | FY2021 | FY21 vs FY20 |
|--------|--------|--------|--------|--------------|
| Net Sales | 87.5M | 196.7M | 598.9M | 204.5% |
| COGS | 51.2M | 123.4M | 380.7M | 208.6% |
| Gross Margin | 36.2M | 73.3M | 218.2M | 197.6% |
| GM % | 41.4% | 37.3% | 36.4% | -2.3% |

- Net Sales grew about **6.8x** from FY2019 to FY2021.
- **Margin pressure:** COGS grew faster than sales, so GM% fell from **41.4% to 36.4%** over two years.

### 2. Monthly / Quarterly Trends
- **Strong seasonality:** sales peak in **Nov and Dec** every year (for example FY21: 74.3M and 78.1M against about 41 to 45M in other months).
- **FY2020 dip:** Net Sales dropped sharply to **2.1M in March 2020** (-67.1% vs March 2019) and stayed low through April and May, consistent with COVID-19 disruption. Recovery began from June.
- Because of the low March 2020 base, the March 21 vs 20 comparison reads an extreme **1981.6%**.
- GM% stayed stable month to month within each year (about 41 to 42% in FY19, about 37 to 38% in FY20, about 36 to 37% in FY21).

### 3. Market Performance (FY2021)
- **Top markets by Net Sales:** India (161.3M), USA (87.8M), South Korea (49.0M), Canada (35.1M), United Kingdom (34.2M).
- India alone contributes roughly **27%** of total Net Sales; India, USA and South Korea together contribute roughly **50%**.
- **Highest GM%:** New Zealand (48.2%), Japan (46.5%), United Kingdom (45.1%), France (43.2%).
- **Lowest GM%:** Germany (26.2%), Norway (29.5%), Austria and Italy (30.1%).
- **India**, the largest market, has a GM% of **32.0%**, below the company average of 36.4%. This is an opportunity to improve cost or pricing.

## Screenshots

### 1. P&L by Fiscal Year
<img width="1242" height="694" alt="pl_by_fiscal_year" src="https://github.com/user-attachments/assets/793a9edd-50af-485f-8215-898038f4b25f" />


### 2. P&L by Fiscal Months / Quarters
<img width="1460" height="1755" alt="pl_by_months" src="https://github.com/user-attachments/assets/78b14d09-f6a3-46d7-a616-eb8b59e59eeb" />


### 3. P&L by Markets (FY2021)
<img width="1238" height="1494" alt="pl_by_markets" src="https://github.com/user-attachments/assets/efa4970c-8ed7-4f4d-b3a1-84b9f66da57b" />





