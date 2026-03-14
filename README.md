# Customer Churn Prediction (ANN)

This project predicts customer churn using an Artificial Neural Network (TensorFlow/Keras) and provides a simple Streamlit web app for inference.

## Project Files

- `app.py`: Streamlit app for churn prediction
- `model.h5`: Trained ANN model
- `label_encoder_gender.pkl`: Label encoder for `Gender`
- `one_hot_encoder_geo.pkl`: One-hot encoder for `Geography`
- `scaler.pkl`: Feature scaler used before prediction
- `Churn_Modelling.csv`: Dataset used for training/analysis
- `experements.ipynb`: Training/experimentation notebook
- `prediction.ipynb`: Notebook for prediction workflow
- `requirements.txt`: Python dependencies

## Setup

1. Activate the project environment:

```bash
source /opt/anaconda3/etc/profile.d/conda.sh
conda activate "/Users/anasstissir/ai learning/ann/venv"
```

2. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the App

```bash
streamlit run app.py
```

Then open the local Streamlit URL shown in your terminal (usually `http://localhost:8501`).

## Model Inputs (from UI)

- Geography
- Gender
- Age
- Balance
- Credit Score
- Estimated Salary
- Tenure
- Number of Products
- Has Credit Card
- Is Active Member

The app preprocesses these inputs with the saved encoders/scaler and returns a churn prediction.
