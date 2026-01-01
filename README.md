# HealthKart Strategic User Growth Analysis

## 📌 Project Overview
[cite_start]This repository contains a **Strategic User Growth Accounting** analysis for HealthKart, completed as part of the Product Internship Round 1 Assignment[cite: 63]. [cite_start]The project evaluates the business's growth trajectory using Weekly Active User (WAU) data, identifies key drivers of growth and churn, and provides data-backed recommendations for future strategy[cite: 1].

## 📂 Repository Structure
* **`Analysis and Visulization.ipynb`**: Jupyter Notebook containing the Python code for data processing, growth accounting calculations (New, Churned, Resurrected, Retained), and visualization [snippet_1].
* [cite_start]**`User Growth Analysis .pdf`**: A comprehensive business report summarizing the trajectory assessment, key drivers, and strategic recommendations[cite: 1].
* **`Active Users Data...`**: The raw datasets used for the analysis, containing unique device IDs for weekly active users [snippet_1].
* [cite_start]**`Product Internship Assigment Healthkart.pdf`**: The original assignment prompt and context[cite: 63].

## 📊 Methodology
[cite_start]The analysis utilizes the **Growth Accounting Framework** to segment the user base week-over-week into four core buckets[cite: 54]:
1.  **New Users**: First-time active users.
2.  **Retained Users**: Users active in the current and previous week.
3.  **Churned Users**: Users active last week but inactive this week.
4.  **Resurrected Users**: Users active previously, inactive for a period, and returned this week.

**Key Metric:**
* [cite_start]**Quick Ratio**: Measures growth efficiency by comparing inflows (New + Resurrected) to outflows (Churned)[cite: 3].

## 🧠 Key Insights & Findings
Based on the analysis of 56 weeks of WAU data:
* **Trajectory**: The business has matured from early volatility to a stable trajectory with an average Quick Ratio of **1.06**. [cite_start]However, growth recently plateaued, with the Quick Ratio dipping to **0.89 in W56**, signaling a net contraction[cite: 1, 3].
* [cite_start]**Retention Maturity**: Weekly Retention Rate structurally improved from **53% in W2 to ~73% in W56**, indicating significantly increased product stickiness[cite: 5].
* **Shift in Growth Engine**: The primary driver of inflows has shifted from Acquisition to Resurrection. [cite_start]In W56, **Resurrected Users (473) outnumbered New Users (437)** for the first time[cite: 7].
* [cite_start]**Churn Volume**: Despite improving rates, absolute churn remains high at approximately **1,000 users/week**, neutralizing new user acquisition efforts[cite: 9].

## 🚀 Recommendations
* [cite_start]**Focus on Resurrection**: With a dormant pool of ~28,000 users, reactivating just **2%** (560 users) would exceed current weekly new user acquisition[cite: 12, 13].
* [cite_start]**"Dormant Hero" Campaigns**: Leverage the "HK Cash" expiry mechanism to target users who have been inactive for more than 4 weeks[cite: 14].

## 🛠️ Tech Stack & How to Run
This project uses **Python** for data analysis.
* **Libraries**: `pandas`, `numpy`, `matplotlib` [snippet_1].

**Steps to Reproduce:**
1.  Clone the repository.
2.  Install dependencies: `pip install pandas matplotlib numpy openpyxl`.
3.  Open `Analysis and Visulization.ipynb` in Jupyter Notebook/Lab.
4.  Run all cells to generate the growth accounting metrics and visualizations.
