# Retail Sales Analysis

## Project Overview

This project focuses on analyzing a retail sales dataset to identify business performance patterns, understand product category performance, and explore the relationship between sales, discounts, and profitability.

The analysis was performed using Python and its data analysis and visualization libraries.

## Objectives

- Understand and clean retail sales data.
- Analyze overall sales and profit performance.
- Compare product categories and sub-categories.
- Identify high-performing regions and customer segments.
- Analyze state-wise sales performance.
- Examine the relationship between discounts and profit.
- Generate visualizations and business insights.

## Dataset

**Dataset:** Sample Superstore Dataset

**Source:** [GitHub - Sample Superstore Dataset](https://github.com/StephDacu/Superstore-Dataset)

- Original records: 9,994
- Original columns: 13
- Duplicate records identified: 17
- Missing values: None

The dataset contains information about shipping modes, customer segments, locations, product categories, sales, quantity, discounts, and profit.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning and Preprocessing

The following operations were performed:

- Checked missing values and duplicate records.
- Removed duplicate records.
- Converted numerical columns into appropriate data types.
- Removed records with missing essential values.
- Filtered invalid sales, quantity, and discount values.
- Created additional features:
  - Profit Margin
  - Sales per Unit

## Exploratory Data Analysis

The project includes:

- Category-wise sales and profit analysis.
- Sub-category performance analysis.
- Region-wise sales and profit analysis.
- Customer segment analysis.
- State-wise sales analysis.
- Shipping mode analysis.
- Discount versus profit analysis.
- Sales distribution analysis.
- Correlation analysis.

## Business KPIs

The following business metrics were calculated:

- Total Sales
- Total Profit
- Total Transaction Records
- Total Quantity Sold
- Average Discount
- Overall Profit Margin
- Average Sales per Transaction Record

## Visualizations

The project includes nine visualizations:

1. Category-wise Sales
2. Category-wise Profit
3. Region-wise Sales
4. Customer Segment Sales
5. Sub-category Sales
6. Top 10 States by Sales
7. Discount versus Profit
8. Sales Distribution
9. Correlation Heatmap

## Project Structure

```text
Retail-Sales-Analysis/
│
├── Retail_Sales_Analysis.ipynb
├── README.md
├── cleaned_retail_sales.csv
├── business_summary.csv
├── category_sales.csv
├── regional_sales.csv
├── subcategory_sales.csv
├── state_sales.csv
│
└── visualizations/
    ├── category_sales.png
    ├── category_profit.png
    ├── regional_sales.png
    ├── segment_sales.png
    ├── subcategory_sales.png
    ├── top_states_sales.png
    ├── discount_vs_profit.png
    ├── sales_distribution.png
    └── correlation_heatmap.png
```

## Dataset Limitations

The available dataset contains 13 columns and does not include order IDs, order dates, shipping dates, or individual product names.

Therefore, unique order counts, monthly sales trends, and individual product-level analysis were not performed. Transaction records are used for record-level calculations instead of unique orders.

## Conclusion

This project demonstrates how Python can be used to clean, analyze, and visualize real-world retail data. The analysis helps identify sales and profitability patterns across product categories, customer segments, and geographical regions.