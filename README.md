# E-Commerce-Sales-and-Customer-Behaviour-Analysis
Power BI dashboard analysing e-commerce sales and customer behaviour (2021–2025): revenue growth, product performance, retention, marketing, delivery and returns, with recommendations.
# E-Commerce Sales & Customer Behavior Analysis (2021–2025)

An interactive Power BI dashboard analysing sales growth, product performance, customer behaviour, marketing campaigns, delivery and customer satisfaction.

![Dashboard](https://github.com/anamshujaat26/e-Commerce-Sales-and-Customer-Behaviour-Analysis/blob/6d253fc931fd4ffd2e8fb1cff0a3c71459d8509c/eCommerce%20Sales%20Dashboard-1.png)
![Dashboard](https://github.com/anamshujaat26/e-Commerce-Sales-and-Customer-Behaviour-Analysis/blob/ff8963b09cb2d726d597a9a7b8bb2b907bb2d42d/eCommerce%20Sales%20Dashboard-2.png)

## Business problem
The company wants to monitor profit and growth from 2021 to 2025, compare repeat and non-repeat customers, assess marketing campaigns, and track delivery, returns and satisfaction.

## Tools
Excel · Power Query · DAX · Power BI

## Dataset
| Table | Contents |
|---|---|
| `customer_master` | Demographics, segment, region, acquisition cost |
| `ecommerce_sales_customer_analytics_150k` | Orders, payments, delivery, returns, reviews, marketing, sales and profit |
| `order_items` | Quantity, price, discount, cost and profit |
| `product_catalog` | Category, subcategory, brand, price, cost, rating |

## Data preparation
- Checked for duplicate records
- Filled missing return status values with "N/A"
- Corrected column data types
- Created age group columns
- Built table relationships and a DAX calendar table

## Key measures
Total Revenue, Total Profit, Average Discount %, Cancelled Orders, Return Rate %, On-Time Delivery %, CLV to CAC Ratio

## Key findings
- Year-over-year revenue growth: **24.7%**; monthly growth: **2.64%**
- Revenue was highest in December 2021 and lowest in February 2021
- Marketplace had the highest average order value (**1,290**)
- The Consumer segment generated the most revenue (**97.2M**)
- Organic Search was the top marketing channel by revenue (**36M**)
- Warehouse WH-014 processed the most orders (**7,447**)
- Delayed deliveries were associated with negative reviews (2.01 vs 0.01 average delay days for positive reviews)
- Business customers had the highest return rate (**7.06%**)

## Recommendations
- Run targeted campaigns in low-revenue months
- Retain customers through loyalty programmes and personalised offers
- Invest in SEO and content marketing
- Improve logistics in the Central and East regions
- Investigate return reasons, especially among Business customers

## Repository structure
```
├── data/
├── powerbi/
├── presentation/
├── images/dashboard.png
└── README.md
```

## Author
**Anam Shujaat**, Data Analyst 
