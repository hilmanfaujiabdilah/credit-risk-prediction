# Credit Risk Prediction

## 📌 Project Overview
This project focuses on predicting **credit risk** using machine learning techniques.  
The goal is to classify loan applications into categories such as **"Good Credit"** or **"Bad Credit"**, helping financial institutions reduce the risk of defaults.

---

## 🎯 Objectives
- Analyze and preprocess credit dataset
- Handle **class imbalance** using techniques such as **SMOTE**
- Train multiple machine learning models (Logistic Regression, Random Forest, etc.)
- Evaluate model performance using metrics such as:
  - Accuracy
  - Precision, Recall, F1-Score
  - ROC-AUC Score

---

## 📂 Project Structure
```
Credit_Risk_Prediction/
│
├── Credit_Risk_Prediction.ipynb   # Jupyter Notebook with code, analysis, and results
├── data/                          # Dataset folder (not included due to size/privacy)
├── models/                        # Trained models (optional)
├── README.md                      # Project documentation
└── requirements.txt               # Python dependencies
```

---

## 🛠️ Technologies Used
- **Python 3.x**
- **Pandas, NumPy** → Data preprocessing & analysis  
- **Scikit-learn** → Machine Learning models & evaluation  
- **Imbalanced-learn (SMOTE)** → Handling class imbalance  
- **Matplotlib, Seaborn** → Visualization  

---

## ⚙️ Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/username/credit-risk-prediction.git
   cd credit-risk-prediction
   ```

2. Create and activate virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Mac/Linux
   venv\Scripts\activate      # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Usage
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Credit_Risk_Prediction.ipynb
   ```
2. Run all cells to see the data preprocessing, model training, and evaluation results.
3. Modify the notebook to test additional algorithms or datasets.

---

## 📊 Results
- Best model: **Logistic Regression (C=0.1, penalty=l2, solver="liblinear", max_iter=2000)**  
- ROC-AUC Score: ~0.99  
- Balanced Precision & Recall after SMOTE oversampling

---

## 📌 Future Work
- Test more advanced algorithms (XGBoost, LightGBM, Neural Networks)  
- Deploy as a **REST API** for real-time prediction  
- Optimize feature engineering and hyperparameter tuning  

---

## 👨‍💻 Author
- Hilman Fauji Abdilah  
  Information Systems Student, Universitas Komputer Indonesia (UNIKOM)  
  Passionate in Data Science, Machine Learning, and Software Development

---
