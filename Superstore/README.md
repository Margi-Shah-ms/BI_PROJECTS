# 📊 Superstore Sales & Profit Analysis
### Interactive Business Intelligence Dashboard | Power BI | Practical Report 1

<p align="center">
  <img src="https://img.shields.io/badge/POWER%20BI-Sales%20Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DATASET-Sample%20Superstore-CC0000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DOMAIN-Retail%20Analytics-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-Completed-238636?style=for-the-badge" />
</p>
---

## 🎥 Project Walkthrough & Demo
- **Full Dashboard Presentation (Screen + Commentary):** 
 https://drive.google.com/file/d/1Nw4kmMiJg6sC9lw3Lw-pIoGJYnqUa-j1/view?usp=sharing
 
---

## 📌 Project at a Glance

| Project Details | Description |
|:---|:---|
| **Project Name** | Superstore Sales & Profit Analysis |
| **Project Type** | Business Intelligence & Data Visualization |
| **Practical** | Practical Report 1 (PR 1) |
| **Tool Used** | Microsoft Power BI Desktop |
| **Dataset** | Sample Superstore Sales Dataset |
| **Dataset Size** | Approximately 9,994 records |
| **Report Pages** | Home Page, Dashboard, Order Details |
| **Organization** | Red & White Skill Education |
| **Project Status** | Completed |

---

## 🎯 1. Project Overview

Turning raw data into meaningful business insights!

The **Superstore Sales & Profit Analysis** project is an interactive Business Intelligence report developed using Microsoft Power BI Desktop as part of Practical Report 1 (PR 1) at Red & White Skill Education.

The project focuses on analyzing retail sales transactions to understand business performance through key performance indicators (KPIs), category-wise sales, regional profitability, and detailed order records.

The main objective is to transform raw retail data into meaningful visual insights that help users explore sales trends, evaluate profitability, compare business performance, and make data-driven observations.

### Key Business Objectives

- Monitor overall sales, profit, quantity, and average discount.
- Compare sales performance across product categories.
- Evaluate profit contribution across different regions.
- Explore detailed order-level information.
- Build an interactive report with slicers and cross-filtering.
- Present business insights through a clean and user-friendly dashboard.

---

## 🧰 2. Tools & Technologies

| Tool / Technology | Purpose |
|:---|:---|
| **Power BI Desktop** | Dashboard development and visualization |
| **Power Query Editor** | Data cleaning and transformation |
| **Data Modeling** | Organizing the dataset and fields |
| **DAX / Aggregations** | Calculating and displaying business metrics |
| **Microsoft Excel / CSV** | Dataset handling |

### Dataset Information

| Attribute | Details |
|:---|:---|
| Dataset Name | Sample Superstore |
| File Format | CSV |
| Records | Approximately 9,994 |
| Data Domain | Retail / Sales |
| Main Metrics | Sales, Profit, Discount, Quantity |
| Dimensions | Region, Category, Segment, Customer, Order Date |

