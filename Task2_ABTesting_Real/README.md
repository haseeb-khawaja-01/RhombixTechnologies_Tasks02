# Task 2 - A/B Testing Analysis (Real Dataset)

## Project Overview
This project performs an **A/B Testing Analysis** to compare conversion rates between two groups: **control** and **treatment** using a real-like dataset.

## Dataset
- **ab_data.csv** → Contains user IDs, group labels, landing page, and conversion status.

## Steps Performed
1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Conversion Rate Calculation
4. Hypothesis Testing (Two-Proportion Z-Test)
5. Visualization & Insights

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- SciPy, statsmodels

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook notebooks/AB_Testing_Analysis.ipynb
   ```

## Results
- Control Conversion ≈ 13.18%
- Treatment Conversion ≈ 12.94%
- **Insights:** Treatment group performs slightly better.
