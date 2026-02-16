📊 Retail Sales Intelligence & Forecasting Dashboard
Power BI | Advanced DAX | Time Intelligence | Forecasting | Customer Analytics

An enterprise-style multi-page Power BI dashboard designed to transform retail sales data into strategic business intelligence.

This solution combines profitability analysis, customer intelligence, time-series analysis, and forecasting into one integrated BI framework.

🎯 Business Problem

Retail management needs to:

Identify high-margin categories and brands

Track year-over-year sales growth

Understand customer purchasing behavior

Detect seasonal trends

Forecast future revenue for planning and budgeting

This dashboard solves these challenges using interactive, dynamic, and executive-ready analytics.

🏗 Data Model & Architecture
Data Modeling Approach:

Star-schema based structure

Fact table: Sales transactions

Dimension tables:

Date

Customer

Product

Geography

Relationships:

One-to-many relationships

Single-direction filtering

Time intelligence enabled through a dedicated Date table

Key Transformations:

Profit calculation (Revenue – Costs)

Margin %

Repeat customer identification

YTD and YoY calculations

Rolling trends

Forecast model integration

📄 Page 1 – Profitability Analysis
Executive View:

Focuses on identifying revenue drivers and margin optimization opportunities.

Technical Highlights:

Revenue vs Profit combo chart

Profit Margin by Brand

Profit Margin vs Target (Gauge visual)

Profit distribution (Treemap)

Yearly Profit Trend

Dynamic Category & Country slicers

DAX Concepts Used:

SUMX

DIVIDE

CALCULATE

FILTER

Context transition

Margin % calculations

Business Insight:

Helps management:

Identify most profitable categories

Detect margin leakage

Compare performance against targets

👥 Page 2 – Customer Intelligence
Executive View:

Deep analysis of customer behavior and revenue concentration.

KPIs:

Total Customers

Average Order Value

Total Orders

Repeat Customer %

Total Sales

Advanced Visuals:

Recency vs Frequency Scatter Plot

Top 10 Customers Contribution

Customers by Country (Geographic concentration)

Yearly Revenue by Brand

Analytical Techniques:

RFM logic (Recency & Frequency analysis)

Revenue concentration breakdown

Customer segmentation thinking

Business Impact:

Identifies high-value customers

Supports retention strategy

Evaluates dependency on top customers

📅 Page 3 – Time Analysis
Executive View:

Tracks growth, seasonality, and performance consistency.

KPIs:

Total Sales

Sales YTD

Sales LY

YoY Growth %

Time Intelligence Functions Used:

TOTALYTD

SAMEPERIODLASTYEAR

DATEADD

Year-over-Year growth calculation

Visuals:

Monthly sales trend by year

Quarterly performance comparison

YTD vs LY comparison

Monthly YoY Growth %

Business Impact:

Identifies seasonal demand patterns

Tracks growth momentum

Supports quarterly planning

🔮 Page 4 – Forecasting View
Executive View:

Predictive insights for short-term strategic planning.

Features:

Average Monthly Sales

Last Month Sales

YoY Trend

Decomposition Tree (City-level drill-down)

Next 6 Months Forecast

Technical Implementation:

Power BI built-in Forecasting model

Confidence interval visualization

Decomposition tree for root cause analysis

Business Value:

Supports budgeting

Improves demand planning

Identifies geographic growth opportunities

📊 Key DAX Measures (Examples)
Total Sales = SUM(Sales[TotalAmount])

Total Profit = 
SUMX(
    Sales,
    Sales[TotalAmount] -
    (Sales[UnitPrice] * Sales[Quantity] * Sales[Discount])
)

Profit Margin % =
DIVIDE([Total Profit], [Total Sales])

Sales YTD =
TOTALYTD([Total Sales], 'Date'[Date])

Sales LY =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))

YoY Growth % =
DIVIDE([Total Sales] - [Sales LY], [Sales LY])

🛠 Tools & Technologies

Power BI Desktop

Power Query (Data Cleaning & Transformation)

Advanced DAX

Time Intelligence

Forecasting Analytics

Decomposition Tree

KPI Indicators

Interactive Slicers

🎯 Skills Demonstrated

✔ Business Intelligence Architecture
✔ Data Modeling (Star Schema)
✔ Advanced DAX Calculations
✔ Time-Series Analysis
✔ Forecasting
✔ Executive Dashboard Design
✔ Analytical Storytelling
✔ Performance Optimization

📈 Business Impact Summary

This dashboard enables retail leadership to:

Increase profit margins

Improve product mix decisions

Reduce revenue concentration risk

Monitor seasonal patterns

Forecast short-term performance

Drive data-backed strategy

👨‍💻 Author

Shahid Rasheed
Data Analyst | Business Intelligence Developer
20+ Years Management Experience → Transitioning into Data
IBM Data Analyst Professional Certificate
Google Advanced Data Analytics

⭐ If you found this project valuable, consider giving it a star.
