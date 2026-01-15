📈 Marketing Funnel & Sales Pipeline Analysis Dashboard

📝 Project Overview
This project, completed as Task 3 of the Data Science & Analytics Internship at Future Interns, focuses on analysing the Marketing Funnel and Sales Pipeline performance. By transforming raw sales opportunity data into a dynamic Power BI dashboard, this project identifies conversion bottlenecks, evaluates channel effectiveness, and highlights top-performing sales representatives.

The core objective was to move beyond simple sales tracking and calculate critical conversion metrics that drive business growth.

🚀 Technical Stack
Data Visualisation: Microsoft Power BI

UI/UX Design: Microsoft PowerPoint (Custom SVG Backgrounds)

Data Transformation: Power Query (M Language)

Analytical Logic: DAX (Data Analysis Expressions)

Image Hosting: IMGBB (for salesperson profile integration)

🛠️ Project Lifecycle
1. UI/UX Design (The Canvas)
Unlike standard dashboards, this project utilized a custom-built background designed in PowerPoint.

Created rounded-rectangle placeholders for KPIs, Funnel charts, and Tables.

Exported as an SVG file to ensure high-resolution scaling within Power BI.

Applied a "Glassmorphism" effect with subtle shadows to create a modern corporate look.

2. Data Cleaning & ETL (Power Query)
Normalization: Replaced country codes (UK/US) with full names (United Kingdom/United States) for better map accuracy.

Data Merging: Merged the Sales Opportunity table with a Salesperson table to bring in profile image URLs.

Schema Optimisation: Established a 1:Many relationship between a custom Date Table and the fact table for time-intelligence analysis.

3. Analytical Calculations (DAX)Key performance indicators were built using complex DAX logic:
Win Rate: 
Win Rate = Opportunities Won \ (Opportunities Won + Opportunities)

Conversion Rate: Calculated based on opportunities reaching the 'Proposal' stage compared to those eventually won.
Deal Status: Used a SWITCH statement to categorize various sales stages into a simplified "Open," "Won," or "Lost" status.

📊 Key Visualizations & Insights
Sales Pipeline Funnel: A vertical breakdown of the funnel from Identify → Qualified → Proposal → Final Outcome.

Conversion Scorecards: Gauges displaying real-time Win Rates and Conversion Rates.

Opportunity by Channel: A donut chart comparing performance across Partner, Website, Emails, and Social Media.

Geographic Map: A shape map showing opportunity density across global regions.

Top 5 Salesperson Detail: A table featuring profile images and conditional formatting (Data Bars) for opportunity values.

💡 Business Impact
By using this dashboard, stakeholders can:

Identify Friction: Pinpoint exactly where leads are dropping off in the funnel.

Optimise Spend: Reallocate marketing budget toward channels (like "Website") that show the highest conversion probability.

Performance Tracking: Use the "Salesperson Details" page to provide targeted coaching to reps with lower win rates.

📂 How to Use
Download the .pbix file.

Ensure to have the Sales_Opportunity_Data.xlsx file in the same directory.

Open in Power BI Desktop to interact with the slicers and drill-through features.

🌟 Conclusion
This project demonstrates the power of integrating Design (PowerPoint) with Data Science (Power BI/DAX). It fulfills Task 3's requirements by providing a deep dive into funnel optimisation and conversion analytics.
