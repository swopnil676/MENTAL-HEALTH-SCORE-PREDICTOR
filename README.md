# 🧠 Mental Health Score Predictor

A Machine Learning web application that predicts mental health scores based on lifestyle and behavioral factors. Built using Python, Scikit-learn, FastAPI, HTML, CSS, and JavaScript, this project combines predictive modeling with a user-friendly web interface.

## 🌐 Live URLs

- **Main Web Application:** https://mental-health-score-predictor-1-ldvt.onrender.com
- **Backend API:** https://mental-health-score-predictor-t3vo.onrender.com

## ✨ Features

- Predicts mental health scores based on lifestyle and behavioral inputs
- Machine Learning model developed using Scikit-learn
- FastAPI backend for handling prediction requests
- Interactive frontend built with HTML, CSS, and JavaScript
- Input validation using Pydantic
- REST API integration
- Interactive API documentation

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend and ML development |
| Pandas | Data manipulation |
| Scikit-learn | Machine Learning |
| Joblib | Model loading |
| FastAPI | Backend API |
| Pydantic | Data validation |
| HTML5 | Web structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend functionality |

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

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/swopnil676/MENTAL-HEALTH-SCORE-PREDICTOR.git
cd MENTAL-HEALTH-SCORE-PREDICTOR
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

**PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Command Prompt:**

```cmd
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI Backend

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

### 5. Run the Frontend

Open `index.html` in your browser while the FastAPI server is running.

Alternatively, use the deployed application:

**Live Application:** https://mental-health-score-predictor-1-ldvt.onrender.com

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

*Note: The example values are illustrative. Actual predictions depend on the input data and the trained model.*

## 📖 API Documentation

FastAPI provides interactive API documentation.

Once the backend is running, access:

- **Swagger UI:** https://mental-health-score-predictor-t3vo.onrender.com/docs
- **ReDoc:** https://mental-health-score-predictor-t3vo.onrender.com/redoc

## 📊 Machine Learning Model

The trained Machine Learning model is saved as:

```text
Mental_Health_Model.pkl
```

The application loads the model using Joblib and generates predictions through the model's `predict()` method.

## 📁 Dataset

The project uses the following dataset:

```text
Student Social Media And Mental Health Impact.csv
```

The dataset contains student lifestyle and social media usage information used for data analysis and Machine Learning model development.

## 👨‍💻 Author

**Swopnil Biswas**

- GitHub: https://github.com/swopnil676

## ⭐ Support

If you find this project useful, consider giving the repository a star!

**Repository:** https://github.com/swopnil676/MENTAL-HEALTH-SCORE-PREDICTOR

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. The predicted scores are not medical diagnoses and should not replace professional mental health advice or assessment.
