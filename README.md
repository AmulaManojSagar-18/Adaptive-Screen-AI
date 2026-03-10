# Adaptive Screen AI

> Real-time eye-strain detection that automatically adjusts **font size** and **screen brightness** while you read — powered by MediaPipe Face Mesh, OpenCV, and Flask.

---

## What it does

AdaptiveScreen AI uses your webcam to track eye openness frame-by-frame via **MediaPipe Face Mesh** (468 landmarks). It computes the **Eye Aspect Ratio (EAR)** in real time, applies **exponential smoothing** to remove jitter, and maps the result to dynamic UI adjustments:

| Signal detected | System response |
|---|---|
| Eyes squinting / strain | Font size increases, brightness reduces |
| Eyes comfortably open | Settings normalize to calibrated baseline |
| Face not detected for 6 s | Screen auto-dims to 25% (fatigue guard) |
| Blink idle for 8 s | Coaching nudge sent to UI |

All thresholds are **per-user calibrated** — stored in local JSON profiles — so the system adapts to each person's natural eye shape.

---

## Features

- Real-time **Eye Aspect Ratio (EAR)** pipeline via MediaPipe Face Mesh + OpenCV
- Adaptive **font size** (18–72 px) and **screen brightness** (10–100%) control
- Per-user **calibration profiles** with open/squint thresholds
- **Blink detection** and eye-strain coaching alerts
- **Face-away auto-dimming** after 6 seconds of no face
- Session **analytics dashboard** — comfort score, strain events, adjustments
- Live UI updates via **Flask-SocketIO** (WebSocket)
- User login with SHA-256 hashed passwords

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.9+, Flask, Flask-SocketIO |
| Computer Vision | MediaPipe Face Mesh, OpenCV |
| Numeric | NumPy |
| Brightness | screen-brightness-control |
| Async | Eventlet |

---

## Project Structure

```
adaptive-screen-ai/
├── app.py                  # Flask app, routes, SocketIO events, session analytics
├── requirements.txt        # All dependencies
├── src/
│   └── eye_tracking.py     # EyeTracker class — EAR computation, calibration, coaching
└── templates/
    ├── index.html          # Login page
    ├── calibrate.html      # Eye calibration wizard
    ├── reader.html         # Live adaptive reader
    └── dashboard.html      # Session analytics
```

> **Runtime files** (`data.json`, `analytics.json`, `calibration.json`) are created automatically on first run and are excluded from version control.

---

## Local Setup

### Prerequisites

- **Python 3.9 or higher** — [Download](https://www.python.org/downloads/)
- **Webcam** connected or built-in
- **Git** — [Download](https://git-scm.com/)

---

### Option A — VS Code (Recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/AmulaManojSagar-18/Adaptive-Screen-AI.git
   cd Adaptive-Screen-AI
   ```

2. **Open in VS Code**
   ```bash
   code .
   ```

3. **Create a virtual environment**
   - Open the Command Palette (`Ctrl+Shift+P`) → **Python: Create Environment** → **Venv**
   - VS Code will auto-detect `requirements.txt` and offer to install dependencies — click **Yes**
   - If not prompted, open the terminal (`Ctrl+\``) and run:
     ```bash
     pip install -r requirements.txt
     ```

4. **Select the interpreter**
   - `Ctrl+Shift+P` → **Python: Select Interpreter** → choose `.venv`

5. **Run the app**
   - Press `F5` and select **Flask** debug config, OR run in the terminal:
     ```bash
     python app.py
     ```

6. Open **http://127.0.0.1:5000** in your browser.

---

### Option B — PyCharm

1. **Clone the repository**
   ```bash
   git clone https://github.com/AmulaManojSagar-18/Adaptive-Screen-AI.git
   ```

2. **Open the folder** in PyCharm — it will detect `requirements.txt` automatically.

3. **Set up the interpreter**
   - Go to **File → Settings → Project → Python Interpreter**
   - Click the gear icon → **Add** → **Virtualenv Environment** → **New** → select Python 3.9+

4. **Install dependencies**
   - PyCharm will prompt to install from `requirements.txt` — click **Install**
   - Or open the built-in terminal and run:
     ```bash
     pip install -r requirements.txt
     ```

5. **Run the app**
   - Right-click `app.py` → **Run 'app'**
   - Or add a Run Configuration: **Run → Edit Configurations → + → Python** → script: `app.py`

6. Open **http://127.0.0.1:5000** in your browser.

---

### Option C — Terminal (any OS)

```bash
# 1. Clone
git clone https://github.com/AmulaManojSagar-18/Adaptive-Screen-AI.git
cd Adaptive-Screen-AI

# 2. Create virtual environment
python -m venv .venv

# 3. Activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Windows (CMD)
.venv\Scripts\activate.bat
# macOS / Linux
source .venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run
python app.py
```

Open **http://127.0.0.1:5000**

---

## First Run Walkthrough

| Step | URL | What to do |
|---|---|---|
| 1 | `/` | Login — default credentials: `demo` / `demo` |
| 2 | `/calibrate` | Follow the wizard: open eyes wide → then squint. Saves your EAR thresholds. |
| 3 | `/reader` | Start reading — font and brightness adapt automatically |
| 4 | `/dashboard` | View session history, comfort scores, strain event counts |

> **Tip:** Run calibration once per user. Profiles are saved locally and reused on next login.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Camera not found | Make sure no other app (Zoom, Teams) is using the webcam |
| `screen_brightness_control` error | App runs in software-only mode — brightness slider still works |
| `mediapipe` install fails | Ensure Python 3.9–3.12 (MediaPipe does not support 3.13 yet) |
| PowerShell script blocked | Run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Port 5000 in use | Change the port: `python app.py --port 5001` |

---

## Security Notes

- Passwords are stored as **SHA-256 hashes** — never in plain text
- All user data (`data.json`, `calibration.json`, `analytics.json`) is **local only** — nothing is sent externally
- Secret key is required for session cookies — set `SECRET_KEY` env variable in production

---

## License

MIT — see [LICENSE](LICENSE)

```bash
git remote add origin <your-repo-url>
git add .
git commit -m "Initial project import"
git push -u origin main
```

## License

MIT (see `LICENSE`).