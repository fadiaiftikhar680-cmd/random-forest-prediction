# Petrol Consumption Prediction using Random Forest Regression

A machine learning project that predicts **petrol consumption** in different U.S. states using **Random Forest Regression**, based on factors like petrol tax, average income, paved highways, and the percentage of the population with a driver's license.

## 📌 Problem Statement

Build a program that trains a Random Forest Regressor on a user-provided dataset, evaluates its performance, and then takes new feature values from the user to predict the target variable interactively.

## 📊 Dataset

`Dataset.csv` contains 48 records with the following columns:

| Column | Description |
|---|---|
| `Petrol_tax` | Petrol tax (cents per gallon) |
| `Average_income` | Average income of the population |
| `Paved_Highways` | Length of paved highways (miles) |
| `Population_Driver_licence(%)` | Percentage of population with a driver's license |
| `Petrol_Consumption` | Target variable — petrol consumption (millions of gallons) |

## 🛠️ Tech Stack

- Python 3
- [pandas](https://pandas.pydata.org/) & [numpy](https://numpy.org/) – data loading & manipulation
- [matplotlib](https://matplotlib.org/) – visualization
- [scikit-learn](https://scikit-learn.org/) – train/test split, Random Forest Regressor, evaluation metrics

## 📦 Installation

Clone the repository and install the required dependencies:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install pandas numpy matplotlib scikit-learn
```

## 🚀 Usage

Open and run `Model.ipynb` in Jupyter Notebook or Jupyter Lab:

```bash
jupyter notebook Model.ipynb
```

Run the cells in order. The notebook will:

1. Ask you to enter the dataset filename and the target column name
2. Load the dataset and display the first 5 rows
3. Split the data into features (X) and target (y)
4. Split the data into training (80%) and testing (20%) sets
5. Train a `RandomForestRegressor` model
6. Predict on the test set and display evaluation metrics (MAE, MSE, R² Score)
7. Ask you to enter new feature values, then predict and display the petrol consumption for that input

## 📈 Model

The model uses scikit-learn's `RandomForestRegressor`, an ensemble method that builds multiple decision trees and averages their predictions for more robust and accurate results compared to a single decision tree.

## 📂 Project Structure

```
.
├── Dataset.csv       # Petrol consumption dataset
├── Model.ipynb        # Main notebook with the full workflow
└── README.md           # Project documentation
```

## 📄 License

This project is open source and available for personal or educational use.
