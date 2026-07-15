```
Part 1: Project Overview (README)
Customer Churn & Revenue Impact Analysis
Project Overview
```

```
This project analyzes customer churn behavior for an OTT subscription platform
by combining customer, subscription, and support datasets using SQL and Python.
The objective is to identify the primary drivers of customer churn, quantify its
financial impact, and provide actionable business recommendations to improve
customer retention.
```

```
The project follows a complete analytics workflow, including data cleaning, SQL-
based data extraction, exploratory data analysis (EDA), KPI calculation,
business insight generation, and an interactive Power BI dashboard.
```

# `Business Problem` 

```
Customer churn directly impacts recurring revenue and long-term profitability.
The business wanted to answer questions such as:
```

```
What is the overall customer churn rate?
Which subscription plans have the highest churn?
Which states experience the most customer cancellations?
How much revenue is being lost due to churn?
Do customer complaints and support escalations contribute to churn?
Which customer segments should be prioritized for retention?
Project Objectives
Clean and preprocess customer, subscription, and support datasets.
Integrate multiple relational tables using SQL.
Calculate key business KPIs related to churn and revenue.
Analyze churn across different customer segments.
Estimate revenue loss and customer lifetime value (CLTV) impact.
Build an interactive Power BI dashboard for business users.
Provide data-driven recommendations to reduce customer churn.
Tech Stack
Python
SQL (SQLite)
Pandas
NumPy
Matplotlib
Seaborn
Power BI
```

# `Dataset Description` 

```
The project uses three relational datasets representing different stages of the
customer lifecycle.
```

# `1. Customers Table` 

```
Contains customer demographic and acquisition information.
```

```
ColumnDescription
customer_idUnique customer identifier
nameCustomer name
ageCustomer age
genderCustomer gender
stateCustomer location
acquisition_channelCustomer acquisition source
2. Subscriptions Table
```

```
Contains subscription and billing information.
```

```
ColumnDescription
customer_idUnique customer identifier
plan_typeBasic / Standard / Premium
billing_cycleMonthly / Annual
monthly_chargesMonthly subscription fee
subscription_dateSubscription start date
cancellation_dateSubscription end date
churn_statusActive / Churned
3. Support Table
```

```
Contains customer support interactions.
```

```
ColumnDescription
customer_idUnique customer identifier
complaintsNumber of complaints
escalationsNumber of escalated tickets
cancellation_reasonReason for cancellation
Data Pipeline
```

```
The project follows the complete analytics workflow shown below.
```

```
Raw Data
      │
      ▼
SQLite Database
      │
      ▼
SQL Queries
      │
      ▼
Data Cleaning (Pandas)
      │
      ▼
Feature Engineering
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Business KPI Calculation
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Insights & Recommendations
Data Cleaning
```

```
The following preprocessing steps were performed before analysis:
```

```
Removed duplicate records.
Handled missing values.
Converted date columns into appropriate datetime format.
Standardized categorical values.
Validated relationships between customer, subscription, and support tables.
Merged multiple tables using customer IDs.
Created derived columns such as customer tenure and churn indicators.
Project Structure
Customer-Churn-Analysis/
│
├── data/
│   ├── customers.csv
```

```
│   ├── subscriptions.csv
│   └── support.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── sql/
│   └── churn_queries.sql
│
├── dashboard/
│   ├── Customer_Churn.pbix
│   └── dashboard_preview.png
│
├── images/
│
├── README.md
│
└── requirements.txt
```

📊 `Key Performance Indicators (KPIs)` 

```
The following business metrics were calculated to evaluate customer behavior,
subscription performance, and revenue impact.
```

`KPI Description Total Customers Total number of customers in the dataset. Active Customers Customers with an active subscription. Churned Customers Customers who cancelled their subscription. Churn Rate Percentage of customers who churned. Retention Rate Percentage of customers who remained active. Monthly Revenue Total recurring monthly subscription revenue. Average Revenue Per User (ARPU) Average monthly revenue generated per active customer. Revenue at Risk Monthly revenue expected to be lost due to churned customers. Estimated CLTV Lost Estimated customer lifetime value lost because of churn. Average Customer Tenure Average duration customers remained subscribed. Churn by Subscription Plan Churn comparison across Basic, Standard, and Premium plans. Churn by Billing Cycle Comparison of churn between Monthly and Annual subscriptions. Churn by State Geographic distribution of customer cancellations. Monthly Churn Trend Monthly pattern of customer churn over time. Complaint Rate Average number of complaints raised by customers. Escalation Rate Percentage of complaints escalated to higher support levels. High-Risk Customers Customers identified as having a high probability of churn based on business rules. Medium-Risk Customers Customers showing moderate churn indicators. Low-Risk Customers Customers with low likelihood of cancellation. Revenue Contribution by Plan Revenue generated by each subscription plan.` 📈 `Business Questions Answered` 

