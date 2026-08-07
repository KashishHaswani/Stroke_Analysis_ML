# 🧠 Stroke Risk Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the likelihood of a stroke using patient healthcare data. The workflow demonstrates a complete machine learning pipeline, starting from data exploration and preprocessing to model training, evaluation, and comparison.

The project is built using Python and popular data science libraries, making it suitable for beginners while following industry-standard practices.

---

## 🎯 Objective

The objective of this project is to build a classification model that predicts whether a patient is at risk of stroke based on demographic, lifestyle, and medical information.

---

## 📂 Dataset

The dataset contains patient health records with attributes such as:

* Gender
* Age
* Hypertension
* Heart Disease
* Ever Married
* Work Type
* Residence Type
* Average Glucose Level
* BMI
* Smoking Status
* Stroke (Target Variable)

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Loading

* Imported the healthcare stroke dataset using Pandas.

### 2. Data Exploration

* Dataset shape
* Dataset information
* Statistical summary
* Missing value analysis
* Duplicate record check

### 3. Data Cleaning

* Removed unnecessary `id` column
* Filled missing BMI values using the median
* Checked and handled duplicate records

### 4. Exploratory Data Analysis (EDA)

Visualizations created include:

* Missing Value Heatmap
* Stroke Distribution
* Age Distribution
* Stroke vs Gender
* Age vs Stroke (Box Plot)
* BMI Distribution
* Correlation Heatmap

### 5. Data Preprocessing

* Train-Test Split
* Identification of Numerical and Categorical Features
* One-Hot Encoding for categorical variables
* Standard Scaling for numerical features

### 6. Machine Learning Models

The following classification algorithms were implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

### 7. Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

### 8. Model Comparison

Performance of all models was compared to identify the best-performing algorithm.

---

## 📈 Key Insights

* Older patients have a higher probability of stroke.
* Patients with higher average glucose levels show increased stroke risk.
* BMI and existing medical conditions contribute to stroke prediction.
* The dataset is imbalanced, with significantly fewer stroke cases than non-stroke cases.
* Random Forest generally provides better predictive performance than the other implemented models.

---

## 📁 Project Structure

```text
Stroke-Risk-Prediction/
│
├── strokeML.ipynb
├── healthcare-dataset-stroke-data.csv
├── README.md
└── images/ (optional - graphs/screenshots)
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone <repository-link>
```

2. Navigate to the project directory.

```bash
cd Stroke-Risk-Prediction
```

3. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Open the notebook.

```bash
jupyter notebook strokeML.ipynb
```

5. Run all cells sequentially.

---

## 📚 Skills Demonstrated

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis
* Feature Engineering
* One-Hot Encoding
* Feature Scaling
* Machine Learning Classification
* Model Evaluation
* Data Visualization
* Healthcare Data Analysis

---

## 🔮 Future Improvements

* Handle class imbalance using SMOTE.
* Perform Hyperparameter Tuning with GridSearchCV.
* Implement Cross Validation.
* Plot ROC-AUC Curve.
* Save the trained model using Pickle or Joblib.
* Deploy the model using Flask or Streamlit.

---

## 👩‍💻 Author

**Kashish**

Final Year Student | Aspiring Data Analyst & Machine Learning Enthusiast

If you found this project useful, feel free to ⭐ this repository and connect with me on LinkedIn.
