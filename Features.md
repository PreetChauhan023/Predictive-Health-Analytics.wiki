# Features

## 1. Risk Assessment

The core module of the platform. Generates a personalized health risk score from 0 to 100.

**How it works:**
- User fills a multi-section questionnaire covering Vitals, Lifestyle, Medical History, and Environmental factors
- A Random Forest Regressor trained on 30,000 records predicts a continuous risk score
- Score is classified as Low (below 33) or Medium (33 and above)
- SHAP (SHapley Additive exPlanations) identifies which factors contributed most to the score
- Category sub-scores are shown for Vitals, Lifestyle, Medical History, and Environmental
- Specialist recommendations are generated based on high-risk factors (e.g. high BMI → Dietitian/Endocrinologist)
- Risk history is saved per user and tracked over time

**Input features used:**
- Vitals: BMI, Systolic BP, Diastolic BP, Heart Rate, SpO2, Blood Glucose, Cholesterol
- Lifestyle: Smoking Status, Alcohol Consumption, Physical Activity, Sleep Hours, Stress Level, Diet Type
- Medical History: Diabetes, Hypertension, Heart Disease, Family History, Previous Hospitalizations
- Environmental: Air Quality Index, Water Quality Score, Region Type, Vaccination Status

---

## 2. Disease Predictor

Predicts the most likely disease based on selected symptoms.

**How it works:**
- User selects symptoms from categorized lists (General, Respiratory, Cardiovascular, Neurological, Musculoskeletal, Skin, Digestive, Liver, Metabolic, Eyes/ENT)
- User selects the ML algorithm to use
- Model is trained on Training.csv and tested on Testing.csv
- Prediction is returned with a risk level (Low, Medium, High)

**Algorithms available:**
- Random Forest
- Decision Tree
- K-Nearest Neighbors (KNN)
- Naive Bayes

---

## 3. Lab Report Interpreter

AI-powered interpretation of blood test reports uploaded as PDF or image.

**How it works:**
- User uploads a PDF or image of their lab report
- PyMuPDF converts PDF pages to images (up to 5 pages)
- Gemini 1.5 Pro (vision model) analyzes the images with a personalized prompt including the user's age, gender, BMI, and blood group
- If Gemini fails, it automatically falls back to Groq (Llama 3.3 70B) using extracted text
- Results include: per-biomarker status (Normal/High/Low/Borderline), overall interpretation, critical flags, possible conditions, dietary recommendations, and lifestyle changes
- Results are visualized with donut charts and category-wise breakdowns
- Report is saved to the user's lab history

---

## 4. Disease Outbreak Predictor

Forecasts regional disease outbreak risk using population-level data.

**How it works:**
- Uses outbreak.csv containing historical outbreak data across Indian states
- Gradient Boosting models forecast outbreak probability and severity
- Results are visualized on interactive geo-charts and time-series plots
- Users can filter by state, disease, and time period

---

## 5. AI Health Chatbot

A conversational medical assistant powered by Groq's Llama 3.3 70B model.

**How it works:**
- User types health-related questions in natural language
- Messages are sent to Groq API with conversation history for context
- Responses are streamed back in real time
- Chat history is saved per user with timestamps

---

## 6. Dataset Analysis

Interactive exploration of the 30,000-record health dataset.

- Filter by state, disease, age group, gender
- View distribution charts, correlation heatmaps, and trend analysis
- Compare risk scores across demographic groups

---

## 7. Resource Planning

Healthcare resource allocation analytics for public health planning.

- Analyze hospital and healthcare resource distribution
- View demand forecasts by region and disease category

---

## 8. Consult a Doctor

Allows users to submit a consultation request with their health concerns.

---

## 9. Profile & Settings

- Update personal health details (age, gender, BMI, blood group)
- Change email with OTP verification
- Change password with OTP verification
- All changes are written to the CSV user database