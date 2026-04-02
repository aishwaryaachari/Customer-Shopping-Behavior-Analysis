# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data to identify patterns in purchasing, customer segmentation, and product performance. The objective is to generate actionable insights that support data-driven business decisions.

## Dataset

* Records: 3,900 transactions
* Columns: 18
* Includes:

  * Customer demographics (Age, Gender, Location, Subscription Status)
  * Purchase details (Item, Category, Amount, Season)
  * Behavioral data (Discount usage, Purchase frequency, Ratings, Shipping Type)

## Data Preparation

* Handled missing values in the Review Rating column using median imputation
* Standardized column names to snake_case
* Removed redundant fields
* Created derived features such as age groups and purchase frequency metrics

## Database Integration

* Loaded cleaned dataset into PostgreSQL
* Performed structured querying for analysis

## Analysis

* Revenue comparison by gender
* Customer segmentation (New, Returning, Loyal)
* Top-performing products based on ratings
* Impact of discounts on purchasing behavior
* Subscriber vs non-subscriber analysis
* Revenue contribution by age group

## Visualization

* Built an interactive dashboard in Power BI to present:

  * Revenue trends
  * Customer segments
  * Product performance
  * Purchase behavior insights

## Key Insights

* Subscribers demonstrate higher average spending
* Discounts increase purchase activity but impact margins
* Specific age groups contribute significantly to overall revenue
* High-rated products align with stronger sales performance

## Tech Stack

* Python (Pandas, NumPy)
* SQL (PostgreSQL)
* Power BI
* Jupyter Notebook

## Conclusion

This project demonstrates an end-to-end data analysis workflow, including data cleaning, transformation, SQL-based analysis, and dashboard development. It highlights the ability to derive meaningful insights and translate them into business recommendations.

## Author

Aishwarya Achari
Data Analyst | SQL | Python | Power BI
