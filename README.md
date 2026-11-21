<h1 align="center"> Hi, I'm Srujan 👋</h1>

<p align="center">
  <b>B.E. AI & Data Science, CBIT Hyderabad</b><br/>
  Aspiring ML Engineer / AI Engineer · Also open to Data Scientist and Data Analyst roles
</p>

<p align="center">
  🌐 <a href="https://portfolio-ten-rosy-kfevdu26bf.vercel.app"><b>Portfolio</b></a> &nbsp;|&nbsp; Hyderabad, India &nbsp;|&nbsp; Open to internships
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/srujangandla2504/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:srujangandla4@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/srujangandla2504/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

<p align="center">
  <img src=https://profilepulse-rayd.onrender.com/badge/srujangandla?label_color=2ea043&color=2C81F5>
</p>

---

## About

I build machine learning systems and judge them on data they've never seen. I'd rather ship a simple model I can explain than a complex one I can't. My work spans machine learning, deep learning, SQL analytics and business intelligence, and I build full-stack applications to put those ideas in front of real users.

**Currently working on:** Real-Time Human Activity Recognition and Anomaly Detection (research capstone).

**Experience:** Data Science Intern at Thiranex EduTech LLP (Jul–Aug 2026): data cleaning and visualization, predictive modeling, exploratory data analysis, and a real-world data project.

---

## Featured Projects

| Project | Domain | Stack | Result |
|:--|:--|:--|:--|
| [**Network Service Availability Prediction**](https://github.com/srujangandla/network-service-availability-prediction) | Telecom anomaly classification | Python, Scikit-Learn, Pandas | F1 0.9577, Recall 0.9189 on 32,000 traces |
| [**Disease Outbreak Prediction & Surge Analysis**](https://github.com/srujangandla/Disease-Outbreak-Prediction-and-Surge-Analysis) | Epidemiological ML | R, Random Forest, Logistic Regression | RMSE 0.95 (R² 0.18 vs 0.00 baseline); surge PR-AUC 0.44 vs 0.22 baseline |
| [**Real-Time Human Activity Recognition & Anomaly Detection**](https://github.com/srujangandla/HAR_REPO_NAME) | Deep learning on wearable sensors | Python, TensorFlow/Keras, Streamlit | 1D CNN activity classifier plus autoencoder fall detector (in progress) |
| [**BunkRide**](https://github.com/srujangandla/bunkride) | Real-time web application | React, Node.js, MongoDB, Socket.IO | Live ride tracking with Rider and Driver roles |

### Network Service Availability Prediction

An ML pipeline that classifies anomalies in telecom KPI time series (RSRP, UL_SNR, UL_BLER) under severe class imbalance. Built as a team project with an accompanying research paper.

- 32,000 telemetry traces with 18 KPIs each, reduced to 110 engineered features
- Leakage safeguards and a train-only scikit-learn pipeline with a stratified 70/15/15 split
- Class-weighted Random Forest compared against a majority-class baseline and Logistic Regression, with an ablation study and confidence intervals

**Stack:** Python · Scikit-Learn · Pandas · NumPy · Matplotlib · Jupyter

### Disease Outbreak Prediction & Surge Analysis

An end-to-end R pipeline that analyzes 8,970 Indian district outbreak reports alongside climate telemetry to identify the drivers of case surges.

- Leakage-free temporal validation: train 2009–2017, test 2018–2019, stress test 2020–2022
- Random Forest regression for case counts and a logistic classifier for surge detection
- Beats both baselines: RMSE 0.95 (R² 0.18 vs 0.00) and surge PR-AUC 0.44 vs 0.22

**Stack:** R · Random Forest · Logistic Regression · K-Means · Caret · ggplot2

### Real-Time Human Activity Recognition & Anomaly Detection

Two separate deep-learning systems on wearable accelerometer and gyroscope data. A 1D CNN classifies everyday activities (walking, sitting, standing, jogging, stairs), while an autoencoder trained only on normal movement flags falls as anomalies through reconstruction error. Sensor streams are cut into time windows and fed one window at a time to simulate real-time wearable inference.

- Datasets: PAMAP2 (activity classification) and SisFall (fall and anomaly detection)
- Metrics evaluated: Accuracy, Precision, Recall, F1, AUC, Confusion Matrix, Inference Time
- Status: research capstone, results being finalized

**Stack:** Python · TensorFlow/Keras · NumPy · Pandas · Scikit-Learn · Streamlit

### BunkRide

A real-time ride booking platform on the MERN stack, inspired by modern cab services.

- JWT authentication with separate Rider and Driver roles
- Real-time ride updates and driver–rider connection through Socket.IO
- Live route display with the Google Maps API
- Ride booking, cancellation, and a responsive interface

**Stack:** React · Node.js · Express · MongoDB · Socket.IO · JWT · Google Maps API

---

## Other Projects

| Project | Description |
|:--|:--|
| [Cognitive Focus Prediction System](https://github.com/srujangandla/Cognitive_Focus) | Predicts a student's focus level from sleep, fatigue, energy, distractions and study habits. Six models compared (Random Forest, Gradient Boosting, XGBoost, Logistic Regression, KNN, Stacking Ensemble) with SHAP explanations. Trained on survey responses with synthetic data augmentation. |
| Neuro Academy | Interactive educational platform |
| CGPA Calculator | GPA and CGPA calculator with semester tracking |
| Kanban Board, Expense Tracker, Habit Tracker | Small JavaScript productivity apps |

---

## Technical Skills

| | |
|:--|:--|
| **Languages** | Python, SQL, C++, JavaScript, R |
| **Machine Learning** | Scikit-Learn, XGBoost, SHAP, Feature Engineering, Model Evaluation |
| **Deep Learning** | TensorFlow, Keras |
| **Data and BI** | Pandas, NumPy, Power BI, Tableau, Excel, Matplotlib, Seaborn |
| **Databases** | PostgreSQL, MySQL, MongoDB |
| **Web** | React, Node.js, Express, REST APIs, Socket.IO, HTML5, CSS3, Bootstrap, Streamlit |
| **Tools** | Git, GitHub, VS Code, Jupyter, Postman |

---

<p align="center">
  Open to internships and collaborations in machine learning and data science. Feel free to reach out.
</p>
