# 🏦 Credit Risk Modelling

This project predicts **credit risk** (Good / Bad) using machine learning.  
It includes both:
- A **Jupyter Notebook** for data analysis & model building (`analysis_model.ipynb`)
- A deployed **Streamlit web app** for interactive predictions.

---

## 🚀 Live Demo
👉 [Click here to open the Streamlit app](https://credriskmodelling.streamlit.app/)  


Clone the repo and run locally:

```bash
git clone https://github.com/Akshat5204/credit-risk-modelling.git
cd credit-risk-modelling

# create virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate   # Mac/Linux
.venv\Scripts\activate      # Windows

# install dependencies
pip install -r requirements.txt

# run the streamlit app
streamlit run app.py


📊 Features

Input fields for:

Age

Sex

Job

Housing

Saving accounts

Checking account

Credit amount

Duration

Preprocessing with saved encoders (joblib)

Prediction using an Extra Trees Classifier model

Output: Good Credit Risk (1) or Bad Credit Risk (0)


This project is a Credit Risk Prediction Model built using machine learning techniques to classify loan applicants based on their likelihood of defaulting. The dataset was cleaned, preprocessed, and used to train models for predicting creditworthiness. Various machine learning algorithms were explored, and the best-performing model was selected and deployed using Streamlit for an interactive web application. The app allows users to input financial and demographic details (such as income, loan amount, credit history, etc.) and instantly receive a prediction on whether the applicant is likely to be a good or bad credit risk. The repository contains the Jupyter Notebook (analysis_model.ipynb) with the full exploratory data analysis (EDA), feature engineering, and model training process. The Streamlit app (app.py) is deployed online, and users can access it directly through the provided deployment link. This project demonstrates the end-to-end workflow of a data science project, from data preprocessing and model building to deployment and sharing results via GitHub and Streamlit Cloud.
