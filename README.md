# Student Teamwork Prediction using Logistic Regression

## 📌 Project Overview
This project implements a **Logistic Regression** model to predict whether a student has **worked in teams or not** based on academic performance and skill-related features. The objective is to demonstrate the complete machine learning workflow for a **binary classification problem** using Python and Google Colab.

---

## 📊 Dataset Description
The dataset used in this project is a **student placement dataset** containing academic scores and behavioral attributes.

**Key features used:**
- Percentage in Programming Concepts  
- Percentage in Software Engineering  
- Percentage in Computer Networks  
- Percentage in Electronics Subjects  
- Percentage in Computer Architecture  
- Percentage in Mathematics  
- Communication Skills  
- Hours working per day  

**Target Variable:**
- **Worked in teams ever?**
  - `1` → Yes  
  - `0` → No  

---

## 🧠 Methodology
The following steps were performed in this project:

1. Imported required Python libraries
2. Loaded and explored the dataset using Pandas
3. Selected relevant features and target variable
4. Applied feature scaling using StandardScaler
5. Split the data into training (80%) and testing (20%) sets
6. Trained a Logistic Regression model
7. Evaluated the model using:
   - Accuracy
   - Confusion Matrix
   - Classification Report
8. Visualized performance using:
   - Confusion matrix heatmap
   - Learning curve
   - Precision, Recall, and F1-score bar charts
   - Confusion matrix component breakdown

---

## 📈 Results
- **Model Accuracy:** 49.15%
- **Error Rate:** 50.85%
- A valid **2×2 confusion matrix** was obtained, confirming correct binary classification.
- Learning curve analysis shows that the model is underfitting, indicating scope for improvement.

---

## 🔍 Observations
- The model follows the correct Logistic Regression pipeline.
- Performance is moderate due to weak correlation between features and the target variable.
- Visualizations provide clear insights into model behavior and errors.

---

## 🚀 Future Scope
The model performance can be improved by:
- Selecting more relevant features
- Applying feature engineering techniques
- Trying advanced algorithms such as Random Forest or Gradient Boosting
- Performing hyperparameter tuning

---

## 🛠 Tools & Technologies
- Python
- Google Colab
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## 📁 Project Structure
