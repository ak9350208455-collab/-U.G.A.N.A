<h1 align="center">🤖 U.G.A.N.A.</h1>

<p align="center">
  <b>Universal Generative AI Neuro-Architecture</b>
</p>

<p align="center">
  <b>Version 1.0</b> · Developed by <b>Lakshya (Anubhav)</b><br>
  A local-first, privacy-preserving AI desktop assistant combining multi-model conversational AI, deterministic OS-level automation, real-time system monitoring, and inline cloned-voice synthesis.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Electron-30-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron"/>
  <img src="https://img.shields.io/badge/Gemini-3.6-FFCA28?style=for-the-badge&logo=google&logoColor=black" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Groq-Qwen-3.8-27B-FF0000?style=for-the-badge" alt="Groq Qwen"/>
</p>

---

## 📄 Overview

**U.G.A.N.A.** integrates conversational AI with native Windows desktop control into a single cohesive platform powered by a **FastAPI** backend, **React 19 / TypeScript** frontend, and an **Electron** desktop wrapper.

Instead of relying purely on cloud LLM calls for every task, U.G.A.N.A. routes every input through a deterministic command executor first—delivering sub-second execution for local actions—and seamlessly falls back to a dual-brain AI pipeline for open-ended queries.

### Dashboard Interface Highlights
- **Central Neural Orb:** Interactive 3D particle orb with 9 live AI states (`Working`, `Searching`, `Solving`, `Listening`, `Connecting`, `Weaving`, `Composing`, `Breathing`, `Shaping`).
- **System Telemetry:** Live circular gauges for CPU, RAM, GPU, Disk, and Battery alongside a real-time multi-line performance graph (3s interval, last 21 samples).
- **U.G.A.N.A. Chat & Auto-Voice:** Multi-turn AI chat panel with an `AUTO` voice toggle, quick-action pills, and an inline cloned-voice audio player.
- **Command Bar & Quick Actions:** One-click launchers for recent apps (`Chrome`, `VS Code`, `Spotify`, `WhatsApp`, `YouTube`) and direct command execution (`Open App`, `Open Website`, `Volume`, `Brightness`, `Shutdown`).

---

## 🚀 Key Innovations

- **Dual-Brain AI Architecture:** Cascades from **Google Gemini 3.6 Flash** (primary) to **Groq-hosted Qwen 3.8-27B** (fallback) while preserving conversation continuity (last 6 messages) and a unified persona (`UGANA_PERSONA`).
- **Hybrid Command-Chat Pipeline:** Preprocesses input with rule-based typo correction, tests 30+ regex patterns covering 50+ device commands, and routes unmatched queries to the AI chat engine.
- **Inline Voice Synthesis:** Generates cloned-voice WAV audio server-side via `pocket-tts` and returns it inline as a `data:audio/wav;base64,...` URL—eliminating a second HTTP round-trip and cutting voice latency by 40–60% (~0.3s overhead).
- **Hybrid Desktop GUI Automation:** Automates desktop apps without relying on external app APIs using Win32 API window enumeration, DPI-aware coordinate mapping, `pyautogui`, `pywinauto`, and `pyperclip`.

---

## 🏗️ System Architecture

+-------------------------------------------------------------------+
|                     U.G.A.N.A. ARCHITECTURE                       |
+-------------------------------------------------------------------+
|   Electron App (Desktop)    Vite Web UI    send_ugana.py    |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   FastAPI Backend (port 8000)                     |
|  - Command Executor (30+ regex patterns, typo tolerance, 50+ cmds)|
|  - AI Chat Router (1. Gemini 3.6 Flash -> 2. Groq Qwen 3.8-27B)   |
|  - System Services (psutil, GPUtil, pycaw, WMI, Registry Scanner) |
+-------------------------------------------------------------------+
          |                       |                       |
          v                       v                       v
   Google Gemini API        Groq API         pocket-tts (:8001) 

---

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Backend** | Python 3.14, FastAPI, Uvicorn |
| **Frontend** | React 19, TypeScript, Vite 8, CSS3, GSAP, Three.js |
| **Desktop Wrapper** | Electron 30, electron-builder, NSIS (Windows installer) |
| **AI Models** | Google Gemini 3.6 Flash (primary), Groq Qwen 3.8-27B (fallback) |
| **Voice / TTS** | pocket-tts (auto-started on port 8001 with `ugana_voice_ref.wav`) |
| **System Monitoring** | psutil, GPUtil, pycaw (audio), WMI (brightness), mss (screenshots) |
| **GUI Automation** | pyautogui, pywinauto, Win32 API, pyperclip, ctypes |

