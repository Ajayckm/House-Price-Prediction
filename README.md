# House Price Prediction Using Machine Learning: Development and Evaluation of the Ames Housing Price Estimator


**M516 Business Project in Big Data & AI**  
**GISMA University of Applied Sciences**

## Project Overview

This project develops a machine learning-based residential house price estimator using the Ames Housing dataset. It analyses historical property transactions, compares multiple regression algorithms, builds a validation-weighted ensemble model, and evaluates prediction performance using independent random and chronological test datasets.

The project also provides an interactive Gradio application that supports individual property estimates and batch CSV predictions.

**Project scope:** Historical residential sale-price estimation in Ames, Iowa. This prototype is not intended to provide current market valuations, mortgage decisions, or rental forecasts.

## Objectives

- Acquire and explore the Ames Housing dataset.
- Perform data cleaning, preprocessing and feature engineering.
- Analyse missing values and relationships between property characteristics and sale prices.
- Compare multiple machine learning regression algorithms.
- Select an ensemble model using cross-validation.
- Evaluate model performance using independent holdout datasets.
- Estimate prediction uncertainty using calibrated prediction intervals.
- Develop an interactive Gradio application for property price estimation.

## Dataset

**Dataset:** Ames Housing Dataset

**Source:** [Kaggle – Ames Housing Dataset](https://www.kaggle.com/datasets/marcopale/housing)

- Original records: 2,930 residential transactions.
- Original features: 82 columns.
- Historical period: 2006–2010.
- Target variable: `SalePrice`.

The dataset is downloaded programmatically through the project notebook.

## Technology Stack

- Python
- Google Colab
- Jupyter Notebook
- NumPy and Pandas
- Scikit-learn
- CatBoost
- XGBoost
- LightGBM
- SciPy
- Matplotlib and Seaborn
- Joblib
- Gradio

## Project Workflow

1. Data acquisition and validation.
2. Exploratory data analysis.
3. Data cleaning and preprocessing.
4. Feature engineering.
5. Training and comparison of regression models.
6. Cross-validation and ensemble selection.
7. Prediction interval calibration.
8. Independent model evaluation.
9. Feature importance and historical market analysis.
10. Gradio application development and testing.

## Machine Learning Models

The project compares the following approaches:

- Median Baseline
- Ridge Regression
- Extra Trees Regressor
- CatBoost Regressor
- XGBoost Regressor
- LightGBM Regressor
- Validation-weighted Ensemble

The selected ensemble combines CatBoost, Extra Trees and XGBoost predictions.

## Model Evaluation Results

| Metric | Random Holdout | Temporal Holdout (2010) |
|---|---:|---:|
| R² | 0.9423 | 0.9234 |
| MAE | $12,075 | $13,734 |
| RMSE | $17,835 | $20,619 |
| MAPE | 7.05% | 9.96% |
| RMSLE | 0.0986 | 0.1534 |
| 90% Interval Coverage | 91.12% | 84.75% |

The results demonstrate strong predictive performance on the historical test datasets. However, temporal performance and prediction interval coverage differ from random holdout performance.

## Application Features

The Gradio application provides five main sections:

- Property Estimate
- Batch CSV Prediction
- Model Evaluation
- Market Insights
- Project Export

The application supports individual property estimation, batch processing, prediction intervals and historical market analysis.

## Repository Structure

```text
Business-Project-in-Big-Data-AI/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── Ames_Housing_Price_Prediction.ipynb
│
├── reports/
│   ├── M516_Business_Project_Report.docx
│   └── Supporting_Metrics_and_Market_Analysis.docx
│
├── docs/
│   └── architecture.md
│
├── models/
│   └── README.md
│
├── outputs/
│   └── README.md
│
├── screenshots/
│   └── README.md
│
└── tests/
    └── README.md
```

## Installation and Execution

The recommended execution environment is Google Colab.

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Execute the notebook cells sequentially.
4. Install the required Python packages when prompted.
5. Allow the notebook to download the dataset.
6. Run the data preparation, training, evaluation and application sections.
7. Launch the Gradio demonstration.

For local execution, install the dependencies listed in `requirements.txt` and run the notebook using Jupyter.

## Limitations and Future Improvements

- Incorporate more recent housing transactions.
- Evaluate geographic generalisation using additional locations.
- Perform forward-chaining validation over multiple years.
- Improve prediction interval calibration as market conditions change.
- Improve property-level model explanations.
- Extend validation of property input combinations.
- Develop a permanently hosted production application.

## Academic Project Documentation

The complete academic report and supplementary analysis are available in the `reports/` directory.

## References

The academic references used in this project are documented in the main project report.

Dataset reference: [Ames Housing Dataset – Kaggle](https://www.kaggle.com/datasets/marcopale/housing).

## Responsible Use

This project is an academic machine learning prototype based on historical residential sales. Predictions are estimates and should not replace professional property valuations or current market research.
