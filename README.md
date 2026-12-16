# Sales Demand Forecasting

A machine learning project that analyzes historical grocery retail sales data and predicts transaction-level sales using Linear Regression.

## Project Overview

This project uses the Supermart Grocery Sales dataset to explore retail sales patterns and build a basic regression model for sales prediction.

The objective is to understand how historical sales-related information can be used to estimate sales values using machine learning.

## Dataset

- **Dataset:** Supermart Grocery Sales
- **Records:** 9,994
- **Features:** 11 columns

Important columns include:
- Order ID
- Customer Name
- Category and Sub Category
- City and State
- Order Date
- Region
- Sales
- Discount
- Profit

## Technologies Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Scikit-learn – Machine learning

## Project Workflow

1. **Data Loading:** Imported the grocery sales dataset using Pandas.
2. **Data Exploration:** Examined dataset structure, data types and statistical summaries.
3. **Data Cleaning:** Checked and handled missing values.
4. **Feature Engineering:** Extracted month and year from the order date.
5. **Feature Selection:** Used month, year and profit as input features.
6. **Model Training:** Implemented a Linear Regression model.
7. **Model Evaluation:** Evaluated predictions using Root Mean Squared Error (RMSE).
8. **Visualization:** Compared actual and predicted sales using a scatter plot.

## Machine Learning Model

**Algorithm:** Linear Regression

**Input Features:**
- Month
- Year
- Profit

**Target Variable:** Sales

**Train-Test Split:** 80% training and 20% testing.

**Evaluation Metric:** Root Mean Squared Error (RMSE)

**Recorded RMSE:** Approximately 461.13

## Repository Structure

```text
sales-demand-forecasting/
│
├── data/
│   └── supermart_grocery_sales.csv
│
├── notebooks/
│   └── sales_demand_forecasting.ipynb
│
└── README.md
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Venkata-Dharani/sales-demand-forecasting.git
   ```

2. Navigate to the project directory:

   ```bash
   cd sales-demand-forecasting
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/sales_demand_forecasting.ipynb` and execute the cells.

## Future Improvements

- Compare multiple regression algorithms.
- Improve feature selection and model evaluation.
- Use chronological train-test splitting for time-series forecasting.
- Explore monthly sales forecasting.
- Build an interactive sales analytics dashboard.

## Author

**Venkata Dharani**

- GitHub: [Venkata-Dharani](https://github.com/Venkata-Dharani)
