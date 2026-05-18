<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Architecture</h1>
<h2>Folder Structure</h2>
<pre><code>predictive-health-analytics/
│
├── app.py                        # Entry point — page config, session state, router
├── style.css                     # Custom dark theme + responsive media queries
├── requirements.txt              # Python dependencies
│
├── auth_pages/                   # All UI pages
│   ├── login.py                  # Login with email + OTP
│   ├── signup.py                 # Registration with validation
│   ├── otp_verify.py             # OTP verification (login, email change, password change)
│   ├── dashboard.py              # Sidebar navigation + page router
│   ├── home.py                   # Home page — KPI cards, risk panel, feature grid
│   ├── risk_assessment.py        # Risk scoring with SHAP explainability
│   ├── disease_prediction.py     # Multi-algorithm disease predictor
│   ├── disease_outbreak.py       # Outbreak forecasting with geo charts
│   ├── labreport.py              # Lab report upload + AI interpretation UI
│   ├── chatbot.py                # AI health chatbot (Groq/Llama)
│   ├── dataset.py                # Dataset exploration and visualizations
│   ├── resource.py               # Healthcare resource planning
│   ├── consult.py                # Doctor consultation requests
│   ├── profile.py                # User profile management
│   ├── settings.py               # Account settings (email, password, OTP)
│   └── about.py                  # About page
│
├── services/
│   └── interpreter.py            # Lab report AI service (Gemini + Groq fallback)
│
├── storage/
│   └── repository.py             # Lab report CSV read/write
│
├── models/
│   └── schema.py                 # Gemini JSON response schema for lab reports
│
├── utils/
│   ├── config.py                 # Loads API keys from Streamlit secrets
│   ├── validators.py             # Email, phone, password validation
│   └── visualization.py         # Reusable Plotly chart components
│
└── data files (gitignored)
    ├── final_dataset.csv         # 30,000 record health dataset
    ├── Training.csv              # Disease prediction training data
    ├── Testing.csv               # Disease prediction testing data
    ├── outbreak.csv              # Outbreak forecasting dataset
    ├── user_registration_data.csv
    ├── models_cache/             # Cached trained .joblib model files
    ├── risk_history/             # Per-user risk score history CSVs
    └── data/                     # User lab report CSVs
</code></pre>
<hr>
<h2>Data Flow</h2>
<pre><code>User Input
    │
    ▼
app.py (router)
    │
    ├── login / signup / otp_verify
    │
    └── dashboard.py (sidebar nav)
            │
            ├── home.py           → reads final_dataset.csv + risk_history/
            ├── risk_assessment.py → trains/loads risk_model.joblib → SHAP
            ├── disease_prediction.py → trains/loads classifier models
            ├── disease_outbreak.py   → trains outbreak model on outbreak.csv
            ├── labreport.py      → services/interpreter.py → Gemini/Groq API
            ├── chatbot.py        → Groq API (Llama 3.3 70B)
            └── settings.py       → otp_verify.py → user_registration_data.csv
</code></pre>
<hr>
<h2>Session State</h2>
<p>The app uses Streamlit session state to manage the user session across page navigations:</p>

Key | Description
-- | --
page | Current page: login, signup, welcome
uid | User's email (used as unique ID)
username | Full name
user_email | Email address
authenticated | Boolean login status
otp | Temporary OTP code for verification


<p>Session is also persisted in URL query params (<code>?uid=...</code>) to survive hard refreshes.</p></body></html><!--EndFragment-->
</body>
</html>