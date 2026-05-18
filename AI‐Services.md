# AI Services

## Lab Report Interpreter (services/interpreter.py)

The lab report interpreter uses two AI APIs in a primary + fallback architecture.

### Primary: Google Gemini 1.5 Pro

- **Type:** Vision + Language model
- **Used for:** Reading PDF and image lab reports visually
- **How:** PDF pages are converted to JPEG images using PyMuPDF, then sent to Gemini as base64-encoded image data
- **Why Gemini first:** It supports vision input natively, making it ideal for reading lab report layouts, tables, and handwritten values

### Fallback: Groq (Llama 3.3 70B)

- **Type:** Text language model
- **Used when:** Gemini fails or is unavailable
- **How:** Text is extracted from the PDF using PyMuPDF and sent as plain text to Groq
- **Why Groq as fallback:** Extremely fast inference, free tier available, strong at structured JSON output

### Personalized Prompting

The prompt sent to the AI is dynamically personalized with the user's profile:

```
PATIENT CONTEXT:
- Age: [user age]
- Gender: [user gender]
- BMI: [user BMI]
- Blood Group: [user blood group]
- Location: [user location]
```

This enables the AI to interpret results in the context of the specific patient rather than giving generic normal/abnormal flags.

### Response Structure

The AI returns a structured JSON response with:

```json
{
  "counts": { "normal": 0, "high": 0, "low": 0, "borderline": 0 },
  "categories": {
    "CBC": [...],
    "Lipid Profile": [...],
    "Liver Function": [...],
    "Kidney Function": [...],
    "Thyroid": [...],
    "Blood Sugar": [...],
    "Other": [...]
  },
  "overall_interpretation": "...",
  "advice": "...",
  "critical_flags": [...],
  "possible_conditions": [...],
  "dietary_recommendations": [...],
  "lifestyle_changes": [...]
}
```

Each test entry includes name, value, unit, status (Normal/High/Low/Borderline), and meaning.

---

## AI Health Chatbot (auth_pages/chatbot.py)

- **API:** Groq
- **Model:** Llama 3.3 70B Versatile
- **Conversation history** is maintained in session state and sent with every message for context
- Chat history is saved to `chat_history.csv` with user email and timestamp
- The chatbot is scoped for health-related questions using a system prompt

---

## API Key Management

Both API keys are stored securely in Streamlit Cloud secrets and loaded via `utils/config.py`:

```python
import streamlit as st

GEMINI_API_KEY = st.secrets["GEMINI_API_KEY"]
GROQ_API_KEY = st.secrets["GROQ_API_KEY"]
```

Keys are never stored in code or committed to GitHub.