# AI-Driven-Carrer-Guidance-System


## 📌 Overview
This project presents an AI-based career recommendation system that predicts suitable career paths for students by combining **psychometric profiling** and **technical skill assessment**.

The system evaluates user inputs such as:
- Big Five Personality Traits (OCEAN)
- MBTI Personality Dimensions
- VAK Learning Styles
- Technical Skill Ratings

Based on these inputs, the model predicts the most suitable career options and provides additional recommendations such as courses and salary insights.

---

## 🚀 Features
- 🔍 Psychometric analysis (Big Five, MBTI, VAK)
- 📊 Machine Learning-based career prediction
- 🎯 Top-3 career recommendations
- 📚 Course recommendation system
- 💰 Salary estimation module
- 🌐 Web-based interactive interface

---

## 🧠 Machine Learning Models Used
- Logistic Regression ✅ (Best performing – ~98% accuracy)
- Random Forest
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Multi-Layer Perceptron (MLP)

---

## 📂 Dataset
- Custom dataset created through online surveys
- Includes:
  - Psychometric features
  - Technical skill ratings
  - Career labels
- Preprocessing steps:
  - Data cleaning
  - One-hot encoding (MBTI, VAK)
  - Feature normalization
  - Train-test split (80:20)

---

## ⚙️ Tech Stack
- **Languages:** Python  
- **Libraries:** pandas, NumPy, scikit-learn, matplotlib  
- **Frontend:** Streamlit  
- **Backend:** Python / PHP  
- **Database:** MySQL  

---

## 📈 Results
- Achieved **~98% accuracy** using Logistic Regression
- Combined psychometric + technical features outperformed individual feature sets
- High precision and recall across multiple career classes

---

## 🌐 Deployment
- Built a web application using **Streamlit**
- Users can input their data and receive:
  - Career recommendations
  - Suggested courses
  - Salary insights

---

## 🧩 Project Structure
├── dataset/
├── models/
├── notebooks/
├── app.py
├── train_model.py
├── requirements.txt
└── README.md
