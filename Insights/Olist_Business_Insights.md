\# Olist E-Commerce Analysis — Business Insights Report



\## 1. Executive Summary



This project analyzes the Brazilian Olist e-commerce marketplace to understand sales performance, customer behavior, product performance, payment preferences, seller contribution, delivery operations, and customer satisfaction.



The analysis uses Python for data preparation and exploration and Power BI for interactive business reporting.



\### Key Performance Indicators



| Metric | Result |

|---|---:|

| Total Orders | 96,475 |

| Unique Customers | 96,096 |

| Total Payment Value | R$16,008,872.12 |

| Average Order Value | R$160.99 |

| Average Delivery Time | 12.56 days |

| Late Delivery Rate | 8.11% |

| Average Review Score | 4.09 / 5 |

| Repeat Customer Rate | 3.00% |



\## 2. Sales and Revenue Insights



\- Total payment value reached approximately R$16.01 million.

\- Average order value was approximately R$160.99.

\- November 2017 recorded the highest monthly payment revenue, at approximately R$1.15 million.

\- Revenue generally increased throughout the analyzed period, with strong performance during late 2017 and early 2018.



\*\*Business interpretation:\*\*



The marketplace experienced substantial growth in transaction value. November 2017 was a particularly strong month, making seasonal demand and promotional activity worth investigating.



\## 3. Customer Insights



\- The analysis identified 96,096 unique customers in the customer dataset.

\- 93,355 unique customers appeared in the orders data.

\- 90,554 customers placed only one order.

\- 2,801 customers placed repeat orders.

\- The repeat customer rate was approximately 3.00%.



\*\*Business interpretation:\*\*



Repeat purchasing is relatively low. Customer retention initiatives, loyalty programs, personalized offers, and post-purchase engagement could help encourage additional purchases.



\## 4. Geographic Insights



The top customer states by unique customer count were:



| State | Unique Customers |

|---|---:|

| SP | 40,302 |

| RJ | 12,384 |

| MG | 11,259 |

| RS | 5,277 |

| PR | 4,882 |



\- São Paulo is the largest customer market.

\- São Paulo, Rio de Janeiro, and Minas Gerais together represent approximately 66.5% of unique customers.



\*\*Business interpretation:\*\*



Customer concentration is strongest in Brazil's Southeast region. The business could investigate opportunities to expand customer acquisition and logistics coverage in less represented states.



\## 5. Product Category Insights



Top product categories by item sales revenue:



| Product Category | Items Sold | Item Revenue |

|---|---:|---:|

| Health \& Beauty | 9,670 | R$1,258,681.34 |

| Watches \& Gifts | 5,991 | R$1,205,005.68 |

| Bed, Bath \& Table | 11,115 | R$1,036,988.68 |

| Sports \& Leisure | 8,641 | R$988,048.97 |

| Computers \& Accessories | 7,827 | R$911,954.32 |



\*\*Business interpretation:\*\*



Health \& Beauty generated the highest item revenue among the listed categories. Bed, Bath \& Table sold the highest number of items among these five categories.



These categories may deserve attention when planning merchandising, inventory, and promotional campaigns.



\*Note: Category revenue is calculated using item prices and excludes freight and payment adjustments.\*



\## 6. Payment Method Insights



| Payment Method | Payment Value | Share of Payment Value |

|---|---:|---:|

| Credit Card | R$12,542,084.19 | 78.34% |

| Boleto | R$2,869,361.27 | 17.92% |

| Voucher | R$379,436.87 | 2.37% |

| Debit Card | R$217,989.79 | 1.36% |



\*\*Business interpretation:\*\*



Credit cards dominate the payment mix, accounting for approximately 78.34% of total payment value. The marketplace should continue providing a smooth card payment experience while monitoring alternative payment preferences.



\## 7. Seller Performance Insights



Seller performance was evaluated using:

\- Total orders

\- Total items sold

