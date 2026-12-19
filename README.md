# Titanic Survival Prediction – Data Cleaning Project

A beginner-friendly Jupyter Notebook that cleans the Titanic passenger dataset using Python, Pandas, NumPy, Matplotlib and Seaborn. The cleaned data is exported as a new CSV file, ready for later analysis or modelling.

## Project Overview

This mini project covers four data-cleaning tasks:

1. **Clean missing data** – find, fill and re-check missing values; remove duplicate rows
2. **Encode categorical columns** – convert `Sex` and `Embarked` into numbers
3. **Visualize age distribution** – histograms using both Matplotlib and Seaborn
4. **Export the cleaned dataset** – save the result as `Titanic_Cleaned.csv`

> This project does **not** include machine learning, feature engineering or extra EDA. It focuses only on data cleaning.

## Dataset

The dataset is **not included** in this repository. You must upload your own Titanic CSV file (for example, the `train.csv` file from the Kaggle Titanic competition). The notebook never generates or downloads data.

Columns used by the notebook: `Age`, `Sex`, `Embarked`, `Fare`. If any of these columns is missing from your file, the related step is skipped with a message instead of crashing.

## What the Notebook Does

| Section | Description |
|---|---|
| 0. Import Libraries | Imports Pandas, NumPy, Matplotlib, Seaborn and detects Google Colab |
| 1. Dataset Upload | Upload via Colab (`files.upload()`) or set a local file path; shows first 5 rows and shape |
| 2. Clean Missing Data | Shows missing values before and after cleaning; removes duplicates |
| 3. Encode Columns | Encodes `Sex` and `Embarked`, then verifies the encoding |
| 4. Visualize Age | Matplotlib histogram and Seaborn histogram with KDE |
| 5. Export CSV | Saves `Titanic_Cleaned.csv` and runs final checks |

### Cleaning Rules

- `Age` → filled with the **median**
- `Embarked` → filled with the **mode** (most common port)
- `Fare` → filled with the **median**
- Other numeric columns with missing values → **median**
- Other text columns with missing values (e.g. `Cabin`) → `"Unknown"`
- Duplicate rows → removed

### Encoding Rules

- `Sex`: `male = 0`, `female = 1`
- `Embarked`: One-Hot Encoding, creating one 0/1 column for each port found in the data (e.g. `Embarked_C`, `Embarked_Q`, `Embarked_S`)

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## How to Run

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload `Titanic_Survival_Prediction_Data_Cleaning.ipynb` (File → Upload notebook).
2. Run the cells from top to bottom.
3. When the upload button appears in Section 1, choose your Titanic CSV file.
4. At the end, `Titanic_Cleaned.csv` is downloaded automatically.

### Option 2: Local Jupyter Notebook

1. Clone this repository:
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn notebook
   ```
3. Place your Titanic CSV file in the same folder as the notebook.
4. Open the notebook:
   ```bash
   jupyter notebook Titanic_Survival_Prediction_Data_Cleaning.ipynb
   ```
5. In Section 1, change `file_path` to your CSV file name (for example `"train.csv"`).
6. Run all cells from top to bottom.
7. `Titanic_Cleaned.csv` is saved in the notebook's working directory.

## Output

- `Titanic_Cleaned.csv` – the cleaned and encoded dataset (saved with `index=False`)
- Two age-distribution charts (Matplotlib and Seaborn)
- Printed checks confirming that the export worked and the original dataset was not changed or overwritten

## Repository Structure

```
├── Titanic_Survival_Prediction_Data_Cleaning.ipynb
└── README.md
```

## Error Handling

The notebook shows a clear message and stops the later steps if:

- the file path is wrong or the file is not found
- no file is uploaded in Colab
- the file is not a CSV, is empty, or cannot be read

## Notes

- The original dataset is never modified; all cleaning is done on a copy.
- The output file will not overwrite the original if both have the same name; the notebook stops with a message instead.
