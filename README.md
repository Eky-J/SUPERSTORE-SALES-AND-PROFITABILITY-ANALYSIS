# SUPERSTORE-SALES-AND-PROFITABILITY-ANALYSIS

<img width="192" height="128" alt="superstore img" src="https://github.com/user-attachments/assets/03f35239-7113-44ad-a94f-5a125a7fa632" />

## Project Overview
This project analyzes Superstore sales data to evaluate sales performance, profitability, customer behaviour, product performance, and shipping operations.

The analysis was conducted using Microsoft Excel, PivotTables, PivotCharts, and Regression Analysis to generate insights that support data-driven business decisions.

## Research Questions
- Which month and year generated the highest sales and profits?
- Which product categories and sub-categories generate the highest sales and profits, and which products are underperforming or generating losses?
-Which regions and states contribute the most to the Superstore's sales and profitability, and which locations require improvement?
- Which customer segments generate the highest sales, profits, and average order values, and which Top 20 customers account for the highest sales?
- How do different shipping methods influence shipping time, sales, and profitability?
- To what extent can sales explain variations in profit, and what additional business factors should be considered when forecasting future performance?
## Dataset Description
The dataset contains transactional information, including:
- Order ID, Order Date, and Ship Date
- Customer Name and Customer Segment
- Product Category and Sub-Category
- Region and State
- Sales, Profit, Discount, and Quantity
- Shipping Mode

## Tools Used
- Microsoft Excel
- PivotTables and PivotCharts
- Excel Data Analysis ToolPak
- Regression Analysis

## Data Cleaning and Preparation
The following activities were performed:
1. Checked for missing values.
2. Checked for duplicate Row IDs.
3. Formatted Order Date and Ship Date.
4. Formatted Sales and Profit as currency.
5. Formatted Discount as a percentage.
6. Formatted Quantity as a whole number.
7. Created a calculated column for Shipping Days.
8. Created a calculated column for Profit Margin.
9. Developed a KPI summary.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Orders (Distinct) | 5,009 |
| Overall Profit Margin | 12.47% |

## Business Questions and Findings

### BQ1: Monthly Sales and Profit Trends

**Question:** Which month and year generated the highest sales and profits?

**Findings:**
- November 2017 recorded the highest monthly sales of approximately $118.45K.
- December 2016 recorded approximately $97.00K in sales.
- September and December also recorded strong sales across several years.

*Monthly profit results are yet to be added.*

### BQ2: Product Category and Sub-Category Performance

**Question:** Which product categories and sub-categories generate the highest sales and profits, and which products are underperforming or generating losses?

| Category | Sales | Profit |
|---|---:|---:|
| Technology | $836.15K | $145.45K |
| Furniture | $742.00K | $18.45K |
| Office Supplies | $719.05K | $122.49K |

**Findings:**
- Technology generated the highest sales and profit.
- Furniture generated the second-highest sales but significantly lower profit.
- Office Supplies generated lower sales than Furniture but considerably higher profit.

### BQ3: Regional and State Performance

**Question:** Which regions and states contribute the most to sales and profitability, and which locations require improvement?

| Region | Sales | Profit |
|---|---:|---:|
| West | $725.46K | $108.42K |
| East | $678.78K | $91.52K |
| Central | $501.24K | $39.71K |
| South | $391.72K | $46.75K |

**Findings:**
- West recorded the highest sales and profit.
- East ranked second in sales and profit.
- South recorded the lowest sales.
- Central generated relatively low profit compared with its sales.

### BQ4: Customer Segment and Customer Performance

**Question:** Which customer segments generate the highest sales, profits, and average order values, and which Top 20 customers account for the highest sales?

**Sales and Profit by Segment**

| Segment | Sales | Profit |
|---|---:|---:|
| Consumer | $1.16M | $134.12K |
| Corporate | $706.15K | $91.98K |
| Home Office | $429.65K | $60.30K |

**Average Order Value**

| Segment | Distinct Orders | Average Order Value |
|---|---:|---:|
| Consumer | 2,586 | $449.11 |
| Corporate | 1,514 | $466.41 |
| Home Office | 909 | $472.67 |

**Top 5 Customers from the Top 20 Analysis**

| Customer | Sales |
|---|---:|
| Sean Miller | $25.04K |
| Tamara Chand | $19.05K |
| Raymond Buch | $15.12K |
| Tom Ashbrook | $14.60K |
| Adrian Barton | $14.47K |

**Findings:**
- Consumer customers generated the highest sales and profit.
- Home Office customers recorded the highest average order value.
- Sean Miller was the highest-selling customer in the Top 20 analysis.

### BQ5: Shipping Method Performance

**Question:** How do different shipping methods influence shipping time, sales, and profitability?

| Shipping Method | Average Shipping Days |
|---|---:|
| First Class | 2 |
| Same Day | 0 |
| Second Class | 3 |
| Standard Class | 5 |

**Findings:**
- Same Day shipping recorded the shortest average shipping time.
- Standard Class recorded the longest average shipping time.
- First Class and Second Class recorded intermediate delivery times.

### BQ6: Relationship Between Sales and Profit

**Question:** To what extent can sales explain variations in profit, and what additional business factors should be considered when forecasting future performance?

**Regression Analysis Results**

| Metric | Result |
|---|---:|
| Multiple R | 0.4791 |
| R Square | 0.2295 |
| Adjusted R Square | 0.2294 |
| Standard Error | 205.64 |
| Observations | 9,994 |

**Findings:**
- Sales explain approximately 22.95% of the variation in profit.
- There is a positive relationship between sales and profit.
- Sales alone are insufficient to explain profitability.
- Discounts, product categories, customer segments, product costs, and shipping expenses should also be considered when forecasting profit.

## Recommendations
1. Review pricing, discounts, and costs associated with Furniture products.
2. Investigate opportunities to improve performance in the South and Central regions.
3. Develop retention strategies for high-value customers.
4. Evaluate shipping costs and delivery efficiency.
5. Include additional business variables in future profitability forecasting.

## Conclusion
The analysis shows that Superstore generated approximately **$2.30 million in sales** and **$286.40K in profit**, with an overall profit margin of **12.47%**.

Technology was the strongest-performing product category, while the West region recorded the highest sales and profit. Consumer customers contributed the highest sales and profit, whereas Home Office customers recorded the highest average order value.

The regression analysis revealed that sales explain approximately 22.95% of profit variation, highlighting the importance of considering additional business factors when evaluating profitability.

## Project Deliverables
- Cleaned Superstore dataset
- Excel workbook
- KPI summary
- PivotTables and PivotCharts
- Regression analysis
- Business insights and recommendations
- Power BI dashboard (where applicable)

**Skills:** Microsoft Excel | Data Cleaning | Data Analysis | PivotTables | PivotCharts | Regression Analysis | Power BI

I am open to collaborate in data entry, data analysis, statistical analysis, and visualisation of projects. You can reach me via email [johnsoneka01@gmail.com]
