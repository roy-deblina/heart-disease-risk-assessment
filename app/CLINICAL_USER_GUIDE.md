# 🏥 Heart Disease Risk Assessment Portal
## Clinical User Guide for Healthcare Providers

**Status:** Production Ready  
**Version:** 1.0  
**Last Updated:** February 9, 2026

---

## 📋 Quick Start for Doctors

### Accessing the Portal
1. Open your web browser
2. Go to: **http://localhost:8501**
3. You'll see the clinical decision support dashboard

### The 4 Main Tabs

#### 🩺 **Tab 1: Patient Assessment**
- **Purpose:** Enter patient health information and get risk prediction
- **Instructions:**
  1. Enter patient demographics (age, sex)
  2. Fill in lifestyle factors (smoking, activity, sleep)
  3. Input health metrics (BMI, blood pressure, general health)
  4. Select medical history (stroke, diabetes, kidney disease, etc.)
  5. Click "Calculate Risk" button
  6. **Instant results appear below** with:
     - Risk score (percentage)
     - Risk category (Low/Moderate/High)
     - Visual gauge chart
     - Clinical recommendations
     - Key risk factors identified

#### 📊 **Tab 2: Risk Analysis**
- **Purpose:** Understand model performance and population insights
- **Shows:**
  - Feature importance (which factors matter most)
  - Population statistics from training data
  - Model performance metrics
  - ROC-AUC curve and validation results

#### ℹ️ **Tab 3: Model Information**
- **Purpose:** Learn about the AI model's capabilities and limitations
- **Contains:**
  - Model architecture (LightGBM)
  - Training data source (CDC BRFSS)
  - Performance metrics (85.3% recall, 0.8403 ROC-AUC)
  - Validation on external datasets

#### ❓ **Tab 4: FAQ & Support**
- **Purpose:** Answers to common clinical questions
- **Covers:**
  - When to use this tool
  - Interpretation of results
  - What to do for each risk category
  - Model limitations
  - Disclaimers and liability

---

## 🩸 How to Use Patient Assessment Tab

### Step-by-Step Example: 58-year-old Male Patient

#### 1. **Demographics Section**
   - **Age:** Select "55-59"
   - **Sex:** Select "Male"

#### 2. **Lifestyle Section**
   - **Smoking Status:** "Never smoked" or "Currently smokes"
   - **Physical Activity:** "Yes" (exercises regularly) or "No"
   - **Alcohol Drinking:** "Yes" or "No"
   - **Sleep Hours:** Enter 7 (typical: 7-9 hours)

#### 3. **Health Metrics Section**
   - **BMI:** Enter 28.5 (calculated from height/weight)
   - **General Health:** Select "Good", "Very Good", or "Fair"
   - **Physical Health Days:** 0-30 (days in past month feeling unwell)
   - **Mental Health Days:** 0-30 (days with mental health concerns)

#### 4. **Medical History Section**
   - **Stroke History:** "Yes" or "No"
   - **Diabetes Status:** "No" or "Yes (Type 2)"
   - **Asthma:** "Yes" or "No"
   - **Kidney Disease:** "Yes" or "No"
   - **Difficulty Walking:** "Yes" or "No"
   - **Skin Cancer:** "Yes" or "No"

#### 5. **Click "Calculate Risk"**
   - System processes all inputs instantly
   - **Results appear immediately**

---

## 🎯 Interpreting Results

### Risk Categories & Actions

#### 🟢 **LOW RISK** (<40% probability)
- **Green indicator on gauge**
- **Meaning:** Patient has minimal heart disease risk based on current factors
- **Recommended Actions:**
  - Continue healthy lifestyle habits
  - Annual preventive health checks
  - Maintain exercise routine (150+ min/week)
  - Monitor weight and blood pressure regularly
  - Follow up in 1 year

#### 🟡 **MODERATE RISK** (40-70% probability)
- **Yellow indicator on gauge**
- **Meaning:** Patient has several risk factors; closer monitoring needed
- **Recommended Actions:**
  - Schedule cardiology consultation (within 3-6 months)
  - Order baseline tests:
    * ECG (electrocardiogram)
    * Lipid panel
    * Blood pressure monitoring
  - **Lifestyle Modifications:**
    * Increase exercise to 150+ min/week
    * Target BMI: 18.5-24.9
    * Mediterranean or DASH diet
    * Sleep: 7-9 hours/night
    * Limit alcohol
  - Consider preventive medications if indicated
  - Regular reassessment every 6-12 months

#### 🔴 **HIGH RISK** (>70% probability)
- **Red indicator on gauge**
- **Meaning:** Patient has significant heart disease risk; urgent action needed
- **Recommended Actions:**
  - **REFER TO CARDIOLOGY IMMEDIATELY**
  - Order advanced cardiac testing:
    * ECG (urgent)
    * Stress test (treadmill or pharmacological)
    * Echocardiogram
    * Coronary angiography if indicated
  - Consider cardiac medications:
    * Aspirin (if not contraindicated)
    * Statins (lipid management)
    * ACE inhibitors or beta-blockers
  - **Urgent Lifestyle Changes:**
    * Smoking cessation (CRITICAL)
    * Stress reduction
    * Dietary modifications
  - **Close follow-up:** Within 2 weeks

---

## 🔑 Understanding Key Risk Factors

### Top Predictive Factors (In Order of Importance)

1. **Smoking (18%)** - HIGHEST IMPACT
   - Any smoking history significantly increases risk
   - Action: Smoking cessation is critical

2. **Physical Activity (15%)**
   - Sedentary lifestyle = higher risk
   - Action: Recommend 150+ minutes/week moderate activity

3. **General Health Status (14%)**
   - Self-reported poor/fair health = red flag
   - Action: Investigate underlying conditions

4. **Stroke History (12%)**
   - Previous stroke = strong indicator
   - Action: Aggressive risk factor management

5. **Difficulty Walking (11%)**
   - Mobility issues = functional decline
   - Action: Physical therapy/rehabilitation

6. **Age Category (10%)**
   - Risk increases with age
   - Action: More frequent monitoring in older patients

### Other Important Factors
- Diabetes (9%) - significantly increases risk
- BMI (8%) - obesity is major risk factor
- Sleep Time (2%) - very short/long sleep = concern
- Asthma (1%) - moderate association

---

## ⚠️ Important Limitations & Disclaimers

### This Tool Is:
✅ **Decision SUPPORT** - Helps guide clinical judgment  
✅ **Risk SCREENING** - Identifies patients needing evaluation  
✅ **Quick REFERENCE** - Rapid assessment tool for busy clinics  

### This Tool Is NOT:
❌ **Diagnostic** - Cannot diagnose heart disease  
❌ **Treatment Plan** - Does not replace comprehensive evaluation  
❌ **Standalone** - Results must be confirmed with clinical tests  

### Model Limitations:
- **Data Source:** CDC survey (self-reported health, not objective measurements)
- **Population:** Primarily US-based; may vary for other populations
- **Missing Factors:** Does not include:
  - Family history of heart disease
  - Current medications
  - Cholesterol/lipid levels (objective)
  - Blood pressure readings (objective)
  - Troponin or BNP levels
  - Imaging findings (CT, MRI, etc.)
  - Genetic factors (APOE4, familial hypercholesterolemia, etc.)

### Model Performance:
- **Recall:** 85.3% (catches 85% of disease cases)
- **Specificity:** ~79% (correctly identifies healthy patients ~79% of the time)
- **False Positive Rate:** ~21% (some healthy people flagged as at-risk)
- **False Negative Rate:** ~15% (some at-risk people flagged as low-risk)

### When NOT to Use This Tool:
- 🚑 **Emergency situations** - Patient with chest pain/SOB → Call 911
- 🏥 **Acute cardiac events** - Use standard emergency protocols
- 📋 **Incomplete data** - If critical patient info unavailable
- 👨‍⚕️ **Unclear cases** - When uncertain, refer to specialist

