# 📝 Event Information Extraction System — NLP Project  
**Course:** Natural Language Processing  
**Submitted To:** Dr. Arif ur Rahman  
**Submitted By:**  
- Fazal Haq (01-134202-024)  
- Muhammad Hassan Baig (01-134202-106)  
**Department of Computer Science, Bahria University Islamabad**  
**Date:** 20-05-2024  

## 📘 Overview  
This repository contains the complete implementation of the **Event Information Extraction System**, a Named Entity Recognition (NER)–based web application built using **Flask** and **spaCy**.

The full project — including implementation, architecture, dataset, screenshots, and explanation — was **compiled into a single report (Project_report.pdf) for submission on LMS**.

The system allows users to input text and receive highlighted named entities such as:  
- Person names  
- Organizations  
- Locations  
- Dates  
- And other essential event-related entities  

---

## 📂 Project Structure

Root Folder
│── app.py # Flask backend (routes + NER processing)
│── code.ipynb # Notebook containing training, preprocessing, evaluation
│── model_plot.png # Architecture / model visualization
│── ner_dataset.csv # Dataset used for training/testing NER
│── Project_report.pdf # Full compiled report submitted on LMS
│
└── templates/
└── index.html # UI for text input


---

## 🧠 System Description  
The project implements a **web-based tool** for Named Entity Recognition using spaCy’s pre-trained model **en_core_web_sm**.  
Users can paste any text in the UI and instantly receive extracted entities in a readable format.

### **Architecture Includes:**
- **User Interface:**  
  HTML template (`index.html`) for input + results.
- **Flask Server:**  
  Handles routes, receives text, runs spaCy model.
- **NER Model:**  
  Processes input using pre-trained spaCy pipelines.

---

## 🛠️ Technologies Used
- **Python**
- **Flask** (Web Framework)
- **spaCy** (NER Engine)
- **HTML/CSS** (Frontend UI)
- **Heroku (Optional)** for deployment

---

## 🚀 Implementation Summary  
As documented in the project report:

### **1. Dataset Description**  
- Custom dataset (`ner_dataset.csv`) used for testing NER behaviour.

### **2. Data Preprocessing**  
- Cleaning text  
- Tokenizing  
- Preparing input for model processing  

### **3. Model Training**  
- spaCy’s pre-trained NER model  
- Additional testing using Jupyter notebook (`code.ipynb`)

### **4. Evaluation Metrics**  
- Precision  
- Recall  
- F1-score  

### **5. Results**  
Model correctly identifies key entity types including PERSON, ORG, GPE, DATE, etc.

---

## 📗 User Manual  
As included in the submitted report:

---

## 📸 Example Outputs  
Sample outputs demonstrating extracted entities are included inside **Project_report.pdf**.

---

## 🔮 Future Enhancements  
- Add support for custom-trained NER models  
- Deploy final version to Heroku  
- Enhance UI visualization  
- Add support for event timelines and summaries  

---

## 🏁 Conclusion  
This project successfully demonstrates the development of a complete **Named Entity Recognition system**, integrating NLP, machine learning, and web development.  
The compiled PDF contains the full report, analysis, and screenshots submitted for LMS evaluation.

---
