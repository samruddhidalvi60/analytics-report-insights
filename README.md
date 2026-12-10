# analytics-report-insights
analytics-report-insights

Superstore Sales, Profitability and Discount Strategy
A business analytics project that explains where a US retailer makes money, where it loses it, and what management should change.

Business problem
Superstore generated $2,297,201 in sales but only $286,397 in profit between 2014 and 2017. Revenue was growing, yet 18.7% of order lines lost money. This project identifies the commercial drivers of that gap and turns them into an action plan for managers.

Key findings
Finding	Evidence
Discounting destroys margin	Spearman r = -0.54; 100% of lines above 40% discount lost money
The discount cliff is at 20%	Loss rate rises from 13.8% (1–20%) to 90.2% (21–40%)
Furniture dilutes profit	2.5% margin versus about 17% in Technology and Office Supplies
Central over-discounts	24.0% average discount versus 10.9% in West
Losses are concentrated	Lines above 20% discount with negative profit lost $138,515
Forecast is useful but overconfident	17.3% MAPE; 80% range covered only 58% of held-out months
Recommendations
Cap discretionary discounts at 20% and require approval above it.

Reprice, renegotiate or delist Tables, Bookcases and Supplies.

Audit Central region pricing exceptions.

Grow Technology and Office Supplies while protecting margin.

Launch a monthly forecast and discount-exception review.

Protect the top 20% of customers, who generate 81% of profit.


Project structure
text
analytics-report-insights/

├── data/

│   └── superstore_clean.csv

├── notebooks/

│   ├── 01_cleaning_eda.ipynb

│   ├── 02_statistics.ipynb

│   └── 03_forecast_impact.ipynb

├── images/

│   ├── 01_yearly.png ... 14_forecast_future.png

│   └── 15_dashboard.png

├── powerbi/

│   └── superstore_dashboard.pbix

├── report/

│   └── Superstore_Sales_Profit_Report.docx

├── README.md

├── requirements.txt


Methods
Data cleaning, feature engineering and exploratory analysis in pandas.

Bootstrap confidence interval for the profit margin.

Spearman correlation, Welch t-test, Mann-Whitney U, Kruskal-Wallis and chi-square tests.

Effect sizes: Cohen's d, epsilon squared and Cramér's V.

Robustness checks across every region, segment and category.

Fairness review of discount application by segment and region.

Held-out 12-month forecast comparing naive, seasonal naive and trend-plus-seasonality regression.

Calibration test of an 80% prediction interval.

Power BI dashboard for management review.

How to run
bash
git clone https://github.com/your-username/analytics-report-insights.git
cd analytics-report-insights
pip install -r requirements.txt
jupyter notebook
Run the notebooks in order from the notebooks/ folder. The cleaning notebook expects data/superstore.csv with encoding="latin1" and writes data/superstore_clean.csv.

Dashboard
Open powerbi/superstore_dashboard.pbix in Power BI Desktop. The dashboard includes four KPI cards, Year/Region/Segment slicers, a monthly sales trend, category and sub-category profit charts, discount-band economics and regional margin.

Report
The full management report is in report/Superstore_Sales_Profit_Report.docx. It contains the executive summary, 14 charts, statistical validation, fairness checks, forecast reliability, recommendations and a 30/60/90-day plan.

Data source
Sample Superstore dataset (public Tableau sample data), 9,994 order lines, January 2014 to December 2017.

Author
Samruddhi Satish Dalvi 


License
This project is for educational and portfolio purposes. The dataset is publicly available sample data.