---

## 🩹 Clinical Workflow Integration

### Suggested Workflow in Practice:

```
Patient Presents → Enter Data in Portal ↓
                    ↓
              Get Risk Score ↓
                    ↓
      ┌─────────────┼─────────────┐
      ↓             ↓             ↓
   LOW RISK    MODERATE RISK  HIGH RISK
   (~40%)      (40-70%)       (>70%)
      ↓             ↓             ↓
   Continue    Schedule        REFER to
   Healthy     Cardiology      Cardiology
   Lifestyle   3-6 months      URGENTLY
   Annual      Order tests:    Advanced tests:
   Check-up    ECG, lipids     ECG, Stress,
   Monitor     Lifestyle       Echo, Angio
               mods            Medications
```

---

## 📞 Support & Contact

### Issues or Questions?
- Check the **FAQ & Support** tab in the portal
- Review **Model Information** tab for technical details
- Contact your IT department if system issues occur

### Data Privacy:
- All patient data stays on **local network** (not sent to cloud)
- No external storage or sharing
- Ensure HIPAA compliance in your facility
- Patient data should be handled per hospital policy

---

## 🎓 Training & Best Practices

### Before Using with Patients:
1. ✅ Review this guide completely
2. ✅ Test with sample patient cases
3. ✅ Understand risk categories and actions
4. ✅ Know the model limitations
5. ✅ Familiarize with all 4 tabs

### Tips for Best Results:
- **Accurate Data Entry:** Small errors in inputs = inaccurate predictions
- **Complete Information:** Missing data affects accuracy
- **Clinical Context:** Always consider patient history beyond this tool
- **Confirm Results:** Never diagnose based solely on this tool
- **Share Results:** Discuss findings with patient in understandable language

### Common Questions from Patients:
- *"Does this mean I have heart disease?"* → "No, this is a screening tool. We need more tests to confirm."
- *"Why does it say high risk when I feel fine?"* → "Risk factors don't cause symptoms until disease is advanced."
- *"Can I ignore this if my score is low?"* → "Low risk doesn't mean zero risk. Healthy lifestyle still important."

---

## 📊 Example Cases

### Case 1: Low Risk Patient
- 42-year-old female
- Never smoked, exercises regularly
- BMI 22, excellent health, no medical history
- **Result:** 15% risk (Low)
- **Action:** Continue healthy lifestyle, annual check

### Case 2: Moderate Risk Patient
- 58-year-old male
- Former smoker (quit 5 years ago)
- BMI 28, good health, no diabetes
- **Result:** 52% risk (Moderate)
- **Action:** Cardiology follow-up, baseline ECG, lifestyle modifications

### Case 3: High Risk Patient
- 65-year-old male
- Current smoker
- BMI 31, fair health, diabetes, previous stroke
- **Result:** 78% risk (High)
- **Action:** Urgent cardiology referral, advanced testing, medications

---

## ✅ Checklist Before Deployment

- [ ] Tested with multiple patient cases
- [ ] Staff trained on all 4 tabs
- [ ] Understood risk categories and actions
- [ ] Reviewed model limitations
- [ ] Discussed with IT/Security for HIPAA compliance
- [ ] Have backup plans if system unavailable
- [ ] Know how to document results in EHR
- [ ] Established referral protocols for high-risk patients

---

## 🔗 System Information

**Application:** Heart Disease Risk Assessment Portal  
**Technology:** Streamlit (web application)  
**Model:** LightGBM (gradient boosting)  
**Language:** Python 3.9+  
**Server:** Local network  
**Availability:** 24/7 (if server running)

**Access:** http://localhost:8501  
**Support Contact:** [Your IT Department]  
**Last Updated:** February 9, 2026

---

**This tool supports clinical decision-making. Final clinical decisions must involve qualified healthcare providers and appropriate diagnostic testing.**

🏥 **Use responsibly. Patient safety is paramount.** 🏥
