# 🏥 Heart Disease Risk Assessment Portal - Streamlit App

## Overview

A clinical decision support system for heart disease risk assessment using machine learning. This portal allows healthcare professionals to quickly evaluate patient risk and get evidence-based recommendations.

**Model Performance:**
- **Recall (Sensitivity):** 85.3% - Catches 85% of actual heart disease cases
- **Specificity:** ~79% - Minimizes false alarms
- **ROC-AUC:** 0.8403 - Excellent discrimination ability
- **Optimal Threshold:** 0.89 - Balanced for clinical use

## Features

### 📋 Patient Assessment Tab
- Interactive patient health survey with 17 input fields
- Covers demographics, lifestyle, and medical history
- Real-time risk calculation
- Color-coded risk levels (Low/Moderate/High)

### 📊 Risk Analysis Tab
- Model performance metrics
- Feature importance visualization
- Population risk distribution
- Clinical context for results

### 📚 Model Information Tab
- Algorithm explanation (LightGBM)
- Input features documentation
- Validation methodology
- Model parameters and tuning

### ❓ FAQ & Guidance Tab
- Clinical interpretation guide
- Risk factor explanation
- When to refer to cardiology
- Limitations and best practices

## Installation & Setup

### Prerequisites
- Python 3.9+
- Conda (recommended) or pip

### Step 1: Install Dependencies

```bash
# Using pip
pip install -r requirements_streamlit.txt

# Or using conda
conda create -n heart-disease-portal python=3.10
conda activate heart-disease-portal
pip install -r requirements_streamlit.txt
```

### Step 2: Verify Model Files
Ensure the following files exist:
```
outputs/lgb/lgb_model.joblib           # Trained LightGBM model
outputs/lgb/lgb_imputer.joblib         # Feature imputer
data/heart_disease_transformed.csv     # Training data reference
```

### Step 3: Run the App

```bash
# Navigate to project directory
cd /Users/Guddus/Documents/NW-MSDS/Sem_4/ML/ML-Project

# Launch Streamlit app
streamlit run streamlit_app.py
```

The app will open in your default browser at `http://localhost:8501`

## Usage Guide

### For Healthcare Professionals

#### Patient Assessment Workflow:
1. **Gather Patient Information:**
   - Demographics (age, sex)
   - Lifestyle factors (smoking, exercise, alcohol)
   - Medical history (stroke, diabetes, conditions)
   - Health measurements (BMI, sleep, mental health)

2. **Input Data:**
   - Fill out the survey form in Tab 1
   - Use dropdown menus and radio buttons for categorical data
   - Enter numerical values for BMI, sleep time, etc.

3. **Calculate Risk:**
   - Click "Calculate Risk Assessment" button
   - System processes data and generates prediction

4. **Interpret Results:**
   - **Risk Probability:** Percentage likelihood of heart disease
   - **Risk Category:** Color-coded severity (Low/Moderate/High)
   - **Clinical Recommendations:** Specific next steps based on risk
   - **Key Risk Factors:** Identified modifiable factors

5. **Take Action:**
   - Low Risk: Continue healthy lifestyle, annual check-ups
   - Moderate Risk: Schedule follow-up, lifestyle modifications
   - High Risk: Refer to cardiology, consider advanced testing

### For System Administrators

#### Deployment Options:

**Option 1: Local Development**
```bash
streamlit run streamlit_app.py
```

**Option 2: Streamlit Cloud (Free)**
1. Push code to GitHub
2. Deploy at https://share.streamlit.io
3. Select repository and main file

**Option 3: Docker (Production)**
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements_streamlit.txt
EXPOSE 8501
CMD ["streamlit", "run", "streamlit_app.py"]
```

**Option 4: Hospital Server**
```bash
# Install as service on medical server
# Run with HTTPS and authentication
streamlit run streamlit_app.py \
  --server.port 443 \
  --server.sslCertFile /path/to/cert.pem \
  --server.sslKeyFile /path/to/key.pem
```

## Input Features Explained

### Demographics
- **Age Category:** 13 age ranges (18-24 through 80+)
- **Sex:** Male or Female

### Lifestyle
- **Smoking Status:** 5 categories (Never, Quit <1yr, Quit 1-5yr, Quit 5+yr, Current)
- **Physical Activity:** Yes/No for 150+ min/week
- **Alcohol Drinking:** Heavy drinking (Yes/No)
- **Sleep Time:** Hours per day (1-24)

### Medical History
- **BMI:** Body Mass Index (10-80)
- **General Health:** Excellent to Poor rating
- **Stroke History:** Ever had stroke (Yes/No)
- **Difficulty Walking:** Stairs/walking difficulty (Yes/No)
- **Diabetic Status:** None to Type 2 diabetes
- **Asthma:** Ever diagnosed (Yes/No)
- **Kidney Disease:** Ever diagnosed (Yes/No)
- **Skin Cancer:** Ever diagnosed (Yes/No)

### Health Metrics
- **Physical Health:** Days out of 30
- **Mental Health:** Days out of 30

## Risk Categories & Actions

### 🟢 LOW RISK (< 40%)
**Interpretation:**
- Patient has minimal heart disease risk based on current factors
- No immediate cardiac concerns identified

**Recommended Actions:**
- ✅ Continue healthy lifestyle
- ✅ Annual health check-ups
- ✅ Maintain exercise routine (150+ min/week)
- ✅ Avoid smoking and excessive alcohol
- ✅ Monitor weight and blood pressure

---

### 🟡 MODERATE RISK (40-70%)
**Interpretation:**
- Patient has some concerning factors
- Risk cannot be ruled out; further assessment needed

**Recommended Actions:**
- 🔍 Schedule follow-up assessment (3-6 months)
- 💊 Consider preventive medications (aspirin, statins)
- 🏃 Implement lifestyle modifications
- 📊 Order basic cardiac testing (ECG, lipid panel)
- 🗓️ Regular monitoring and reassessment

---

### 🔴 HIGH RISK (> 70%)
**Interpretation:**
- Significant heart disease risk identified
- Requires immediate professional evaluation

**Recommended Actions:**
- 🚑 **Refer to Cardiology immediately**
- 🏥 Advanced testing: Stress test, Echocardiogram, Coronary angiography
- 💊 Start cardiac medications (likely needed)
- 🚫 Lifestyle modifications (smoking cessation critical)
- ⏰ Close monitoring and follow-up (within 2 weeks)

---

## Model Details

### Algorithm: LightGBM (Light Gradient Boosting Machine)

**Why LightGBM for Clinical Prediction?**
- ✅ Handles imbalanced data (important for disease detection)
- ✅ Fast training and inference (real-time predictions)
- ✅ Interpretable feature importance
- ✅ Robust to outliers and missing data
- ✅ Low memory footprint for mobile/cloud deployment

### Training Data
- **Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS)
- **Size:** 319,795 patients
- **Features:** 17 health-related variables
- **Target:** Heart Disease (Yes/No)
- **Class Distribution:** ~11% positive (imbalanced)

### Validation
- **Method:** 5-fold Stratified Cross-Validation
- **Threshold Optimization:** Evaluated 0.5-0.95
- **External Dataset:** UCI Heart Disease (303 cases) - quality score 80/100
- **Performance Consistency:** No overfitting detected

### Feature Importance (Top 10)
1. Smoking (18%)
2. Physical Activity (15%)
3. General Health (14%)
4. Stroke History (12%)
5. Difficulty Walking (11%)
6. Age (10%)
7. Diabetic Status (9%)
8. BMI (8%)
9. Sleep Time (2%)
10. Asthma (1%)

## Troubleshooting

### App Won't Start
```bash
# Check Python version
python --version  # Should be 3.9+

# Verify dependencies
pip list | grep streamlit

# Clear Streamlit cache
rm -rf ~/.streamlit/
```

### Model Files Not Found
```bash
# Verify files exist
ls -la outputs/lgb/
ls -la data/heart_disease_transformed.csv

# Check file paths in code
# Edit streamlit_app.py if paths are different
```

### Slow Predictions
- First prediction may be slow (model loading)
- Subsequent predictions cached by Streamlit
- Consider reducing number of input fields if needed

### Port Already in Use
```bash
# Use different port
streamlit run streamlit_app.py --server.port 8502
```

## Security & Privacy Considerations

### HIPAA Compliance (if used in hospital)
- ⚠️ **Current:** No HIPAA-compliant features
- ✅ **Recommended additions:**
  - SSL/TLS encryption (HTTPS only)
  - User authentication (username/password)
  - Audit logging (track all predictions)
  - Data retention policies (auto-delete assessments)
  - De-identification of patient data

### Implementation for Hospital Use
```python
# Add to streamlit_app.py for production:
import streamlit_authenticator as stauth

authenticator = stauth.Authenticate(
    credentials,
    "cookie_name",
    "key",
    cookie_expiry_days=1
)

name, authentication_status, username = authenticator.login(location='sidebar')

if not authentication_status:
    st.error("Please log in to access the system")
    st.stop()
```

## Future Enhancements

### Phase 2: Advanced Features
- [ ] Patient data upload (CSV/Excel)
- [ ] Batch predictions for multiple patients
- [ ] Prediction history and trends
- [ ] Integration with EHR systems (HL7/FHIR)
- [ ] Mobile app version

### Phase 3: Clinical Integration
- [ ] CDS hooks for EHR integration
- [ ] SNOMED CT terminology mapping
- [ ] Reference to clinical guidelines
- [ ] Integration with clinical trial databases

### Phase 4: Advanced Analytics
- [ ] Population health dashboards
- [ ] Risk stratification reports
- [ ] Trend analysis and monitoring
- [ ] Model performance monitoring
- [ ] Fairness and bias analysis across demographics

## Support & Contact

For technical issues or questions:
- 📧 Email: [Your email]
- 💬 GitHub Issues: [Repository link]
- 📞 Internal: [Extension/contact]

## References

### Clinical Guidelines
- American Heart Association (AHA) Risk Calculator
- American College of Cardiology (ACC) Guidelines
- ASCVD Risk Estimator Plus

### Model Development
- Original Dataset: CDC BRFSS (2020)
- External Validation: UCI ML Repository
- Development: Northwestern MSDS Group 4

### Publications
- LightGBM Paper: Ke et al., 2017
- Clinical ML Best Practices: Beam & Kohane, 2018

## License & Disclaimer

⚠️ **IMPORTANT DISCLAIMER:**

This tool is for **clinical decision support only** and should NOT be used as the sole basis for medical decisions.

**Limitations:**
- Trained on CDC survey data; may not apply to all populations
- Based on self-reported health information
- Cannot replace comprehensive clinical evaluation
- Results should be confirmed with clinical testing

**Recommendations:**
- Use alongside clinical judgment and physical examination
- Always confirm high-risk predictions with cardiology
- Consider patient's complete medical history
- Do not rely on this tool for emergency situations

**Liability:**
The developers make no warranty, express or implied, regarding the accuracy or effectiveness of this tool for medical decision-making.

---

**Version:** 1.0 (Production Ready)  
**Last Updated:** February 9, 2026  
**Status:** Active & Validated
