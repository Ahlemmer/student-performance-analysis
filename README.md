# Student Performance Analysis & Visualization

## 📌 Overview
This project contains a Jupyter Notebook that performs Exploratory Data Analysis (EDA) and statistical testing on a sample dataset of student information. It explores how factors like study time, internet access, past failures, and parental education impact a student's final grade (G3).

The notebook automatically generates inline data visualizations, saves them locally, and runs formal statistical models to extract insights from the data.

## ⚙️ Features

### 1. Data Visualization
The notebook renders visualizations directly in your browser :
* **`1_histograms`**: Distributions of grades (G1, G2, G3), age, and study time.
* **`2_boxplots`**: Box plots showing the spread and potential outliers in the grading periods.
* **`3_barcharts`**: Bar charts comparing the final grade (G3) across categories like gender, internet access, and parental education.

### 2. Statistical Analysis
The notebook outputs the results of three statistical tests directly beneath the code cells:
* **Two-Sample T-Test**: Compares the mean final grades of Urban vs. Rural students to see if the location has a statistically significant impact.
* **Chi-Square Test**: Evaluates the association between having internet access and passing the final class (G3 >= 10).
* **Multiple Linear Regression (OLS)**: Models the relationship between continuous independent variables (`studytime`, `failures`) and the final grade (`G3`) to predict student performance.

## 🛠️ Dependencies
To run this notebook, you will need Python 3.x, Jupyter, and the following libraries installed:
* `pandas`
* `matplotlib`
* `seaborn`
* `numpy`
* `scipy`
* `statsmodels`

## 🚀 How to Run

1. Clone this repository or download the Jupyter Notebook (`.ipynb`).
2. Open the notebook in **Jupyter Notebook** or **JupyterLab**.
3. Run the cells from top to bottom to execute the analysis.

