# Retail Sales Analysis: SQL Case Study📊 
An exploratory SQL analysis of retail orders across regions, product categories and customer segments, answering 8 business questions on sales, profit and where the business should focus.

## 📌Highlights
* **Total performance:** $2,297,200.65 in sales and $286,396.59 in profit, a margin of about **12.5%**.
* **Furniture has a margin problem:** it is the second-largest category by sales ($741,999.74) but earns only **$18,451.10** in profit, a margin of about **2.5%** against 17% or more for Technology and Office Supplies.
* **Technology leads on every measure:** highest sales ($836,154.02), highest profit ($145,455.54) and most of the largest orders.
* **Profit depends on Copiers:** this one sub-category earns $55,617.88, almost **20%** of all profit.
* **South trails West by over $333,000** in sales, and its gap looks like a volume problem, not lower spending per order.

## 🛠Tools
* `Microsoft SQL Server` (querying, aggregation, filtering, ranking) and
* `Excel` (initial data validation).
  
## ❓Business problem
High sales do not guarantee a healthy business. Revenue can look strong while profit is thin, and one weak category or region can hide behind a good total. This project answers three questions for retail management:
* Where do sales and profit actually come from?
* Which categories, regions and customer segments are underperforming?
* Where should the business invest or fix first?

## 🔍Project scope & methodology
| Component | Details |
| :--- | :--- |
| **Business&nbsp;case** | Improve profitability, not just sales, by finding the products, regions, and customers that drive or drain profit. |
| **Stakeholders** | **Sales leadership** (regional targets and growth), **Merchandising / Product** (category pricing, margins, and range), and **Marketing** (customer segments and purchase frequency). |
| **Measurement&nbsp;plan** | Track total sales, total profit, and profit margin, plus sales and profit by region, category, and sub-category, and average sales per order by customer segment. |
| **Data&nbsp;preparation** | Validated in Excel for missing values, duplicates, and inconsistencies. In SQL, converted `Sales` and `Profit` to `DECIMAL(10,2)` and confirmed the schema with `sp_help`. |
| **Data&nbsp;structure** | One row per order record, covering order, customer, product, and financial fields. Profit margin is calculated as total profit divided by total sales. |
| **Analysis&nbsp;&amp;&nbsp;output** | 8 SQL queries using aggregation, grouping, filtering, and ranking, with each result captured as a query-output screenshot. |

