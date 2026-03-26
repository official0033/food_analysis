# Food Delivery Operations Analysis

- Analysis of food delivery data to identify high-revenue restaurants, delivery efficiency across cities, and the statistical significance of payment methods.

## Tools
- Python . SQLite . Matplotlib . Seaborn . Pandas . Scipy

## Extentions
python . Jupyter Notebook

## Key Findings
- Top Restaurants: Tandoor Nights leads with a total revenue of ₹25,149.86, followed by Dosa Corner (₹22,355.55).
- Delivery Logistics: Cities like Pune (46.7 min) and Hyderabad (45.8 min) were identified as having average delivery times exceeding 40 minutes.
- Cuisine Leaders: Dragon Palace was ranked #1 for Chinese cuisine, and Pasta Palace #1 for Italian.(Using SQL Window Functions)
- Statistical Insight: A T-test was performed to compare order_value between UPI and Cash payments, resulting in a P-value of 0.6499, indicating the difference is likely due to random chance.

## How to run
- Install the required modules: pip install pandas numpy matplotlib seaborn scipy.
- Ensure the raw data is located at ../data/raw/food_orders.csv.
- Open 01_sql_analysis.ipynb and run all cells to create the food_orders.db SQLite database.
- Open 02_statistics.ipynb to view the Exploratory Data Analysis (EDA) and hypothesis testing results.