# 🛒 Supermarket Sales Analysis | Microsoft Excel

An interactive Excel data analysis project exploring supermarket sales performance, customer purchasing behaviour and business trends using Power Query, PivotTables, PivotCharts, dynamic KPIs and slicers.

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-107C41?style=for-the-badge)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 📌 Project Overview

This project analyses 1,000 supermarket transactions across three branches to identify sales trends, customer preferences and business improvement opportunities.

The project covers the complete data analysis process, from raw data cleaning and transformation to interactive dashboard development and business recommendations.

## 🎯 Project Objectives

- Analyse monthly and branch-wise sales performance.
- Identify the highest and lowest-performing product categories.
- Understand customer purchasing behaviour.
- Analyse payment preferences and shopping patterns.
- Create interactive dashboards with dynamic KPIs.
- Provide actionable business recommendations.

---

## 📊 Sales Performance Dashboard

![Sales Dashboard](Screenshots/06_Sales_Dashboard.png)

### Dashboard Features

- Monthly Sales Trend
- Branch-wise Sales
- Sales by Product Category
- Sales by Day of Week
- Dynamic KPI Cards
- Interactive Month, Branch and Product Line slicers

---

## 👥 Customer Analysis Dashboard

![Customer Dashboard](Screenshots/07_Customer_Dashboard.png)

### Dashboard Features

- Sales by Gender
- Payment Method Distribution
- Customer Type Distribution
- Transactions by Time Period
- Dynamic Customer KPIs
- Interactive Gender, Payment and Time Period slicers

---

## 📁 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Supermarket Sales |
| Total Transactions | 1,000 |
| Original Columns | 17 |
| Total Branches | 3 |
| Product Categories | 6 |
| Time Period | January – March 2019 |
| Cities | Yangon, Mandalay, Naypyitaw |
| Payment Methods | Cash, Credit Card, E-wallet |

[View Dataset](Dataset/)

---

## 🛠️ Tools and Skills Used

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Data analysis and visualisation |
| Power Query | Data cleaning and transformation |
| PivotTables | Data summarisation and aggregation |
| PivotCharts | Visual representation of data |
| Slicers | Interactive filtering |
| GETPIVOTDATA | Dynamic KPI calculations |
| Excel Formulas | Calculations and data transformation |
| Data Formatting | Dashboard design and readability |

### Excel Functions Used

- SUM
- COUNTA
- COUNTIF
- AVERAGE
- IF
- IFERROR
- TEXT
- HOUR
- GETPIVOTDATA

---

## 🔄 Project Workflow

### 1. Raw Data Collection

Imported the original supermarket sales dataset and examined its structure, columns and data types.

<details>
<summary>View Raw Data</summary>

![Raw Data](Screenshots/01_Raw_Data.png)

</details>

### 2. Data Cleaning and Transformation

- Checked for duplicate records and missing values.
- Corrected inconsistent date formats.
- Assigned appropriate data types.
- Standardised column names.
- Formatted numerical and percentage values.
- Created additional columns for Month, Day Name and Time Period.

<details>
<summary>View Cleaned Data</summary>

![Cleaned Data](Screenshots/02_Cleaned_Data.png)

</details>

<details>
<summary>View Power Query Editor</summary>

![Power Query](Screenshots/03_Power_Query.png)

</details>

### 3. Pivot Table Analysis

Created 9 PivotTables to summarise and analyse the dataset.

| Pivot Table | Analysis |
|---|---|
| 1 | Monthly Sales |
| 2 | Branch-wise Sales |
| 3 | Product Category Sales |
| 4 | Day-wise Sales |
| 5 | Gender-wise Sales |
| 6 | Payment Method Distribution |
| 7 | Customer Type Distribution |
| 8 | Transactions by Time Period |
| 9 | Total Quantity and Average Rating |

<details>
<summary>View Pivot Tables</summary>

![Pivot Tables](Screenshots/04_Pivot_Tables.png)

</details>

### 4. KPI Development

Created 8 key performance indicators using Excel formulas and dynamic calculations connected to PivotTables.

<details>
<summary>View KPI Calculations</summary>

![KPIs](Screenshots/05_KPIs.png)

