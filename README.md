# South Carolina Real Estate Hyperparameter Tuning

## Project Overview

This project develops a machine learning model to predict residential real estate listing prices in South Carolina. The primary objective is to investigate the impact of hyperparameter tuning on model performance.

A baseline Random Forest Regressor is first trained using default settings. Grid Search Cross-Validation is then used to identify an optimal set of hyperparameters. The performance of the baseline and tuned models is compared using standard regression evaluation metrics.

---

## Research Question

> How much does hyperparameter tuning improve the prediction accuracy of a real estate price prediction model?

---

## Dataset

The dataset contains residential property listings from South Carolina and includes information such as:

- Property type
- Square footage
- Number of bathrooms
- Number of bedrooms
- Number of stories
- Year built
- Listing price

### Target Variable

- `listPrice`

### Predictor Variables

- `type`
- `sqft`
- `baths`
- `beds`
- `stories`
- `year_built`

---

## Project Structure

```text
south-carolina-real-estate-hyperparameter-tuning/
│
├── data/
│   └── realestate_data_southcarolina_2025.csv
│
├── notebooks/
│   └── real_estate_hyperparameter_tuning.ipynb
│
├── README.md
│
└── requirements.txt
```

---

## Methodology

### 1. Problem Statement

Define the prediction task and establish the research question regarding hyperparameter tuning.

### 2. Dataset Overview

Explore the dataset structure, dimensions, data types, and missing values.

### 3. Data Preparation

- Remove missing target values
- Drop highly incomplete features
- Handle missing data
- Encode categorical variables
- Split data into training and testing sets

### 4. Baseline Model

Train a Random Forest Regressor using default hyperparameters.

### 5. Hyperparameter Tuning

Apply Grid Search Cross-Validation to optimize:

- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`

### 6. Results Comparison

Compare baseline and tuned model performance.

### 7. Conclusion

Evaluate whether hyperparameter tuning improved predictive performance.

---

## Model

### Baseline Model

- Random Forest Regressor
- Default hyperparameters

### Tuned Model

Best hyperparameters discovered through Grid Search:

```python
{
    'model__max_depth': 10,
    'model__min_samples_leaf': 4,
    'model__min_samples_split': 2,
    'model__n_estimators': 100
}
```

---

## Results

| Model | RMSE | MAE | R² |
|---------|---------:|---------:|---------:|
| Baseline Random Forest | 430,518.18 | 198,877.91 | 0.5513 |
| Tuned Random Forest | 440,971.29 | 198,359.46 | 0.5293 |

### Key Findings

- Hyperparameter tuning slightly improved MAE.
- Hyperparameter tuning increased RMSE.
- Hyperparameter tuning reduced R².
- The baseline Random Forest model achieved the strongest overall performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- JupyterLab

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/south-carolina-real-estate-hyperparameter-tuning.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

---

## Requirements

```text
pandas
numpy
scikit-learn
jupyterlab
```

---

## Conclusion

This project demonstrates the application of machine learning and hyperparameter tuning for real estate price prediction. While Grid Search Cross-Validation successfully identified an alternative set of hyperparameters, the tuned model did not outperform the baseline Random Forest model on the testing dataset. The results illustrate that hyperparameter tuning is a valuable process for model optimization, but it does not always guarantee improved predictive performance.