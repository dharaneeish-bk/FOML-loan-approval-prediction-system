<div align="center">

# Loan Approval Prediction System

### Predict. Evaluate. Decide. Smarter Lending.

A machine learning-powered full-stack web application that evaluates applicant creditworthiness, predicts loan approval outcomes, and provides calibrated confidence scores with key factor analysis.

<br>

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Powered-blueviolet?style=for-the-badge)

<br>

<a href="#features">Features</a> •
<a href="#how-it-works">How It Works</a> •
<a href="#tech-stack">Tech Stack</a> •
<a href="#model-performance">Model Performance</a> •
<a href="#application-preview">Application Preview</a> •
<a href="#future-scope">Future Scope</a>

</div>

---

<a id="about-the-project"></a>

## 📌 About the Project

The **Loan Approval Prediction System** is a machine learning-powered full-stack web application designed to evaluate applicant creditworthiness and support data-driven lending decisions.

The system uses a **Decision Tree Classifier** trained on applicant financial and demographic attributes to predict loan approval outcomes. A probability calibration pipeline using **CalibratedClassifierCV with isotonic regression** improves the reliability of prediction confidence scores.

The trained model is integrated with a **FastAPI backend** and an interactive **React and Tailwind CSS frontend**, enabling real-time loan predictions, confidence visualization, key factor analysis, and applicant profile assessment.

---

<a id="features"></a>

## ✨ Features

📋 **Applicant Data Analysis**  
Processes multiple financial, employment, and loan-related applicant parameters.

🧠 **Machine Learning Prediction**  
Uses a Decision Tree Classifier to evaluate applicant creditworthiness and predict loan approval outcomes.

📊 **Calibrated Confidence Scores**  
Applies isotonic regression through CalibratedClassifierCV to generate more reliable probabilistic confidence scores.

🔍 **Key Factor Analysis**  
Highlights important applicant attributes influencing the prediction outcome.

⚡ **Real-Time Predictions**  
Uses a FastAPI REST endpoint to process applicant data and return immediate predictions.

📈 **Interactive Confidence Visualization**  
Displays prediction confidence through an intuitive visual confidence arc.

👤 **Applicant Snapshot**  
Provides a structured overview of key applicant financial and loan information.

🌐 **Full-Stack Integration**  
Connects a React frontend with a FastAPI machine learning backend through REST APIs.

---

<a id="how-it-works"></a>

## 🔄 How It Works

The Loan Approval Prediction System follows an end-to-end machine learning pipeline that transforms applicant financial information into a loan decision with a calibrated confidence score.

```mermaid
flowchart TD
    A["Applicant Information"] --> B["React Frontend"]
    B --> C["REST API"]
    C --> D["FastAPI Backend"]
    D --> E["Data Preprocessing"]
    E --> F["Decision Tree Classifier"]
    F --> G["Probability Calibration"]
    G --> H["Loan Prediction"]

    H --> I["Confidence Score"]
    H --> J["Key Factor Analysis"]

    I --> K["Results Dashboard"]
    J --> K
```

---

<a id="tech-stack"></a>

## 🛠️ Tech Stack

| Technology | Purpose |
| ---------- | ------- |
| React | Interactive frontend development |
| Tailwind CSS | Responsive user interface design |
| FastAPI | Backend API development |
| Python | Machine learning and backend processing |
| Scikit-learn | Model training, evaluation, and calibration |
| Decision Tree | Loan approval classification |
| CalibratedClassifierCV | Probability calibration |
| Isotonic Regression | Reliable confidence score generation |
| REST API | Frontend-backend communication |

---

<a id="technical-implementation"></a>

## ⚙️ Technical Implementation

The prediction pipeline was developed using a synthetic dataset containing **10,000 applicant records and 18 features**, including credit score, debt-to-income ratio, loan-to-value ratio, employment status, and collateral value.

The preprocessing pipeline incorporates **label encoding, median imputation, and stratified train-test splitting** to prepare applicant data for model training and evaluation.

A **Decision Tree Classifier** was trained to predict loan approval outcomes and calibrated using **CalibratedClassifierCV with isotonic regression** to improve the reliability of probabilistic confidence scores.

The trained machine learning pipeline was integrated into a **FastAPI backend** that exposes a `/predict` REST endpoint for real-time inference. The **LoanSight** frontend, developed using React and Tailwind CSS, collects applicant parameters and presents predictions through confidence visualization, key factor analysis, and an applicant snapshot dashboard.

---

<a id="model-performance"></a>

## 📊 Model Performance

| Evaluation Metric | Result |
| ----------------- | ------ |
| Test Accuracy | **84.6%** |
| ROC-AUC Score | **0.91** |
| 10-Fold Cross-Validation | **83.9% Mean Accuracy** |

The model achieved strong predictive performance, while 10-fold cross-validation was used to evaluate its ability to generalize across different subsets of the dataset.

---

<a id="application-preview"></a>

## 🖥️ Application Preview

<img width="655" height="323" alt="image" src="https://github.com/user-attachments/assets/8110e34f-4679-4b8b-9b68-36edf425e504" />
<img width="655" height="307" alt="image" src="https://github.com/user-attachments/assets/80c93dbf-fb40-43e9-909d-14c57911a47e" />
<img width="655" height="308" alt="image" src="https://github.com/user-attachments/assets/2bb4085e-5e6f-49ab-8a77-7e8a1e2f2885" />






---

<a id="future-scope"></a>

## 🎯 Future Scope

- 🧠 Integration of advanced ensemble learning models
- 🔍 Implementation of SHAP-based model explainability
- 📊 Advanced applicant risk assessment and visualization
- 🏦 Integration with real-world financial datasets
- ⚖️ Fairness and bias evaluation across applicant groups
- 🔐 Enhanced authentication and data security
- ☁️ Cloud deployment for scalable real-time predictions

---


</div>
