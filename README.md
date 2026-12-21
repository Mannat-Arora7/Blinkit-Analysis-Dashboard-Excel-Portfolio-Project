# 🛒 Blinkit Grocery Sales Dashboard | Excel

An interactive Excel dashboard that analyses Blinkit grocery sales across item categories, outlet types, outlet sizes, locations and establishment years. It is built entirely in Microsoft Excel using an Excel Table, Pivot Tables, Pivot Charts, Slicers and a custom-designed dashboard layout.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Data Dictionary](#-data-dictionary)
- [KPIs](#-kpis)
- [Dashboard Visuals](#-dashboard-visuals)
- [Key Insights](#-key-insights)
- [Excel Features Used](#-excel-features-used)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)

---

## 📖 Project Overview

The goal of this project is to turn raw grocery sales data into a clear, interactive dashboard that helps answer questions such as:

- How much total revenue is generated, and what is the average sale per item?
- Which item categories contribute the most to sales?
- How do different outlet types, sizes and locations perform?
- How does sales performance vary by outlet establishment year?
- How does fat content (Low Fat vs Regular) affect sales across outlet locations?

---

## 📂 Dataset

The dataset was **not sourced from Kaggle or any public data portal**. It was taken from a **shared Google Drive link** provided by someone else, and I have used it here for practice and portfolio purposes.

The dataset file is already included in this repository, so you can use it directly.

- **Records:** 8,523 rows
- **Columns:** 13
- **Source:** Shared via Google Drive
- **Original link:** _[add your Google Drive link here, if you have it]_

---

## 🗂 Data Dictionary

| Column | Description |
|---|---|
| Item Fat Content | Fat category of the item (Low Fat / Regular) |
| Sr. no | Serial number of each record (generated with a formula) |
| Item Identifier | Unique product ID |
| Item Type | Product category (e.g., Dairy, Snack Foods, Soft Drinks) |
| Outlet Establishment Year | Year the outlet was established |
| Outlet Identifier | Unique outlet ID |
| Outlet Location Type | City tier of the outlet (Tier 1 / Tier 2 / Tier 3) |
| Outlet Size | Size of the outlet (Small / Medium / High) |
| Outlet Type | Grocery Store or Supermarket Type 1 / 2 / 3 |
| Item Visibility | Share of display area allotted to the item |
| Item Weight | Weight of the item |
| Sales | Sales amount of the item |
| Rating | Customer rating of the item |

---

## 📊 KPIs

| KPI | Value |
|---|---|
| **Total Sales** | $1.20M |
| **Average Sales** | $141 |
| **Number of Items** | 8,523 |
| **Average Rating** | 4.0 |

The KPI cards on the dashboard are linked to the Pivot Table sheet using `GETPIVOTDATA`, so they update automatically with the pivot tables.

---

## 📈 Dashboard Visuals

The dashboard contains the following analyses:

| Analysis | Chart Type |
|---|---|
| Total Sales by Fat Content | Doughnut chart |
| Fat Content by Outlet Type (Total Sales) | Bar chart |
| Total Sales by Item Type | Bar chart |
| Total Sales by Outlet Establishment Year | Area chart |
| Total Sales by Outlet Size | Doughnut chart |
| Sales by Outlet Location | Funnel chart |
| Total Sales by Outlet Type | Bar chart |
| Average Sales by Outlet Type | Bar chart |

A **Filter Panel** with slicers lets the user filter the whole dashboard by:

- Item Type
- Outlet Location Type
- Outlet Size

---

## 💡 Key Insights

- **Low Fat items** drive about **65%** of total sales ($776K vs $425K for Regular).
- **Fruits and Vegetables** ($178K) and **Snack Foods** ($175K) are the top-selling item categories.
- **Supermarket Type 1** generates the most revenue (about $788K, roughly 65% of total), but average sales per item are nearly the same across all outlet types (about $140 to $142).
- **Tier 3** locations lead in sales ($472K), followed by Tier 2 ($393K) and Tier 1 ($336K).
- **Medium-sized** outlets contribute the most sales ($508K), followed by Small ($445K) and High ($249K).
- Sales peaked for outlets established in **2018** (about $205K).

---

## 🛠 Excel Features Used

- **Excel Table** for structured, dynamic source data
- **Formulas** (`ROW()` for serial numbers, `GETPIVOTDATA` for KPI cards)
- **Pivot Tables** (10 pivot tables on a dedicated sheet)
- **Pivot Charts** (doughnut, bar, area and funnel charts)
- **Slicers** for interactive filtering
- **Dashboard design** using shapes, text boxes, icons and a consistent colour theme

---

## 📁 Project Structure

```
📦 Blinkit-Grocery-Excel-Dashboard
 ┣ 📄 Blinkit_Grocery_Excel_Project.xlsx   # Excel workbook (data, pivot tables, dashboard)
 ┣ 📄 <dataset file>                        # Dataset used in the project
 ┣ 🖼 dashboard.png                         # Dashboard screenshot
 ┗ 📄 README.md
```

The workbook has three sheets:

1. **Blinkit Grocery Data**: the raw data stored as an Excel Table
2. **Pivot Table**: all pivot tables and KPI calculations
3. **Dashboard**: the final interactive dashboard

---

## ▶️ How to Use

1. Clone or download this repository.
2. Open `Blinkit_Grocery_Excel_Project.xlsx` in **Microsoft Excel** (2016 or later recommended; the funnel chart needs Excel 2019 / Microsoft 365).
3. Go to the **Dashboard** sheet.
4. Use the slicers in the **Filter Panel** to explore the data interactively.

---

## 🙌 Acknowledgements

Thanks to the person who shared the dataset through Google Drive.

---

⭐ If you found this project useful, consider giving the repository a star!
