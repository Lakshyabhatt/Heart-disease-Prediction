# ❤️ Heart Disease Prediction System

<p align="center">
  <b>An Intelligent Machine Learning System for Heart Disease Risk Prediction</b>
  <br>
  Built using Python, Random Forest, SHAP, and Streamlit.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Random%20Forest-green" />
  <img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Explainable%20AI-SHAP-orange" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 📌 Overview

The **Heart Disease Prediction System** is a machine learning-based application designed to predict the likelihood of heart disease using patient health parameters.

The project uses an optimized **Random Forest Classifier** with GridSearchCV and 5-fold Stratified Cross-Validation to improve model performance.

It also integrates **SHAP (SHapley Additive exPlanations)** for model interpretability and provides an interactive web interface using Streamlit.

### 🎯 Key Highlights

- 🤖 Optimized Random Forest classification model.
- 📊 Comprehensive Exploratory Data Analysis (EDA).
- ⚙️ Hyperparameter tuning using GridSearchCV.
- 🔍 Model explainability using SHAP.
- 🌐 Interactive Streamlit web application.
- 📈 Performance evaluation using multiple classification metrics.

---

## 🚀 Features

### 1. Machine Learning Model
- Random Forest Classifier.
- Hyperparameter optimization using GridSearchCV.
- 5-fold Stratified Cross-Validation.
- Feature importance analysis.
- StandardScaler for feature scaling.

### 2. Exploratory Data Analysis
- Statistical analysis of patient data.
- Correlation heatmaps.
- Feature distribution analysis.
- Interactive visualizations using Plotly.
- Identification of important health indicators.

### 3. Model Interpretability
- SHAP summary plots.
- SHAP waterfall plots.
- Feature contribution analysis.
- Individual prediction explanations.

### 4. Interactive Web Application
- User-friendly Streamlit interface.
- Real-time heart disease risk predictions.
- Patient health parameter input.
- Prediction confidence scores.
- Interactive charts and visualizations.
- Modern dark-themed UI.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | Machine learning |
| Random Forest | Classification algorithm |
| GridSearchCV | Hyperparameter tuning |
| SHAP | Model interpretability |
| Streamlit | Web application |
| Matplotlib & Seaborn | Data visualization |
| Plotly | Interactive visualizations |
| Joblib | Model serialization |

---

## 📂 Project Structure

```text
Heart_Disease_Prediction/
│
├── src/
│   ├── data_analyzer.py
│   ├── model_trainer.py
│   └── model_interpretability.py
│
├── app/
│   └── streamlit_app.py
│
├── data/
│   └── heart.csv
│
├── models/
│   ├── best_heart_disease_model.pkl
│   ├── scaler.pkl
│   └── model_info.pkl
│
├── requirements.txt
├── main.py
├── run.py
├── start.bat
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Lakshyabhatt/Heart-disease-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Heart-disease-Prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Project

**Option 1: Run the complete pipeline**

```bash
python main.py
```

**Option 2: Launch the Streamlit application**

```bash
streamlit run app/streamlit_app.py
```

**Option 3: Run using the Windows batch file**

```bash
start.bat
```

---

## 📊 Dataset Information

The project uses the **UCI Heart Disease Dataset**, containing 303 patient records and 14 attributes.

### Dataset Features

| Feature | Description |
|---|---|
| age | Age of the patient |
| sex | Sex (1 = Male, 0 = Female) |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol level |
| fbs | Fasting blood sugar |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression |
| slope | Slope of peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia type |
| target | Heart disease presence (0 = No, 1 = Yes) |

**Dataset Source:** [UCI Machine Learning Repository – Heart Disease](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)

---

## 🧠 Machine Learning Workflow

The project follows a structured machine learning pipeline:

```text
        Dataset
           |
           ▼
   Data Preprocessing
           |
           ▼
  Exploratory Data Analysis
           |
           ▼
    Train-Test Split
       (80:20)
           |
           ▼
    Feature Scaling
     (StandardScaler)
           |
           ▼
   Random Forest Model
           |
           ▼
    GridSearchCV
   (5-Fold Stratified CV)
           |
           ▼
    Model Evaluation
           |
           ▼
   SHAP Interpretability
           |
           ▼
   Streamlit Deployment
```

---

## 🏆 Model Performance

The optimized Random Forest model is evaluated using multiple performance metrics.

| Evaluation Metric | Approximate Score |
|---|---|
| Accuracy | 88–90% |
| Precision | 87–91% |
| Recall | 86–90% |
| F1-Score | 87–90% |
| ROC-AUC | 92–95% |

**Note:** These are approximate reference values. Actual performance may vary depending on the train-test split, random state, and model configuration.

---

## 📈 Visualizations

The project includes several visualizations to understand the dataset and model performance.

- Correlation Heatmaps
- Feature Distribution Plots
- Target Distribution Charts
- Confusion Matrix
- ROC-AUC Curve
- Feature Importance Charts
- SHAP Summary Plots
- SHAP Waterfall Plots

---

## 🔮 Future Improvements

- Deploy the application on Streamlit Community Cloud.
- Integrate additional machine learning algorithms.
- Improve prediction performance through advanced feature engineering.
- Add more interactive patient analytics.
- Enhance the user interface and visualization dashboard.

---

## ⚠️ Disclaimer

This project is developed for **educational and research purposes only**.

The predictions generated by this application should not be considered medical advice or a substitute for professional medical diagnosis.

---

## 👨‍💻 Author

**Lakshya Bhatt**

B.Tech Computer Science & Engineering  
Graphic Era Hill University

🔗 **GitHub:** [Lakshyabhatt](https://github.com/Lakshyabhatt)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
  <br><br>
  <b>Built with ❤️ using Python and Machine Learning</b>
</p>
