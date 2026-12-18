# Retail Sales Analysis (Excel)

An end-to-end Excel data analysis project: importing and cleaning a retail sales dataset, analyzing sales and profit, and presenting the findings in an interactive dashboard.

## Objective
Find out which regions, categories and time periods drive sales and profit, and where margins are weak.

## Dataset
Sample Superstore dataset from Kaggle: 9,994 order lines (9,993 after cleaning), covering 2014 to 2017, across 4 regions, 3 product categories and 3 customer segments.

## Tools and skills
- **Power Query:** data import, fixing date formats and text encoding
- **Data cleaning:** duplicate removal, blank and text checks, cleaning log
- **Excel Tables** with structured references
- **Formulas:** SUMIFS, COUNTIFS, IF, TEXT, EDATE
- **PivotTables** with slicers and a timeline
- **Charts and dashboard design**

## What I did
1. **Imported** the CSV with Power Query and fixed mixed date formats (US month/day) and text encoding.
2. **Cleaned** the data: removed 1 duplicate row, checked for blanks and inconsistent text, and recorded every fix in a Cleaning Log.
3. **Added** calculated columns (Profit Margin and Month).
4. **Analyzed** sales, profit and margin by region, category, segment, year and month. Every summary table reconciles to 9,993 order lines.
5. **Built** a dashboard with KPI cards and charts, plus an interactive PivotTable with slicers and a timeline.

## Key findings
- **Total sales were about $2.30M with $286K profit (12.5% margin).**
- **Furniture earns a margin of only 2.5%**, versus about 17% for Office Supplies and Technology.
- **The Central region has the lowest margin (7.9%)**, compared with 14.9% in the West.
- **Sales grew from $484K in 2014 to $733K in 2017** (+20% in 2017).
- **Sales peak in September and November to December** every year.

## Recommendations
- Review furniture pricing, supplier cost and discounts.
- Investigate discounting and costs in the Central region.
- Build up stock and marketing ahead of Q4.

## Workbook contents
| Sheet | Purpose |
|---|---|
| README | Project overview |
| Dashboard | KPI cards and charts |
| Insights | Findings and recommendations |
| Analysis | Summary tables (region, category, segment, year, month) |
| Pivot | PivotTable, slicers, timeline and chart |
| Clean_Data | Cleaned dataset (Excel Table) |
| Raw_Data | Original imported data |
| Cleaning_Log | Every data issue found and its fix |

## Screenshots
![Dashboard](Dashboard.png.jpeg)
![PivotTable](Pivot.png.jpeg)