**Dataset Source:** [Kaggle – Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

### 🎨 Dashboard Colour Palette

| Design Element | Colour | HEX Code |
|:---|:---|:---|
| Primary – Sales | Red | `#CC0000` |
| Secondary – Profit & Typography | Charcoal | `#4A4A4A` |
| Canvas Background | Light Gray | `#F5F5F5` |

---

## ⚙️ 3. Data Preparation & Transformation

Before developing the dashboard, the dataset was prepared using **Power Query Editor**. A total of 15 applied transformation steps were used to clean, organize, and structure the data.

### Data Cleaning Workflow

| Step | Transformation | Description |
|:---:|:---|:---|
| 01 | Data Connection | Imported the Sample Superstore CSV dataset. |
| 02 | Promote Headers | Converted the first row into column headers. |
| 03 | Rename Columns | Standardized column names for better readability. |
| 04 | Data Types | Assigned appropriate data types to date, numeric, and categorical columns. |
| 05 | Null Handling | Checked Sales and Profit columns and removed null/invalid entries. |
| 06 | Segment Filtering | Retained Consumer and Corporate segments, excluding Home Office. |
| 07 | Column Splitting | Split Order ID using the hyphen delimiter. |
| 08 | Column Removal | Removed unnecessary columns to keep the model clean. |

**Additional preparation:** Order Date was converted to Date, Sales, Profit and Discount to Decimal, and Quantity to Whole Number.

---

## 📈 4. Dashboard Development & Visualizations

The report is organized into three pages, each serving a different purpose.

### 🏠 Page 1 – Home Page

A dedicated landing page designed to introduce the project and provide easy navigation.

**Key elements:**
- Project title and introduction.
- Dashboard navigation card.
- Detailed Report navigation card.
- Interactive Explore buttons for page navigation.

### 📊 Page 2 – Sales & Profit Dashboard

The main analytical page provides an overview of business performance through four KPI cards, slicers, and two visualizations.

#### Executive KPI Summary

| KPI | Description | Displayed Value |
|:---|:---|---:|
| Total Sales | Overall sales revenue | **1.50M** |
| Total Profit | Overall business profit | **178.57K** |
| Average Discount | Average discount offered | **0.16** |
| Total Quantity | Total quantity of products sold | **25K** |

#### Visual Analysis

| Visualization | Chart Type | Business Purpose |
|:---|:---|:---|
| Sales by Category | Clustered Bar Chart | Compares sales across Furniture, Office Supplies, and Technology. |
| Profit by Region | Clustered Bar Chart | Evaluates profitability across different geographical regions. |

**Dashboard Features:**
- Four executive KPI cards.
- Region and Category dropdown slicers.
- Top 5 Sub-Categories by Sales filter.
- Page-level Ship Mode filtering.
- Interactive chart cross-filtering.
- Data labels and formatted metric values.

### 📋 Page 3 – Order Details

A detailed tabular view designed to explore individual order records and supporting business information.

**Fields included:**
- Order ID.1
- Order ID.2
- Order Date hierarchy (Year, Quarter, Month, Day)
- Category
- Sub Category
- Customer Name
- Sales
- Profit
- Quantity

The table also includes summary totals to support detailed data exploration.

---

## 🔄 5. Interactivity & Report Features

The dashboard includes interactive features to make business analysis more flexible and user-friendly.

| Feature | Implementation |
|:---|:---|
| Region Slicer | Filters report visuals based on selected regions. |
| Category Slicer | Allows category-wise analysis. |
| Page-Level Filter | Ship Mode restricted to Standard Class and Second Class. |
| Visual-Level Filter | Displays Top 5 Sub-Categories by Sales. |
| Cross-Filtering | Configured 3+ source visual interaction pairs. |
| KPI Interaction | Prevented chart selections from distorting top-level KPI cards. |
| Page Navigation | Explore buttons connect the Home Page to the report pages. |
| Report Layout | 16:9 aspect ratio (1280 × 720). |

**Report Theme & Alignment:** Applied the Fluent / CopilotDefault built-in Power BI theme, enabled Snap-to-Grid alignment, and configured the canvas background.
---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=9BCBC5&height=110&section=header&text=Output%20Screenshots&fontSize=26&fontColor=243B3B&animation=fadeIn&fontAlignY=38" width="100%" />
</p>

### Home Page
The landing page provides an organized introduction and navigation to the analytical sections.

<img width="1147" height="644" alt="image" src="https://github.com/user-attachments/assets/8ad21c33-98a5-4ee1-880a-d93fe0b4bfd2" />

### Dashboard Overview
The main dashboard presents executive KPIs, category-wise sales, and regional profit performance.

<img width="1150" height="642" alt="image" src="https://github.com/user-attachments/assets/9ec2bd32-7654-4f4f-bab5-55523d82c642" />

### Order Details
Detailed order-level records for deeper exploration.

<img width="1149" height="644" alt="image" src="https://github.com/user-attachments/assets/025a4c91-b4bf-47ac-929d-2f7b60286472" />

### Mobile Layout
The report was also arranged in Power BI's mobile layout for a mobile-friendly viewing experience.

<p align="center">
  <img width="365" height="640" alt="image" src="https://github.com/user-attachments/assets/9d17ebb4-203a-46e3-828d-7e34c6138845" />
  <img width="377" height="652" alt="image" src="https://github.com/user-attachments/assets/420e88a8-1972-44ad-b91c-53a0ce9852f6" />
  <img width="382" height="643" alt="image" src="https://github.com/user-attachments/assets/5fcece88-b2ce-414c-814f-bcceadaf224d" />

</p>

### Data Model View

<img width="70%" src="https://github.com/user-attachments/assets/8c0d2d92-47ef-4aa7-9290-f6533cbcb162" alt="Power BI Data Model"/>

### Dataset View

<img width="45%" src="https://github.com/user-attachments/assets/62c51847-16c7-4490-9f1c-1255c214562f" alt="Power BI Dataset View"/>

---

## 📂 7. Repository Structure

```text
Superstore-Sales-Profit-Analysis/
│
├── superstore.pbix
│
├── dataset/
│   └── SampleSuperstore.csv
│
├── theme/
│   └── custom_theme.json
│
├── screenshots/
│   ├── home_page.png
│   ├── dashboard_overview.png
│   ├── order_details.png
│   └── mobile_layout.png
│
└── README.md
```

---

## 🚀 8. How to Run the Project

Follow these steps to explore the Power BI report:

1. Clone or download this repository.
2. Locate the `superstore.pbix` file.
3. Open it using Microsoft Power BI Desktop.
4. If prompted, verify the dataset source and refresh the data.
5. Navigate through the Home Page, Dashboard, and Order Details.
6. Use the Region and Category slicers to explore the data.
7. Select chart bars to observe interactive filtering across visuals.

---

## 🎓 9. Learning Outcomes

Working on this project provided practical exposure to:

- Importing and preparing real-world-style retail datasets.
- Data cleaning and transformation using Power Query.
- Understanding KPIs and business performance metrics.
- Creating interactive charts and dashboard layouts.
- Applying filters, slicers, and cross-filtering.
- Organizing report pages for better user experience.
- Presenting analytical information through data visualization.

---

## 💡 Project Reflection

This project was an opportunity to apply classroom learning to a practical Business Intelligence task.

Beyond creating charts, the focus was on understanding the dataset, preparing information for analysis, selecting meaningful KPIs, and presenting the results in a structured and interactive format.

**The goal was not just to visualize data, but to make business information easier to understand and explore.**

---

<p align="center">
  <b>Superstore Sales & Profit Analysis</b><br/>
  Built with Microsoft Power BI Desktop<br/>
  <i>Learning • Analyzing • Visualizing</i>
</p>