**Full Queries:** [sql_queries](https://github.com/Adaeze-Jennifer/Retail-Sales-Analysis-SQL/tree/main/sql_queries)

## 📚Dataset Description
Sample retail dataset of 18 fields covering orders, customers, products, and revenue: `Order_ID`, `Year`, `Order_Date`, `Month`, `Ship_Mode`, `Customer_ID`, `Customer_Name`, `Segment`, `City`, `State`, `Postal_Code`, `Region`, `Product_ID`, `Category`, `Sub_Category`, `Sales`, `Quantity`, `Profit`.

_The data was found clean during validation, so cleaning was minimal (see the scope table above)._

## 📈Key Analytical Findings

## Key Findings
| S/N | Question | Result |
| :---: | :--- | :--- |
| 1 | **Total&nbsp;performance** | **$2,297,200.65** sales, **$286,396.59** profit (**12.5%** margin) |
| 2 | **Top&nbsp;region** | **West** $725,457.75, then East $678,781.30, Central $501,239.77, South $391,721.83 |
| 3 | **Category&nbsp;performance** | **Technology** $145,455.54 profit, Office Supplies $122,489.95, Furniture $18,451.10 |
| 4 | **Customer&nbsp;segments** | Average order: **Home Office** $240.97, Corporate $233.82, Consumer $223.73 |
| 5 | **High-value&nbsp;orders** | Largest order: **$22,638.48** (Technology, Machines, Home Office, South) |
| 6 | **Top&nbsp;sub-categories&nbsp;by&nbsp;profit** | **Copiers, Phones, Accessories, Paper, Binders** (all above $30,000) |
| 7 | **Profit&nbsp;above&nbsp;$10,000** | All three categories pass; **Furniture** is lowest at $18,451.10, about one-eighth of Technology's profit |

<details>
<summary><strong>See the detail and query output screenshots</strong></summary>

<br>

### Category Sales vs Profits
|   **Category**  |  **Sales**  |  **Profit** | **Margin** |
|:---------------:|:-----------:|:-----------:|:----------:|
| Technology      | $836,154.02 | $145,455.54 | 17.4%      |
| Furniture       | $741,999.74 | $18,451.10  | 2.5%       |
| Office Supplies | $719,046.89 | $122,489.95 | 17.0%      |

### Top 5 sub-categories by profit
| **Sub-category** | **Profit** |
|:----------------:|:----------:|
| Copiers          | $55,617.88 |
| Phones           | $44,516.16 |
| Accessories      | $41,936.78 |
| Paper            | $34,053.10 |
| Binders          | $30,221.48 |

### Output Query Screenshots
#### 1. Data Overview
![Data Overview](images/01_data_overview.png)

#### 2. Total Sales Performance
![Total Sales Performance](images/02_total_sales_performance.png)

#### 3. Regional Analysis
![Regional Analysis](images/03_regional_sales_performance.png)

#### 4. Product Category Performance
![Top-Performing Product Categories](images/04_product_category_performance.png)

#### 5. Customer Segment Analysis
![Customer Segment Analysis](images/05_customer_segment_analysis.png)

#### 6. High-Value Orders
![High-Value Orders](images/06_high_value_orders.png)

#### 7. Top Performing Sub-Categories
![Top-Performing Sub-Category](images/07_top_performing_sub-category.png)

#### 8. Profitability Check
![Profitability Check](images/08_profitability_check.png)

</details>

## 📊Insights & Business Implications

**Furniture sells, but does not earn:** High revenue paired with a thin margin points to a cost, pricing, or discounting problem that sales volume alone hides.

**Technology carries the business, creating concentration risk:** Copiers alone generate roughly a fifth of total profit, meaning any dip in that single sub-category would quickly hit the bottom line.

**South's underperformance is a volume issue, not order size:** Average order values are consistent across segments and the largest single order came from the South, pointing to a small, high-spending customer base that is likely underserved.

**Segment spending per order is flat:** Because customers spend roughly the same amount per order across segments, revenue growth will come from driving higher purchase frequency rather than larger basket sizes.

## 💡Recommendations
1. **Review Furniture costs and pricing:** check supplier costs, discount levels and returns, and consider dropping consistently weak sub-categories.
2. **Build depth in Technology:** invest in Phones and Accessories alongside Copiers to reduce reliance on one sub-category.
3. **Grow South:** focus on customer acquisition and high-value accounts.
4. **Raise purchase frequency:** loyalty programs and targeted promotions across all segments.
5.**Shift marketing and inventory spend** toward Technology and Office Supplies, the high-margin categories.

## ⚠️Limitations
> [!NOTE]
> The dataset has no discount or cost fields, so the cause of Furniture's low margin cannot be confirmed.
>  
> Order frequency and customer counts were not queried, so the South volume explanation is a reasonable reading, not a proven one.

## 📂Repository Structure

```text
├── images/         # 8 query output screenshots (01–08)
├── sql_queries/    # 8 SQL analysis scripts (01–08)
└── README.md       # Project documentation and findings
```

## 📒Project Files 

| File / Folder | Description |
| :--- | :--- |
| **[01_data_audit.sql]((https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/01_data_audit.sql)** | Multi-year data quality audit checking row counts and missing values across 2017–2020. |
| **[02_table_cleaning.sql](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/02_table_cleaning.sql)** | Filters out null `VendorID`, `trip_type`, and invalid records to build cleaned annual tables. |
| **[03_business_logic.sql](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/03_business_logic.sql)** | Runs 10 analytical queries covering pricing, operations, geospatial routing, and macro trends. |
| **[images/][(https://github.com)](https://github.com/Adaeze-Jennifer/retail-sales-performance-analysis/tree/main/images)** | Folder containing all 10 `.png` query output screenshots verifying the SQL results. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |

[_↑ Back to Top_](#top)
