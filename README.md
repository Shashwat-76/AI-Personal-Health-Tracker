# AI Personal Health Tracker ❤️

A Machine Learning demo that analyzes fitness, diet, sleep and lifestyle data to predict a wellness score, show historical trends and give rule-based health insights in a Streamlit dashboard.

> **Disclaimer:** This project is for education and demonstration only. It is not a medical diagnostic or treatment system, and the included dataset is synthetic.

## 🚀 Features

- Wellness score prediction with Random Forest Regression
- Rule-based health insights
- Weekly and monthly trend analysis
- Interactive Plotly charts
- Streamlit web dashboard
- Model evaluation using MAE, RMSE and R²
- Trained model saved with Joblib
- Modular Python project structure

## 🧠 Machine Learning Workflow

```text
Synthetic data → Drop missing rows → Train/test split (80/20) → Random Forest
→ Evaluation → Wellness score prediction → Rule-based insights → Dashboard
```

## 📊 Model Inputs

Sleep hours, daily steps, exercise minutes, water intake, calories, protein intake, stress level, resting heart rate and BMI.

The target, `wellness_score`, is a synthetic value calculated from these indicators (calories are not part of the formula).

## 🛠️ Technologies

Python, Pandas, NumPy, Scikit-learn, Plotly, Streamlit, Joblib

## 📁 Project Structure

```text
AI-Personal-Health-Tracker/
├── README.md
├── SKILL.md
└── ai_personal_health_tracker/
    ├── app.py
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    ├── data/
    │   └── health_data.csv
    ├── models/
    │   ├── wellness_regression.joblib
    │   └── metrics.json
    └── src/
        ├── __init__.py
        ├── generate_data.py
        ├── train_model.py
        ├── predictor.py
        ├── trend_analysis.py
        ├── health_agent.py
        └── api_adapters.py
```

## ⚙️ Installation

Requires Python 3.11 or newer.

```bash
git clone https://github.com/Shashwat-76/AI-Personal-Health-Tracker.git
cd AI-Personal-Health-Tracker/ai_personal_health_tracker
pip install -r requirements.txt
```

## ▶️ Running the Project

A dataset and trained model are included, so you can start the app directly:

```bash
python -m streamlit run app.py
```

To rebuild the synthetic dataset and retrain the model (this overwrites the included files):

```bash
python src/generate_data.py
python src/train_model.py
```

## 📈 Model Results

| Metric | Value | Meaning |
|---|---|---|
| MAE | 3.193 | Average absolute error in score points |
| RMSE | 3.952 | Error with larger misses weighted more |
| R² | 0.657 | Share of score variation the model explains |

These are measured on synthetic data and say nothing about real-world health accuracy.

## 🤖 Health Insights

`health_agent.py` applies fixed thresholds (no LLM) to flag or note sleep, steps, stress, hydration and resting heart rate, and to comment on the overall score.

## 🔌 External Data

`api_adapters.py` only checks that a DataFrame has the required columns. There is no Fitbit, Apple Health or Google Fit integration yet.

## 🔮 Future Improvements

- Fitbit and Apple Health integration
- User authentication and cloud database
- Personalized retraining and time-series forecasting
- LLM-powered health assistant
- Automated tests, Docker and cloud deployment
- Model monitoring

## 👨‍💻 Author

**Shashwat Upadhyaya**, B.Tech Computer Science Engineering (Artificial Intelligence), Noida Institute of Engineering & Technology

GitHub: https://github.com/Shashwat-76
