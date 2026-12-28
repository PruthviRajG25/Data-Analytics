# Data Visualization Lab (BAIL504) — Power BI & Tableau Guide

A focused, hands-on guide to **Microsoft Power BI Desktop** and **Tableau Desktop**, featuring interactive dashboard designs built from real datasets for the VTU **Data Visualization Lab (`BAIL504`)**.

---

## Why Power BI?

**Microsoft Power BI** is an end-to-end Business Intelligence platform that transforms raw data from spreadsheets, CSVs, and databases into clean, interactive reports and shareable dashboards.

### Core Components
- **Power BI Desktop:** Authoring environment for data cleaning, modeling, DAX calculations, and report design.
- **Power Query Editor:** Built-in ETL engine to clean, transform, reshape, and validate data before loading.
- **Power Pivot (Semantic Model):** Manages table relationships, sorting rules, and DAX measures/calculated columns.
- **Power View & Power Map:** Interactive visual layer for charts, KPIs, matrices, slicers, and geospatial maps.
- **Power Q&A:** Natural-language querying to explore datasets quickly.
- **Power BI Service & Gateway:** Cloud publishing, scheduled refresh, on-premises connectivity, and sharing.
- **Power BI Mobile:** Access live dashboards on iOS, Android, and Windows.

### Report View Areas
1. **Ribbon** — Get Data, Transform Data, New Measure, New Column, Insert, Modeling, and Publish.
2. **Views Rail** — Switch between **Report**, **Table**, and **Model** views.
3. **Canvas** — Design surface where KPIs, charts, maps, and slicers are arranged.
4. **Filters Pane** — Visual-level, Page-level, Report-level, and Drill-Through filters.
5. **Visualizations Pane** — Chart picker, field wells, and formatting controls (titles, colors, borders, labels).
6. **Data (Fields) Pane** — Tables, columns, bins, and DAX measures.

---

## Power BI Step-by-Step Guide

### 1. Connect & Clean Data (Power Query Editor)
1. Open **Power BI Desktop** → **Home** → **Get Data** → choose **Excel Workbook** or **Text/CSV**.
2. Select the target table/sheet and click **Transform Data** to launch Power Query Editor.
3. Apply transformations in **Query Settings → Applied Steps**:
   - **Use First Row as Headers** when column names sit in row 1.
   - **Change Data Type** (`Whole Number`, `Decimal`, `Currency`, `Date`, `Text`).
   - **Remove Columns** to drop trailing null or unused columns.
   - **Remove Rows → Remove Bottom Rows** to trim unwanted footer records.
4. Click **Close & Apply** to load the clean model into Report View.

### 2. Model & Write DAX Measures
Create reusable metrics under **Modeling → New Measure**:

```dax
Employee Count = COUNT('HR'[EmployeeNumber])

Attrition Count = COUNTROWS(FILTER('HR', 'HR'[Attrition] = "Yes"))

Attrition Rate = DIVIDE([Attrition Count], [Employee Count], 0) * 100

Active Employees = [Employee Count] - [Attrition Count]

Average Age = AVERAGE('HR'[Age])

TotalRevenue = SUM(SalesTable[Revenue])

AverageRevenuePerState =
AVERAGEX(
    VALUES(SalesTable[State]),
    CALCULATE(SUM(SalesTable[Revenue]))
)
```

Create a classification column (**Modeling → New Column**):

```dax
ProfitabilityStatus =
IF(SalesTable[AverageRevenuePerState] > 1000, "Profitable", "Non-Profitable")
```

### 3. Build & Format Visuals
- **KPI Cards:** Highlight headline numbers with custom titles, rounded borders, and accent bars.
- **Format Painter:** Style one visual thoroughly, then copy its formatting across the rest of the page.
- **Sorting by Column:** Sort age bands logically by linking `AgeGroup` to a numeric sort column.
- **Bins & Groups:** Right-click a numeric field (e.g., `Age` or `Customer Age`) → **New Group** → choose **Bin** (`Size: 5` or `10`).
- **Non-Native Visuals:**
  - *Lollipop Chart:* Simulate with a **Line and Stacked Column Chart** or layered dot + bar visual.
  - *Butterfly Chart:* Pair two gender-filtered bar charts with one axis reversed to compare categories side-by-side.

### 4. Apply Filters & Slicers
| Filter Type | Scope | Example Used |
| :--- | :--- | :--- |
| **Basic Filter** | Page / Visual | `Department` IN (`Human Resources`, `Research & Development`) |
| **Advanced Filter** | Visual / Page | `MonthlyIncome >= 10000` |
| **Top N Filter** | Single Visual | Top 4 `JobRole` by `SUM(JobSatisfaction)` |
| **Slicers** | On-canvas interactive | `Country`, `Department`, `Gender`, `Title` search |

---

## Power BI Dashboards Showcase

### Experiment 5 — Components, Flow of Work & Interface
Illustrates the four core Power BI components, the five-stage data-to-insight pipeline, and the annotated Report View workspace.

![Experiment 5 Power BI Interface & Workflow](outputs/Exp05_PowerBI_Interface_Workflow.png)

### Experiment 6 — Querying Data & Power Query Editor (ETL)
**Dataset:** `Exp-6_SalesForCourse_quizz_table (1).xlsx` | **File:** `Power BI/PRO6.pbix`  
Demonstrates importing Excel data, promoting headers, validating types, removing bottom 10 rows and null columns, and visualizing post-ETL revenue by Country (`United States: $10.38M`, `UK: $4.28M`, `Germany: $4.24M`, `France: $3.45M`) and Top 10 States.

![Experiment 6 Power BI Query Editor ETL](outputs/Exp06_PowerBI_Query_Editor_ETL.png)

