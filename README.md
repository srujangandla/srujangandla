<h1 align="center">Hi, I'm Srujan 👋</h1>

<p align="center">
  <b>B.E. AI & Data Science, CBIT Hyderabad</b><br/>
  Aspiring ML Engineer / AI Engineer · Also open to Data Scientist and Data Analyst roles
</p>

<p align="center">
  🌐 <a href="https://srujangandla.vercel.app"><b>Portfolio (srujangandla.vercel.app)</b></a> &nbsp;|&nbsp; Hyderabad, India &nbsp;|&nbsp; Open to internships & roles
</p>

<p align="center">
  <a href="https://srujangandla.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/srujangandla2504/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:srujangandla4@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/srujangandla2504/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

<p align="center">
  <img src="https://profilepulse-rayd.onrender.com/badge/srujangandla?label_color=2ea043&color=2C81F5" alt="Profile Badge"/>
</p>

---

## About

I build machine learning systems and judge them on data they've never seen. I'd rather ship a simple model I can explain than a complex one I can't. My work spans machine learning, deep learning, SQL analytics, and business intelligence, and I build full-stack applications to put those ideas in front of real users.

**Currently working on:** Real-Time Human Activity Recognition and Anomaly Detection (research capstone & live Streamlit application).

**Experience:** Data Science Intern at Thiranex EduTech LLP (Jul–Aug 2026): Data cleaning & visualization, predictive modeling, exploratory data analysis, and end-to-end data pipelines.

---

## Featured Projects

| Project | Domain | Stack | Result / Impact |
|:--|:--|:--|:--|
| [**Real-Time Human Activity Recognition & Anomaly Detection**](https://github.com/srujangandla/human_activity_recognition) | Deep Learning & Wearables | Python, TensorFlow/Keras, Streamlit | **PAMAP2:** 91.09% Acc, 91.23% F1 (1.72 ms/win latency)<br/>**SisFall:** 91.10% Acc, 0.8723 ROC-AUC &bull; [Live Demo](https://srujangandla-human-activity-recognition-appdashboard-svhvin.streamlit.app) |
| [**Network Service Availability Prediction**](https://github.com/srujangandla/network-service-availability-prediction) | Telecom Anomaly Classification | Python, Scikit-Learn, Pandas | **F1 0.9577**, **Recall 0.9189** across 32,000 telemetry trace windows |
| [**Disease Outbreak Prediction & Surge Analysis**](https://github.com/srujangandla/Disease-Outbreak-Prediction-and-Surge-Analysis) | Epidemiological ML | R, Random Forest, Logistic Regression | **RMSE 0.95** (R² 0.18 vs 0.00 baseline); surge **PR-AUC 0.44** vs 0.22 baseline |
| [**BunkRide**](https://github.com/srujangandla/bunkride) | Real-Time Full-Stack App | React, Node.js, MongoDB, Socket.IO | Live driver–rider socket tracking with Google Maps routing & JWT auth |

### Real-Time Human Activity Recognition & Anomaly Detection
A decoupled dual deep-learning architecture operating on wearable accelerometer and gyroscope streams with strict subject-holdout validation.

- **1D-CNN Activity Classifier (PAMAP2):** Classifies 12 physical activities in real time with **91.09% accuracy** and **91.23% weighted F1** at **1.72 ms/window** inference latency.
- **Conv-Autoencoder Anomaly Detector (SisFall):** Trained exclusively on normal movement to detect falls through reconstruction error (**91.10% accuracy**, **0.8723 ROC-AUC**), cutting false alarms by over 60%.
- **Deployment:** Interactive web dashboard simulating streaming wearable telemetry.
- **Links:** [GitHub Repository](https://github.com/srujangandla/human_activity_recognition) &bull; [Live Streamlit App](https://srujangandla-human-activity-recognition-appdashboard-svhvin.streamlit.app)

**Stack:** Python · TensorFlow/Keras · NumPy · Pandas · Scikit-Learn · Streamlit

### Network Service Availability Prediction
An ML pipeline classifying service anomalies in telecom KPI time series (RSRP, UL_SNR, UL_BLER) under severe class imbalance. Built with an accompanying research paper.

- 32,000 telemetry traces with 18 KPIs each, reduced to 110 engineered physical-layer features.
- Leakage safeguards and a train-only scikit-learn pipeline with a stratified 70/15/15 split.
- Class-weighted Random Forest benchmarked against majority-class and Logistic Regression baselines with SHAP explainability.

**Stack:** Python · Scikit-Learn · Pandas · NumPy · Matplotlib · Seaborn · Jupyter

### Disease Outbreak Prediction & Surge Analysis
An end-to-end R pipeline analyzing 8,970 Indian district outbreak reports alongside climate telemetry to forecast case surges.

- Strict temporal leakage-free validation: Train 2009–2017, Test 2018–2019, Stress test 2020–2022.
- Random Forest regression for case counts and a logistic classifier for surge detection.
- Outperforms baselines: **RMSE 0.95** (R² 0.18 vs 0.00) and surge **PR-AUC 0.44** vs 0.22 baseline.

**Stack:** R · Random Forest · Logistic Regression · K-Means · Caret · ggplot2

### BunkRide
A real-time ride-booking platform built on the MERN stack with bidirectional communication.

- JWT authentication with role-based routing (Rider & Driver).
- Real-time ride requests, acceptance, and location tracking via Socket.IO.
- Interactive live route rendering using Google Maps API.

**Stack:** React · Node.js · Express · MongoDB · Socket.IO · JWT · Google Maps API

---

## Other Projects

| Project | Description |
|:--|:--|
| [**Cognitive Focus Prediction System**](https://github.com/srujangandla/Cognitive_Focus) | Predicts student focus levels using sleep, fatigue, energy, distractions, and study habit indicators. Compares 6 models (Random Forest, Gradient Boosting, XGBoost, Logistic Regression, KNN, Stacking Ensemble) with SHAP explanations. |
| **Neuro Academy** | Interactive educational platform for structured learning. |
| **CGPA Calculator** | Dynamic GPA and cumulative CGPA calculator with semester-wise tracking. |
| **Productivity Suite** | Lightweight JavaScript applications including Kanban Board, Expense Tracker, and Habit Tracker. |

---

## Technical Skills

| Domain | Technologies & Frameworks |
|:--|:--|
| **Languages** | Python, SQL, C++, JavaScript, R |
| **Machine Learning** | Scikit-Learn, XGBoost, SHAP, Feature Engineering, Cross-Validation |
| **Deep Learning** | TensorFlow, Keras, 1D-CNN, Autoencoders |
| **Data & BI** | Pandas, NumPy, Power BI, Tableau, Excel, Matplotlib, Seaborn |
| **Databases** | PostgreSQL, MySQL, MongoDB |
| **Web & App** | React, Node.js, Express, REST APIs, Socket.IO, HTML5, CSS3, Streamlit |
| **Developer Tools** | Git, GitHub, VS Code, Jupyter, Postman |

---

<p align="center">
  Open to internships, junior roles, and collaborations in machine learning and data science.<br/>
  Feel free to reach out via <a href="mailto:srujangandla4@gmail.com">srujangandla4@gmail.com</a> or connect on <a href="https://www.linkedin.com/in/srujangandla2504/">LinkedIn</a>.
</p>
