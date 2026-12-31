# Diabetes Risk Intelligence

An end-to-end healthcare data analytics and machine learning web application built on the **BRFSS 2015 Diabetes Health Indicators** dataset. It explores three variants of the dataset, trains and evaluates a classification model for each, and exposes an interactive Flask dashboard for dataset exploration, risk assessment, and PDF report generation.

**🌐 Live Demo:** [https://diabetes-risk-intelligence.onrender.com](https://diabetes-risk-intelligence.onrender.com) — open this link to use the deployed web app (deployed on Render).

> **Disclaimer:** Model outputs are educational classification estimates, not medical diagnoses.

---

## Features

- **Multi-dataset exploration** — class distributions, descriptive statistics, missing-value/duplicate checks, BMI-by-class averages, and diabetes rates across health indicators.
- **Interactive charts** — Plotly visualizations rendered in the browser for every dataset.
- **21-feature risk assessment** — enter health information, choose one of the three trained models, and get a predicted class plus per-class probabilities.
- **Model evaluation** — accuracy, macro precision, recall, and F1 score for all three models.
- **Downloadable PDF report** — generated on demand with ReportLab, containing the dataset comparison and model evaluation tables.
- **Responsive single-page UI** — HTML/CSS/JavaScript frontend served by Flask, with Plotly bundled locally (no CDN dependency).

---

## Datasets

All datasets come from the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015 diabetes health indicators and contain 21 predictor columns + 1 target column. They are stored in `dataset/`.

| Variant | File | Target | Records | Classes | Missing | Duplicates |
|---|---|---|---:|---:|---:|---:|
| Diabetes 012 | `diabetes_012_health_indicators_BRFSS2015.csv` | `Diabetes_012` | 253,680 | 3 (No Diabetes / Prediabetes / Diabetes) | 0 | 23,899 |
| Binary 50/50 | `diabetes_binary_5050split_health_indicators_BRFSS2015.csv` | `Diabetes_binary` | 70,692 | 2 (No Diabetes / Diabetes) | 0 | 1,635 |
| Binary Full | `diabetes_binary_health_indicators_BRFSS2015.csv` | `Diabetes_binary` | 253,680 | 2 (No Diabetes / Diabetes) | 0 | 24,206 |

Total records across the three datasets: **578,052**.

### Features (21 columns)

| Feature | Description / coding |
|---|---|
| `HighBP` | High blood pressure (0 = No, 1 = Yes) |
| `HighChol` | High cholesterol (0 = No, 1 = Yes) |
| `CholCheck` | Cholesterol check in past 5 years (0/1) |
| `BMI` | Body mass index |
| `Smoker` | Smoked at least 100 cigarettes (0/1) |
| `Stroke` | History of stroke (0/1) |
| `HeartDiseaseorAttack` | Coronary heart disease or myocardial infarction (0/1) |
| `PhysActivity` | Physical activity in past 30 days (0/1) |
| `Fruits` | Consumed fruit 1+ times per day (0/1) |
| `Veggies` | Consumed vegetables 1+ times per day (0/1) |
| `HvyAlcoholConsump` | Heavy alcohol consumption (0/1) |
| `AnyHealthcare` | Has any kind of healthcare coverage (0/1) |
| `NoDocbcCost` | Could not see doctor due to cost in past 12 months (0/1) |
| `GenHlth` | General health rating (1 = Excellent … 5 = Poor) |
| `MentHlth` | Days of poor mental health in past 30 days (0–30) |
| `PhysHlth` | Days of poor physical health in past 30 days (0–30) |
| `DiffWalk` | Serious difficulty walking or climbing stairs (0/1) |
| `Sex` | 0 = Female, 1 = Male |
| `Age` | Age bracket (1 = 18–24 … 13 = 80+) |
| `Education` | Education level (1 = Never attended … 6 = College graduate) |
| `Income` | Income bracket (1 = < $10,000 … 8 = ≥ $75,000) |

---

## Machine Learning

`train_model.py` trains one model per dataset:

- **Split:** 80/20 stratified train/test split (`random_state=42`)
- **Pipeline:** `StandardScaler` → `LogisticRegression(max_iter=1000, class_weight="balanced", solver="lbfgs", random_state=42)`
- **Artifacts:** `model/<Variant>_model.pkl` and `model/<Variant>_features.pkl`, plus `model/model_evaluation.csv`

### Evaluation results (20% held-out test set, macro-averaged)

| Dataset | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Diabetes_012 | 64.58% | 44.56% | 52.42% | 42.69% |
| Binary_50_50 | 74.58% | 74.61% | 74.58% | 74.57% |
| Binary_Full | 73.15% | 63.01% | 74.39% | 63.23% |

The pre-trained `.pkl` files are included in `model/`, so the web app runs without retraining. Retraining with a different scikit-learn version may produce a version warning when loading the pickles; retrain with `python train_model.py` in the same environment to avoid it.

---

## Project Structure

```text
.
├── app.py                     # Flask app: routes, analytics, predictions, PDF report
├── train_model.py             # Trains 3 logistic regression pipelines & writes metrics
├── data_analysis.py           # Standalone EDA script: CSV stats + matplotlib/seaborn charts
├── rename_model.py            # Utility to normalize legacy model filenames
├── requirements.txt           # Python dependencies
├── dataset/                   # 3 BRFSS 2015 CSV datasets
├── model/                     # Trained .pkl models, feature lists, evaluation CSVs
├── analysis_results/          # Precomputed statistics, distributions, and PNG charts
├── templates/
│   └── index.html             # Single-page dashboard UI
└── static/
    ├── css/style.css          # Styles
    └── js/
        ├── script.js          # API calls, form handling, Plotly rendering
        └── plotly.min.js      # Bundled Plotly (Plotly.js 2.35.2, MIT)
```

---

## Getting Started

### Prerequisites

- Python 3.8+ (3.11+ recommended)
- `pip`

### Installation

```bash
git clone https://github.com/SohanKumarB/DATATHON_project-Diabetes_Risk_Intelligence.git
cd DATATHON_project-Diabetes_Risk_Intelligence

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Run the web app

```bash
python app.py
```

Open **http://localhost:5000** in your browser. The server binds to `0.0.0.0:5000`; change host/port in `app.py` if needed.

### Regenerate the analysis and models (optional)

```bash
python data_analysis.py          # Writes statistics and charts to analysis_results/
python train_model.py            # Retrains models and overwrites model/*.pkl + evaluation CSV
```

---

## Deployment (Render)

**Live site:** [https://diabetes-risk-intelligence.onrender.com](https://diabetes-risk-intelligence.onrender.com)

This project is deployed on Render using the ready-to-use [Render Blueprint](https://render.com/docs/blueprint-spec) (`render.yaml`) included in this repository. To deploy your own instance, it takes about a minute:

1. Make sure the deployment files (`render.yaml`, `Procfile`, updated `requirements.txt`) are on the branch you deploy from (the Blueprint is configured for the `main` branch).
2. In the [Render Dashboard](https://dashboard.render.com), choose **New + → Blueprint**, connect your GitHub account, and select this repository. Render reads `render.yaml` automatically.
   - Blueprint name: `diabetes-risk-intelligence`
   - Blueprint path: `./render.yaml`
3. Review the service settings and click **Apply**. Render installs the dependencies, starts the app with Gunicorn, and serves it at `https://diabetes-risk-intelligence.onrender.com` (your own instance gets its own `.onrender.com` URL).

The Blueprint creates a Python web service with these settings:

| Setting | Value |
|---|---|
| Build command | `pip install -r requirements.txt` |
| Start command | `gunicorn -w 1 --threads 4 --timeout 120 -b 0.0.0.0:$PORT app:app` |
| Python version | 3.13.0 (`PYTHON_VERSION` env var) |
| Health check | `/api/status` |
| Plan | Free |

Notes:

- **Single Gunicorn worker is intentional.** `app.py` caches all three datasets in memory after the first request, so extra workers would multiply RAM usage. Threads handle concurrent requests on the one worker.
- **Free plan limits:** the service spins down after ~15 minutes of inactivity (first request after that takes up to a minute to wake) and has 512 MB RAM, which is enough for the cached datasets. If you see restarts/OOM errors, upgrade the instance to **Standard (2 GB)** in the Render dashboard.
- **Python/scikit-learn versions:** the committed `.pkl` models were pickled with scikit-learn 1.10.0, which needs Python ≥ 3.12. `requirements.txt` pins `scikit-learn==1.10.0` and the Blueprint sets Python 3.13.0, so the models load without version warnings.
- Deploys are automatic: every push to `main` triggers a new Render deploy. A `Procfile` with the same Gunicorn command is also included for manual (non-Blueprint) service creation.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Renders the dashboard |
| `GET` | `/api/status` | Health check |
| `GET` | `/api/dashboard` | Total record count, dataset and feature counts |
| `GET` | `/api/analyze` | Per-dataset summaries and class-distribution charts |
| `GET` | `/api/compare` | Dataset comparison (records, features, missing, duplicates) |
| `GET` | `/api/model-metrics` | Model evaluation metrics |
| `GET` | `/api/dataset/<key>` | Detailed insights, charts, BMI by class, indicators, metrics (`key`: `diabetes_012`, `binary_5050`, `binary_full`) |
| `POST` | `/api/predict` | Predict risk from 21 features + `dataset` key; returns label, class ID, confidence, and per-class probabilities |
| `GET` | `/api/report/download` | Downloads `Diabetes_Risk_Intelligence_Report.pdf` |

### Example prediction request

```bash
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "dataset": "diabetes_012",
    "HighBP": 1, "HighChol": 1, "CholCheck": 1, "BMI": 32,
    "Smoker": 1, "Stroke": 0, "HeartDiseaseorAttack": 0,
    "PhysActivity": 0, "Fruits": 0, "Veggies": 0,
    "HvyAlcoholConsump": 0, "AnyHealthcare": 1, "NoDocbcCost": 0,
    "GenHlth": 3, "MentHlth": 5, "PhysHlth": 10, "DiffWalk": 1,
    "Sex": 1, "Age": 9, "Education": 5, "Income": 5
  }'
```

```json
{
  "success": true,
  "dataset": "Diabetes 012",
  "prediction": "Diabetes",
  "class_id": 2,
  "confidence": 49.37,
  "probabilities": [
    {"class": 0, "label": "No Diabetes", "probability": 14.1},
    {"class": 1, "label": "Prediabetes", "probability": 36.53},
    {"class": 2, "label": "Diabetes", "probability": 49.37}
  ]
}
```

---

## Data Source & License

Dataset: **Diabetes Health Indicators Dataset (BRFSS 2015)**, derived from the CDC Behavioral Risk Factor Surveillance System. Plotly.js is included under the MIT License. This project is for educational and demonstration purposes only and is not a clinical tool.
