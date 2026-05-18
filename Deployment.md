<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>
<h2>Local Setup</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.10 or 3.11</li>
<li>Git</li>
</ul>
<h3>Steps</h3>
<pre><code class="language-bash"># 1. Clone the repository
git clone https://github.com/PreetChauhan023/Predictive-Health-Analytics.git
cd Predictive-Health-Analytics

# 2. Create a virtual environment
python -m venv venv

# Activate on Windows:
venv\Scripts\activate

# Activate on Mac/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add API keys
# Create the file .streamlit/secrets.toml and add:
GEMINI_API_KEY = "your-gemini-api-key"
GROQ_API_KEY = "your-groq-api-key"

# 5. Add required data files to the project root:
# final_dataset.csv, Training.csv, Testing.csv, outbreak.csv

# 6. Create required folders
mkdir data
mkdir models_cache

# 7. Run the app
streamlit run app.py
</code></pre>
<p>The app will open at <strong>http://localhost:8501</strong></p>
<hr>
<h2>Streamlit Community Cloud (Live Deployment)</h2>
<p>The app is deployed at:
<strong>https://preetchauhan023-predictive-health-analytics.streamlit.app</strong></p>
<h3>How it was deployed:</h3>
<ol>
<li>Code pushed to GitHub repository</li>
<li>Connected to <a href="https://share.streamlit.io/">share.streamlit.io</a> via GitHub</li>
<li>Main file set to <code>app.py</code></li>
<li>API keys added under <strong>Manage App → Settings → Secrets</strong></li>
<li>Streamlit Cloud automatically installs from <code>requirements.txt</code> and deploys</li>
</ol>
<h3>Auto-redeployment</h3>
<p>Every time code is pushed to the <code>main</code> branch on GitHub, Streamlit Cloud automatically redeploys the app within 1–2 minutes.</p>
<hr>
<h2>Requirements</h2>
<p>Full list of dependencies in <code>requirements.txt</code>:</p>
<pre><code>streamlit
pandas
numpy
scikit-learn
joblib
plotly
shap
groq
google-generativeai
streamlit-option-menu
PyMuPDF
</code></pre>
<hr>
<h2>Environment Variables / Secrets</h2>

Key | Used in | Purpose
-- | -- | --
GEMINI_API_KEY | services/interpreter.py | Lab report vision analysis
GROQ_API_KEY | auth_pages/chatbot.py, services/interpreter.py | Chatbot + lab report fallback


<p>Never store these keys in code. Always use Streamlit secrets or environment variables.</p></body></html><!--EndFragment-->
</body>
</html># Deployment

## Local Setup

### Prerequisites
- Python 3.10 or 3.11
- Git

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/PreetChauhan023/Predictive-Health-Analytics.git
cd Predictive-Health-Analytics

# 2. Create a virtual environment
python -m venv venv

# Activate on Windows:
venv\Scripts\activate

# Activate on Mac/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add API keys
# Create the file .streamlit/secrets.toml and add:
GEMINI_API_KEY = "your-gemini-api-key"
GROQ_API_KEY = "your-groq-api-key"

# 5. Add required data files to the project root:
# final_dataset.csv, Training.csv, Testing.csv, outbreak.csv

# 6. Create required folders
mkdir data
mkdir models_cache

# 7. Run the app
streamlit run app.py
```

The app will open at **http://localhost:8501**

---

## Streamlit Community Cloud (Live Deployment)

The app is deployed at:
**https://preetchauhan023-predictive-health-analytics.streamlit.app**

### How it was deployed:

1. Code pushed to GitHub repository
2. Connected to [[share.streamlit.io](https://share.streamlit.io/)](https://share.streamlit.io) via GitHub
3. Main file set to `app.py`
4. API keys added under **Manage App → Settings → Secrets**
5. Streamlit Cloud automatically installs from `requirements.txt` and deploys

### Auto-redeployment

Every time code is pushed to the `main` branch on GitHub, Streamlit Cloud automatically redeploys the app within 1–2 minutes.

---

## Requirements

Full list of dependencies in `requirements.txt`:

```
streamlit
pandas
numpy
scikit-learn
joblib
plotly
shap
groq
google-generativeai
streamlit-option-menu
PyMuPDF
```

---

## Environment Variables / Secrets

| Key | Used in | Purpose |
|---|---|---|
| GEMINI_API_KEY | services/interpreter.py | Lab report vision analysis |
| GROQ_API_KEY | auth_pages/chatbot.py, services/interpreter.py | Chatbot + lab report fallback |

Never store these keys in code. Always use Streamlit secrets or environment variables.