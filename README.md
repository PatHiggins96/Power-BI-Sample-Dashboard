# Multi-Location P&L, Sales & Payroll Dashboard (Power BI)

An interactive Power BI report for a multi-location medical device company, covering profit & loss vs. prior year and budget across business units (Manufacturing, Robotics, Engineering, Product Development, Quality Control, Distribution), sales performance by rep and product, payroll, and a geographic view. Built to showcase data modeling, Power Query, DAX, and report design.

![Dashboard demo](images/demo.gif)

> **Tools:** Power BI (PBIP / TMDL format), DAX, Power Query (M), Azure Maps, Excel source data
> **Data:** Fictional company and synthetic data only. See [`/data`](./data).
> Northbeat Medical Group

*Dashboard values are shown in thousands.*

## Business problem

Leadership of Northbeat Medical Group needs one place to see how each location, business unit, and region is performing against last year and budget, and to drill from a P&L headline into the sales reps, products, and cities driving the change. -->

## Screenshots

| Executive Summary | Sales Details |
|---|---|
| ![Executive Summary](images/executive-summary.png) | ![Sales Details](images/sales-details.png) |

| Map View | Decomposition View |
|---|---|
| ![Map View](images/map-view.png) | ![Decomp View](images/decomp-view.png) |

## Report features

- **Executive Summary landing page** with a metric toggle (Revenue / Profit / Expenses) that drives KPI cards, charts, and titles from a single set of dynamic measures
- **Drill-in pages:** Sales Details, Payroll Details, Map View, and a Decomposition Tree view, reached through page navigators and bookmarks
- **21 bookmarks** powering view toggles (by month / product / rep, show/hide pop-out, cities vs. business unit)
- **7 custom tooltip pages** that show context-specific detail on hover
- **Prior-year comparison** on every headline metric, with conditional-format arrows and colors driven by measures
- **Dynamic titles and an "Active Filters" readout** so users always know what slice they're viewing
- **Clear All Slicers** button and consistent navigation across pages
- **Custom visuals:** Text Search Slicer and Advance Card (install from AppSource if prompted)

## Data model

Star-schema-style model with a shared date table and a location dimension.

```mermaid
erDiagram
    Calendar ||--o{ Sales_Table_Values : "Date of Sale"
    Calendar ||--o{ Profit_and_Loss : "Date"
    Master_Location_List ||--o{ Sales_Table_Values : "Location ID"
    Master_Location_List ||--o{ Profit_and_Loss : "Location ID"
    Master_Location_List ||--o{ Pay_Table_2025_Values : "Location ID"
    Master_Location_List ||--o{ Rent : "Location ID"
    Products ||--o{ Sales_Table_Values : "Product"
    Employee_Table ||--o{ Sales_Table_Values : "Employee ID"
    PL_Category ||--o{ Profit_and_Loss : "PL_Category"
    Profit_and_Loss }o--o{ Employee_Table : "Location ID (bi-directional)"
```

`MeasureSelector` is a disconnected table that drives the Revenue / Profit / Expenses toggle. `_Measures` is a dedicated measure table organized into display folders (P&L Measures, % Variance Measures, Dynamic Measures, vs. PY, and others).

| Table | Role |
|---|---|
| `Profit and Loss` | Fact: monthly actuals and budget by location and P&L category |
| `Sales Table Values` | Fact: sales by date, product, rep, and location |
| `Pay Table 2025 Values`, `Rent` | Facts: payroll and rent by location |
| `Master Location List` | Dimension: location, region, city/state/country, business unit |
| `Employee Table`, `Products`, `PL_Category`, `Calendar` | Dimensions |

## Power Query highlights

- Unpivoted wide monthly P&L and rent sheets into tidy fact tables (category / value)
- Tagged each row as **Actual** or **Budget**, then **appended** the Budget 2025 query to Actuals so one fact table supports both views
- Deduplicated the location dimension from a combined location/employee sheet and enforced text keys for clean joins
- Built the calendar as a DAX calculated table with sortable month columns

## DAX highlights

Measures are grouped by purpose. A few examples:

**Prior-year comparison with zero-handling.** Shows 0 instead of blank when a rep or product had sales last year but none this year, so the visual doesn't silently drop them:

```dax
Total Sales CY =
VAR ItemsSold = SUM ( 'Sales Table Values'[Sales] )
VAR NoSalesCY = ISBLANK ( ItemsSold )
VAR PY_Sales =
    IF (
        CALCULATE ( SUM ( 'Sales Table Values'[Sales] ), SAMEPERIODLASTYEAR ( 'Calendar'[Date] ) ) > 0,
        1,
        0
    )
RETURN
    IF ( NoSalesCY = TRUE && PY_Sales = 1, 0, ItemsSold )
```

**One measure, three metrics.** A disconnected selector table drives which P&L metric the visuals display:

```dax
Actual =
SWITCH (
    SELECTEDVALUE ( MeasureSelector[Parent_PL_Category] ),
    "Net Profit", [Net Profit (A)],
    "Operating Expense", -[Op Expenses (A)],
    "Revenue", [Revenue (A)],
    BLANK ()
)
```

**Dynamic "Active Filters" readout** built with `ISFILTERED`, `VALUES`, and `CONCATENATEX` across year, month, region, location, business unit, and segment.

## Design decisions

- Clean Measure organization makes it easy for stakeholders who want to adjust a built model to find measures they need. 
- This file builds off an Excel Dataset that was built to mimic real life FP&A Legacy reporting
- Selector Table allows dynamic measures to retain visual filtering across multiple visuals (see GIF above)
- Tooltips allow an extra level of detail without overwhelming a page with visuals. 

## How I used AI in this project

- AI Assisted in building the sample dataset, but an entire fictional company was built from scratch by mostly my own Excel expertise
- AI Suggested to create visuals that would've overcrowded pages and made the report overly complex, this negates the power of simplicity. 
- AI didn't build measures or PowerQuery so validation of AI info came from the source material in how the sample dataset operates vs real world scenarios. 

## Run it locally

1. Install the latest **Power BI Desktop** and enable **Developer Mode** (Options > Preview features > *Power BI Project (.pbip) save option*).
2. Clone this repo and place `PowerBI Sample Data.xlsx` from `/data` somewhere on your machine.
3. Open `Power BI Sample.pbip`, then go to **Transform data > Manage parameters** (or edit the source step) and point the Excel path to your copy of the workbook.
4. Refresh the model.

## Repository structure

```
Power-BI-Sample-Dashboard/
├── README.md
├── data/
│   └── PowerBI Sample Data.xlsx
├── images/
│   ├── demo.gif
│   └── (report screenshots)
├── Power BI Sample.pbip
├── Power BI Sample.Report/
└── Power BI Sample.SemanticModel/
```

## Contact

Patrick Higgins | [LinkedIn]([https://www.linkedin.com/in/YOUR-HANDLE](https://www.linkedin.com/in/patrick-higgins1996/) | patrickhiggins1996@gmail.com
