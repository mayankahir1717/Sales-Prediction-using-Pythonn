# 📊 Sales Prediction using Python

## 📌 Project Overview

This project focuses on predicting product sales using advertising expenditure across three channels: **TV, Radio, and Newspaper**.

Using Python and Machine Learning, the project analyzes the relationship between advertising budgets and sales, then builds a **Linear Regression model** to predict sales for new advertising plans.

It also includes a what-if analysis to understand how increasing advertising budgets may affect predicted sales.

## 🎯 Project Objectives

- Analyze the relationship between advertising and sales.
- Clean and prepare the advertising dataset.
- Explore sales patterns using statistical analysis and visualizations.
- Build a Machine Learning model using Linear Regression.
- Predict sales based on advertising budgets.
- Understand how changes in advertising spending can impact sales.
- Generate useful insights to support marketing decisions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Project development |

## 📂 Dataset Information

The project uses the `Advertising.csv` dataset.

**Dataset Details:**
- Total Records: 200
- Total Original Columns: 5
- Target Variable: `Sales`
- Input Features: `TV`, `Radio`, `Newspaper`

### Dataset Columns

| Column | Description |
|---|---|
| TV | Advertising expenditure on TV |
| Radio | Advertising expenditure on Radio |
| Newspaper | Advertising expenditure on Newspaper |
| Sales | Product sales |
| Unnamed: 0 | Extra index column removed during cleaning |

## 🔍 Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Checked the first few records.
- Examined the dataset structure.

### 2. Data Cleaning
- Removed the unnecessary index column.
- Removed duplicate records.
- Handled missing values.
- Converted advertising and sales columns into numeric format.

### 3. Feature Engineering
Created a new column:

`Total_Advertising`

It represents the combined advertising expenditure across TV, Radio, and Newspaper.

### 4. Exploratory Data Analysis (EDA)
- Generated statistical summaries.
- Analyzed correlations between advertising channels and sales.
- Created histograms to understand data distributions.

### 5. Feature Selection
Selected the following input features:

- TV
- Radio
- Newspaper

**Target variable:** Sales

### 6. Model Training
- Used an 80:20 training and testing split.
- Applied Linear Regression.
- Trained the model using advertising expenditure data.

### 7. Sales Prediction
Predicted sales using the trained model and compared actual sales with predicted sales.

### 8. Model Evaluation
Evaluated model performance using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

### 9. Advertising Impact Analysis
Analyzed model coefficients to understand how each advertising channel relates to predicted sales.

### 10. What-If Analysis
Increased each advertising channel's budget by 10% individually to observe the change in predicted sales.

### 11. New Sales Prediction
Tested a new advertising plan with:
- TV: 200
- Radio: 30
- Newspaper: 20

The model predicts sales based on these advertising budgets.

## 🤖 Machine Learning Model

**Algorithm:** Linear Regression

Linear Regression is a supervised Machine Learning algorithm that predicts a numerical value by learning the relationship between input features and a target variable.

In this project:
- Input: TV, Radio, Newspaper advertising expenditure.
- Output: Predicted Sales.
- Training/Test Split: 80:20.
- Random State: 42.

## 📈 Business Insights

This project helps understand how different advertising channels are associated with sales.

The analysis can help businesses:
- Compare the relationship between advertising channels and sales.
- Explore the possible impact of increasing advertising budgets.
- Test different advertising plans.
- Make more informed marketing decisions.

*Note: Advertising impact should be evaluated alongside actual campaign costs and business results. The dataset does not contain customer segments or dates, so segment-wise prediction and time-series forecasting are outside this project's scope.*

## 🚀 How to Run This Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/mayankahir1717/Sales-Prediction-using-Python.git
```

**Step 2: Open the project folder**

```bash
cd Sales-Prediction-using-Python
```

**Step 3: Install required libraries**

```bash
pip install pandas matplotlib scikit-learn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `task4.ipynb` and run all cells.

Make sure `Advertising.csv` is in the same folder as the notebook.

## 📁 Project Structure

```text
Sales-Prediction-using-Python/
│
├── Advertising.csv
├── task4.ipynb
└── README.md
```

## ✅ Conclusion

This project demonstrates how Python and Machine Learning can be used to predict sales based on advertising expenditure.

By applying Linear Regression, Exploratory Data Analysis, and what-if analysis, the project provides a practical understanding of how advertising budgets can be analyzed to support data-driven marketing decisions.

## 👨‍💻 Author

**Mayank Ahir**

- LinkedIn: https://linkedin.com/in/mayank-ahir-4514a537b
- GitHub: https://github.com/mayankahir1717
