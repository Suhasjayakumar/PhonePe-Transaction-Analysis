# PhonePe-Transaction-Analysis

Project Overview

This project presents an end-to-end Power BI dashboard built to analyze PhonePe transaction data. It focuses on understanding transaction trends, service performance, and failure patterns across multiple financial services.
The dashboard is designed to simulate real-world fintech analytics use cases and demonstrate data-driven decision-making.

Dataset Description

The dataset contains 50,001+ transaction records with the following key fields:

User Details: User ID, Age, Join Date
Transaction Details: Transaction ID, Amount, Date
Service Type: Insurance, Loans, Money Transfer, Recharge and Bills
Payment Status: Successful or Failed
Failure Reasons: Server Error, Wrong PIN, Insufficient Balance and others

Objectives
Analyze total transaction volume and trends over time
Compare performance across different services
Track payment success and failure rates
Identify key reasons behind failed transactions
Build an interactive dashboard for business insights
Dashboard Features
Overview Page
Total Transaction Amount: 3.33 Billion
Total Transactions: 300,000
Successful Transactions: 288,000
Failed Transactions: 12,000
Monthly transaction trend analysis
Service-wise contribution
Service-Level Analysis

Separate pages for:

Insurance
Loans
Money Transfer
Recharge and Bills

Each page includes:

Monthly trends (Amount vs Month)
Service breakdown
Payment status distribution
Failed payment reason analysis
Failed Payment Analysis
Breakdown of failure reasons
Identification of major failure drivers
Insights into system and user-related issues

Key Insights
Loans contribute the highest transaction volume at approximately 2.5 Billion
Overall success rate is approximately 96 percent
Peak transaction activity observed in July
Lower activity in February and September
Major failure reasons include server errors, incorrect PIN, and insufficient balance

Tools and Technologies
Power BI for dashboard development
DAX for measures and KPI calculations
Power Query for data cleaning and transformation
Data modeling using fact and dimension tables

## Dashboard File Access  
Due to GitHub file size limitations, the Power BI (.pbix) file is available here:  
https://drive.google.com/drive/folders/1WdGjuCmdoDl_Zn4LPImHt_eS3vNH_4Fn?usp=sharing

How to Use
Download the PBIX file from this repository
Open it using Power BI Desktop
Use slicers such as date range and service type to explore the data
Navigate between pages using buttons
