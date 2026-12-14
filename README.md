# Brazilian E-Commerce Data Analysis | Olist

## Project Overview

This project explores the Brazilian E-Commerce Public Dataset by Olist to understand sales performance, customer behaviour, seller performance, payment preferences, and delivery trends.

Using Python and Pandas, I performed data cleaning, preprocessing, data manipulation, and exploratory data analysis (EDA) to extract meaningful business insights from real-world e-commerce data.

This project was undertaken as part of my journey into Data Science and Machine Learning, with a focus on developing practical data analysis skills.

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains approximately 100,000 orders and multiple interconnected CSV files, including:

- Customers
- Geolocation
- Orders
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Product Category Translation

## Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Project Workflow

### 1. Data Loading
- Imported multiple CSV datasets using Pandas.
- Parsed date and timestamp columns.
- Loaded datasets into individual DataFrames.

### 2. Data Cleaning and Preprocessing
- Removed duplicate geolocation records.
- Handled missing product category values.
- Imputed missing numerical product attributes using median values.
- Handled missing review titles and messages.

### 3. Data Manipulation
- Merged multiple datasets using common identifiers.
- Used grouping and aggregation to analyse business metrics.
- Applied filtering, sorting, and statistical operations.

### 4. Exploratory Data Analysis

Investigated the following business questions:

1. Which product categories generate the highest revenue?
2. What percentage of orders are cancelled?
3. Which Brazilian states generate the most orders?
4. What is the average order value?
5. Who are the top 10 sellers?
6. Which payment methods are most popular?
7. How long does delivery usually take?
8. What is the relationship between review scores and delivery delays?
9. Which month has the highest sales?

## Key Pandas Concepts Practised

- DataFrame creation and inspection
- Handling missing values
- Removing duplicate records
- Date and time operations
- DataFrame merging
- Grouping and aggregation
- Sorting and filtering
- Statistical operations
- Correlation analysis


## Learning Outcomes

Through this project, I gained practical experience in:

- Working with multiple real-world datasets.
- Cleaning and preprocessing raw data.
- Combining related datasets.
- Analysing business metrics using Pandas.
- Converting raw data into meaningful insights.
- Applying data analysis concepts to real-world problems.

## Future Improvements

- Add more detailed visualisations using Matplotlib and Seaborn.
- Develop an interactive analytics dashboard.
- Perform deeper customer segmentation.
- Explore predictive modelling using Machine Learning.

## Acknowledgements

Thanks to Olist for providing the public e-commerce dataset for learning and analysis.

---

**Author:** Nidhish T

**GitHub:** https://github.com/nidhisht2008
