# student-math-score-prediction
Student Math Score Prediction using Linear Regression Model


## Project Overview

This project focuses on predicting students' mathematics scores using Machine Learning techniques, specifically Linear Regression.

The goal is to explore how different student-related factors, such as gender, parental education, lunch type, test preparation, weekly study hours, and number of siblings, relate to mathematics performance.

The project follows a complete Machine Learning workflow, starting from data exploration and preprocessing to model training, evaluation, and visualization.

## Dataset

The dataset contains information about students and their academic performance.

**Target Variable:**
- `MathScore`: The mathematics score to be predicted.

**Features:**
- Gender
- EthnicGroup
- ParentEduc
- LunchType
- TestPrep
- ParentMaritalStatus
- PracticeSport
- IsFirstChild
- NrSiblings
- TransportMeans
- WklyStudyHours

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Exploration
- Loaded and inspected the dataset.
- Explored dataset structure and statistical summaries.
- Identified the target variable and input features.

### 2. Data Preprocessing
- Checked and handled missing values.
- Detected potential outliers using boxplots and the IQR method.
- Converted categorical variables into numerical values using One-Hot Encoding.
- Applied feature scaling where appropriate.

### 3. Exploratory Data Analysis (EDA)
- Visualized the distribution of mathematics scores.
- Examined relationships between features and the target variable.
- Used correlation analysis to investigate numerical relationships.

### 4. Train-Test Split
- Split the dataset into training and testing sets.
- Used an 80/20 split for model training and evaluation.

### 5. Model Development
- Implemented a Linear Regression model using Scikit-learn.
- Trained the model using the training dataset.

### 6. Model Evaluation
Evaluated the model using the following regression metrics:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 7. Visualization
- Compared actual and predicted mathematics scores using scatter plots.
- Visualized prediction performance.


## Future Improvements

- Experiment with additional regression algorithms.
- Perform feature selection to identify the most influential variables.
- Explore non-linear relationships.
- Apply hyperparameter tuning.
- Compare different models to improve prediction performance.



## Author

**Mariam Abdalla**

Machine Learning | Python | Data Analysis

