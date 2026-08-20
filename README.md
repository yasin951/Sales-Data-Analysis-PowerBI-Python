# 📊 Sales Data Analysis — Python & Power BI

## Project Overview

This is a complete end-to-end **Sales Data Analysis project** built using **Python, Jupyter Notebook, and Power BI**.

The project starts with a sales dataset, performs data analysis and visualization in Python, and then uses the analyzed data to build a fully interactive Power BI dashboard.

The complete workflow is:

**Sales Dataset → Python Data Analysis → Jupyter Notebook Visualizations → Power BI Dashboard → Business Insights**

---

## 🎯 Project Objective

The objective of this project is to analyze sales data and understand:

- Overall sales and profit performance
- Monthly sales and profit trends
- Category performance
- Subcategory performance
- Product performance
- Customer performance
- Customer segmentation
- Regional performance
- Discount impact on sales and profit
- Profit margins
- Business performance through interactive dashboards

The project is focused on turning raw sales data into meaningful business insights.

---

## 🛠️ Tools & Technologies

### Python
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### Power BI
- Power Query
- DAX
- Data visualization
- KPI cards
- Tables and scorecards
- Interactive navigation
- Business performance dashboard

### GitHub
- Project documentation
- Source files
- Jupyter Notebook
- Power BI report
- Dashboard screenshots

---

## 📁 Dataset

The project uses a sales dataset containing **1,005 records and 12 columns** before data cleaning.

The main columns include:

- `Order_ID`
- `Order_Date`
- `Product`
- `Category`
- `Customer`
- `Region`
- `Quantity`
- `Unit_Price`
- `Discount`
- `Sales`
- `Profit`
- `Payment_Mode`

### Data Cleaning

The dataset was checked for data-quality issues before analysis.

The analysis identified:

- **5 missing Discount values**
- **5 missing Payment_Mode values**
- **5 duplicate rows**

The missing values were handled and duplicate records were removed before continuing the analysis.

---

# 🐍 Python Analysis

The first stage of the project was completed using **Jupyter Notebook**.

The Python workflow includes:

1. Importing Python libraries
2. Loading the sales dataset
3. Exploring the dataset
4. Checking dataset shape
5. Checking data types
6. Generating statistical summaries
7. Identifying missing values
8. Identifying duplicate records
9. Cleaning the dataset
10. Performing sales analysis
11. Performing business-level analysis
12. Creating data visualizations
13. Extracting useful business insights

The notebook uses **Pandas, NumPy, Matplotlib, and Seaborn** for analysis and visualization.

Notebook:

`notebooks/Sales_Analysis_Project.ipynb`

The Python analysis is the foundation for the Power BI dashboard.

---

# 📊 Power BI Dashboard

After completing the Python analysis and visualizations, the project was developed further in **Power BI**.

The final Power BI report is a fully interactive dashboard with navigation buttons between different analysis pages.

## Dashboard Pages

### 1. KPI Summary

Provides an executive overview of the business with key KPIs:

- Total Sales
- Total Profit
- Profit Margin
- Total Quantity / Orders

### 2. Monthly Performance

Analyzes:

- Monthly Sales
- Monthly Profit
- Sales and Profit trends
- Monthly performance details

### 3. Category Performance

Analyzes:

- Sales by Category
- Profit by Category
- Profit Margin by Category
- Category scorecard

### 4. Customer Performance

Analyzes:

- Customer sales
- Customer profit
- Customer orders
- Customer leaderboard
- Customer performance

### 5. Customer Segmentation

Analyzes different customer groups such as:

- Low Value Customers
- Loyal Customers
- Regular Customers
- VIP Customers

The page provides a customer-segmentation value map and segment summary.

### 6. Discount Analysis

Analyzes:

- Discount bands
- Sales by discount
- Profit by discount
- Profit margin by discount
- Discount guardrails

### 7. Product Performance

Analyzes:

