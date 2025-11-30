# 📄 Sentiment Analysis of Movie Reviews — NLP Project  
**Course:** Natural Language Processing (NLP)  
**Submitted To:** Dr. Arif ur Rahman  
**Submitted By:** Fazal Haq (01-134202-024)  
**Department of Computer Science, Bahria University Islamabad**  
**Date:** 03-03-2024  

## 📘 Overview  
This folder contains the complete NLP assignment titled **“Sentiment Analysis of Movie Reviews.”**  
The entire project — including implementation steps, code, results, user interface, and documentation — was **compiled into a single report for submission on LMS**.

The project focuses on building a sentiment analysis system using the **Naïve Bayes classification algorithm** to classify movie reviews into *positive* or *negative* categories.

---

## 🧠 Project Contents

### **1. Assignment Report (PDF)**  
The report includes:

#### **Introduction**  
Explains the motivation and objective of performing sentiment analysis on movie reviews, and the use of the Naïve Bayes classifier for text classification.

#### **Implementation Steps**  
Covers the full workflow:  
- **Data Loading & Preprocessing**  
  - Loading the IMDB dataset  
  - Cleaning, tokenizing, removing unnecessary fields  
- **Model Training**  
  - TF-IDF vectorization  
  - Training a Multinomial Naïve Bayes classifier using Scikit-learn  
- **Model Evaluation**  
  - Accuracy  
  - Precision (positive/negative)  
  - Recall (positive/negative)

#### **Results**  
Models achieved the following:  
- **Positive Sentiment**:  
  - Precision: 0.88  
  - Recall: 0.83  
- **Negative Sentiment**:  
  - Precision: 0.84  
  - Recall: 0.88

#### **User Interface (Flask App)**  
The report describes the development of a simple web interface using **Flask**, where users can input a movie review and receive a predicted sentiment.

Includes:  
- `app.py` backend code  
- `index.html` (input form)  
- `result.html` (prediction result page)

The UI improves accessibility by allowing real-time prediction through a browser.

#### **User Manual**  
Explains how to:  
- Install dependencies  
- Start the Flask server  
- Access the web application  
- Enter a review for prediction  
- Stop the server  

#### **Output & Conclusion**  
Summarizes system performance and highlights possible future improvements.

---

## 📂 Code Included in the Report  
The complete code was embedded inside the report for evaluation, including:

### **Application Logic (`app.py`)**  
- Data loading  
- Model training  
- TF-IDF vectorization  
- Evaluation metrics  
- Flask routes for prediction  

### **Templates (`index.html`, `result.html`)**  
- Input form for user reviews  
- Output display for predictions  

> *Note:* These files are documented inside the PDF report because the project was compiled fully for LMS submission.

---

## 📦 Summary  
This project demonstrates a complete NLP workflow — from data preprocessing to model building and deploying a minimal web interface. The compiled report includes all implementation details, results, and code required for academic evaluation.

It serves as strong evidence of practical skills in:  
- Text preprocessing  
- Naïve Bayes classification  
- TF-IDF feature extraction  
- Python/Flask web development  
- Model evaluation and interpretation

---

