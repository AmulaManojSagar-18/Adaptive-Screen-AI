# AdaptiveScreen AI

AdaptiveScreen AI is a Flask + OpenCV + MediaPipe web app that adapts reading comfort using real-time eye openness signals.

## Status

This folder is now prepared as a clean local project copy you can version and publish from your own account.

## Features

- Real-time eye tracking with MediaPipe Face Mesh
- Adaptive font-size response to eye strain
- Optional brightness control (if supported)
- User login, per-user calibration, analytics dashboard
- Live UI updates with Flask-SocketIO

## Tech Stack

- Python 3.9+
- Flask, Flask-SocketIO
- OpenCV
- MediaPipe
- NumPy

## Project Structure

```text
adaptive-screen-ai-main/
|- app.py
|- requirements.txt
|- templates/
|  |- index.html
|  |- reader.html
|  |- calibrate.html
|  \- dashboard.html
\- src/
   \- eye_tracking.py
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open: http://127.0.0.1:5000

## Data Files

The app creates runtime data files automatically when needed:

- `data.json`
- `analytics.json`

## Make This Your Repo

If you want to publish this under your account:

```bash
git remote add origin <your-repo-url>
git add .
git commit -m "Initial project import"
git push -u origin main
```

## License

MIT (see `LICENSE`).