# Student Performance Analysis Dashboard

A Power BI report designed to analyze student performance metrics, academic trends, and key factors influencing student outcomes.

## video link: 

## Overview

This repository contains the Power BI (`.pbix`) report built to provide an interactive, easy-to-navigate dashboard for educators, administrators, and analysts. It transforms raw student data into actionable insights through Power Query data cleaning, DAX modeling, KPIs, and interactive visualizations.

## What I Have Done

### 1. Data Transformation & Cleaning (Power Query)
Before building the dashboard, the raw dataset was thoroughly cleaned and transformed using **Power Query Editor**:
* **Handled Missing & Null Values:** Removed or imputed missing/blank records to ensure accurate calculations.
* **Removed Duplicates:** Eliminated duplicate student entries to maintain data integrity.
* **Data Type Formatting:** Standardized data types for numerical scores, percentages, dates, and categorical fields (e.g., Text, Whole Number, Decimal).
* **Renamed Columns & Standardized Values:** Gave clear, consistent names to columns and trimmed extra spaces or inconsistent casing.
* **Created Calculated / Conditional Columns:** Added helper columns (such as Pass/Fail status, Grade bands, or Score categories) to support easier slicing and grouping.

### 2. Key Performance Indicators (KPIs)
The dashboard highlights essential academic metrics at a glance:
* **Total Students** — Overall count of students analyzed.
* **Average Score / Overall Performance** — Mean score across subjects/assessments.
* **Pass Percentage / Success Rate** — Proportion of students meeting the passing criteria.
* **Top Performers / Highest Score** — Benchmark for peak student achievement.
* **Attendance / Subject-wise Averages** *(update as per your dataset)*

### 3. Charts & Visualizations
Interactive visuals were designed to uncover trends and comparisons:
* **Bar & Column Charts:** Compare student scores across subjects, classes, or categories.
* **Donut / Pie Charts:** Show distribution of grades, pass/fail ratios, or demographic breakdowns.
* **Line / Area Charts:** Track performance trends over time or across terms/semesters *(if applicable)*.
* **KPI Cards:** Display headline summary metrics clearly at the top of the report.
* **Slicers & Filters:** Enable dynamic filtering by subject, grade, gender, class, or status for deeper exploration.

## Screenshots / Output: 
### home page
<img width="739" height="414" alt="image" src="https://github.com/user-attachments/assets/f332bc51-a40d-410e-968a-d31b500a531e" />

### Performance Analysis
<img width="745" height="427" alt="image" src="https://github.com/user-attachments/assets/c7f633d6-248c-4d42-ae19-0b5fe9df37bf" />

### Attendance Insights
<img width="734" height="430" alt="image" src="https://github.com/user-attachments/assets/1b1024a4-c858-4e9a-8284-37eeae1408e4" />

### Behavior Insights
<img width="733" height="416" alt="image" src="https://github.com/user-attachments/assets/2d596797-34b8-4c29-b53b-b4131c93e26e" />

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
├── student_performance.pbix       # Power BI report file
└── docs/
    └── screenshots/               # Add dashboard preview images here
```

## Getting Started

### Prerequisites

* **Power BI Desktop** (Windows) — [Download here](https://powerbi.microsoft.com/desktop/)

### How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted, update the data source path/credentials under **Transform data → Data source settings**.
4. Click **Refresh** to load the latest dataset.

## Screenshots (TODO)

Add screenshots of your dashboard pages here to showcase the visuals in the repository preview.

## Contributing

Contributions, suggestions, and improvements are welcome! Feel free to open an issue or submit a pull request.

## License

This project is open for educational and analytical use.
