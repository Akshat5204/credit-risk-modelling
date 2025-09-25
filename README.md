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
