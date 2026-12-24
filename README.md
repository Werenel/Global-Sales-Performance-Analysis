# 🌍 Global Sales Performance Analysis

**Which products and markets generate profit, and can the data be trusted for business decisions?**

📓 **[Open the notebook](Global_Sales_Performance_Analysis.ipynb)**

🛠 **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn) · Google Colab

## 📌 Summary

| Metric | Value |
|---|---|
| 📦 Orders | 1,330 |
| 📅 Period | Jan 2010 – Jul 2017 |
| 🗺 Countries | 45 |
| 💰 Revenue | $1.70B |
| 📈 Profit (revenue minus unit costs) | $501.8M (29.4% margin) |

## 🔍 Key findings

1. 🏆 **Three categories lead on profit:** Cosmetics, Office Supplies and Household.
2. 🌍 **Europe generates most of the profit.** Asia is the only other region in the data and is far smaller.
3. 🛒 **Online and offline sales are almost equal:** 48.7% and 51.3% of revenue.
4. ⚠️ **The shipping data does not look real.** Average shipping time is 21–27 days in every category, including fresh food, and profit shows no drop even at 50 days. The dates were most likely generated artificially.

## 💡 What this means

Because of finding 4, I treat this project as a demonstration of data cleaning and data quality checks. Its numbers should not be used for real logistics or inventory decisions.

With real company data, my next steps would be:

- check whether the profit ranking of categories holds within each country;
- test small price changes on high-volume, low-margin products;
- compare shipping dates with warehouse records.

## 🧹 Data preparation

- Joined three tables: orders, products and countries.
- Kept the 82 orders (6.2%) without a country code and marked them as `Unknown`. They count in the totals but not in the regional charts.
- Filled two missing `Units Sold` values with the median.
- Standardized text in the sales channel column.
- Checked for duplicates, negative values and shipping dates earlier than order dates. None were found.

---
👤 **Bohdan Chopovskyi** · [LinkedIn](https://www.linkedin.com/in/bohdan-chopovskyi-2b678242b) · [Tableau Public](https://public.tableau.com/app/profile/bohdan.chopovskyi/vizzes)
