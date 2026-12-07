# ApexPlanet Task 3 – Deep-Dive Analysis & Interactive Dashboarding

## Project Overview

This project focuses on performing a deep-dive analysis of retail sales data and developing an interactive business intelligence dashboard.

The objective is to identify important business performance indicators (KPIs), analyze sales trends, understand customer behavior, identify high-performing products and categories, and present meaningful business insights through an interactive dashboard.

The project was developed as part of the **ApexPlanet Data Analytics Internship – Task 3**.

## Objectives

- Define 5 important business KPIs.
- Perform exploratory data analysis (EDA).
- Clean and preprocess the sales dataset.
- Analyze revenue trends and product performance.
- Perform customer and geographical segmentation.
- Develop an interactive sales analytics dashboard.
- Generate actionable business insights.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| Google Colab | Cloud-based development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Plotly | Interactive data visualization |
| Excel | Dataset storage |
| HTML | Interactive dashboard presentation |
| GitHub | Project documentation and hosting |

## Dataset Description

**Dataset:** ApexPlanet_DataAnalytics_Dataset.xlsx

The dataset contains 1,000 sales records and 12 columns.

### Dataset Attributes

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the transaction |
| Customer_ID | Customer identifier |
| Customer_Name | Customer name |
| Age | Customer age |
| Gender | Customer gender |
| City | Customer location |
| Product | Purchased product |
| Category | Product category |
| Quantity | Number of units purchased |
| Unit_Price | Price per unit |
| Total_Sales | Total transaction sales |

**Dataset period:** January 2025 – January 2026.

## Data Cleaning and Preprocessing

The following preprocessing activities were performed:

1. Loaded the Excel dataset using Pandas.
2. Inspected dataset structure, data types and missing values.
3. Converted Order_Date into datetime format.
4. Removed completely duplicated records.
5. Replaced missing Age values with the median age.
6. Replaced missing City values with "Unknown".
7. Created additional Month, Year and Month_Number columns.
8. Prepared the cleaned dataset for visualization and analysis.

### Data Quality Observations

- 20 missing values in Age.
- 13 missing values in City.
- 0 completely duplicated rows.
- 8 repeated Order_ID occurrences, which were retained because repeated IDs may represent multiple transaction lines.

## Key Performance Indicators (KPIs)

Five core business KPIs were defined.

| KPI | Formula | Business Purpose |
|---|---|---|
| Total Revenue | SUM(Total_Sales) | Measures overall sales performance |
| Total Orders | DISTINCTCOUNT(Order_ID) | Measures the number of unique orders |
| Total Quantity Sold | SUM(Quantity) | Measures product demand |
| Average Order Value | Total Revenue / Total Orders | Measures average revenue per unique order |
| Unique Customers | DISTINCTCOUNT(Customer_ID) | Measures customer reach |

### KPI Results

| KPI | Result |
|---|---:|
| Total Revenue | 139,399,439.65 |
| Total Orders | 992 |
| Total Quantity Sold | 5,435 |
| Average Order Value | 140,523.63 |
| Unique Customers | 947 |

*Note: The dataset does not explicitly specify a currency. Revenue values are therefore presented without a currency symbol.*

## Deep-Dive Business Analysis

### 1. Product Category Analysis

Electronics is the highest-revenue category, contributing 50,778,581.70 in sales.

Other categories include:

- Education
- Grocery
- Furniture
- Fashion

### 2. Geographical Analysis

Patna generated the highest city-level revenue, with 19,285,966.89.

This analysis helps identify geographical markets with strong sales performance.

### 3. Product Performance Analysis

Laptop is the highest-revenue product, generating 25,443,008.51.

Mobile is another major revenue contributor.

### 4. Customer Segmentation

Customers are analyzed based on:

- Age
- Gender
- City
- Purchasing behavior

This helps identify customer characteristics and potential target segments.

### 5. Monthly Sales Analysis

Monthly revenue is analyzed to understand sales patterns, identify high-performing periods and observe changes in business performance.

## Interactive Dashboard

The project includes an interactive dashboard developed using Plotly and HTML.

### Dashboard Features

- Five KPI cards.
- Monthly Revenue Trend.
- Revenue by Product Category.
- Revenue by City.
- Top 10 Products by Revenue.
- Customer Age Distribution.
- City filter.
- Category filter.
- Gender filter.

The dashboard updates its KPI values and charts when users change the filters.

### Dashboard Preview

Add your dashboard screenshot here:

`![Sales Analytics Dashboard](screenshots/dashboard.png)`


## Live Dashboard

[Click here to view the Interactive Sales Dashboard](https://darshan7378.github.io/ApexPlanet-Task-3-Sales-Analytics/)

## Project Structure

```text
ApexPlanet-Task-3-Sales-Analytics/
│
├── README.md
├── ApexPlanet_Task3_Sales_Dashboard.ipynb
├── ApexPlanet_Sales_Dashboard.html
├── ApexPlanet_DataAnalytics_Dataset.xlsx
├── cleaned_sales_data.csv
│
└── screenshots/
    └── dashboard.png
```

## How to Run the Project

### Step 1: Open Google Colab

Visit https://colab.research.google.com/

### Step 2: Open the Notebook

Upload `ApexPlanet_Task3_Sales_Dashboard.ipynb` to Google Colab.

### Step 3: Upload Dataset

Upload `ApexPlanet_DataAnalytics_Dataset.xlsx` when prompted.

### Step 4: Execute the Notebook

Run the notebook cells sequentially to perform:

- Data exploration
- Data cleaning
- KPI calculations
- Business analysis
- Data visualization
- Interactive dashboard generation

### Step 5: Open Dashboard

Open the generated `ApexPlanet_Sales_Dashboard.html` file in a web browser. An internet connection is required to load Plotly from its CDN.

## Business Insights

The analysis identifies the following findings:

1. Electronics is the leading revenue-generating category.
2. Patna is the highest-revenue city.
3. Laptop is the highest-revenue product.
4. The business recorded 992 unique order IDs.
5. The business reached 947 unique customers.

These insights can help businesses evaluate product performance, understand customer distribution and identify opportunities for improved sales strategies.

## Conclusion

This project demonstrates how data analytics and interactive visualization can transform raw retail sales data into meaningful business insights.

By combining Python, Pandas, Plotly and Google Colab, the project provides an interactive way to monitor KPIs, analyze revenue performance and explore customer and product segments.

The dashboard supports data-driven decision-making by presenting important business metrics and visual trends in a single interface.

## Internship Information

**Organization:** ApexPlanet Software Pvt. Ltd.  
**Task:** Task 3 – Deep-Dive Analysis & Interactive Dashboarding  
**Domain:** Data Analytics

---

**Developed as part of the ApexPlanet Data Analytics Internship.**
