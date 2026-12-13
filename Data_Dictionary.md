\# Olist E-Commerce Analysis – Data Dictionary



\## Project Overview

This document describes the main datasets used in the Olist E-Commerce Analysis project.



\## 1. Orders

\*\*File:\*\* `olist\_orders\_datetime.csv`



| Column | Description |

|---|---|

| order\_id | Unique order identifier |

| customer\_id | Customer identifier associated with the order |

| order\_status | Current order status |

| order\_purchase\_timestamp | Date and time the order was placed |

| order\_approved\_at | Order approval timestamp |

| order\_delivered\_carrier\_date | Date handed to the carrier |

| order\_delivered\_customer\_date | Date delivered to customer |

| order\_estimated\_delivery\_date | Estimated delivery date |



\## 2. Customers

\*\*File:\*\* `olist\_customers\_dataset\_cleaned.xlsx.csv`



| Column | Description |

|---|---|

| customer\_id | Order-level customer identifier |

| customer\_unique\_id | Customer identifier across orders |

| customer\_zip\_code\_prefix | Customer ZIP code prefix |

| customer\_city | Customer city |

| customer\_state | Customer state |



\## 3. Order Items

\*\*File:\*\* `olist\_order\_items\_dataset\_cleaned.xlsx.csv`



| Column | Description |

|---|---|

| order\_id | Order identifier |

| order\_item\_id | Item sequence within an order |

| product\_id | Product identifier |

| seller\_id | Seller identifier |

| shipping\_limit\_date | Shipping deadline |

| price | Item price |

| freight\_value | Freight charge |



\## 4. Payments

\*\*File:\*\* `olist\_order\_payments\_cleaned\_dataset.csv`



| Column | Description |

|---|---|

| order\_id | Order identifier |

| payment\_sequential | Payment sequence |

| payment\_type | Payment method |

| payment\_installments | Number of installments |

| payment\_value | Payment amount |



\## 5. Products

\*\*File:\*\* `olist\_products\_analysis\_ready.csv`



Contains product identifiers, English category names, and available product attributes such as dimensions and weight.



\## 6. Reviews

\*\*File:\*\* `olist\_reviews\_analysis\_ready.csv`



Contains review identifiers, order identifiers, review scores, titles, messages, and review timestamps.



\## 7. Sellers

\*\*File:\*\* `olist\_sellers\_cleaned\_dataset.csv`



Contains seller identifiers, ZIP code prefixes, cities, and states.



\## 8. Category Translation

\*\*File:\*\* `product\_category\_name\_translation\_cleaned.xlsx.csv`



Maps original Portuguese product category names to English category names.



\## 9. Power BI Model

The Power BI model uses four fact tables:

\- FactOrders

\- FactOrderItems

\- FactPayments

\- FactReviews



And four dimension tables:

\- DimCustomers

\- DimProducts

\- DimSellers

\- DimDate



\## Important Analytical Notes

\- Orders, items, payments, and reviews have different data grains.

\- Do not directly sum payment values after joining payment rows to item rows; this can inflate revenue.

\- Use distinct order counts when counting orders.

\- Product category revenue is calculated from item prices and excludes freight.

\- Average Order Value uses payment value divided by distinct orders with payment records.



