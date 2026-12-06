
# WATER-QUALITY-PREDICTION-AND-ANALYSIS
💧 Water Quality Prediction and Analysis (Water Potability Test)
 
An end-to-end machine learning classification project developed for the VOIS AICTE Internship Batch 2 (2026–2027). This repository explores physicochemical water measurements, handles real-world missing data without leakage, benchmarks multiple classification algorithms, and serializes a predictive screening pipeline for water potability.
📌 Project Overview
Access to safe drinking water requires monitoring multiple chemical and physical indicators simultaneously. Using the Water Potability Dataset (3,276 samples across 9 water metrics), this project builds an automated screening pipeline to classify water samples as Potable (1) or Non-Potable (0).
Key Highlights
●	Zero Data Leakage: All preprocessing (SimpleImputer(strategy='median') and StandardScaler()) is encapsulated inside Scikit-Learn Pipeline objects fitted strictly on training folds.
●	Imbalance-Aware Evaluation: Evaluates models using Precision, Recall, F1-Score, and Confusion Matrices alongside Accuracy to account for the 61% : 39% class distribution.
●	Model Benchmarking: Compares Logistic Regression, Decision Tree, and Random Forest classifiers.
●	Production-Ready Serialization: Exports the best-performing Random Forest pipeline via joblib for instant inference on new water samples.
📊 Dataset Features
The dataset (water_potability.csv) contains 9 physicochemical input features and 1 binary target:
1.	ph: Acidity/alkalinity of water (0 to 14).
2.	Hardness: Capacity of water to precipitate soap (mg/L).
3.	Solids: Total dissolved solids (ppm).
4.	Chloramines: Amount of chloramines disinfectant (ppm).
5.	Sulfate: Amount of sulfates dissolved (mg/L).
6.	Conductivity: Electrical conductivity of water (μS/cm).
7.	Organic_carbon: Amount of organic carbon (ppm).
8.	Trihalomethanes: Amount of trihalomethanes (μg/L).
9.	Turbidity: Measure of light-emitting property of water (NTU).
10.	Potability (Target): 1 = Potable (Safe), 0 = Non-Potable (Unsafe).
📈 Model Performance Summary
Classification Model	Accuracy	Precision (Class 1)	Recall (Class 1)	F1-Score
Logistic Regression	61.0%	50.0%	12.4%	0.20
Decision Tree	59.5%	48.1%	46.5%	0.47
Random Forest (Best)	67.8%	63.4%	41.2%	0.50


2. Install Dependencies
pip install numpy pandas matplotlib seaborn scikit-learn joblib

3. Run the Pipeline
Ensure water_potability.csv is in the root directory

This will print data diagnostics, display model comparison metrics, save visualization charts (class_balance.png, correlation_heatmap.png, confusion_matrices.png, feature_importance.png), export water_potability_rf.joblib, and run a sample prediction test.

⚠️ Limitations & Safety Disclaimer
●	No Biological or Heavy Metal Data: This dataset does not measure bacteria (E. coli), viruses, or toxic heavy metals (lead, arsenic).
●	Screening Tool Only: Machine learning predictions provide early analytical screening and cannot replace certified laboratory testing for human consumption safety.

👤 Author

●	Name: [SUBHASHREE CHAINI]

●	College: [INSTITUTE OF TECHNICAL EDUCATION AND RESEARCH(ITER ,SOA UNIVERSITY)]

●	AICTE Student ID: [STU694f68dce6f851766811868]

●	Program: VOIS AICTE Batch 2 (2026–2027) — Introduction to Machine Learning
