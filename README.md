## Audio Translation

This project is a simple Flask app that transcribes audio (mp3) to text and then translates it into your target language. It uses OpenAI Whisper (Audio.translate) and Chat Completion on the backend.

---

### Features
- Upload an audio file and generate a transcription
- Translate the transcription into a chosen language
- A demo script (`demo.py`) to transcribe from `static/Recording.mp3` directly

---

### Project Structure
```
Audio Translation/
  ├─ app.py                # Flask web server
  ├─ demo.py               # CLI demo script
  ├─ requirements.txt      # Dependencies
  ├─ audio/
  │   └─ Recording.mp3     # Example audio
  ├─ static/
  │   └─ Recording.mp3     # Audio used by server
  └─ templates/
      └─ index.html        # Upload form UI
```

---

### Prerequisites
- Python 3.9+
- OpenAI account and API Key
- Windows PowerShell or your preferred terminal

---

### Setup (Windows PowerShell example)
1) Go to the project directory:
```powershell
cd "D:\\Research\\Gen AI Project\\Audio Translation"
```

2) Create and activate a virtual environment (optional but recommended):
```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

3) Install dependencies:
```powershell
pip install -r requirements.txt
```

4) Create a `.env` file and set your OpenAI API Key:
```text
OPENAI_API_KEY=your_openai_api_key_here
```

---

### Run (Web App)
```powershell
python app.py
```
By default the server runs on `http://0.0.0.0:8080`. Open it in a browser, upload an audio file, and enter a target language.

---

### Demo Script (CLI)
Transcribes directly from `static/Recording.mp3` and prints the result:
```powershell
python demo.py
```

---

### How to Use
- In the browser, upload an mp3 file
- Enter your desired language in the `Language` input (e.g., Bengali, French, Hindi)
- Submit to receive a JSON response with the translation

Note: The current code saves the uploaded file but still transcribes from `static/Recording.mp3`. See the "Improvements" section below for how to make it use the uploaded file.

---

### Troubleshooting
- Missing/invalid API Key: Ensure `OPENAI_API_KEY` is set correctly in `.env`
- Port in use: Change the port in `app.run(..., port=8080)` (e.g., to 5000)
- Dependency issues: Re-run `pip install -r requirements.txt` and ensure your virtual environment is active
- File format: The demo uses mp3; if other formats fail, convert to mp3 and try again

---

### Improvements (Recommendations)
1) Use the uploaded file: In `app.py`, replace the hardcoded `static/Recording.mp3` with the actual uploaded file path
2) UI improvements: Enhance `templates/index.html` with better layout, progress indicator, and displaying results
3) Response format: Return only the necessary `translated_text` instead of the full OpenAI response object
4) Error handling: Validate file type, handle empty inputs, and provide user-friendly messages on API failure
5) Security: Limit upload size/type, use a temp directory, sanitize filenames
6) Configuration: Add `FLASK_ENV`, `PORT`, etc. to `.env` for consistent runs
7) Logging/Monitoring: Request/error logs, request IDs, and basic metrics
8) Docker support: Add `Dockerfile` and `docker-compose.yml` for easier deployment
9) Testing: Unit tests (mock audio processing) and integration tests
10) OpenAI SDK updates: Migrate if using newer SDKs/models

---

### License
Add a license of your choice (e.g., MIT).


