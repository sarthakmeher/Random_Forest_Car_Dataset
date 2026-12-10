
# Car Evaluation Using Random Forest Classification

## Project Overview
This project uses a Random Forest Classifier to predict the acceptability of a car based on its buying price, maintenance cost, number of doors, passenger capacity, luggage boot size, and safety rating.

## Dataset
**File:** `car_evaluation.csv`

The dataset contains 1,728 records and 7 columns.

| Feature | Description |
|---|---|
| buying | Buying price |
| maint | Maintenance cost |
| doors | Number of doors |
| persons | Passenger capacity |
| lug_boot | Luggage boot size |
| safety | Safety rating |
| class | Car evaluation (Target) |

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Handling categorical variables using ordinal encoding
4. Exploratory Data Analysis (EDA)
5. Splitting data into training and testing sets
6. Training Random Forest Classifier
7. Model evaluation
8. Confusion matrix visualization
9. Prediction on new car data

## Machine Learning Algorithm
**Random Forest Classifier**

The model uses multiple decision trees and combines their predictions to improve classification performance.

## Model Evaluation

| Metric | Score |
|---|---:|
| Accuracy | 97.98% |
| Weighted Precision | 98.14% |
| Weighted Recall | 97.98% |
| Weighted F1-Score | 97.97% |

## Target Classes
- `unacc` – Unacceptable
- `acc` – Acceptable
- `good` – Good
- `vgood` – Very Good

## Example Prediction
The notebook tests a sample car using its buying price, maintenance cost, doors, passenger capacity, luggage boot size, and safety rating.

**Recorded Prediction:** Unacceptable

## Project Structure
```text
Car-Evaluation-Random-Forest/
│
├── Random_Forest_Car_Dataset.ipynb
├── car_evaluation.csv
└── README.md
```

## Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## How to Run
1. Clone the repository.
2. Open the project in Jupyter Notebook.
3. Keep the CSV file and notebook in the same folder.
4. Execute all notebook cells.

## Future Improvements
- Hyperparameter tuning
- Cross-validation
- Comparison with other classification algorithms
- Improved model generalization

## Disclaimer
This project is developed for educational purposes and demonstrates a machine learning classification workflow.
