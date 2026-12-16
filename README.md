# Sales Demand Forecasting

## Project Overview

This project uses Python and Machine Learning to analyze historical grocery retail sales data and predict sales values using a Linear Regression model.

The project focuses on data preprocessing, exploratory data analysis, feature engineering, model development, and performance evaluation.

## Objectives

- Analyze historical grocery sales data.
- Identify sales patterns across product categories and regions.
- Perform data cleaning and preprocessing.
- Build a Machine Learning model for retail sales prediction.
- Evaluate model performance using regression metrics.

## Dataset

**Dataset:** Supermart Grocery Sales

- Total records: 9,994 (before cleaning)
- Total columns: 11

The dataset contains information such as:

- Order ID
- Customer Name
- Category
- Sub Category
- City
- Order Date
- Region
- Sales
- Discount
- Profit
- State

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading
Loaded the grocery sales dataset using Pandas.

### 2. Data Exploration
Explored the dataset using `head()`, `info()`, and `describe()`.

### 3. Data Preprocessing
- Checked and handled missing values.
- Converted order dates into datetime format.
- Extracted month and year from order dates.

### 4. Exploratory Data Analysis
- Analyzed total sales by product category.
- Analyzed total sales across different regions.
- Visualized sales patterns using Matplotlib.

### 5. Feature Selection
Selected relevant features such as:
- Month
- Year
- Discount
- Category
- Sub Category
- City
- Region

**Target variable:** Sales

### 6. Model Development
- Used Linear Regression.
- Applied One-Hot Encoding to categorical features.
- Split the dataset into training and testing sets (80:20).
- Trained the model using Scikit-learn.

### 7. Model Evaluation

Evaluated model performance using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Also visualized actual sales values against predicted sales values.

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

## How to Run the Project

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

4. Open the notebook:

```bash
jupyter notebook notebooks/sales_demand_forecasting.ipynb
```

5. Execute the notebook cells in sequence.

## Future Improvements

- Experiment with additional regression algorithms.
- Improve feature selection and model performance.
- Explore time-based validation for future sales forecasting.
- Develop an interactive sales analytics dashboard.

## Author

**Venkata Dharani**

GitHub: [Venkata-Dharani](https://github.com/Venkata-Dharani)
