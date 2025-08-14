# Task: Heart Disease Prediction

## 📌 Objective
The goal of this task is to predict whether a patient has heart disease based on their medical attributes.  
We use a classification model trained on a medical dataset to assist in early detection.

---

## 📂 Dataset
- **Source:** Heart Disease Dataset from Kaggle  
- **Link:** [https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Features Include:**
  - Age
  - Sex
  - Chest pain type
  - Resting blood pressure
  - Serum cholesterol
  - Fasting blood sugar
  - Resting ECG results
  - Maximum heart rate achieved
  - Exercise-induced angina
  - Oldpeak (ST depression)
  - Slope of ST segment
  - Number of major vessels
  - Thalassemia type
- **Target Variable:**
  - `target` → 1 (disease present), 0 (no disease)

---

## 🛠 Steps Performed
1. **Imported required libraries**  
   - `pandas`, `numpy` for data handling  
   - `matplotlib`, `seaborn` for visualization  
   - `sklearn` for model building and evaluation

2. **Data Preprocessing**  
   - Handled missing values  
   - Encoded categorical variables  
   - Scaled numerical features using `StandardScaler`

3. **Exploratory Data Analysis (EDA)**  
   - Visualized correlations using heatmaps  
   - Checked class distribution  
   - Plotted histograms for key features

4. **Model Training**  
   - Applied Logistic Regression, Random Forest, and Gradient Boosting  
   - Split dataset into train-test sets (80-20)

5. **Model Evaluation**  
   - Evaluated accuracy, precision, recall, and F1-score  
   - Plotted confusion matrices

---

## 📊 Key Insights
- Age, chest pain type, and maximum heart rate are strong indicators of heart disease.
- Random Forest achieved the highest accuracy compared to Logistic Regression.
- Balanced datasets improve prediction reliability.

---

## 📷 Sample Visualizations
| Feature Correlation Heatmap | Age Distribution by Target |
| --------------------------- | -------------------------- |
| ![Heatmap](images/heatmap.png) | ![Age Distribution](images/age_distribution.png) |

---

## 📈 Possible Next Steps
- Implement hyperparameter tuning with GridSearchCV.
- Deploy the model using Streamlit for interactive predictions.
- Add SHAP values for explainable AI insights.

---

## 📚 References
1. **Dataset on Kaggle**  
   🔗 [https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)  
2. **Scikit-learn Documentation**  
   🔗 [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)  
3. **Seaborn Documentation**  
   🔗 [https://seaborn.pydata.org/](https://seaborn.pydata.org/)  
4. **Matplotlib Documentation**  
   🔗 [https://matplotlib.org/](https://matplotlib.org/)  

---
