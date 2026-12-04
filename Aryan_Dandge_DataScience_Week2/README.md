# WeIntern Week 2 – Data Science Assignment

**Intern:** Aryan Dandge
**Domain:** Data Science | WeIntern Pvt Ltd | Week 2

## Project overview
This project covers the three Week 2 tasks on one retail sales dataset:

1. **Data Cleaning:** clean and preprocess the raw dataset (nulls, duplicates, formats, outliers).
2. **Exploratory Data Analysis:** statistics, visualizations, correlations, trends and insights.
3. **Sales Prediction Model:** regression models that predict daily sales, with evaluation and tuning.

## Dataset
`retail_sales_raw.csv` is a synthetic daily retail sales dataset (not real company data) covering:
- 4 stores: Nagpur, Pune, Mumbai, Bengaluru
- 5 product categories: Electronics, Clothing, Groceries, Home & Kitchen, Beauty
- 1 Jan 2023 – 31 Dec 2024
- 14,912 rows and 15 columns; target column `Total Sales`

Columns: Record ID, Date, Store Name, Region, Product Category, Unit Price, Discount %, Promotion, Is Holiday, Advertising Spend, Temperature (C), Footfall, Units Sold, Total Sales, Customer Rating.

## Folder contents
| File | Description |
|---|---|
| `Task1_Data_Cleaning.ipynb` | Cleaning steps, before/after comparison table, data cleaning report (Step 10) |
| `Task2_EDA.ipynb` | Descriptive statistics, 8 charts, insights and recommendations |
| `Task3_Sales_Prediction.ipynb` | Feature engineering, 3 models, tuning, evaluation |
| `Task1_Data_Cleaning.pdf`, `Task2_EDA.pdf`, `Task3_Sales_Prediction.pdf` | PDF exports of the notebooks |
| `retail_sales_raw.csv` | Original raw dataset |
| `retail_sales_clean.csv` | Cleaned dataset (output of Task 1) |
| `README.md` | This file |

## How to run
1. Install Python 3 and the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Keep all files in this folder.
3. Open Jupyter Notebook in this folder (`jupyter notebook`).
4. Run the notebooks in this order, using **Kernel → Restart & Run All** for each:
   1. `Task1_Data_Cleaning.ipynb` creates `retail_sales_clean.csv`
   2. `Task2_EDA.ipynb`
   3. `Task3_Sales_Prediction.ipynb` (hyperparameter tuning takes about 3 minutes)

## Key results
- **Cleaning:** removed 292 duplicate rows, fixed 6,382 missing cells, merged 16 category spellings into 5, and handled outliers with the IQR method. The final dataset has 14,611 rows, 0 missing values and 0 duplicates.
- **EDA:** sales peak in October–November (+68% vs January); weekends are +21% and holidays +36% above normal days; promotions raise units sold by 35%; 2024 sales are about 10% higher than 2023.
- **Model:** the best model is Tuned Gradient Boosting with **R² = 0.890**, RMSE ₹26,318 and MAE ₹17,624. Linear Regression scored R² = 0.880 and Random Forest R² = 0.875.

## Tools used
Python 3, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook
