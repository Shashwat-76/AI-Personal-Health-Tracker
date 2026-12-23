---
name: ai-personal-health-tracker
description: Use when running, debugging or extending the AI Personal Health Tracker, a Streamlit app that predicts a synthetic wellness score with a Random Forest model and shows trends and rule-based insights.
---

# AI Personal Health Tracker

An educational demo. The data is synthetic and nothing here is medical advice.

## Setup and run

Requires Python 3.11 or newer.

All code lives in `ai_personal_health_tracker/`. Run every command from that folder.

```bash
cd ai_personal_health_tracker
pip install -r requirements.txt
python -m streamlit run app.py
```

The repository includes a trained model and dataset. If `models/wellness_regression.joblib` is missing, run both commands below before starting the app. They also rebuild existing files:

```bash
python src/generate_data.py   # overwrites data/health_data.csv
python src/train_model.py     # overwrites the model and models/metrics.json
```

## Code map

| File | Role |
|---|---|
| `app.py` | Streamlit UI: sidebar inputs, metrics, insights, charts |
| `src/generate_data.py` | Creates 365 days of synthetic data and the `wellness_score` target |
| `src/train_model.py` | Trains the Random Forest, saves the model and MAE, RMSE, R² |
| `src/predictor.py` | Loads the saved model at import and predicts one row |
| `src/trend_analysis.py` | Weekly and monthly averages |
| `src/health_agent.py` | Threshold rules that produce the insight text (no LLM) |
| `src/api_adapters.py` | Column validation for future data imports, not used by the app yet |

## Model inputs

`sleep_hours`, `steps`, `exercise_minutes`, `water_liters`, `calories`, `protein_g`, `stress_level`, `resting_heart_rate`, `bmi`

`calories` is a model input but is not part of the synthetic score formula.

## When changing things

- **New feature:** update `generate_data.py`, `FEATURES` in `train_model.py`, the sidebar and `current` dict in `app.py`, and `REQUIRED_COLUMNS` in `api_adapters.py`. Then regenerate and retrain.
- **New insight:** add a rule in `generate_insights()` in `health_agent.py`. Keep the wording general, with no diagnosis or treatment advice.
- **Retraining:** if metrics change, update the results listed in the root `README.md`.

## Gotchas

- Dataset dates end on the day it is generated, so regenerating changes every date in the CSV.
- `scikit-learn` is pinned to the version that saved the model. If you change the pin, retrain.
- There are no automated tests. After a change, run the app and check that the score, insights and both trend tabs load.
