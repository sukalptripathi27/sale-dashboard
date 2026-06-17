# sale-dashboard
 Interactive Power BI Sales Analytics Dashboard for ElectroHub featuring product performance analysis, sales trends, profitability insights, promotion effectiveness, city-wise sales distribution, and dynamic period comparison using Power BI, DAX, and Power Query.
ELECTROHUB SALES ANALYTICS DASHBOARD 
Power BI Project Report 
Prepared By 
Sukalp Tripathi 
Tools Used 
• Power BI Desktop 
• Power Query 
• DAX 
• Data Modelling 
• Excel Dataset 
TABLE OF CONTENTS 
1. Executive Summary 
2. Business Problem 
3. Project Objectives 
4. Data Preparation & Transformation 
5. Data Modelling 
6. Dashboard Development 
7. Dashboard Pages Overview 
8. Key Business Insights 
9. Business Recommendations 
10. Conclusion 
1. EXECUTIVE SUMMARY 
ElectroHub is a retail organization dealing in multiple product categories including Electronics, Clothing, 
Home Appliances, Footwear, Accessories, Personal Care, Kitchenware, and Bags. 
The objective of this project is to develop an interactive Power BI dashboard capable of monitoring sales 
performance, profitability, promotion effectiveness, customer ordering behaviour, and geographical sales 
distribution. 
The dashboard enables management to identify revenue drivers, optimize inventory decisions, improve 
promotional campaigns, and support strategic business planning through data-driven insights. 
2. BUSINESS PROBLEM 
As transaction volumes increase, management faces challenges in understanding: 
• Which products generate maximum revenue. 
• Which products contribute the highest profit. 
• How sales change over time. 
• Which promotions perform best. 
• Which cities generate maximum sales. 
• How business performance varies between periods. 
To address these challenges, a centralized sales analytics dashboard was developed using Power BI. 
3. PROJECT OBJECTIVES 
The dashboard was designed to answer the following business questions: 
1. Identify Top 5 and Bottom 5 Products by Sales. 
2. Identify Top 5 and Bottom 5 Products by Profit. 
3. Identify Top 5 and Bottom 5 Products by Quantity Sold. 
4. Analyse Sales Trends over time. 
5. Evaluate Promotion Performance. 
6. Understand Geographic Sales Distribution. 
7. Analyse Sales and Profit Relationship. 
8. Compare Sales Performance across periods. 
9. Provide detailed transaction-level reporting. 
4. DATA PREPARATION & TRANSFORMATION 
The dataset was imported into Power BI Desktop and processed using Power Query. 
Data Preparation Activities 
• Data Type Validation 
• Data Cleaning 
• Duplicate Removal 
• Relationship Validation 
• Date Formatting 
• Data Quality Verification 
Data Model Components 
Dimension Tables: 
• Customer Dimension 
• Product Dimension 
• Promotion Dimension 
• Date Dimension 
Fact Table: 
• Sales Transaction Table 
A Star Schema Model was implemented to improve performance and reporting efficiency. 
5. DAX MEASURES CREATED 
Total Sales 
Total Sales = SUM(FactTable[Net Sales]) 
Total Profit 
Total Profit = SUM(FactTable[Profit]) 
Total Units Sold 
Total Units Sold = SUM(FactTable[Units Sold]) 
Total Orders 
Total Orders = DISTINCTCOUNT(FactTable[Order ID]) 
6. DASHBOARD DEVELOPMENT 
The dashboard consists of four interactive report pages: 
1. Top & Bottom Product Analysis 
2. Sales Overview Dashboard 
3. Comparative Analysis Dashboard 
4. Transaction Analysis Dashboard 
Interactive slicers and filters were implemented to allow dynamic exploration of data. 
7. DASHBOARD PAGES OVERVIEW 
Page 1: Top & Bottom Product Analysis 
Purpose 
To identify products driving revenue, profitability, and customer demand. 
Screenshot 
Page 2: Sales Overview Dashboard 
Purpose 
To provide a consolidated view of sales performance, promotions, geography, and order activity. 
Screenshot 
Page 3: Comparative Analysis Dashboard 
Purpose 
To compare sales, profit, and quantity sold between selected periods. 
Screenshot 
Page 4: Transaction Analysis Dashboard 
Purpose 
To provide detailed transaction-level visibility through dynamic filtering. 
Screenshot 
8. KEY BUSINESS INSIGHTS 
Insight 1: Top Revenue Generating Products 
Visual Used 
Top 5 Products by Sales 
Screenshot 
Observation 
Apple iPhone 14, Apple MacBook Air, Sony Bravia TV, Samsung Galaxy S21, and HP Pavilion Laptop 
generate the highest sales revenue. 
Business Insight 
Revenue is highly concentrated in premium electronic products, indicating strong market demand within 
the electronics category. 
Recommendation 
Maintain adequate inventory levels and prioritize marketing investments for these products. 
Insight 2: Low Revenue Products 
Visual Used 
Bottom 5 Products by Sales 
Screenshot 
Observation 
Products such as Colgate Toothpaste, Dove Soap Pack, and Nivea Body Lotion contribute minimal sales. 
Business Insight 
These products generate limited revenue and may not significantly impact overall business performance. 
Recommendation 
Review pricing strategy and consider bundling these products with high-performing items. 
Insight 3: Highest Quantity Sold Products 
Visual Used 
Top 5 Products by Quantity 
Screenshot 
Apple iPhone 14 records the highest unit sales. 
Observation 
Business Insight 
Customer demand remains strongest for premium technology products. 
Recommendation 
Ensure inventory planning aligns with demand forecasts. 
Insight 4: Most Profitable Products 
Visual Used 
Top 5 Products by Profit 
Screenshot 
Observation 
Apple iPhone 14 generates approximately ₹2.1 Million profit, followed by Apple MacBook Air and Sony 
Bravia TV. 
Business Insight 
High-revenue products also contribute significantly to overall profitability. 
Recommendation 
Focus promotional efforts on high-margin products. 
Insight 5: Sales Distribution by City 
Visual Used 
Sales by City Map 
Screenshot 
Observation 
Major metropolitan cities contribute the highest sales volume. 
Business Insight 
Urban markets remain the primary revenue source for the organization. 
Recommendation 
Expand marketing efforts within high-performing cities while exploring opportunities in emerging 
markets. 
Insight 6: Promotion Effectiveness 
Visual Used 
Average Discount by Promotion Category 
Screenshot 
Observation 
Weekend Sales campaigns offer the highest average discount. 
Business Insight 
Weekend promotions appear to be an important driver of customer purchases. 
Recommendation 
Optimize promotional timing and evaluate campaign profitability. 
Insight 7: Relationship Between Sales and Profit 
Visual Used 
Profit vs Net Sales Scatter Plot 
Screenshot 
Observation 
A strong positive relationship exists between sales and profit. 
Business Insight 
The company maintains healthy margins as sales increase. 
Recommendation 
Continue focusing on products with strong revenue and profitability performance. 
Insight 8: Sales Trend Analysis 
Visual Used 
Sales Trend by Period 
Screenshot 
Observation 
Sales demonstrate consistent activity with several high-growth spikes. 
Business Insight 
Certain periods generate significantly higher revenue, likely due to promotions or seasonal demand. 
Recommendation 
Replicate successful campaigns during slower sales periods. 
Insight 9: Order Volume Analysis 
Visual Used 
Total Orders KPI 
Screenshot 
Observation 
The dashboard records approximately 3.51K customer orders. 
Business Insight 
The business maintains a stable transaction volume. 
Recommendation 
Monitor customer acquisition and repeat purchase rates to drive further growth. 
Insight 10: Transaction-Level Analysis 
Visual Used 
Transaction Detail Table 
Screenshot 
Observation 
Users can analyse individual orders using filters for customer, product, date, and promotion category. 
Business Insight 
Detailed visibility improves decision-making and root-cause analysis. 
Recommendation 
Utilize this page for operational reporting and performance investigations. 
9. BUSINESS RECOMMENDATIONS 
1. Increase inventory allocation for high-performing electronic products. 
2. Optimize promotional campaigns based on historical performance. 
3. Expand marketing efforts in top-performing cities. 
4. Monitor underperforming products and evaluate their contribution. 
5. Use comparative analysis to identify seasonal trends and growth opportunities. 
6. Focus on high-margin products to maximize profitability. 
10. CONCLUSION 
The ElectroHub Sales Analytics Dashboard successfully transforms transactional data into actionable 
business intelligence. Through interactive reporting, stakeholders can monitor sales performance, 
identify revenue opportunities, evaluate promotional effectiveness, and make informed strategic 
decisions. 
The dashboard highlights that premium electronic products are the primary contributors to both 
revenue and profit, while metropolitan markets remain the strongest sales regions. These insights can 
support future business growth, inventory optimization, and improved customer engagement strategies. 
