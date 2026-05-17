# Used Car Price Prediction — Machine Learning Project

> A machine learning project that analyzes used car listings to predict car prices and classify cars into price categories using regression and classification models.

---

## Project Overview

This project uses a real-world used car dataset containing more than 72,000 car listings.  
The project focuses on the complete machine learning workflow including:

- Data cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Regression
- Classification
- Hyperparameter tuning
- Model evaluation

The goal was to predict:
1. Exact car prices (Regression)
2. Car price category (Classification)

---

## Dataset

The dataset contains used car listings from multiple brands including:
- Audi
- BMW
- Ford
- Volkswagen
- Toyota
- Hyundai
- Skoda

### Dataset Shape
- Rows: 72,435
- Columns: 10

### Features

| Feature | Description |
|---------|-------------|
| model | Car model |
| year | Manufacturing year |
| price | Car price in GBP |
| transmission | Transmission type |
| mileage | Total miles driven |
| fuelType | Fuel type |
| tax | Annual road tax |
| mpg | Miles per gallon |
| engineSize | Engine size in litres |
| Make | Car brand |

---

## Data Quality Issues

The dataset contained several real-world problems:
- Around 3,600 missing values per column
- Extreme outliers in price and mileage
- Right-skewed distributions
- Mixed car brands and categories

---

## Data Cleaning

The following preprocessing steps were applied:

### Missing Values
- Removed rows with missing:
  - price
  - Make
  - transmission
  - fuelType

- Imputed:
  - engineSize
  - mileage
  - year

using group median values.

### Outlier Removal
Outliers were removed using the IQR method for:
- price
- mileage

### Feature Engineering
- Applied square root transformation on mileage to reduce skewness.
- Used One-Hot Encoding for categorical variables.
- Applied feature scaling using StandardScaler.

### Final Dataset
- Final clean dataset size: 54,507 rows

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

---

## Exploratory Data Analysis (EDA)

The EDA phase included:
- Distribution analysis
- Correlation heatmaps
- Outlier visualization
- Missing value analysis
- Brand-based price comparisons
- Mileage and engine size analysis

---

# Machine Learning Models

## Regression Task

The regression task predicts the exact car price.

### Models Used
- Linear Regression

### Regression Results

| Metric | Value |
|--------|-------|
| MAE | £2,355 |
| RMSE | £3,097 |
| R² Score | 0.7899 |

### Important Features
- engineSize → strongest positive correlation
- year → newer cars are more expensive
- mileage → higher mileage reduces price

---

## Classification Task

The classification task predicts car price category:
- Cheap
- Moderate
- Expensive

### Model Used
- K-Nearest Neighbors (KNN)

### Hyperparameter Tuning
Used:
- GridSearchCV
- 5-Fold Cross Validation

### Best Parameters
- k = 13
- distance metric = Manhattan

### Classification Results

| Metric | Value |
|--------|-------|
| Accuracy | 81.84% |
| Precision | 82.13% |
| Recall | 81.84% |
| F1-Score | 81.95% |

---

## Price Categories

| Category | Price Range |
|----------|-------------|
| Cheap | < £11,495 |
| Moderate | £11,495 – £17,695 |
| Expensive | > £17,695 |

The categories were created using percentile-based thresholds.

---

## Experiments & Sensitivity Analysis

Several experiments were performed to analyze model behavior.

| Experiment | Result |
|------------|--------|
| Without feature scaling | KNN performance dropped significantly |
| Without engineSize | Regression performance decreased noticeably |
| Using fixed thresholds | Accuracy increased but caused class imbalance |

---

## Key Insights

- Real-world datasets contain many inconsistencies and missing values.
- Feature scaling is critical for distance-based models like KNN.
- Engine size is one of the most important features for predicting price.
- Percentile-based class boundaries are more balanced than fixed thresholds.
- Feature engineering improved model performance significantly.


## How to Run

### Clone Repository

```bash
git clone https://github.com/hamo229/car-price-prediction-ml.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```


## What I Learned

Through this project I learned:
- Handling messy real-world datasets
- Data preprocessing techniques
- Outlier detection and removal
- Regression and classification workflows
- Hyperparameter tuning using GridSearchCV
- Importance of feature scaling
- Model evaluation and interpretation

---

## Notes

This project was created as part of a machine learning assignment for practicing:
- Data Cleaning
- Exploratory Data Analysis
- Regression
- Classification
- Feature Engineering
- Model Evaluation
