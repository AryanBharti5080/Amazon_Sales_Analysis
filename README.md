# Amazon Sales Analysis Project

An end-to-end sales analytics project using Amazon order data for 2024. The project cleans the dataset, explores sales and profit performance, creates visual summaries, and provides an Excel dashboard for business reporting.

![Dashboard Preview](images/Dashboared.png)

## Project Objective

Analyze Amazon sales data to understand business performance across products, categories, states, payment modes, delivery status, and monthly trends. The goal is to identify top-performing areas, highlight improvement opportunities, and present the findings through Python analysis and an Excel dashboard.

## Dataset

The cleaned dataset contains 2,000 orders from January 1, 2024 to December 30, 2024.

Key columns include:

- `Order ID`
- `Order Date`
- `Customer ID`
- `Customer Name`
- `State`
- `City`
- `Category`
- `Sub-Category`
- `Product Name`
- `Quantity`
- `Unit Price`
- `Discount (%)`
- `Sales`
- `Cost Price`
- `Profit`
- `Payment Mode`
- `Delivery Status`
- `Shipping Cost`
- `Customer Rating`

Dataset files:

- `dataset/Amazon_Sales.xlsx` - original dataset
- `dataset/Amazon_Sales_Cleaned.xlsx` - cleaned dataset used for analysis

## Project Structure

```text
Amazon_Sales_Analysis_Project/
|-- dashboard/
|   |-- Amazon_Sales_Dashboard.xlsx
|   `-- Screenshot 2026-07-01 160730.png
|-- dataset/
|   |-- Amazon_Sales.xlsx
|   `-- Amazon_Sales_Cleaned.xlsx
|-- images/
|   |-- Dashboared.png
|   |-- monthly_sales_trend.png
|   |-- profit_by_category.png
|   |-- sales_by_category.png
|   |-- sales_by_state.png
|   `-- top10_products.png
|-- Notebook/
|   `-- Sales_analysis.ipynb
|-- Python_files/
|   `-- analysis.py
`-- README.md
```

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Microsoft Excel

## Analysis Workflow

1. Loaded the Amazon sales dataset into a Pandas DataFrame.
2. Reviewed columns, data types, missing values, duplicate records, and statistical summaries.
3. Cleaned the dataset and prepared `Amazon_Sales_Cleaned.xlsx`.
4. Calculated KPIs such as total sales, total profit, number of orders, average sales, and average profit.
5. Created visualizations for category performance, state-level sales, monthly trends, and top products.
6. Built an Excel dashboard for interactive reporting.

## Key Metrics

- Total orders: 2,000
- Unique customers: 300
- Total sales: 49,088,785
- Total profit: 5,174,770
- Average customer rating: 2.98

## Key Insights

- Electronics is the highest sales category with 34,954,830 in sales.
- Maharashtra, Karnataka, West Bengal, Tamil Nadu, and Uttar Pradesh are the top sales states.
- HP 15 Laptop is the top-selling product by revenue.
- Net Banking generated the highest sales among payment modes.
- Delivered orders account for the majority of delivery outcomes, while returned and cancelled orders are also significant enough to monitor.

## Visualizations

The project includes the following chart outputs:

- `images/monthly_sales_trend.png`
- `images/top10_products.png`
- `images/sales_by_category.png`
- `images/profit_by_category.png`
- `images/sales_by_state.png`

## Dashboard

The Excel dashboard is available at:

```text
dashboard/Amazon_Sales_Dashboard.xlsx
```

Dashboard preview:

![Amazon Sales Dashboard](dashboard/Screenshot%202026-07-01%20160730.png)

## How to Run

1. Install the required Python libraries:

```bash
pip install pandas matplotlib openpyxl jupyter
```

2. Open the notebook:

```bash
jupyter notebook Notebook/Sales_analysis.ipynb
```

3. Run the notebook cells to reproduce the data cleaning, KPI analysis, and charts.

4. Open `dashboard/Amazon_Sales_Dashboard.xlsx` in Excel to view the dashboard.

## Business Recommendations

- Prioritize Electronics inventory and promotions because it contributes the largest share of sales.
- Review return and cancellation reasons to reduce lost revenue and improve delivery experience.
- Focus state-level campaigns on top-performing regions while investigating growth opportunities in lower-performing states.
- Use customer ratings alongside delivery status to identify service issues affecting satisfaction.
- Continue monitoring monthly sales trends to plan promotions, stock levels, and marketing activity.
