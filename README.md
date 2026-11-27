# Maven Roasters Coffee Shop Sales Analysis

Exploratory data analysis of ~149,000 transactions from Maven Roasters, a fictional coffee shop chain with three
New York City locations (January–June 2023). The goal is to understand when customers buy, what they buy, and which
stores and products drive revenue.

Built with **Python**, **pandas**, **Matplotlib**, **Seaborn** and **SciPy** in a Jupyter notebook.

## Key Findings

- **Steady growth:** Transactions, items sold and revenue rise every month. Average daily revenue more than doubles from January (~$2,600/day) to June (~$5,550/day).
- **Morning rush:** Most transactions and revenue happen between 7:00 and 10:00 at all three stores.
- **Even store split:** Each store brought in $230K–$237K. Hell's Kitchen has the most transactions, Lower Manhattan sells the most items per transaction, and Astoria leads in the afternoon and evening.
- **Coffee and tea dominate:** They are the top categories by transactions, volume and revenue in every store. Barista Espresso is the top revenue product type, even though Brewed Chai tea and Gourmet brewed coffee sell more often.
- **Skewed spending:** Unit price and transaction revenue are heavily right-skewed. Quantity is a stronger driver of transaction revenue (Spearman ρ ≈ 0.68) than unit price (ρ ≈ 0.53).

## Contents of the Notebook

1. **Dataset:** loading, missing values and duplicates, unique values
2. **Feature engineering:** datetime conversion, day/month/hour features, revenue per transaction
3. **Exploratory analysis:**
   - Transactions and items sold by month, day, hour and store
   - Revenue by store, product category and product type
   - Top 10 product types by transactions, quantity and revenue
   - Hourly revenue per store and the daily revenue trend
   - Distributions (skewness, kurtosis, boxplots, histograms) and Spearman correlation between quantity, price and revenue
4. **Key takeaways**

## Dataset

[Coffee Shop Sales / Revenue](https://www.kaggle.com/datasets/ahmedabbas757/coffee-sales) on Kaggle, originally
from the Maven Analytics data playground. The pipe-separated (`|`) CSV is included in this repo.

| Column | Description |
|---|---|
| `transaction_id` | Unique transaction ID |
| `transaction_date`, `transaction_time` | When the transaction happened |
| `transaction_qty` | Number of items sold |
| `store_id`, `store_location` | Store where the sale happened |
| `product_id`, `product_category`, `product_type`, `product_detail` | Product sold |
| `unit_price` | Price per item (USD) |

## How to Run

```bash
git clone https://github.com/crashpf/coffee-eda.git
cd coffee-eda
pip install -r requirements.txt
jupyter notebook Maven_Coffee_Project.ipynb
```

## Files

- `Maven_Coffee_Project.ipynb`: analysis notebook with all plots
- `coffee-shop-sales-revenue.csv`: dataset
- `requirements.txt`: Python dependencies
