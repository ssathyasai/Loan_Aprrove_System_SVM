# 🏦 Smart Loan Approval System (SVM)

A simple and interactive **Streamlit web application** that predicts whether a loan should be **Approved or Rejected** using **Support Vector Machines (SVM)**.

---

## 🚀 What this project does
- Takes applicant details as input
- Uses **SVM classification** to evaluate loan eligibility
- Supports multiple SVM kernels:
  - Linear
  - Polynomial
  - RBF
- Displays prediction with a confidence score
- Explains the decision in simple business terms

---

## 🧠 Machine Learning Model
- Algorithm: Support Vector Machine (SVM)
- Features used:
  - Applicant Income
  - Loan Amount
  - Credit History
  - Employment Status
  - Property Area
- Feature scaling applied using **StandardScaler**

---

## 🖥️ Web Application
- Built using **Streamlit**
- Interactive sidebar for user inputs
- Kernel selection for model comparison
- Real-time prediction output

---

## 📁 Project Structure
```text
Loan_Approval_System/
│
├── app.py
├── requirements.txt
```


## 🛠 Tech Stack
- Python
- Streamlit
- NumPy
- Scikit-learn
- Support Vector Machine (SVM)

## ▶️ How to Run
- pip install -r requirements.txt
- streamlit run app.py

## 🎯 Key Learning
- SVM is effective for loan approval problems where decision boundaries are complex and non-linear.

## 👤 Author
- Sathya Sai
- Machine Learning & Data Analytics Learner
