# AegisAI v2: Privacy-First Crowd Physics & Early-Warning System 🛡️

<div align="center">

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue?style=for-the-badge)](./LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/pratheep537/AegisAI/ci.yml?style=for-the-badge&label=CI)](https://github.com/pratheep537/AegisAI/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![ONNX](https://img.shields.io/badge/YOLO26n_ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama_Phi--3-black?style=for-the-badge&logo=ollama&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**An open-source, self-hosted crowd physics and early-warning control room designed for stadiums, railway stations, and public festivals.**  
It combines zero-PyTorch ONNX edge vision, real-world floor homography, pedestrian crowd physics, and a local Ollama Ops Copilot to prevent crowd crushes before they happen.

[![LinkedIn](https://img.shields.io/badge/Pratheep_S-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratheep-s537)
[![GitHub](https://img.shields.io/badge/pratheep537-181717?style=flat&logo=github&logoColor=white)](https://github.com/pratheep537)

</div>

---

## 🧠 System Architecture

```text
Any Camera (RTSP CCTV / USB Webcam / Local MP4)
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                       AegisAI v2 Core                           │
│                                                                 │
│  ┌───────────────────────────┐   ┌───────────────────────────┐  │
│  │  Edge Vision Engine       │   │  Ops Copilot              │  │
│  │  YOLO26n (ONNX Runtime)   │   │  Local Ollama (Phi-3)     │  │
│  │  IoU Tracker + Face Blur  │   │  Offline Physics Fallback │  │
│  └─────────────┬─────────────┘   └─────────────▲─────────────┘  │
│                │ Tracked Footpoints (u, v)     │ Live Telemetry │
│                ▼                               │                │
│  ┌─────────────────────────────────────────────┴─────────────┐  │
│  │  Crowd Physics Engine                                     │  │
│  │  4-Point Homography (m) • Fruin Density (p/m²)            │  │
│  │  Tripwire Flux (/min) • Helbing Pressure • Exact TTCD     │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
Single-Screen React Control Room  ──  FastAPI REST API  ──  Live MJPEG Feed
```

---

## 🚀 Features

- **Zero-PyTorch Edge Vision** – Lightweight **YOLO26n ONNX** (`~9.5 MB`) + Simple IoU Tracker running in ~200 MB RAM
- **Real-World Crowd Physics Engine**:
  - **4-Point Floor Homography** – Projects camera pixels onto real-world floor coordinates in meters
  - **Fruin Level-of-Service Density** – Computes true local density ($\rho = N / A$ in $\text{p/m}^2$) inside monitored chokepoints
  - **Virtual Tripwire Flux** – Tracks directional inflow ($Q_{\text{in}}$) and outflow ($Q_{\text{out}}$) per minute
  - **Helbing Crowd Pressure** – Detects turbulent compression waves via $P = \rho \cdot \text{Var}(\vec{v})$
  - **Time-to-Critical-Density (TTCD)** – Calculates exact minutes remaining before critical compression
- **Actionable Safety Playbooks** – Automated `SAFE` / `ELEVATED` / `HIGH` / `CRITICAL` risk classification with upstream gate-throttling and relief-exit directives
- **Single-Screen Control Room UI** – Locked `100vh` React 19 dashboard featuring a 1-to-1 **Bird's-Eye Metric Floor Map**, live **Camera & Edge Vision** feed, **Dismissible Critical Alert Banner**, and **4-Point Floor Calibration Modal**
- **Privacy-First by Design** – 100% on-premise processing, zero facial recognition, and a live **Privacy Blur ON/OFF** toggle in the header
- **Local Ops Copilot** – Query live density, TTCD, and gate playbooks in natural language via local **Ollama (Phi-3)** with deterministic offline fallback
- **Browser Demo Playback** – Built-in SAFE → ELEVATED → HIGH → CRITICAL simulation mode for instant testing without a camera

---

## 🏟️ Multi-Venue Presets

AegisAI v2 ships with ready-to-use venue presets in `backend/config/presets/`:

| Preset File | Venue | Monitored Chokepoint |
|---|---|---|
| `stadium.json` | Stadium | North Concourse & Exit Tunnel |
| `railway_station.json` | Railway Station | Central Platform Entry & Boarding Zone |
| `festival_gate.json` | Festival | Main Entry Queue & Gate |

```bash
# Switch active venue preset
cp backend/config/presets/stadium.json backend/config/venue_config.json
```

Update `camera.source` to your RTSP CCTV URL, USB webcam (`"0"`), or MP4 file, then click **Calibrate Floor** in the Control Room UI to align the 4 floor corners.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| **Backend** | Python 3.12, FastAPI, Uvicorn, Pydantic |
| **Edge Vision** | YOLO26n (ONNX Runtime), OpenCV (Headless), NumPy |
| **Crowd Physics** | Perspective Homography, Fruin Density, Helbing Turbulence, TTCD |
| **Frontend** | React 19, Vite, Tailwind CSS, Lucide React, Axios |
| **LLM Engine** | Ollama (Phi-3) — local, private Ops Copilot |
| **DevOps & CI** | Docker, Docker Compose, GitHub Actions (Ruff, PyTest, ESLint, Vite) |

---

## 📂 Project Structure

```text
AegisAI/
├── .github/workflows/ci.yml    # Automated Ruff, PyTest, ESLint & Vite CI
├── backend/
│   ├── config/
│   │   ├── presets/            # stadium.json, railway_station.json, festival_gate.json
│   │   └── venue_config.json   # Active venue calibration, zones & tripwires
│   ├── models/                 # yolo26n.onnx (generated locally via export script)
│   ├── physics/                # CrowdPhysicsEngine (homography, density, TTCD)
│   ├── services/               # OpsCopilot (Ollama + offline fallback)
│   ├── vision/                 # ONNXPersonDetector, SimpleIOUTracker, export_model.py
│   └── main.py                 # FastAPI server & async MJPEG streamer
├── frontend/                   # React 19 + Vite + Tailwind Control Room
├── tests/                      # Automated Crowd Physics & API unit tests
├── Dockerfile.backend
├── docker-compose.yml
├── requirements.txt
└── LICENSE                     # GNU AGPL-3.0
```

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- Python 3.12+
- Node.js 20+ & npm
- Docker Desktop *(optional, for 1-command self-hosted deployment)*
- [Ollama](https://ollama.com/) *(optional, for local AI Ops Copilot)*

### 2. Clone the Repository

```bash
git clone [https://github.com/pratheep537/AegisAI.git](https://github.com/pratheep537/AegisAI.git)
cd AegisAI
```

### 3. Export the Lightweight ONNX Model (One-Time Setup)

```bash
pip install ultralytics onnx onnxslim
python backend/vision/export_model.py
```

This generates `backend/models/yolo26n.onnx` (~9.5 MB). PyTorch is **not** required at runtime.

### 4. Backend & Frontend Setup (Local Dev)

```bash
# Install lean runtime dependencies
pip install -r requirements.txt

# Install frontend dependencies
cd frontend
npm install
cd ..
```

### 5. Local LLM Setup (Optional)

```bash
ollama pull phi3
```

---

## 🏃 Running the Application

### Option A — Local Development (2 Terminals)

```bash
# Terminal 1 — Backend (http://localhost:8000)
python backend/main.py

# Terminal 2 — Frontend (http://localhost:5173)
cd frontend
npm run dev
```

### Option B — Self-Hosted Docker Compose (Production)

```bash
docker compose up --build
```

- **Control Room UI:** `http://localhost:3000`
- **Backend API & Swagger Docs:** `http://localhost:8000/docs`

---

## 📊 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/telemetry` | Live density ($\text{p/m}^2$), Helbing pressure, TTCD, tripwire flux, playbooks & BEV points |
| `GET` | `/api/config` | Current venue, camera, homography calibration, zones & tripwires |
| `PUT` | `/api/config` | Hot-reload floor calibration or privacy blur toggle without restarting |
| `GET` | `/api/frame` | Single annotated & privacy-blurred JPEG snapshot |
| `GET` | `/video-feed` | Live async MJPEG video stream |
| `POST` | `/ask-ai` | Query the Ops Copilot grounded in live physics telemetry |

---

## ✅ Quality Gates & Testing

```bash
# Backend lint & unit tests
ruff check backend/ tests/
pytest tests/ -v

# Frontend lint & production build
cd frontend && npm run lint && npm run build
```

---

## 🌍 Use Cases

> AegisAI is built for any environment where crowd safety is non-negotiable.

- Stadiums & sports arenas
- Railway stations & metro hubs
- Public festivals & concerts
- Event entrance gates & high-density corridors

---

## 🎯 Objective

> To transform crowd monitoring from a **reactive** headcount feed into a **proactive, physics-driven early-warning system** — giving operators actionable lead time before dangerous compression occurs.

---

## 📌 Status

```text
🚀 v2.0 Active Development — Open for Contributions (see CONTRIBUTING.md)
```

---

## 👤 Author

<div align="center">

**Pratheep S**  
*AI & Data Science Engineer*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pratheep-s537)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pratheep537)

</div>

---

## 📄 License

Licensed under the **GNU Affero General Public License v3.0 (`GNU AGPL-3.0`)** — free for public safety and internal self-hosted deployment worldwide; modifications and hosted derivatives must remain open source. See [LICENSE](./LICENSE) for details.