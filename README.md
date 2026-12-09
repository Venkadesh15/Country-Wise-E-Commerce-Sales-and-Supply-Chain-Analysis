<div align="center">

# 🌍 Country-Wise E-Commerce Sales & Supply Chain Analysis

**An end-to-end analytics project that turns 180K+ global order records into insights on sales, customers, product demand and delivery performance, using Python, Plotly and Power BI.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-15%20Interactive%20Charts-3F4F75?logo=plotly&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Data%20Hosting-181717?logo=github&logoColor=white)

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Metrics & Findings](#-key-metrics--findings)
- [Dashboard Pages & Interactivity](#️-dashboard-pages--interactivity)
- [Languages & Tools](#-languages--tools)
- [Tools & Workflow](#️-tools--workflow)
- [Data Cleaning & Feature Engineering](#-data-cleaning--feature-engineering)
- [Recommendations](#-recommendations)
- [Limitations & Future Improvements](#️-limitations--future-improvements)
- [Data Source](#-data-source)

---

## 📌 Project Overview

This project cleans, transforms, analyzes and visualizes the **DataCo Smart Supply Chain** dataset (2015–2018), covering **180,519 order records** shipped to **164 destination countries**. The goal is to show the full analytics workflow, from raw CSV to interactive reporting, and to support better decisions on logistics, marketing and inventory planning.

### ❓ Business Questions

| Area | Question |
|---|---|
| 💰 **Sales & Profit** | Which countries and markets drive net sales and profit, and how have sales trended over time? |
| 🚚 **Delivery Performance** | How often are orders late, how do scheduled and actual lead times compare, and which shipping modes are the bottleneck? |
| 🧠 **Customer Behavior** | What do segments, payment preferences, repeat ordering and discounts look like by country? |
| 📦 **Product Demand** | Which product categories sell most in each country, to guide inventory and warehouse allocation? |
| ✅ **Action** | What practical recommendations follow to improve revenue, profitability and delivery reliability? |

---

## 📊 Key Metrics & Findings

### Headline KPIs

| 👥 Customers | 🛒 Orders | 💵 Net Sales | 📈 Profit | 📦 Units Sold | 🎯 Profit Margin |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **20,652** | **180,519** | **$33.05M** | **$3.97M** | **384,079** | **~12%** |

Other report KPIs: **8.74** orders per customer · **$183.11** average order value · about **10%** average discount · **3.50** days average actual shipping time.

### 🌐 Sales & Markets

- **Europe** ($9.77M, 29.55%) and **LATAM** ($9.24M, 27.94%) are the largest markets by net sales, together about 57% of the total. They are followed by Pacific Asia ($7.43M), USCA ($4.55M) and Africa ($2.06M).
- By country, the **United States** leads ($4.39M), followed by **France** ($2.59M) and **Mexico** ($2.37M). Germany ($1.86M) and Australia ($1.52M) complete the top five.
- Profit margin across the top 10 countries ranges from about **10.5% (Germany)** to **13.0% (Brazil)**.

### 🚚 Delivery Performance

- Roughly **55% of orders are marked late** in the delivery-status analysis. The rest are shipped in advance (23.04%), on time (17.84%) or canceled (about 4.3%).
- Late delivery is a **system-wide issue, not country-specific**. In every top-15 country, late orders make up 52.9–56.3% of the total.
- **Shipping mode is the main driver.** Faster-promised modes are late far more often:

| Shipping Mode | Late Rate (Power BI, overall) |
|---|:---:|
| First Class | ~100% |
| Second Class | ~80% |
| Same Day | ~48% |
| Standard Class | ~40% |

> [!NOTE]
> **Two late-delivery figures appear in this project because they use different definitions.**
>
> - **≈ 54.83%** is the share of orders whose **`delivery_status` is "Late delivery"** (the delivery-status analysis).
> - **≈ 57%** is the Power BI **`Late Delivery %`** measure, `AVERAGE(is_delayed)`, which is the share of orders where **actual shipping days exceed scheduled shipping days** (`shipping_delay_days > 0`). The Plotly late-rate map (chart 1.1) uses the same engineered flag.
>
> Both point to the same conclusion, that more than half of orders arrive later than promised, but they are different measures and should not be compared as if they were one metric.

### 🧠 Customer Behavior

- **Consumer** customers place about **52%** of orders in the top 10 countries, ahead of Corporate (30%) and Home Office (18%).
- **Debit** is the most-used payment method (38.39%), followed by Transfer (27.63%), Payment (23.11%) and Cash (10.87%).
- Discounts are nearly uniform across the top 15 countries (about 10.07–10.31%), while a few small markets (e.g., Bahrain, South Sudan, Djibouti) receive 13–15%.

### 📦 Product Demand

- **Cleats**, **Women's Apparel** and **Indoor/Outdoor Games** are the leading categories. Cleats is the top-demand category in all top-12 countries.

---

## 🖥️ Dashboard Pages & Interactivity

The Power BI report has **three pages** built on a single cleaned table (`DataCo_Cleaned`) with DAX measures for the KPI cards.

<!-- 📸 PLACEHOLDER: Add dashboard screenshots here once available, e.g. ![Dashboard 1](path/to/your-image.png) -->
<!-- 🔗 PLACEHOLDER: Add a link to the published Power BI report or a PDF export here, if you have one. -->

| Page | Focus | What's on it |
|---|---|---|
| **1️⃣ Global Delivery & Supply Chain Performance** | Delivery reliability | KPI cards (Total Orders, Avg Delay Days, Avg Actual Days, Cancel %, Late Delivery %), late delivery % by country, delivery status mix (donut), global late-rate filled map, country × shipping mode matrix |
| **2️⃣ Customer Behavior & Purchase Insights** | Who buys and how | KPI cards (Unique Customers, Orders per Customer, Avg Order Value, Avg Discount %, Total Orders), orders by segment, payment method share (donut), average discount by country, loyalty vs order value (scatter) |
| **3️⃣ Product Demand, Sales & Profitability** | Revenue and margin | KPI cards (Total Net Sales, Total Profit, Profit Margin %, Units Sold, Total Orders), net sales vs profit, sales by market (donut), yearly net sales trend (line), Market → Country treemap with drill-down |

**🎛️ Interactivity**

- **Slicers:** `order_year` on all pages, plus `customer_segment` and `market` on Pages 2 and 3.
- **Cross-filtering** between visuals on each page.
- **Drill-down** in the Market → Country treemap.

**🐍 Python / Plotly analysis: 15 interactive charts**

| Theme | Charts |
|---|---|
| 🚚 **Delivery** (5) | Late-rate world map · scheduled vs actual lead time (dumbbell) · delivery status mix (100% stacked bar) · delay spread and outliers (box plot) · late rate by country × shipping mode (heatmap) |
| 🧠 **Customer** (5) | Segment order volume (clustered bar) · payment preferences (heatmap) · repeat frequency vs order value (bubble scatter) · average discount rate (lollipop) · spend distribution (violin) |
| 📦 **Product & Sales** (5) | Net sales world map · category demand by country (heatmap) · net sales vs profit (grouped bar) · yearly net sales trend (multi-line) · Market → Country → Category treemap |

---

## 🧰 Languages & Tools

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter%20Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

</div>

| Category | Details |
|---|---|
| 🐍 **Language** | Python (Pandas, NumPy, Plotly, deep-translator) |
| 📓 **Notebook** | Jupyter-format notebook run in Google Colab |
| ⚡ **BI & Query** | Power BI, Power Query, DAX |
| 📗 **Spreadsheet** | Excel (CSV inspection and pivot-table summaries) |
| 🐙 **Hosting** | GitHub (raw and cleaned datasets) |

---

## 🛠️ Tools & Workflow

| Tool | Used for |
|---|---|
| 🐍 **Python (Google Colab)** with **Pandas** and **NumPy** | Data cleaning, translation, feature engineering, exploratory analysis |
| 📈 **Plotly** | 15 interactive charts |
| 📗 **Excel** | Inspecting the raw and cleaned CSV files and pivot-table summaries |
| ⚡ **Power BI** with **Power Query** and **DAX** | Data loading, modeling, KPI measures, three-page interactive report |
| 🐙 **GitHub** | Hosting the raw and cleaned datasets so the notebook and Power BI can load them from a URL |

**Workflow**

1. **Load** the raw DataCo CSV in Google Colab (`read_csv`, ISO-8859-1 encoding).
2. **Clean and standardize** the data, then **engineer 12 new features**.
3. **Export** the result as `DataCo_Cleaned.csv`.
4. **Explore** the cleaned data with 15 interactive Plotly charts.
5. **Load** the cleaned file into Power BI through the Web connector (Power Query).
6. **Build** DAX measures and the three-page dashboard.

---

## 🧹 Data Cleaning & Feature Engineering

| Metric | Before Cleaning | After Cleaning |
|---|:---:|:---:|
| Rows | 180,519 | 180,519 |
| Columns | 53 | 51 (includes 12 engineered features) |
| Duplicate rows | 0 | 0 |
| Remaining missing values | n/a | 91,607 |

**Cleaning steps**

- Dropped **13 columns**: masked personal data (email, password, names, street), product image, description and status, and duplicate-value columns.
- Standardized column names to `snake_case`, trimmed whitespace and formatted ID fields as text.
- Dropped `order_zipcode` (more than 80% missing) and filled missing `customer_zipcode` with `'Unknown'`.
- Repaired corrupted `########` shipping dates (order date + actual shipping days).
- Converted Spanish country names to English with a dictionary covering all 164 countries, and translated **1,089 state names** and **3,597 city names** with `deep-translator`.

**12 engineered features**

| Group | Features |
|---|---|
| 🕒 Temporal | `order_year`, `order_month`, `order_month_name`, `order_day_of_week`, `order_hour` |
| 🚚 Delivery | `shipping_delay_days` (actual − scheduled), `is_delayed` (1 if delay > 0) |
| 💰 Financial | `net_sales` (sales − discount), `profit_margin_pct`, `is_loss_order` |
| 🔄 Transformed | `log_sales` (log(1 + sales)), `shipping_mode_tier` (Standard 1, Second 2, First 3, Same Day 4) |

---

## 💡 Recommendations

1. **Fix shipping promises.** Reset promised lead times or improve carrier performance for First Class and Second Class, and steer non-urgent orders to Standard Class.
2. **Stock where demand is.** Prioritize Cleats, Women's Apparel and Indoor/Outdoor Games in the warehouses serving the US, France and Mexico.
3. **Review margins.** Examine discounts, product mix and shipping costs in lower-margin markets such as Germany and Australia.
4. **Keep payments simple.** Keep debit as the main checkout option, and monitor transfer payments (flagged as higher-risk in the project notes).
5. **Tailor customer offers.** Use loyalty offers in high-repeat markets (e.g., the US) and premium offers in high-order-value markets (e.g., Belgium, Sweden, the UK).

---

## ⚠️ Limitations & Future Improvements

**Limitations**

- 📅 **2018 is a partial year.** The drop in the 2018 sales trend reflects incomplete coverage, not a real decline.
- 🔮 **No forecasting model was built.** Statements about future delivery or sales patterns are indicative expectations from observed patterns, not model predictions.
- 🧱 **Single flat table.** The Power BI report uses one flat table (`DataCo_Cleaned`) with no fact/dimension separation.
- 🔎 **Top-N subsets.** Many Plotly charts show only the top 6, 8, 10, 12 or 15 countries by order volume or net sales, so smaller markets are not shown in those charts.
- 📉 **Small-country rates.** Late-delivery rates for low-volume countries can reach 100% and should be read with the order counts in mind.
- 🌐 **Automated translation.** State and city names were translated automatically.

**Future improvements**

- Rebuild the model as a **star schema** (an orders fact table with customer, product, geography and date dimensions).
- Add a **predictive model** (e.g., late-delivery risk or sales forecasting) as a clearly separate next step.
- Extend the analysis if more complete 2018 data becomes available.

---

## 📚 Data Source

- **Dataset:** [DataCo Smart Supply Chain for Big Data Analysis (Mendeley Data)](https://data.mendeley.com/datasets/8gx2fvg2k6/5), covering 2015–2018.
- **Raw data:** 180,519 rows × 53 columns.
- **Repository:** [Venkadesh15/Country-Wise-E-Commerce-Sales-and-Supply-Chain-Analysis](https://github.com/Venkadesh15/Country-Wise-E-Commerce-Sales-and-Supply-Chain-Analysis) hosts the raw and cleaned CSV files.

<!-- 📝 PLACEHOLDER (optional): Add notebook link, license, and author/contact links here. -->

---

<div align="center">

⭐ If you found this project useful, consider giving the repository a star.

</div>
