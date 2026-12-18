# Credit Card Fraud Detection

A beginner-friendly Machine Learning project that explores how credit card transactions can be classified as **legitimate** or **fraudulent** using Python and Scikit-learn.

## 1. Project Overview

The goal is to predict whether a transaction is genuine or fraudulent.

The dataset uses the `Class` column as the target:

- `0` = Legitimate transaction
- `1` = Fraudulent transaction

The repository contains Jupyter notebooks for loading the data, preparing a smaller sample, training classification models, and checking their predictions.

## 2. Dataset

This project uses the [Credit Card Fraud Detection dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).

The original dataset contains:

- **284,807** transactions
- **284,315** legitimate transactions
- **492** fraudulent transactions
- **31 columns**, including `Time`, `Amount`, `V1`–`V28`, and `Class`

The `V1`–`V28` columns are anonymized numerical features. The `Class` column identifies the transaction type.

**Important:** The dataset file (`creditcard.csv`) is not included in this GitHub repository. Download it from Kaggle and place it in the project folder before running the local notebook.

## 3. Repository Structure

```text
Credit_card_fraud/
│
├── Credit_Card_Fraud_Detection_Project.ipynb  # Main notebook: Logistic Regression and SVM
├── credit_card.ipynb                          # Notebook: Logistic Regression
└── README.md                                  # Project documentation
```

## 4. How the Project Works

The notebooks follow this basic workflow:

1. **Load the data** – Read `creditcard.csv` into a Pandas DataFrame.
2. **Separate transaction classes** – Split the data into legitimate and fraudulent transactions using the `Class` column.
3. **Prepare a smaller sample** – Select 1,000 legitimate transactions and include all 492 fraudulent transactions. This creates a sample of 1,492 transactions.
4. **Prepare the model data** – Use the transaction features as inputs (`X`) and `Class` as the target (`y`).
5. **Split the data** – Use 75% for training and the remaining 25% for testing.
6. **Train and predict** – Train the classification model and predict the class of the test transactions.
7. **Evaluate predictions** – Display accuracy and a confusion matrix.

### Models included

- **Logistic Regression:** Used in both notebooks to classify transactions.
- **Support Vector Machine (SVM):** Also used in `Credit_Card_Fraud_Detection_Project.ipynb`. This notebook applies `StandardScaler` before training the SVM model.

## 5. How to Run the Project

### Option A: Run locally on Windows

**Step 1 – Clone the repository**

Open PowerShell or the VS Code terminal and run:

```bash
git clone https://github.com/PrajeetDesai/Credit_card_fraud.git
cd Credit_card_fraud
```

**Step 2 – Create and activate a virtual environment**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Step 3 – Install the required packages**

```bash
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

**Step 4 – Download the dataset**

1. Open the [Kaggle dataset page](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
2. Download and extract the dataset.
3. Copy `creditcard.csv` into the `Credit_card_fraud` folder, next to the notebooks.

Your folder should look like this:

```text
Credit_card_fraud/
├── creditcard.csv
├── Credit_Card_Fraud_Detection_Project.ipynb
├── credit_card.ipynb
└── README.md
```

**Step 5 – Start Jupyter Notebook**

```bash
jupyter notebook
```

A browser tab will open. Select **`credit_card.ipynb`** to run the local version. Use **Cell → Run All** (or run the cells from top to bottom).

> `Credit_Card_Fraud_Detection_Project.ipynb` includes a Google Colab file-upload cell (`from google.colab import files`). For local execution, use `credit_card.ipynb`, or remove/skip that Colab-only upload cell after placing `creditcard.csv` in the project folder.

### Option B: Run the main notebook in Google Colab

1. [Open the main notebook in Google Colab](https://colab.research.google.com/github/PrajeetDesai/Credit_card_fraud/blob/main/Credit_Card_Fraud_Detection_Project.ipynb).
2. Run the notebook cells from top to bottom.
3. When the upload cell appears, select your `creditcard.csv` file.

Google Colab runs notebooks in the browser, so you do not need to install Jupyter locally.

## 6. What You Will See

After running the notebooks, you will see:

- Model predictions for the test transactions.
- An accuracy score.
- A confusion-matrix heatmap showing correct and incorrect predictions.

A confusion matrix helps show which legitimate and fraudulent transactions the model classified correctly or incorrectly.

## 7. Important Notes and Limitations

- **The notebooks use a sample, not the full dataset, for model training.** They select 1,000 legitimate transactions and all 492 fraudulent transactions. The original dataset is much more imbalanced, so the sample does not represent the real transaction distribution.
- The train/test split and legitimate-transaction sampling do not set a fixed random seed. Results can therefore change between runs.
- Accuracy alone does not tell the full story for fraud detection. The confusion matrix should also be checked; precision, recall, and F1-score would provide additional evaluation.
- This repository contains Jupyter notebooks only. It does not currently include a web application, REST API, deployment setup, or a saved model file.
- This is an educational project, not a production-ready fraud detection system.

## 8. Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook / Google Colab

## 9. Learning Resources

- [Credit Card Fraud Detection dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- [Google Colab – Getting Started](https://colab.research.google.com/notebooks/intro.ipynb)
- [Jupyter Notebook installation guide](https://jupyter.org/install)
- [Scikit-learn – Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [Scikit-learn – Confusion Matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)
