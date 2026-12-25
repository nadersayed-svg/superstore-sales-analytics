# Superstore Sales Analytics

Cleaning a messy Superstore export in Python, then building three interactive Power BI dashboards on the cleaned data.

## The problem

The raw export could not be used as it stood: duplicated rows, typos in the category and ship mode columns, sales stored as text with dollar signs and commas, quantities written as words, discounts in three different formats, dates as text, and 160 missing values. Any dashboard built on it would have reported the wrong totals.

Once the data was clean, the questions were the usual retail ones: where profit actually comes from, which sub-categories lose money, and what discounting costs.

## The data

| | Raw export | After cleaning |
|---|---|---|
| Rows | 10,019 | 9,962 |
| Columns | 21 | 21 |
| Duplicate rows | 25 | 0 |
| Missing values | 160 | 0 |
| Dates | text | datetime |
| Sales, quantity, discount | text, mixed formats | numeric |

The orders are US retail sales from January 2014 to December 2017: 5,019 orders, 793 customers, 1,861 products, 37,748 units, 49 states, 3 categories and 17 sub-categories.

What was wrong with it, and how much of it:

| Problem | Detail |
|---|---|
| Duplicates | 25 exact repeated rows |
| Typos | Furnature, Frist Class, Office Suplies, Standart Class |
| Numbers stored as text | Sales like "$1,234", quantity written as "two" |
| Mixed discount formats | "20%", "20" and 0.2 in the same column |
| Dates as text | m/d/yyyy strings, some of them invalid |
| Missing values | 160 across 7 columns: Sales 40, Profit 30, City 25, Ship Mode 20, Postal Code 20, Segment 15, Order Date 10 |

## Approach

`notebooks/File_Cleaning.ipynb`, six steps in order:

1. **Standardise.** Column names to snake_case, so `Ship  Mode` becomes `ship_mode`.
2. **Deduplicate.** 25 exact repeats dropped with `drop_duplicates()`, checked back to 0.
3. **Fix text.** Strip spaces and non-breaking spaces, apply title case, then map every spelling to one value. Ship Mode went from 11 spellings to 4, Category from 5 to 3.
4. **Fix numbers.** Strip `$` and `,` from Sales and convert to float; turn "two", "three" and "five" into digits and make negative quantities positive; strip `%` from Discount and divide anything above 1 by 100.
5. **Handle nulls.** Fill first, drop last. Ship mode and dates are taken from another line of the same order, segment from the same customer. Missing sales are rebuilt as unit price × quantity × (1 − discount), with the unit price taken from the median for that product. Only rows still missing profit, sales or order date are dropped: 32 of them.
6. **Export.** UTF-8 CSV with 9,962 rows and no nulls.

57 rows left the dataset in total, 0.6%: 25 duplicates and 32 unrecoverable rows.

## The dashboards

Three pages in `powerbi/Superstore_Cleaned_Projectfinal.pbix`, built on 15 DAX measures plus calculated columns for Year, Quarter, Profit Status, Discount Category and Order Size.

### Dashboard 1: Profitability overview

![Profitability overview](images/dashboard1-profitability.png)

Cards for average discount (15.6%), profit margin (12.5%), total profit ($285.5K) and total sales ($2.29M). Three sub-categories lose money: Tables −$17.7K, Bookcases −$3.5K, Supplies −$1.2K. A scatter of average discount against total profit per sub-category shows which way the discount effect runs. The donut splits profit by category: Technology $144.4K (50.6%), Office Supplies $122.9K (43.1%), Furniture $18.2K (6.4%). On the right, the top 10 customers by profit, led by Tamara Chand at $9.0K. Slicers: order date, region, segment, ship mode, category, profitability status and state.

### Dashboard 2: Sales and customers

![Sales and customers](images/dashboard2-sales-customers.png)

