# Vrinda-Store-Sales-Analysis-Excel
Interactive Excel dashboard analyzing Vrinda Store's 2022 sales, customer demographics, channels, and fulfillment metrics.

📊 Vrinda Store Annual Sales & Customer Analysis (2022) — Excel Dashboard




📌 Project Overview

This project presents an end-to-end exploratory data analysis and interactive business intelligence dashboard built in Microsoft Excel for Vrinda Store's 2022 retail sales data. The objective is to identify key revenue drivers, understand customer demographics, evaluate marketplace channel performance, and track order fulfillment efficiency so stakeholders can make data-backed inventory and marketing decisions.

🖼️ Dashboard Preview

<img width="1915" height="1000" alt="Dashboard_Preview png" src="https://github.com/user-attachments/assets/b12073a1-af06-418b-8b87-bb711cc89346" />

🎯 Business Objectives

1. Track Revenue & Order Seasonality: Identify peak sales months and off-peak periods across 2022.
2. Profile Core Customer Segments: Analyze purchasing behavior across gender and age groups (Teenager, Adult, Senior).
3. Prioritize High-Performing Regions: Identify the top 5 revenue-generating states for targeted logistics and ad spend.
4. Evaluate Sales Channels: Measure order distribution across e-commerce platforms (Amazon, Myntra, Flipkart, Ajio, Meesho, Nalli, Others).
5. Monitor Fulfillment Health: Track successful deliveries versus cancellations, returns, and refunds.
6. Enable Self-Service Filtering: Allow stakeholders to dynamically slice all metrics by Month, Channel, and Product Category.

🔍 Key Insights & Findings

• Customer Demographics: Women account for 64% of total sales compared to Men (36%). Specifically, Adult Women (34.59%) and Teenage Women (21.13%) represent over half of all customer orders.
• Seasonality & Sales Trends: Order volume and revenue peaked in March (~₹1.93M) and gradually declined toward November–December (~₹1.6M), highlighting seasonal demand shifts.
• Top Revenue States: Maharashtra (₹2.99M), Karnataka (₹2.65M), and Uttar Pradesh (₹2.10M) are the top three markets driving store revenue.
• Channel Concentration: Amazon (35%), Myntra (23%), and Flipkart (22%) generate 80% of total orders, while emerging platforms like Meesho (5%) and Nalli (5%) hold untapped growth potential.
• Order Fulfillment: 92% of total orders were successfully delivered, keeping combined cancellations (3%), returns (3%), and refunds (2%) contained at 8%.

💡 Strategic Business Recommendations

1. Targeted Marketing Campaigns: Focus digital ad spend, loyalty offers, and catalog expansion on Adult & Teenage Women residing in Maharashtra, Karnataka, and Uttar Pradesh.
2. Q4 Promotional Strategy: Launch targeted festive and year-end discount campaigns between October and December to offset the post-March sales dip.
3. Channel Diversification: Increase product listings and promotional visibility on Meesho to reduce heavy reliance on the top three marketplaces.

🛠️ Excel Techniques & Concepts Applied

• Data Cleaning & Standardization:
	• Standardized inconsistent text labels (e.g., M/Men, W/Women) using Find & Replace (Ctrl + H).
	• Checked for duplicate Order ID records and verified numeric currency formatting on Amount.
• Feature Engineering (Helper Columns):
	• Month Extraction: Used =TEXT(Date, "mmm") to extract chronological month abbreviations.
	• Age Categorization: Used nested =IF() logic to group customer ages into Teenager, Adult, and Senior brackets.
• Pivot Tables & Aggregations:
	• Built 6 modular Pivot Tables powering individual dashboard visuals.
	• Applied SUM, COUNT, Show Values As (% of Grand Total), and Top 5 Value Filters.
• Data Visualization & Formatting:
	• Designed a Dual-Axis Combo Chart (Orders Vs Sales) to compare revenue (primary axis) and order count (secondary axis).
	• Applied custom million-scale number formatting (0.00,, "M") for clean, readable labels.
• Dashboard Interactivity:
	• Configured Month, Channel, and Category slicers and linked them across all 6 Pivot Tables via Report Connections.

📂 Repository Structure
<img width="917" height="94" alt="diagram svg" src="https://github.com/user-attachments/assets/4cd61e49-d0a3-40b6-aed9-17c2a55e2144" />


🚀 How to Use This Project

1. Clone this repository or click on Vrinda_Store_Annual_Report_2022.xlsx.xlsx and select Download raw file.
2. Open the workbook in Microsoft Excel (Excel 2016 or later recommended for full Slicer support).
3. Navigate to the Dashboard worksheet tab.
4. Click any button on the Month, Channel, or Category slicers on the left panel to dynamically filter the KPIs and charts. To reset filters, click the Clear Filter icon in the top-right corner of each slicer.

👤 Author

Aniket Shantilal Kadam
Final Year B.E. Computer Science Student | Aspiring Data Analyst
• GitHub: github.com/an11ket
• LinkedIn: [https://www.linkedin.com/in/aniket-kadam-048a1827b/]
If you found this analysis helpful, feel free to ⭐ star this repository!

