# Olist E-Commerce Data Analysis

## Project Overview

This project analyzes the Brazilian e-commerce marketplace Olist dataset to identify business insights related to sales performance, customer behavior, product categories, payment methods, seller performance, customer satisfaction, and delivery operations.

The objective is to transform raw e-commerce data into meaningful business insights using Python and Power BI.

## Tools & Technologies

- **Python:** Data cleaning, manipulation, and Data analysis
- **Pandas & NumPy:** Data processing and calculations
- **Matplotlib & Seaborn:** Data visualization
- **Power BI:** Interactive dashboards and business reporting
- **Jupyter Notebook:** Analysis and documentation

## Project Structure

```text
Olist_Ecommerce_Analysis/
│
├── Data/
│   ├── raw/
│   ├── processed/
│   └── powerbi/
│
├── notebooks/
│   └── Olist_Ecommerce_Analysis.ipynb
│
├── outputs/
│   └── Analysis charts
│
├── Olist_Ecommerce_Analysis.pbix
│
└── README.md
```

## Key Business Insights

### 1. Sales Performance
- Total orders: 96,475
- Total payment value: R$16,008,872.12
- Average order value: R$160.99

### 2. Customer Analysis
- Unique customers: 96,096
- São Paulo (SP) has the largest customer base, with 40,302 unique customers.
- Repeat customer rate: 3.00%

### 3. Product Performance
Top revenue-generating categories include:
- Health & Beauty
- Watches & Gifts
- Bed, Bath & Table
- Sports & Leisure
- Computers & Accessories

### 4. Payment Analysis
- Credit cards account for approximately 78.34% of total payment value.
- Boleto accounts for approximately 17.92%.

### 5. Delivery Performance
- Average delivery time: 12.56 days
- Late delivery rate: 8.11%
- On-time delivery rate: 91.89%

### 6. Customer Satisfaction
- Average review score: 4.09 out of 5
- Negative review rate (1–2 stars): 14.69%
- Average review score for on-time deliveries: 4.29
- Average review score for late deliveries: 2.57

Late deliveries are strongly associated with lower customer review scores.

### 7. Seller Performance
Seller performance was evaluated using:
- Total orders
- Total items sold
- Total revenue
- Seller location

## Power BI Dashboard

The interactive dashboard contains three pages:

1. **Executive Overview** – Key business KPIs and monthly trends.
2. **Product & Geographic Analysis** – Product category performance, customer distribution, and top sellers.
3. **Customer & Delivery Intelligence** – Review distribution, delivery performance, and customer satisfaction.

### Dashboard Screenshots

#### 1. Executive Overview

![Executive Overview](powerBI%20REPORTS_SS/executive_overview_POWER_BI.png)

#### 2. Product & Geographic Analysis

![Product & Geographic Analysis](powerBI%20REPORTS_SS/Product%26GeographicAnalysis_POWERBI.png)

#### 3. Customer & Delivery Intelligence

![Customer & Delivery Intelligence](powerBI%20REPORTS_SS/Customer%26Delivery%20Intelligence_POWERBI.png)

**Download the interactive Power BI report:** [Olist_Ecommerce_Analysis.pbix](Olist_Ecommerce_Analysis.pbix)

## Project Deliverables

- Python analysis notebook
- Cleaned and analysis-ready datasets
- Power BI data exports
- Power BI dashboard
- Data visualization outputs

## Conclusion

This project demonstrates an end-to-end e-commerce data analysis workflow, from data preparation and exploratory analysis to business insight generation and interactive dashboard development.

It highlights how data analytics can help businesses understand sales trends, customer behavior, product performance, seller contribution, and delivery efficiency.

## Dataset

Source: Brazilian E-Commerce Public Dataset by Olist (Kaggle).

