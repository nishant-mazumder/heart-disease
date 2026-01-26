# Heart Disease Prediction

Heart disease is one of the leading causes of death worldwide, and early detection plays a crucial role in improving patient survival rates.  
This project aims to predict the risk of heart disease using patient medical data and machine learning techniques.

The system uses the **K-Nearest Neighbors (KNN)** algorithm to analyze health parameters and classify whether a person is at **High Risk** or **Low Risk** of heart disease.  
An interactive web interface is built using **Streamlit**, allowing users to input medical details and receive instant predictions.

---

## 🎯 Objectives
- Analyze patient medical data related to heart health  
- Train a machine learning model for heart disease prediction  
- Provide an easy-to-use web-based interface for prediction  
- Assist in early risk assessment and decision-making  

---

## 🧠 Machine Learning Approach
- **Type:** Supervised Learning  
- **Algorithm Used:** K-Nearest Neighbors (KNN)  
- **Target Variable:**  
  - `0` → Low Risk of Heart Disease  
  - `1` → High Risk of Heart Disease  

The model predicts the class of a new patient by comparing their data with the nearest neighbors in the training dataset.

---

## 🗂 Dataset Information
The dataset contains medical attributes related to heart health. Common features include:  
- Age  
- Sex  
- Chest pain type  
- Resting blood pressure  
- Cholesterol level  
- Fasting blood sugar  
- ECG results  
- Maximum heart rate  
- Exercise-induced angina  
- ST depression (Oldpeak)  
- ST slope  

---

## ⚙️ System Architecture / Workflow
1. User enters medical parameters through the Streamlit interface  
2. Input data is preprocessed  
3. Data is passed to the trained KNN model  
4. Model analyzes the data  
5. Prediction result is displayed as **High Risk** or **Low Risk**  

---

## 🖥️ Technologies Used
- **Programming Language:** Python  
- **Machine Learning:** Scikit-learn  
- **Algorithm:** K-Nearest Neighbors (KNN)  
- **Web Framework:** Streamlit  
- **Libraries:** Pandas, NumPy  

---

## ▶️ How to Run the Project Locally
1. **Clone the Repository**  
```bash
git clone https://github.com/nishant-mazumder/heart-disease.git
cd heart-disease
Activate Virtual Environment 
```
2. **Create Virtual Environment**
```bash
python -m venv venv 
```
3. **Activate Virtual Environment**
```bash
- Windows: venv\Scripts\activate
- Mac/Linux: source venv/bin/activate
```
4.**Install Dependencies**
```bash
pip install -r requirements.txt
```
5. **Run Streamlit App**
```bash
streamlit run app.py
```

## 🌐 Deployment
The application is deployed for free using **Streamlit Community Cloud**.  
The trained model is integrated into a Streamlit web application and hosted online, allowing users to access it through a web browser without any installation.  

**🔗 Live Demo:**  

---

## 📊 Results
- The model successfully predicts heart disease risk based on medical parameters  
- Provides real-time results through a user-friendly interface  
- Demonstrates good accuracy and fast response time  

---

## ✅ Advantages
- Early detection of heart disease risk  
- Easy-to-use interface  
- Fast and automated prediction  
- Can assist healthcare professionals  

---

## ⚠️ Limitations
- Depends on dataset quality  
- Cannot replace professional medical diagnosis  
- Limited to available input features  

---

## ⚖️ Disclaimer
This application is intended for **educational purposes only** and should not be used as a substitute for professional medical advice or diagnosis.

