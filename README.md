

# 🧠 Personality Prediction: Introvert vs Extrovert (Machine Learning Project)

This project is an **end-to-end Machine Learning application** that predicts whether an individual is an **Introvert** or **Extrovert** based on behavioral and social activity features.

The project covers the **complete ML pipeline**:

* Data preprocessing
* Model training & comparison
* Detailed evaluation (metrics, confusion matrices, ROC–AUC)
* Model persistence
* Deployment using **Hugging Face Spaces & Gradio**

---

## 🚀 Live Demo

🔗 **Hugging Face Space:**
[https://huggingface.co/spaces/ByteNinja-Official/personality-prediction](https://huggingface.co/spaces/ByteNinja-Official/personality-prediction)

---

## 📌 Project Overview

Personality traits such as introversion and extroversion strongly influence social behavior.
This project uses real-world behavioral indicators such as:

* Time spent alone
* Social event participation
* Social media usage
* Social fatigue

to classify individuals into **Introvert** or **Extrovert** categories using supervised machine learning.

---

## 📊 Dataset Information

* **Source:** Kaggle – *Extrovert vs Introvert Behavior Data*
* **Total Samples:** 2,900
* **Features:** 7 input features + 1 target
* **Target Variable:** `Personality` (Introvert / Extrovert)
* **Class Distribution:**

  * Extrovert ≈ 51%
  * Introvert ≈ 49% (Balanced dataset)

### 🔢 Feature Description

| Feature                   | Description                                |
| ------------------------- | ------------------------------------------ |
| Time_spent_Alone          | Hours spent alone per day                  |
| Stage_fear                | Fear of public speaking (Yes / No)         |
| Social_event_attendance   | Number of social events attended           |
| Going_outside             | Times going outside per week               |
| Drained_after_socializing | Feels drained after socializing (Yes / No) |
| Friends_circle_size       | Number of close friends                    |
| Post_frequency            | Social media posts per week                |
| Personality               | Target label                               |

---

## 🧪 Data Preprocessing

* Missing values handled using **median imputation**
* Binary categorical variables encoded (`Yes → 1`, `No → 0`)
* Target variable encoded using `LabelEncoder`
* Feature scaling applied using `StandardScaler`
* Stratified train-test split (**80% train / 20% test**)

---

## 🤖 Machine Learning Models Used

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)
* Gaussian Naive Bayes

---

## 📈 Model Performance Comparison

**Evaluation Metrics Used:**

* Accuracy
* Precision
* Recall (Sensitivity)
* Specificity
* F1 Score

### 🏆 Performance Summary

| Model                      | Accuracy   | Precision | Recall     | Specificity | F1 Score   |
| -------------------------- | ---------- | --------- | ---------- | ----------- | ---------- |
| **Naive Bayes**            | **0.9172** | 0.8953    | **0.9397** | 0.8960      | **0.9170** |
| **Support Vector Machine** | **0.9172** | 0.8953    | **0.9397** | 0.8960      | **0.9170** |
| K-Nearest Neighbors        | 0.9155     | 0.8923    | 0.9397     | 0.8926      | 0.9154     |
| Logistic Regression        | 0.9052     | 0.8927    | 0.9149     | 0.8960      | 0.9037     |
| Random Forest              | 0.8983     | 0.8912    | 0.9007     | 0.8960      | 0.8959     |
| Decision Tree              | 0.8569     | 0.8373    | 0.8759     | 0.8389      | 0.8562     |

✅ Dataset is balanced
✅ No metric leakage
✅ Consistent results across all evaluations

---

## 📉 ROC Curves & AUC

**ROC–AUC scores observed:**

* SVM ≈ **0.95**
* Random Forest ≈ **0.94**
* KNN ≈ **0.94**
* Logistic Regression ≈ **0.92**
* Naive Bayes ≈ **0.88**

### ROC Curve Visualization

![ROC Curves and AUC](images/roc_curves.png)

---

## 🧮 Confusion Matrices

Confusion matrices were generated for **all models**, showing strong class balance and low misclassification rates.

### Example: Naive Bayes Confusion Matrix

![Naive Bayes Confusion Matrix](images/naive_bayes_cm.png)

### Other Models

**Support Vector Machine**

![SVM Confusion Matrix](images/svm_cm.png)

**Random Forest**

![Random Forest Confusion Matrix](images/random_forest_cm.png)

**Logistic Regression**

![Logistic Regression Confusion Matrix](images/logistic_regression_cm.png)

**Decision Tree**

![Decision Tree Confusion Matrix](images/decision_tree_cm.png)

**K-Nearest Neighbors**

![KNN Confusion Matrix](images/knn_cm.png)

---

## 🏆 Final Model Selection

### ✅ Selected Model: **Gaussian Naive Bayes**

**Why?**

* High accuracy and F1 score
* Excellent recall (low false negatives)
* Lightweight and fast
* Ideal for real-time deployment

Saved artifacts:

* `personality_model.pkl`
* `scaler.pkl`
* `label_encoder.pkl`

---

## 🌐 Deployment

The model is deployed using:

* **Gradio** for UI
* **Hugging Face Spaces** for hosting

### 🧠 App Features

* Interactive user input form
* Real-time prediction
* Input validation
* User-friendly output


---

## 🔮 Sample Prediction

**Input:**

* Time spent alone: 8 hours
* Stage fear: Yes
* Social events: 1
* Going outside: 1
* Drained after socializing: Yes
* Friends: 2
* Posts per week: 1

**Output:**

> 🔮 You are likely an **Introvert**

---

## 🧑‍💻 Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Gradio
* Hugging Face Spaces

---

## 🔒 Source Code Availability

The complete source code for this project is hosted in a **private repository**.
If you would like access for review or collaboration, please **contact me directly via GitHub or LinkedIn**.


---

## 📜 License

This project is licensed under the **Apache License, Version 2.0**.
See the [LICENSE](LICENSE) file for full details.

---

## 🙌 Acknowledgements

* Kaggle dataset: [https://www.kaggle.com/datasets/rakeshkapilavai/extrovert-vs-introvert-behavior-data](https://www.kaggle.com/datasets/rakeshkapilavai/extrovert-vs-introvert-behavior-data)
* Thanks to **rakeshkapilavai** for the dataset

---



