# Student Performance Prediction

## Project Overview

This project aims to predict students' final academic performance using supervised machine learning regression models. It investigates the relationships between students' academic results and various factors, such as study time, school absences, previous grades, and personal background.

The project follows an end-to-end machine learning workflow, including data exploration, data preprocessing, feature engineering, model training, and performance evaluation.

**Project Status:** In Progress — Exploratory Data Analysis Completed

## Project Objectives

- Understand and analyse student performance data.
- Perform data cleaning and exploratory data analysis (EDA).
- Investigate relationships between student characteristics and academic performance.
- Identify important features for predicting final grades.
- Train and compare multiple machine learning regression models.
- Evaluate model performance and investigate overfitting.
- Compare prediction performance with and without previous academic grades.

## Dataset

The dataset is obtained from the UCI Machine Learning Repository.

- Dataset: Student Performance Dataset
- Source: https://archive.ics.uci.edu/dataset/320/student+performance
- Target Variable: G3 (Final Grade)
- Task Type: Supervised Learning — Regression

## Machine Learning Models

The following regression models are planned for implementation:

- Linear Regression
- K-Nearest Neighbors (KNN) Regression
- Decision Tree Regression
- Random Forest Regression

## Evaluation Metrics

The models will be evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Technologies and Tools

- Python 3.12
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Project Structure

| Directory / File | Description |
| --- | --- |
| `data/raw/` | Original dataset |
| `data/processed/` | Cleaned and processed data |
| `notebooks/` | Data exploration, preprocessing, and model experiments |
| `src/` | Reusable Python scripts |
| `results/` | Statistical analysis and model evaluation results |
| `results/figures/` | Data visualisations and figures |
| `requirements.txt` | Python project dependencies |
| `README.md` | Project documentation |

## Exploratory Data Analysis (EDA)

The exploratory data analysis investigates student academic performance, data distributions, potential outliers, and relationships between student characteristics and final grades.

The initial analysis was conducted using the Mathematics dataset.

### Data Quality Assessment

| Property | Result |
| --- | ---: |
| Student records | 395 |
| Total columns | 33 |
| Numerical input features | 15 |
| Categorical input features | 17 |
| Missing values | 0 |
| Duplicate records | 0 |
| Invalid final grades | 0 |

### Key Statistical Findings

| Analysis | Result |
| --- | ---: |
| Average final grade | 10.42 |
| Median final grade | 11 |
| Final grade standard deviation | 4.58 |
| Final grade skewness | -0.7327 |
| Zero final grades | 38 (9.62%) |
| Study time correlation (Spearman) | 0.1052 |
| Potential absence outliers | 15 (3.80%) |
| Original absence skewness | 3.6716 |
| Log-transformed absence skewness | 0.0713 |
| G1 correlation (Pearson) | 0.8015 |
| G2 correlation (Pearson) | 0.9049 |
| Previous failures correlation (Pearson) | -0.3604 |

### Final Grade Distribution

The final grade distribution exhibits moderate negative skewness, with a noticeable concentration of zero-grade observations.

![Final Grade Distribution](results/figures/final_grade_distribution.png)

### Study Time and Academic Performance

Students studying between 5 and 10 hours per week achieved the highest observed average final grade of 11.40.

However, the Spearman correlation coefficient of 0.1052 indicates a weak positive relationship between study time and academic performance.

![Study Time Analysis](results/figures/studytime_vs_grade.png)

### Absence Sensitivity Analysis

An unexpected pattern was identified: all 38 students with zero final grades had zero recorded absences.

After excluding zero-grade observations, the Pearson correlation between absences and final grades changed from 0.0342 to -0.2131.

![Absence Sensitivity Analysis](results/figures/absence_sensitivity_analysis.png)

### Previous Academic Performance

Previous academic grades demonstrate strong positive correlations with final academic performance.

![Previous Grade Correlation](results/figures/grade_correlation_heatmap.png)

### Overall Feature Correlation Analysis

G2 and G1 exhibit the strongest Pearson correlations with final grades among the numerical features.

After excluding G1 and G2, previous academic failures demonstrate the strongest absolute Pearson correlation.

![Correlation Heatmap](results/figures/full_correlation_heatmap.png)

![Feature Correlation Ranking](results/figures/feature_correlation_ranking.png)

### Analysis Limitations

The observed statistical relationships do not establish causation. Individual correlation coefficients do not necessarily represent model-based feature importance.

The exploratory analysis was conducted on the full dataset, which limits the independence of subsequent holdout evaluation.

For detailed analysis, see [01 - Data Exploration](notebooks/01_data_exploration.ipynb).

## Experimental Design

Two primary experimental settings will be implemented to investigate the predictive contribution of previous academic performance.

| Experiment | Input Features | Target |
| --- | --- | --- |
| A — With Previous Grades | 32 original features | G3 |
| B — Without Previous Grades | 30 original features, excluding G1 and G2 | G3 |

Both experiments will use identical training and testing records to ensure a fair comparison.

Additional experiments will investigate the predictive contribution of recorded absences and the effectiveness of log transformation.

Feature availability at the intended prediction time will be considered to prevent potential data leakage.

## Project Roadmap

## Project Roadmap

- [x] Project initialisation and environment setup
- [x] Data collection and understanding
- [x] Initial data quality assessment
- [x] Exploratory data analysis (EDA)
- [ ] Data preprocessing
- [ ] Feature engineering
- [ ] Model training
- [ ] Model evaluation
- [ ] Hyperparameter tuning
- [ ] Results and conclusions
- [ ] Final project documentation

## Project Status

Currently in development.

Experimental results, model comparisons, and visualisations will be added as the project progresses.

## Author

Judy Zeng

Computer Science undergraduate student at Victoria University of Wellington.

## License

The project code is licensed under the MIT License. The dataset is subject to its original licensing terms.
