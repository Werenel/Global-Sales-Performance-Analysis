# 📊 Global Sales Performance Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-2b5b84.svg)
![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4c72b0.svg)
![Plotly](https://img.shields.io/badge/Plotly-Interactive_Plots-3f4f75.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 📌 Project Overview
This project focuses on the Exploratory Data Analysis (EDA) of a global retail company that operates across 45 unique countries. By cleaning, merging, and analyzing a multi-table dataset, this project uncovers actionable business insights related to profitability, regional performance, logistics efficiency, and purchasing seasonality. 

**Note on Data Quality:** Through the implementation of professional data imputation strategies (using median values and "Unknown" placeholders) rather than outright deleting incomplete records, this analysis successfully retained critical financial data, capturing over $100M in net profit that would have otherwise been excluded from the raw aggregation.

## 🎯 Business Questions Addressed
* **Financial Performance:** What are the global KPIs (Total Revenue, Operational Cost, Net Profit)? Which product categories drive the most profit?
* **Sales Channels:** What is the revenue share distribution between online and offline sales?
* **Geographical Insights:** Which countries and regions are the most profitable, and where is the company's footprint largest?
* **Logistics Analysis:** How does shipping time vary by region and product category? Is there a correlation between shipping duration and overall profitability?
* **Temporal Dynamics & Seasonality:** How do sales trend over time? What are the peak purchasing days?

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:** 
  * `pandas` & `numpy` (Data manipulation, merging, feature engineering)
  * `matplotlib` & `seaborn` (Static data visualization)
  * `plotly.express` (Interactive geographical and 3D mapping)

## 🚀 Key Findings
* **Massive Financial Scale:** The company generated over $1.7 Billion in Total Revenue and approximately $501 Million in Net Profit, maintaining a highly lucrative overall profit margin of ~29.4%.
* **Perfect Omnichannel Balance:** The revenue split between Offline and Online channels is almost perfectly symmetrical, indicating that neither channel cannibalizes the other.
* **Regional & Product Leaders:** Europe stands out as the highest-performing region. Across all geographies, high-margin items consistently dominate the profit charts, driving the bottom line far more effectively than low-margin, high-volume items.
* **Data Integrity Anomaly (Critical Insight):** The logistics analysis revealed that average shipping times uniformly hovered around ~25 days across all categories (including perishables), with no logical drop in profit even at 50 days. This uniform mathematical distribution strongly indicates that the shipping dates in this dataset are synthetically generated artifacts rather than real-world logistical data.
* **Temporal Stability:** Order volume is uniformly distributed across all days of the week and maintains a massive baseline volume monthly, suggesting a steady, continuous global demand rather than impulse-driven seasonal peaks.

## 💼 Strategic Recommendations
* **Profit-Driven Marketing:** Reallocate a larger portion of the marketing budget toward products that historically provide the highest net profit per unit (e.g., Cosmetics, Office Supplies) and scale back ad spend on low-margin categories.
* **Pricing Optimization (A/B Testing):** Conduct price elasticity tests for high-volume but lower-margin items. A slight price increase could significantly boost the profit margin without negatively impacting the steady demand.
* **Lean Inventory Management:** Given the uniform distribution of order volume throughout the week and the absence of extreme seasonal peaks, the business can safely adopt a lean inventory model to reduce warehouse storage and operational costs.

## 💻 How to View the Project
1. Open the [`Global_Sales_Analysis.ipynb`](https://github.com/Werenel/Global-Sales-Performance-Analysis/blob/main/Global_Sales_Performance_Analysis.ipynb) file directly in this repository.
2. For the best experience (especially to interact with the Plotly visualizations), open the notebook in **Google Colab** by clicking the "Open in Colab" badge or downloading the `.ipynb` file and running it locally.
