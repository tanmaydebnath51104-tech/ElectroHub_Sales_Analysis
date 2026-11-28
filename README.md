ElectroHub Sales Performance Analysis

Power BI | Descriptive Analytics | Retail Sales Dashboard

An interactive Power BI dashboard and analysis package for ElectroHub, a multi-category retail business. The project answers eight business questions about product performance, sales trends, profitability, promotions, orders and geography, then validates the numbers and turns them into prioritised business decisions.

Author: Tanmay Debnath

Table of Contents
Project Overview
Business Questions
Dataset
Dashboard Pages
Key Metrics
Key Findings
Data Quality Issues
Recommendations
Tools & Skills
Repository Contents
How to Use
Future Work
Project Overview
Item	Detail
Subject	ElectroHub retail sales performance
Analysis type	Descriptive analytics on an order-level sales dashboard
Data period	01 Jan 2020 to 31 Dec 2024 (filter range); recorded sales cover 2020 to 2023
Product categories	Electronics, Footwear, Clothing, Home Appliances, Accessories, Kitchenware, Bags, Personal Care
Tool	Microsoft Power BI

All findings are descriptive: they show what happened and where, not why.

Business Questions

The dashboard was designed around these eight questions:

Top and bottom 5 products by Sales / Profit / Quantity Sold
How do sales trends vary over time (daily, monthly, quarterly, yearly)?
What is the relationship between sales and profit?
Compare sales, profit and quantity sold between any two user-selected periods
Average discount offered in each discount category
Total number of orders
Order-level detail (sales, profit, discount, net sales and all other fields) with visual filters for Product, Date, Customer ID and Promotion
Sales by city
Dataset

Order-level transactions where each record is one order line with 12 fields:

Field	Description
CustomerID	Unique customer identifier
Date	Order date (dd/mm/yyyy)
Discount Percentage	Percentage discount applied (e.g. 20% for PR001, 50% for PR004)
Discount	Discount amount (total sales x discount %)
Net Sales	Total sales less discount
Order ID	Unique order identifier
Price Per Unit	List price of one unit
Product ID	Product identifier (P001 to P030)
Profit	Order profit
Total Sales	Price per unit x units sold, before discount
Units Sold	Units in the order
PromotionID	Promotion applied (0 = none)
Dashboard Pages
Page	What it shows
Product Performance	Top 5 and bottom 5 products by sales, quantity and profit
Sales Trends	Daily, monthly, quarterly and yearly sales line charts
Profit vs Net Sales	Scatter plot of profit against net sales, average discount by promotion category, total orders KPI, and a city sales bubble map
Period Comparison	Two independent date filters with side-by-side Total Sales, Total Profit and Quantity Sold
Order Explorer	Order-level table with slicers for Date, Customer Name, Product Name and Promotion Name
Key Metrics
Metric	Value
Total sales	122M
Total profit	12.2M (10.0% margin)
Total orders	3,510
Units sold	7.1K
Average order value	~34.8K
Units per order	~2.0
Top-5 product share of sales	73.7%

Currency is not labelled on the dashboard, so no currency symbol is assumed.

Key Findings
Revenue is highly concentrated. Five electronics products (iPhone 14, MacBook Air, Sony Bravia 55" TV, Galaxy S21, HP Pavilion) generate 90.1M of 122.3M in sales (73.7%).
Price drives revenue, not volume. Units per product range only from 203 to 281, so low-revenue products are low-priced rather than unpopular.
Sales are seasonal. Q4 (32.8M) is 18.0% above Q2 (27.8M). October and November are the peak months; April and December are the trough.
Annual trend is flat. Sales fell 4.5% in 2021 and 4.7% in 2022, then rose 12.9% in 2023 (compound growth of about 0.9% a year from 2020 to 2023).
Profit is a flat 10% of net sales on every order, so the scatter plot is a perfect straight line and profit carries no information beyond sales.
Promotions vary sharply in discount depth. Weekend Flash Sale (22.6K) and Clearance Sale (17.7K) versus Festive Diwali (0.3K).
Sales are spread nationally, with larger bubbles in central India (Bhopal/Indore) and the Lucknow-Kanpur belt (low confidence, as the map has no numeric labels).
Data Quality Issues
Issue	Severity	Remediation
2024 shows 0.0M sales although the filter runs to 31 Dec 2024	High	Confirm whether 2024 was not loaded; exclude from YoY until resolved
Profit is a flat 10% of net sales	High	Load cost of goods and expenses; recalculate profit
City map has no values	Medium	Add a ranked city table with sales and profit
Currency and discount units not labelled	Medium	Add currency labels and show discount % beside amount
Period comparison defaults to identical periods	Low	Preset two meaningful periods
Daily view pools each day across all months	Low	Show average per day or a calendar heatmap

Totals reconcile across monthly, quarterly and annual views, and order-level arithmetic (price, discount, net sales) reconciles exactly, so revenue findings are reliable.

Recommendations
Priority	Decision
P1	Protect the electronics core: secure stock, supplier terms and marketing budget for the top 5 products
P1	Fix the 2024 data gap before forecasting or setting year-on-year targets
P1	Replace the flat 10% margin with real cost data
P1	Plan inventory around the Q4 peak and the April-May trough; investigate the December drop
P2	Re-evaluate promotions by measuring sales lift against discount cost
P2	Review low-value products once true margins are known
P3	Grow underweight cities with targeted campaigns
P3	Improve the dashboard (preset comparisons, ranked city table, unit labels, margin and AOV cards)
Tools & Skills
Microsoft Power BI: data modelling, DAX measures, interactive visuals, slicers
Data validation: reconciliation of totals and order-level arithmetic
KPI design: AOV, margin, seasonal index, YoY growth, concentration share
Business reporting: Word report and PowerPoint deck
Repository Contents
ElectroHub-Sales-Analysis/
├── README.md
├── ElectroHub_Sales_Analysis_All_Visualizations.pdf   # Dashboard visuals exported to PDF
├── ElectroHub_Sales_Analysis_Presentation.pptx        # Presentation deck (11 slides)
├── ElectroHub_Sales_Analysis_Questions.pptx           # The 8 business questions
├── ElectroHub_Sales_Analysis_Report.docx              # Full report with findings and decision register
└── ElectroHub_Sales_Analysis.pbix                     # Power BI file (add your .pbix here)
How to Use
Clone or download this repository.
Open the .pbix file in Power BI Desktop.
Use the date slicers to explore any period, and the Order Explorer slicers (Date, Customer, Product, Promotion) to drill into orders.
Read the Word report for the full analysis, validation checks and decision register.
Future Work

Once the data issues are fixed, the next analyses are:

Seasonal forecast for the next 12 months
Product Pareto (ABC) analysis to tier products by revenue
Promotion lift analysis to test whether each promotion raised sales above baseline
Customer segmentation (RFM) to find high-value and at-risk customers
Margin analysis by product and promotion using real cost data
City performance analysis to find over- and under-performing cities
