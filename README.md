# 📊 Global Sales Performance Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-2b5b84.svg)
![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4c72b0.svg)
![Plotly](https://img.shields.io/badge/Plotly-Interactive_Plots-3f4f75.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 📌 Project Overview
This project focuses on the Exploratory Data Analysis (EDA) of a global retail company that operates both through physical stores and online channels. By cleaning, merging, and analyzing a multi-table dataset, this project uncovers actionable business insights related to profitability, regional performance, logistics efficiency, and purchasing seasonality.

## 🎯 Business Questions Addressed
* **Financial Performance:** What are the global KPIs (Total Revenue, Operational Cost, Net Profit)? Which product categories drive the most profit?
* **Sales Channels:** What is the revenue share distribution between online and offline sales?
* **Geographical Insights:** Which countries and regions are the most profitable, and where is the company's footprint largest?
* **Logistics Analysis:** How does shipping time vary by region and product category? Is there a correlation between shipping duration and overall profitability?
* **Temporal Dynamics & Seasonality:** How do sales trend over time? What are the peak purchasing days for specific regions?

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:** 
  * `pandas` & `numpy` (Data manipulation, merging, feature engineering)
  * `matplotlib` & `seaborn` (Static data visualization)
  * `plotly.express` (Interactive geographical and 3D mapping)

## 📂 Dataset Structure
The analysis is based on three relational tables:
1. `events.csv`: Historical sales transactions (Order dates, units sold, prices, channels).
2. `products.csv`: Product directory (Categories and unique IDs).
3. `countries.csv`: Geographical mapping (Country codes, regions, sub-regions).

## 🚀 Key Steps Performed
1. **Data Cleaning & Integration:** Merged three separate CSV files using standard join keys (`Product ID`, `Country Code`). Handled redundant columns and renamed variables for better readability.
2. **Feature Engineering:** Calculated core financial metrics (`Total Revenue`, `Total Cost`, `Total Profit`) and time-based metrics (`Shipping Days`, `Order Day of the Week`).
3. **Data Visualization:** Built a comprehensive dashboard using a grid of subplots (`matplotlib.pyplot.subplots`) to visualize categorical and geographical profitability.
4. **Advanced Analytics:** Applied data normalization techniques to create a Heatmap, evaluating the share of regional weekly revenue by day to uncover B2B vs. B2C purchasing patterns.

## 💡 Key Findings
* The **Asia region** demonstrates a strong mid-week purchasing peak (Wednesday), which sharply drops over the weekend, indicating a dominant B2B operational model.
* The **European market** shows a highly stable purchasing pattern throughout the entire week, suggesting a mature B2C consumer base.
* Shipping durations vary significantly by geography, highlighting potential areas for supply chain optimization in the bottom-performing regions. 
*(For a full breakdown of insights, please refer to the markdown blocks within the notebook).*

## 💻 How to View the Project
1. Open the [`Global_Sales_Analysis.ipynb`]([link_to_your_notebook_here](https://github.com/Werenel/Global-Sales-Performance-Analysis/blob/main/Global_Sales_Performance_Analysis.ipynb)) file directly in this repository.
2. For the best experience (especially to interact with the Plotly visualizations), open the notebook in **Google Colab** by clicking the "Open in Colab" badge (if configured) or downloading the `.ipynb` file and running it locally.
