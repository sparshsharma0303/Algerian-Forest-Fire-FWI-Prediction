# Algerian Forest Fire Weather Index (FWI) Prediction

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-v1.4.1-orange.svg)](https://scikit-learn.org/stable/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-red.svg)](https://jupyter.org/)

**Repository Link:** [https://github.com/sparshsharma0303/Algerian-Forest-Fire-FWI-Prediction](https://github.com/sparshsharma0303/Algerian-Forest-Fire-FWI-Prediction)

---

## 💡 Project Overview

This repository documents an end-to-end Machine Learning project focused on **predicting the Fire Weather Index (FWI)**, a key metric for quantifying fire danger, using the Algerian Forest Fires dataset.

The project was developed as a comprehensive case study, demonstrating proficiency in all stages of the data science lifecycle: data cleaning, exploratory data analysis (EDA), feature engineering, model training, and hyperparameter tuning for regression tasks.

**Goal:** To build a robust regression model capable of accurately predicting the FWI based on meteorological and FWI component features.

## ⚙️ Data Science Pipeline

The project follows a standard machine learning workflow, executed across two main Jupyter Notebooks:

### **1. Data Cleaning & Feature Engineering (`1.cleaning_the_dataset.ipynb`)**

* **Data Ingestion:** Loaded the raw dataset (`Algerian_forest_fires_dataset_UPDATE.csv`).
* **Data Quality:** Handled missing values, removed problematic header rows, and performed robust data type conversion (coercing non-numeric strings to `NaN` and dropping them).
* **Feature Engineering:**
    * Extracted `day`, `month`, and `year` from the `Date` column.
    * Engineered a new binary feature, **`Region`**, to separate the data from the **Bejaia (0)** and **Sidi-Bel Abbes (1)** regions, addressing the unique structure of the dataset.
* **Exploratory Data Analysis (EDA):** Visualized feature distributions, studied the correlation between weather variables (Temp, RH, Ws, Rain) and the FWI components (DMC, DC, BUI, ISI), and analyzed fire frequency by month and region.

### **2. Model Training & Evaluation (`2.model_training.ipynb`)**

* **Feature Preparation:** Separated the features (`X`) from the target variable (`FWI`).
* **Scaling:** Applied **StandardScaler** to normalize the input features, which is essential for regularization techniques.
* **Model Implementation (Regression):** Trained and evaluated four different linear regression models to find the best fit:
    * **Simple Linear Regression**
    * **Ridge Regression (L2 Regularization)**
    * **Lasso Regression (L1 Regularization)** - *Useful for feature selection.*
    * **Elastic Net (L1 and L2 Hybrid)**
* **Hyperparameter Tuning:** Used **LassoCV** for cross-validated selection of the optimal regularization strength (`alpha`), ensuring a generalized and well-performing model.
* **Evaluation:** Models were compared using **Mean Absolute Error (MAE)** and the **R-squared ($R^2$) Score**.

## 🚀 How to Run the Project Locally

To replicate this analysis, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/sparshsharma0303/Algerian-Forest-Fire-FWI-Prediction.git](https://github.com/sparshsharma0303/Algerian-Forest-Fire-FWI-Prediction.git)
    cd Algerian-Forest-Fire-FWI-Prediction
    ```
2.  **Create a Virtual Environment (Recommended):**
    ```bash
    # For Python 3
    python -m venv venv
    source venv/bin/activate   # On Linux/macOS
    .\venv\Scripts\activate    # On Windows
    ```
3.  **Install Dependencies:** Install all required libraries using the provided `requirements.txt` file.
    ```bash
    pip install -r requirements.txt
    ```
4.  **Run the Notebooks:** Start the Jupyter environment and run the notebooks in order:
    ```bash
    jupyter notebook
    ```
    * Start with `1.cleaning_the_dataset.ipynb`.
    * Proceed to `2.model_training.ipynb`.

## 📂 Repository Contents

| File/Folder | Description |
| :--- | :--- |
| `1.cleaning_the_dataset.ipynb` | Jupyter Notebook containing data preprocessing, cleaning, EDA, and feature engineering. |
| `2.model_training.ipynb` | Jupyter Notebook containing model selection, training, evaluation, and hyperparameter tuning. |
| `Algerian_forest_fires_dataset_UPDATE.csv` | The raw, original dataset used for the project. |
| `Algerian_forest_fires_cleaned_dataset.csv` | The cleaned and processed dataset after executing the first notebook. |
| `requirements.txt` | A list of all Python dependencies required to run the notebooks. |

***
*Developed by a 3rd Year B.Tech CSE-AI Student*
