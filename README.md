# S&P 500 Return Prediction

**Authors:** Hardy Andres Reinhold, Karl Laine, Rein Urmet

**Motivation:** Learn more about financial markets while applying machine learning techniques.

**Goal:** Design and implement a model capable of predicting the next day’s excess market return and translating these predictions into a trading strategy that respects a predefined volatility constraint.

---

## Contents

The repository contains code for models and data preprocessing.

### Data Files

| File                  | Description                                           |
| --------------------- | ----------------------------------------------------- |
| `train.csv`           | Kaggle-provided training dataset                      |
| `test.csv`            | Kaggle-provided test dataset                          |
| `data_preprocess.csv` | Processed training data after cleaning and imputation |
| `unique_values.txt`   | Reference file showing unique values in each column   |
| `requirements.txt`    | List of Python dependencies required for the project  |

### Code

| Folder/File  | Description                                                                            |
| ------------ | -------------------------------------------------------------------------------------- |
| `Models/`    | Contains different models tried on the processed dataset, including evaluation scripts |
| `data.ipynb` | Jupyter notebook for data exploration, preprocessing, and initial analysis             |

---

## Notes

* The primary target variable is `forward_returns` — the next-day return of the S&P 500.
* Preprocessing includes handling missing values for time-sensitive features (Price, Market, Volatility, Momentum) using forward/backward fill and removing irrelevant or redundant columns.
* Evaluation metrics for models include MSE and R² for regression performance.

---

## How to run the project

* Execute all cells in data.ipynb to prepare the dataset.
* After that, open and run any notebook inside the Models/ folder to see the model outputs.
