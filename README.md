## Flipkart Sales data Analysis
This project analyzes Flipkart-style customer shopping behavior using Python, SQL, and a Power BI dashboard built on top of a transactional dataset of 3,900 purchases with 18 columns.

### Project Overview
The goal is to understand how different customer segments behave in terms of spending, product preferences, subscription adoption, and shipping choices, and to present the outputs in an interactive dashboard titled “Flipkart Customer Behavior Dashboard.”

### Key business questions answered include:
​

Do subscribed customers spend more than non‑subscribers?

Which product categories and items drive the highest revenue?

How does revenue and sales volume vary by age group?

How do different shipping types and discounts impact purchasing?

### Dataset
Source file: Flipkart-Data.csv (originally customershoppingbehavior.csv).

#### Main fields:

customer_id: Unique customer identifier

age: Customer age (18–70)

gender: Customer gender

item_purchased: Specific product purchased

category: Product category (Clothing, Footwear, Accessories, Outerwear, etc.)

purchase_amount_usd / purchaseamount: Order value in USD

location: Customer state (US)

size, color, season: Product attributes

review_rating: Rating from 2.5 to 5.0 (with a few missing values)

subscription_status: Whether the customer is part of a subscription program (Yes/No)

shipping_type: Shipping mode (Free Shipping, Standard, Express, 2‑Day Shipping, Next Day Air, Store Pickup)

discount_applied, promo_code_used: Promotion indicators (later promo_code_used dropped as redundant)

previous_purchases: Count of past orders

payment_method: e.g., Credit Card, Debit Card, PayPal, Cash, Venmo, Bank Transfer

frequency_of_purchases: Purchase frequency bucket (Weekly, Monthly, Annually, etc.)

### Data Cleaning & Feature Engineering
All preprocessing was performed in Flipkart.ipynb using pandas.
​

#### Steps:
​

Checked data types and missing values using df.info(), df.describe(), and df.isnull().sum().

Imputed missing review_rating values with the median rating within each category.
​

Standardized column names to lowercase and removed spaces, then renamed purchaseamountusd to purchaseamount for consistency.
​

Created a derived age_group column using pd.qcut(age, 4) with labels: Young Adult, Adult, Middle‑Aged, Senior.
​

Encoded frequency_of_purchases to a numeric purchasefrequencydays mapping values like Weekly → 7, Fortnightly → 14, Monthly → 30, Quarterly → 90, Annually → 365.
​

Removed promo_code_used because all rows had promotions applied and the column duplicated discount_applied.
​

The final dataframe is written to a MySQL table named customer using SQLAlchemy.
​

### SQL Analytics
Analytical queries are stored in Flipkart.sql and run against the customer table.
​

#### Key analyses:
​

##### Revenue by gender

sql
select gender, sum(purchase_amount) as revenue
from customer
group by gender;
##### High‑value discount users
Customers who used a discount and spent at least the average purchase amount.

##### Top 5 products by average review rating
Aggregated on item_purchased and sorted by avg(review_rating).

##### Standard vs Express shipping
Compare average purchase_amount between Standard and Express shipping.

##### Subscribers vs non‑subscribers
For each subscription_status, compute total customers, average spend, and total revenue.

##### Products with highest discount rate
Percentage of orders per product with discount_applied = 'Yes'.

##### Customer segmentation
New (1 previous purchase), Returning (2–10), Loyal (>10) based on previous_purchases, using a CTE.

##### Top 3 products in each category
Rank items per category by total orders using row_number().

##### Repeat buyers and subscription
Count of customers with previous_purchases > 5 by subscription_status.

##### Revenue by age group
Sum of purchase_amount for each age_group.

### Dashboard
The Flipkart Customer Behavior Dashboard is built in Power BI (or a similar BI tool) on top of the cleaned dataset and SQL outputs.

#### Main visuals:
​

##### KPI cards:

Total customers (~4K)

Average purchase amount (~59.76)

Average review rating (~3.75)

##### Donut chart:

Percentage of customers by subscription_status (Yes vs No).

##### Bar charts:

Revenue by category (Clothing, Accessories, Footwear, Outerwear).

Sales by category based on transaction counts.

Sales by age group using age_group.

Revenue by age group showing contribution of each segment.

##### Slicers/filters:

Subscription Status (Yes/No)

Gender (Female/Male)

Category (Accessories, Clothing, Footwear, Outerwear)

Shipping Type (2‑Day Shipping, Express, Free Shipping, Next Day Air, Standard, Store Pickup)
​

These filters allow users to interactively explore how revenue and sales patterns change across segments.

### Tech Stack
Languages: Python (pandas), SQL.

Database: MySQL (via sqlalchemy and pymysql).
​

Visualization: Power BI dashboard image Flipkart-Sales-Data-Dashboard.jpg.
​

### How to Run
Place Flipkart-Data.csv in your working directory.

Open Flipkart.ipynb and run all cells to:

Load and clean data

Engineer features

Load data into the MySQL customer table.
​

Execute queries in Flipkart.sql against the same database to reproduce the analysis.
​

Connect Power BI (or another BI tool) to the MySQL customer table and recreate the visuals described above, using the provided dashboard image as a layout reference.
