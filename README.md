# Edima Bassey — Software Engineer

**Full-stack engineer working across AI systems, backend architecture, and security. Based in Nigeria.**

I build end-to-end systems that can run offline, stay private, and ship. Creator of SALLY — Science Artificial Learning Logic and You.

<p>
<a href="https://github.com/Techma2004/SALLY"><img src="https://img.shields.io/badge/SALLY-v0.35%20Voice-8A2BE2?style=for-the-badge" /></a>
<img src="https://img.shields.io/badge/Offline-100%25-00D26A?style=for-the-badge" />
<img src="https://img.shields.io/badge/Debian-13_Trixie-A81D33?style=for-the-badge&logo=debian" />
<img src="https://img.shields.io/badge/Focus-AI%20Systems%20%26%20Security-c39b62?style=for-the-badge" />
</p>

- **Portfolio:** https://techma2004.github.io/Techma2004/
- **Main Project:** [Techma2004/SALLY](https://github.com/Techma2004/SALLY)
- **Email:** belovedbassey4@gmail.com | **GitHub:** [@Techma2004](https://github.com/Techma2004)

>  I build tech that respects privacy.

---

### About

I'm a software engineer who enjoys owning products end-to-end — from backend architecture to the last UI detail. My work spans **AI systems, backend, and security**.

I'm currently heads-down on **Sally Station** — a local, offline-capable AI assistant designed as a full "Station OS" for desktop, paired with a companion Android app. Built around one idea: a personal assistant shouldn't require a constant connection to someone else's server.

Alongside that, I'm working through a structured **cybersecurity and ethical hacking curriculum**, because I want to build systems I can also defend. I'm open to full-stack, AI/ML, or systems-focused roles where I can bring that same ownership.

---

### Tech Stack

**AI / Voice:** `llama.cpp` `Qwen2.5` `Piper TTS` `faster-whisper` `whisper.cpp` `openWakeWord`  
**Backend:** `Python` `Django 5 + DRF` `Django Channels` `FastAPI` `Flask` `Node.js / Express` `PostgreSQL` `Prisma`  
**Frontend / Desktop:** `React` `Vite` `TypeScript` `PyQt6 / OpenGL` `Rust` `Dioxus` `Tailwind`  
**Systems:** `Debian` `Linux` `Docker Compose` `FFmpeg` `uv` `Git` `Electronics / Robotics`

---

### Selected Work — What I've Built End to End

#### 1. SALLY — Science Artificial Learning Logic and You
`2025 — present | v0.35 Voice Shipped | In development`  
**Offline-first, private, voice-enabled personal assistant.**

SALLY is not a chatbot demo. She runs 100% locally on your machine. No cloud. The core that powers Sally Station.

**What it does today (v0.35):**
- **Offline Chat:** `llama.cpp` + `Qwen2.5-Coder-1.5B-Instruct-Q3_K_L.gguf` locally
- **Tools:** `get_weather` (OpenWeatherMap) + `get_news` (NewsAPI) — auto intent detection
- **Memory:** `memory.json` with last 10 turns for context
- **Voice:** Piper TTS `en_US-lessac-medium` (natural, offline) + faster-whisper `tiny` (39MB, offline STT)
- **API:** FastAPI server for companion apps
- **Portable & Identity Locked:** `PROJECT_ROOT` paths, anti-JARVIS filter

**Setup:**
```bash
git clone https://github.com/Techma2004/SALLY.git
cd SALLY && python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# download models (see repo README)
cp .env.example .env # add OPENWEATHER_API_KEY, NEWS_API_KEY
python3 main.py # Press Enter = voice, Type = text
```

**Repo:** [github.com/Techma2004/SALLY](https://github.com/Techma2004/SALLY)

#### 2. Sally Station — The Full Station OS
`In development`  
The full vision of SALLY — desktop OS + Android companion. Includes a React chat interface with an emotion-reactive orb (8 mood states), a streaming voice pipeline, and a low-memory Rust core (`sally-rs`, ~6 MB idle RAM in a release build) with live model-provider switching. Voice in the Rust core, extra channels and the orb bridge are still in progress.  
`Django + Channels` `llama.cpp` `whisper.cpp` `PyQt6 / OpenGL` `Rust`

#### 3. School Website Portal
`2024 — 2025 | Deployed`  
Results and administration portal for a secondary school in Calabar, rebuilt from scratch as a production system: JWT sign-in, five role-based dashboards (student, teacher, HOD, admin, commandant), six houses, a WAEC-style grading engine and an HOD approval workflow. Evolved from a static prototype to Node.js to the current Django rebuild, and handed off to a teacher at the school.  
`Django 5 + DRF` `PostgreSQL` `React / Vite` `Docker Compose`

#### 4. WENET
`2023 — present | Active`  
Private WhatsApp-style messaging platform built solo. Began as a single Flask app; now an end-to-end encrypted app with real-time chat, phone-number and QR-code contact discovery, and a consent-based message request flow. Currently working on deployment and Firebase push notifications.  
`Node / Express` `Socket.io` `Prisma` `PostgreSQL` `React + TypeScript`

#### 5. Cross-platform Browser Shell
`2024 | Active`  
Lightweight browser built in Rust with Dioxus, using system webview to run from single codebase on desktop and Android. Includes tab management, URL normalization, DuckDuckGo fallback.  
`Rust` `Dioxus`

#### 6. Techma Welson — Educational Tech Videos
`2026 — present | Active`  
Short vertical educational videos on technology, produced with my own local pipeline: scripted, voiced and rendered on a Debian machine, with separate YouTube and Instagram exports. Nothing is auto-published; I review and upload each video myself.  
`Python` `uv` `FFmpeg` `Local TTS`

#### 7. Tegy Mobile
`Prototype | Concept`  
Remote controlled surveillance vehicle — wireless camera, night vision, electric drive in hardware design phase. Planned upgrades: autonomous navigation, GPS, obstacle avoidance.  
`Robotics` `Electronics`

---

### Right Now

**Main focus:** SALLY v0.35 is stable. Building v0.4 wake word "Hey SALLY" with openWakeWord + v0.5 Tauri desktop GUI + RAG over docs, and growing the low-memory Rust core for Sally Station. Also producing videos for the Techma Welson channel.

**Learning:** Cybersecurity and ethical hacking — building systems I can defend.

**Open to:** Full-stack, backend, or AI-systems roles and collaborations.

---

### Contact

- **Email:** belovedbassey4@gmail.com
- **Phone:** +234 707 828 7176
- **GitHub:** github.com/Techma2004
- **Portfolio:** https://techma2004.github.io/Techma2004/

---

<p align="center">Edima Bassey · Nigeria · 2026 · Built offline</p>
