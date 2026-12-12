# 📊 Retail Sales Analysis: SQL Case Study (EDA)

## 🔍Overview
An exploratory SQL analysis of retail orders across regions, product categories and customer segments, answering 8 business questions on sales, profit and where the business should focus.

## 📌Highlights
* **Total performance:** $2,297,200.65 in sales and $286,396.59 in profit, a margin of about **12.5%**.
* **Furniture has a margin problem:** it is the second-largest category by sales ($741,999.74) but earns only **$18,451.10** in profit, a margin of about **2.5%** against 17% or more for Technology and Office Supplies.
* **Technology leads on every measure:** highest sales ($836,154.02), highest profit ($145,455.54) and most of the largest orders.
* **Profit depends on Copiers:** this one sub-category earns $55,617.88, almost **20%** of all profit.
* **South trails West by over $333,000** in sales, and its gap looks like a volume problem, not lower spending per order.

## 🛠Tools
Microsoft SQL Server (querying, aggregation, filtering, ranking) and Excel (initial data validation).
  
## ❓Business problem
High sales do not guarantee a healthy business. Revenue can look strong while profit is thin, and one weak category or region can hide behind a good total. This project answers three questions for retail management:
* Where do sales and profit actually come from?
* Which categories, regions and customer segments are underperforming?
* Where should the business invest or fix first?

## Project scope & methodology
| Component | Details |
| :--- | :--- |
| **Business&nbsp;case** | Improve profitability, not just sales, by finding the products, regions, and customers that drive or drain profit. |
| **Stakeholders** | **Sales leadership** (regional targets and growth), **Merchandising / Product** (category pricing, margins, and range), and **Marketing** (customer segments and purchase frequency). |
| **Measurement&nbsp;plan** | Track total sales, total profit, and profit margin, plus sales and profit by region, category, and sub-category, and average sales per order by customer segment. |
| **Data&nbsp;preparation** | Validated in Excel for missing values, duplicates, and inconsistencies. In SQL, converted `Sales` and `Profit` to `DECIMAL(10,2)` and confirmed the schema with `sp_help`. |
| **Data&nbsp;structure** | One row per order record, covering order, customer, product, and financial fields. Profit margin is calculated as total profit divided by total sales. |
| **Analysis&nbsp;&amp;&nbsp;output** | 8 SQL queries using aggregation, grouping, filtering, and ranking, with each result captured as a query-output screenshot. |

**Queries:** sql_queries/

