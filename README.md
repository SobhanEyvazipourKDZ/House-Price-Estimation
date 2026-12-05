# House Price Estimation

A Machine Learning project focused on predicting house prices using multiple regression algorithms. The project implements and compares 25 different regression models to investigate their predictive performance, generalization ability, and stability.

## Project Overview

The main objective is to evaluate different regression approaches on the Boston Housing dataset and identify the models that provide the best balance between prediction accuracy and performance consistency.

The project includes data preprocessing, feature scaling, model training, cross-validation, performance comparison, and stability analysis.

## Dataset

The project uses the **Boston Housing Dataset**, containing 506 observations and 13 input features related to housing characteristics and socioeconomic conditions.

Some of the features include:

- `CRIM`: Per capita crime rate
- `RM`: Average number of rooms per dwelling
- `NOX`: Nitric oxide concentration
- `AGE`: Proportion of owner-occupied units built before 1940
- `TAX`: Property tax rate
- `PTRATIO`: Pupil-teacher ratio
- `LSTAT`: Percentage of lower-status population

**Target Variable:**
- `PRICE`: Median value of owner-occupied homes.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Regression Models

A total of 25 regression models are implemented and compared.

### Linear & Regularized Models
- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net
- Bayesian Ridge
- ARD Regression
- SGD Regressor

### Robust Regression Models
- Huber Regressor
- Theil-Sen Regressor

### Tree-Based & Ensemble Models
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting
- Hist Gradient Boosting
- AdaBoost
- XGBoost
- Bagging Regressor

### Other Regression Models
- Support Vector Regression (Linear & RBF)
- Kernel Ridge Regression
- K-Neighbors Regression
- MLP Regressor
- Gamma Regressor
- Poisson Regressor
- Tweedie Regressor

## Methodology

### 1. Data Preparation
- Loading the Boston Housing dataset using Scikit-learn's OpenML interface.
- Exploratory data analysis and statistical inspection.
- Splitting data into training and testing sets (80/20).
- Feature standardization using StandardScaler.

### 2. Model Training
- Training and evaluating 25 regression algorithms.
- Applying feature scaling to models that require it.
- Generating predictions on training and testing datasets.

### 3. Cross-Validation
- 5-Fold Cross-Validation
- Shuffling training folds with a fixed random state.
- Evaluating model consistency across different validation folds.

### 4. Performance & Stability Analysis

In addition to prediction accuracy, the project investigates model stability and reliability through:

- Mean and standard deviation of cross-validation scores.
- Stability ranking based on mean R² and its variation.
- Comparison between test and cross-validation performance.
- Identification of potential overfitting.

## Evaluation Metrics

The models are evaluated using:

- **R² Score:** Measures the proportion of variance explained by the model.
- **RMSE:** Measures the square root of the average squared prediction errors.
- **MAE:** Measures the average absolute prediction errors.

Both test-set performance and cross-validation results are considered.

## Results

The experiments identify Gradient Boosting as the best-performing model in terms of cross-validation accuracy, while XGBoost achieves the highest stability ranking.

### Top Performing Models

| Model | Cross-Validation R² | Standard Deviation |
|---|---:|---:|
| Gradient Boosting | 0.8950 | 0.0282 |
| XGBoost | 0.8857 | 0.0141 |
| Extra Trees | 0.8813 | 0.0247 |
| Random Forest | 0.8714 | 0.0332 |
| Bagging Regressor | 0.8595 | 0.0346 |

### Best Model Results

**Gradient Boosting**
- Test R²: 0.9153
- Cross-Validation R²: 0.8950 ± 0.0282
- Cross-Validation RMSE: 2.9269 ± 0.4159

**XGBoost**
- Test R²: 0.9058
- Cross-Validation R²: 0.8857 ± 0.0141
- Stability Rank: 1

## Visualizations

The notebook includes:

- Model performance comparison charts.
- Cross-validation R² distribution using box plots.
- Model stability rankings.
- Performance category analysis.
- Test versus cross-validation reliability analysis.

## How to Run

1. Clone the repository:

   git clone https://github.com/SobhanEyvazipourKDZ/House-Price-Estimation.git

2. Install the required libraries:

   pip install numpy pandas matplotlib seaborn scikit-learn xgboost

3. Open `House_Price_Estimation.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

**Note:** The Boston Housing dataset is loaded through OpenML, so an internet connection is required when fetching the dataset for the first time.

## Author

**Sobhan Eyvazipour**

[GitHub](https://github.com/SobhanEyvazipourKDZ) 
