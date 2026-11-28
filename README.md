# 🧠 Mental Health Score Predictor

A Machine Learning web application that predicts mental health scores based on lifestyle and behavioral factors. Built using Python, Scikit-learn, FastAPI, HTML, CSS, and JavaScript, it combines predictive modeling with a user-friendly interface.

## ✨ Features

- Predicts mental health scores using lifestyle and behavioral inputs
- Machine Learning model built with Scikit-learn
- FastAPI backend for prediction requests
- Interactive frontend using HTML, CSS, and JavaScript
- Input validation using Pydantic
- REST API for model integration
- Interactive API documentation

## 🛠️ Tech Stack

- **Python**
- **Pandas**
- **Scikit-learn**
- **Joblib**
- **FastAPI**
- **Pydantic**
- **HTML5**
- **CSS3**
- **JavaScript**

## 📂 Project Structure

```text
MENTAL-HEALTH-SCORE-PREDICTOR/
├── ML_Project.html
├── ML_Project.ipynb
├── Mental_Health_Model.pkl
├── Student Social Media And Mental Health Impact.csv
├── index.html
├── main.py
├── requirements.txt
├── script.js
└── style.css
```

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/swopnil676/MENTAL-HEALTH-SCORE-PREDICTOR.git
cd MENTAL-HEALTH-SCORE-PREDICTOR
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI server

```bash
uvicorn main:app --reload
```

### 5. 🌐 Live URLs

- **Main Web Application:** https://mental-health-score-predictor-1-ldvt.onrender.com
- **Backend API:** https://mental-health-score-predictor-t3vo.onrender.com

### 6. Open the application

Open `index.html` in your browser while the FastAPI server is running.

## 🔌 API Endpoint

### Predict Mental Health Score

**Endpoint:** `POST /predict`

The API accepts lifestyle and behavioral information and returns a predicted mental health score.

### Example Request

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Education",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 50,
  "study_hours": 6,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
```

### Example Response

```json
{
  "predicted_mental_health_score": 6.78
}
```

## 📖 API Documentation

FastAPI provides interactive API documentation.

After starting the server, visit:

- **Swagger UI:** https://mental-health-score-predictor-t3vo.onrender.com/docs
- **ReDoc:** https://mental-health-score-predictor-t3vo.onrender.com/redoc

## 📊 Machine Learning Model

The trained model is saved as:

`Mental_Health_Model.pkl`

The application loads the model using Joblib and generates predictions through the model's `predict()` method.

## 📁 Dataset

The project uses the dataset:

`Student Social Media And Mental Health Impact.csv`

The dataset contains student lifestyle and social media usage information used for machine learning analysis and prediction.

## 👨‍💻 Author

**Swopnil Biswas**

GitHub: [@swopnil676](https://github.com/swopnil676)

## ⭐ Support

If you find this project useful, consider giving the repository a star!

[View Repository](https://github.com/swopnil676/MENTAL-HEALTH-SCORE-PREDICTOR)

---

**Disclaimer:** This project is developed for educational purposes. Predictions are not medical diagnoses and should not replace professional mental health advice.
