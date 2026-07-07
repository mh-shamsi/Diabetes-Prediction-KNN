# 🩺 Diabetes Prediction using K-Nearest Neighbors (KNN)

A Machine Learning classification project that predicts whether a patient has diabetes using the **K-Nearest Neighbors (KNN)** algorithm. The project demonstrates the complete workflow from data preprocessing to model evaluation using the Pima Indians Diabetes Dataset.

---

## 📌 Project Overview

The objective of this project is to build a classification model capable of predicting diabetes based on patients' medical information.

The project includes:

* Data preprocessing
* Feature scaling
* Model training with KNN
* Selecting the optimal number of neighbors (K)
* Model evaluation using classification metrics
* Performance visualization

---

## 📂 Dataset

The dataset contains medical measurements collected from female patients.

### Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

### Target

| Value | Meaning      |
| ----: | ------------ |
|     0 | Non-Diabetic |
|     1 | Diabetic     |

---

## ⚙️ Workflow

1. Import required libraries
2. Load the dataset
3. Explore the data
4. Split data into training and testing sets
5. Scale features using **StandardScaler**
6. Train the **KNeighborsClassifier**
7. Test multiple values of **K**
8. Visualize model accuracy
9. Evaluate the final model

---

## 📊 Evaluation Metrics

The model performance is evaluated using:

* Accuracy Score
* Jaccard Score
* F1-Score


---

## 🛠 Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/mh-shamsi/Diabetes-Prediction-KNN.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 📌 Skills Demonstrated

* Data Preprocessing
* Feature Scaling
* Classification
* K-Nearest Neighbors (KNN)
* Model Evaluation
* Hyperparameter Selection
* Data Visualization

---

## 🔮 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Compare KNN with Logistic Regression
* Compare KNN with Decision Tree
* Compare KNN with Random Forest
* Deploy the model using FastAPI or Flask

---

## ⭐ If you found this project useful, please consider giving it a star.