```
This analysis was designed to answer the following business questions:
```

```
What is the overall customer churn rate?
Which subscription plan has the highest churn?
Which billing cycle experiences the most cancellations?
Which state contributes the highest customer churn?
How much monthly revenue is at risk due to customer cancellations?
What is the average customer tenure?
```

```
Does customer support escalation increase churn?
Which customer segments should be targeted for retention campaigns?
Which subscription plans generate the highest revenue?
What actions can reduce customer churn and improve retention?
📌 Analytical Approach
```

```
The project follows a structured business analytics workflow:
```

```
Data Collection
Data Cleaning & Validation
SQL Data Extraction
Data Integration
Exploratory Data Analysis (EDA)
KPI Calculation
Data Visualization
Business Insight Generation
Strategic Recommendations
```

# 📈 `Executive Summary` 

```
This project analyzes customer churn patterns for an OTT subscription platform
by combining customer, subscription, and support datasets. The analysis
identifies key factors influencing customer cancellations, quantifies the
financial impact of churn, and provides actionable recommendations to improve
customer retention and recurring revenue.
```

```
The project revealed that while the overall customer retention remains healthy,
churn is concentrated within specific subscription plans, billing cycles, and
geographic regions. Revenue impact analysis highlighted the need for targeted
retention strategies to reduce avoidable customer losses.
```

# `📌 Key Business Insights` 

# `1. Overall Customer Churn` 

```
The overall customer churn rate is 28.6%, indicating that nearly one out of
every three customers discontinued their subscription. While the majority of
customers remain active, reducing churn presents a significant opportunity to
improve long-term recurring revenue.
```

# `2. Subscription Plan Performance` 

```
Customers subscribed to the Basic Plan experienced the highest churn rate
compared to Standard and Premium plans.
```

# `Business Interpretation` 

```
Customers on lower-priced plans may perceive less value or switch to competitors
more frequently. Improving feature offerings or introducing personalized
retention campaigns for Basic plan users could reduce cancellations.
```

# `3. Billing Cycle Analysis` 

```
Customers using Monthly Billing showed significantly higher churn than customers
on Annual subscriptions.
```

# `Business Interpretation` 

```
Monthly subscribers have lower switching costs and can cancel services more
```

```
easily. Encouraging annual subscriptions through discounts or loyalty benefits
may improve customer retention.
```

# `4. Geographic Analysis` 

```
Customer churn was highest in Karnataka, indicating a potential regional issue.
```

# `Business Interpretation` 

```
The organization should investigate whether service quality, pricing, regional
competition, or customer support performance contributed to the higher
cancellation rate.
```

# `5. Revenue Impact` 

```
Customer churn resulted in an estimated 74 monthly revenue loss, representing ₹
approximately 18% of the total monthly recurring revenue.
```

# `Business Interpretation` 

```
Even a moderate reduction in churn could significantly increase recurring
revenue without requiring additional customer acquisition costs.
```

# `6. Customer Lifetime Value` 

```
The estimated Customer Lifetime Value (CLTV) lost due to churn is approximately
₹2,047.
```

# `Business Interpretation` 

```
Retaining existing high-value customers is substantially more cost-effective
than acquiring new customers.
```

# `7. Customer Support Analysis` 

```
Customers with a higher number of complaints and support escalations exhibited a
greater likelihood of churning.
```

# `Business Interpretation` 

```
Support quality serves as a strong indicator of customer satisfaction. Faster
issue resolution and proactive customer engagement may reduce churn.
```

📊 `Key Findings Overall Churn Rate: 28.6% Customer Retention Rate: 71.4% Monthly Billing customers have the highest churn. Basic Plan contributes the largest share of customer cancellations. Karnataka recorded the highest regional churn. Approximately 18% of monthly revenue is currently at risk. Customer complaints show a positive relationship with churn probability. High-value customers should be prioritized in retention campaigns.` 