\- Total item revenue

\- Seller state



Key findings:



\- The highest-revenue seller generated approximately R$229,472.63 in item revenue.

\- Eight of the top ten sellers by item revenue were located in São Paulo.



\*\*Business interpretation:\*\*



Top seller revenue is concentrated among a relatively small group of sellers, with strong representation from São Paulo. Seller development and geographic diversification may offer opportunities for marketplace growth.



\## 8. Delivery Performance Insights



| Metric | Result |

|---|---:|

| Delivered Orders | 96,469 |

| Average Delivery Time | 12.56 days |

| Late Deliveries | 7,825 |

| Late Delivery Rate | 8.11% |

| On-Time Delivery Rate | 91.89% |



\*\*Business interpretation:\*\*



Most delivered orders arrived on time. However, late deliveries remain an important operational issue. Improving delivery estimates, carrier coordination, and shipment tracking could help improve the customer experience.



\## 9. Customer Satisfaction Insights



| Review Metric | Result |

|---|---:|

| Total Reviews | 99,224 |

| Average Review Score | 4.09 / 5 |

| Negative Reviews (1–2 stars) | 14,575 |

| Negative Review Rate | 14.69% |



Review distribution:



| Review Score | Number of Reviews |

|---|---:|

| 1 Star | 11,424 |

| 2 Stars | 3,151 |

| 3 Stars | 8,179 |

| 4 Stars | 19,142 |

| 5 Stars | 57,328 |



\*\*Business interpretation:\*\*



The overall average review score is positive, but approximately 14.69% of reviews are negative. Understanding the reasons behind low ratings can help identify service and delivery improvements.



\## 10. Delivery Delays and Customer Satisfaction



The analysis compared review scores for orders delivered on time and orders delivered late.



| Delivery Status | Reviews | Average Review Score | Negative Review Rate |

|---|---:|---:|---:|

| On Time | 88,653 | 4.29 | 9.23% |

| Late | 7,699 | 2.57 | 54.03% |



\*\*Key finding:\*\*



Orders delivered late had substantially lower average review scores than orders delivered on time.



\*\*Business interpretation:\*\*



Delivery delays are strongly associated with lower customer satisfaction. Improving delivery reliability should be a priority.



\*Important: This analysis identifies an association, not proof that delivery delays alone caused lower review scores.\*



\## 11. Business Recommendations



Based on the analysis, the following actions are recommended:



1\. \*\*Improve customer retention:\*\* Introduce loyalty initiatives and targeted campaigns to encourage repeat purchases.

2\. \*\*Strengthen delivery operations:\*\* Monitor late deliveries and investigate logistics bottlenecks.

3\. \*\*Prioritize high-performing categories:\*\* Evaluate inventory and promotional opportunities in categories generating strong revenue.

4\. \*\*Expand geographic reach:\*\* Investigate opportunities in states with lower customer representation.

5\. \*\*Support top-performing sellers:\*\* Identify practices used by high-revenue sellers and share operational best practices.

6\. \*\*Improve customer satisfaction:\*\* Investigate negative reviews and address recurring service issues.

7\. \*\*Optimize payment experience:\*\* Maintain a reliable credit-card payment process and monitor alternative payment methods.



\## 12. Conclusion



The analysis provides an overview of Olist's sales, customers, products, sellers, payments, delivery performance, and customer satisfaction.



The findings highlight strong payment volume, customer concentration in Southeast Brazil, credit-card dominance, and the importance of delivery reliability.



The most important improvement opportunities identified are customer retention, delivery performance, and customer satisfaction.



This project demonstrates an end-to-end data analytics workflow using Python, Pandas, data visualization, and Power BI to convert e-commerce data into actionable business insights.



\## 13. Project Tools



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook

\- Microsoft Power BI



\## 14. Dataset Source



Brazilian E-Commerce Public Dataset by Olist — Kaggle.





