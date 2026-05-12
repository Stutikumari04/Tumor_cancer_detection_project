# Breast Cancer Detection using Machine Learning

An intelligent system to classify breast tumors as **Benign** or **Malignant** using the **Wisconsin Breast Cancer Dataset** and Machine Learning models.


## Project Overview

This project aims to build accurate predictive models for early detection of breast cancer by analyzing cell nucleus features from fine needle aspirate (FNA) images. The model helps in assisting medical professionals in making faster and more reliable diagnoses.

### Objective
To classify tumors as **Malignant (M)** or **Benign (B)** with high accuracy using various machine learning algorithms.


## Dataset

- **Dataset**: Wisconsin Breast Cancer Dataset (Original)
- **Number of Instances**: 569
- **Number of Features**: 32 (30 real-valued features + ID + Diagnosis)
- **Target Variable**: `diagnosis` (M = Malignant, B = Benign)

**Key Features include:**
- Radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension (mean, standard error, and worst values)



## Technologies Used

- **Python**
- **Pandas** & **NumPy** (Data Manipulation)
- **Matplotlib** & **Seaborn** (Data Visualization)
- **Scikit-learn** (Machine Learning)
- **Jupyter Notebook**

## Exploratory Data Analysis (EDA)

The notebook includes:
- Dataset overview and statistical summary
- Distribution of Benign vs Malignant cases
- Feature correlation analysis
- Visualization of key features (mean, SE, worst)
- Handling missing values and data cleaning

##  Model Comparison

Three machine learning models were trained and evaluated on the **Wisconsin Breast Cancer Dataset** for classifying tumors as **Malignant (M)** or **Benign (B)**.

### Models Evaluated
- **Logistic Regression**
- **Support Vector Classifier (SVC)**
- **Random Forest Classifier**

### Performance Comparison

| Model                        | Accuracy   | Precision (Malignant) | Recall (Malignant) | F1-Score (Malignant) | Key Observation                          | Recommendation |
|-----------------------------|------------|-----------------------|--------------------|----------------------|------------------------------------------|----------------|
| **Logistic Regression**     | **~95-96%** | High                  | **Highest**        | **Best**             | Excellent at detecting actual cancers    | **Best Overall**  |
| **Support Vector Classifier** | ~94-96%   | Very High             | Lower              | Good                 | High precision but misses more cancers   | Good (if precision prioritized) |
| **Random Forest**           | 89.47%     | 0.91                  | 0.59               | 0.71                 | Lowest recall – misses many malignant cases | Not recommended currently |

### **Important Medical Insight**

In breast cancer detection, **Recall for the Malignant class** is the most critical metric.  
A low Recall means the model is missing real cancer cases (**false negatives**), which can be life-threatening.

- **Logistic Regression** shows the **highest Recall** for Malignant tumors → It correctly identifies more cancer cases.
- **SVC** performed well on overall accuracy and precision in some configurations, but the confusion matrix revealed **weaker Recall** for the Malignant class.
- **Random Forest** had the lowest Recall (0.59), making it the least suitable in its current form.

## Final Recommendation

**Best Model for this Project: Logistic Regression**

**Why?**
- Highest Recall for Malignant cases (catches more cancers).
- Very good balance of Precision and Recall.
- Simple, fast, interpretable, and reliable on this dataset.
- Better suited for medical screening where **missing a cancer case is more dangerous** than a few extra false alarms.

**SVC** can be considered as a strong alternative if you prioritize very high precision (fewer false positives), but currently Logistic Regression is the safer and more effective choice based on the confusion matrix analysis.

**Random Forest** needs significant hyperparameter tuning (or more advanced techniques like SMOTE) before it can compete.

---

### Dataset
**Kaggle** : 
  [https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)

### Presented By : Stuti Kumari

