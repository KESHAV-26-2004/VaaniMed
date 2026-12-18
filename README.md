<p align="center">
  <img src="assets/banner.jpg" alt="VaaniMed — Multilingual Voice-First Clinical Intake & OPD Platform" width="100%" />
</p>

# 🩺 VaaniMed

<p align="center">
  <b>A Multilingual Voice-First Clinical Intake, Neuro-Symbolic Triage & OPD Appointment Platform</b>
</p>

<p align="center">

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?style=for-the-badge&logo=vercel)](https://vannimed.vercel.app/)
![GitHub stars](https://img.shields.io/github/stars/KESHAV-26-2004/VaaniMed?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/KESHAV-26-2004/VaaniMed?style=for-the-badge)

</p>

<p align="center">

![React](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-blue)
![Vite](https://img.shields.io/badge/Bundler-Vite-purple)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Groq](https://img.shields.io/badge/ASR%20%26%20LLM-Groq%20LPU-orange)
![Mistral](https://img.shields.io/badge/Agent-Mistral%20AI-black)
![Edge-TTS](https://img.shields.io/badge/Voice-Microsoft%20Edge--TTS-0078D4)
![Cloud Run](https://img.shields.io/badge/Backend-Google%20Cloud%20Run-4285F4)
![Vercel](https://img.shields.io/badge/Hosting-Vercel-black)

</p>

🔗 **Live Application:** [https://vannimed.vercel.app/](https://vannimed.vercel.app/)

---

# 📌 Overview

**VaaniMed** is a full-stack, voice-first healthcare intake and OPD scheduling system built for **English, Hindi (हिंदी), and Hinglish** patients.

It combines **real-time speech processing** (browser WebAudio DSP + Groq Whisper ASR + Microsoft Edge Neural TTS) with a **neuro-symbolic clinical engine** where LLMs handle natural-language understanding while deterministic Python state machines control clinical slot validation, safety rules, question selection, and thread-safe appointment booking.

The system provides:

* Voice-first & text-assisted multilingual patient intake (`English` / `हिंदी` / `Hinglish`)
* 24 clinical disease pathways + dynamic ontology generation for unseen complaints
* Deterministic clinical safety rule engine (`61` rules) & structured report builder
* Conversational OPD appointment agent with 7 structured tools & atomic booking
* Doctor EHR queue, clinical dossier view, & printable consultation summary
* Real-time Audio & LLM Telemetry Inspector (`/debug`)
* Seamless session persistence across panel switches & refresh recovery

---

# 🧠 Problem Statement

Outpatient clinics and intake desks often face:

* Language barriers between patients (Hindi / Hinglish / regional phrasing) and structured EHR forms
* Manual paper-based symptom capture and missed clinical red flags
* Unpredictable behavior when LLMs are allowed to control medical interview flow directly
* Double-booking race conditions in concurrent appointment scheduling

VaaniMed solves this by **separating language understanding from clinical control**:

> **AI understands natural language. Deterministic code controls the interview flow, safety rules, and booking state.**

---

# 🚀 Key Features

### 🎙 Voice-First Multilingual Intake
* **Browser WebAudio DSP:** High-pass (`120 Hz`), low-pass (`4.5 kHz`), and compressor (`-24 dB`) filtering before audio upload
* **Fast ASR:** Groq `whisper-large-v3-turbo` with trilingual medical prompt conditioning
* **Neural Voice Output:** Microsoft Edge-TTS (`en-IN-NeerjaNeural` & `hi-IN-SwaraNeural`) with cached/on-demand re-read (`🔊`), manual **Stop Speaking** interrupt, and type-while-listening support

### 🧠 Neuro-Symbolic Clinical Engine
* **24 Clinical Pathways + Dynamic Ontology:** Auto-detects the chief complaint pathway or generates a structured ontology on the fly
* **Deterministic Control:** Slot state machine, range/type validation, missing-slot coverage, priority question selection, and safety rule matching all execute in deterministic Python
* **Senior Consultant Escalation:** Context-aware empathy & distress handling without compromising clinical slot integrity

### 📅 Conversational Appointment Agent
* **7-Tool Function Calling:** Doctor roster lookup, slot availability filtering, booking, lookup, rescheduling, cancellation, and clinical intake handoff
* **Phonetic Doctor Resolution:** Automatically corrects ASR surname drift (e.g., phonetic matches to clinic doctors)
* **Thread-Safe Booking:** `RLock` synchronization + atomic ledger swaps prevent double-booking under concurrent load

### 🔄 Multi-Provider AI Failover & Rate-Limit Resilience
* **Clinical Chain A:** Groq `20B` / `120B` (per-model 2-key round-robin with automatic `429` cooldown) → Google Gemini fallback
* **Appointment Chain B:** Mistral 4-model Pass 1 rotation (`codestral-latest`, `ministral-14b/8b/3b`) → Groq `20B` / `120B` Pass 2 reply → deterministic EN/HI fallback

---

# 🏗 System Architecture

### Multi-Provider AI & Deterministic Control Flow

```mermaid
flowchart LR
    U["Patient / Doctor Browser<br/>(React + TypeScript + WebAudio DSP)"] -->|HTTPS| API["FastAPI Backend<br/>(Google Cloud Run)"]

    subgraph AI["AI Understanding Layer"]
        ASR["Groq Whisper ASR<br/>(Per-Model Key Rotation)"]
        LLM_A["Clinical LLM Chain<br/>(Groq 20B/120B ↔ Key 1/2 → Gemini)"]
        LLM_B["Appointment Agent<br/>(Mistral 4-Model Rotation → Groq)"]
        TTS["Edge Neural TTS<br/>(EN-IN / HI-IN)"]
    end

    subgraph ENG["Deterministic Engine (Zero AI)"]
        SM["SlotManager & Validator"]
        CE["Coverage & QuestionSelector"]
        SE["SafetyEngine & ReportBuilder"]
        AM["AppointmentManager (RLock)"]
    end

    API --> ASR --> LLM_A --> SM
    SM --> CE --> SE
    API --> LLM_B --> AM
    API --> TTS --> U
```

---

### 🧭 High-Level System Architecture

<p align="center">
  <img src="assets/diagrams/system-architecture.png" alt="VaaniMed System Architecture" width="900" />
</p>

---

### 🎙 Speech Processing Pipeline (DSP → ASR → TTS)

<p align="center">
  <img src="assets/diagrams/speech-pipeline.png" alt="Speech Processing Pipeline" width="900" />
</p>

---

### 🚨 Clinical Safety Engine

<p align="center">
  <img src="assets/diagrams/safety-engine.png" alt="Clinical Safety Engine" width="900" />
</p>

---

### ☁️ Cloud Deployment Architecture

<p align="center">
  <img src="assets/diagrams/deployment-architecture.png" alt="Cloud Deployment Architecture" width="900" />
</p>

---

# 🖼 Application Screenshots

### 🌐 Language Selection (English / हिंदी)

<p align="center">
  <img src="assets/screenshots/01-welcome-language.png" alt="Language Selection Screen" width="850" />
</p>

---

### 🎙 Live Voice Intake with Manual Stop Speaking & Type-While-Listening

<p align="center">
  <img src="assets/screenshots/02-voice-stop-speaking.png" alt="Voice Intake with Stop Speaking" width="850" />
</p>

---

### ⚡ Quick-Select Options, Live Case Sync & Q&A History

<p align="center">
  <img src="assets/screenshots/03-quick-select-and-history.png" alt="Quick Select and History" width="850" />
</p>

---

### 🇮🇳 Multilingual Hindi / Hinglish Intake

<p align="center">
  <img src="assets/screenshots/04-hindi-intake.jpg" alt="Hindi Conversation Intake" width="850" />
</p>

---

### 📅 Real-Time OPD Appointment Slot Matrix

<p align="center">
  <img src="assets/screenshots/05-appointments-matrix.png" alt="Appointments Slot Matrix" width="850" />
</p>

---

### 👨‍⚕️ Doctor EHR Queue & Clinical Dossier

<p align="center">
  <img src="assets/screenshots/06-doctor-queue.png" alt="Doctor Patient Queue" width="850" />
</p>

<p align="center">
  <img src="assets/screenshots/07-doctor-dossier.png" alt="Doctor Clinical Findings & Safety Flags" width="850" />
</p>

---

### 🛠️ Audio & LLM Telemetry Inspector (`/debug`)

<p align="center">
  <img src="assets/screenshots/08-audio-debug-telemetry.png" alt="Audio Debug Telemetry Inspector" width="850" />
</p>

---

# 📊 Verified Engineering Benchmarks

Evaluated across `164` structured test cases & live concurrency probes:

| Metric | Verified Result |
| :--- | :--- |
| **Validator Suite** | `18 / 18` passed |
| **Clinical Safety Audit (`61` rules)** | `1.0000` precision (`0` false alarms), `0.9841` recall (`85 / 87` exact rule matches) |
| **16-Thread Booking Concurrency Barrier** | `1` booking (`36.8 ms`) + `15` clean rejections (`0` double bookings) |
| **Multilingual / Phonetic / Dynamic Ontology** | `9 / 9` probes passed |
| **Live Interpret Median Latency** | `1.17 s` (`3.25 s` end-to-end `/turn`) |

<p align="center">
  <img src="assets/charts/safety-confusion-matrix.png" alt="Safety Rule Confusion Matrix" width="850" />
</p>

<p align="center">
  <img src="assets/charts/latency-breakdown.png" alt="Pipeline Latency Breakdown" width="850" />
</p>

<p align="center">
  <img src="assets/charts/concurrency-suite-rates.png" alt="Concurrency and Suite Pass Rates" width="850" />
</p>

---

# ⚙️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, WebAudio API |
| **Backend** | Python 3.11+, FastAPI, Uvicorn |
| **Speech (ASR / TTS)** | Groq `whisper-large-v3-turbo`, Microsoft `edge-tts` |
| **LLMs & Agents** | Groq LPU (`gpt-oss-20b`, `120b`), Mistral (`codestral`, `ministral-*`), Google Gemini |
| **Concurrency** | `threading.RLock()` + atomic file replacement |
| **Cloud Hosting** | Vercel (Frontend) & Google Cloud Run + Cloud Build (Backend) |

---

# 🔒 Source Code & Security Notice

> **Note:** The application source code, clinical pathway ontologies, and environment configurations are maintained in a **private repository**.
>
> * **Live Demo:** [https://vannimed.vercel.app/](https://vannimed.vercel.app/)
> * **Code Walkthrough:** Available on request during technical interviews.

---

# 👨‍💻 Author

**Keshav Verma** *(Keshav)*  
B.Tech Computer Science & Engineering, Bennett University  
Full-Stack Developer & AI Engineer  
🌐 Portfolio: [keshav-developer.vercel.app](https://keshav-developer.vercel.app/)  
📖 Architecture Case Study: [keshav-developer.vercel.app/projects/vaanimed](https://keshav-developer.vercel.app/projects/vaanimed)  
🏥 Related Project: [Clinic Management System](https://keshav-developer.vercel.app/projects/clinic-management-system)  
🔗 LinkedIn: [linkedin.com/in/keshav262004](https://www.linkedin.com/in/keshav262004)  
💻 GitHub: [@KESHAV-26-2004](https://github.com/KESHAV-26-2004)

---

# ⭐ Support

If you like this project, consider giving it a **star ⭐ on GitHub**!
