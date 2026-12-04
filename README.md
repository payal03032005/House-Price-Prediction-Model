# 🏠 House Price Prediction Using Linear Regression

## 📌 Project Overview

This project implements a **House Price Prediction Model using Linear Regression** and evaluates its performance using **5-Fold Cross-Validation**.

The primary objective is to predict house prices based on the area of the property and evaluate the consistency and stability of the model across different validation folds.

The project also calculates important regression evaluation metrics and visualizes the distribution of RMSE values to understand model performance.

## 🎯 Objectives

- Load and preprocess the housing dataset.
- Perform data inspection and handle missing values.
- Build a Linear Regression model using Scikit-learn.
- Implement a preprocessing pipeline using SimpleImputer.
- Apply 5-Fold Cross-Validation.
- Calculate RMSE for each validation fold.
- Measure model variation using mean, standard deviation, variance, and coefficient of variation.
- Visualize RMSE distribution across folds.
- Evaluate final model performance using MAE, MSE, RMSE, and R².

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Development and experimentation |

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── Housing.csv
├── house_price_prediction_5fold_cv_updated.ipynb
├── README.md
└── requirements.txt
```

## 📊 Dataset Description

**Dataset:** Housing.csv

The project uses the following columns:

| Column | Description |
|---|---|
| area | Area of the house (input feature) |
| price | Price of the house (target variable) |

- Independent Variable (X): `area`
- Dependent Variable (y): `price`

The selected columns are converted into numeric values. Missing target values are removed, while missing feature values are handled using median imputation within the ML pipeline.

## ⚙️ Project Workflow

### 1. Data Loading and Inspection
- Load the housing dataset using Pandas.
- Inspect dataset dimensions and data types.
- Identify missing values and duplicate records.
- Validate the required columns.

### 2. Data Preprocessing
- Convert selected columns into numeric format.
- Handle invalid and infinite values.
- Remove records with missing target values.
- Handle missing feature values using SimpleImputer.

### 3. Train-Test Split

The dataset is divided into:

- 80% Training Data
- 20% Testing Data

A fixed random state ensures reproducibility.

### 4. Linear Regression Pipeline

The machine learning pipeline consists of:

1. SimpleImputer with median strategy.
2. LinearRegression model.

Using a pipeline ensures that preprocessing is performed correctly within each cross-validation fold.

### 5. 5-Fold Cross-Validation

K-Fold Cross-Validation divides the training dataset into five subsets.

- Four folds are used for training.
- One fold is used for validation.
- The process repeats five times.
- Each fold is used once for validation.

The RMSE value is captured for every fold.

### 6. Cross-Validation Statistics

The following statistical measures are calculated:

| Metric | Purpose |
|---|---|
| Mean RMSE | Average prediction error across folds |
| Standard Deviation | Measures variation in RMSE |
| Variance | Measures spread of RMSE values |
| Coefficient of Variation | Measures relative variation in RMSE |

### 7. Data Visualization

The notebook generates:

- Bar chart showing RMSE values across five folds.
- Mean RMSE reference line.
- Box plot showing the distribution and spread of RMSE.

### 8. Model Evaluation

The final Linear Regression model is trained using the complete training dataset and evaluated on the separate test dataset.

Evaluation metrics:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

## 📈 Understanding Model Stability

Model stability is evaluated using the variation in RMSE across the five validation folds.

- Lower standard deviation indicates more consistent errors.
- Lower variance indicates less spread in RMSE values.
- Lower coefficient of variation indicates lower relative variation.

A smaller variation suggests that the model performs more consistently across different data splits.

**Note:** Model stability and prediction accuracy are different. A model can be stable without necessarily having high predictive accuracy.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd House-Price-Prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Add the Dataset

Place `Housing.csv` in the project directory.

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `house_price_prediction_5fold_cv_updated.ipynb` and execute all cells sequentially.

## 📦 Requirements

Create a `requirements.txt` file containing:

```text
numpy
pandas
matplotlib
scikit-learn
jupyter
```

## 💡 Key Learning Outcomes

- Understanding Linear Regression.
- Implementing machine learning pipelines.
- Handling missing data using median imputation.
- Understanding K-Fold Cross-Validation.
- Evaluating regression models using multiple metrics.
- Calculating statistical variance and standard deviation.
- Visualizing model performance.
- Understanding model stability and generalization.

## 🔮 Future Improvements

- Include additional features such as bedrooms, bathrooms, and furnishing status.
- Experiment with multiple regression algorithms.
- Compare Linear Regression with Decision Tree and Random Forest.
- Perform feature engineering.
- Improve predictive performance through hyperparameter tuning.

## 👩‍💻 Author

**Payal Sune**

B.Tech – Industrial Internet of Things

GitHub: [payal03032005](https://github.com/payal03032005)

---

⭐ If you find this project useful, consider giving the repository a star!
