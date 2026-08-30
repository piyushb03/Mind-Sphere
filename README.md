# 🧠 MindSphere : AI based Mental Health Assessment

A full-stack machine learning application demonstrating an optimized CatBoost classification pipeline with advanced temporal feature engineering and SHAP-based model explainability for assessing mental health treatment-seeking likelihood.

## 📌 Overview

MindSphere is a web application that assesses the likelihood of an individual seeking treatment for a mental health condition based on lifestyle, demographic, and psychological factors. The machine learning pipeline features native handling of high-cardinality categorical features and temporal data extraction, utilizing an optimized CatBoost architecture to prevent overfitting. It prioritizes explainable AI (XAI), providing users with risk scores and visual explanations of predictions.

## 🌟 Features

- **Advanced AI Engine**: Highly optimized CatBoost Classifier designed for complex categorical datasets
- **SHAP Explainability**: Shapley Additive Explanations for feature importance visualization
- **Dynamic Dashboard**: Real-time assessment form mapped to model features
- **Secure Authentication**: Hashed passwords and Google OAuth 2.0 integration
- **PDF Reports**: Professional assessment report generation
- **Responsive Design**: Mobile and desktop optimization

## 🛠️ Tech Stack

**Frontend**: HTML5, CSS3, JavaScript

**Backend**: Flask, Flask-SQLAlchemy, Flask-Login, Authlib

**Data Science**: CatBoost, SHAP, Pandas, NumPy, Scikit-learn

## 🚀 Installation

### 1. Clone Repository
```bash
git clone https://github.com/piyushb03/Mind-Sphere.git
cd MindSphere
```

### 2. Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment
Create `.env`:
```
SECRET_KEY=your_secret_key_here
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
FORMSPREE_ENDPOINT=https://formspree.io/f/your_form_id
```

### 5. Run Application
```bash
python app.py
```
Visit `http://127.0.0.1:5000`


## 📂 Project Structure

```
MindSphere/
├── app.py                 # Flask entry point
├── model_utils.py         # AI logic and SHAP visualization
├── train_model.py         # Model training script
├── requirements.txt       # Dependencies
├── .env                   # Environment variables (gitignored)
├── models/                # Serialized models
