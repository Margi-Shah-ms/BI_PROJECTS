<div align="center">

# 📊 Student Performance Analysis Dashboard

### An End-to-End Business Intelligence & Data Visualization Project in Power BI

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Power Query" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX" />
  <img src="https://img.shields.io/badge/Data%20Analytics-4B8BBE?style=for-the-badge&logo=googleanalytics&logoColor=white" alt="Data Analytics" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pages-4%20Interactive%20Dashboards-blue?style=flat-square" alt="Pages" />
  <img src="https://img.shields.io/badge/Students%20Analyzed-1%2C000-orange?style=flat-square" alt="Students Analyzed" />
  <img src="https://img.shields.io/badge/Theme-Fluent2--CY26SU12-lightgrey?style=flat-square" alt="Theme" />
  <img src="https://img.shields.io/badge/License-Educational-green?style=flat-square" alt="License" />
</p>

</div>

---

## 📌 Project Overview

The **Student Performance Analysis Dashboard** is an interactive **Power BI (`.pbix`)** business intelligence solution built to help educators, school administrators, and analysts transform raw academic data into clear, actionable insights. 

Rather than looking at disconnected spreadsheets, this multi-page report brings **academic scores**, **attendance records**, and **student behavior logs** together in one place—complete with guided navigation, dynamic cross-filtering, custom hover tooltips, drill-through views, and bookmarks.

---

## 🎯 Business Objectives

- **Track Academic Performance:** Monitor overall average scores, subject-wise strengths/weaknesses, and grade distributions across Classes 1–12.
- **Monitor Attendance Patterns:** Identify absentee trends by class, section, and month to spot disengagement early.
- **Analyze Student Behavior:** Categorize and track positive and negative behavioral incidents across terms.
- **Enable Self-Service Analytics:** Provide intuitive slicers and drill-through capabilities so non-technical users can explore individual student records effortlessly.

---

## 🛠️ Tech Stack & Tools Used

| Tool / Technology | Purpose in Project |
| :--- | :--- |
| **Power BI Desktop** | Core BI tool for data modeling, interactive visuals, and report layout |
| **Power Query Editor** | ETL pipeline for data cleaning, type standardization, and transformations |
| **DAX (Data Analysis Expressions)** | Calculated columns, dynamic KPIs, and aggregation measures |
| **UI / UX Assets** | Styled using the `Fluent2-CY26SU12` base theme with custom icons & navigation buttons |

---

## 🚀 What We Have Done (End-to-End Workflow)

### 1. Data Cleaning & Transformation (Power Query)
Before building any visuals, the raw datasets were thoroughly cleaned and prepared:
- **Handled Missing & Null Values:** Removed or imputed blank records to prevent skewed averages and broken visuals.
- **Removed Duplicates:** Eliminated duplicate entries to maintain accurate student counts and data integrity.
- **Standardized Data Types:** Enforced correct data types for scores, percentages, dates, IDs, and text fields.
- **Column Normalization:** Renamed columns consistently, trimmed extra whitespace, and standardized text casing.
- **Conditional & Helper Columns:** Created categorical groupings (such as Performance Categories: `Low`, `Medium`, `High`) and date hierarchies (`Year > Quarter > Month > Day`) for multi-level slicing.

### 2. Data Modeling & KPIs (DAX)
- Connected academic, attendance, and behavior data seamlessly to enable cross-page filtering.
- Engineered headline **KPI Cards** across every page so key metrics are visible at a glance:
  - **Academic Metrics:** `Average Score` (`49.89`), `% Score` (`0.50`), and `Total Students` (`1,000`).
  - **Attendance Metrics:** `Attendance %`, `Total Present Students`, and `Absent Count` (`10K`).
  - **Behavior Metrics:** `Total Behavior Records` (`7K`), `Students with Behavior Records` (`1K`), and `Distinct Behavior Types` (`5`).

