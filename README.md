# 🌿 ForestSentinel

### AI wildlife monitoring that turns camera-trap photos into decisions, not just detections.

![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![YOLO](https://img.shields.io/badge/YOLO-Ultralytics-111F68)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Alerts-26A5E4?logo=telegram&logoColor=white)

---

## 📌 What is ForestSentinel?

Forest-edge villages live alongside tigers, leopards, elephants and bears. A camera that only says *"tiger detected"* isn't enough: a tiger deep in the forest is routine, but the same tiger seen three times near a village in six hours could be an emergency.

**ForestSentinel** detects animals in camera-trap images using a YOLO model, then runs every sighting through a rule-based **decision engine** that considers the species, camera zone, time of day and recent sighting history.

High-risk events trigger a **Telegram alert with the photo** to nearby residents, and everything is displayed on a live dashboard for forest officials.

## ✨ Features

- **Animal Detection:** YOLO (Ultralytics) model loaded once at startup. Annotated evidence photos are saved for every sighting.
- **Decision Engine:** Five transparent, tunable rules produce a risk level, plain-language reasons and a recommended action for each detection.
- **Telegram Alerts:** Residents receive warnings with evidence photos. Anyone messaging the bot is subscribed automatically, and a cooldown prevents spam.
- **Custom Alert Text:** Write your own alert message in Settings, with clickable `{placeholders}` and a live preview.
- **Live Dashboard:** Latest detections, recent and historical alerts, and a map of all cameras using Leaflet and OpenStreetMap.
- **Identify Tool:** Upload any photo and see what the model finds. Nothing is saved and no alerts are triggered.
- **AI Assistant:** Ask questions about your data in plain English (powered by Groq, optional).
- **Camera Management:** Add, edit and remove cameras and assign each to a zone.
- **Built-in Simulator:** Start or stop a demo feed from Settings to try the whole system without real cameras.
- **Secure by Default:** JWT login, hashed passwords and protected API.

## ⚙️ How It Works

Camera-trap images are processed through the YOLO detection model. The detected species and camera information are passed to the decision engine, which evaluates the risk and triggers alerts when required.

### Decision Engine

| # | Rule | Who is Told | Triggers When |
|---|---|---|---|
| 1 | **Human-wildlife conflict** | Residents | A dangerous or conflict-prone species is seen 3+ times in 6 hours at a camera near people. |
| 2 | **Suspicious human activity** | Officials | A person is detected in a restricted forest zone (HIGH at night, 8 PM to 5 AM). |
| 3 | **Possible injury / distress** | Officials | Placeholder. Hook for an injury model (`assess_injury()`), planned for tiger, leopard and wild boar. |
| 4 | **Unusual activity** | Officials | 4+ sightings in 30 minutes and 5x the species' own 14-day normal. |
| 5 | **Zone-based risk** | Residents | The same animal is routine deep in the forest but a concern at the village edge. |

The highest-rated finding wins. Residents are alerted by Telegram only for **HIGH** resident-facing decisions, at most once per species and camera every 30 minutes.

**Species tiers:**
- High: Tiger, leopard, elephant, bear.
- Moderate: Hyena, wolf, bison, wild boar.
- Low: All other species.

**Camera zones:**
- `deep_buffer`
- `near_farmland`
- `village_edge`

All thresholds are plain constants at the top of the decision-engine section in `app.py`, so you can tune them for your own region.

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Santulan0305/ForestSentinel.git
cd ForestSentinel
```

### 2. Backend Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in whichever optional keys you want to enable.

Put your trained YOLO weights in the project root as **`best.pt`**, then start the server:

```bash
uvicorn app:app --reload
```

The API is available at:

- API: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs

> On a machine without an NVIDIA GPU, you can save several GB by installing CPU-only PyTorch first:
>
> ```bash
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
> ```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173).

The frontend communicates with the API at `http://127.0.0.1:8000`. If you host the backend elsewhere, change `API_URL` at the top of `frontend/src/App.jsx`.

### 4. Login

On the first run, the backend creates an admin account:

| Username | Password |
|---|---|
| `admin` | `admin123` |

⚠️ **Important:** Change this password and the `SECRET_KEY` in `app.py` before exposing the application to anyone.

### 5. Try It Without Cameras

Create folders in `images/<camera name>/` containing a few `.jpg` or `.png` photos, where the folder name matches a camera name.

Then open **Settings** and start the **auto-simulator**.

It feeds random photos through the full pipeline every 15 to 20 seconds (adjustable).

## 🔧 Configuration

Create a `.env` file in the project root (see `.env.example`).

| Variable | Required | Purpose |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | For alerts | Token from [@BotFather](https://t.me/BotFather). |
| `TELEGRAM_CHAT_ID` | No | A group or channel to alert in addition to individual subscribers. |
| `TELEGRAM_PROXY` | No | Example: `http://127.0.0.1:7890` if Telegram is blocked on your network. |
| `GROQ_API_KEY` | For AI assistant | Free key from [Groq Console](https://console.groq.com/). Extra keys: `GROQ_API_KEY_2` to `_6`, or a comma-separated `GROQ_API_KEYS`. |

### Setting Up Telegram Alerts

1. Message [@BotFather](https://t.me/BotFather).
2. Send `/newbot` and copy the generated token into `.env`.
3. Restart the backend. The console confirms Telegram is configured.
4. Anyone who sends a message to your bot is subscribed to alerts automatically.
5. Open **Settings → Telegram Alert Message** to customise the alert text.

Available placeholders:

```text
{species}
{location}
{zone}
{date}
{time}
{note}
{title}
{action}
```

Lines whose fields come out empty (for example, `{note}` when there is nothing to add) are skipped automatically.

## 📁 Project Structure

```text
ForestSentinel/
│
├── app.py               # FastAPI backend: API, auth, YOLO, decision engine, Telegram, simulator
├── requirements.txt     # Python dependencies (pinned)
├── .env.example         # Template for your secrets
├── best.pt              # YOLO weights (you provide)
├── images/              # Sample photos for the simulator, one folder per camera
├── evidence/            # Annotated detection photos (created automatically)
├── wildlife.db          # SQLite database (created automatically)
│
└── frontend/
    └── src/
        └── App.jsx      # React dashboard
```

## 🔌 API at a Glance

Full interactive API documentation is available at `/docs` when the server is running.

| Area | Endpoints |
|---|---|
| Auth | `POST /login` |
| Cameras | `GET/POST /cameras`, `PUT/DELETE /cameras/{id}` |
| Detection | `POST /detect`, `POST /identify` |
| Data | `GET /detections`, `/alerts`, `/decisions` |
| Telegram | `GET/PUT /settings/telegram`, `POST /settings/telegram/preview`, `GET /telegram/subscribers` |
| Assistant | `POST /assistant/ask` |
| Simulator | `POST /simulate/start`, `/stop`, `/config`, `GET /simulate/status` |

## 🛣️ Roadmap

- [ ] Train and plug in the injury / distress model (Rule 3).
- [ ] Per-user and per-zone Telegram subscriptions.
- [ ] Docker setup for one-command deployment.
- [ ] Export alert history as CSV / PDF reports.

## 🤝 Contributing

Issues and pull requests are welcome.

If you tune the decision-engine thresholds for another region or add a new rule, please describe your reasoning in the pull request.

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

**Built to help people and wildlife share the same forest edge. 🐯**
