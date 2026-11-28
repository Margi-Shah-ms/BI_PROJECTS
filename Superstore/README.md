# Superstore Sales & Profit Analysis — Power BI Dashboard (PR 1)

![Power BI](https://img.shields.io/badge/Tool-Power%20BI%20Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Dataset](https://img.shields.io/badge/Dataset-Sample%20Superstore-CC0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-4A4A4A?style=for-the-badge)

---
## 🎥 Video Walkthrough
* **Video Demonstration (Face + Screen):*
  https://drive.google.com/file/d/1maUgPJ9l3MWhfk2HFLg9JSfNwjP3XE6g/view?usp=sharing

---

## 📋 Project Overview
This project presents an interactive two-page business intelligence report built in **Microsoft Power BI Desktop** using the **Sample Superstore Sales Dataset** as part of **Practical Report 1 (PR 1)** at **Red & White Skill Education**.

The objective of this dashboard is to transform raw retail transaction data into actionable insights by tracking core KPIs (**Sales, Profit, Quantity, and Average Discount**), comparing category and regional performance, and providing granular order-level records for deeper exploration.

---

## 🔗 Dataset & Tools Used
* **Tool:** Microsoft Power BI Desktop (Power Query Editor, Report View, Data Modeling)
* **Dataset:** Sample Superstore Sales Dataset (~9,994 records)
* **Dataset Source:** [Kaggle — Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
* **Color Palette:**
  * Primary (Sales): `#CC0000` (Red)
  * Secondary (Profit & Typography): `#4A4A4A` (Charcoal)
  * Canvas Background: `#F5F5F5` (Light Gray)

---

## 🛠️ Step-by-Step Implementation

### 1. Data Connection & Power Query Transformations (Tasks 1–3)
Before building visuals, the raw dataset was cleaned and shaped in **Power Query Editor** using **15 applied steps**:
* **Connected & Promoted Headers:** Imported the Superstore dataset and set the first row as column headers.
* **Renamed Columns:** Standardized column names for clarity (e.g., `Sub-Category` → `Sub Category`).
* **Data Type Formatting:** Converted `Order Date` to Date, `Sales` & `Profit` & `Discount` to Decimal, and `Quantity` to Whole Number.
* **Null Handling:** Checked key metric columns (`Sales`, `Profit`) and removed null/invalid entries.
* **Segment Filtering:** Filtered `Segment` to retain only **Consumer** and **Corporate** orders (excluding *Home Office*).
* **Column Splitting:** Split `Order ID` by the `-` delimiter (`Order ID.1`, `Order ID.2`) to isolate the region code and order number.
* **Column Removal:** Dropped unnecessary columns (`Row ID`, `Country`, `Postal Code`) to keep the model clean and lightweight.

### 2. Dashboard Design & Visuals (Tasks 4–8)
* **Page 1 — Superstore Sales & Profit Overview:**
  * **4 Executive KPI Cards:** Top-row horizontal cards displaying **Total Sales (`1.50M`)**, **Total Profit (`178.57K`)**, **Average Discount (`0.16`)**, and **Total Quantity (`25K`)**.
  * **Sum of Sales by Category:** Clustered horizontal bar chart styled in primary red (`#CC0000`), sorted descending with formatted data labels (`M`) and clean gridlines.
  * **Sum of Profit by Region:** Clustered horizontal bar chart styled in charcoal (`#4A4A4A`) with a descriptive subtitle (*All Years · Consumer & Corporate Segments*) and formatted data labels (`K`).
* **Page 2 — Order Details:**
  * **Order Records Table:** Detailed tabular breakdown showing `Order ID.1`, `Order ID.2`, Date hierarchy (`Year`, `Quarter`, `Month`, `Day`), `Category`, `Sub Category`, `Customer Name`, `Sales`, `Profit`, and `Quantity` with summary totals.

### 3. Interactivity, Filtering & Theme (Tasks 9–13)
* **Slicers:** Added horizontal dropdown slicers for **Region** and **Category** at the top of Page 1.
* **Filter Panel Configuration:**
  * *Page-Level Filter:* Restricted `Ship Mode` to **Standard Class** and **Second Class**.
  * *Visual-Level Filter:* Configured **Top 5 Sub-Categories by Sales** on the bar chart visual.
* **Report Formatting & Theme:** Configured a `16:9` (`1280 × 720`) layout, applied a built-in Power BI theme (`Fluent / CopilotDefault`), enabled Snap-to-Grid alignment, and set `#F5F5F5` canvas backgrounds.
* **Cross-Filtering (Edit Interactions):** Configured 3+ source visual interaction pairs so bar charts cross-filter one another without distorting top-level KPI cards, while the `Region` slicer dynamically filters all visuals.

---

## 📸 Dashboard Screenshots

### Page 1: Dashboard Overview
<img width="1069" height="638" alt="Page 1 Overview" src="https://github.com/user-attachments/assets/c6e8033e-d630-4bac-992e-11827d3e3280" />

### Page 2: Order Details Table
<img width="1138" height="650" alt="Page 2 Order Details" src="https://github.com/user-attachments/assets/4d404c93-d223-400e-a604-0872a7f098ab" />

---

## 📂 Repository Structure
```text
├── superstore.pbix                  # Completed Power BI Desktop report file
├── dataset/
│   └── SampleSuperstore.csv         # Raw dataset used for analysis
├── theme/
│   └── custom_theme.json            # Theme configuration file (if exported)
├── screenshots/
│   ├── page1_overview.png           # Screenshot of Page 1 Dashboard
│   └── page2_order_details.png      # Screenshot of Page 2 Order Records
└── README.md                        # Project documentation
```

---

## 🚀 How to Run This Project
1. Download or clone this repository.
2. Open `superstore.pbix` in **Microsoft Power BI Desktop**.
3. Use the **Region** and **Category** slicers or click directly on any chart bar to interactively explore Sales and Profit metrics.
