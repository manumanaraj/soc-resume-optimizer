# SOC Resume Optimizer v3.0
Deploy app.py and requirements.txt to a GitHub repository, then select app.py in Streamlit Community Cloud. Set these secrets in Advanced settings (replace placeholders):

```toml
APP_PASSWORD = "choose-a-long-unique-password"
GEMINI_API_KEY = "your-key"
GEMINI_MODEL = "your-available-gemini-model-id"
```

Use a currently available text generation model ID from Google AI Studio. Do not commit secrets or personal resumes. The password gate is a basic personal-use protection, not production authentication. Free API quotas and hosting availability vary. Review provider privacy terms. No persistent resume storage, OCR, or offline PWA support in this release. Keyword scoring is deterministic but limited to the built-in dictionary and optional user keywords. AI output must be reviewed. PDF export uses standard fonts and may not support every Unicode character. Local run: pip install -r requirements.txt; streamlit run app.py (configure .streamlit/secrets.toml locally).
