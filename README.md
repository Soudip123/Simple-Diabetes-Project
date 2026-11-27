# Simple-Diabetes-Project
Goal: Use basic data science steps on the diabetes dataset and build a simple rule that uses Glucose, Vomiting, and Age to decide if a patient may have diabetes.

A beginner-friendly data science project that explores diabetes-related health data, analyzes risk factors, and compares a rule-based prediction method with machine learning models.

## Project Overview

This project uses Python and machine learning to analyze the relationship between patient health measurements and diabetes outcomes.

The project includes data exploration, data cleaning, statistical analysis, feature engineering, risk scoring, glucose cutoff optimization, machine learning, and visualization.

The main objective is to understand how factors such as glucose levels and age are associated with diabetes and how these features can be used to build a simple prediction model.

**Note:** This is an educational project and is not intended for medical diagnosis or treatment decisions.

## Project Objectives

- Explore and understand the diabetes dataset.
- Calculate mean, median, and correlation values.
- Clean missing and invalid data.
- Create a simple diabetes risk scoring system.
- Find an optimized glucose cutoff.
- Train and compare machine learning models.
- Visualize diabetes-related health patterns.
- Test the prediction system using sample patient data.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Interactive development |

## Dataset

The project uses a diabetes dataset stored in `diabetes.csv`.

The dataset contains patient health measurements and a target column called `Outcome`.

Important features include:

- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome

The `Outcome` column represents the diabetes status:

- `0` – No diabetes
- `1` – Diabetes

The notebook also introduces a `Vomiting` feature for its rule-based risk analysis. However, this feature is not available in the original dataset, so it is set to `0` during dataset analysis.

## Project Workflow

### 1. Data Exploration

Load the dataset and examine its structure, number of rows, columns, and statistical information.

### 2. Statistical Analysis

Calculate the mean and median of important features such as Glucose and Age.

### 3. Data Cleaning

Replace impossible zero values in Glucose, BloodPressure, SkinThickness, Insulin, and BMI with missing values.

Fill these missing values using the median of their respective columns.

### 4. Correlation Analysis

Analyze the relationship between different health measurements and diabetes outcomes.

### 5. Diabetes Risk Scoring

Create a simple rule-based system using three risk factors:

- Glucose: 126 mg/dL or higher
- Age: 45 years or older
- Vomiting: Present or absent

Each risk factor contributes one point.

A patient with two or more risk points is classified as likely to have diabetes by the rule.

### 6. Glucose Cutoff Optimization

Test different glucose thresholds between 100 and 180 mg/dL to identify the cutoff that produces the highest accuracy for the rule-based system.

### 7. Machine Learning

Train and compare five classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

The models use Glucose and Age as input features to predict the diabetes outcome.

The notebook uses an 80/20 train-test split and five-fold cross-validation on the training data.

### 8. Data Visualization

Create visualizations to understand:

- Glucose distribution by diabetes outcome
- Age distribution by diabetes outcome
- Correlation between selected health measurements

### 9. New Patient Prediction

Test the rule-based system and trained machine learning model using sample patient data.

The model also calculates the estimated probability of diabetes for each sample.

## Key Findings

The following results are reported in the notebook:

| Analysis | Result |
|---|---|
| Glucose correlation with Outcome | Approximately 0.49 |
| BMI correlation with Outcome | Approximately 0.31 |
| Age correlation with Outcome | Approximately 0.24 |
| Rule-based accuracy | Approximately 67% |
| Optimized glucose cutoff | 140 mg/dL |
| Optimized rule accuracy | Approximately 68.4% |
| Logistic Regression accuracy | Approximately 72% |

Glucose has the strongest positive correlation with diabetes outcome among the analyzed features.

Logistic Regression performs better than the simple rule-based method in the notebook's reported results.

These results are preliminary and should not be interpreted as evidence of clinical accuracy.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the Project Directory

```bash
cd your-repository-name
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 4. Add the Dataset

Place the `diabetes.csv` file in the same directory as the notebook.

### 5. Run the Notebook

```bash
jupyter notebook
```

Open `diabetes_project.ipynb` and run the cells in sequence.

## Project Structure

```text
Diabetes-Prediction/
│
├── diabetes_project.ipynb
├── diabetes.csv
└── README.md
```

## Limitations

- The project uses only Glucose and Age as features for machine learning.
- The rule-based system includes a Vomiting feature that is not present in the original dataset.
- The glucose cutoff is optimized on the full dataset, so its reported accuracy may be optimistic.
- The dataset is limited and may not represent all patient populations.
- The model has not been validated for clinical use.

## Future Improvements

- Add more relevant patient health features to the machine learning model.
- Collect and validate real-world data for additional symptoms.
- Use a separate validation dataset for threshold optimization.
- Evaluate precision, recall, F1-score, and ROC-AUC in addition to accuracy.
- Apply cross-validation and more robust model evaluation.
- Develop a simple web application for educational diabetes risk analysis.

## Disclaimer

This project is developed for educational and learning purposes only. Its predictions are not medical advice, and it should not be used to diagnose diabetes or make healthcare decisions. Consult a qualified healthcare professional for medical evaluation.

## Author

**Soudip Mondal**
BCA Graduate | MCA Student | Aspiring Data Analyst

