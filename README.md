# Smart Loan Approval System (SVM)

A simple **Streamlit web application** that predicts whether a loan should be **Approved or Rejected** using **Support Vector Machines (SVM)**.

---

## 🚀 What this app does
- Takes applicant details as input
- Uses **SVM classification** to assess loan eligibility
- Supports multiple SVM kernels:
  - Linear
  - Polynomial
  - RBF
- Shows prediction with confidence score
- Provides a clear business explanation for the decision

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

## 🖥️ Web Interface
- Built using **Streamlit**
- Interactive sidebar for user inputs
- Dynamic model selection
- Real-time prediction output

---

## ▶️ How to Run
```bash
pip install streamlit scikit-learn numpy
streamlit run app.py
