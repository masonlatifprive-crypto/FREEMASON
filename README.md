# DarkGPT Android APK Build Package

This repository is GitHub-ready and matches the requested DarkGPT reference codebase while adding an Android APK build path.

## Included

- DarkGPT Streamlit app rebuilt from the reference structure
- Fixed routing using pages/1_DarkGPT.py, pages/2_Summarize_Analyze.py, and pages/3_File_Intelligence.py
- SQLite database layer in DarkGPT/database.py
- Safe zip/file intelligence reader in DarkGPT/utils/file_reader.py
- Cached summarizer and text analysis tools
- Responsive dark UI in DarkGPT/assets/style.css
- Dockerfile for Streamlit deployment
- Capacitor Android wrapper in mobile/
- GitHub Actions workflow to build app-debug.apk

## Run locally

```bash
cd DarkGPT
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Build with Docker

```bash
cd DarkGPT
docker build -t darkgpt .
docker run -p 8501:8501 darkgpt
```

## Build Android APK on GitHub

1. Host the Streamlit app on an HTTPS URL.
2. Open mobile/capacitor.config.json.
3. Replace https://your-hosted-streamlit-app.com with the hosted Streamlit URL.
4. Push this repository to GitHub.
5. Run the Build Android APK workflow.
6. Download the generated APK artifact.

## Important Android note

Streamlit is a server-rendered Python web app. The APK included here is a native Android WebView wrapper using Capacitor. This is the reliable GitHub build path for Android phones while preserving the reference Streamlit codebase.
