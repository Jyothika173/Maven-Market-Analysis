# Maven Market: Topline Performance Dashboard (Power BI)

An end-to-end Power BI project built on the Maven Market retail dataset. It covers the full workflow: data cleaning in Power Query, a star/snowflake data model, DAX measures, and a one-page executive dashboard.

![Maven Market Dashboard](Mavens_dashboard.png)

## Dataset Overview
- **Period:** January 1997 to December 1998 (the dashboard is filtered to 1998)
- **Fact tables:** Transactions, Returns
- **Dimension tables:** Customers, Products, Stores, Regions, Calendar
- **Note:** "Current month" on the dashboard means the latest month in the data (December 1998), not today's month.

## Business Questions
1. How are transactions, profit and returns this month compared with last month?
2. Which product brands drive the most transactions and profit?
3. Which brands have the highest margins and the highest return rates?
4. Which countries and store cities generate the most transactions?
5. Is revenue trending towards its target?

## Tools
- Power BI Desktop
- Power Query (M)
- DAX
- Data: 7 CSV files (Customers, Products, Stores, Regions, Calendar, Returns, and Transactions for 1997 and 1998)

## Project Workflow

### 1. Data Preparation (Power Query)
- Imported 7 CSV sources and promoted headers.
- Combined the 1997 and 1998 transaction files from a folder into one `Transaction_data` table.
- Set correct data types: IDs as whole numbers, account number and postal code as text, prices as decimals.
- Added columns: `full_name` and `birth_year` (Customers), and Start of Week, Day Name, Start of Month, Month Name and Year (Calendar).
- Turned off "Include in Report Refresh" for the static lookup tables.

### 2. Data Model
- **Schema:** star schema with a snowflake extension (`Stores` → `Regions`).
- All 9 relationships are many-to-one with single-direction filters.
- `Transaction_data` connects to `Calendar` on `transaction_date` (active) and `stock_date` (inactive, used only when needed).
- Fact tables connect only through shared dimensions, never directly to each other.
- Hid foreign keys from Report view, formatted dates and currency, and set geographic data categories (City, State, Country, Postal Code, Address) for the map.

### 3. DAX
**Calculated columns**
| Table | Column | Logic |
|---|---|---|
| Calendar | Weekend | "Y" for Saturday/Sunday, otherwise "N" |
| Calendar | End of Month | `EOMONTH` of the date |
| Customers | Current Age | `DATEDIFF` of birthdate to `TODAY()` |
| Customers | Priority | "High" if homeowner with Golden card, otherwise "Standard" |
| Customers | Short Country | `UPPER(LEFT(country, 3))` |
| Customers | House Number | Text before the first space in the address |
| Products | Price_Tier | High (>$3), Mid (>$1), Low |
| Stores | Years_Since_Remodel | `DATEDIFF` of last remodel date to `TODAY()` |

**Measures**
```DAX
Total Transactions = COUNTROWS(Transaction_data)
Total Returns      = COUNTROWS(Returns_data)
Quantity Sold      = SUM(Transaction_data[quantity])
Quantity Returned  = SUM(Returns_data[quantity])
Return Rate        = [Quantity Returned] / [Quantity Sold]

Total Revenue = SUMX(Transaction_data,
                     Transaction_data[quantity] * RELATED(Products[product_retail_price]))
Total Cost    = SUMX(Transaction_data,
                     Transaction_data[quantity] * RELATED(Products[product_cost]))
Total Profit  = [Total Revenue] - [Total Cost]
Profit Margin = [Total Profit] / [Total Revenue]

YTD Revenue = TOTALYTD([Total Revenue], 'Calendar'[date])

Last Month Revenue = CALCULATE([Total Revenue], DATEADD('Calendar'[date], -1, MONTH))
Revenue Target     = [Last Month Revenue] * 1.05   -- 5% lift over last month
```
Also built: `All Transactions`, `All Returns`, `Unique Products`, and Last Month versions of Transactions, Profit and Returns.

### 4. Dashboard (Topline Performance page)
| Visual | What it shows |
|---|---|
| 3 KPI cards | Current month Transactions, Profit and Returns vs last month (Returns uses "low is good" colouring) |
| Matrix | Top 30 product brands by Total Transactions, with Total Profit, Profit Margin and Return Rate. Data bars on transactions, colour scales on margin (white to green) and return rate (white to red) |
| Map + country slicer | Transactions by store city, filterable by country with "Select all" |
| Treemap | Transactions by store country, with drill-down to state and city |
| Column chart | Weekly revenue trend, filtered to 1998 with a report-level filter |
| Gauge | Current month revenue vs the 5% target (Top N filter on latest Start of Month) |

The matrix is set to not filter the treemap (edit interactions), so country totals stay visible.

## Key Insights
- **Latest month:** 18,325 transactions (vs 17,339 last month), $71,682 profit (vs $67.87K) and 496 returns (vs 482).
- **Top brands:** Hermanos, Ebony, Tell Tale and Tri-State lead on transactions (each above 5,000). The top 30 brands average a profit margin of around 60% and a return rate of about 1%.
- **Geography:** the USA has the largest share of transactions, followed by Mexico, then Canada.
- **Revenue vs target:** revenue is about $120K against a $119K target, so the 5% growth target was met.
- **Trend:** weekly revenue is fairly steady through 1998, with a clear spike in late 1998.

## Notes
- `Current Age` and `Years_Since_Remodel` use `TODAY()`, so their values change over time.
- The `stock_date` relationship is inactive by design, so `transaction_date` drives all date filtering.
- Matrix totals reflect the top 30 brands only, not the whole company.

## How to Use
1. Download `MavenMarket_Report.pbix`.
2. Open it in Power BI Desktop.
3. If prompted, update the CSV file paths under Transform data → Data source settings.

## Repository Structure
```
├── MavenMarket_Report.pbix
├── Mavens_dashboard.png
├── data/            # source CSV files (remove if not sharing)
└── README.md
```

## Skills Demonstrated
Power Query data cleaning · Data modeling (star/snowflake schema) · DAX (iterators, time intelligence, CALCULATE) · KPI design · Conditional formatting · Dashboard interactivity

## Credits
Dataset and project brief: Maven Analytics.
Built by <Your Name> · <LinkedIn link>