### Experiment 7 — Reports & Visualizations (HR Analytics)
**Dataset:** `Exp-7 and 8_HR_Analytics.csv`  
Combines KPI cards (`1,480` employees, `238` attrition, `16.1%` rate, `36.9 yrs` avg age), Department Pie chart, Age Group Stacked Column chart, Gender Donut chart, Job Satisfaction Matrix, and Education Field horizontal bar chart with consistent rounded-card formatting.

![Experiment 7 Power BI Reports & Visualizations](outputs/Exp07_PowerBI_Reports_Visualizations.png)

### Experiment 8 — Filters & Dashboard Formatting
**Dataset:** `Exp-7 and 8_HR_Analytics.csv`  
Demonstrates stacking Basic (`HR + R&D` → `1,030` employees), Advanced (`MonthlyIncome >= $10,000` → `205` employees), and Top N (`Top 4 Job Roles` by satisfaction) filters alongside the four standard Power BI filter scopes.

![Experiment 8 Power BI Filters & Dashboard Formatting](outputs/Exp08_PowerBI_Filters_Dashboard.png)

### Experiment 9 — Sales Revenue Analysis Dashboard
**Dataset:** `Exp-9_salesforcourse-4fe2kehu.csv` (`34,866` clean rows)  
Tracks `$22.34M` total revenue, `$20.08M` cost, `$2.26M` gross profit, and `$496.5K` average revenue per state across state leaders (`California: $6.1M`), monthly trends, Age bins (size 10), regional donut breakdown, a Female vs. Male Butterfly chart, and profitable (`12`) vs. non-profitable (`33`) states.

![Experiment 9 Power BI Sales Revenue Dashboard](outputs/Exp09_PowerBI_Sales_Revenue_Dashboard.png)

### Experiment 11 — Complete HR Analytics Dashboard
**Dataset:** `Exp-11_HR_Analytics.csv` | **File:** `Power BI/PRO11.pbix`  
Features 5 DAX KPI cards (`1,480` total, `238` attrition, `16.1%` rate, `1,242` active, `36.9` avg age), a Gender Attrition Lollipop chart (`Male: 17.0%`, `Female: 14.7%`), Department Pie chart, Age Group bar chart, Job Satisfaction Matrix, Education Field bar chart, and multi-donut Gender × Age Group breakdowns.

![Experiment 11 Power BI HR Analytics Dashboard](outputs/Exp11_PowerBI_HR_Analytics_Dashboard.png)

### Experiment 12 — Amazon Prime Content Dashboard
**Dataset:** `Exp-12-amazon_prime_titles.csv` (`9,668` titles) | **File:** `Power BI/PRO12.pbix`  
Covers Movies (`7,814` / `80.8%`) vs. TV Shows (`1,854` / `19.2%`) donut chart, release-year area chart (1990–2021), Top 10 genres (`Drama: 3,687`, `Comedy: 2,099`, `Action: 1,657`), top producing countries (`45` total), and a searchable Title & Description table with slicer.

![Experiment 12 Power BI Amazon Prime Dashboard](outputs/Exp12_PowerBI_Amazon_Prime_Dashboard.png)

---

## Companion Tableau Dashboards & Quick Guide

The repository also includes the Tableau Desktop labs (`tabealu/`):
- **Experiment 1** (`PRO1.twb`) — Workspace, Dimensions vs. Measures, Sorting & Filters (`Exp-1_vg_sales.csv`: `$8,905.3M` sales, `16,539` titles).
- **Experiment 2** (`PRO2.twb`) — Excel/MySQL connections & Inner, Left, Right, and Full Outer Joins (`Exp - 2 _joins.xlsx`).
- **Experiment 3** (`PRO3.twb`) — Chart formatting, mark annotations, calculated field `[Global Sales] - [EU Sales]`, and `[Select Genre]` parameter (`Exp-3_vg_sales.csv`).
- **Experiment 4** (`PRO4.twbx`) — Dashboard containers, Action Filters (`Use as Filter`), and Tailoring-In Story (`health_expenditure_canada_1975_2018_synthetic*.csv`).
- **Experiment 10** (`PRO10.twb`) — Symbol map, Belgium GDP bar chart (2006–2024), 2010 pie chart, Bhutan vs. Costa Rica comparison, and circle/scatter views (2004–2006) (`Exp-10_world_gdp_data.csv`).

![Experiment 1 Tableau Workspace](outputs/Exp01_Tableau_Workspace_Dashboard.png)
![Experiment 2 Tableau Data Joins](outputs/Exp02_Tableau_Data_Joins.png)
![Experiment 3 Tableau Calculated Fields & Parameters](outputs/Exp03_Tableau_Calculated_Fields_Parameters.png)
![Experiment 4 Tableau Storytelling](outputs/Exp04_Tableau_Dashboard_Storytelling.png)
![Experiment 10 Tableau GDP Dashboard](outputs/Exp10_Tableau_GDP_Analysis_Dashboard.png)

---

## Best Practices & Lessons Learned
- **Clean before charting:** Always inspect for trailing commas, shifted columns, and mismatched types in Power Query Editor before creating visuals.
- **Keep filter context visible:** Layering Basic, Advanced, and Top N filters changes KPI totals—always show active slicers or subtitles clearly.
- **Use consistent formatting:** Uniform card borders, color palettes, readable labels, and logical sort orders turn raw charts into executive-ready dashboards.
- **Explain non-standard visuals:** When simulating Lollipop or Butterfly charts in Power BI, label axes and measures clearly so viewers immediately understand the comparison.

> All files are kept locally. Nothing has been pushed to GitHub.
