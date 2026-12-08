# Fake News Detection Using Machine Learning and Explainable AI

## 1. Project Overview

Fake news has become a major challenge in the digital world, where misleading information spreads rapidly through online news platforms and social media. This project focuses on detecting fake news using Machine Learning algorithms and Explainable Artificial Intelligence (XAI).

The system analyses the textual content of news articles and classifies them as Fake or Real. Different machine learning algorithms are implemented and compared to evaluate their classification performance. SHAP is used to interpret model predictions and understand the factors influencing the classification.

## 2. Objectives

- To develop a machine learning-based fake news detection system.
- To classify news articles as Fake or Real.
- To compare the performance of different machine learning algorithms.
- To apply Explainable AI using SHAP.
- To understand the factors influencing model predictions.

## 3. Algorithms Used

1. Support Vector Machine (SVM)
2. XGBoost
3. Random Forest

## 4. Explainable AI Technique

**SHAP (SHapley Additive exPlanations)**

SHAP is used to explain machine learning predictions by identifying the contribution of individual features to the model's output. It helps improve the interpretability and transparency of the fake news detection system.

## 5. Technologies Used

- Python
- Machine Learning
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Scikit-learn
- XGBoost
- SHAP
- Flask

## 6. Project Workflow

1. Dataset Collection
2. Data Preprocessing
3. Text Cleaning
4. Feature Extraction using TF-IDF
5. Model Training
6. Model Comparison and Evaluation
7. SHAP-based Model Interpretation
8. Fake News Prediction through the Web Application

## 7. Project Structure

```text
Fake-News-Detection-Using-ML-and-XAI/
│
├── README.md
│
├── fakenews(10).py
│
└── project casestudy/
    └── fake news detector/
        ├── app.py
        ├── requirements.txt
        └── model_files/
            ├── tfidf_vectorizer.pkl
            └── xgboost_model.json
```

## 8. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd "project casestudy/fake news detector"
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

Open the local URL displayed by Flask in your browser.

## 9. Model Evaluation

The machine learning algorithms are evaluated and compared using performance metrics such as:

- Accuracy
- Precision
- Recall
- F1-score

Actual experimental results can be added here.

## 10. Conclusion

This project explores the application of machine learning and Explainable Artificial Intelligence in fake news detection. By comparing SVM, XGBoost and Random Forest algorithms and incorporating SHAP explanations, the case study aims to support more interpretable and transparent fake news classification.

## 11. Project Information

**Project:** MSc Computer Science Case Study

**Topic:** Fake News Detection Using Machine Learning and Explainable AI