Cards for unique products sold (1,861), total customers (793) and total units sold (37,748). Orders by ship mode: Standard Class 5,950, Second Class 1,937, First Class 1,532, Same Day 542. Quarterly sales put Q4 at $875.5K, 38% of the year, against $358.0K in Q1, 16%. Profit by segment: Consumer $134.3K, Corporate $90.9K, Home Office $60.2K. Below them, the sales and profit trend month by month, and a bubble chart of the top states. Slicers: order date, region, segment, quarter, category, shipping days.

### Dashboard 3: Profit and business analysis

![Profit and business analysis](images/dashboard3-profit-analysis.png)

The same KPIs on one line: sales $2.29M, 5,019 orders, average order value $456, profit $285.5K, margin 12.5%. Then the profit trend over time, sales against profit by category, profit by sub-category, orders by ship mode (Standard Class 60%), the top 10 cities by profit (New York City $61.8K, Los Angeles $29.5K, Seattle $29.0K), and a discount against profit scatter. This page has a Reset Filters button.

## What the data showed

| Finding | Number | How it was calculated |
|---|---|---|
| Profit nearly doubled since 2014 | +89% | Profit rose from $49.3K in 2014 to $93.4K in 2017, while sales rose 51%, from $482.7K to $729.8K |
| Heavy discounts destroy profit | −$134.5K | 1,390 order lines discounted 30% or more lost $134.5K, against the $420.0K earned by 8,572 lines at 20% or less |
| Furniture is the weak spot | 2.5% margin | $738.1K of sales produced $18.2K of profit, and Tables alone lose $17.7K |
| West and East carry the profit | 69% | West $107.0K plus East $91.1K out of $285.5K. Texas (−$25.0K), Ohio (−$17.0K), Pennsylvania (−$15.6K) and Illinois (−$12.6K) all lose money |

Every figure in that table is recalculated in `docs/Slide15_Number_Sources.xlsx`, which shows the calculation behind each one and where it can be seen in the report. The recommendation that came out of the analysis: put a cap on discounts, and review the pricing of Tables.

## Charts from the notebook

The notebook also exports four charts: monthly sales, profit by sub-category, share of sales by region, and average profit per order line at each discount level.

![Monthly sales trend](images/chart1-sales-trend.png)

![Profit by sub-category](images/chart2-profit-by-subcategory.png)

![Share of sales by region](images/chart3-sales-by-region.png)

![Average profit by discount level](images/chart4-profit-by-discount.png)

## Tools

- **Python 3** with pandas for the cleaning and matplotlib for the charts.
- **Power BI** for the data model and the three report pages.
- **DAX** for the 15 measures, among them Total Sales, Total Profit, Profit Margin, Total Orders, Average Order Value, Total Customers, Average Discount and Profitable Orders.

## How to open the files

- **The report** (`powerbi/Superstore_Cleaned_Projectfinal.pbix`) needs Power BI Desktop. Power BI stores an absolute path to its CSV, so after cloning, repoint the source: Home > Transform data > Data source settings > Change source, then select `data/superstore_cleaned2.csv`. The three pages are along the bottom of the window.
- **The notebook** (`notebooks/File_Cleaning.ipynb`) needs Jupyter with pandas and matplotlib. Cell 2 reads the raw export from a hard-coded Windows path, so point it at your own raw file before running it. The cleaned output is already in `data/`.
- **The data** (`data/superstore_cleaned2.csv`) opens in Excel, pandas or Power BI.
- **The presentation** (`presentation/Superstore_Project_Presentation.pptx`) has 16 slides with speaker notes.
- **The workbook** (`docs/Slide15_Number_Sources.xlsx`) holds the backing data for the findings above.

## Repository contents

| Path | What it is |
|---|---|
| `data/superstore_cleaned2.csv` | Clean dataset, 9,962 rows × 21 columns |
| `notebooks/File_Cleaning.ipynb` | The cleaning pipeline |
| `powerbi/Superstore_Cleaned_Projectfinal.pbix` | Power BI report with the three dashboards |
| `presentation/Superstore_Project_Presentation.pptx` | 16-slide walkthrough |
| `docs/Slide15_Number_Sources.xlsx` | Source of the headline figures |
| `images/` | Dashboard screenshots and the notebook charts |