---

## ⚡ Supported Capabilities (50+ Actions)

- **WhatsApp Desktop Automation:** Window discovery, foreground focus, Ctrl+F contact search, and message sending in 3–5 seconds without WhatsApp APIs.
- **App Launcher:** Scans Windows Registry, Start Menu shortcuts, and PATH to launch apps by name or path with UAC and focus handling.
- **YouTube & Media Control:** Direct URL-based YouTube search/playback plus play, pause, next, prev, scroll, and keyboard shortcuts.
- **System Controls & Stats:** Volume (pycaw), brightness (WMI), shutdown/restart (with confirmation), and live CPU/RAM/GPU/disk/battery/network stats.
- **Timers, Alarms & Reminders:** Thread-safe `threading.Timer` callbacks with `data/reminders.json` persistence, system beep (`winsound.Beep`), and Windows MessageBox alerts.
- **Additional Tools:** Screen & region capture (`mss` + Vision AI analysis), clipboard history, local notes/docs, Google Calendar integration, and network diagnostics (ping, speed test, Wi-Fi/IP info).

---

## 🔌 REST API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/command` | POST | Execute device commands (with inline base64 TTS) |
| `/api/chat` | POST | Conversational AI (Gemini primary + Groq fallback) |
| `/api/voice/speak` | POST | Standalone TTS WAV generation |
| `/api/stats` | GET | Real-time CPU, RAM, GPU, battery, disk, and network metrics |
| `/api/apps` | GET | Discover installed Windows apps |
| `/api/apps/launch` | POST | Launch installed Windows apps |
| `/api/system/volume` | GET | System audio controls |
| `/api/system/brightness` | GET | System display brightness controls |
| `/api/timers` | GET / DELETE | Manage active timers |
| `/api/reminders` | GET / DELETE | Manage persistent reminders |
| `/api/settings` | POST | Persist user preferences to JSON |

---

## 📊 Measured Performance

| Command | Response Time | Inline Voice |
|---------|---------------|--------------|
| Volume up / Timer / Reminder | 0.3s | Yes |
| Screenshot | 0.8s | Yes |
| Open Chrome | 2.2s | Yes |
| AI Chat (Gemini) | 2–4s | Yes |
| AI Chat (Groq fallback) | 3–5s | Yes |
| YouTube search (direct URL) | 4.3s | Yes |
| WhatsApp open chat | 3.7–5.0s | Yes |

**Total added inline voice latency:** ~0.3s.

---

## 🔒 Security & Production Notes

**Current (Local Dev):** CORS allows all origins, local-only access is assumed, API keys remain server-side only, dangerous commands (e.g., shutdown) require explicit confirmation, and command logging is disabled by default.

**Recommended for Production:** Add authentication middleware, restrict CORS origins, enforce environment variables for all secrets, add endpoint rate limiting, and enable audit logging.

---

## 🗺️ Roadmap

- Offline STT & wake word detection (Whisper / Vosk, "Hey UGANA")
- Email integration (Gmail / Outlook API) & cloud settings sync
- Long-term conversation memory (Vector DB) & plugin system
- Mobile companion app & remote PC control via WebSocket
- Multi-monitor DPI improvements, Linux/macOS support, smart home IoT, face/hand-gesture recognition, and regional language commands

---

## 📁 Repository Structure

ugana-ai-assistant/
├── README.md
├── backend/
│   ├── main.py
│   ├── command_executor.py
│   ├── ai_router.py
│   ├── tts_engine.py
│   ├── system_services.py
│   ├── requirements.txt
│   └── data/
│       └── reminders.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── UganaOrb.tsx
│   │   │   ├── ChatPanel.tsx
│   │   │   ├── SystemTelemetry.tsx
│   │   │   └── CommandBar.tsx
│   │   ├── App.tsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.ts
├── electron/
│   ├── main.js
│   └── preload.js
├── reports/
│   └── UGANA_Project_Report.pdf
└── screenshots/
    ├── dashboard-overview.png
    ├── chat-interface.png
    └── system-telemetry.png

---

## 🚀 How to Run (Local Development)

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
Frontend
cd frontend
npm install
npm run dev
Desktop (Electron)
cd electron
npm install
npm start
📜 License
MIT
<p align="center">
  ⭐ Star this repo if you find it helpful!
</p>
```<img width="1907" height="1017" alt="Screenshot 2026-12-09 032438" src="https://github.com/user-attachments/assets/fd847ad6-fc42-430e-8828-b3cea9319024" />
