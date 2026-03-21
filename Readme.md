# 🏦 Customer Churn Prediction App

A Machine Learning web application that predicts whether a bank customer is likely to churn (leave the bank) using a trained Deep Learning model and an interactive Streamlit interface.

---

## 🚀 Features

- 📊 Predict customer churn probability in real-time  
- 🧠 Deep Learning model (ANN - TensorFlow/Keras)  
- 🎯 Accurate preprocessing pipeline (Encoding + Scaling)  
- 🌐 Interactive UI built with Streamlit  
- ⚡ Fast and lightweight prediction system  

---

## 🧠 Model Overview

- **Model Type:** Artificial Neural Network (ANN)  
- **Framework:** TensorFlow / Keras  
- **Problem Type:** Binary Classification  

### 📥 Input Features

- Credit Score  
- Geography  
- Gender  
- Age  
- Tenure  
- Balance  
- Number of Products  
- Has Credit Card  
- Is Active Member  
- Estimated Salary  

### 📤 Output

- Probability of customer churn  
- Final prediction:
  - ✅ Not likely to churn  
  - ⚠️ Likely to churn  

---

## 📂 Project Structure

```
├── app.py                      # Streamlit application
├── model.h5                    # Trained ANN model
├── scaler.pkl                  # StandardScaler object
├── label_encoder_gender.pkl    # LabelEncoder for Gender
├── onehot_encoder_geo.pkl      # OneHotEncoder for Geography
├── columns.pkl                 # Feature column order
├── Churn_Modelling.csv         # Dataset
├── requirements.txt            # Dependencies
└── README.md                   # Project documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
```

---

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv

# Activate environment
# Mac/Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

📌 Open in browser:
```
http://localhost:8501
```

---

## 🖥️ How It Works

1. User enters customer details in the UI  
2. Data preprocessing is applied:
   - Gender → Label Encoding  
   - Geography → One-Hot Encoding  
   - Features → Standard Scaling  
3. Data is aligned with training column order  
4. Model predicts churn probability  
5. Result is displayed instantly  

---

## 📊 Example Prediction

```
Input:
- Credit Score: 600
- Geography: France
- Gender: Male
- Age: 40
- Balance: 60000

Output:
Churn Probability: 0.03  
→ Customer is NOT likely to churn
```

---

## ⚠️ Important Notes

- Ensure preprocessing is identical to training phase  
- Column order must match (`columns.pkl`)  
- Avoid unrealistic input values  
- Model performance depends on training data quality  

---

## 🔮 Future Improvements

- 📊 Add SHAP for model explainability  
- 🌐 Deploy on Streamlit Cloud / Render  
- 🔌 Convert into REST API (Flask / FastAPI)  
- 📈 Add visualization dashboards  
- 🔐 Integrate with API Security System  

---

## 🛠️ Tech Stack

- Python  
- TensorFlow / Keras  
- Scikit-learn  
- Pandas / NumPy  
- Streamlit  

---


## ⭐ Support

If you like this project:

- ⭐ Star this repository  
- 🔁 Share with others  
- 💡 Contribute improvements  

---

## 📬 Contact

Feel free to reach out for collaboration or suggestions!