### 3. Multi-Page Dashboard Design & Visualizations
- **Home Page (`Academic & Behavioral Insights`):** Clean landing page featuring custom navigation cards (`Explore`) routing users straight to each analytical view.
- **Page 1 — Students Performance Analysis:**
  - *Performance by Term* line chart to track progress across terms.
  - *Average Score by Class* (Classes 1–12) and *Average Score by Subject* (`Math`, `Science`, `English`, `History`, `Geography`) column charts.
  - *Student Performance* donut chart displaying the `Low` / `Medium` / `High` split (`29.904K` records).
  - *Student Performance Table* with conditional directional arrow icons (⬆️ High, ➡️ Medium, ⬇️ Low).
- **Page 2 — Students Attendance Insights:**
  - *Absent Student by Class* bar chart highlighting classes with the highest absenteeism.
  - *Present vs. Absent* donut visual showing overall attendance ratio.
  - *Total Absent Records by Date* trend line with interactive drill-down (`Year > Quarter > Month > Day`).
  - *Student Attendance Overview Table* with student-level monthly breakdowns.
- **Page 3 — Students Behavior Insights:**
  - *Behavior Count by Type* horizontal bar chart and donut chart covering 5 categories: `Disruptive`, `Late`, `Helpful`, `Participative`, and `Absent without notice`.
  - *Total Behavior Records by Class* column chart and time-hierarchy drill-down line chart.

### 4. Interactive Features & UX Polish
- **Global Slicers:** Filter dashboards dynamically by `Class`, `Section`, `Subject`, and `Term`.
- **Custom Report Tooltips:** Hover over data points to view rich contextual summaries without cluttering the main canvas.
- **Drill-Through Pages:** Jump directly from high-level charts into granular, individual student records.
- **Bookmarks & Navigation:** Saved view states and Home/Back buttons for smooth presentation storytelling.

---

## Screenshots / Output: 
### home page
<img width="1197" height="683" alt="image" src="https://github.com/user-attachments/assets/13c259e9-685f-49ce-9322-6f2595246a55" />

### Performance Analysis
<img width="1201" height="680" alt="image" src="https://github.com/user-attachments/assets/161f8eca-6ff5-4441-a3c1-84fae0d967b1" />

### Attendance Insights
<img width="1199" height="676" alt="image" src="https://github.com/user-attachments/assets/f5b07a6a-91c6-4683-8d6a-6c5039cc7614" />

### Behavior Insights
<img width="1198" height="679" alt="image" src="https://github.com/user-attachments/assets/435dcdc6-555b-4014-a7f6-8fba6f7414d7" />

### model view
<img width="1104" height="585" alt="image" src="https://github.com/user-attachments/assets/18d53afe-06eb-478f-8bd8-bdce040480e4" />

### tooltip: 
<img width="774" height="502" alt="image" src="https://github.com/user-attachments/assets/374452e3-5205-4c10-807f-749e9a112ca8" />

### drill through
<img width="682" height="233" alt="image" src="https://github.com/user-attachments/assets/164ad9ac-b7c2-4ff9-a5fd-70c5ee37674e" />

### bookmarks: 
<img width="285" height="344" alt="image" src="https://github.com/user-attachments/assets/c7a839b6-ecd0-49cd-8fc6-d6a9f9d2c876" />

## Key Features

* **Interactive Analytics:** Explore student performance across multiple dimensions using dynamic filters and slicers.
* **Visual Assets & Theme:** Styled using the `Fluent2-CY26SU12` base theme with custom icons and visual resources.
* **Structured Layout:** Organized report pages with clean data visualizations for quick insights.

## Repository Structure

```text
.
├── README.md
├── student_performance.pbix     

```

## Getting Started

### Prerequisites

* **Power BI Desktop** (Windows) — [Download here](https://powerbi.microsoft.com/desktop/)

### How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted, update the data source path/credentials under **Transform data → Data source settings**.
4. Click **Refresh** to load the latest dataset.
