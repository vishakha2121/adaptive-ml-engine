<div align="center">

# 🧠 Adaptive ML Engine

**An Intelligent AutoML System for Automated Algorithm Selection**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://python.org)
[![React](https://img.shields.io/badge/React-18.2-61DAFB.svg)](https://reactjs.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E.svg)](https://scikit-learn.org)
[![Gemini](https://img.shields.io/badge/Gemini_API-AI%20Powered-8E75B2.svg)](https://deepmind.google/technologies/gemini/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Active%20Development-success.svg)]()

> **Upload CSV → Auto-detect Problem Type → Recommend Algorithms → Tune Hyperparameters → Return Best Model with AI Explanation.**

</div>

---

## 📖 Table of Contents

1. [Introduction](#-introduction)
2. [Problem Statement](#-problem-statement)
3. [Key Features](#-key-features)
4. [How It Works](#-how-it-works)
5. [System Architecture](#-system-architecture)
6. [Tech Stack](#-tech-stack)
7. [Folder Structure](#-folder-structure)
8. [Prerequisites](#-prerequisites)
9. [Installation & Setup Guide](#-installation--setup-guide)
10. [API Documentation](#-api-documentation)
11. [Database Schema](#-database-schema)
12. [Screenshots](#-screenshots)
13. [Future Scope](#-future-scope)
14. [Contributing](#-contributing)
15. [License](#-license)
16. [Contact & Author](#-contact--author)

---

## 🌟 Introduction

**Adaptive ML Engine** is a beginner-friendly, CPU-optimized **AutoML (Automated Machine Learning)** system designed to remove the guesswork from model selection. 

In traditional machine learning workflows, data scientists spend hours manually testing different algorithms, selecting features, and tuning hyperparameters. This project automates that entire pipeline. You simply upload a dataset (CSV), and the engine intelligently profiles the data, understands the problem type, selects the best candidate algorithms, tunes them, and returns the winning model — all explained in plain English by **Google's Gemini AI**.

> **"Let the algorithm pick itself."**

---

## 🎯 Problem Statement

Choosing the right machine learning algorithm is often a trial-and-error process. Beginners struggle with questions like:
- *Is this a classification or regression problem?*
- *Should I use Random Forest or SVM?*
- *Which features are actually important?*
- *What hyperparameters should I use?*

**Adaptive ML Engine** solves this by providing an automated pipeline that makes these decisions based on the **statistical characteristics of your dataset**.

---

## ✨ Key Features

- 🔄 **One-Click Automated Pipeline**: From raw CSV to trained model.
- 📊 **Automatic Data Profiling**: Instantly detects rows, columns, data types, missing values, and class imbalance.
- 🧠 **Problem Type Detection**: Auto-classifies the problem as Classification, Regression, or Clustering.
- 🎯 **Intelligent Algorithm Recommender**: Shortlists the best models (Random Forest, XGBoost, Logistic Regression, etc.) based on data shape and feature types.
- 🧪 **Feature Selection**: Applies Mutual Information, Chi-Square, and Variance Thresholding to drop irrelevant features.
- ⚙️ **Hyperparameter Tuning**: Uses GridSearchCV / RandomizedSearchCV to find optimal settings.
- 🏆 **Model Comparison**: Cross-validates all candidate models and ranks them side-by-side.
- 🤖 **AI Explanations**: Integrates **Google Gemini API** to explain *why* the winning algorithm was selected in natural language.
- 💾 **Experiment History**: Stores past runs, datasets, and metrics in SQLite.
- 🎨 **Beautiful UI**: Responsive React dashboard with dark mode, drag-and-drop uploads, and interactive charts.
- 🖥️ **CPU Friendly**: Optimized for standard laptops. No GPU required.

---

## ⚙️ How It Works

The core pipeline consists of 6 automated steps:

1. **Data Ingestion**: User uploads a `.csv` file via the React frontend.
2. **Profiling**: The Python backend analyzes the dataset schema, identifies missing values, and calculates statistical distributions.
3. **Problem Detection**: The target column is analyzed to determine if it's continuous (Regression) or categorical (Classification).
4. **Algorithm Recommender**: A rule-based engine selects top algorithms. (e.g., if dataset is large and has mixed dtypes, recommend XGBoost).
5. **Feature Selection & Tuning**: Irrelevant features are dropped. Candidate models are trained using cross-validation and hyperparameter tuning.
6. **Evaluation & AI Explanation**: The best model is selected based on F1/Accuracy (or RMSE/R²). The results are then sent to Gemini API to generate a human-readable explanation.

---

## 🏗️ System Architecture

```text
[ React Frontend ]
       │
       │ (REST API / Axios)
       ▼
[ Flask/FastAPI Backend ] ─── (Stores metadata) ───> [ SQLite Database ]
       │
       ├── [ Data Profiler Service ]
       ├── [ Problem Detector Service ]
       ├── [ Algorithm Recommender ]
       ├── [ Feature Selector ]
       ├── [ Hyperparameter Tuner ]
       ├── [ Model Evaluator ]
       │
       ▼
[ Google Gemini API ] (Generates Natural Language Explanation)

adaptive-ml-engine/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   ├── run.py
│   ├── database/            # SQLite logic, models, schema
│   ├── routes/              # API endpoints (upload, train, etc.)
│   ├── services/            # Core business logic (ML, profiling)
│   ├── ml_engine/           # Algorithms, grids, pipelines
│   ├── uploads/             # Temporary storage for CSVs
│   ├── trained_models/      # Saved .pkl models
│   └── tests/               # Pytest unit tests
├── frontend/
│   ├── src/
│   │   ├── api/             # Axios API calls
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Full page views
│   │   ├── routes/          # React Router setup
│   │   ├── hooks/           # Custom React hooks
│   │   └── utils/           # Helpers & validators
│   ├── package.json
│   └── vite.config.js
├── database/                # SQL scripts & migrations
├── docs/                    # Project documentation
├── postman/                 # API testing collection
└── scripts/                 # Setup and run scripts

git clone https://github.com/vishakha2121/adaptive-ml-engine.git
cd adaptive-ml-engine


# Navigate to backend folder
cd backend

# Create a virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
# Create a .env file in the backend/ folder and add your API key
echo "GEMINI_API_KEY=your_api_key_here" > .env

# Initialize the database
python ../scripts/init_db.py

# Run the backend server
python run.py


# Open a new terminal, navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Create environment variables
echo "VITE_API_URL=http://localhost:5000/api" > .env

# Run the development server
npm run dev