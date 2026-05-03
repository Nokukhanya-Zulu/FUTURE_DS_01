# Business Sales Performance Analytics
## Future Interns — Task 1 | Data Analysis Internship

## Project Overview
Analysis of an online retail dataset containing over 541,000 transaction records
to identify revenue trends, top-selling products, regional performance, and customer segments.
The findings are presented in a 4-page interactive Power BI dashboard.

## Tools Used
- Python (Jupyter Notebook)
- Pandas
- Matplotlib
- Seaborn
- Power BI Desktop

## Dataset
- Raw dataset: 541,909 records, 8 columns
- Cleaned dataset: 530,050 records, 17 columns
- Total Revenue: £10,536,786

## What I Did
1. Loaded and inspected the raw data
2. Cleaned the data — removed cancellations, negative quantities, missing values, and outliers
3. Engineered new features — Revenue, MonthName, Weekday, Quarter, Customer Segment
4. Performed exploratory data analysis in Python
5. Built a 4-page Power BI dashboard

## Dashboard Pages
- Page 1 — Revenue Overview
- Page 2 — Product Analysis
- Page 3 — Regional Analysis
- Page 4 — Customer Analysis

## Key Insights
- Total revenue: £10.54 million
- Q4 generates the highest revenue driven by holiday demand
- United Kingdom accounts for 84.76% of total revenue
- Top customer segment contributes 66.45% of all revenue
- Thursday is the highest revenue day of the week
- PAPER CRAFT LITTLE BIRDIE is the top product by revenue and units sold

## Files in This Repository
- sales_analysis.ipynb — Python cleaning and EDA notebook
 - cleaned_sales_data.csv — Too large for GitHub (530K rows). 
  Run sales_analysis.ipynb with the raw data.csv to regenerate it.
- Business_Sales_Dashboard.pbix — Power BI dashboard file
- screenshots/ — Dashboard page screenshots
