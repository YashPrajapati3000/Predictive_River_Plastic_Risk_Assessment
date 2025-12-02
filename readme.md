# 🌍 Predictive River Plastic Risk Assessment (2015–2060)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-yellow)
![TensorFlow](https://img.shields.io/badge/DL-TensorFlow-orange)
![Tableau](https://img.shields.io/badge/Visualization-Tableau-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📘 Project Overview

This project builds a **Predictive Risk Intelligence System** to analyze **global river plastic leakage in 2015** and forecast future leakage through **2060**.  
It applies **Machine Learning**, **Deep Learning**, and **Exploratory Data Analysis** to identify:

- High-risk river segments  
- Country-level and continent-level pollution patterns  
- Key waste management indicators  
- Long-term environmental trends  

An interactive **Tableau Dashboard** is included to visualize results, compare 2015 vs 2060 leakage levels, and explore high-risk regions.

---

## 🎯 Objectives

- Analyze historical plastic leakage patterns from 2015  
- Train ML & DL regression models to forecast 2060 leakage levels  
- Classify river segments into **Low**, **Medium**, and **High Risk**  
- Engineer pollution-related indicators and growth factors  
- Provide an interactive Tableau dashboard for insights  
- Save reproducible model outputs and predictions

---

## 📁 Folder Structure

```
Predictive_River_Plastic_Risk_Assessment/
│
├── requirements.txt   ← ADD IT HERE (root level)
│
├── Business Memo/
│     └── Business_Memo.pdf
│
├── Datasets/
│     ├── cleaned_data.csv
│     ├── final_risk_dataset.csv
│     └── Plastic_Waste.csv
│
├── Jupyter Notebooks/
│     ├── Classification.ipynb
│     ├── DL_Regression.ipynb
│     ├── EDA.ipynb
│     ├── Final_Dataset_Creation.ipynb
│     └── Predictive_Modelling_Regression.ipynb
│
├── Model Outputs/
│     ├── Classification/
│     │     ├── classification_predictions.csv
│     │     ├── gradient_boosting_classifier.pkl
│     │     ├── logistic_regression.pkl
│     │     ├── preprocessor.pkl
│     │     └── random_forest_classifier.pkl
│     │
│     ├── DeepLearning/
│     │     ├── dl_predictions.csv
│     │     ├── dl_preprocessor.pkl
│     │     ├── dl_regression_model.keras
│     │     └── dl_training_history.csv
│     │
│     └── Regression/
│           ├── gradient_boosting_regressor.pkl
│           ├── linear_regression_model.pkl
│           ├── preprocessor.pkl
│           ├── random_forest_regressor.pkl
│           └── regression_predictions.csv
│
└── Tableau/
      ├── Predictive_Plastic_Leakage_Risk_Dashboard_2015–2060.pdf
      ├── Predictive_Plastic_Leakage_Risk_Dashboard_2015–2060.png
      └── Risk_Prediction_Insights.twbx
```

---

## 📊 Key Components

### **A. Data Preparation & Feature Engineering**
- Standardized river, country, continent names  
- Cleaned missing and inconsistent records  
- Engineered environmental indicators:
  - Waste per capita  
  - Leakage intensity  
  - Waste collection gap  
  - Policy score change  
  - Plastic & mismanaged waste growth factors  
- Generated **final_risk_dataset.csv** for Tableau

---

### **B. Exploratory Data Analysis (EDA)**  
Performed in `EDA.ipynb`:
- Top 10 river leakage contributors (2015 & 2060)  
- Country & continent leakage comparison  
- Global KPIs (population, waste, leakage growth)  
- Correlation matrix & scatter relationships  
- Leakage growth visualization  
- Risk score change analysis  

---

### **C. Machine Learning – Regression**  
Implemented in `Predictive_Modelling_Regression.ipynb`:
- Models:
  - Linear Regression  
  - Random Forest Regressor  
  - Gradient Boosting Regressor  
- Metrics:
  - MAE, RMSE, R²  
- Best models stored in `/Model Outputs/Regression/`

---

### **D. Deep Learning – Regression**  
Implemented in `DL_Regression.ipynb`:
- Multi-Layer Perceptron (TensorFlow/Keras)  
- Scaled + one-hot encoded inputs  
- Early stopping, training visualization  
- Predictions + model files saved in `/Model Outputs/DeepLearning/`

---

### **E. Machine Learning – Classification**  
Implemented in `Classification.ipynb`:
- Categorized segments into **Low, Medium, High Risk**  
- Models:
  - Logistic Regression  
  - Random Forest Classifier  
  - Gradient Boosting Classifier  
- Outputs:
  - Accuracy, precision, recall, F1-score  
  - Confusion matrices  
- Files saved in `/Model Outputs/Classification/`

---

## 📈 Tableau Dashboard (Interactive)

You can explore the fully interactive dashboard here:

➡️ **Tableau Public Link:** https://public.tableau.com/app/profile/yashkumar.prajapati/viz/Risk_Prediction_Insights/Predictive_Plastic_Leakage_Risk_Dashboard_20152060#1

Located in `/Tableau/`:
- `Risk_Prediction_Insights.twbx`  
- `Predictive_Plastic_Leakage_Risk_Dashboard_2015–2060.png`  
- `Predictive_Plastic_Leakage_Risk_Dashboard_2015–2060.pdf`  

**Features:**
- Country & continent filters  
- KPIs for leakage, waste, and mismanaged waste  
- 2015 vs 2060 comparison  
- High-risk countries  
- ML-based risk classification  

---

## 🛠 Technologies & Tools

| Category       | Tools                                                                 |
|----------------|-----------------------------------------------------------------------|
| Programming    | Python, Pandas, NumPy, Scikit-learn, TensorFlow, Matplotlib, Seaborn  |
| ML Models      | Linear Regression, Random Forest, Gradient Boosting, MLP              |
| Dashboarding   | Tableau Desktop                                                        |
| File Formats   | CSV, PKL, KERAS, TWBX, PDF                                             |
| Environment    | Jupyter Notebook                                                       |

---

## ▶ How to Run the Project

### **1. Clone the Repository**
```bash
git clone https://github.com/YashPrajapati3000/Predictive_River_Plastic_Risk_Assessment.git
cd Predictive_River_Plastic_Risk_Assessment
```

### **2. Install Dependencies**
```bash
pip install -r requirements.txt
```

### **3. Run Notebooks in This Order**
```
1. EDA.ipynb
2. Predictive_Modelling_Regression.ipynb
3. DL_Regression.ipynb
4. Classification.ipynb
5. Final_Dataset_Creation.ipynb   # Creates Tableau dataset
```

### **4. Open Tableau Dashboard**
- File: `Risk_Prediction_Insights.twbx`

---

## 🧠 Key Insights

- Global plastic leakage projected to rise **14.54%** by 2060  
- Highest contributors include:  
  **Nigeria, Bangladesh, Brazil, India, Philippines, USA, China, Indonesia, DR Congo, Vietnam**  
- **464 river segments** identified as *High Risk*  
- Strongest predictors:
  - Mismanaged waste per capita  
  - Waste collection gap  
  - Policy strength  
  - Leakage growth factor  

---

## 📬 Contact

**Author:** Yashkumar Prajapati  
**LinkedIn:** https://www.linkedin.com/in/yash-rajubhai-prajapati

---

## 🏁 License

This project is released under the **MIT License**.  
You are free to use, modify, and distribute the code with appropriate attribution.

