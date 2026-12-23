# 🎓 Student Result Predictor

A Machine Learning web application built with **Streamlit** that predicts whether a student is likely to **Pass** or **Fail** based on study habits, attendance, and background information.

## 🚀 Features
- Interactive and user-friendly input form
- Real-time prediction with confidence score
- Probability breakdown for Pass/Fail
- Built using a trained Random Forest model

## 🛠️ Tech Stack
- Python
- Streamlit
- Scikit-learn
- Pandas
- Joblib

## 📂 Project Structure

    Student_Result_Predictor/
    │
    ├── app.py                 # Main Streamlit application
    ├── model.pkl              # Trained ML model bundle
    ├── requirements.txt       # Required dependencies
    └── README.md              # Project documentation

## ⚙️ Installation & Setup

1. Clone the repository:

       git clone https://github.com/shoyeb44-droid/Student_Result_Predictor.git
       cd Student_Result_Predictor

2. Install dependencies:

       pip install -r requirements.txt

3. Run the app:

       streamlit run app.py

## 🧠 Model Info
The model is a Random Forest classifier trained on student performance data. The model, encoders, and columns are stored in `model.pkl` using Joblib.

## 🌐 Live Demo
[Try the app here](https://studentresultpredictor-jckmj2p4d8eskesqpuvjzr.streamlit.app)

## 🙏 Acknowledgements
Special thanks to **[K. Prakash Senapati sir]** (https://github.com/kodigitaccount) for their guidance and support throughout this project.
@kodigitaccount

## 📌 Note
This project is for **educational and demonstration purposes only**.

## 👤 Author
**Shoyeb** ([@shoyeb44-droid](https://github.com/shoyeb44-droid))
