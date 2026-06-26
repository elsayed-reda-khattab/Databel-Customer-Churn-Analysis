# Databel Telecom Customer Churn Analysis

## 📊 Dashboard Preview
<img width="1039" height="508" alt="Dashboard Lec Databel" src="https://github.com/user-attachments/assets/c98894ec-6fcc-408e-bcc3-6fb370094d51" />

## 📌 Project Overview
This project features an interactive Power BI dashboard designed to analyze and visualize customer churn for **Databel**, a telecom company. The primary goal is to discover the underlying patterns driving customer attrition, identify high-risk segments, and provide actionable, data-driven insights to help the retention team minimize churn and optimize revenue.

---

## 📊 Key Metrics & KPI Highlights
Based on the analyzed dataset of **6,687 customers**, here are the foundational metrics discovered:
* **Total Customers:** 6,687
* **Churned Customers:** 1,796
* **Overall Churn Rate:** 26.86%
* **Total Charges:** $7M
* **Average Monthly Charge:** $31

---

## 🔍 Deep-Dive Insights & Findings

### 1. Primary Drivers of Churn (Top Reasons & Categories)
* **The Competitor Threat:** Competitor-related issues are the leading cause of customer loss, accounting for **805 churned customers**. Specifically, competitors making better offers or providing better devices are the top two individual reasons.
* **Service & Experience:** "Attitude of support person" and general "Dissatisfaction" follow closely as major qualitative drivers, highlighting a need for improved customer service training.

### 2. Behavioral Patterns
* **Customer Service Calls:** There is a critical threshold here. The churn rate skyrockets exponentially as customer service calls increase. Once a customer reaches **4 or more calls, the churn rate hits a staggering 100%**, signaling severe unresolved issues.
* **Contract Dynamics:** Customers on **Month-to-Month contracts** have an alarming churn rate (around 45%-47% across genders), whereas customers tied to One-Year or Two-Year contracts remain highly loyal (churn drops below 13%).
* **Age Demographics:** There is a clear upward trend in churn as customer age increases. Senior age groups show significantly higher churn rates (reaching over 35% for older segments) compared to younger cohorts.

---

## 🛠️ Tech Stack & Tools Used
* **Business Intelligence:** Power BI Desktop
* **Data Transformation:** Power Query (Data cleaning, handling missing values, and data profiling)
* **Analytical Calculations:** DAX (Data Analysis Expressions) for dynamic KPIs and custom calculations

---

## 📈 Dashboard Features
* **Interactive Slicers:** Dynamic filtering by **State**, **Gender**, and **Group** to inspect specific cohorts easily.
* **Advanced Visualizations:** A balanced mix of Treemaps (for category breakdowns), Line & Gauge charts (for rates and trends), and Map visuals (for geographical insights).
* **Reset Filter Button:** Equipped with a bookmark-linked button to instantly clear all applied filters for seamless UX.

---

### 💡 Suggested Action Items for Databel:
* **Competitor Counter-Strategy:** Launch targeted retention campaigns or matching offers for customers identified in states with high competitor churn.
* **Customer Service Alert System:** Create an early-warning workflow to flag accounts as soon as they log their 3rd customer service call.
* **Contract Incentives:** Incentivize Month-to-Month contract holders to transition into long-term plans through small loyalty discounts.