## 📚Dataset Description
Sample retail dataset of 18 fields covering ```orders```, ```customers```, ```products and revenue: ```Order_ID```, ```Year```, ```Order_Date```, ```Month```, ```Ship_Mode```, ```Customer_ID```, ```Customer_Name```, ```Segment```, ```City```, ```State```, ```Postal_Code```, ```Region```, ```Product_ID```, ```Category```, ```Sub_Category```, ```Sales```, ```Quantity```, ```Profit```.

_The data was found clean during validation, so cleaning was minimal (see the scope table above)._

## 📈Key Analytical Findings

## Key Findings
| # | Question | Result |
| :---: | :--- | :--- |
| 1 | **Total&nbsp;performance** | **$2,297,200.65** sales, **$286,396.59** profit (**12.5%** margin) |
| 2 | **Top&nbsp;region** | **West** $725,457.75, then East $678,781.30, Central $501,239.77, South $391,721.83 |
| 3 | **Category&nbsp;performance** | **Technology** $145,455.54 profit, Office Supplies $122,489.95, Furniture $18,451.10 |
| 4 | **Customer&nbsp;segments** | Average order: **Home Office** $240.97, Corporate $233.82, Consumer $223.73 |
| 5 | **High-value&nbsp;orders** | Largest order: **$22,638.48** (Technology, Machines, Home Office, South) |
| 6 | **Top&nbsp;sub-categories&nbsp;by&nbsp;profit** | **Copiers, Phones, Accessories, Paper, Binders** (all above $30,000) |
| 7 | **Profit&nbsp;above&nbsp;$10,000** | All three categories pass; **Furniture** is lowest at $18,451.10, about one-eighth of Technology's profit |



### 1. Data Overview
The first 10 records of the dataset were retrieved to understand its structure, column composition, and data types. This step provides a foundational view of how the data is organised before deeper analysis is performed.
![Data Overview](images/01_data_overview.png)

### 2. Total Sales Performance
The business generated total sales of $2,297,200.65 against a total profit of $286,396.59 across all orders with a profit margin of approximately 12.5%. While the revenue figure is strong, the margin indicates that a significant portion of sales value is absorbed by costs, making profitability at the category and sub-category level a more useful lens for strategic decisions than total sales alone.
![Total Sales Performance](images/02_total_sales_performance.png)

### 3. Regional Analysis
All four regions were ranked in descending order, expanding beyond the single result the brief required to enable direct comparison. West leads with $725,457.75 in total sales, followed by East at $678,781.30, Central at $501,239.77, and South at $391,721.83. The gap between West and South is substantial at over $333,000  suggesting that either South is an underserved market with growth potential, or that the product mix resonates more strongly in western markets. This warrants further investigation before any regional resource allocation decisions are made.
![Regional Analysis](images/03_regional_sales_performance.png)

### 4. Product Category Performance
Technology is the highest-grossing category at $836,154.02 in sales and $145,455.54 in profit. Furniture follows with $741,999.74 in sales but only $18,451.10 in profit — a striking contrast that reveals a serious margin problem. Office Supplies, despite being the lowest in sales at $719,046.89, delivers $122,489.95 in profit, outperforming Furniture by nearly seven times on profitability. Furniture is generating substantial revenue but retaining very little of it, which is the single most important cost structure issue surfaced in this analysis.
![Top-Performing Product Categories](images/04_product_category_performance.png)

### 5. Customer Segment Analysis
Average sales per order are closely clustered across all three segments: Home Office leads at $240.97, Corporate follows at $233.82, and Consumer sits at $223.73. The narrow spread suggests that purchasing behaviour is relatively consistent across segments, with no single group dramatically outspending the others on a per-order basis. However, differences in order frequency and total volume across segments would require a further query to fully assess.
![Customer Segment Analysis](images/05_customer_segment_analysis.png)

### 6. High-Value Orders
Filtering for orders above $1,000 and sorting in descending order surfaces the business's most commercially significant transactions. The top result is a Technology —> Machines order by Sean Miller (Home Office segment, South region) valued at $22,638.48. The top ten results are overwhelmingly Technology orders, with Copiers and Machines dominating and Binders appearing as the only Office Supplies sub-category in the high-value tier. This confirms that Technology drives not just the highest sales volume but also the largest individual transactions.
![High-Value Orders](images/06_high_value_orders.png)

### 7. Top Performing Sub-Categories
The five most profitable sub-categories are Copiers at $55,617.88, Phones at $44,516.16, Accessories at $41,936.78, Paper at $34,053.10, and Binders at $30,221.48. All five clear the $30,000 profit mark. Copiers alone account for nearly 20% of total business profit despite being a single sub-category, a concentration that makes their consistent performance critical to the business's overall financial health.
![Top-Performing Sub-Category](images/07_top_performing_sub-category.png)

### 8. Profitability Check
All three product categories clear the $10,000 profit threshold: Technology at $145,455.54, Office Supplies at $122,489.95, and Furniture at $18,451.10. While all three pass the filter, the Furniture result sits at barely one-eighth of Technology's profit despite comparable sales volume. Furniture technically qualifies as profitable but is the weakest performer by a significant margin and should not be treated on equal footing with the other two categories in strategic planning.
![Profitability Check](images/08_profitability_check.png)

## 📊Business Insights
**🚪Furniture** is the most urgent concern in this dataset. It ranks second in total sales yet delivers a profit margin of just 2.5% — compared to Technology at 17.4% and Office Supplies at 17%. That gap is not a rounding difference; it is a structural problem. A category generating $741,999.74 in revenue but retaining only $18,451.10 of it is actively consuming sales resource, operational capacity, and likely discount budget, while contributing minimally to the bottom line. Whether the root cause is supplier costs, aggressive discounting, or high return rates, management cannot treat Furniture as a performing category based on its sales rank alone.

**💻Technology** is the business's most valuable asset across every measurable dimension —> highest sales, highest profit, highest individual order values, and the dominant presence in the top sub-category profit rankings. Copiers alone generate $55,617.88 in profit, nearly 20% of the entire business's total profit from a single sub-category. That level of concentration is both a strength and a vulnerability. If Copier demand softens through market saturation, competitor pricing, or product cycle changes, the impact on overall profitability would be immediate and significant. Management should be building depth in the other high-performing sub-categories rather than relying on Copiers to carry a disproportionate share.

**📌The high-value orders result adds an important dimension to the regional picture.** The single highest transaction '$22,638.48' belongs to a Home Office customer in the South region. South ranks last in total sales, yet it surfaces in the highest individual order. This suggests that South's low aggregate performance may be masking a smaller but high-spending customer base that is currently underserved. A targeted high-value account strategy in South could unlock disproportionate returns relative to the acquisition investment required.

**📌Average order value across all three customer segments sits within a $17 range.** Home Office at $240.97, Corporate at $233.82, Consumer at $223.73. The segments are effectively indistinguishable on a per-order basis. This means that any revenue difference between segments is driven entirely by order frequency and total transaction volume, not by how much each type of customer spends when they do buy. Management should prioritise increasing purchase frequency across all segments rather than trying to push average order value higher.

## 📉Notable Trends
The business's profit architecture is built almost entirely on two of its three product categories. Technology and Office Supplies together account for $267,945.49 of the $286,396.59 total profit, leaving Furniture responsible for just $18,451.10. This is not a balanced portfolio. It means the business's financial health is structurally dependent on Technology and Office Supplies performing consistently, with Furniture adding sales volume but not meaningful profit contribution.

All five top-performing sub-categories belong to either Technology or Office Supplies. Furniture does not appear once in the profitability rankings despite being the second-highest category by sales. The pattern is consistent and directional. Furniture sells, but it does not earn. Until that changes, it should be deprioritised in promotional and inventory investment decisions.

The West-to-South regional gap of over $333,000 in total sales is the largest geographic disparity in the dataset and the most actionable. Since average order values are consistent across customer segments, the gap is almost certainly a volume problem —> fewer customers or fewer orders, or both — rather than a difference in how much South customers spend per transaction. That makes it a solvable acquisition and coverage problem, not a demand problem, and the most straightforward geographic growth lever available to the business.

## 💡Recommendations
- **Address Furniture Profitability:** Conduct a cost and pricing review for the Furniture category to identify the root cause of low margins. Consider reducing discounting, renegotiating supplier costs, or discontinuing consistently underperforming sub-categories.

- **Leverage Technology Strength:** Increase investment in high-performing Technology sub-categories such as Copiers and Phones, while also diversifying to reduce over-reliance on a single product line.

- **Expand in Underperforming Regions:** Focus customer acquisition and market expansion efforts in the South region, where lower sales appear to be driven by volume rather than spending behaviour.

- **Increase Customer Purchase Frequency:** Since average order value is consistent across segments, implement strategies such as loyalty programs, targeted promotions, and retention campaigns to drive repeat purchases.

- **Optimise Product Mix:** Prioritise inventory and marketing resources toward high-margin categories like Technology and Office Supplies, while reassessing the strategic role of low-margin categories.


## 📒Project Notebook 
- [**View Full Analysis**](https://github.com/Adaeze-Jennifer/Retail-Sales-Analysis-SQL/tree/main/sql_queries) - A comprehensive SQL-based analysis of retail sales data.
- [**View Full Repository**](https://github.com/Adaeze-Jennifer/Retail-Sales-Analysis-SQL) - Full documentation, insights, and project breakdown.
- [_Back to Top_](#Retail-Sales-Analysis-SQL) - Project overview and documentation.
