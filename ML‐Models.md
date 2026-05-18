<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ML Models</h1>
<h2>Risk Assessment Model</h2>

Property | Details
-- | --
Algorithm | Random Forest Regressor
Training data | final_dataset.csv (30,000 records)
Target variable | Risk_Score (continuous, 0–100)
Risk threshold | 33.0 (Low below, Medium at or above)
Cached at | models_cache/risk_model.joblib
Explainability | SHAP TreeExplainer


<hr>
<h2>SHAP Explainability</h2>
<p>SHAP (SHapley Additive exPlanations) is used in the Risk Assessment module to explain model predictions.</p>
<ul>
<li><strong>TreeExplainer</strong> is used since the model is a Random Forest (tree-based)</li>
<li>SHAP values show how much each feature pushed the risk score up or down</li>
<li>A bar chart of the top contributing features is shown to the user after prediction</li>
<li>This makes the model transparent and trustworthy rather than a black box</li>
</ul>
<hr>
<h2>Model Caching</h2>
<p>All trained models are saved to <code>models_cache/</code> using joblib to avoid retraining on every app load:</p>
<pre><code>models_cache/
├── risk_model.joblib           (~217MB — Random Forest Regressor)
├── rf_model.joblib             (Random Forest Classifier)
├── dt_model.joblib             (Decision Tree)
├── knn_model.joblib            (KNN)
└── nb_model.joblib             (Naive Bayes)
</code></pre>
<p>This folder is gitignored. Models are retrained automatically on first run if not found.</p></body></html><!--EndFragment-->
</body>
</html>