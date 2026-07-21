# Precision Cardiology: Hybrid Ensemble Modeling for Heart Disease Prediction

A full machine learning pipeline for population-scale cardiovascular risk screening, built on the CDC BRFSS 2020 survey (301,717 records, 18 features). Five algorithms are trained on an identical split, pushed through clinical threshold optimization and probability calibration, explained with SHAP, validated externally on the UCI Heart Disease dataset, and deployed as a Streamlit clinical risk portal.

> 📄 Full write-up: [`report/FinalReport.pdf`]

---

## Highlights

| Metric | Result |
|---|---|
| Best model | **LightGBM** (leaf-wise gradient boosting) |
| ROC-AUC | 0.841 |
| Recall @ clinical threshold (t=0.20) | **95.07%** (target: ≥95%) |
| False negatives | 270 / 5,475 (↓74.5% vs. default threshold) |
| Brier Score (post Platt calibration) | 0.086 (target: <0.10) |
| External validation (UCI dataset) | AUC = 0.895 (LightGBM), 0.904 (XGBoost) |
| Top predictors (SHAP) | AgeCategory, GenHealth, Sex, Smoking, Diabetic |

The core finding: **threshold optimization and calibration matter far more than algorithm choice or hyperparameter tuning.** Threshold selection alone cut missed diagnoses by 789 cases — a 14x larger improvement than hyperparameter search delivered.

---

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── report/
│   └── FinalReport.pdf              # Full written report
├── notebooks/
│   ├── 1_Common_EDA.html                   # Shared exploratory data analysis
│   ├── 2_Logistic_Regression.html          
│   ├── 3_Random_Forest.html                
│   ├── 4_LightGBM_XGBoost.html             
│   ├── 5_MLP_Neural_Network.html           
│   └── 6_AllModels_Comprehensive.html      # Combined comparison notebook
├── data/
│   ├── heart_2020_cleaned.csv              # Raw-ish CDC BRFSS 2020 (labeled, unencoded)
│   ├── heart_disease_encoded.csv            # Fully encoded feature matrix used for modeling
│   └── heart_disease_uci.csv                # External validation set (UCI Heart Disease)
└── app/
    └── streamlit_app.py                     # Clinical Risk Assessment Portal
```

> Notebooks are exported as HTML (from Jupyter) so results, plots, and SHAP visuals render directly on GitHub / in a browser without needing to re-run anything.

---

## Dataset

- **Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS), 2020 wave
- **Size:** 301,717 unique respondents after deduplication, 18 features, binary target (`HeartDisease`)
- **Class balance:** 8.97% positive (10.13:1 imbalance)
- **External validation set:** UCI Heart Disease (920 records, 4 clinical sites, objective clinical measurements)

Full feature encoding spec is in Section 4.3 / Appendix A of the report.

## Models Compared

| Model | ROC-AUC | Recall @ optimal threshold | Notes |
|---|---|---|---|
| LightGBM | 0.841 | 0.951 @ t=0.20 | **Deployed** — best recall/precision tradeoff, fastest training |
| XGBoost | 0.841 | 0.890 @ t=0.05 | Tied AUC, but compressed probability outputs limit threshold flexibility |
| Logistic Regression | 0.832 | 0.78 @ t=0.50 | Strong, fully interpretable baseline; recommended fallback |
| Random Forest | 0.818 | 0.39 @ t=0.50 | Conservative recall, not suitable for screening |
| Neural Network (MLP) | 0.837 | 0.79 @ t=0.50 | Confirms tree-based models outperform MLPs on this tabular data |

## Clinical Deployment

`app/streamlit_app.py` implements a three-tier risk assessment portal on top of the calibrated LightGBM model:

- Patient intake form (17 survey features)
- Real-time calibrated risk score + Plotly gauge
- Three-tier stratification: Low (<15%), Moderate (15–33%), High (≥33%)
- Auto-generated PDF report with SHAP-driven risk factors
- CSV audit trail logging

**Note:** the app expects a trained/serialized model artifact (e.g. a `.pkl`/`.joblib` file produced by the modeling notebooks) to be available locally — see [Running the App](#running-the-streamlit-app) below.

---

## Setup

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Running the Streamlit App

```bash
streamlit run app/streamlit_app.py
```

The app looks for a serialized model (calibrated LightGBM + preprocessor). If you don't have one yet, train it by running the modeling notebook (`notebooks/4_LightGBM_XGBoost.html` shows the process) and export the fitted pipeline with `joblib.dump(...)`, then point the app at that file.

---

## Key Methodology Notes

- **Class imbalance:** handled per-algorithm (`class_weight='balanced'`, `scale_pos_weight=10.13`, balanced batch sampling for the MLP) rather than SMOTE, to avoid synthetic samples on mixed binary/ordinal features.
- **Threshold optimization:** systematic sweep t=0.05→0.95 targeting Recall ≥95% for the positive class, since missed diagnoses are far costlier than unnecessary follow-up in a screening context.
- **Calibration:** Platt (sigmoid) scaling, validated against isotonic regression, evaluated via Brier Score.
- **Explainability:** SHAP TreeExplainer for LightGBM and XGBoost, cross-validated for consistency between the two independently trained models.
- **External validation:** both top models retrained/evaluated on the UCI Heart Disease dataset to test generalization beyond BRFSS survey features.

## Limitations

This is a research/coursework project, not a validated clinical tool. It relies on self-reported survey data (no lab measurements), a single cross-sectional wave, and has not undergone fairness auditing across demographic subgroups or prospective clinical validation. See Section 16 of the report for the full limitations discussion.

## Team

Deblina Roy · Ansh Gupta · Nayan Dowerah · Rahul Mishra
MS in Data Science, Northwestern University — MSDS 422

## License

MIT
