# Salary Prediction using Simple Linear Regression

## Project Overview

This project implements a Simple Linear Regression machine learning model to predict an employee's salary based on their years of work experience.

The model learns the relationship between work experience and salary using historical data and uses this relationship to predict salaries for new employees.

**Objective:** Predict employee salary using years of work experience.

## Dataset

- **Dataset:** Salary Prediction
- **Source:** [Kaggle – Salary Data](https://www.kaggle.com/datasets/karthickveerakumar/salary-data-simple-linear-regression)
- **Input Feature (X):** YearsExperience
- **Target Variable (y):** Salary

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Scikit-learn – Machine learning model development and evaluation

## Methodology

The project follows these steps:

1. **Data Loading:** Imported the salary dataset using Pandas.
2. **Exploratory Data Analysis:** Examined dataset structure, statistical summaries, missing values and duplicate records.
3. **Feature and Target Selection:** Identified YearsExperience as the independent variable and Salary as the dependent variable.
4. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data.
5. **Data Visualization:** Created scatter plots to examine the relationship between experience and salary.
6. **Model Training:** Trained a Simple Linear Regression model using Scikit-learn.
7. **Prediction:** Predicted salaries using the testing dataset and new experience values.
8. **Model Evaluation:** Evaluated performance using MAE, MSE, RMSE and R² score.

## Algorithm

Simple Linear Regression models the relationship between an independent variable and a dependent variable using the equation:

\[
y=mx+c
\]

Where:

- `y` = Predicted salary
- `x` = Years of experience
- `m` = Regression coefficient (slope)
- `c` = Intercept

The model learns the slope and intercept from the training dataset by minimizing the sum of squared prediction errors.

## Data Leakage Prevention

To prevent data leakage:

- The dataset was split into training and testing subsets before model training.
- The model was fitted exclusively using training data.
- Testing data was kept separate and used only for final model evaluation.
- No preprocessing parameters were learned from the complete dataset.

## Model Evaluation Results

The trained model achieved the following results on the testing dataset:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 5161.33 |
| Mean Squared Error (MSE) | 37784662.47 |
| Root Mean Squared Error (RMSE) | 6146.92 |
| R² Score | 0.9414 |

### Interpretation

- **MAE:** The average absolute difference between actual and predicted salaries is approximately 5161.33 salary units.
- **MSE:** Measures the average squared prediction error.
- **RMSE:** Indicates a root mean squared prediction error of approximately 6146.92 salary units.
- **R² Score:** Approximately 94.14% of the variation in salary within the testing dataset is explained by the model.

The results indicate a strong fit on the testing dataset.

## Example Prediction

The model was tested with a new employee having 5 years of work experience.

**Input:**
- Years of Experience: 5

**Predicted Salary:**
- 72613.85 salary units


## How to Run the Project

1. Download or clone this repository.
2. Download the dataset from the repositry.
3. Open the Jupyter Notebook using Google Colab.
4. Upload the CSV dataset into the Colab environment.
5. Execute the notebook cells sequentially.
6. Observe the visualizations, predictions and evaluation metrics.

## Conclusion

This project demonstrates the implementation of a Simple Linear Regression model for salary prediction.

The model successfully identifies the relationship between years of work experience and salary, achieving an R² score of 0.9414 on the testing dataset.

Through this project, fundamental machine learning concepts such as feature selection, target identification, train-test splitting, regression modelling, prediction and model evaluation were explored and implemented.

## Author

**Pavan Gowda L K**

First-Year B.Tech Biotechnology Student

MIT Manipal

## Acknowledgements

- Kaggle for providing the Salary Prediction dataset.
- Scikit-learn documentation for machine learning implementation resources.
- Google Colab for providing the cloud-based development environment.