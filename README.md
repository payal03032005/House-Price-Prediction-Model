# 🏠 House Price Prediction using Linear Regression

## 📌 Project Overview

This project implements a **House Price Prediction Model using Linear Regression** with Python and Scikit-learn.

The project uses a housing dataset to predict house prices based on the area of the house. It also evaluates model performance using **5-Fold Cross-Validation** to understand prediction error, model consistency, and stability across different data splits.

The project includes data preprocessing, model development, performance evaluation, visualization, and cross-validation analysis using a structured Jupyter Notebook workflow.

## 🎯 Objectives

- Build a house price prediction model using Linear Regression.
- Load and analyze the housing dataset.
- Perform data inspection and cleaning.
- Handle missing values using preprocessing techniques.
- Split the dataset into training and testing sets.
- Implement a Linear Regression pipeline.
- Evaluate the model using 5-Fold Cross-Validation.
- Calculate RMSE for each validation fold.
- Analyze mean, standard deviation, and variance of RMSE.
- Visualize RMSE distribution across folds.
- Interpret model stability and evaluate final test performance.

## ⚙️ Core Functionalities

### 1. Dataset Loading and Inspection
- Load the housing dataset using Pandas.
- Display the first five records.
- Check dataset dimensions, column names, and data types.
- Identify missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Select relevant input and target columns.
- Convert area and price columns into numeric format.
- Handle invalid and missing values.
- Remove records with missing target values.
- Use median imputation for missing input values.

### 3. Feature and Target Selection
- **Input Feature (X):** Area
- **Target Variable (y):** Price

### 4. Train-Test Splitting
- Split the dataset into training and testing sets.
- Use 80% of the data for training.
- Use 20% of the data for testing.
- Apply a fixed random state for reproducibility.

### 5. Linear Regression Pipeline
- Implement Linear Regression using Scikit-learn.
- Combine missing-value imputation and model training in a Pipeline.
- Maintain consistent preprocessing during cross-validation.
- Prevent data leakage between validation folds.

### 6. 5-Fold Cross-Validation
- Apply K-Fold Cross-Validation with 5 folds.
- Train the model on four folds and validate on the remaining fold.
- Repeat the process five times.
- Capture RMSE values for all five validation folds.

### 7. Model Performance and Variance Analysis
Calculate the following statistical measures:

- **Mean RMSE:** Average prediction error across five folds.
- **Standard Deviation:** Measures variation in RMSE values.
- **Variance:** Measures the spread of RMSE values.
- **Coefficient of Variation:** Measures relative variation in RMSE.

### 8. Data Visualization
- Bar chart showing RMSE across five folds.
- Mean RMSE reference line.
- Box plot showing RMSE distribution and spread.
- Actual vs Predicted House Prices scatter plot.
- Reference line for perfect predictions.

### 9. Final Model Evaluation
Evaluate the trained model on the separate test dataset using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 10. Model Stability Interpretation
- Compare RMSE values across different folds.
- Identify consistency in model performance.
- Interpret standard deviation and variance.
- Generate an automatic stability interpretation.
- Summarize cross-validation and test performance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data loading and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning and model evaluation |

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── house_price_prediction_5fold_cv.ipynb
├── Housing.csv
└── README.md
```

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd House-Price-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 4: Add the Dataset

Place the `Housing.csv` file in the same directory as the Jupyter Notebook.

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the Project

Open `house_price_prediction_5fold_cv.ipynb` and execute the notebook cells sequentially using **Run All**.

## 📊 Model Evaluation

The project evaluates the model using two approaches:

**Cross-Validation Evaluation**
- RMSE for each of the five folds.
- Mean RMSE.
- Standard deviation.
- Variance.
- Coefficient of variation.

**Test Set Evaluation**
- MAE
- MSE
- RMSE
- R² Score

These metrics help understand both prediction accuracy and consistency across different data splits.

## 📈 Expected Outcomes

- A trained Linear Regression model for house price prediction.
- Predicted house prices based on area.
- RMSE values for all five cross-validation folds.
- Statistical analysis of RMSE distribution.
- Visual representation of model performance.
- An interpretation of model stability.
- Final evaluation results on unseen test data.

## 🔮 Future Improvements

- Include additional features such as bedrooms, bathrooms, and location.
- Experiment with multiple regression algorithms.
- Perform feature selection and engineering.
- Compare model performance using different evaluation metrics.
- Apply hyperparameter tuning where applicable.

## 👨‍💻 Author
Payal Sune
Developed as a Machine Learning project to practice regression, data preprocessing, model evaluation, and cross-validation techniques.

---

**Key Focus:** Linear Regression, House Price Prediction, 5-Fold Cross-Validation, RMSE Analysis, Variance, and Model Stability.
