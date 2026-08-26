# Amazon Sales Analysis & Revenue Prediction

## 📌 Project Overview

This project analyzes an Amazon sales dataset using Python to understand sales performance, customer behavior, product categories, payment methods, customer regions, reviews, and revenue.

The project also applies Linear Regression to predict `total_revenue` using the available dataset features.

## 🎯 Objectives

 Analyze Amazon sales data.
 Understand product-category performance.
 Analyze customer regions and purchasing behavior.
 Examine payment methods.
 Analyze customer reviews and ratings.
 Explore revenue distribution.
 Identify potential data-quality issues such as missing values and duplicates.
 Convert categorical variables into numerical values.
 Build a Linear Regression model for revenue prediction.
 Evaluate the model using the R² score.

## 🛠️ Technologies & Libraries

 Python
 Pandas
 NumPy
 Matplotlib
 Seaborn
 Scikit-learn
 Jupyter Notebook

## 📂 Dataset

The project uses

`amazon_sales_dataset.csv`

The analysis works with fields including

 `product_category`
 `discount_percent`
 `payment_method`
 `customer_region`
 `price`
 `review_count`
 `rating`
 `quantity_sold`
 `total_revenue`

## 🔍 Data Analysis

The following data-analysis steps were performed

### 1. Data Loading

The dataset is loaded using Pandas

```python
df = pd.read_csv('amazon_sales_dataset.csv')
```

### 2. Dataset Inspection

The project checks

 Dataset columns
 Data types
 Statistical summary
 Missing values
 Duplicate records

```python
df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
```

### 3. Outlier Analysis

Boxplots are created for numerical columns to visually inspect potential outliers.

### 4. Exploratory Data Analysis

The project analyzes

 Product category counts
 Payment method distribution
 Customer region distribution
 Price distribution
 Review counts
 Ratings
 Quantity sold
 Total revenue

## 📊 Data Visualizations

The notebook contains several visualizations, including

### Customer Region Analysis

A bar chart is used to analyze the number of customers across different regions.

### Review Count Distribution

A histogram shows the distribution of customer review counts.

### Reviews by Rating

A pie chart shows the relationship between ratings and total review counts.

### Product Category Sales

A bar chart compares total price values across product categories.

### Quantity Sold by Region

A bar chart shows the total quantity sold in each customer region.

### Total Revenue Distribution

A histogram displays the distribution of total revenue.

## 🤖 Machine Learning

### Categorical Encoding

Categorical columns are converted into numerical values using `LabelEncoder`.

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()

for col in df.columns
    if df[col].dtype == 'object'
        df[col] = le.fit_transform(df[col])
```

### Feature and Target Selection

The target variable is

```text
total_revenue
```

The remaining columns are used as features.

```python
X = df.drop('total_revenue', axis=1)
y = df['total_revenue']
```

### Train-Test Split

The dataset is divided into training and testing sets using an 8020 split.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, train_size=0.80
)
```

### Linear Regression

A Linear Regression model is trained to predict total revenue.

```python
from sklearn.linear_model import LinearRegression

lr = LinearRegression()
lr.fit(X_train, y_train)

y_pred = lr.predict(X_test)
```

## 📈 Model Evaluation

The model is evaluated using the R² score

```python
from sklearn.metrics import r2_score

r2 = r2_score(y_test, y_pred)  100
```

The resulting percentage represents how well the Linear Regression model explains the variation in `total_revenue` on the test data.

## 📌 Key Analysis Areas

This project focuses on

 Area              Analysis                     
 ----------------  ---------------------------- 
 Product           Product category performance 
 Customers         Customer region distribution 
 Sales             Quantity sold and price      
 Reviews           Review count and ratings     
 Payments          Payment method distribution  
 Revenue           Total revenue distribution   
 Machine Learning  Revenue prediction           
 Evaluation        R² score                     

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone your-github-repository-url
```

### 2. Install required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 3. Keep the dataset in the project folder

Make sure

```text
amazon_sales_dataset.csv
```

is available in the same directory as the notebook.

### 4. Open the notebook

Run

```bash
jupyter notebook
```

Then open the Amazon Sales Analysis notebook and execute the cells.

## 📁 Project Structure

```text
Amazon-Sales-Analysis
│
├── amazon sale report (1).ipynb
├── amazon_sales_dataset.csv
└── README.md
```

## 👨‍💻 Author

Nikhil Das

### Skills Demonstrated

`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Seaborn` • `Data Analysis` • `Data Visualization` • `Scikit-learn` • `Machine Learning` • `Linear Regression`

## ⭐ Project Summary

This project demonstrates an end-to-end workflow for Amazon sales data analysis and revenue prediction, starting from data inspection and visualization and progressing to categorical encoding, model training, prediction, and R²-based evaluation.
