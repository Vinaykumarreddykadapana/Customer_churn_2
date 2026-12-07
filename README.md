# Customer Churn Prediction Using Databricks

## Project Overview

An end-to-end machine learning project designed to predict telecommunications customer churn and support proactive customer retention strategies using Databricks Free Edition.

## Business Objective

- Identify customers with a high probability of churn.
- Understand factors associated with customer churn.
- Estimate potential monthly revenue exposure.
- Support data-driven customer retention decisions.

## Technology Stack

- Databricks Free Edition
- Unity Catalog
- PySpark
- Delta Lake
- Python
- Pandas and NumPy
- Scikit-learn
- MLflow
- Databricks SQL
- Databricks Jobs
- GitHub

## Project Architecture

Raw CSV → Unity Catalog Volume → Bronze Layer → Silver Layer → Feature Engineering → Model Training → MLflow Model Registry → Batch Inference → Gold Layer → SQL Dashboard

## Dataset

IBM Telco Customer Churn Dataset

- 7,043 customer records
- 21 original columns
- Binary classification target
- Historical churn rate: approximately 26.54%

Source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Data Engineering

- Implemented Medallion Architecture using Delta Lake.
- Ingested raw customer records using PySpark.
- Performed data cleaning, type conversion and validation.
- Created Bronze, Silver and Gold Delta tables.

## Machine Learning

The following classification algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

Implemented stratified train-test splitting, missing-value imputation, standardisation, one-hot encoding, cross-validation and hyperparameter optimisation.

## Model Performance

| Metric | Final Model |
|---|---|
| Selected Algorithm | Add actual result |
| Accuracy | Add actual result |
| Precision | Add actual result |
| Recall | Add actual result |
| F1 Score | Add actual result |
| ROC-AUC | Add actual result |

## MLOps

- MLflow experiment tracking
- Model parameter and metric logging
- Unity Catalog model registration
- Model versioning and aliases
- Batch inference
- Automated notebook workflows

## Business Intelligence

The SQL dashboard provides customer risk segmentation, historical churn analysis, estimated revenue exposure and high-risk customer identification.

## Dashboard

![Customer Churn Dashboard](docs/customer_churn_dashboard.png)

## Automated Workflow

![Databricks Workflow](docs/databricks_workflow.png)

## How to Run

1. Create a Databricks Free Edition workspace.
2. Import the project notebooks.
3. Execute the project setup notebook.
4. Upload the Telco Customer Churn dataset.
5. Execute the notebooks in numerical order.
6. Register the selected machine learning model.
7. Generate batch predictions.
8. Configure the SQL dashboard and automated workflow.

## Limitations

This project uses a historical public dataset for demonstration. Production deployment would require fresh customer data, temporal validation, model monitoring, probability calibration and business-driven risk thresholds.

## Author

Vinay Kumar Reddy Kadapana# Customer_churn_2
