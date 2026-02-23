# Fake Job Posting Risk Analyzer

A Machine Learning and Rule-based web application designed to analyze job descriptions and detect potential scams in the Indian job market.

## Overview
This application uses a hybrid approach to classify job descriptions. It combines a TF-IDF Logistic Regression model with a robust Python Rule-Based system to detect common scam patterns (e.g., asking for registration fees, telegram HR only, unrealistic salaries, etc.).

## Features
- **Hybrid Detection Engine**: Combines Python Scikit-learn Machine Learning (Logistic Regression) with Rule-Based scoring.
- **Premium UI**: A sleek, dark-mode frontend built with HTML, Tailwind CSS, and vanilla JavaScript featuring glassmorphism and smooth animations.
- **Risk Report**: Generates a risk score (0-100), a risk level (Safe, Suspicious, High Risk), and explains triggered signals.
- **Text Highlighting**: Visually highlights suspicious and safe phrases within the input text.

## Tech Stack
- **Backend**: Python, FastAPI, Scikit-learn, Pandas
- **Frontend**: HTML5, Vanilla JavaScript, Tailwind CSS (via CDN)

## Project Structure
```
Fake-Job-Posting-Risk-Analyzer/
├── backend/
│   ├── main.py       # FastAPI application and endpoint
│   ├── rules.py      # Rule-based logic engine
│   ├── train.py      # Script to generate synthetic dataset and train ML model
│   └── model.pkl     # Pre-trained ML model and vectorizer
├── frontend/
│   ├── index.html    # Web UI template
│   ├── script.js     # Frontend logic and API integration
│   └── styles.css    # Custom CSS and animations
└── README.md
```

## How to Run Locally

### Prerequisites
Make sure you have Python installed. You will need the following Python packages:
```bash
pip install fastapi scikit-learn pandas uvicorn
```

### 1. Start the Backend
Navigate to the `backend` directory and run the FastAPI server:
```bash
cd backend
python -m uvicorn main:app --reload --port 8000
```
*(The API will be available at `http://localhost:8000`)*

### 2. Run the Frontend
You can simply open the `index.html` file in your preferred web browser. No frontend build step or server is required.
```bash
# On Windows
start frontend/index.html
```

## Training the Model
If you want to re-train the model with new data, simply run the `train.py` script:
```bash
cd backend
python train.py
```
This will generate a new `model.pkl` file based on the synthetic dataset inside `train.py`.

## Author
Muzamil Amin Mir
