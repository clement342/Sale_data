# 📊 Sales Data Analysis Project

## Overview

This project analyzes sales data using Python, Pandas, and Matplotlib to uncover business insights and visualize sales performance.

The goal is to understand revenue trends, identify top-performing products, compare product categories, and analyze monthly sales performance.

---

## Objectives

- Calculate total revenue
- Identify top-performing products
- Compare revenue across categories
- Analyze monthly revenue trends
- Create visualizations for business decision-making
- Extract meaningful business insights from the data

---

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Dataset Features

| Column   | Description      |
| -------- | ---------------- |
| Date     | Date of sale     |
| Product  | Product sold     |
| Category | Product category |
| Quantity | Units sold       |
| Price    | Price per unit   |
| Revenue  | Quantity × Price |

---

## Data Analysis Process

### 1. Data Loading

- Loaded CSV data using Pandas

### 2. Data Exploration

- Used:
  - `head()`
  - `info()`
  - `describe()`

### 3. Feature Engineering

Created a new column:

```python
Revenue = Quantity * Price
```

### 4. Revenue Analysis

- Total Revenue
- Revenue by Product
- Revenue by Category
- Monthly Revenue Analysis

### 5. Data Visualization

Created charts to visualize:

- Revenue by Product
- Revenue by Category
- Monthly Revenue Trend

---

## Key Findings

### Total Revenue

The business generated a total revenue of:

**23,700**

### Top Performing Product

The **Laptop** generated the highest revenue among all products.

### Best Performing Category

The **Electronics** category generated more revenue than Furniture.

### Monthly Performance

- **April** generated the highest revenue.
- **February** generated the lowest revenue.

### Business Observation

The strong performance in April was primarily driven by Laptop sales, which contributed significantly to overall revenue.

---

## Visualizations

### Revenue by Product

![Revenue by Product](revenue_by_product.png)

### Revenue by Category

![Revenue by Category](revenue_by_category.png)

### Monthly Revenue

![Monthly Revenue](monthly_revenue.png)

---

## Skills Demonstrated

- Data Cleaning
- Data Exploration
- Feature Engineering
- Data Aggregation
- Business Analysis
- Data Visualization
- Insight Generation

---

## Future Improvements

- Analyze customer purchasing behavior
- Build an interactive dashboard using Power BI
- Forecast future sales using Machine Learning
- Connect to SQL databases

---

## Author

**Clement**

Aspiring AI Engineer | Data Science Learner | Building Projects and Learning in Public 🚀
