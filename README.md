# Gunjan Gohatre — Data Analytics Portfolio

**B.E. Information Technology, Sipna College of Engineering \& Technology (2027) · Aspiring Data Analyst / Business Analyst**

**I'm an aspiring Data Analyst passionate about transforming raw data into meaningful insights and business decisions. I've worked on hands-on analytics projects involving large transactional datasets, data cleaning, exploratory data analysis, SQL, Python, and interactive dashboards. My projects include \*\*Commerce360\*\*, an end-to-end retail analytics platform built on 1M+ transaction records, featuring customer analytics, business KPIs, advanced SQL, and an interactive Streamlit dashboard.**

**I'm continuously developing my skills in data analytics, business intelligence, and data-driven problem-solving while building practical projects that demonstrate real-world analytical thinking.**



**📫 GitHub: gohatre-gunjan**



**Tools: Python (pandas, NumPy, matplotlib, scikit-learn) · SQL · Excel · Power BI · Streamlit · Tableau · Jupyter Notebook · PostgreSQL · Git \& GitHub**⭐ Featured projects

### [E-Commerce Customer Segmentation, Churn \& CLV](./04-ecommerce-customer-segmentation) — Python · [SQL companion](./09-sql-customer-revenue-analysis)

> \*\*Which customers are most valuable, which are at risk, and where should retention spend go?\*\*

* A value × risk targeting matrix isolates a **$98k-average-CLV "VIP Win-Back" group** of 12,352 customers from an $18k group that only warrants automated outreach — a \~5.5× gap that should drive budget allocation.
* The churn model scores AUC ≈ 1.00 with recency features but **0.489 (random) without them**, so the recommendation is simple inactivity alerts, not a complex model.
* In SQL: the **top 20% of customers generate 48.9% of revenue**, and 534 recently lapsed high-value customers make up the first win-back list.

<img src="./04-ecommerce-customer-segmentation/images/10\_targeting\_matrix.png" width="620" alt="Customer targeting matrix: predicted churn risk by predicted CLV">

### [Luxury Fashion Market \& Trend Analysis](./08-luxury-fashion-trends) — Python · NLP

> \*\*What does product-description language reveal about which luxury items command a premium?\*\*

* "Quiet luxury" shows up in the data: logo-mentioning items are **cheaper** on average ($450 vs. $627), while cashmere-mentioning items are far **more expensive** ($1,050 vs. $590).
* Sustainability language is associated with **lower** prices ($425 vs. $625 median), not a premium.
* A TF-IDF + logistic regression model predicts premium-for-category pricing from description text alone with **AUC 0.861** across 43,508 listings.

<img src="./08-luxury-fashion-trends/images/02\_brand\_positioning\_map.png" width="620" alt="Brand positioning map: assortment depth by median price">

### [Sony — Financial Forecast, Three-Statement Model \& DCF Valuation](./10-sony-financial-model-dcf-valuation) — Excel · Python · [stock analysis companion](./06-sony-stock-technical-analysis)

> \*\*What is Sony worth on its own cash flows, and how does that compare with the market price?\*\*

* A linked Excel model (1,840 live formulas) built from Sony's SEC filing: segment revenue forecast → income statement, balance sheet and cash flow → DCF, in three scenarios.
* Base-case value is **¥3,578 per share, 7% below the ¥3,843 market price**; scenarios span ¥2,730 to ¥4,504.
* The discount rate matters more than the forecast: one point of WACC moves the value by 13–18%, and 75% of enterprise value is terminal value.
* Companion stock analysis: an SMA crossover strategy matches buy \& hold on **Sharpe ratio (0.67 vs. 0.68)** and ARIMA adds no edge over a naive forecast.

<img src="./10-sony-financial-model-dcf-valuation/images/02\_valuation\_by\_scenario.png" width="620" alt="Sony DCF value per share by scenario against the market price">

\---

## 📊 All projects

|#|Project|Question|Headline finding|Methods|
|-|-|-|-|-|
|1|[HR Employee Attrition](./01-hr-employee-attrition)|Who is leaving, and why?|Overtime employees leave at **30.5% vs. 10.4%** — nearly 3× — and Sales Reps on overtime hit 66.7%|Segmentation, EDA|
|2|[Netflix Content Trends](./02-netflix-content-trends)|How has the content strategy shifted?|From 2018 to 2021, TV show additions grew **23%** while movie additions fell **20%**|Text wrangling, trend analysis|
|3|[California Home Price Prediction](./03-california-home-price-prediction)|Can demographics and geography predict home value?|Neural network beats OLS (**R² 0.68 vs. 0.62**); inland location cuts expected value by \~50%|OLS, neural network, VIF, diagnostics|
|4|[E-Commerce Segmentation, Churn \& CLV](./04-ecommerce-customer-segmentation)|Where should retention spend go?|**$98k vs. $18k** average CLV between win-back groups|K-Means, Random Forest, regression|
|5|[Online Food Delivery Behavior](./05-online-food-delivery-analysis)|Who orders, and can it be predicted?|Single respondents order at **85.4% vs. 61.1%** for married; income alone misleads|Crosstabs, classification|
|6|[Sony Stock Technical Analysis](./06-sony-stock-technical-analysis)|Do indicators beat buy \& hold?|Same Sharpe ratio (**0.67 vs. 0.68**); ARIMA ties a naive forecast|Technical indicators, ARIMA, backtesting|
|7|[Red Wine Quality](./07-red-wine-quality)|What makes a wine "good"?|Logistic regression (**AUC 0.876**) beats a tuned decision tree and a random forest|Classification, `GridSearchCV`, ROC/AUC|
|8|[Luxury Fashion Trends](./08-luxury-fashion-trends)|What language signals a premium price?|Description text alone predicts premium pricing at **AUC 0.861**|TF-IDF, classification|
|9|[Customer Revenue \& Retention in SQL](./09-sql-customer-revenue-analysis)|Where does revenue come from, and who is worth winning back?|Top 20% of customers generate **48.9%** of revenue; churn is \~30% in every spend decile|SQL: CTEs, window functions, joins|
|10|[Sony Financial Model \& DCF Valuation](./10-sony-financial-model-dcf-valuation)|What is Sony worth on its own cash flows?|Base-case DCF value of **¥3,578 per share**, 7% below the market price|Excel three-statement model, revenue forecast, DCF, scenarios|

Each project folder contains a `README.md` (business question, approach, findings, recommendations), the full executed work (`analysis.ipynb`, `.sql` files for project 9, or the Excel model and scripts for project 10), and the exported charts or query results.

## 🚀 Run a project locally

&#x20;Run the Project Locally



```bash

git clone https://github.com/gohatre-gunjan/data-analyst-portfolio.git

cd data-analyst-portfolio

pip install -r requirements.txt

```



Data is included in the respective project folders, allowing most notebooks to run locally. Some projects may require additional setup or runtime data fetching; refer to the individual project's README for instructions.



\*\*Author:\*\* Gunjan Gohatre  

\*\*GitHub:\*\* https://github.com/gohatre-gunjan

