# Sales Performance Dashboard (Power BI)

## Objective
Create an interactive dashboard showing sales by **Month-Year**, **Region**, and **Category** with basic KPIs (Sales, Profit, Top Region).

## Dataset
Use Tableau’s **Sample – Superstore** dataset (Excel). After downloading, import the **Orders** table.
> Tip: If you see multiple sheets (Orders, Returns, People), start with **Orders** only.

## How to Build (Step-by-step in Power BI)
1. **Get Data → Excel → `Sample - Superstore.xls` → Orders → Load`**
2. **Modeling → New column** (Month-Year):
```DAX
MonthYear = FORMAT('Orders'[Order Date], "MMM yyyy")
```
3. **Modeling → New column** (MonthYear sort helper):
```DAX
YearMonthNum = YEAR('Orders'[Order Date]) * 100 + MONTH('Orders'[Order Date])
```
4. **Select `MonthYear` column → Column tools → Sort by column → `YearMonthNum`** (ensures correct chronological order).
5. **Create measures** (Modeling → New measure):
```DAX
Total Sales = SUM('Orders'[Sales])
Total Profit = SUM('Orders'[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Top Region =
VAR T =
    SUMMARIZE('Orders', 'Orders'[Region], "Sales", [Total Sales])
VAR MaxSales = MAXX(T, [Sales])
RETURN MAXX(FILTER(T, [Sales] = MaxSales), 'Orders'[Region])
```
6. **Build visuals**
   - **KPI Cards**: Add 3 **Card** visuals → Values = `[Total Sales]`, `[Total Profit]`, `[Top Region]`.
   - **Line Chart**: Axis = `MonthYear`, Values = `[Total Sales]`. (Ensure Sort by `YearMonthNum` is applied to `MonthYear`.)
   - **Bar Chart**: Axis = `Region`, Values = `[Total Sales]`. (Use **Data colors → fx → Gradient by `[Total Sales]`** to highlight leaders.)
   - **Donut Chart**: Legend = `Category`, Values = `[Total Sales]`.
   - **Slicer**: Field = `Region` (or `Category`) to filter all visuals.
7. **Formatting**
   - View → **Themes** (pick any clean theme).
   - Turn on **Data labels** where useful; add **Titles** to each visual.
   - Add a page **Title** (text box): *“Sales Performance Dashboard”* and a subtitle *“By Month, Region, and Category”*.
8. **Export**
   - File → **Export → PDF** (or take a screenshot). Name it `dashboard_export.pdf` (or `.png`).

## Files to Include in GitHub
- `Sales_Dashboard.pbix` (your Power BI file)
- `dashboard_export.pdf` (or `dashboard_screenshot.png`)
- `Sample - Superstore.xls` (or `Sample - Superstore.csv`) – if license allows
- `README.md` (this file)
- `insights.txt` (key findings)
- `Interview_QA.md` (answers to common questions)

## Insights (example – replace with your numbers)
- Sales trend grew from early months and peaked in **Q4**.
- **West** region contributed the highest sales, followed by **East**.
- **Technology** led category sales; **Furniture** had lower profit margin.
- Profit margin improved when discount rate was low.