- Top products by sales
- Product sales
- Product profit
- Product profit margin
- Product scoreboard

### 8. Regional Performance

Analyzes:

- Regional sales
- Regional profit
- Regional profit margin
- Regional scorecard

### 9. SubCategory Performance

Analyzes:

- Subcategory sales
- Subcategory profit
- Subcategory profit margin
- Top subcategories

---

## 📌 Key Dashboard KPIs

The final Power BI dashboard shows:

| KPI | Value |
|---|---:|
| Total Sales | **1.27M** |
| Total Profit | **192.67K** |
| Profit Margin | **15.13%** |
| Total Quantity | **5K** |

---

# 🖼️ Dashboard Screenshots

The `Screenshots` folder contains screenshots of the completed interactive Power BI dashboard.

### KPI Summary

![KPI Summary](Screenshots/KPI_Summary.png)

### Monthly Performance

![Monthly Performance](Screenshots/Monthly_Performance.png)

### Category Performance

![Category Performance](Screenshots/Category_Performance.png)

### Customer Performance

![Customer Performance](Screenshots/Customer_Performance.png)

### Customer Segmentation

![Customer Segmentation](Screenshots/Customer_Segmentation.png)

### Discount Analysis

![Discount Analysis](Screenshots/Discount_Analysis.png)

### Product Performance

![Product Performance](Screenshots/Product_Performance.png)

### Regional Performance

![Regional Performance](Screenshots/Regional_Performance.png)

### SubCategory Performance

![SubCategory Performance](Screenshots/SubCategory_Performance.png)

---

# 📂 Project Structure

```text
Sales-Data-Analysis-Python/
│
├── data/
│   └── Sales_Analysis_Dataset.csv
│
├── notebooks/
│   └── Sales_Analysis_Project.ipynb
│
├── powerbi/
│   └── Sales_Data_Analysis_DashBoard.pbix
│
├── Screenshots/
│   ├── KPI_Summary.png
│   ├── Monthly_Performance.png
│   ├── Category_Performance.png
│   ├── Customer_Performance.png
│   ├── Customer_Segmentation.png
│   ├── Discount_Analysis.png
│   ├── Product_Performance.png
│   ├── Regional_Performance.png
│   └── SubCategory_Performance.png
│
├── src/
├── visualizations/
├── README.md
└── requirements.txt
```

---

# 🚀 How to Use

## Python Notebook

Install the required libraries:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/Sales_Analysis_Project.ipynb
```

Run the notebook to review the Python analysis and visualizations.

## Power BI Dashboard

Open:

```text
powerbi/Sales_Data_Analysis_DashBoard.pbix
```

using **Power BI Desktop**.

The report contains interactive navigation buttons that allow users to move between the different dashboard pages.

---

# 💡 Business Insights

The completed analysis and dashboard provide a consolidated view of:

- Sales performance
- Profitability
- Monthly trends
- Category contribution
- Product contribution
- Customer contribution
- Customer value segments
- Regional performance
- Discount performance
- Subcategory contribution

The dashboard allows business users to move from a high-level KPI view into detailed performance analysis.

---

# ✅ Project Completion

This project is a **completed end-to-end data analytics project**.

The complete workflow has been finished:

- [x] Sales dataset collected
- [x] Python data analysis
- [x] Data cleaning
- [x] Exploratory analysis
- [x] Python visualizations
- [x] Business analysis
- [x] Power BI dashboard
- [x] Interactive dashboard navigation
- [x] KPI analysis
- [x] Category analysis
- [x] Customer analysis
- [x] Customer segmentation
- [x] Discount analysis
- [x] Product analysis
- [x] Regional analysis
- [x] Subcategory analysis
- [x] Dashboard screenshots
- [x] Project documentation

---

## 👤 Project

**Sales Data Analysis — Python & Power BI**

This project demonstrates practical skills in:

**Data Cleaning → Exploratory Data Analysis → Data Visualization → Business Analysis → Power BI Dashboard Development**

