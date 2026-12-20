# King County Housing Dashboard

An Excel portfolio project: a public King County house-sales dataset taken through a full data-cleaning pass, then shaped into a multi-page, slicer-driven dashboard with PivotTables, KPI cards and charts.

**About the data:** the figures come from a public King County housing dataset, used here as the subject of the exercise. They are not any company's own sales figures, and the King County Housing Authority branding is a design treatment applied to a public dataset, not a report published by the Authority.

![Dashboard overview](screenshot-01-overview.png)

## What's in the workbook

| File / sheet | What it holds |
| --- | --- |
| [`king-county-housing-dashboard.xlsx`](king-county-housing-dashboard.xlsx) | The complete workbook: imported data, cleaned data, cleaning report, 23 PivotTables and the dashboard pages |
| `Clean_Data` | 21,613 rows × 21 columns after cleaning (19 numeric, 1 date, 1 text), plus helper columns used by the PivotTables |
| `Cleaning_Report` | Bilingual (English / Arabic) report: summary counts, the 20 cleaning steps and how many cells each touched, a column-by-column check, and the colour guide used on `Clean_Data` |
| `Pivot_Tables` | 23 PivotTables answering the key questions, all controlled by 4 slicers |
| `Overview` | Main dashboard page, titled *KC House Performance Overview*: KPI cards and four charts |
| `View` | Second dashboard page, titled *KC House Sales & Pricing Insights*: price by view and by quarter |
| `Insight` | Written read-out of the results: summary bullets, a table per chart with share and verdict, and recommended actions |

## Data cleaning

The cleaning pass is documented cell by cell in `Cleaning_Report`, so every change is traceable.

- **Date column:** 21,613 values stored as text were converted to real Excel dates, then given one format (`yyyy-mm-dd`).
- **Number columns:** all 19 numeric columns were given a single number format each, so decimals and thousands separators line up column by column.
- **Types:** every column was checked and classified as number, date or text, and the report records filled cells, blanks, converted cells, invalid values, min/max, negatives and IQR outliers for each one.
- **Blanks:** one column contains blanks (2 cells). Its header is marked in orange and the blank cells in yellow, so they are impossible to miss.
- **Helper columns:** 4 helper columns were added (green headers) to feed the PivotTables.
- **Colour guide:** the header colours on `Clean_Data` are explained on the report sheet, so anyone opening the file knows what red, orange, yellow and green mean.

![Cleaning report](screenshot-05-cleaning-report.png)

## PivotTables and slicers

23 PivotTables answer the questions the dashboard is built on: key figures (total, average, highest, lowest, record count), totals and shares by category, averages per category, and the trend across quarters. They are written as questions in English and Arabic on the `Pivot_Tables` sheet.

4 slicers sit above the PivotTables and are connected to every one of them, so a single click filters the whole set.

![Pivot tables](screenshot-04-pivot-tables.png)

## Dashboard pages

### Overview

Four KPI cards across the top, four charts underneath:

| KPI | Value |
| --- | --- |
| Total price | $11,672,925,008 |
| Average price | $540,088 |
| Highest price | $7,700,000 |
| Lowest price | $75,000 |

Charts: average price per floor, total price by floor, share of total price by floor (pie), and total price by view (trend line).

### View

The same measures cut a different way: total price by view (column chart), share of total price by view (pie), average price for each view (bar), and total price in each quarter (line).

![View page](screenshot-02-view.png)

### Insights

A written read-out rather than a chart page: a summary of what the dashboard shows, then one block per chart with the underlying table, each item's share of the total, a verdict (strong performer, average, weak), and recommended actions.

![Insights page](screenshot-03-insights.png)

## Excel features used

- **Power Query** to load and shape the data
- **PivotTables** for every aggregate on the dashboard
- **Slicers** connected to all 23 PivotTables
- **Helper columns** to make the PivotTables answer the right questions
- **Custom number formats** (currency, percentages, dates) applied per column
- **KPI cards** built from shaped cells with icons
- **Charts**: bar, column, pie and line
- **A bilingual report sheet** with a colour-coded audit trail

## Opening the workbook

Download [`king-county-housing-dashboard.xlsx`](king-county-housing-dashboard.xlsx) and open it in Excel. The dashboard pages are `Overview`, `View` and `Insight`; the slicers live on `Pivot_Tables`. If you change `Clean_Data`, right-click any PivotTable and choose **Refresh**.