</details>

---

## 📈 Key Performance Indicators

### Sales KPIs

| KPI | Value |
|---|---:|
| Total Sales | 3,22,966.75 |
| Total Orders | 1,000 |
| Total Quantity Sold | 5,510 |
| Average Order Value | 322.97 |

### Customer KPIs

| KPI | Value |
|---|---:|
| Average Customer Rating | 6.97 / 10 |
| Member Transactions | 501 |
| Non-Member Transactions | 499 |
| Share of Member Transactions | 50.10% |

---

## ⚡ Interactive Dashboard Functionality

The dashboards use slicers, PivotTable report connections and dynamic KPI formulas to support interactive analysis.

Users can filter the data using:

- Month
- Branch
- Product Line
- Gender
- Payment Method
- Time Period

The connected charts and KPI cards automatically update according to the selected filters.

Selected comparison charts retain all categories when their own slicer is applied, allowing users to compare the selected category against the others.

### Filtered Sales Dashboard

![Filtered Sales Dashboard](Screenshots/08_Filtered_Sales.png)

### Filtered Customer Dashboard

![Filtered Customer Dashboard](Screenshots/09_Filtered_Customer.png)

---

## 💡 Key Business Insights

### Sales Performance

- January recorded the highest sales of 1,16,291.87.
- February recorded the lowest sales of 97,219.37.
- Branch C generated the highest sales of 1,10,568.71.
- Food and Beverages was the highest-performing product category, generating 56,144.84.
- Health and Beauty recorded the lowest category sales of 49,193.74.
- Saturday sales were approximately 48% higher than Monday sales.

### Customer Behaviour

- Female customers contributed 51.98% of total sales.
- Male customers contributed 48.02% of total sales.
- E-wallet was the most frequently used payment method at 34.5%.
- Members accounted for 50.1% of transactions.
- Afternoon was the busiest shopping period, accounting for 45.4% of transactions.
- The average customer rating was 6.97 out of 10.

<details>
<summary>View Business Insights Worksheet</summary>

![Business Insights](Screenshots/10_Business_Insights.png)

</details>

---

## 💼 Business Recommendations

- Maintain sufficient inventory during peak shopping periods.
- Test promotional offers on Mondays to improve sales.
- Promote Health and Beauty products through targeted discounts and bundles.
- Strengthen customer loyalty programmes through membership rewards.
- Collect customer feedback to identify opportunities for service improvement.

---

## 📂 Repository Structure

```text
Supermarket-Sales-Analysis-Excel/
│
├── Dataset/
│   └── Original supermarket sales dataset
│
├── Excel/
│   └── Excel analysis workbook
│
├── Screenshots/
│   └── Dashboard and analysis screenshots
│
├── Documentation/
│   └── Project_Guide.pdf
│
└── README.md
```

---

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Open the workbook from the Excel folder using Microsoft Excel.
3. Navigate to the Sales Dashboard or Customer Dashboard.
4. Use the slicers to filter the data.
5. Observe the changes in the charts and KPI cards.
6. Clear all slicers on both dashboards to restore the original results.
7. Explore the Business Insights worksheet for findings and recommendations.

If refreshing Power Query, update the CSV source path to the dataset location on your computer.

---

## 📥 Project Files

- [Excel Workbook](Excel/)
- [Original Dataset](Dataset/)
- [Project Documentation PDF](Documentation/Project_Guide.pdf)
- [All Project Screenshots](Screenshots/)

---

## 🎓 Key Learnings

Through this project, I gained practical experience in:

- Cleaning and transforming raw data using Power Query.
- Performing exploratory data analysis in Excel.
- Creating and managing multiple PivotTables.
- Developing dynamic KPIs using GETPIVOTDATA.
- Connecting slicers across multiple PivotTables.
- Designing interactive dashboards.
- Troubleshooting filtering and calculation issues.
- Converting analytical findings into business recommendations.

---

## 👨‍💻 Author

**Ahmad Shaaz**

MCA Graduate | Aspiring Data Analyst | MERN Stack Developer

[GitHub Profile](https://github.com/Shaaz29)

---

If you find this project useful, consider giving it a ⭐.
